# Per-Scope Live Allocation Tracking — API & Integration Plan

## Context

This feature lets a Java application mark named regions of work ("scopes") and ask the profiler
how many bytes allocated inside each scope are **still live** in the heap. It was prototyped as
`ballast`, a standalone JVMTI agent (package `io.github.schiemon.ballast`); we now fold the idea
into async-profiler directly.

Scope of the first cut:
- **Exclusive attribution only** — an allocation is attributed to the innermost open scope on the
  allocating thread. Shared/roll-up-to-parents is designed for but not built yet.
- **Live bytes only** — no churn/"all" total, no confidence intervals.
- **No JFR export**, no OpenTelemetry integration, no major/minor GC classification.

---

# Part 1 — API Design (public surface)

Everything an application touches, and nothing else. Package `one.profiler`. The app never
references `AsyncProfiler` or any profiler command string.

## Types

```java
public final class ScopeRegistry implements AutoCloseable {
    public static ScopeRegistry create();     // start tracking
    public Scope scope(String name);          // get-or-create by name (Micrometer registry.counter(name) idiom)
    public LiveSnapshot takeSnapshot();       // synchronous poll: a fresh point-in-time reading
    public void reset(Scope scope);           // clear one scope's tracking (its live bytes back to zero)
    public void resetAll();                   // clear every scope's tracking
    public void close();                      // stop tracking
}

public final class Scope {
    public String name();
    public Handle enter();                    // attribute this thread's allocations to the scope
    public interface Handle extends AutoCloseable { void close(); }
}

public final class LiveSnapshot {             // immutable
    public long gcId();                       // GC generation the reading reflects (dirty marker, not major-only)
    public long timestamp();                  // when the reading was taken
    public Map<Scope, Long> bytes();          // live bytes per scope
}
```

## Semantics

- **Get-or-create:** `registry.scope(name)` returns the same `Scope` for the same name.
- **Attribution is exclusive:** an allocation counts toward the innermost open scope on the
  allocating thread; nesting attributes to the inner scope, not the outer.
- **enter()/close():** try-with-resources gives LIFO; double-close on the owning thread is
  idempotent; closing on another thread throws; there is **no** automatic cross-thread propagation
  (call `enter()` on the worker thread, e.g. inside executor / virtual-thread tasks).
- **Polling:** `takeSnapshot()` is a synchronous pull returning an immutable `LiveSnapshot`. There
  is no push or callback — poll on any cadence (a timer, or right after `System.gc()` for a tighter
  live number). The first cut exposes only the whole map, `bytes()`.
- **reset:** `reset(scope)` / `resetAll()` drop a scope's tracked objects and zero its live bytes,
  so later snapshots reflect only allocations made after the reset. (This is distinct from the
  automatic dead-entry pruning described in Part 2, which needs no user action.)
- **close():** stops tracking and releases everything.

## Usage example

```java
try (ScopeRegistry registry = ScopeRegistry.create()) {

    Scope cache = registry.scope("tenant-cache");      // get-or-create

    try (var h = cache.enter()) {
        loadIntoCache();          // sampled allocations here count toward "tenant-cache"
    }

    LiveSnapshot snap = registry.takeSnapshot();        // poll a reading
    Map<Scope, Long> live = snap.bytes();
    System.out.printf("gc=%d @%d  tenant-cache live=%d bytes%n",
                      snap.gcId(), snap.timestamp(), live.get(cache));

    registry.reset(cache);        // start measuring this scope fresh
}   // close() stops tracking
```

---

# Part 2 — Implementation

How the API above is realized. None of this is visible to the application.

## Enablement

`ScopeRegistry.create()` obtains `AsyncProfiler.getInstance()` internally and issues
`start,event=alloc,live,scopes` — the existing `live` mode plus a new `scopes` gate. Without
`scopes` there is zero per-scope cost. Users never see this.

## Java ↔ C++ boundary (JNI + command)

Package-private native methods, registered dynamically like the `Recording` natives:

```java
static native long registerScope0();       // native mints a compact, contiguous id
static native void enterScope0(long id);    // push id onto this thread's native scope stack
static native void exitScope0(long id);     // pop
static native void resetScope0(long id);    // clear one scope's table
static native void resetScopes0();          // clear all scope tables
```

The read path reuses the existing command choke point — a new `dumpScoped` token with sub-option
`live`, e.g. `execute("dumpScoped,live")`, returning text via the normal `execute0` String path:

```
<gcId> <timestamp>
<scopeId> <liveBytes>
<scopeId> <liveBytes>
...
```

New `Arguments` flag `scopes` (mirrors `_live`).

## Registry wiring (Java side)

The `ScopeRegistry` wraps the `AsyncProfiler` singleton and owns the `scopeId → Scope` map
(populated as `scope(name)` mints ids). `takeSnapshot()` runs `dumpScoped,live`, parses the
`id → liveBytes` rows, and assembles the `Map<Scope, Long>` by joining them against that map.
Native only deals in ids; names live entirely in Java.

