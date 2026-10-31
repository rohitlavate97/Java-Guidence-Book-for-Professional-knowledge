# Part 7: JVM Deep Dive & Performance Engineering

> **Chapter 7: GC Internals, JIT Compilation, and Profiling**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-GC%20Algorithms%20%26%20JIT%20Tuning-red?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"You cannot tune what you don't understand. Knowing that G1 pauses were 200ms is only the starting point. Knowing why — allocation rate, humongous objects, region sizing — is where performance engineering begins."*

---

## Navigation
[← Previous: Part 6 — Java 8+ Functional Programming](Part6_Chapter6_Java8_Functional.md) | [📚 Master Index](README.md) | [Next: Part 8 — Advanced DSA Mastery →](Part8_Chapter8_Advanced_DSA.md)

---

## Table of Contents
- [7.1 Class Loading — Three Phases](#71-class-loading--three-phases)
  - [ClassLoader Hierarchy Reminder](#classloader-hierarchy-reminder)
- [7.2 Garbage Collection Fundamentals](#72-garbage-collection-fundamentals)
  - [Heap Layout and Object Lifecycle](#heap-layout-and-object-lifecycle)
  - [Minor GC (Young Generation Collection)](#minor-gc-young-generation-collection)
  - [Major GC / Full GC](#major-gc--full-gc)
- [7.3 GC Algorithms](#73-gc-algorithms)
  - [Serial GC (-XX:+UseSerialGC)](#serial-gc--xxuseserialgc)
  - [Parallel GC (-XX:+UseParallelGC, default Java 8)](#parallel-gc--xxuseparallelgc-default-java-8)
  - [G1 GC (-XX:+UseG1GC, default Java 9+)](#g1-gc--xxuseg1gc-default-java-9)
  - [ZGC (-XX:+UseZGC, Java 15+ production-ready)](#zgc--xxusezgc-java-15-production-ready)
  - [Shenandoah (-XX:+UseShenandoahGC)](#shenandoah--xxuseshenandoahgc)
  - [GC Comparison Table](#gc-comparison-table)
- [7.4 GC Tuning Flags Reference](#74-gc-tuning-flags-reference)
- [7.5 JIT Compilation — Tiered Compilation](#75-jit-compilation--tiered-compilation)
- [7.6 Memory Leak Patterns](#76-memory-leak-patterns)
- [7.7 Profiling Tools](#77-profiling-tools)
  - [JFR (Java Flight Recorder)](#jfr-java-flight-recorder)
  - [async-profiler](#async-profiler)
  - [jstat — Live GC Statistics](#jstat--live-gc-statistics)
- [7.8 Production Troubleshooting Case Study](#78-production-troubleshooting-case-study)
  - [Scenario: Payment Service Latency Spikes Every ~2 Minutes](#scenario-payment-service-latency-spikes-every-2-minutes)
- [7.9 MCQ Questions](#79-mcq-questions)
- [7.10 Coding Exercises](#710-coding-exercises)
  - [Exercise 1 — Memory Leak Detection (Heap Dump Analysis)](#exercise-1--memory-leak-detection-heap-dump-analysis)
  - [Exercise 2 — GC Pause Simulation and Measurement](#exercise-2--gc-pause-simulation-and-measurement)
- [7.11 Debugging Scenarios](#711-debugging-scenarios)
  - [Debugging Scenario 1 — Metaspace OOM](#debugging-scenario-1--metaspace-oom)
  - [Debugging Scenario 2 — CPU Spike from JIT Deoptimization](#debugging-scenario-2--cpu-spike-from-jit-deoptimization)
- [7.12 Architecture-Level Interview Question](#712-architecture-level-interview-question)
  - [Diagnostic Steps](#diagnostic-steps)
  - [Response Strategy (Layered)](#response-strategy-layered)
- [Chapter Navigation](#chapter-navigation)

---

## 7.1 Class Loading — Three Phases

```mermaid
flowchart LR
    subgraph Loading["1. Loading"]
        L1["Read .class byte stream
Create java.lang.Class in Metaspace"]
    end
    subgraph Linking["2. Linking"]
        V["Verification
Type safety, stack invariants"]
        P["Preparation
Allocate static fields (defaults)"]
        R["Resolution
Symbolic -> direct addresses"]
        V --> P --> R
    end
    subgraph Initialization["3. Initialization"]
        I1["Execute &lt;clinit&gt;
Run static initializers & assignments"]
    end
    Loading --> Linking --> Initialization
    
    style Loading fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style Linking fill:#fff8e1,stroke:#ffa000,stroke-width:2px;
    style Initialization fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
```

```text
Class lifecycle inside the JVM:

LOADING
  ↓
  ClassLoader reads .class bytes
  Creates java.lang.Class object in Metaspace
  Binary representation stored

LINKING
  ├─ Verification: bytecode safety checks (no stack underflow, type violations)
  ├─ Preparation: allocate static fields, set default values (0/null/false)
  └─ Resolution: symbolic references → direct references (method/field addresses)

INITIALIZATION
  ↓
  Run <clinit> (static initializer block)
  Assign static field values
  Triggered lazily on FIRST active use of the class

Active use triggers initialization:
  - new ClassName()
  - Static field access (not compile-time constant)
  - Static method call
  - Reflection: Class.forName("ClassName")
  - Subclass being initialized
  - JVM main class
```

### ClassLoader Hierarchy Reminder

```text
Bootstrap ClassLoader   ← loads java.*, javax.*, sun.*  (native C++ code)
     ↑
Platform ClassLoader    ← loads javax.*, jdk.* (Java 9+)  (formerly Extension)
     ↑
Application ClassLoader ← loads classpath classes
     ↑
Custom ClassLoader      ← plugin systems, hot-reload, OSGi modules
```

---

## 7.2 Garbage Collection Fundamentals

### Heap Layout and Object Lifecycle

```text
JVM Heap (default layout):

┌─────────────────────────────────────────────────────────┐
│                    YOUNG GENERATION                     │
│  ┌─────────────┐  ┌────────────┐  ┌────────────────┐  │
│  │  Eden Space  │  │ Survivor 0 │  │  Survivor 1    │  │
│  │  (new alloc) │  │ (from)     │  │  (to)          │  │
│  └─────────────┘  └────────────┘  └────────────────┘  │
│  ~70-80% of young                 Survivors: 10-20%    │
│                                                         │
├─────────────────────────────────────────────────────────┤
│                    OLD GENERATION                       │
│  (Objects surviving N minor GCs — default N=15          │
│   Large objects, long-lived caches, static collections) │
└─────────────────────────────────────────────────────────┘
```

### Minor GC (Young Generation Collection)

```text
Trigger: Eden is full (after TLAB allocation)
Duration: 1-50ms (typical)
STW (Stop-The-World): YES — all Java threads pause

Process (Copying algorithm):
1. Mark: find all live objects in Eden + from-Survivor
2. Copy: move live objects to to-Survivor (compacts automatically)
3. Age: increment age counter; if age >= threshold → promote to Old Gen
4. Swap: to-Survivor becomes from-Survivor (the other is now empty)
5. Clear: Eden and old from-Survivor are now empty → allocation continues

Key metrics:
  - Frequency: every 50-500ms under normal load
  - Duration: proportional to number of LIVE objects (not total heap size)
  - Objects die young: 90%+ objects never survive Eden → short GC pause
```

### Major GC / Full GC

```java
Major GC: collects Old Generation
Full GC: Major GC + Young GC + Metaspace

Major GC triggers:
  - Old Gen is full (or at a % threshold, 45% for G1)
  - Concurrent collection cannot keep up with promotion rate
  - System.gc() call (avoid in production)
  - Heap dump request

Full GC is expensive:
  - Mark entire heap: time proportional to live object count
  - STW duration: 500ms to many SECONDS on large heaps
  - Impacts ALL requests during pause
```

---

## 7.3 GC Algorithms

### Serial GC (-XX:+UseSerialGC)

```text
Single-threaded, mark-sweep-compact
Use case: small JVM processes, scripts, embedded
NEVER use in production server applications
-Xmx <= 100MB typical
```

### Parallel GC (-XX:+UseParallelGC, default Java 8)

```text
Young: Multi-threaded copying
Old: Multi-threaded mark-sweep-compact (STW)

Good for: batch processing, throughput-oriented workloads
Bad for: anything requiring consistent response time (pauses: hundreds of ms to seconds)
Tuning flag: -XX:GCTimeRatio=99  (99% time in app, 1% GC — maximize throughput)
             -XX:MaxGCPauseMillis=200 (pause goal, best effort)
```

### G1 GC (-XX:+UseG1GC, default Java 9+)

```java
Heap divided into equal-sized regions (~2048 regions, 1MB-32MB each)
Young: Eden regions + Survivor regions (still generational)
Old: Old regions, Humongous regions (large objects >= 50% of region size)

G1 operation flow:
  Minor GC (Young): STW, copy Eden → Survivors or Old
  Concurrent Marking:
    1. Initial Mark (STW, piggybacks on Minor GC)
    2. Root Region Scan (concurrent)
    3. Concurrent Mark (concurrent — runs with app threads)
    4. Remark (STW, short — finalizes marking)
    5. Cleanup (STW, short — accounting)
  Mixed GC: Young + Old regions with highest garbage
  Full GC fallback: if concurrent GC can't keep up (very bad!)

G1 tuning:
  -XX:MaxGCPauseMillis=200   (soft goal — G1 tries to meet it)
  -XX:G1HeapRegionSize=4M    (if you have many humongous objects)
  -XX:G1HeapWastePercent=5   (acceptable reclaimable space before triggering GC)
  -XX:G1MixedGCCountTarget=8 (spread mixed GC across N cycles)

Humongous objects:
  Objects >= 50% of region size are "humongous" — allocated in contiguous regions
  NOT collected in Minor GC → pile up in Old generation
  RISK: large byte[] arrays (>2MB), large String, large collections
  Fix: tune -XX:G1HeapRegionSize or avoid large allocations
```

### ZGC (-XX:+UseZGC, Java 15+ production-ready)

```text
Concurrent, scalable, sub-millisecond pauses
Heap: 8MB to 16TB
Design goal: max pause < 1ms regardless of heap size

How: All phases (mark, relocate, remap) run CONCURRENTLY with app threads
     Uses colored pointers and load barriers to handle object references
     during relocation

STW phases: only root scanning (~0.5ms even for multi-TB heaps)

Use case: latency-sensitive applications (trading, real-time APIs)
Tradeoff: ~10-20% higher CPU usage vs G1 (concurrent work uses CPU)
Heap: works best with heap > 2GB; overhead significant at small heaps

Java 21: Generational ZGC (default ZGC is now generational)
  -XX:+UseZGC -XX:+ZGenerational
  Better throughput than non-generational ZGC
```

### Shenandoah (-XX:+UseShenandoahGC)

```text
OpenJDK (not in Oracle HotSpot)
Similar goals to ZGC: sub-millisecond pauses
Uses Brooks forwarding pointer for concurrent compaction
Good choice for RedHat-based distributions (included in RHEL JDK)
```

### GC Comparison Table

| | Serial | Parallel | G1 | ZGC | Shenandoah |
|---|---|---|---|---|---|
| Pause goal | N/A | seconds | 10-200ms | < 1ms | < 10ms |
| Concurrency | None | Parallel STW | Concurrent marking | Fully concurrent | Fully concurrent |
| Throughput | Low | High | Medium | Medium | Medium |
| Heap size | Small | Any | Any | 8MB-16TB | Any |
| Java version | All | All | All (default 9+) | Java 11+ | All (OpenJDK) |
| Best for | Single core | Batch jobs | General purpose | Low latency | Low latency |

---

## 7.4 GC Tuning Flags Reference

> [!TIP]
> **Production Baseline Recommendations**  
> 1. Set `-Xms` equal to `-Xmx` to eliminate runtime heap resizing pause penalties.
> 2. Always cap `-XX:MaxMetaspaceSize=512m` to prevent native memory exhaustion from ClassLoader leaks.
> 3. For low-latency microservices with heaps > 16GB, evaluate ZGC (`-XX:+UseZGC`) for sub-millisecond maximum pauses.

```bash
# Heap sizing
-Xms2g              # Initial heap size (set = Xmx to avoid resize pauses)
-Xmx8g              # Maximum heap size
-Xss512k            # Thread stack size (reduces per-thread overhead)
-XX:MetaspaceSize=256m     # Initial metaspace allocation
-XX:MaxMetaspaceSize=512m  # Metaspace ceiling (prevent unlimited growth)

# GC selection
-XX:+UseG1GC
-XX:+UseZGC
-XX:+UseParallelGC
-XX:+UseShenandoahGC

# G1 tuning
-XX:MaxGCPauseMillis=100          # Target pause (soft goal)
-XX:G1HeapRegionSize=4m           # 1, 2, 4, 8, 16, 32 MB
-XX:G1NewSizePercent=20           # Min young generation
-XX:G1MaxNewSizePercent=40        # Max young generation
-XX:ConcGCThreads=4               # Concurrent marking threads

# Logging (Java 9+ -Xlog replaces -verbose:gc)
-Xlog:gc*:gc.log:time,uptime,level,tags
-Xlog:gc+heap=debug               # Heap size before/after each GC
-Xlog:safepoint                   # TTSP (time to safepoint) analysis

# Diagnostics
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/tmp/heap.hprof
-XX:+PrintFlagsFinal              # Print all flags and values at startup
```

---

## 7.5 JIT Compilation — Tiered Compilation

```mermaid
flowchart LR
    Tier0["Tier 0: Interpreter
(Quick start, no compile overhead)"] -->|"Invocation counter > threshold"| Tier13["Tier 1-3: C1 (Client Compiler)
Lightweight optimization + profiling counters"]
    Tier13 -->|"Hot method/loop counters fire"| Tier4["Tier 4: C2 (Server Compiler)
Aggressive inlining, loop unroll, escape analysis"]
    Tier4 -.->|"Speculative deopt (uncommon branch taken)"| Tier0

    style Tier0 fill:#eceff1,stroke:#455a64,stroke-width:2px;
    style Tier13 fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    style Tier4 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
```


```text
Tiered Compilation (default since Java 8):

Tier 0: Interpreter
  All methods start here
  Collects profiling data (branch frequencies, type information)
  ~100ns per bytecode

Tier 1-3: C1 Compiler (Client Compiler)
  Tier 1: Simple JIT, no profiling instrumentation
  Tier 2: JIT, limited profiling
  Tier 3: Full profiling — method invocation counts, edge frequencies
  Triggered at: ~2000 invocations
  Latency: fast compile (~ms), moderate optimization

Tier 4: C2 Compiler (Server Compiler)
  Aggressive optimization using profile data
  Triggered at: ~15000 invocations
  Latency: slower compile (10-100ms), maximum optimization
  Generates highly optimized native code

Key JIT optimizations:
  Inlining: copies callee bytecode into caller (eliminates call overhead)
             -XX:MaxInlineSize=35 (default: inline if callee <= 35 bytecodes)
             -XX:FreqInlineSize=325 (hot method inline threshold)
  
  Loop unrolling: reduces branch overhead for tight loops
  
  Dead code elimination: removes unreachable branches
  
  Devirtualization: if JIT observes only 1 concrete type for interface call,
                    replaces virtual dispatch with direct call (huge win!)
  
  Escape analysis: if object never escapes method, allocate on STACK (no GC)
    -XX:+DoEscapeAnalysis (default: true)
    Example: new StringBuilder() inside method that returns String
             → StringBuilder allocated on stack → zero GC pressure
  
  Scalar replacement: decompose short-lived objects into individual fields
                      stored in CPU registers (no object allocation at all!)
  
  JVM intrinsics: certain methods replaced by hand-optimized assembly
    Arrays.copyOf(), String.hashCode(), Math.sin(), CRC32, SHA
```

---

## 7.6 Memory Leak Patterns

```java
// Leak 1: Static collection accumulating entries
class PermLeakExample {
    // This Map lives forever (static lifetime = JVM lifetime)
    private static final Map<UserId, UserSession> activeSessions = new HashMap<>();
    
    // Sessions added but NEVER removed:
    public void onLogin(UserId id) {
        activeSessions.put(id, new UserSession(id));
    }
    // Missing: onLogout(id) → activeSessions.remove(id)
    // After 24h with 10K users: map has 240K+ entries → OldGen fills → GC thrashing
}
// Fix: weak references or explicit removal
private static final Map<UserId, UserSession> activeSessions = new WeakHashMap<>();

// Leak 2: Inner class holding outer reference
public class DataProcessor {
    private final byte[] largeBuffer = new byte[10 * 1024 * 1024]; // 10MB
    
    // Non-static inner class implicitly holds reference to outer DataProcessor!
    class Callback implements ProcessingCallback {
        @Override
        public void onComplete(Result r) { /* uses some result field */ }
    }
    
    public ProcessingCallback createCallback() {
        return new Callback();  // Returns Callback that keeps DataProcessor alive
    }
}
// Even after DataProcessor is "done", it stays alive if Callback is reachable
// Fix: make Callback static, or pass only what it needs as parameters

// Leak 3: ThreadLocal not removed (see Chapter 5)

// Leak 4: Listener not deregistered
class OrderPublisher {
    private final List<OrderListener> listeners = new ArrayList<>();
    
    public void addListener(OrderListener l) { listeners.add(l); }
    public void removeListener(OrderListener l) { listeners.remove(l); } // often not called!
    
    // If listeners hold references to UI components or request-scoped objects:
    // Those objects stay alive as long as OrderPublisher (usually singleton) is alive
}
// Fix: use WeakReference-based event buses, or ensure removeListener() is always called

// Leak 5: Caches without eviction
class PriceCache {
    // Map grows unboundedly with each unique symbol ever requested
    private final Map<String, BigDecimal> cache = new HashMap<>();
    
    public BigDecimal getPrice(String symbol) {
        return cache.computeIfAbsent(symbol, this::loadPrice);
    }
}
// Fix: use cache with size limit + eviction (Caffeine, LinkedHashMap with LRU eviction)
```

---

## 7.7 Profiling Tools

### JFR (Java Flight Recorder)

```bash
# Start JFR on running process:
jcmd <pid> JFR.start duration=60s filename=/tmp/recording.jfr settings=profile

# Analyze with JMC (Java Mission Control) GUI
# Or programmatically:
jcmd <pid> JFR.dump filename=/tmp/latest.jfr

# JFR captures:
#   - Method profiling (CPU time per method)
#   - Allocation profiling (top allocating methods)
#   - GC events (type, pause duration, cause)
#   - Lock contention (threads waiting for monitors)
#   - File/network IO latency
#   - Class loading events
#   - JIT compilation events
#   - Safepoint statistics

# In code (for custom events):
@Name("payment.processed")
@Label("Payment Processed")
class PaymentEvent extends jdk.jfr.Event {
    @Label("Payment ID") String paymentId;
    @Label("Amount Cents") long amountCents;
    @Label("Result") String result;
}

PaymentEvent event = new PaymentEvent();
event.begin();
try {
    // ... process payment
    event.paymentId = payment.getId();
    event.result = "SUCCESS";
} finally {
    event.commit();  // Emitted to JFR recording
}
```

### async-profiler

```bash
# Best CPU profiler for Java (uses perf_events / dtrace — samples kernel + user)
# Unlike JFR, captures time in NATIVE code too (e.g., GC, JIT compilation)

# Sample CPU for 30 seconds, output flamegraph:
./profiler.sh -d 30 -f flamegraph.html <pid>

# Allocation profiling (find top allocating paths):
./profiler.sh -e alloc -d 30 -f alloc.html <pid>

# Lock profiling (find contended monitors):
./profiler.sh -e lock -d 30 <pid>

# Flame graph reading:
# - Wider bar = more CPU time in that method/callpath
# - Top of stack = method running on CPU
# - Look for wide methods near top that are YOURS (not JDK internals)
```

### jstat — Live GC Statistics

```bash
# Print GC stats every 1 second:
jstat -gcutil <pid> 1000

# Output:
# S0    S1    E     O     M     CCS   YGC  YGCT  FGC  FGCT  GCT
# 0.00  8.24  72.34 30.11 96.23 94.12  47   0.430  0   0.000  0.430

# S0, S1: survivor utilization %
# E: Eden utilization %
# O: Old utilization %  ← Watch this! Growing = potential OOM
# M: Metaspace
# YGC: young GC count,  YGCT: young GC total time
# FGC: full GC count    ← Should be near 0 in healthy apps
# GCT: total GC time

# Watch for:
#   Old gen continuously growing → possible memory leak
#   FGC > 0 every few minutes → serious GC pressure
#   YGCT/YGC > 100ms → young gen too large, or too many live objects
```

---

## 7.8 Production Troubleshooting Case Study

```mermaid
flowchart TD
    Alert["High Latency Spike Detected"] --> Step1["1. Inspect GC Logs
(-Xlog:gc*:gc.log)"]
    Step1 --> CheckGC{"Are GC pauses > SLA?"}
    CheckGC -->|"Yes"| AllocRate["2. Measure Allocation Rate via JFR
Are Eden allocations > 1GB/s?"]
    CheckGC -->|"No"| LockCheck["2. Thread Dump Analysis
Check lock contention & I/O blocks"]
    AllocRate -->|"High Allocations"| Profiler["3. async-profiler -e alloc
Find top allocating code paths"]
    AllocRate -->|"Normal Allocations"| GenSize["3. Tune Region / Gen Sizing
Adjust -XX:G1HeapRegionSize"]

    style Alert fill:#ffebee,stroke:#c62828,stroke-width:2px;
    style Profiler fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
```


### Scenario: Payment Service Latency Spikes Every ~2 Minutes

**Symptoms**: 99th percentile latency spikes to 3-5 seconds every ~2 minutes. Normal latency: 50ms.

**Investigation:**

```bash
# 1. Check GC logs:
grep -i "pause" gc.log | tail -50
# Found: GC(42) Pause Young (G1 Mixed) 1021.456ms → massive pause!

# 2. Look at heap utilization:
jstat -gcutil 12345 1000 | awk '{print NR": "$0}'
# Old gen: 44% → 45% → 44% → 45% (cycling at 45% G1 mixed GC trigger!)
# Young gen: 80% → 85% → 85% → SPIKE: Young GC every 15 seconds

# 3. Check allocation rate:
# JFR: Allocation profiler shows top allocators:
# 45% allocations from: PaymentService.buildReport() → toString() on large collections
# 30% allocations from: JsonSerializer.serialize() → new byte[] per call

# Root cause: 
# High allocation rate (500MB/s!) → Eden fills fast → lots of objects promoted to Old
# Old gen fills to 45% every 2 minutes → G1 Mixed GC kicks in → 1-second pause
```

**Fixes Applied:**

```java
// Fix 1: Cache the built report object (instead of building every request)
class ReportCache {
    private final AtomicReference<CachedReport> cache = new AtomicReference<>();
    
    Report getReport() {
        CachedReport cached = cache.get();
        if (cached != null && !cached.isStale()) return cached.report();
        CachedReport fresh = CachedReport.build();
        cache.set(fresh);
        return fresh.report();
    }
}

// Fix 2: Reuse byte[] buffers for JSON serialization (object pool)
class JsonBufferPool {
    private final ArrayDeque<byte[]> pool = new ArrayDeque<>();
    
    byte[] borrow() {
        synchronized (pool) {
            return pool.isEmpty() ? new byte[8192] : pool.pop();
        }
    }
    
    void returnBuffer(byte[] buf) {
        synchronized (pool) {
            if (pool.size() < 50) pool.push(buf);
        }
    }
}
// Or: Use ThreadLocal<byte[]> for per-thread buffers (no synchronization)

// Result after fixes:
// Allocation rate: 500MB/s → 50MB/s (90% reduction)
// Old Gen growth rate: 45% fill in 2 min → 45% fill in 25 min
// G1 Mixed GC pause: 1021ms → 35ms (G1 has time to run incrementally)
// P99 latency: 3-5s → 55ms
```

---

## 7.9 MCQ Questions

**Q1.** At what phase of class loading are static variables assigned their declared initial values (not zero/null defaults)?

a) Loading  
b) Verification  
c) Preparation  
d) Initialization  

**Answer: d) Initialization** — The `<clinit>` method (static initializer block + static variable assignments) runs during initialization. Preparation only sets defaults (0, null, false).

---

**Q2.** A Java service experiences GC pauses every 2 minutes lasting 2 seconds. GC logs show frequent "G1 Mixed" collections. What is the MOST likely root cause?

a) Metaspace is full  
b) High object allocation rate causing frequent Old Generation promotion  
c) Too many live objects in Eden space  
d) Thread count exceeds available CPU cores  

**Answer: b)** — High allocation rates cause frequent minor GCs, which promote objects to Old Gen. When Old Gen fills, G1 triggers Mixed GC (which collects Old regions). Long Mixed GC pauses indicate many live (or recently-allocated-but-not-yet-dead) objects in Old Gen.

---

**Q3.** Which JIT optimization enables the JVM to allocate short-lived objects on the stack instead of the heap?

a) Dead code elimination  
b) Loop unrolling  
c) Escape analysis  
d) Method inlining  

**Answer: c) Escape analysis** — The JVM analyzes whether an object "escapes" the method (returned, stored in field, passed to other threads). If it doesn't escape, it can be allocated on the stack (or entirely eliminated via scalar replacement).

---

**Q4.** What differentiates ZGC from G1 GC in terms of pause behavior?

a) ZGC has no GC pauses at all  
b) ZGC performs all phases concurrently, resulting in sub-millisecond pauses even for large heaps  
c) ZGC pauses for longer but less frequently  
d) ZGC only pauses during minor GC  

**Answer: b)** — ZGC's key innovation is that all major phases (marking, relocation, remapping) run concurrently with application threads. Only root scanning requires a brief STW pause (~0.5ms regardless of heap size up to 16TB).

---

**Q5.** In G1 GC, what is a "humongous object" and why is it problematic?

a) Object too large to fit in Eden, allocated in Old Gen immediately, missed by Young GC  
b) Object allocated by a high-priority thread, pinned in memory  
c) Object with a huge number of references to other objects  
d) Object that survives more than 15 GC cycles  

**Answer: a)** — Humongous objects (>= 50% of G1 region size) are allocated directly in Old Generation regions. They are NOT collected by Minor GC, so they accumulate and can trigger more frequent and longer Mixed GC cycles. Solution: tune region size or avoid large single allocations.

---

**Q6.** Why should `-Xms` be set equal to `-Xmx` in production?

a) To prevent the JVM from using virtual memory  
b) To avoid heap resize operations (which are STW and can cause latency spikes)  
c) To ensure Metaspace is properly sized  
d) The values must match or the JVM won't start  

**Answer: b)** — When the JVM grows the heap (from Xms toward Xmx), it performs OS memory allocation which can cause brief pauses. Setting `Xms=Xmx` pre-allocates all memory at startup, eliminating heap-resize pauses during production traffic.

---

**Q7.** What does the `-Xss` flag control, and what is the risk of setting it too low?

a) Secondary cache size; too low causes GC to run more frequently  
b) Thread stack size; too low causes `StackOverflowError` for deep call stacks  
c) String pool size; too low causes intern performance degradation  
d) Secondary heap space; too low causes `OutOfMemoryError`  

