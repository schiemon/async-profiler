# Per-Scope Live Allocation Tracking — API & Integration Plan

## Context

This feature lets a Java application mark named regions of work ("scopes") and ask the
profiler how many bytes allocated inside each scope are **still live** in the heap. It was
prototyped as `ballast`, a standalone JVMTI agent (package `io.github.schiemon.ballast`); we
now fold the idea into async-profiler directly.

This document pins down the **API surface and dataflow** across the three layers (Java app ↔
async-profiler Java ↔ async-profiler C++ agent). Deep native data-structure design is left to
implementation.

Scope of the first cut:
- **Exclusive attribution only** — an allocation is attributed to the innermost open scope on
  the allocating thread. Shared/roll-up-to-parents is designed for but not built yet.
- **Live bytes only** — no churn/"all" total, no confidence intervals.
- **No JFR export**, no OpenTelemetry integration, no major/minor GC classification.

## Design summary

Three levels, mirroring ballast (registry → scope → handle) and Micrometer's
`registry.counter(name)` idiom. The read path and the scope-id transport reuse mechanisms
async-profiler already has.

### 1. Public Java API (`one.profiler`, new classes)

The app developer touches only `ScopeRegistry`, `ProfilingScope`, and `ScopedLiveSnapshot`.
The `AsyncProfiler` singleton is wrapped **internally** and never appears in user code.

```java
public final class ScopeRegistry implements AutoCloseable {
    public static ScopeRegistry create();          // starts tracking; internally uses AsyncProfiler.getInstance()
    public ProfilingScope scope(String name);      // get-or-create by name (Micrometer registry.counter(name) idiom)
    public ScopedLiveSnapshot takeLiveSnapshot();      // synchronous poll: runs dumpScoped,live, returns a fresh snapshot
    public void close();                           // stops tracking
}

public final class ProfilingScope {
    public String name();
    public Handle enter();                         // enterScope0(id); returns AutoCloseable
    public interface Handle extends AutoCloseable {
        void close();                              // exitScope0(id)
    }
}

public final class ScopedLiveSnapshot {        // immutable; returned by takeLiveSnapshot()
    public long gcId();                            // async-profiler _gc_id at dump time (generation / dirty marker, NOT major-only)
    public long timestamp();                       // when the snapshot was taken
    public Map<ProfilingScope, Long> bytes();  // whole snapshot (assembled by the registry from native id -> bytes rows)
}
```

- **Entry point:** `ScopeRegistry.create()` is the only way in. It obtains
  `AsyncProfiler.getInstance()` internally and issues `start,event=alloc,live,scopes` (existing
  `live` mode plus the new `scopes` gate). Users never reference `AsyncProfiler` or any command
  string. Without `scopes`, there is zero per-scope cost.
- **Get-or-create:** `registry.scope(name)` mirrors Micrometer's `registry.counter(name)` — the
  same name returns the same `ProfilingScope`; the first call mints the id via `registerScope0()`
  and caches it. Java owns the `scopeId → name` map; native only ever deals in ids.
- **enter()/close()** follow ballast's rules: try-with-resources gives LIFO; double-close on the
  owning thread is idempotent; closing on another thread throws; there is **no** automatic
  cross-thread propagation (call `enter()` on the worker thread).
- **Polling / reading:** call `registry.takeLiveSnapshot()` whenever you want a reading. It is a
  **synchronous pull**: it runs `dumpScoped,live` under the hood, parses the reply, and returns
  an immutable `ScopedLiveSnapshot`. There is no push or callback — poll on whatever cadence
  you like (a scheduled task, or right after a `System.gc()` for a tighter live number). The first
  cut exposes only the whole map, `bytes()` (a per-scope single-value accessor is
  deferred).
- **The registry owns the scope map.** The `ScopeRegistry` maintains the `scopeId → ProfilingScope`
  map internally (populated as `registry.scope(name)` mints ids) — the application never manages it.
  Native returns only `id → liveBytes` rows; the registry assembles the snapshot's
  `Map<ProfilingScope, Long>` by joining those rows against its map.

### 2. async-profiler Java ↔ C++ (JNI + command)

Package-private native methods (not user-visible), registered dynamically using the same pattern
as the `Recording` natives:

```java
static native long registerScope0();      // native mints a compact, contiguous id
static native void enterScope0(long id);   // push id onto this thread's native scope stack
static native void exitScope0(long id);    // pop
```

New command, parsed and dispatched through the single existing choke point:
- Token `dumpScoped` with metric sub-option `live`, e.g. `execute("dumpScoped,live")`.
- Returns text via the normal `execute0` String path (`BufferWriter`):
  ```
  <gcId> <timestamp>
  <scopeId> <liveBytes>
  <scopeId> <liveBytes>
  ...
  ```
- New `Arguments` flag `scopes` (mirrors `_live`).

### 3. C++ agent internals (extension points — implementation deferred)

- **Per-thread scope stack:** native maintains the thread's open-scope stack (push on
  `enterScope0`, pop on `exitScope0`); the top is the current leaf. Natural home: the profiler's
  per-thread data (`ThreadLocalData`).
- **Capture at alloc:** in the sampled-alloc path, read the thread's leaf scope id and store it
  with the sampled object (extend the live-ref record to carry a scope id).
