# Part 5: Concurrency & Parallelism (Deep Internals)

> **Chapter 5: Concurrency — Mastering Threads, Locks, and Async Systems**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-JMM%20%26%20Lock--Free%20Concurrency-darkred?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Concurrency bugs are the hardest to find and the most expensive to fix. They don't fail every time—they fail at 3 AM under peak load, in ways that look nothing like the root cause."*

---

## Navigation
[← Previous: Part 4 — Exception Handling](Part4_Chapter4_Exception_Handling.md) | [📚 Master Index](README.md) | [Next: Part 6 — Java 8+ Functional Programming →](Part6_Chapter6_Java8_Functional.md)

---

## Table of Contents
- [5.1 Thread Lifecycle — What the JVM Does](#51-thread-lifecycle--what-the-jvm-does)
  - [Creating Threads](#creating-threads)
- [5.2 Java Memory Model and Happens-Before](#52-java-memory-model-and-happens-before)
  - [The visibility Problem](#the-visibility-problem)
  - [volatile — The Visibility Guarantee](#volatile--the-visibility-guarantee)
  - [Happens-Before Rules (JMM)](#happens-before-rules-jmm)
- [5.3 synchronized — Monitor Locks](#53-synchronized--monitor-locks)
  - [Synchronization Gotchas](#synchronization-gotchas)
- [5.4 Lock Interface — Beyond synchronized](#54-lock-interface--beyond-synchronized)
  - [ReadWriteLock — Concurrency for Read-Heavy Workloads](#readwritelock--concurrency-for-read-heavy-workloads)
- [5.5 Executor Framework — Production Thread Pool Design](#55-executor-framework--production-thread-pool-design)
  - [Threading Models for Different Use Cases](#threading-models-for-different-use-cases)
- [5.6 CompletableFuture — Async Programming](#56-completablefuture--async-programming)
  - [CompletableFuture Pitfalls](#completablefuture-pitfalls)
- [5.7 Producer-Consumer Pattern](#57-producer-consumer-pattern)
- [5.8 Deadlock, Livelock, and Starvation](#58-deadlock-livelock-and-starvation)
  - [Deadlock — The Classic](#deadlock--the-classic)
  - [Detecting Deadlocks in Production](#detecting-deadlocks-in-production)
  - [Race Condition — Check-Then-Act](#race-condition--check-then-act)
  - [False Sharing — The Hidden Performance Killer](#false-sharing--the-hidden-performance-killer)
- [5.9 Concurrent Collections](#59-concurrent-collections)
- [5.10 Parallel Sorting](#510-parallel-sorting)
- [5.11 ForkJoinPool Internals](#511-forkjoinpool-internals)
- [5.12 Staff Engineer Perspective](#512-staff-engineer-perspective)
  - [Real-World Concurrency Bugs](#real-world-concurrency-bugs)
  - [Performance Trade-offs](#performance-trade-offs)
- [5.13 MCQ Questions](#513-mcq-questions)
- [5.14 Coding Exercises](#514-coding-exercises)
  - [Exercise 1 — Thread-Safe Singleton (3 Patterns)](#exercise-1--thread-safe-singleton-3-patterns)
  - [Exercise 2 — Concurrent Cache](#exercise-2--concurrent-cache)
  - [Exercise 3 — Parallel Log Analyzer](#exercise-3--parallel-log-analyzer)
- [5.15 Debugging Scenarios](#515-debugging-scenarios)
  - [Debugging Scenario 1 — Thread Pool Starvation](#debugging-scenario-1--thread-pool-starvation)
  - [Debugging Scenario 2 — Memory Leak from ThreadLocal](#debugging-scenario-2--memory-leak-from-threadlocal)
- [5.16 Architecture-Level Interview Question](#516-architecture-level-interview-question)
  - [Local (Per-Node) Token Bucket](#local-per-node-token-bucket)
  - [Distributed Coordination](#distributed-coordination)
  - [Data Structure Choices](#data-structure-choices)
  - [Latency Budget: <1ms](#latency-budget-1ms)
- [Chapter Navigation](#chapter-navigation)

---

## 5.1 Thread Lifecycle — What the JVM Does

```mermaid
stateDiagram-v2
    [*] --> NEW : Thread Instantiation
    NEW --> RUNNABLE : thread.start()
    RUNNABLE --> BLOCKED : Waiting for synchronized monitor lock
    BLOCKED --> RUNNABLE : Monitor acquired
    RUNNABLE --> WAITING : Object.wait() / Thread.join() / LockSupport.park()
    WAITING --> RUNNABLE : Object.notify() / LockSupport.unpark()
    RUNNABLE --> TIMED_WAITING : Thread.sleep(ms) / wait(ms) / parkNanos()
    TIMED_WAITING --> RUNNABLE : Timer expired / notify()
    RUNNABLE --> TERMINATED : run() completes normally or throws Exception
    TERMINATED --> [*]
```

```text
Thread states (java.lang.Thread.State):

NEW → Start not called
  ↓ thread.start()
RUNNABLE → Can run (may be waiting for CPU)
  ↓ blocked on synchronized
BLOCKED → Waiting for monitor lock
  ↓ wait() / sleep() / join()
WAITING → Indefinitely waiting (no timeout)
  ↓ wait(timeout) / sleep(ms) / join(timeout)
TIMED_WAITING → Waiting with timeout
  ↓ notify() / interrupt() / timeout expiry
  → back to RUNNABLE
  ↓ run() completes
TERMINATED → Thread is done

OS thread mapping (platform threads):
  Java thread = OS thread (1:1 mapping pre-Java 21)
  Context switch cost: ~1-10 microseconds
  Each thread: default 512KB-1MB stack
  Typical JVM: 200-500 threads max before thrashing
  
Java 21 Virtual Threads (Project Loom):
  Java virtual thread = mapped to pool of OS threads (M:N mapping)
  Millions of virtual threads possible
  Stack: dynamically sized (starts at ~200 bytes)
  Blocking operation: virtual thread unmounts from OS thread
  OS thread reused by another virtual thread immediately
```

### Creating Threads

```java
// Method 1: Extending Thread (avoid — couples task to thread mechanism)
class WorkerThread extends Thread {
    @Override
    public void run() {
        processWork();
    }
}

// Method 2: Runnable (better — separates task from thread)
Thread t = new Thread(() -> processWork());
t.start();

// Method 3: Thread factory (for named threads — critical for debugging)
ThreadFactory factory = Thread.ofPlatform()
    .name("payment-processor-", 1)
    .daemon(false)
    .factory();
Thread worker = factory.newThread(() -> processWork());

// Method 4: ExecutorService (production standard)
ExecutorService executor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors(),
    new ThreadFactoryBuilder().setNameFormat("payment-worker-%d").build()
);
executor.submit(() -> processPayment(payment));

// Method 5: Virtual Threads (Java 21+)
try (ExecutorService vExecutor = Executors.newVirtualThreadPerTaskExecutor()) {
    vExecutor.submit(() -> callExternalAPI());  // No blocking concern
}
```

---

## 5.2 Java Memory Model and Happens-Before

The Java Memory Model (JMM) defines when one thread's writes are **visible** to another thread. Without understanding this, shared-state code is broken by definition.

### The visibility Problem

```mermaid
flowchart TB
    subgraph Cores["CPU Hardware Cores"]
        subgraph Core1["CPU Core 1"]
            L1_1["L1/L2 Cache"]
            Reg1["Store Buffer"]
        end
        subgraph Core2["CPU Core 2"]
            L1_2["L1/L2 Cache"]
            Reg2["Store Buffer"]
        end
    end
    subgraph RAM["Main Memory (RAM)"]
        SharedVar["Shared Variables in Heap"]
    end
    Reg1 --> L1_1
    Reg2 --> L1_2
    L1_1 -.->|"volatile write: emits StoreLoad barrier"| RAM
    RAM -.->|"volatile read: flushes cache & reloads"| L1_2
    
    style Cores fill:#fbe9e7,stroke:#d84315,stroke-width:2px;
    style RAM fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
```


```java
// WITHOUT synchronization: broken
class SharedFlag {
    boolean ready = false;    // Not volatile!
    int value = 0;
    
    // Thread 1:
    void writer() {
        value = 42;
        ready = true;  // Write to ready
    }
    
    // Thread 2:
    void reader() {
        while (!ready) {}   // May loop forever!
        System.out.println(value);  // May print 0 even if ready==true!
    }
}
// Why? JIT compiler and CPU may reorder writes. Thread 2's cache may not see Thread 1's writes.
```

### volatile — The Visibility Guarantee

```java
class SharedFlag {
    volatile boolean ready = false;  // volatile guarantees visibility
    int value = 0;
    
    void writer() {
        value = 42;         // Write to value
        ready = true;       // volatile write to ready
        // JMM: volatile write creates happens-before edge
        // Everything BEFORE this volatile write is visible to any thread
        // that reads true from ready
    }
    
    void reader() {
        while (!ready) {}   // volatile read
        // JMM: volatile read synchronizes with the corresponding volatile write
        // value == 42 is GUARANTEED to be visible here
        System.out.println(value);   // Guaranteed: 42
    }
}
```

### Happens-Before Rules (JMM)

```text
A happens-before B means: Thread B is guaranteed to see all writes by Thread A that
happened before the HB edge.

HB rules:
1. Program order: Within a thread, each statement HB the next statement
2. Monitor lock: Unlock HB all subsequent locks on the same monitor
3. Volatile write: Volatile write HB all subsequent volatile reads of that field
4. Thread start: Thread.start() HB all actions in started thread
5. Thread join: All actions in a thread HB Thread.join() returning
6. Transitivity: If A HB B and B HB C, then A HB C

Common bug: assuming HB without any of these rules:
    Thread 1: field = value;    // write
    Thread 2: read(field);      // concurrent read — NO HB guarantee → data race
```

---

## 5.3 synchronized — Monitor Locks

```java
// Object monitor: every Java object has a monitor (mutex)
// synchronized(obj) acquires obj's monitor

class Counter {
    private int count = 0;
    
    // synchronized on 'this' — entire method body is critical section
    public synchronized void increment() {
        count++;  // count++ is NOT atomic: read + increment + write (3 ops)
        // Without synchronization: race condition between the 3 ops
    }
    
    public synchronized int get() {
        return count;
    }
}

// Block synchronization (finer-grained than method sync):
class PaymentProcessor {
    private final Object lock = new Object();  // Dedicated lock object
    private int pendingCount = 0;
    
    public void processPayment(Payment p) {
        // Do non-critical work outside lock
        validatePayment(p);
        enrichPayment(p);
        
        synchronized (lock) {  // Only lock for the critical section
            pendingCount++;     // Minimal time holding lock
        }
        
        // More non-critical work outside lock
        persistPayment(p);
    }
}
```

### Synchronization Gotchas

```java
// Gotcha 1: Synchronizing on wrong object
class BrokenSync {
    private Integer counter = 0;
    
    public void increment() {
        synchronized (counter) {  // BUG: Integer is autoboxed! counter object changes!
            counter++;
            // Autoboxing creates a new Integer on each increment
            // You're locking a different object each time — NOT thread-safe!
        }
    }
}

// Fix: synchronize on 'this' or a dedicated final lock object
class CorrectSync {
    private final Object lock = new Object();
    private int counter = 0;
    
    public void increment() {
        synchronized (lock) {
            counter++;
        }
    }
}

// Gotcha 2: Double-checked locking (broken without volatile)
class BrokenSingleton {
    private static BrokenSingleton instance;
    
    public static BrokenSingleton getInstance() {
        if (instance == null) {
            synchronized (BrokenSingleton.class) {
                if (instance == null) {
                    instance = new BrokenSingleton();
                    // BUG: JIT may reorder: assign reference BEFORE constructor completes
                    // Thread 2 may see non-null instance but partially constructed object!
                }
            }
        }
        return instance;
    }
}

// Fix: volatile prevents reordering
class CorrectSingleton {
    private volatile static CorrectSingleton instance;  // volatile!
    
    public static CorrectSingleton getInstance() {
        if (instance == null) {
            synchronized (CorrectSingleton.class) {
                if (instance == null) {
                    instance = new CorrectSingleton();
                }
            }
        }
        return instance;
    }
}

// Best: use static initialization (JVM guarantees class loading is synchronized)
class BestSingleton {
    private BestSingleton() {}
    
    private static class Holder {
        private static final BestSingleton INSTANCE = new BestSingleton();
    }
    
    public static BestSingleton getInstance() {
        return Holder.INSTANCE;  // Thread-safe by class loading semantics
    }
}
```

---

## 5.4 Lock Interface — Beyond synchronized

`java.util.concurrent.locks.Lock` provides more capabilities than `synchronized`:

```java
// ReentrantLock: same semantics as synchronized + more control
class AdvancedCounter {
    private final ReentrantLock lock = new ReentrantLock();
    private int count = 0;
    
    // tryLock: non-blocking attempt
    public boolean tryIncrement() {
        if (lock.tryLock()) {
            try {
                count++;
                return true;
            } finally {
                lock.unlock();  // ALWAYS unlock in finally!
            }
        }
        return false;  // Could not acquire lock
    }
    
    // tryLock with timeout
    public boolean tryIncrementWithTimeout(long timeout, TimeUnit unit) throws InterruptedException {
        if (lock.tryLock(timeout, unit)) {
            try {
                count++;
                return true;
            } finally {
                lock.unlock();
            }
        }
        return false;
    }
    
    // lockInterruptibly: allows interrupt to cancel lock wait
    public void interruptibleIncrement() throws InterruptedException {
        lock.lockInterruptibly();  // Can be interrupted while waiting for lock
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }
}
```

### ReadWriteLock — Concurrency for Read-Heavy Workloads

```java
class CachedPriceService {
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock readLock = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();
    
    private Map<String, BigDecimal> priceCache = new HashMap<>();
    
    // Multiple readers can hold readLock simultaneously
    public BigDecimal getPrice(String symbol) {
        readLock.lock();
        try {
            return priceCache.get(symbol);
        } finally {
            readLock.unlock();
        }
    }
    
    // writeLock is exclusive: no readers or writers during write
    public void updatePrice(String symbol, BigDecimal price) {
        writeLock.lock();
        try {
            priceCache.put(symbol, price);
        } finally {
            writeLock.unlock();
        }
    }
}
// Benefit: 10K read operations can proceed concurrently
// Only blocks during write (typically rare — price updates: a few hundred/sec)

// Java 8+: StampedLock (optimistic locking — even better for read-heavy)
class OptimisticPriceService {
    private final StampedLock sl = new StampedLock();
    private BigDecimal price = BigDecimal.ZERO;
    
    public BigDecimal readPrice() {
        long stamp = sl.tryOptimisticRead();  // Non-blocking!
        BigDecimal p = this.price;
        
        if (!sl.validate(stamp)) {  // Was there a write during our read?
            // Fallback to read lock
            stamp = sl.readLock();
            try {
                p = this.price;
            } finally {
                sl.unlockRead(stamp);
            }
        }
        return p;
    }
    
    public void updatePrice(BigDecimal newPrice) {
        long stamp = sl.writeLock();
        try {
            this.price = newPrice;
        } finally {
            sl.unlockWrite(stamp);
        }
    }
}
// Optimistic read: no lock acquired → zero contention under normal conditions
// Only falls back to locked read if a write occurred during reading
```

---

## 5.5 Executor Framework — Production Thread Pool Design

```mermaid
flowchart TD
    Task["Task Submitted
executor.execute(task)"] --> CoreCheck{"Active Threads
< corePoolSize?"}
    CoreCheck -->|"Yes"| CreateCore["Spawn new Core Thread
Execute task immediately"]
    CoreCheck -->|"No"| QueueCheck{"Is workQueue full?"}
    QueueCheck -->|"No (Capacity available)"| Enqueue["Enqueue into workQueue
(BlockingQueue)"]
    QueueCheck -->|"Yes (Queue saturated)"| MaxCheck{"Active Threads
< maximumPoolSize?"}
    MaxCheck -->|"Yes"| CreateNonCore["Spawn Non-Core Thread
Execute task immediately"]
    MaxCheck -->|"No (Max threads reached)"| Reject["RejectedExecutionHandler
(Abort / CallerRuns / Discard)"]

    style Task fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style CreateCore fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style Enqueue fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    style Reject fill:#ffebee,stroke:#c62828,stroke-width:2px;
```


```java
// DON'T use Executors factory methods in production (unbounded queues, no rejection policy)
// Executors.newCachedThreadPool() → unbounded threads → OOM under load
// Executors.newFixedThreadPool(n) → unbounded queue → OOM under sustained overload

// DO configure ThreadPoolExecutor directly:
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    10,                              // corePoolSize: always-alive threads
    50,                              // maximumPoolSize: burst capacity
    30, TimeUnit.SECONDS,            // keepAliveTime: kill excess threads after idle
    new ArrayBlockingQueue<>(1000),  // bounded queue: backpressure
    new ThreadFactory() {
        private final AtomicInteger count = new AtomicInteger(1);
        @Override
        public Thread newThread(Runnable r) {
            Thread t = new Thread(r, "payment-worker-" + count.getAndIncrement());
            t.setDaemon(false);
            return t;
        }
    },
    new ThreadPoolExecutor.CallerRunsPolicy()  // Rejection: caller thread runs task
    // Alternatives: AbortPolicy (throw), DiscardPolicy (drop), DiscardOldestPolicy
);

// CallerRunsPolicy: provides natural backpressure — if pool is full, caller is slowed
// Abort policy: throws RejectedExecutionException — caller must handle
// DiscardPolicy: silently drops tasks — use only if task loss is acceptable
```

### Threading Models for Different Use Cases

```java
// CPU-bound work: fixed pool = #processors
// (More threads won't help — CPUs are the bottleneck)
ExecutorService cpuBound = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors()
);

// IO-bound work (DB, HTTP): more threads, they'll block most of the time
// Rule: if average blocking time = 80%, you can have 5x CPU count threads
ExecutorService ioBound = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors() * 5
);

// Mixed workloads: consider Java 21 virtual threads
ExecutorService mixed = Executors.newVirtualThreadPerTaskExecutor();
// Virtual threads don't block OS threads when doing IO
// Thousands can run concurrently without thrashing
```

---

## 5.6 CompletableFuture — Async Programming

```java
// Basic async operation
CompletableFuture<Payment> future = CompletableFuture.supplyAsync(
    () -> fetchPaymentFromDB(paymentId),
    executor  // Always specify executor — default uses ForkJoinPool.commonPool()
);

// Chain transformations
CompletableFuture<PaymentResult> result = future
    .thenApplyAsync(payment -> enrichWithFraudScore(payment), fraudExecutor)
    .thenApplyAsync(payment -> processWithGateway(payment), gatewayExecutor)
    .exceptionally(ex -> {
        log.error("Payment processing failed", ex);
        return PaymentResult.failure("PROCESSING_ERROR", ex.getMessage(), false);
    });

// Combine multiple futures
CompletableFuture<FraudScore> fraudFuture = 
    CompletableFuture.supplyAsync(() -> checkFraud(payment));
CompletableFuture<CreditScore> creditFuture = 
    CompletableFuture.supplyAsync(() -> checkCredit(payment));

// Run fraud and credit checks in parallel
CompletableFuture<PaymentDecision> decision = fraudFuture.thenCombineAsync(
    creditFuture,
    (fraud, credit) -> makeDecision(payment, fraud, credit)
);

// Wait for any of multiple options
CompletableFuture<PriceQuote> fastest = CompletableFuture.anyOf(
    CompletableFuture.supplyAsync(() -> getBrookerA().quote(symbol)),
    CompletableFuture.supplyAsync(() -> getBrookerB().quote(symbol)),
    CompletableFuture.supplyAsync(() -> getBrookerC().quote(symbol))
).thenApply(result -> (PriceQuote) result);  // First to respond wins

// Wait for all
CompletableFuture<Void> allDone = CompletableFuture.allOf(
    notifyEmail, notifySMS, notifyPush
);
allDone.join();  // Block until all notifications sent
```

### CompletableFuture Pitfalls

> [!WARNING]
> **Production Thread Exhaustion Risk**  
> `CompletableFuture` methods without an explicit `Executor` parameter (e.g. `supplyAsync(task)`) run on the shared `ForkJoinPool.commonPool()`. If tasks perform blocking I/O (database queries, external HTTP calls), the common pool threads quickly become saturated, grinding all asynchronous processing and parallel streams across the entire JVM to a complete halt! Always pass a dedicated I/O thread pool.

```java
// Pitfall 1: Default ForkJoinPool.commonPool() for IO
CompletableFuture.supplyAsync(() -> callSlowExternalAPI())
// Uses common pool (shared with parallel streams)
// If this blocks, it starves other async operations + parallel streams
// FIX: always provide custom executor for IO operations

// Pitfall 2: Exception handling
CompletableFuture<String> f = CompletableFuture.supplyAsync(() -> {
    throw new RuntimeException("error");
});
f.thenApply(s -> s.toUpperCase());  // This stage still executes!
// But chain gets "completed exceptionally"
// exceptionally() converts exception back to result
// handle() handles both success and exception

// Pitfall 3: join() vs get()
String result = future.join();   // Throws CompletionException (unchecked)
String result2 = future.get();   // Throws InterruptedException + ExecutionException (checked)
// In production: use join() for async chains, get(timeout) for bounded waits

// Pitfall 4: Exception in thenApply swallowed
future
    .thenApply(this::process)
    // if process() throws, next stage is skipped but no error visible unless handled
    .exceptionally(ex -> {
        log.error("Processing failed", ex);
        return defaultValue;
    });
```

---

## 5.7 Producer-Consumer Pattern

```java
// Classic Producer-Consumer with ArrayBlockingQueue
class PaymentPipeline {
    private final BlockingQueue<Payment> queue = new ArrayBlockingQueue<>(1000);
    private volatile boolean running = true;
    
    // Producer
    class PaymentProducer implements Runnable {
        @Override
        public void run() {
            while (running) {
                try {
                    Payment payment = fetchNextPayment();
                    if (payment != null) {
                        queue.put(payment);  // Blocks if queue is full (backpressure)
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
        }
    }
    
    // Consumer
    class PaymentConsumer implements Runnable {
        @Override
        public void run() {
            while (running || !queue.isEmpty()) {
                try {
                    Payment payment = queue.poll(100, TimeUnit.MILLISECONDS);
                    if (payment != null) {
                        processPayment(payment);
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
        }
    }
    
    public void start(int producerCount, int consumerCount) {
        ExecutorService producerPool = Executors.newFixedThreadPool(producerCount);
        ExecutorService consumerPool = Executors.newFixedThreadPool(consumerCount);
        
        for (int i = 0; i < producerCount; i++) producerPool.submit(new PaymentProducer());
        for (int i = 0; i < consumerCount; i++) consumerPool.submit(new PaymentConsumer());
    }
    
    public void shutdown() {
        running = false;
        // Consumers drain remaining items before stopping
    }
}
```

---

## 5.8 Deadlock, Livelock, and Starvation

### Deadlock — The Classic

```java
// Deadlock: two threads, each holding a lock the other wants
class DeadlockExample {
    private final Object lockA = new Object();
    private final Object lockB = new Object();
    
    void methodA() {
        synchronized (lockA) {
            System.out.println("Thread 1: holding lockA, waiting for lockB");
            synchronized (lockB) {  // Thread 1 waits here
                // do work
            }
        }
    }
    
    void methodB() {
        synchronized (lockB) {
            System.out.println("Thread 2: holding lockB, waiting for lockA");
            synchronized (lockA) {  // Thread 2 waits here
                // do work
            }
        }
    }
    // Thread 1 holds lockA, waits for lockB
    // Thread 2 holds lockB, waits for lockA
    // → DEADLOCK: neither can proceed
}

// Prevention: consistent lock ordering
// Always acquire locks in alphabetical/defined order
void safeMethod() {
    synchronized (lockA) {      // Always acquire A before B
        synchronized (lockB) {  // Both methods use A→B order
            // do work
        }
    }
}

// Prevention: timeouts with tryLock
boolean acquireWithTimeout(Lock first, Lock second) throws InterruptedException {
    while (true) {
        if (first.tryLock(100, TimeUnit.MILLISECONDS)) {
            try {
                if (second.tryLock(100, TimeUnit.MILLISECONDS)) {
                    try {
                        return true; // Both acquired
                    } catch (Exception e) {
                        second.unlock();
                        throw e;
                    }
                }
            } finally {
                first.unlock();
            }
        }
        Thread.sleep(50 + (long)(Math.random() * 50)); // Random backoff
    }
}
```

### Detecting Deadlocks in Production

```bash
# Thread dump analysis:
jstack <pid>  # Print all thread stacks

# Look for:
# "Found one Java-level deadlock:"
# "Thread 1" waiting for lock held by "Thread 2"
# "Thread 2" waiting for lock held by "Thread 1"

# Programmatic detection (via MXBean):
ThreadMXBean tmxb = ManagementFactory.getThreadMXBean();
long[] deadlockedIds = tmxb.findDeadlockedThreads();
if (deadlockedIds != null) {
    ThreadInfo[] infos = tmxb.getThreadInfo(deadlockedIds, true, true);
    for (ThreadInfo info : infos) {
        System.err.println("Deadlocked: " + info.getThreadName());
        System.err.println("Waiting for: " + info.getLockName());
        System.err.println("Held by: " + info.getLockOwnerName());
    }
}
```

### Race Condition — Check-Then-Act

```java
// Race condition: classic check-then-act
class RaceyBalance {
    private BigDecimal balance = new BigDecimal("1000");
    
    // Thread 1 and Thread 2 both call this:
    public void withdraw(BigDecimal amount) {
        if (balance.compareTo(amount) >= 0) {  // CHECK: both threads see 1000 >= 500
            // Gap: both threads pass the check simultaneously!
            balance = balance.subtract(amount); // ACT: both subtract → balance goes negative!
        }
    }
}

// Fix: atomic check-and-act
public synchronized void withdraw(BigDecimal amount) {
    if (balance.compareTo(amount) < 0) {
        throw new InsufficientFundsException(balance, amount);
    }
    balance = balance.subtract(amount);  // Atomic: no gap
}
```

### False Sharing — The Hidden Performance Killer

> [!NOTE]
> **CPU Cache Line Contention (64-byte line)**  
> When two threads on different cores update independent variables that reside on the same 64-byte CPU cache line, the hardware cache coherency protocol (MESI) constantly invalidates the cache lines across cores. Use `@jdk.internal.vm.annotation.Contended` or manual 64-byte padding to isolate contended volatile fields.

```java
// False sharing: two threads write DIFFERENT variables that happen to share a cache line
class FalseSharing {
    // x and y are adjacent in memory → same 64-byte cache line
    long x = 0;
    long y = 0;  // 8 bytes away from x
    
    // Thread 1 writes x continuously → invalidates cache line for Thread 2
    // Thread 2 writes y continuously → invalidates cache line for Thread 1
    // Each write forces the other thread to reload its "own" variable from memory
    // Performance degrades as if both were sharing a lock!
}

// Fix: Padding to separate x and y into different cache lines
// @Contended (JVM flag: -XX:-RestrictContended)
class NoPadding {
    @sun.misc.Contended  // JDK internal — pads to 128 bytes
    volatile long x;
    
    @sun.misc.Contended
    volatile long y;
}

// Manual padding (portable):
class ManualPadding {
    long x, p1, p2, p3, p4, p5, p6, p7;  // x + 7 padding longs = 64 bytes
    long y;  // y is in different cache line
}

// Real-world example: LongAdder uses padding to avoid false sharing between cells
// Parallel stream thread-local accumulation uses this technique
```

---

## 5.9 Concurrent Collections

```java
// Thread-safe alternatives to common collections:
List<String>    → CopyOnWriteArrayList   (read-heavy, rare writes)
Set<String>     → ConcurrentHashMap.newKeySet()  (or CopyOnWriteArraySet)
Map<K,V>        → ConcurrentHashMap
Queue<T>        → ConcurrentLinkedQueue, ArrayBlockingQueue, LinkedBlockingQueue
Deque<T>        → ConcurrentLinkedDeque
SortedMap<K,V>  → ConcurrentSkipListMap
SortedSet<T>    → ConcurrentSkipListSet

// CopyOnWriteArrayList internals:
// write() → creates FULL COPY of backing array, modifies copy, atomically replaces
// read()  → reads from current snapshot (never blocks, never throws CME)
// Use when: reads >> writes, iteration while writes happening
// Cost: O(n) writes — not for write-heavy collections

CopyOnWriteArrayList<EventListener> listeners = new CopyOnWriteArrayList<>();
// Event listeners: many reads (fire events), rare writes (add/remove listener) ✓

// AtomicReference for complex objects
AtomicReference<Map<String, Price>> priceSnapshot = new AtomicReference<>(new HashMap<>());

// Atomic CAS update of entire map:
Map<String, Price> current, updated;
do {
    current = priceSnapshot.get();
    updated = new HashMap<>(current);  // copy
    updated.put(newSymbol, newPrice);  // modify copy
} while (!priceSnapshot.compareAndSet(current, updated));  // retry if someone else updated
// Lock-free update using optimistic concurrency
```

---

## 5.10 Parallel Sorting

```java
// Arrays.parallelSort() uses ForkJoinPool
int[] data = new int[10_000_000];
// fill...
Arrays.parallelSort(data);  // Uses all CPUs via Fork/Join

// Custom parallel sort threshold:
ForkJoinPool.commonPool().submit(() ->
    Arrays.parallelSort(data, 0, data.length)
).get();

// Parallel merge sort (manual ForkJoin):
class ParallelMergeSort extends RecursiveAction {
    private static final int THRESHOLD = 10_000;
    private final int[] array;
    private final int from, to;
    
    ParallelMergeSort(int[] array, int from, int to) {
        this.array = array;
        this.from = from;
        this.to = to;
    }
    
    @Override
    protected void compute() {
        if (to - from < THRESHOLD) {
            Arrays.sort(array, from, to);  // Sequential for small arrays
            return;
        }
        
        int mid = (from + to) / 2;
        ParallelMergeSort left = new ParallelMergeSort(array, from, mid);
        ParallelMergeSort right = new ParallelMergeSort(array, mid, to);
        
        invokeAll(left, right);  // Fork both
        merge(array, from, mid, to);
    }
    
    private void merge(int[] arr, int from, int mid, int to) {
        int[] temp = Arrays.copyOfRange(arr, from, mid);
        int i = 0, j = mid, k = from;
        while (i < temp.length && j < to) {
            arr[k++] = temp[i] <= arr[j] ? temp[i++] : arr[j++];
        }
        while (i < temp.length) arr[k++] = temp[i++];
    }
}
```

---

## 5.11 ForkJoinPool Internals

```mermaid
flowchart LR
    subgraph W1["Worker Thread 1 (DeQueue)"]
        t1["Task 1A"]
        t2["Task 1B"]
        t3["Task 1C"]
    end
    subgraph W2["Worker Thread 2 (DeQueue - Starved)"]
        idle["Idle Worker 2"]
    end
    idle -.->|"Steals from TAIL of Deque"| t3
    W1 -.->|"Pushes / Pops from HEAD (LIFO)"| t1
    
    style W1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style W2 fill:#ffebee,stroke:#c62828,stroke-width:2px;
```


```text
ForkJoinPool architecture:

  Worker thread 1   Worker thread 2   Worker thread N
  [task deque]      [task deque]      [task deque]
        ↓                 ↓                 ↓
  [tail ← push/pop] [tail ← push/pop] [tail ← push/pop]
  [head ← steal   ] [head ← steal   ] [head ← steal   ]

Work stealing: idle workers steal tasks from HEAD of other workers' deques.
Thread's own tasks processed from TAIL (LIFO — better cache locality).
Stolen tasks processed from HEAD (FIFO — bigger work units).

Key properties:
- Worker threads are daemon threads
- Blocking operations cause managed blocking (park current thread, create replacement)
- ForkJoinPool.commonPool() shared by parallel streams and CompletableFuture
```

```java
// Proper use of ForkJoinPool for CPU-bound divide-and-conquer:
ForkJoinPool pool = new ForkJoinPool(
    Runtime.getRuntime().availableProcessors(),
    ForkJoinPool.defaultForkJoinWorkerThreadFactory,
    null,    // exception handler
    false    // asyncMode (false = LIFO for recursive tasks)
);

// RecursiveTask: returns a value
class SumTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 10_000;
    private final long[] data;
    private final int from, to;
    
    SumTask(long[] data, int from, int to) {
        this.data = data;
        this.from = from;
        this.to = to;
    }
    
    @Override
    protected Long compute() {
        if (to - from <= THRESHOLD) {
            // Sequential computation for small ranges
            long sum = 0;
            for (int i = from; i < to; i++) sum += data[i];
            return sum;
        }
        
        int mid = (from + to) / 2;
        SumTask left = new SumTask(data, from, mid);
        SumTask right = new SumTask(data, mid, to);
        
        left.fork();          // Async execute left in pool
        long rightResult = right.compute();  // Execute right in current thread
        long leftResult = left.join();       // Wait for left result
        
        return leftResult + rightResult;
    }
}

long[] data = new long[100_000_000];
// fill data...
Long total = pool.invoke(new SumTask(data, 0, data.length));
```

---

## 5.12 Staff Engineer Perspective

### Real-World Concurrency Bugs

```java
// Bug 1: ThreadLocal leak in thread pools
ExecutorService pool = Executors.newFixedThreadPool(10);

// Thread 1 sets user context:
RequestContext.set(userContext);  // ThreadLocal set
// Task runs...
// Missing: RequestContext.remove() after task!

// Thread 1 goes back to pool with stale RequestContext.
// Next task on Thread 1 inherits previous user's context → SECURITY BUG

// Fix: always clean up ThreadLocal in finally
pool.submit(() -> {
    try {
        RequestContext.set(ctx);
        doWork();
    } finally {
        RequestContext.remove();  // CRITICAL: prevent leak
    }
});

// Bug 2: Unsynchronized lazy initialization
class PriceEngine {
    private List<PricingRule> rules;  // null initially
    
    public BigDecimal calculate(Order order) {
        if (rules == null) {              // CHECK: Thread 1 sees null
            rules = loadRules();          // ACT: Thread 2 also calls loadRules()!
            // Two threads call loadRules() → double initialization
            // rules assigned twice → consistent but wasteful
            // WORSE: loadRules() has side effects (DB writes, metrics)
        }
        return applyRules(order, rules);
    }
}
// Fix: double-checked locking with volatile (see Section 5.3 Singletons)
// Or: initialize in constructor
// Or: use lazy supplier: Suppliers.memoize(() -> loadRules())

// Bug 3: Shared mutable collection in multithreaded environment
class OrderBook {
    private List<Order> buyOrders = new ArrayList<>();  // NOT thread-safe!
    
    // Called from multiple threads concurrently:
    public void addOrder(Order order) {
        buyOrders.add(order);  // ArrayList is NOT thread-safe!
        // Data corruption, lost updates, infinite loops, ArrayIndexOutOfBoundsException
    }
}
// Fix: CopyOnWriteArrayList (if read-heavy)
//      ConcurrentLinkedDeque (if equal read/write)
//      synchronized (if complex multi-step operations needed atomically)
```

### Performance Trade-offs

```text
Synchronization cost hierarchy (approximate, varies by JVM and hardware):
  Uncontended synchronized:     15-25 ns  (biased locking, essentially free)
  Contended synchronized:       200-500 ns (OS park/unpark)
  volatile read:                ~4 ns      (memory barrier)
  volatile write:               ~10 ns     (memory barrier)
  AtomicInteger.incrementAndGet: ~20 ns    (CAS, usually uncontended)
  ConcurrentHashMap.get():      ~30-50 ns  (volatile read of bucket)
  Lock.tryLock()  success:      ~25 ns
  Lock.lock()     contended:    200-500 ns

Optimal concurrency design:
  1. Minimize shared mutable state (immutability is fastest)
  2. Partition state by thread (ThreadLocal, per-shard maps)
  3. Use lock-free data structures (ConcurrentHashMap, AtomicReference)
  4. Minimize critical section size (lock only the minimum needed)
  5. Consider task granularity (too fine = overhead > benefit)
```

---

## 5.13 MCQ Questions

**Q1.** Which of the following correctly describes the `volatile` keyword's guarantee?

a) Mutual exclusion for compound actions  
b) Visibility: writes by one thread are immediately visible to all other threads  
c) Atomicity for all operations on the variable  
d) Protection against CPU instruction reordering within a method  

**Answer: b)** — `volatile` guarantees visibility (happens-before). It does NOT provide atomicity for compound operations (like `count++`). For atomicity, use `AtomicInteger` or `synchronized`.

---

**Q2.** Why is `count++` on a `volatile int` NOT thread-safe?

a) `volatile` doesn't work for `int`  
b) `count++` is three operations: read, increment, write — another thread can interleave  
c) `volatile` prevents writing to the variable  
d) JIT compiler removes `volatile` optimization  

**Answer: b)** — `count++` decompiles to: read current value, add 1, write back. With volatile, the reads and writes are visible, but the read-modify-write sequence is NOT atomic. Use `AtomicInteger.incrementAndGet()`.

---

**Q3.** What is "false sharing" in Java concurrency?

a) Two threads accessing the same object using different references  
b) Two threads writing to different variables that reside on the same CPU cache line  
c) A thread reading stale data from another thread's local cache  
d) A deadlock caused by threads acquiring locks in different orders  

**Answer: b)** — False sharing occurs when different variables occupy the same 64-byte cache line. One thread's write invalidates the entire cache line for all other threads, forcing unnecessary cache reloads.

---

**Q4.** What does `Thread.currentThread().interrupt()` do when called inside an `InterruptedException` catch block?

a) Terminates the current thread immediately  
b) Re-enables the interrupt flag that was cleared when `InterruptedException` was thrown  
c) Causes an `InterruptedException` to be thrown at the next operation  
d) Has no effect — interrupt flag was already set  

**Answer: b)** — Catching `InterruptedException` clears the interrupt flag. Calling `interrupt()` restores it, allowing higher-level code to detect and handle the interrupt request.

---

**Q5.** In a `ThreadPoolExecutor` with `CallerRunsPolicy`, what happens when the task queue is full and all threads are busy?

a) The task is dropped silently  
b) A `RejectedExecutionException` is thrown  
c) The calling thread that submitted the task executes it instead  
d) A new thread is created beyond `maximumPoolSize`  

**Answer: c)** — `CallerRunsPolicy` runs the task in the thread that called `submit()` or `execute()`. This provides natural backpressure: the caller slows down, allowing the pool to catch up.

---

**Q6.** Which is the most appropriate concurrent data structure for a read-heavy event listener list with infrequent add/remove operations?

a) `Collections.synchronizedList(new ArrayList<>())`  
b) `CopyOnWriteArrayList`  
c) `LinkedBlockingQueue`  
d) `ConcurrentSkipListSet`  

**Answer: b) CopyOnWriteArrayList** — Reads never block and are wait-free. Writes create a fresh array copy. Optimal for listener patterns where firing events (reads) vastly outnumbers add/remove (writes).

---

**Q7.** What is the primary difference between `wait()` and `sleep()` in Java?

a) `wait()` requires a lock and releases it while waiting; `sleep()` does not release locks  
b) `sleep()` can be interrupted; `wait()` cannot  
c) `wait()` is static; `sleep()` is an instance method  
d) `sleep()` releases the monitor; `wait()` does not  

**Answer: a)** — `wait()` must be called in a synchronized block, and it **releases** the monitor while waiting. `sleep()` does NOT release any monitors/locks held by the thread.

---

**Q8.** What deadlock prevention strategy ensures deadlocks cannot occur when acquiring multiple locks?

a) Always acquire locks in the same global order  
b) Always use `synchronized` instead of `Lock`  
c) Never hold more than one lock at a time  
d) Use `volatile` instead of locks  

**Answer: a)** — Consistent global lock ordering eliminates circular wait — the necessary condition for deadlock. If all threads acquire Lock A before Lock B, circular wait is impossible.