**Answer: b)** — `-Xss` sets the thread stack size. Too small causes `StackOverflowError` for deep recursive calls or deeply nested call paths. Each active method invocation consumes stack frames. Default is typically 512KB-1MB per thread.

---

**Q8.** Which profiling tool provides the most accurate CPU profiling because it uses OS-level sampling and captures time in native/kernel code?

a) JVisualVM  
b) JFR (Java Flight Recorder)  
c) async-profiler  
d) jstat  

**Answer: c) async-profiler** — It uses `perf_events` (Linux) or `dtrace` (macOS) to sample the entire call stack including native/kernel code. JFR uses safepoint sampling which has safepoint bias (only samples at safe points, missing some hot methods). async-profiler avoids this bias.

---

**Q9.** What is "safepoint bias" in Java profilers that use safepoint-based sampling?

a) Profilers report lower CPU usage than actual at safepoints  
b) Only code that can reach safepoints quickly is sampled, under-representing code in tight native loops  
c) The JVM reports incorrect safepoint times  
d) Safepoints prevent accurate thread stack capture  

**Answer: b)** — Safepoint-based profilers only sample threads at safepoints (places where all thread state is known). Code in tight loops or native methods that never reach safepoints is invisible to these profilers, leading to misleading hotspot analysis.

---