- **Per-scope aggregation:** keep live bytes per scope id (the contiguous id doubles as a table
  index).
- **Cleanup:** prune dead weak refs, guarded by a change in `_gc_id` (skip rescans when no GC
  happened since the last cleanup). This is the DataDog `cleanup_table()` practice.
- **Dump:** sum live bytes per scope, emit rows plus the `(gcId, timestamp)` header.

## Usage example

```java
// Per-scope live tracking. The AsyncProfiler singleton is never referenced.
try (ScopeRegistry registry = ScopeRegistry.create()) {

    ProfilingScope cache = registry.scope("tenant-cache");   // get-or-create by name

    // Attribute this thread's allocations to the scope for the duration of the block.
    try (ProfilingScope.Handle h = cache.enter()) {
        loadIntoCache();          // sampled allocations here count toward "tenant-cache"
    }

    // Poll a reading whenever you want one (e.g. on a timer, or after System.gc()).
    ScopedLiveSnapshot snap = registry.takeLiveSnapshot();
    Map<ProfilingScope, Long> live = snap.bytes();   // whole map only, for now
    System.out.printf("gc=%d @%d  tenant-cache live=%d bytes%n",
                      snap.gcId(), snap.timestamp(), live.get(cache));

    // Or iterate the whole snapshot.
    live.forEach((scope, bytes) ->
            System.out.println(scope.name() + " = " + bytes));
}   // close() stops tracking
```

## Critical files

Java API (new + wiring):
- `src/api/one/profiler/ScopeRegistry.java`, `ProfilingScope.java`, `ScopedLiveSnapshot.java`
  (new). `ScopeRegistry` wraps the `AsyncProfiler` singleton internally.
- `src/javaApi.cpp` + the natives table and dynamic `RegisterNatives` (model on
  `RecordingAPI::registerNatives`) — wire `registerScope0`/`enterScope0`/`exitScope0`.

Command & flag:
- `src/arguments.h` / `src/arguments.cpp` — add the `scopes` flag and the `dumpScoped` token
  (mirror `_live` / `CASE("live")`, arguments.cpp:315).
- `src/profiler.cpp` — dispatch the new dump in `runInternal` (profiler.cpp:1524); reuse
  `BufferWriter` for the String return.

Native tracking (extend, do not rewrite):
- `src/objectSampler.cpp` (`LiveRefs`, objectSampler.cpp:32-129) — the existing weak-ref
  liveness table; extend its per-entry record with a scope id and add per-scope summation.
- `src/threadLocalData.{h,cpp}` (+ `asprof_thread_local_data`, asprof.h:42) — hold the
  per-thread scope stack / leaf id.

## Reuse (existing utilities and patterns)

- Command path: `Arguments::parse` (arguments.cpp:41) → `Profiler::runInternal` (profiler.cpp:1524).
- Return path: `Java_..._execute0` String return (javaApi.cpp:59) + `BufferWriter` (writer.h).
- JNI registration: `RecordingAPI::registerNatives` + `profiler_natives[]` (javaApi.cpp).
- Liveness: `LiveRefs` weak-ref + non-null test at dump; `GarbageCollectionStart` reset
  (objectSampler.cpp:141); GC epoch `_gc_id` (profiler.cpp:149) with the `_last_gc_id` guard
  pattern already used at flightRecorder.cpp:448.

## Comparison reference — DataDog java-profiler (steal good practices)

Track `DataDog/java-profiler`, file `ddprof-lib/src/main/cpp/livenessTracker.cpp`, as we build:
- `GarbageCollectionFinish` → `onGC()`: bumps a GC epoch and records heap usage; performs **no**
  GC-type classification. Confirms our "epoch as dirty flag" approach.
- `cleanup_table()`: epoch-guarded prune, compacts survivors forward, `DeleteWeakGlobalRef` the
  dead ones; liveness via `IsSameObject(ref, nullptr)`. Model our cleanup on this.
- Note the difference: their table is a single global; ours needs a scope dimension.
- Also review their jweak overflow / realloc-failure handling for robustness.

## Explicitly deferred

Shared/roll-up attribution (API shaped to add `scope(name, Mode)` + `registerScope0(int mode)`
later), the per-scope single-value snapshot accessor (a `bytes(ProfilingScope)` overload), churn/"all" bytes,
confidence intervals, JFR export of scope data, OpenTelemetry bridge, major-GC-only snapshots, and
virtual-thread carrier-migration correctness.

## Verification (end-to-end)

1. Build: `make` (native lib + `async-profiler.jar`).
2. Functional test (new, using JOL for ground truth like ballast's `MultiThreadedWorkloadDemo`):
   - `registry.scope(...)` two scopes; inside each, allocate arrays of known size, retain some,
     drop others.
   - `System.gc()`, then `takeLiveSnapshot()`; assert per-scope `liveBytes` is in the right ballpark
     (sampling is approximate, so assert ranges, not exact bytes).
   - Assert the `gcId`/`timestamp` header is present and `gcId` advances across GCs.
3. Nesting: nested `enter()` attributes allocations to the innermost scope (exclusive).
4. Off-path: with the `scopes` flag absent, confirm no per-scope tracking occurs (plain `live`).