---

**Q9.** A `ForkJoinPool` worker steals tasks from:

a) The HEAD of its own deque  
b) The TAIL of victim's deque  
c) The HEAD of another worker's deque  
d) A shared global queue  

**Answer: c)** — Work stealing takes from the HEAD of a victim's deque (oldest, largest tasks — good for work distribution). Workers process their own tasks from the TAIL (newest, smallest — better temporal locality).

---

**Q10.** Which statement about `ConcurrentHashMap` in Java 8+ is CORRECT?

a) `get()` operations require acquiring a lock  
b) `putIfAbsent()` is not atomic — it can create duplicates  
c) `computeIfAbsent()` is atomic at the key level — only one thread computes per absent key  
d) `size()` always returns the exact current count  

**Answer: c)** — `computeIfAbsent()` locks the key's bucket, ensuring only one thread runs the mapping function per absent key. Note: `size()` in `ConcurrentHashMap` is approximate (uses per-segment counters summed lazily using `LongAdder`-style technique).

---

## 5.14 Coding Exercises

### Exercise 1 — Thread-Safe Singleton (3 Patterns)

```java
// Pattern 1: Enum (Josh Bloch's preferred approach)
public enum ServiceRegistry {
    INSTANCE;
    
    private final Map<String, Object> services = new ConcurrentHashMap<>();
    
    public void register(String name, Object service) {
        services.put(name, service);
    }
    
    public Object lookup(String name) {
        return services.get(name);
    }
}
// Thread-safe: JVM guarantees enum instantiation is thread-safe
// Serialization-safe: enum handles serialization correctly
// Reflection-safe: enum constructor is not accessible

// Pattern 2: Static Holder (Initialization-on-demand)
public class ConfigurationManager {
    private final Properties config;
    
    private ConfigurationManager() {
        config = loadConfig();  // Only called once, synchronized by class loading
    }
    
    private static class Holder {
        static final ConfigurationManager INSTANCE = new ConfigurationManager();
        // JVM guarantees class loading is atomic: only one ConfigurationManager created
    }
    
    public static ConfigurationManager getInstance() {
        return Holder.INSTANCE;
    }
}

// Pattern 3: Double-checked locking (for lazy init with parameters)
public class ConnectionPool {
    private volatile static ConnectionPool instance;
    private final int maxConnections;
    
    private ConnectionPool(int maxConnections) {
        this.maxConnections = maxConnections;
    }
    
    public static ConnectionPool getInstance(int maxConnections) {
        if (instance == null) {
            synchronized (ConnectionPool.class) {
                if (instance == null) {
                    instance = new ConnectionPool(maxConnections);
                }
            }
        }
        return instance;
    }
}
```