**Q10.** A heap dump shows thousands of `char[]` objects associated with `String` objects in a cache. What is the most effective way to reduce memory?

a) Use `StringBuffer` instead of `String`  
b) Intern all strings with `String.intern()`  
c) Use `byte[]` for string representation directly  
d) Switch the cache key/value to `byte[]` representations and use `Arrays.equals()` for comparison  

**Answer: b) — with caveats.** `String.intern()` deduplicates equal strings to a single instance in the string pool (JVM-managed). This works for reduces for repeated values. Option d is an implementation-specific hack. The canonical JVM solution is enabling G1 String Deduplication (`-XX:+UseStringDeduplication` with G1), which automatically deduplicates `char[]`/`byte[]` backing arrays for equal strings without code changes.

---

## 7.10 Coding Exercises

### Exercise 1 — Memory Leak Detection (Heap Dump Analysis)

```java
// Demonstrate a memory leak and the correct fix using WeakHashMap
import java.lang.ref.*;
import java.util.*;

// Leaky cache:
class LeakySessionCache {
    private static final Map<String, SessionData> cache = new HashMap<>();
    
    public static void store(String sessionId, SessionData data) {
        cache.put(sessionId, data);  // Never evicted!
    }
    
    public static SessionData get(String sessionId) {
        return cache.get(sessionId);
    }
}
// After 10K requests: 10K SessionData objects live in OldGen forever

// Fixed version 1: WeakHashMap (GC can collect values when key has no strong reference)
class WeakSessionCache {
    private static final Map<String, SessionData> cache = new WeakHashMap<>();
    // When sessionId String is no longer referenced → entry is GCed
    // Suitable if sessionId is a key held by request scope
    
    synchronized static void store(String sessionId, SessionData data) {
        cache.put(sessionId, data);
    }
    synchronized static SessionData get(String sessionId) {
        return cache.get(sessionId);
    }
}

// Fixed version 2: Explicit TTL-based eviction
class TTLSessionCache {
    private record Entry(SessionData data, long expiresAt) {}
    private final ConcurrentHashMap<String, Entry> cache = new ConcurrentHashMap<>();
    private final ScheduledExecutorService cleaner = Executors.newSingleThreadScheduledExecutor();
    
    TTLSessionCache() {
        cleaner.scheduleAtFixedRate(this::evictExpired, 5, 5, TimeUnit.MINUTES);
    }
    
    void store(String id, SessionData data, Duration ttl) {
        cache.put(id, new Entry(data, System.currentTimeMillis() + ttl.toMillis()));
    }
    
    Optional<SessionData> get(String id) {
        Entry e = cache.get(id);
        if (e == null || System.currentTimeMillis() > e.expiresAt()) {
            cache.remove(id);
            return Optional.empty();
        }
        return Optional.of(e.data());
    }
    
    private void evictExpired() {
        long now = System.currentTimeMillis();
        cache.entrySet().removeIf(e -> now > e.getValue().expiresAt());
    }
}
```

