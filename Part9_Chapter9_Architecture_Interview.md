# Part 9: Architecture & Interview Mastery

> **Chapter 9: 100 Advanced Java Interview Questions With Depth Answers**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-Staff%20Interview%20Q%26A%20%28100%20Questions%29-gold?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Senior Java interviews test three things: depth of knowledge, clarity of thought, and real-world judgment. A wrong answer confidently given loses more points than an honest 'I'd investigate that further' paired with a correct framework."*

---

## Navigation
[← Previous: Part 8 — Advanced DSA Mastery](Part8_Chapter8_Advanced_DSA.md) | [📚 Master Index](README.md) | [Next: Part 10 — Production Projects →](Part10_Chapter10_Production_Projects.md)

---

## Table of Contents
- [Interview Competency Domain Map](#interview-competency-domain-map)
- [SECTION A — JVM & Core Java (Q1–Q20)](#section-a--jvm--core-java-q1q20)
- [SECTION B — OOP, Design Patterns, SOLID (Q21–Q30)](#section-b--oop-design-patterns-solid-q21q30)
- [SECTION C — Collections, Generics, and Concurrency (Q31–Q40)](#section-c--collections-generics-and-concurrency-q31q40)
- [SECTION D — Java 8+, Performance, and Production (Q41–Q60)](#section-d--java-8-performance-and-production-q41q60)
- [SECTION E — Architecture, System Design, and Edge Cases (Q61–Q100)](#section-e--architecture-system-design-and-edge-cases-q61q100)
  - [Q71–Q100 Quick Reference (Interview Starters)](#q71q100-quick-reference-interview-starters)
- [Chapter Navigation](#chapter-navigation)

---

## Interview Competency Domain Map

```mermaid
flowchart TD
    Interview["Staff-Level Technical Interview"]
    Interview --> SecA["<b>Section A: JVM & Core Internals (Q1–Q20)</b><br/>Memory layout, ClassLoading, JMM, Object headers"]
    Interview --> SecB["<b>Section B: OOP, SOLID & Patterns (Q21–Q30)</b><br/>Invariants, Immutability, Composition, LSP"]
    Interview --> SecC["<b>Section C: Collections & Concurrency (Q31–Q40)</b><br/>Generics PECS, HashMaps, Locks, Latches"]
    Interview --> SecD["<b>Section D: Java 8+ & Performance (Q41–Q60)</b><br/>invokedynamic, GC tuning, Records, Sealed classes"]
    Interview --> SecE["<b>Section E: Architecture & System Design (Q61–Q100)</b><br/>Distributed Systems, Sagas, Resilience, Starters"]

    style Interview fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style SecA fill:#f3e5f5,stroke:#7b1fa2;
    style SecB fill:#e8f5e9,stroke:#2e7d32;
    style SecC fill:#fff8e1,stroke:#ffa000;
    style SecD fill:#e0f2f1,stroke:#00695c;
    style SecE fill:#fbe9e7,stroke:#d84315;
```

---

## SECTION A — JVM & Core Java (Q1–Q20)

> [!NOTE]
> **Foundational Reading**  
> For the complete first-principles walkthrough of these concepts, see [Part 1: JVM Foundations](Part1_Chapter1_JVM_Foundations.md).


**Q1. What is the difference between the JVM stack and heap? What kinds of data live in each?**

Each thread has its own **stack** containing frames for active method calls. Each frame holds: local variables (primitives + object references), operand stack, and return address. Stack allocation/deallocation is automatic as methods are called/returned. Default stack size: 512KB–1MB per thread.

The **heap** is shared across all threads and contains all object instances. Two regions: Young Gen (Eden + Survivors) and Old Gen. GC manages heap reclamation. Metaspace (separate from heap since Java 8) holds class metadata.

*Key trap*: primitive variables in methods are on the stack; object created with `new` is ALWAYS on the heap (unless escape analysis eliminates it). The reference variable is on the stack; the object is on the heap.

---

**Q2. Explain `String.intern()` and when you'd use it in production.**

`intern()` returns the canonical representation of the string from the string pool (in Metaspace/heap since Java 7). If an equal string is already in the pool, the pooled reference is returned; otherwise, the string is added.

*When to use*: When you have millions of strings with many duplicates (e.g., stock exchange symbols, currency codes) being held as keys in long-lived maps. Interning eliminates duplicate `String` objects. Cost: pool lookup overhead + risk of filling pool. In practice, prefer G1's String Deduplication (`-XX:+UseStringDeduplication`) which is JVM-managed and transparent.

---

**Q3. Why does `==` compare references for `Integer` objects above 127, but works for values <= 127?**

JVM caches `Integer` objects in the range -128 to 127 (configurable via `-XX:AutoBoxCacheMax`). `Integer.valueOf(100)` returns the same cached instance each time. `Integer.valueOf(1000)` creates a new object each call. So `Integer a = 100; Integer b = 100; a == b` is `true` (same cached object), but `Integer a = 1000; Integer b = 1000; a == b` is `false` (different objects). **Always use `.equals()` for `Integer` comparison**.

---

**Q4. What is the contract between `equals()` and `hashCode()`?**

1. **Consistency**: Multiple calls to `hashCode()` on the same object return the same value (unless fields used change).
2. **Equality implies same hash**: If `a.equals(b)`, then `a.hashCode() == b.hashCode()`.
3. **Inequality does NOT require different hash**: `!a.equals(b)` may have the same hashCode (collision is allowed).

*Violation consequences*: If you override `equals()` but not `hashCode()`, objects that are `equals()` may hash to different buckets in `HashMap`/`HashSet` → value stored under one hash, looked up under another = not found. This is a silent data loss bug.

---

**Q5. Explain the difference between checked and unchecked exceptions. When should you use each?**

Checked exceptions (extend `Exception`, not `RuntimeException`) are checked at compile time — caller must handle or declare. Unchecked (`RuntimeException` subclasses) are not enforced by compiler.

Modern consensus: prefer unchecked. Checked exceptions in interfaces create leakage (interface must declare exceptions, implementations must throw them even when irrelevant). Spring's `DataAccessException` hierarchy is all unchecked — translates JDBC checked exceptions. Use checked only when the caller is **likely** to handle it meaningfully (e.g., `FileNotFoundException` when user provides a path). Always preserve the root cause (`new RuntimeException("msg", cause)`).

---

**Q6. Describe the JVM class loading parent delegation model and when it can be bypassed.**

Every class loader first delegates to its parent before attempting to load a class itself:
`Bootstrap → Platform → Application → Custom`

This ensures `java.lang.String` is always the JDK version, not a malicious override.

Bypassed with custom class loaders: OSGi, Spring's hot-reload, Tomcat (each web app has its own class loader to isolate classes). Context class loaders (`Thread.setContextClassLoader()`) allow frameworks to load caller's app classes from library code that normally can only see bootstrap classes (JNDI uses this).

---

**Q7. What is escape analysis and how does the JVM use it?**

Escape analysis determines if an object's reference can escape the creating method (returned, stored in field, passed to another thread). If an object doesn't escape:
1. **Stack allocation**: object allocated on stack (no GC pressure)
2. **Scalar replacement**: object fields stored in CPU registers (no object header overhead)
3. **Lock elision**: if `synchronized(o)` and `o` is local and non-escaping, the lock is eliminated

Enable/disable: `-XX:+/-DoEscapeAnalysis` (default: on). Most visible with `StringBuilder` in methods and `new Object()` used as a monitor.

---

**Q8. What is the happens-before relationship and why does it matter?**

Happens-before (HB) is the JMM's guarantee that writes by one thread are visible to reads by another. Without HB, a thread may see stale cached values from another thread.

HB edges are established by:
- Monitor unlock → monitor lock (same object)
- `volatile` write → subsequent `volatile` read (same field)
- `thread.start()` → actions in started thread
- All actions in thread → `thread.join()` completion
- Transitivity

Without HB: the compiler/CPU may reorder instructions and cache values. A check on a non-volatile flag written by another thread is a data race — legally undefined behavior in JMM.

---

**Q9. Compare `HashMap` vs `TreeMap` vs `LinkedHashMap` with real-world use cases.**

| | HashMap | TreeMap | LinkedHashMap |
|---|---|---|---|
| Order | None | Sorted by key | Insertion order (or access order) |
| Time | O(1) avg | O(log n) | O(1) avg |
| Null keys | 1 | No | 1 |
| Use when | General KV lookup | Range queries, sorted iteration, ceiling/floor | Preserve order, LRU cache |
| Example | Stock price lookup | Trade history by timestamp range | LRU cache (accessOrder=true) |

`TreeMap` enables `subMap(from, to)`, `headMap(key)`, `tailMap(key)`, `ceilingKey()`, `floorKey()` — critical for range-based pricing lookups.

---

**Q10. What is the difference between `Comparable` and `Comparator`?**

`Comparable<T>` (implementing class's method `compareTo(T)`) defines the **natural order** of a class. One natural order per class.

`Comparator<T>` (external class/lambda) defines any **custom order**. Multiple comparators possible. Used when you need different orderings or can't modify the class.

```java
// Comparable: natural order in class itself
class Stock implements Comparable<Stock> {
    @Override public int compareTo(Stock o) { return this.symbol.compareTo(o.symbol); }
}

// Comparator: external, configurable
Comparator<Stock> byPrice = Comparator.comparing(Stock::getPrice).reversed();
Comparator<Stock> byVolumeThenPrice = Comparator.comparing(Stock::getVolume)
                                                  .thenComparing(Stock::getPrice);
```

---

**Q11. Explain the difference between `ConcurrentHashMap.put()` vs `putIfAbsent()` vs `computeIfAbsent()`.**

- `put(k, v)`: unconditionally put; NOT atomic check-then-put
- `putIfAbsent(k, v)`: atomically inserts only if key absent; value is **computed BEFORE the call** (even if it won't be used)
- `computeIfAbsent(k, f)`: atomically computes value **only** if key absent; `f` is called at most once per missing key; holds bucket lock during computation; **never block inside `f`**

```java
// Anti-pattern (value created even when key exists):
cache.putIfAbsent(key, expensiveLoad(key));  // expensiveLoad always called!

// Correct:
cache.computeIfAbsent(key, k -> expensiveLoad(k));  // only called if absent

// Atomic counter update:
map.merge(word, 1, Integer::sum);  // atomic: insert or update by applying function
```

---

**Q12. What is a memory barrier, and what Java constructs create them?**

A memory barrier (fence) is a CPU instruction that prevents instruction reordering across the barrier and flushes CPU write buffers to main memory.

Java constructs that create memory barriers:
- `volatile` write: StoreLoad barrier (all prior writes flushed, cannot be reordered after)
- `volatile` read: LoadLoad barrier (all subsequent reads see up-to-date values)
- `synchronized` enter: LoadLoad + LoadStore (see current memory state)
- `synchronized` exit: StoreStore + StoreLoad (all writes flushed before release)
- `final` field write (in constructor): StoreStore before implicit constructor return

Without barriers, CPU's store buffer and invalidation queues cause one thread to see another thread's writes in different order (or not at all).

---

**Q13. Describe the Java 9+ module system. What problems does it solve?**

The module system (Project Jigsaw) adds explicit declarations of which packages a module exports and what it requires. Key problems solved:
1. **Reliable configuration**: missing/conflicting dependencies fail at startup, not runtime
2. **Strong encapsulation**: non-exported packages are inaccessible even via reflection (by default)
3. **Smaller JVM images**: `jlink` creates minimal JVMs with only needed modules
4. **Removal of sun.* API usage**: reflection on JDK internals requires explicit opens

`module-info.java`:
```java
module com.payment.service {
    requires java.net.http;
    requires com.payment.model;
    exports com.payment.service.api;         // public API
    opens com.payment.service.domain to com.fasterxml.jackson.databind; // for serialization
}
```

---

**Q14. What is the difference between `final`, `finally`, and `finalize()`?**

- `final`: modifier — field cannot be reassigned, method cannot be overridden, class cannot be subclassed
- `finally`: block in try-catch-finally — always executes (even if exception thrown or `return` executed), used for cleanup; NOT guaranteed to execute on JVM kill or infinite loop
- `finalize()`: method on `Object` (deprecated since Java 9, removed in Java 18): JVM calls before GC collects an object. **Never rely on it**: timing is nondeterministic, may never be called. Use `AutoCloseable` + try-with-resources for resource cleanup.

---

**Q15. Explain how `Optional` should and should NOT be used.**

**Should use**: as return type from methods that may not return a value (`findFirst()`, repository lookup).

**Should NOT use**:
- Method parameters (forces caller to wrap values)
- Class fields (nullability should be expressed in domain model, not wrapper)
- Collections (empty collection sufficiently expresses "no elements")
- Capturing exceptions (use `Result<T>` or `Either<Error, T>` pattern)

**Production patterns**:
```java
// Good: functional chain, no explicit .get()
Optional<Customer> customer = repo.findById(id)
    .filter(Customer::isActive)
    .map(c -> enrich(c));

// Bad: reduces Optional to nullable
Customer c = repo.findById(id).get();
```

---

**Q16. What are method handles and how do they differ from reflection?**

`MethodHandle` (introduced Java 7) is a typed, directly executable reference to an underlying method, constructor, or field. Unlike reflection:
- **Type-checked at handle creation time** (not at call time)
- **Optimizable by JIT** — JVM can inline method handles (unlike reflective `Method.invoke()`)
- **Slightly lower overhead** for repeated invocations

```java
MethodHandles.Lookup lookup = MethodHandles.lookup();
MethodHandle addHandle = lookup.findVirtual(BigDecimal.class, "add",
    MethodType.methodType(BigDecimal.class, BigDecimal.class));
BigDecimal result = (BigDecimal) addHandle.invoke(a, b);
```

lambdas and LambdaMetafactory use method handles internally.

---

**Q17. What is a split iterator (Spliterator) and how does it enable parallel streams?**

A `Spliterator` (from `java.util`) is an iterator that knows how to **split itself** into smaller pieces for parallel processing. It declares characteristics (SIZED, ORDERED, SORTED, DISTINCT, IMMUTABLE, CONCURRENT) that tell `parallel()` how to safely process elements.

`ArrayList.spliterator()` returns an `ArrayListSpliterator` that splits by dividing the array index range. `LinkedList.spliterator()` cannot split efficiently (no random access) → poor parallel stream performance.

ForkJoin framework uses `Spliterator.trySplit()` to divide work: one half goes to a new worker thread, the other is processed by the current thread.

---

**Q18. What is the difference between `Future.get()` and `CompletableFuture.join()`?**

| | `Future.get()` | `CompletableFuture.join()` |
|---|---|---|
| Checked exceptions | Throws `InterruptedException`, `ExecutionException` | Throws `CompletionException` (unchecked) |
| Blocking | Blocks current thread | Blocks current thread |
| Timeout support | `get(timeout, unit)` | No timeout variant |
| Composition | None | `thenApply`, `thenCompose`, `allOf`, etc. |

In async chain code, use `.join()` at the terminal collection site (no checked exceptions to handle). Use `.get(timeout, unit)` when you need bounded blocking with timeout.

---

**Q19. Explain the difference between `wait()/notify()` and `Condition.await()/signal()`.**

Both implement producer-consumer signaling. `Condition` from `java.util.concurrent.locks` improves on `Object.wait()`:
- Multiple conditions per lock: `notFull.await()` and `notEmpty.await()` — `ArrayBlockingQueue` uses this to have producers and consumers wait on separate conditions
- `Object.wait()`: all threads waiting on the same object monitor → `notifyAll()` wakes ALL
- Spurious wakeup: both require `while (!condition) await()` pattern

`Condition` usage:
```java
Lock lock = new ReentrantLock();
Condition notEmpty = lock.newCondition();
lock.lock();
try {
    while (queue.isEmpty()) notEmpty.await();  // Release lock, wait
    process(queue.remove());
    notFull.signal();
} finally { lock.unlock(); }
```

---

**Q20. What are virtual threads (Java 21) and when should you migrate to them?**

Virtual threads are user-space threads managed by the JVM (not the OS). They mount onto OS threads to run and unmount when blocking (IO, sleep, lock contention), freeing the OS thread for other virtual threads. Result: millions of concurrent tasks without thread explosion.

**Migrate when**: workload is IO-bound (REST calls, DB queries, file IO) and thread-per-request model is limiting throughput or causing OOM from too many platform threads.

**Don't migrate when**: CPU-bound work (virtual threads don't help — still need as many OS threads as CPUs), existing reactive code works fine, complex pinning issues (synchronized blocks pin virtual thread to OS thread).

**Pattern**:
```java
try (ExecutorService vt = Executors.newVirtualThreadPerTaskExecutor()) {
    futures = requests.stream().map(req -> vt.submit(() -> callService(req))).toList();
}
```

---

## SECTION B — OOP, Design Patterns, SOLID (Q21–Q30)

> [!NOTE]
> **Foundational Reading**  
> For enterprise-scale object-oriented modeling and failure-domain analysis, see [Part 2: OOP Design at Scale](Part2_Chapter2_OOP_Design_at_Scale.md).


**Q21. How does the Strategy pattern differ from the Template Method pattern?**

**Strategy**: behavior is encapsulated in a separate class, injected at runtime. Uses composition. Open for extension without modifying the context class.

**Template Method**: skeleton in abstract parent, subclasses override steps. Uses inheritance. Extension requires subclassing.

```java
// Strategy: inject sorter
class Sorter { void sort(int[] arr, SortStrategy strategy) { strategy.sort(arr); } }

// Template Method: extend class
abstract class DataExporter {
    void export() { fetchData(); transform(); write(); }
    abstract void transform();  // Override in subclasses
}
```

Use Strategy when the algorithm variant changes at runtime. Use Template Method when all variants share the same overall flow and differ in specific defined steps.

---

**Q22. Explain the Open/Closed Principle with a production example.**

OCP: open for extension, closed for modification. Adding behavior should not require changing existing tested code.

```java
// Violation: switch statement in existing code grows forever
BigDecimal applyDiscount(Order order, String type) {
    switch (type) {
        case "SEASONAL": return applySeasonal(order);
        case "LOYALTY": return applyLoyalty(order);
        // Adding "BULK" requires modifying this method — violates OCP
    }
}

// OCP-compliant: new discounts don't touch existing code
interface DiscountPolicy { BigDecimal apply(Order order); }
class SeasonalDiscount implements DiscountPolicy { ... }
class LoyaltyDiscount implements DiscountPolicy { ... }
class BulkDiscount implements DiscountPolicy { ... }  // New — no existing code changed

class PricingService {
    BigDecimal price(Order order, List<DiscountPolicy> policies) {
        return policies.stream()
            .map(p -> p.apply(order))
            .reduce(order.basePrice(), BigDecimal::subtract);
    }
}
```

---

**Q23. What is the Decorator pattern and how is it different from inheritance?**

Decorator wraps an object and adds behavior, implementing the same interface. Key difference from inheritance: composable at runtime (stack multiple decorators), each is independently testable, can add to objects you don't own.

```java
interface OrderService { OrderResult process(Order order); }

class LoggingOrderService implements OrderService {
    private final OrderService delegate;
    LoggingOrderService(OrderService delegate) { this.delegate = delegate; }
    @Override
    public OrderResult process(Order order) {
        log.info("Processing order {}", order.id());
        OrderResult result = delegate.process(order);
        log.info("Processed: {}", result);
        return result;
    }
}
// Stack: new MetricsOrderService(new LoggingOrderService(new CoreOrderService()))
```

---

**Q24. How do you implement an immutable class with a mutable object field?**

Rules: all fields `private final`, no setters, **defensive copies** in constructor and accessor.

```java
public final class PaymentRequest {
    private final String id;
    private final BigDecimal amount;
    private final List<String> tags;    // Mutable list!
    private final Date submittedAt;     // Mutable Date!
    
    public PaymentRequest(String id, BigDecimal amount, List<String> tags, Date submittedAt) {
        this.id = id;
        this.amount = amount;
        this.tags = List.copyOf(tags);           // Defensive copy: unmodifiable copy
        this.submittedAt = new Date(submittedAt.getTime()); // Defensive copy of Date
    }
    
    public List<String> getTags() {
        return tags;  // Already unmodifiable — safe to return directly
    }
    
    public Date getSubmittedAt() {
        return new Date(submittedAt.getTime());  // Return copy, not the field
    }
}
// Better: use Instant instead of Date, List.of() instead of mutable List
```

---

**Q25. Explain the Liskov Substitution Principle with a violation example.**

LSP: a subtype must be substitutable for its base type without altering correctness.

Classic violation:
```java
// Rectangle: setWidth changes only width
class Rectangle { void setWidth(int w); void setHeight(int h); int area(); }

// Square is IS-A Rectangle? No! setWidth on Square changes both sides
class Square extends Rectangle {
    @Override void setWidth(int w) { super.setWidth(w); super.setHeight(w); }  // Violates LSP!
}

void resize(Rectangle r) {
    r.setWidth(5);
    r.setHeight(3);
    assert r.area() == 15;  // Fails for Square: 3 * 3 = 9!
}
```

Fix: don't inherit Square from Rectangle. Use a shared interface `Shape` with `area()`. Or make both records (final, no mutation).

---

**Q26. What design pattern would you use for building SQL queries fluently and safely?**

Builder pattern:
```java
new QueryBuilder()
    .select("id", "amount", "status")
    .from("payments")
    .where("account_id = ?", accountId)
    .and("status IN (?, ?)", "PENDING", "ACTIVE")
    .orderBy("created_at DESC")
    .limit(100)
    .build();
// Benefits: prevents incomplete query, parameterized (SQL-injection safe), readable
```

---

**Q27. Explain the Observer pattern and common pitfalls in multi-threaded environments.**

Observer: subject maintains a list of observers and notifies them on state changes.

Pitfalls:
1. **ConcurrentModificationException**: notifying while a listener is added/removed → use `CopyOnWriteArrayList`
2. **Slow listener blocking notification thread**: notify on dedicated executor; listener failure shouldn't affect other listeners
3. **Listener holds strong reference to subject**: can prevent GC → use weak references
4. **Order dependency**: observers must not assume notification order
5. **Event storm**: one event triggers updates that trigger more events → stack overflow or infinite loop

---

**Q28. What is the Command pattern and where is it used in Java frameworks?**

Command encapsulates a request as an object with `execute()` and optionally `undo()`. Benefits: queue operations, support undo/redo, log operations for audit.

Used in:
- `Runnable`/`Callable`: command objects submitted to executors
- Spring's `TransactionCallback`: wraps transactional logic
- Undo in text editors: each typed character = command
- Event sourcing: each state change = command stored in event log

---

**Q29. How would you design a thread-safe LRU cache?**

```java
class LRUCache<K, V> {
    private final int capacity;
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    private final LinkedHashMap<K, V> map;
    
    LRUCache(int capacity) {
        this.capacity = capacity;
        this.map = new LinkedHashMap<>(capacity, 0.75f, true) {  // accessOrder=true
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
                return size() > capacity;
            }
        };
    }
    
    public V get(K key) {
        lock.readLock().lock();
        try {
            // Note: get() on accessOrder LinkedHashMap structurally modifies → need write lock!
        } finally { lock.readLock().unlock(); }
        // Better: just use write lock for both since get modifies order
        lock.writeLock().lock();
        try { return map.get(key); }
        finally { lock.writeLock().unlock(); }
    }
    
    public void put(K key, V value) {
        lock.writeLock().lock();
        try { map.put(key, value); }
        finally { lock.writeLock().unlock(); }
    }
}
// Production: use Caffeine cache library (highly optimized, non-blocking with W-TinyLFU)
```

---

**Q30. How does Java's `ReentrantLock.tryLock(timeout)` help prevent deadlocks?**

If a thread can't acquire all needed locks, it backs off and retries rather than holding some locks and waiting indefinitely:

```java
boolean acquired1 = false, acquired2 = false;
try {
    acquired1 = lock1.tryLock(100, MILLISECONDS);
    acquired2 = acquired1 && lock2.tryLock(100, MILLISECONDS);
    if (acquired1 && acquired2) {
        performWork();
    } else {
        // Give up, retry after backoff (with jitter to avoid livelock)
        Thread.sleep(50 + random.nextInt(100));
    }
} finally {
    if (acquired2) lock2.unlock();
    if (acquired1) lock1.unlock();
}
```

---

## SECTION C — Collections, Generics, and Concurrency (Q31–Q40)

> [!NOTE]
> **Foundational Reading**  
> See [Part 3: Collections Internals](Part3_Chapter3_Collections_Internals.md) for data structure internals and [Part 5: Concurrency](Part5_Chapter5_Concurrency.md) for thread synchronization mechanisms.


**Q31. What is type erasure in Java generics and what are its practical implications?**

At compile time, generic type parameters are verified. At bytecode level, they are **erased**: `List<String>` becomes `List`, `T` becomes `Object` (or the upper bound). The bytecode adds casts where needed.

Implications:
1. Cannot `new T[]` or `new T()` — type unknown at runtime
2. `instanceof List<String>` is illegal — runtime only sees `List`
3. Method overloading by generic type is illegal: `void process(List<String>)` and `void process(List<Integer>)` have the same erasure → compile error
4. `getClass()` on `List<String>` returns `java.util.ArrayList`, not parameterized type
5. Solution: pass `Class<T> type` as parameter for runtime type operations

---

**Q32. Explain bounded wildcards `? extends T` vs `? super T` (PECS rule).**

PECS: Producer Extends, Consumer Super.

```java
// Read from it → ? extends (Producer: gives you stuff)
void sum(List<? extends Number> numbers) {
    double s = 0;
    for (Number n : numbers) s += n.doubleValue();  // Can READ as Number
    // numbers.add(1.5);  // ILLEGAL: can't write — List<Integer>? List<Double>? Unknown!
}

// Write to it → ? super (Consumer: accepts stuff)
void add(List<? super Integer> list, Integer value) {
    list.add(value);  // Can WRITE Integer (or subtype)
    // Integer n = list.get(0);  // ILLEGAL: could return Long, Number, Object
}

// Collections.copy(dest, src):
// src is producer → ? extends T
// dest is consumer → ? super T
static <T> void copy(List<? super T> dest, List<? extends T> src)
```

---

**Q33. What is the difference between `Collections.synchronizedMap()` and `ConcurrentHashMap`?**

| | synchronizedMap | ConcurrentHashMap |
|---|---|---|
| Locking | Single lock on entire map | Per-bucket CAS/lock (Java 8+) |
| Concurrent reads | Blocked during write | Fully concurrent |
| Iteration | Needs external sync on `synchronized(map)` | Weakly consistent, no CME |
| `putIfAbsent` atomicity | Not atomic (needs external sync) | Atomic |
| Performance at scale | Degrades (lock contention) | Near-linear scaling |
| Null keys | Allowed | NOT allowed |

Practical: always use `ConcurrentHashMap` for concurrent access. `synchronizedMap` only for simple wrapping where all operations are externally coordinated.

---

**Q34. What happens internally when a HashMap resizes?**

When the number of entries exceeds `capacity × loadFactor` (default 0.75):
1. New array of double the capacity is created
2. All existing entries are **rehashed** — bucket index = `hash & (newCapacity - 1)`
3. For Java 8+: linked list chains and tree nodes are split — entries in the old bucket end up in one of two new buckets (the bit that changed from capacity doubling determines which)
4. The old array becomes eligible for GC

Cost: O(n) time for resize. To avoid: pre-size with `new HashMap<>(expectedSize / 0.75 + 1)`.

---

**Q35. Explain `ArrayDeque` vs `LinkedList` as a stack/queue. Which is preferred?**

`ArrayDeque` is generally preferred for stack and queue operations:
- **No null elements** (safe against accidental null operations)
- **Amortized O(1)** for all head/tail operations (array-backed, cache-friendly)
- **Lower memory**: no per-node object overhead vs LinkedList's 24 bytes/node
- **Faster in practice**: sequential array access vs pointer-chasing in LinkedList

`LinkedList` advantages:
- Allows null elements
- O(1) removal **at arbitrary position** when you have the node reference (via its `listIterator`)
- Implements both `Deque` and `List` (if you need both interfaces)

Rule: use `ArrayDeque` for stack (`push`/`pop`) and queue (`offer`/`poll`). `LinkedList` only if you need `List` + `Deque` combined.

---

**Q36. What is the `ForkJoinPool.ManagedBlocker` interface used for?**

When a ForkJoin worker needs to block (IO, external lock), it reduces the pool's parallelism. `ManagedBlocker` signals the pool: "I'm about to block, please compensate by potentially creating a new spare thread."

```java
class IOBlocker implements ForkJoinPool.ManagedBlocker {
    private byte[] result;
    private boolean done = false;
    
    @Override
    public boolean block() throws InterruptedException {
        result = readFromFile();  // Blocking operation
        done = true;
        return true;
    }
    
    @Override
    public boolean isReleasable() { return done; }
}

ForkJoinPool.managedBlock(new IOBlocker());
```

Used internally by `CompletableFuture` when blocking inside ForkJoin. If not used, blocking in ForkJoin workers starves the pool.

---

**Q37. Explain `ThreadLocal` variable — use cases and cleanup.**

`ThreadLocal<T>` provides a per-thread instance of T. Common uses:
- Request context propagation (current user, trace ID)
- Expensive non-thread-safe object reuse (e.g., `SimpleDateFormat`)
- Avoiding passing context as parameters through call chains

```java
ThreadLocal<UserContext> contextHolder = new ThreadLocal<>();

// Set on request entry:
contextHolder.set(extractContextFromRequest(request));

// Access anywhere in the call chain:
UserContext ctx = contextHolder.get();

// CRITICAL: Always remove in finally on thread pool threads:
try { processRequest(); }
finally { contextHolder.remove(); }
```

Failure to remove causes: memory leaks (context objects accumulate per thread), security bugs (previous request's context seen by next request on same thread).

---

**Q38. What is a `Semaphore` and how does it differ from a lock?**

A lock is mutual exclusion — one thread at a time. A `Semaphore` has a count of `N` permits — up to N threads can proceed concurrently.

```java
// Allow max 10 concurrent DB connections:
Semaphore connectionSemaphore = new Semaphore(10);

void queryDatabase(Query q) throws InterruptedException {
    connectionSemaphore.acquire();  // Blocks if 10 already acquired
    try {
        return executeQuery(q);
    } finally {
        connectionSemaphore.release();  // Always release
    }
}
// Useful for: connection pool guards, rate limiting, bounded resource access
```

Unlike locks: semaphres have no concept of "owner" — any thread can release (even one that didn't acquire).

---

**Q39. What is `CountDownLatch` and when would you use it over `CyclicBarrier`?**

`CountDownLatch(n)`: one or more threads wait until n events have occurred (countdown to zero). One-time use.

`CyclicBarrier(n)`: N threads wait for each other at a barrier point; reusable after all arrive.

```java
// CountDownLatch: wait for multiple services to initialize
CountDownLatch ready = new CountDownLatch(3);
startService(paymentService, ready::countDown);
startService(fraudService, ready::countDown);
startService(auditService, ready::countDown);
ready.await();  // Block until all 3 services are ready
startAcceptingTraffic();

// CyclicBarrier: parallel computation phases
CyclicBarrier barrier = new CyclicBarrier(4);
// Each worker computes its chunk, waits at barrier, then all merge results
```

---

**Q40. What is the difference between `synchronized` instance method and `synchronized` class method?**

- Instance method: lock is the **instance** (`this`) — other threads can call `synchronized` methods on different instances concurrently
- Static method: lock is the **Class object** — shared across all instances

```java
class Counter {
    private int instanceCount = 0;
    private static int globalCount = 0;
    
    public synchronized void incrementInstance() {  // Locks 'this'
        instanceCount++;
    }
    
    public static synchronized void incrementGlobal() {  // Locks Counter.class
        globalCount++;
    }
}
// Two Counter instances can both run incrementInstance() simultaneously
// Only one thread can run incrementGlobal() at a time, across all instances
```

---

## SECTION D — Java 8+, Performance, and Production (Q41–Q60)

> [!NOTE]
> **Foundational Reading**  
> See [Part 6: Java 8+ Functional Programming](Part6_Chapter6_Java8_Functional.md) and [Part 7: JVM Deep Dive & Performance](Part7_Chapter7_JVM_Performance.md) for memory and execution profiling.


**Q41. What is the difference between `map()` and `flatMap()` for both `Stream` and `Optional`?**

`Stream.map(f)`: applies `f` to each element, returns `Stream<R>` where R is f's return type. If f returns `Stream<R>`, you get `Stream<Stream<R>>`.

`Stream.flatMap(f)`: applies `f` (returning `Stream<R>`) to each element, then flattens all those streams into a single `Stream<R>`.

```java
// map: one-to-one
Stream<Integer> lengths = Stream.of("hello", "world").map(String::length);  // [5, 5]

// flatMap: one-to-many
Stream<Character> chars = Stream.of("ab", "cd").flatMap(
    s -> s.chars().mapToObj(c -> (char) c));  // [a, b, c, d]

// Optional.flatMap: prevents Optional<Optional<T>>
Optional<String> userId = Optional.of("order123");
Optional<User> user = userId.flatMap(id -> userRepo.findById(id));  // Optional<User>
// vs. map: Optional<Optional<User>> if userRepo.findById returns Optional<User>
```

---

**Q42. What are the performance implications of parallel streams for IO-bound operations?**

Parallel streams use `ForkJoinPool.commonPool()` — a fixed-size pool of platform threads. IO-bound tasks block these threads, starving other work in the same pool (other parallel streams, `CompletableFuture` without custom executor).

For IO-bound parallel work:
1. Use `CompletableFuture` with a dedicated `ExecutorService` sized for IO
2. Java 21: use virtual threads — IO blocking yields the OS thread, no pool starvation

```java
// WRONG: IO in parallel stream
items.parallelStream().map(item -> callAPI(item)).collect(toList());

// CORRECT: dedicated IO executor
ExecutorService ioPool = Executors.newFixedThreadPool(50);
List<Future<Result>> futures = items.stream()
    .map(item -> ioPool.submit(() -> callAPI(item)))
    .toList();
List<Result> results = futures.stream().map(f -> f.get()).collect(toList());
```

---

**Q43. Explain how `record` (Java 16+) differs from a regular POJO class.**

Records are transparent, immutable data carriers. Auto-generated: constructor, `equals()`, `hashCode()`, `toString()`, and accessors named after components.

```java
record Money(BigDecimal amount, String currency) {}
// Equivalent to: final class with private final fields, canonical constructor,
// equals/hashCode/toString, public accessors amount() and currency()
```

Cannot: extend other classes, declare non-static fields, have setter methods.
Can: implement interfaces, add custom constructors (compact constructor for validation), add custom methods, be generic.

**Compact constructor** (for validation):
```java
record Money(BigDecimal amount, String currency) {
    Money {  // Compact constructor: parameters already assigned to fields
        Objects.requireNonNull(amount);
        if (amount.compareTo(BigDecimal.ZERO) < 0) throw new IllegalArgumentException();
    }
}
```

---

**Q44. What are sealed classes (Java 17+) and how do they enable exhaustive pattern matching?**

Sealed classes restrict which classes can extend/implement them. Combined with `switch` pattern matching, the compiler can verify exhaustiveness.

```java
sealed interface PaymentResult permits Success, Failure, Pending {}
record Success(String txnId, BigDecimal amount) implements PaymentResult {}
record Failure(String code, String message, boolean retryable) implements PaymentResult {}
record Pending(String txnId, Instant expectedAt) implements PaymentResult {}

// Exhaustive switch — compiler error if any case missing:
String status = switch (result) {
    case Success s -> "Succeeded: " + s.txnId();
    case Failure f -> "Failed: " + f.code() + (f.retryable() ? " (retry)" : "");
    case Pending p -> "Pending until " + p.expectedAt();
    // No default needed — sealed class, compiler knows all subtypes
};
```

---

**Q45. What are text blocks (Java 15+) and how do they handle indentation?**

Text blocks are multi-line string literals starting with `"""`. Java automatically strips common leading whitespace (the incidental indentation).

```java
String json = """
    {
        "payment_id": "P123",
        "amount": 100.00,
        "currency": "USD"
    }
    """;
// Indent stripped to content level. Trailing """ position determines stripping.
// Result: no leading spaces before {

// Aligned to closing """:
String aligned = """
    SELECT id, amount
    FROM payments
    WHERE status = 'ACTIVE'
    """;  // 4 spaces of incidental indent stripped
```

---

**Q46. How does invokedynamic bytecode instruction enable lambda expressions?**

`invokedynamic` is a JVM instruction that delays method binding to runtime via a **bootstrap method**. For lambdas:
1. Compiler emits `invokedynamic` with bootstrap: `LambdaMetafactory.metafactory`
2. First invocation: `metafactory` generates a class implementing the SAM interface, linking it to the compiled lambda body (a static method in the enclosing class)
3. `metafactory` returns a `ConstantCallSite` bound to an instance of the generated class
4. Subsequent invocations: `CallSite` is direct — no more bootstrap overhead

Benefits over anonymous classes: lazy class generation, JIT can further optimize, no `.class` file on disk per lambda, less startup classloading.

---

**Q47. What is autoboxing and when does it cause performance problems?**

Autoboxing/unboxing: automatic conversion between primitives and wrapper types. Generated by compiler as `Integer.valueOf(i)` and `intValue()`.

Performance problems:
```java
// Creating 1M Integer objects (vs 1M ints):
List<Integer> list = new ArrayList<>();
for (int i = 0; i < 1_000_000; i++) {
    list.add(i);  // Each: Integer.valueOf(i) → new Integer for i > 127
}
// Memory: 16 bytes × 1M = 16MB (vs 4MB for int[])
// GC pressure from 873,000 + new Integer objects

// Unboxing NPE:
Map<String, Integer> map = new HashMap<>();
int count = map.get("key");  // NullPointerException! map returns null, unboxing null crashes

// Fix: primitives when possible
// int[] instead of List<Integer>
// IntStream instead of Stream<Integer>
// EnumMap<Key, LongAdder> instead of ConcurrentHashMap<Key, AtomicLong>
```

---

**Q48. Explain the difference between `Comparable.compareTo()` returning negative, zero, positive and what happens in `Collections.sort()` when this contract is violated.**

`compareTo()` contract:
- Negative: this < other
- Zero: this == other (for order; not required to equal equals())
- Positive: this > other

Transitivity required: if `a < b` and `b < c` then `a < c`.

Tim sort (Java's `Arrays.sort`/`Collections.sort`) assumes this contract. Violating it causes:
- Infinite loops (sort algorithm never converges)
- `IllegalArgumentException: Comparison method violates its general contract!` (Java 7+ with `-XX:+UseParallelSortAlgorithm` and sort detection)
- Silent data corruption (wrong ordering)

Common violation: `return o1.hashCode() - o2.hashCode()` — integer overflow makes positive values appear negative.

---

**Q49. What is the difference between `Enumeration` and `Iterator`?**

`Enumeration` (Java 1.0): `hasMoreElements()`, `nextElement()`. Two-method interface. No `remove()`. Not fail-fast.

`Iterator` (Java 1.2): `hasNext()`, `next()`, `remove()`. Fail-fast (throws `ConcurrentModificationException`). `ListIterator` also adds `add()`, `set()`, `previous()`.

`Enumeration` is legacy — used only with old classes (`Vector`, `Hashtable`, `Stack`). Always prefer `Iterator` (or enhanced for-loop, which uses `Iterator`).

---

**Q50. Why is `String` immutable in Java and what are the benefits?**

Design reasons:
1. **Thread safety**: multiple threads can share String references without synchronization
2. **Interning / String pool**: immutability makes pool safe — you can safely cache and share Strings
3. **Security**: class names, passwords, file paths used as Strings would be vulnerable if mutable (change after security check)
4. **HashMap key safety**: mutable keys whose hashCode changes after insertion permanently corrupt the map
5. **Caching hashCode**: String caches its `hashCode()` result (computed once, reused — field `hash` initialized lazily)

Java 9 compact strings: `String` stores `byte[]` with a `coder` field (LATIN1 or UTF16). Latin1 strings use 1 byte/char instead of 2.

---

**Q51–Q70** *(Summary format — full depth in practice sessions)*

**Q51. How does `WeakReference`, `SoftReference`, and `PhantomReference` differ?**
Weak: GC can collect anytime when no strong ref. Soft: GC collects under memory pressure (cache use case). Phantom: GC has collected the object; `get()` always returns null; useful for post-mortem cleanup via `ReferenceQueue`.

**Q52. What is a classloading deadlock?**
Thread A holds ClassLoader1's lock, needs ClassLoader2 to resolve a class. Thread B holds ClassLoader2's lock, needs ClassLoader1. JVM detects and logs class hierarchy circular dependency.

**Q53. When does `static` initialization block run vs field initializers?**
Initialization order: static fields/blocks in declaration order. Run during class initialization (first active use).

**Q54. What is method hiding vs method overriding?**
Overriding: instance method in subclass replaces parent's. Called via polymorphism. Method hiding: static method in subclass hides parent's static method. Called based on reference type, not runtime type. No polymorphism.

**Q55. Explain the difference between `StringBuilder` and `StringBuffer`.**
`StringBuffer`: all methods synchronized — thread-safe but slow. `StringBuilder`: not synchronized — single-threaded use. Always use `StringBuilder`. JIT can further optimize it with escape analysis (allocate on stack).

**Q56. What causes `OutOfMemoryError: GC overhead limit exceeded`?**
JVM spending >98% of time in GC and recovering <2% of heap. Protection mechanism preventing endless GC thrashing. Fix: reduce object retention, increase heap, fix memory leak.

**Q57. What is a safepoint and what operations require all threads to be at safepoints?**
Safepoints are places in bytecode where thread state is fully known (JVM can pause). Required for: GC (STW phases), deoptimization, class redefinition, thread dump, biased lock revocation.

**Q58. What is `LongAdder` and when is it better than `AtomicLong`?**
`LongAdder` maintains a cell array per CPU (reduces false sharing). Under contention, threads update their own cell; `sum()` aggregates. Better throughput under high contention. `AtomicLong` better for single-value reads with low contention.

**Q59. Explain how `CompletableFuture.allOf()` works and a common misuse.**
`allOf(f1, f2, f3)` returns a `CompletableFuture<Void>` that completes when all complete. Misuse: calling `.join()` on the intermediate `allOf` future and ignoring results. Correct: call `thenApply` to collect results from the original futures.

**Q60. What is a `ScheduledExecutorService` and how does it handle exceptions?**
`scheduleAtFixedRate` / `scheduleWithFixedDelay`. CRITICAL: if a task throws an unchecked exception, the recurring task **silently stops**. No error — `getScheduledFuture().isDone()` returns `true`. Always wrap task in try-catch and log.

---

## SECTION E — Architecture, System Design, and Edge Cases (Q61–Q100)

> [!NOTE]
> **Foundational Reading**  
> For architectural fault-tolerance patterns, see [Part 4: Exception Handling](Part4_Chapter4_Exception_Handling.md) and [Part 10: Production Projects](Part10_Chapter10_Production_Projects.md).


**Q61. How would you implement a distributed rate limiter?**
Token bucket per client in Redis with TTL. Lua script for atomic INCR + check. Local token bucket caches recent decisions (fast path). Redis only for cross-node enforcement. See Chapter 5 for full implementation.

**Q62. How do you design for backward compatibility in a Java API library?**
Never remove public methods/classes. Deprecate with `@Deprecated` + Javadoc explaining replacement. Add optional parameters as overloaded methods. Version the API package (`api.v2`). Use semantic versioning. Interface additions: provide default methods (Java 8+) to avoid breaking all implementations.

**Q63. How does Java's try-with-resources work at bytecode level?**
Compiler generates: try block calls `close()` in `finally`. If `close()` throws AND the body threw, the body exception is primary and `close()` exception is suppressed via `addSuppressed()`. Accesses `Throwable.getSuppressed()` to recover all suppressed exceptions.

**Q64. What is method overloading resolution and what are ambiguity pitfalls?**
Java selects the most specific applicable method at compile time (static dispatch): exact type > widening > autoboxing > varargs. Pitfall: `null` is ambiguous for overloads taking different reference types → compiler error. `Long.valueOf(null)` is ambiguous — `Long` or `long` overload?

**Q65. Explain Java's exception handling in CompletableFuture chains.**
Exceptions in stages wrap into `CompletionException`. `exceptionally()` transforms exception to value. `handle()` receives both result and exception (either may be null). `whenComplete()` receives both but cannot transform. Exceptions propagate through dependent stages unless handled.

**Q66. What is the difference between `Executor`, `ExecutorService`, and `ScheduledExecutorService`?**
`Executor`: single `execute(Runnable)`. `ExecutorService`: adds `submit(Callable)`, `shutdown()`, `awaitTermination()`, `invokeAll/Any()`. `ScheduledExecutorService`: adds `schedule()`, `scheduleAtFixedRate()`, `scheduleWithFixedDelay()`.

**Q67. How do you prevent SQL injection in Java?**
Always use `PreparedStatement` with parameterized queries. Never concatenate user input into SQL strings. ORM frameworks (JPA/Hibernate) use prepared statements by default. Validate and whitelist table/column names separately (can't be parameterized). Use stored procedures where appropriate.

**Q68. What is the `Phaser` class and when is it superior to `CountDownLatch`?**
`Phaser` supports multiple phases. After all parties complete a phase, the phaser advances to the next phase automatically. Parties can register/deregister dynamically (unlike `CyclicBarrier`). Used for multi-stage parallel algorithms where work is divided into phases.

**Q69. Explain the "Double-Checked Locking" pattern and why `volatile` is essential.**
Without `volatile`: JIT/CPU may publish the reference to the object before the constructor completes (partial construction). Another thread seeing non-null might access an incompletely initialized object. `volatile` creates a happens-before: all constructor writes happen-before the non-null volatile read.

**Q70. How do you handle backpressure in a Java data pipeline?**
Use bounded `BlockingQueue` (e.g., `ArrayBlockingQueue`). When queue is full, producer blocks (`put()`) or rejects (`offer()`). This creates natural backpressure: slow consumers slow down producers. For reactive systems: Project Reactor / RxJava `Flux` with `onBackpressureBuffer/Drop/Error` strategies. For Kafka consumers: stop polling if processing lag exceeds threshold.

---

### Q71–Q100 Quick Reference (Interview Starters)

**Q71**: What is `ServiceLoader` SPI? *Discover implementations of interface at runtime from classpath/modules.*

**Q72**: Explain `instanceof` pattern matching (Java 16+). *`if (obj instanceof Payment p) { p.getAmount(); }` — cast-free type check.*

**Q73**: What are switch expressions vs switch statements? *Switch expressions (`->`  syntax) return values and must be exhaustive; no fall-through.*

**Q74**: What is `var` in Java 10+ and its limitations? *Local variable type inference; cannot use on method params, fields, or when type is ambiguous.*

**Q75**: What are JVM ergonomics? *JVM auto-configures heap, GC threads, etc. based on available CPU count and physical memory.*

**Q76**: What is NUMA and how does ZGC handle it? *Non-Uniform Memory Access: NUMA-aware ZGC allocates memory on the local NUMA node of the allocating thread.*

**Q77**: Explain `finalize()` removal from Java 18+. *Security risk, performance issue — GC overhead, no timing guarantee. Use `AutoCloseable` instead.*

**Q78**: What is Project Panama in Java? *Foreign Function & Memory API (Java 22 stable) — interop with native code without JNI overhead.*

**Q79**: What are structured concurrency (Java 21)? *Scoped task lifecycle — child threads are scoped to a parent `StructuredTaskScope`; parent waits for all children before completing.*

**Q80**: How do Java records interact with serialization? *Records are serializable if they implement `Serializable`. Deserialization uses the canonical constructor (guarantees invariants).*

**Q81**: What is a `WeakHashMap` and when would you use it? *Keys are weakly referenced — entries are automatically removed when key is GCed. Cache where entries become irrelevant when key is unreachable.*

**Q82**: What causes `StackOverflowError` and how do you fix recursive code? *Call stack exceeds max size (default ~512KB). Fix: convert to iterative with explicit stack, use tail recursion (JVM doesn't optimize), increase -Xss.*

**Q83**: Explain `CopyOnWriteArrayList` consistency model during iteration. *Snapshot at creation — iterator sees the list state at iterator creation time. Writes don't affect ongoing iterations. Safe but reads are "stale" if written during iteration.*

**Q84**: What is lazy initialization and thread safety? *Initialize object on first access. Thread-safe options: synchronized, double-checked locking with volatile, static holder idiom (preferred), `AtomicReference.updateAndGet()`.*

**Q85**: What are Java annotation processors? *`AbstractProcessor` runs at compile time. Can generate code, validate constraints. Used by Lombok, Mapstruct, Dagger. Run as javac plugin.*

**Q86**: What is serialization and its security risks? *`ObjectInputStream.readObject()` can invoke constructors/methods on malicious bytecodes — Java deserialization attacks (Apache Commons Collections CVE). Fix: use JSON/XML instead, whitelist allowed classes, use `ObjectInputFilter`.*

**Q87**: How do you implement retry with exponential backoff? *Track attempt count. Sleep: `baseDelay × 2^attempt` + random jitter. Cap at max delay. See [Part 4: Exception Handling](Part4_Chapter4_Exception_Handling.md#retry-logic-with-exponential-backoff) for full implementation.*

**Q88**: What is a `ReentrantReadWriteLock.readLock()` starvation problem? *Under continuous read load, writers may starve (never get write lock). Fix: `new ReentrantReadWriteLock(true)` — fair mode alternates reader/writer preference.*

**Q89**: Explain `String.format()` vs `StringBuilder` performance. *`String.format()` is ~5-10x slower parsing the format string each call. Use for logging/display. Use `StringBuilder` in tight loops or hot paths.*

**Q90**: What is an `IdentityHashMap`? *Uses `==` (reference equality) instead of `equals()` for key comparison. Used when you need to map object IDENTITY, not logical equality (serialization frameworks, proxy/wrapper identity maps).*

**Q91**: What is `ForkJoinPool.commonPool().getParallelism()`? *Returns parallelism level (usually `availableProcessors() - 1`). Set with `-Djava.util.concurrent.ForkJoinPool.common.parallelism=N`.*

**Q92**: How does `CompletableFuture` handle timeout scenarios? *`orTimeout(timeout, unit)` (Java 9+): completes exceptionally with `TimeoutException` after timeout. `completeOnTimeout(value, timeout, unit)`: completes with default value.*

**Q93**: What is `NavigableMap` and which methods does it add? *Extends `SortedMap`; adds: `ceilingKey()`, `floorKey()`, `higherKey()`, `lowerKey()`, `descendingMap()`, `subMap(from, fromInclusive, to, toInclusive)`. Implemented by `TreeMap` and `ConcurrentSkipListMap`.*

**Q94**: Explain the memory layout of a Java object vs a C struct. *Java object: header (12-16 bytes: mark word + class pointer) + fields (with alignment padding). A `Long` in C: 8 bytes. `Long` in Java: 16 bytes. `int[]` in Java: 16 bytes header + 4×n bytes data.*

**Q95**: What is JIT deoptimization and when does it happen? *JVM compiles code aggressively based on TypeProfile (e.g., assume only one concrete type). If a new type appears, the compiled code may be invalid → deoptimize back to interpreter → recompile.*

**Q96**: How would you detect a memory leak in production? *1. Monitor heap growth with `jstat -gcutil`. 2. Capture heap dump: `jmap -dump`. 3. Analyze with Eclipse MAT: find top retained objects. 4. Look for `GC roots → static fields → large collections`.*

**Q97**: What is `ThreadMXBean` and how do you use it in production monitoring? *JMX bean for thread metrics: `getThreadCount()`, `getPeakThreadCount()`, `findDeadlockedThreads()`, `getThreadInfo(id)`. Expose via JMX, Micrometer — essential for diagnosing deadlocks and thread pool exhaustion.*

**Q98**: Explain Java's `Unsafe` class and its use in standard library. *`sun.misc.Unsafe` provides low-level operations: CAS, direct memory allocation, field offset access. Used by: `AtomicInteger`, `ConcurrentHashMap`, `SelectorImpl`. Forbidden to use directly in application code — access restricted in Java 9+ modules.*

**Q99**: What is `CompletableFuture.thenCompose()` vs `thenApply()`? *`thenApply(f)`: f returns T → stage result is T. `thenCompose(f)`: f returns `CompletableFuture<T>` → stage result is T (flattens). Use `thenCompose` when async operations chain: the next operation also is asynchronous.*

**Q100**: How would you design a Java-based circuit breaker from scratch? *State machine: CLOSED → OPEN (after N failures) → HALF_OPEN (after timeout) → CLOSED (if probe success) or OPEN (if probe failure). Track failure count with `AtomicInteger`. State with `AtomicReference<State>`. Time windows with `Instant`. See [Part 4: Exception Handling](Part4_Chapter4_Exception_Handling.md#circuit-breaker-pattern) for complete state machine implementation.*

---

## Chapter Navigation

| [← Part 8: Advanced DSA Mastery](Part8_Chapter8_Advanced_DSA.md) | [Master Index (README)](README.md) | [Part 10: Production Projects →](Part10_Chapter10_Production_Projects.md) |
|:---:|:---:|:---:|
| 🧮 **Pattern-First DSA** | 📚 **Curriculum Portal** | 🏗️ **5 Production-Hardened Projects** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