### Exercise 2 — Concurrent Cache

```java
// Thread-safe cache with TTL and max size
public class TTLCache<K, V> {
    private final int maxSize;
    private final long ttlMs;
    
    private record Entry<V>(V value, long expiresAt) {
        boolean isExpired() { return System.currentTimeMillis() > expiresAt; }
    }
    
    // LinkedHashMap with access order for LRU eviction
    private final Map<K, Entry<V>> cache;
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    
    public TTLCache(int maxSize, Duration ttl) {
        this.maxSize = maxSize;
        this.ttlMs = ttl.toMillis();
        this.cache = new LinkedHashMap<K, Entry<V>>(maxSize, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, Entry<V>> eldest) {
                return size() > maxSize;
            }
        };
    }
    
    public void put(K key, V value) {
        lock.writeLock().lock();
        try {
            cache.put(key, new Entry<>(value, System.currentTimeMillis() + ttlMs));
        } finally {
            lock.writeLock().unlock();
        }
    }
    
    public Optional<V> get(K key) {
        lock.readLock().lock();
        try {
            Entry<V> entry = cache.get(key);
            if (entry == null || entry.isExpired()) return Optional.empty();
            return Optional.of(entry.value());
        } finally {
            lock.readLock().unlock();
        }
    }
    
    public V getOrLoad(K key, java.util.function.Function<K, V> loader) {
        // Fast path: read lock
        lock.readLock().lock();
        try {
            Entry<V> entry = cache.get(key);
            if (entry != null && !entry.isExpired()) return entry.value();
        } finally {
            lock.readLock().unlock();
        }
        
        // Slow path: write lock for loading
        lock.writeLock().lock();
        try {
            // Double-check after acquiring write lock
            Entry<V> entry = cache.get(key);
            if (entry != null && !entry.isExpired()) return entry.value();
            
            V value = loader.apply(key);
            cache.put(key, new Entry<>(value, System.currentTimeMillis() + ttlMs));
            return value;
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

### Exercise 3 — Parallel Log Analyzer

```java
// Analyze log file for error counts per service using parallel streams
public class LogAnalyzer {
    record LogEntry(Instant timestamp, String service, String level, String message) {}
    