### Exercise 2 — GC Pause Simulation and Measurement

```java
// Measure GC pause impact on request latency
class GCPauseExperiment {
    
    // Simulate high allocation rate (causes frequent young GC)
    static void simulateHighAllocation(Duration duration) throws InterruptedException {
        long deadline = System.nanoTime() + duration.toNanos();
        List<byte[]> promoted = new ArrayList<>();
        
        while (System.nanoTime() < deadline) {
            // Allocate short-lived objects (most die → good for GC)
            for (int i = 0; i < 10_000; i++) {
                byte[] shortLived = new byte[1024];
                // Not stored → GCed in next minor GC
            }
            
            // Simulate occasional long-lived objects (promoted to Old Gen)
            if (System.nanoTime() % 100 == 0) {
                promoted.add(new byte[100 * 1024]);
                if (promoted.size() > 500) promoted.subList(0, 100).clear();
            }
        }
    }
    
    // Measure latency percentiles under GC pressure
    static void measureLatency(int iterations) {
        long[] latencies = new long[iterations];
        
        for (int i = 0; i < iterations; i++) {
            long start = System.nanoTime();
            // Simulate request processing:
            processRequest();
            latencies[i] = System.nanoTime() - start;
        }
        
        Arrays.sort(latencies);
        System.out.printf("P50: %dms%n", latencies[(int)(0.5 * iterations)] / 1_000_000);
        System.out.printf("P95: %dms%n", latencies[(int)(0.95 * iterations)] / 1_000_000);
        System.out.printf("P99: %dms%n", latencies[(int)(0.99 * iterations)] / 1_000_000);
        System.out.printf("Max: %dms%n", latencies[iterations - 1] / 1_000_000);
    }
    
    private static void processRequest() {
        // Simulate work
        try { Thread.sleep(5); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

---

## 7.11 Debugging Scenarios

### Debugging Scenario 1 — Metaspace OOM

> [!CAUTION]
> **Dynamic Proxy / Scripting Engine Leaks**  
> Frameworks generating dynamic classes (CGLIB, Groovy, ByteBuddy) will cause `java.lang.OutOfMemoryError: Metaspace` if custom ClassLoaders remain referenced by static roots or thread pools.

**Symptoms**: Service crashes with `java.lang.OutOfMemoryError: Metaspace` after running 2-3 hours.

**Investigation**:
```bash
# Check metaspace usage over time:
jstat -gcmetacapacity <pid> 5000
# MCMX: max metaspace; MC: current metaspace
# Output shows creeping growth: 50MB → 150MB → 299MB → OOM