## Native internals

- **Per-thread scope stack:** native maintains the thread's open-scope stack (push on `enterScope0`,
  pop on `exitScope0`); the top is the current leaf. Natural home: `ThreadLocalData`.
- **One table per scope:** each registered scope owns its own liveness table (weak refs + sizes + a
  private `_last_gc_epoch`). `registerScope0()` allocates the scope's table; the minted id indexes it.
- **Capture at alloc (double-insert):** the existing global `LiveRefs` table is **left untouched**
  and keeps serving plain `live` mode as today. Additionally, when the allocating thread has a leaf
  scope, the same sampled object (weak ref + size) is inserted into that scope's own table. A sample
  inside a scope is recorded twice: once globally (unchanged), once in the scope table.
- **Automatic cleanup (mimic DataDog):** each scope table prunes dead weak refs lazily,
  epoch-guarded by `_gc_id` (walk only when a GC advanced the epoch since the last prune). Triggered
  at `takeSnapshot()` (flush analog) and at `stop`, plus a **forced** prune when a table is full
  before it grows. No periodic/background cleanup.
- **reset:** `resetScope0`/`resetScopes0` drop every entry in the target table(s) and release the
  weak refs, independent of the epoch guard — the user-facing clear, separate from the automatic
  dead-entry prune above.
- **Dump:** for each scope, prune (epoch-guarded) then sum surviving live bytes; emit rows plus the
  `(gcId, timestamp)` header.

## Critical files

- Java API (new): `src/api/one/profiler/ScopeRegistry.java`, `Scope.java`, `LiveSnapshot.java`.
- JNI wiring: `src/javaApi.cpp` + the natives table and dynamic `RegisterNatives` (model on
  `RecordingAPI::registerNatives`).
- Command & flag: `src/arguments.h` / `src/arguments.cpp` (new `scopes` flag + `dumpScoped` token,
  mirror `_live` / `CASE("live")` at arguments.cpp:315); `src/profiler.cpp` dispatch in `runInternal`
  (profiler.cpp:1524), reuse `BufferWriter`.
- Native tracking (add alongside; do not modify `LiveRefs` behavior): `src/objectSampler.cpp`
  (`LiveRefs`, objectSampler.cpp:32-129) untouched, add only the double-insert hook; new per-scope
  liveness table + registry (new file), modeled on `LiveRefs` and DataDog `livenessTracker.cpp`;
  `src/threadLocalData.{h,cpp}` (+ `asprof_thread_local_data`, asprof.h:42) for the per-thread stack.

## Reuse

- Command path: `Arguments::parse` (arguments.cpp:41) → `Profiler::runInternal` (profiler.cpp:1524).
- Return path: `execute0` String return (javaApi.cpp:59) + `BufferWriter` (writer.h).
- JNI registration: `RecordingAPI::registerNatives` + `profiler_natives[]` (javaApi.cpp).
- Liveness building blocks: `LiveRefs` weak-ref + non-null test (objectSampler.cpp), `_gc_id`
  (profiler.cpp:149) with the `_last_gc_id` guard pattern (flightRecorder.cpp:448).

## Comparison reference — DataDog java-profiler (steal good practices)

Track `DataDog/java-profiler`, file `ddprof-lib/src/main/cpp/livenessTracker.cpp`:
- `GarbageCollectionFinish` → `onGC()` only bumps a GC epoch and records heap usage; no major/minor
  classification (confirms our epoch-as-dirty-flag approach).
- `cleanup_table()`: epoch-guarded prune, compacts survivors forward, `DeleteWeakGlobalRef` the dead
  ones; liveness via `IsSameObject(ref, nullptr)`. Triggered at flush, at stop, and forced on
  table-full before resize — never on the GC callback. We mirror this trigger set.
- Their table is a single global; we run one table per scope. Also review their jweak
  overflow / realloc-failure handling.

---

# Deferred

Shared/roll-up attribution (add `scope(name, Mode)` + `registerScope0(int mode)` later), the
per-scope single-value snapshot accessor (a `bytes(Scope)` overload), churn/"all" bytes, confidence
intervals, JFR export of scope data, OpenTelemetry bridge, major-GC-only snapshots, and
virtual-thread carrier-migration correctness.

# Verification (end-to-end)

1. Build: `make` (native lib + `async-profiler.jar`).
2. Functional test (new, JOL ground truth like ballast's `MultiThreadedWorkloadDemo`): two scopes,
   allocate known sizes inside each, retain some and drop others, `System.gc()`, `takeSnapshot()`;
   assert per-scope `bytes()` is in the right ballpark (assert ranges, not exact — sampling is
   approximate); assert `gcId` advances across GCs; assert `reset(scope)` zeroes that scope.
3. Nesting: nested `enter()` attributes allocations to the innermost scope (exclusive).
4. Off-path: with `scopes` absent, no per-scope tracking occurs (plain `live` unchanged, no
   double-insert).