    public Map<String, Long> countErrorsByService(Path logFile) throws IOException {
        try (Stream<String> lines = Files.lines(logFile)) {
            return lines
                .parallel()                          // Enable parallel processing
                .map(LogAnalyzer::parseLine)          // Parse each line
                .filter(Objects::nonNull)
                .filter(e -> "ERROR".equals(e.level()))
                .collect(Collectors.groupingByConcurrent(  // Thread-safe collector
                    LogEntry::service,
                    Collectors.counting()
                ));
        }
    }
    
    private static LogEntry parseLine(String line) {
        // Parse: "2026-03-01T10:00:00Z PAYMENT ERROR Failed to process"
        try {
            String[] parts = line.split(" ", 4);
            return new LogEntry(
                Instant.parse(parts[0]),
                parts[1],
                parts[2],
                parts[3]
            );
        } catch (Exception e) {
            return null;  // Skip malformed lines
        }
    }
    
    // Alternative: ForkJoin for CPU-intensive parsing
    public Map<String, Long> analyzeWithForkJoin(List<String> lines) {
        ForkJoinPool pool = new ForkJoinPool(Runtime.getRuntime().availableProcessors());
        return pool.submit(() ->
            lines.parallelStream()   // Uses the custom pool, not commonPool
                .map(LogAnalyzer::parseLine)
                .filter(Objects::nonNull)
                .filter(e -> "ERROR".equals(e.level()))
                .collect(Collectors.groupingByConcurrent(LogEntry::service, Collectors.counting()))
        ).join();
    }
}
```

---

## 5.15 Debugging Scenarios

### Debugging Scenario 1 — Thread Pool Starvation

**Context**: Application becomes unresponsive under load. All tasks in queue but no progress.

```text
Thread dump analysis:
"http-nio-8080-exec-1" BLOCKED on java.lang.Object@1234abcd
"http-nio-8080-exec-2" BLOCKED on java.lang.Object@1234abcd
...
"http-nio-8080-exec-20" RUNNABLE  ← awaiting response from internal service
    at java.net.SocketInputStream.read(SocketInputStream.java:...)
    ...
    at PaymentService.callFraudService(PaymentService.java:87)