# Heap dump analysis shows:
# Many Class objects with names like "com.example.$Proxy1234", "$$EnhancerBySpringCGLib$$abc123"
# 1000 unique class definitions for the same source class

# Root cause: Groovy/BeanShell/Dynamic proxy generation leak
# Each new Groovy script execution generates a new ClassLoader + classes
# ClassLoaders without strong references SHOULD be GCed...
# But: GroovyShell holds a reference to GroovyClassLoader which holds all generated classes
```

**Fix**:
```java
// Broken: creates new GroovyShell per request
class ScriptRunner {
    public Object runScript(String script) {
        GroovyShell shell = new GroovyShell();  // New classloader per request!
        return shell.evaluate(script);  // Class loaded into new CL, never GCed
    }
}

// Fixed: cache compiled scripts; reuse GroovyShell
class ScriptRunner {
    private final GroovyShell shell = new GroovyShell();  // Single instance
    private final Map<String, Script> cache = new ConcurrentHashMap<>();
    
    public Object runScript(String scriptSource) {
        Script script = cache.computeIfAbsent(scriptSource, shell::parse);
        return script.run();
    }
    
    // Limit cache size to prevent unbounded growth:
    // Use Caffeine.newBuilder().maximumSize(500).build() for production
}
```

---

### Debugging Scenario 2 — CPU Spike from JIT Deoptimization

**Symptoms**: Service runs fine for 10 minutes, then CPU spikes from 30% to 90% for 30 seconds. Latency 5x during spike. Repeats.

**Investigation**:
```bash
# JFR recording shows:
# Compiler.deoptimization events: 50,000 per second during spike
# Trigger: "class_unloading" and "unstable_if"

# GC log shows: Full GC every 10 minutes!
# Full GC triggers class unloading
# Class unloading invalidates JIT-compiled code that referenced those classes
# JVM falls back to interpreter for ALL previously compiled paths
# Warm-up period (re-JIT to Tier 4) takes 30 seconds → CPU spike + latency delay
```

**Fix**:
```bash
# 1. Prevent Full GC to prevent class unloading cascade:
-XX:+DisableExplicitGC              # Ignore System.gc() calls
-Xms=Xmx                           # Pre-size heap, prevent resize
-XX:MaxGCPauseMillis=100           # Help G1 avoid mixed GC building up
-XX:G1HeapWastePercent=10          # Allow more waste before mixed GC

# 2. If class unloading is the issue, pin system ClassLoader classes:
-XX:+ClassUnloadingWithConcurrentMark  # Default false; safer unloading timing

# 3. Add startup warm-up:
# Hit representative endpoints before opening to traffic (warm up JIT caches)
```

---

## 7.12 Architecture-Level Interview Question

**Question:**

> *"Your FinTech payment service runs on JVM with G1 GC. Under sustained load of 50,000 TPS, GC pauses have grown from 20ms to 800ms over 6 hours, and eventually cause OOM. Walk through your diagnostic approach and what solutions you would apply at each layer."*

**Model Answer:**

### Diagnostic Steps

```bash
# Step 1: GC log analysis
grep "GC pause" gc.log | awk '{print $5}' | sort -n | tail -20
# See pause trend and frequency