"fraud-service-thread-1" BLOCKED waiting for payment-db-pool
    at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:...)
    ...
    
"payment-db-pool-1" BLOCKED waiting for table lock
    at payment transaction...
```

**Root cause**: Thread pool size (20) × blocking DB call (holding connection) = pool exhaustion. New requests queue, can't be served.

**Fix**:
```java
// Calculate proper thread count for IO-bound work:
// threads = cores × (1 + wait_time / compute_time)
// If DB call takes 50ms and CPU work = 5ms: wait_time/compute_time = 10
// threads = 8 × (1 + 10) = 88 threads

// OR: separate IO-bound from CPU-bound:
ExecutorService httpPool = Executors.newFixedThreadPool(200);  // IO-bound, blocks on network
ExecutorService computePool = Executors.newFixedThreadPool(8); // CPU-bound

// OR Java 21: virtual threads (ideal solution)
try (var server = HttpServer.create(new InetSocketAddress(8080), 0)) {
    server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
    // Every request gets its own virtual thread
    // Blocking on IO unmounts the virtual thread, OS thread is freed
}
```

---

### Debugging Scenario 2 — Memory Leak from ThreadLocal

> [!CAUTION]
> **ThreadLocal Memory Leaks in Pooled Thread Environments**  
> Threads in application servers (Tomcat, Netty) are pooled and never terminate. If you set a `ThreadLocal` value and do not explicitly invoke `threadLocal.remove()`, the object—and its ClassLoader—remains strongly referenced in the thread's `ThreadLocalMap` for the entire life of the JVM process!

**Context**: Payment service memory grows 5MB per hour. Heap dump shows thousands of `UserContext` objects.

```java
// The bug:
public class RequestFilter implements Filter {
    static final ThreadLocal<UserContext> CONTEXT = new ThreadLocal<>();
    
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) 
            throws IOException, ServletException {
        CONTEXT.set(new UserContext((HttpServletRequest) req));
        chain.doFilter(req, res);
        // BUG: CONTEXT.remove() never called!
        // Thread pool threads retain UserContext objects indefinitely
    }
}
```

**Fix**:
```java
@Override
public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
        throws IOException, ServletException {
    try {
        CONTEXT.set(new UserContext((HttpServletRequest) req));
        chain.doFilter(req, res);
    } finally {
        CONTEXT.remove();  // ALWAYS remove in finally — prevents leak
    }
}
```

---

## 5.16 Architecture-Level Interview Question

**Question:**

> *"Design a thread-safe rate limiter for a payment processing API that: allows 1000 requests per second globally, supports per-client limits (100 req/sec per client), is distributed across 3 nodes, uses token bucket algorithm, and adds under 1ms latency. Describe the data structures, synchronization, and distributed coordination."*

**Model Answer:**

### Local (Per-Node) Token Bucket

```java
// Lock-free token bucket per client using AtomicLong
class TokenBucket {
    private final long capacity;          // max tokens (= rate limit)
    private final long refillRateNanos;   // nanoseconds per token
    private final AtomicLong tokens;
    private volatile long lastRefillTime;  // volatile for visibility
    