# Step 2: Allocation rate
jstat -gcutil <pid> 1000 10
# Is Eden filling faster over time? Old gen growing?

# Step 3: Heap dump (if OOM)
jmap -dump:format=b,file=heap.hprof <pid>
# Open in Eclipse MAT: find top retained objects, suspicious growing collections

# Step 4: Allocation profiling
./async-profiler.sh -e alloc -d 60 <pid>
# Find top 3 allocation sites — those are the optimization targets
```

### Response Strategy (Layered)

| Layer | Finding | Fix |
|---|---|---|
| GC tuning | G1 triggering Mixed GC too early | `-XX:G1HeapWastePercent=15`, more region size |
| Memory leak | `priceCache: HashMap` growing without eviction | Switch to Caffeine with size limit |
| Object allocation | `JsonSerializer` creating `byte[]` per call | ThreadLocal byte[] buffers |
| Data structure | `ArrayList<String>` for price history (boxing) | `long[]` with ring buffer |
| Architecture | Storing raw objects in cache | Cache DTOs (smaller objects) or compressed byte representation |
| JVM sizing | Heap 4GB, Old Gen fills in 6h | Increase Xmx, or reduce object retention time |

The root cause is almost always object retention (things living longer than necessary) combined with a high allocation rate. Fix retention first, then tune GC parameters.

---

## Chapter Navigation

| [← Part 6: Java 8+ Functional Programming](Part6_Chapter6_Java8_Functional.md) | [Master Index (README)](README.md) | [Part 8: Advanced DSA Mastery →](Part8_Chapter8_Advanced_DSA.md) |
|:---:|:---:|:---:|
| ⚡ **Lambdas, Streams & invokedynamic** | 📚 **Curriculum Portal** | 🧮 **Pattern-First DSA** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