    TokenBucket(long capacity, long ratePerSecond) {
        this.capacity = capacity;
        this.refillRateNanos = 1_000_000_000L / ratePerSecond;  // ns per token
        this.tokens = new AtomicLong(capacity);
        this.lastRefillTime = System.nanoTime();
    }
    
    boolean tryConsume(int count) {
        refill();
        
        // CAS loop: atomic decrement only if enough tokens
        long current;
        do {
            current = tokens.get();
            if (current < count) return false;  // Insufficient tokens
        } while (!tokens.compareAndSet(current, current - count));
        
        return true;
    }
    
    private void refill() {
        long now = System.nanoTime();
        long elapsed = now - lastRefillTime;
        long newTokens = elapsed / refillRateNanos;
        
        if (newTokens > 0) {
            lastRefillTime = now;  // Not synchronized: approximate refill is fine
            tokens.updateAndGet(t -> Math.min(capacity, t + newTokens));
        }
    }
}
```

### Distributed Coordination

```java
// Multi-node: each node owns 1/3 of global quota (1000/3 ≈ 333 req/sec per node)
// Coordination via Redis INCR with TTL for sliding window:

class DistributedRateLimiter {
    private final RedisClient redis;
    private final TokenBucket localBucket;
    private final int nodeShare;
    
    // Two-level: check local bucket first (fast path), Redis for distributed (slow path)
    boolean isAllowed(String clientId) {
        // Level 1: local token bucket (microseconds)
        if (!localBucket.tryConsume(1)) return false;
        
        // Level 2: Redis sliding window for global coordination (when needed)
        // Only check Redis every N requests to reduce latency
        // Use atomic Lua script for Redis: INCR + EXPIRE in single round-trip
        return checkDistributed(clientId);
    }
    
    private boolean checkDistributed(String clientId) {
        String key = "rate:" + clientId + ":" + currentSecond();
        // Lua script: atomic INCR + EXPIRE + compare against limit
        Long count = redis.eval(RATE_LIMIT_SCRIPT, key, PER_CLIENT_LIMIT);
        return count <= PER_CLIENT_LIMIT;
    }
}
```

### Data Structure Choices

| Level | Structure | Reason |
|---|---|---|
| Local per-client | `ConcurrentHashMap<String, TokenBucket>` | O(1) client lookup, concurrent access |
| Token bucket | `AtomicLong` for token count | Lock-free CAS updates |
| Distributed win | Redis string with TTL | Atomic INCR, automatic expiry |
| Node discovery | `ConcurrentSkipListMap<Long, NodeInfo>` | Sorted node ring, concurrent access |

### Latency Budget: <1ms

```text
Local TokenBucket.tryConsume(): ~50 ns   (CAS + volatile reads)
ConcurrentHashMap.get():         ~30 ns
Redis round-trip (optional):    ~200-500 µs (skipped on every request)
Total cold path:                ~1 µs (local only)
Total hot path (with Redis):    ~500 µs (well under 1ms budget)
```

---

## Chapter Navigation

| [← Part 4: Exception Handling](Part4_Chapter4_Exception_Handling.md) | [Master Index (README)](README.md) | [Part 6: Java 8+ Functional Programming →](Part6_Chapter6_Java8_Functional.md) |
|:---:|:---:|:---:|
| 🛡️ **Fault-Tolerant Systems** | 📚 **Curriculum Portal** | ⚡ **Lambdas, Streams & invokedynamic** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
