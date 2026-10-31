# Part 6: Java 8 & Functional Programming (From Syntax to Internals)

> **Chapter 6: Lambda, Streams, and Functional Design**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-invokedynamic%20%26%20Stream%20Pipelines-darkblue?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Lambdas and Streams are not syntactic sugar. They are a different way of thinking about data transformation — one that the JVM can optimize in ways loops cannot."*

---

## Navigation
[← Previous: Part 5 — Concurrency & Parallelism](Part5_Chapter5_Concurrency.md) | [📚 Master Index](README.md) | [Next: Part 7 — JVM Performance & Profiling →](Part7_Chapter7_JVM_Performance.md)

---

## Table of Contents
- [6.1 Lambda Internals — invokedynamic](#61-lambda-internals--invokedynamic)
  - [Why Not Anonymous Inner Classes?](#why-not-anonymous-inner-classes)
- [6.2 Functional Interfaces](#62-functional-interfaces)
  - [Writing Your Own Functional Interface](#writing-your-own-functional-interface)
- [6.3 Stream Internals — Lazy Evaluation Pipeline](#63-stream-internals--lazy-evaluation-pipeline)
  - [Source-Level Stream Walkthrough](#source-level-stream-walkthrough)
  - [Stateless vs Stateful Operations](#stateless-vs-stateful-operations)
- [6.4 Stream Operations Reference](#64-stream-operations-reference)
- [6.5 Collectors Deep Dive](#65-collectors-deep-dive)
- [6.6 Optional — Correct Usage](#66-optional--correct-usage)
- [6.7 Method References](#67-method-references)
- [6.8 Parallel Streams — Danger Zone](#68-parallel-streams--danger-zone)
- [6.9 Performance: Loops vs Streams](#69-performance-loops-vs-streams)
- [6.10 Real-World Functional Patterns](#610-real-world-functional-patterns)
  - [Event Processing Pipeline](#event-processing-pipeline)
  - [DSA with Streams](#dsa-with-streams)
- [6.11 Staff Engineer Perspective](#611-staff-engineer-perspective)
  - [When Streams Hurt Readability (Use Loops Instead)](#when-streams-hurt-readability-use-loops-instead)
  - [Functional Composition Patterns](#functional-composition-patterns)
- [6.12 MCQ Questions](#612-mcq-questions)
- [6.13 Coding Exercises](#613-coding-exercises)
  - [Exercise 1 — Stream-Based Report Generator](#exercise-1--stream-based-report-generator)
  - [Exercise 2 — Functional Validator Chain](#exercise-2--functional-validator-chain)
  - [Exercise 3 — Frequency Analysis with Primitive Streams](#exercise-3--frequency-analysis-with-primitive-streams)
- [6.14 Debugging Scenarios](#614-debugging-scenarios)
  - [Debugging Scenario 1 — Stream Consumed Twice](#debugging-scenario-1--stream-consumed-twice)
  - [Debugging Scenario 2 — Parallel Stream Race Condition](#debugging-scenario-2--parallel-stream-race-condition)
- [6.15 Architecture-Level Interview Question](#615-architecture-level-interview-question)
  - [Architecture Overview](#architecture-overview)
  - [Implementation Sketch](#implementation-sketch)
  - [Key Design Decisions](#key-design-decisions)
- [Chapter Navigation](#chapter-navigation)

---

## 6.1 Lambda Internals — invokedynamic

A common misconception is that lambdas compile to anonymous inner classes. They do not.

```java
// You write:
Runnable r = () -> System.out.println("Hello");

// Naive assumption: compiler generates:
// new Runnable() { public void run() { System.out.println("Hello"); } }
// WRONG

// What actually happens at bytecode level:
// 1. Compiler generates a STATIC method: lambda$main$0
// 2. At the call site, it emits: INVOKEDYNAMIC
// 3. At runtime, LambdaMetafactory creates a class implementing the SAM interface
//    and links it to the static method

javap -c -verbose MyClass.class:
// invokedynamic #0:run:()Ljava/lang/Runnable;  ← first execution: calls bootstrap
// Bootstrap: java/lang/invoke/LambdaMetafactory::metafactory
// Spin a class, wire it to lambda$main$0, return a CallSite

// The spun class is cached — second invocation reuses it
// Benefit over anonymous class: JVM can optimize at runtime via MethodHandles
```

```mermaid
flowchart LR
    CallSite["invokedynamic Instruction
(Emitted by javac in bytecode)"] --> BSM["Bootstrap Method (BSM)
LambdaMetafactory.metafactory()"]
    BSM --> InnerSpin["Runtime Class Spin
Generates lightweight SAM implementation"]
    InnerSpin --> MethodHandle["MethodHandle Link
Points directly to generated static method"]
    MethodHandle --> Exec["Subsequent Invocations
Direct JIT call via CallSite (Zero overhead)"]

    style CallSite fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px;
    style BSM fill:#fff8e1,stroke:#ffa000,stroke-width:2px;
    style Exec fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
```


### Why Not Anonymous Inner Classes?

| | Anonymous Inner Class | Lambda |
|---|---|---|
| Class file | Separate `.class` file on disk | Generated at runtime, not on disk |
| `this` reference | Enclosing class | Same as enclosing method scope |
| Capture | Can capture fully | Must be effectively final |
| Performance | Class loading cost | Just a MethodHandle lookup |
| Serialization | Needs Serializable | Through SerializedLambda |

---

## 6.2 Functional Interfaces

A functional interface has exactly one abstract method (SAM = Single Abstract Method). It can have default methods, static methods, and `Object` methods.

```java
// Built-in functional interfaces (java.util.function):

// Function<T, R>: transform T → R
Function<String, Integer> parser = Integer::parseInt;
Function<Integer, String> toString = Object::toString;

// Compose vs andThen:
Function<String, Integer> clean = str -> str.trim().length();
Function<Integer, String> classify = n -> n > 5 ? "LONG" : "SHORT";
Function<String, String> pipeline = clean.andThen(classify);  // clean first, then classify
// compose: apply argument function first
Function<String, String> pipeline2 = classify.compose(clean);  // same as above

// Predicate<T>: T → boolean
Predicate<String> nonEmpty = s -> !s.isEmpty();
Predicate<String> longEnough = s -> s.length() > 10;
Predicate<String> valid = nonEmpty.and(longEnough);    // both must be true
Predicate<String> either = nonEmpty.or(longEnough);    // either must be true
Predicate<String> invalid = valid.negate();            // flip

// Consumer<T>: T → void (side effects)
Consumer<Payment> logger = p -> log.info("Processing {}", p.getId());
Consumer<Payment> auditor = p -> auditService.record(p);
Consumer<Payment> both = logger.andThen(auditor);  // chain consumers

// Supplier<T>: () → T (lazy production)
Supplier<Connection> connectionFactory = () -> pool.acquire();
// Used for lazy evaluation, deferred computation:
Optional.orElseGet(() -> expensiveDefault());  // only called if Optional is empty

// BiFunction<T, U, R>: (T, U) → R
BiFunction<BigDecimal, BigDecimal, BigDecimal> add = BigDecimal::add;

// UnaryOperator<T>: T → T (special case of Function<T,T>)
UnaryOperator<String> trim = String::trim;

// BinaryOperator<T>: (T, T) → T (special case of BiFunction<T,T,T>)
BinaryOperator<BigDecimal> addMoney = BigDecimal::add;

// Primitive specializations (AVOID BOXING):
IntFunction<String>      // int → R
ToIntFunction<T>         // T → int
IntUnaryOperator         // int → int
IntBinaryOperator        // (int, int) → int
IntPredicate             // int → boolean
IntConsumer              // int → void
IntSupplier              // () → int
// Use these when working with primitives — avoids autoboxing!
```

### Writing Your Own Functional Interface

```java
// Mark with @FunctionalInterface to get compile-time error if accidentally adding 2nd abstract method
@FunctionalInterface
interface PaymentValidator<T> {
    ValidationResult validate(T payment) throws PaymentValidationException;
    
    // Default method: compose validators
    default PaymentValidator<T> and(PaymentValidator<T> other) {
        return payment -> {
            ValidationResult first = this.validate(payment);
            if (!first.isValid()) return first;
            return other.validate(payment);
        };
    }
    
    // Static factory
    static <T> PaymentValidator<T> alwaysValid() {
        return p -> ValidationResult.valid();
    }
}

// Usage:
PaymentValidator<Payment> validator = 
    amountValidator
        .and(currencyValidator)
        .and(recipientValidator);
```

---

## 6.3 Stream Internals — Lazy Evaluation Pipeline

```text
Stream pipeline architecture:

                 SOURCE
    List<Order> orders = ...
                   |
         orders.stream()        ← create Stream backed by Spliterator
                   |
    [HEAD: SliceOps, StatefulOp state=null]
                   |
   .filter(o -> o.amount > 100)  ← INTERMEDIATE (lazy): creates FilterOp wrapping HEAD
                   |
   .map(Order::getCustomer)       ← INTERMEDIATE (lazy): creates MapOp wrapping FilterOp
                   |
   .sorted()                      ← INTERMEDIATE (STATEFUL: must see all elements)
                   |
   .limit(10)                     ← SHORT-CIRCUIT STATEFUL: stops after 10
                   |
   .collect(toList())             ← TERMINAL: triggers pipeline execution

Nothing executes until terminal operation!
When terminal is triggered:
 - Spliterator traverses source elements
 - Each element flows through all stages in the pipeline
 - No intermediate List<> created between stages!
```

### Source-Level Stream Walkthrough

```java
// What happens step by step for:
List<String> result = orders.stream()
    .filter(o -> o.isActive())
    .map(o -> o.getId())
    .limit(5)
    .collect(Collectors.toList());

// Step 1: stream() creates ReferencePipeline.Head backed by ArrayList Spliterator
// Step 2: filter() wraps Head in ReferencePipeline.StatelessOp (lazy, no data moves)
// Step 3: map() wraps filter stage in StatelessOp
// Step 4: limit() wraps map stage in StatefulOp with counter
// Step 5: collect() is terminal — begins traversal

// Internal traversal (for sequential stream):
// Spliterator.forEachRemaining(element -> {
//   if filter.test(element) {
//     mappedValue = map.apply(element)
//     if limit.canAccept() {
//       collector.accept(mappedValue)
//     } else {
//       cancel traversal (short-circuit)
//     }
//   }
// })
// Each element passes through ALL pipeline stages before next element is processed
// No intermediate array allocations!
```

### Stateless vs Stateful Operations

```java
// Stateless: each element processed independently, can be parallelized easily
filter(), map(), flatMap(), peek(), forEach()

// Stateful: must see multiple elements before emitting result
// These hurt parallelism — require coordination phases
sorted()     // must see ALL elements
distinct()   // must track seen elements
limit(n)     // short-circuit but tracks count
skip(n)      // tracks count

// Short-circuit: may stop early (both sides)
findFirst(), findAny(), anyMatch(), allMatch(), noneMatch(), limit()
```

---

## 6.4 Stream Operations Reference

```java
// Data for examples:
record Order(String id, String customerId, BigDecimal amount, String status) {}
List<Order> orders = loadOrders();

// --- INTERMEDIATE OPERATIONS ---

// filter: keep elements matching predicate
orders.stream().filter(o -> o.status().equals("ACTIVE"))

// map: transform each element
orders.stream().map(Order::amount)  // Stream<BigDecimal>

// flatMap: map + flatten (one-to-many transformation)
List<Order>
    .stream()
    .flatMap(customer -> customer.getOrders().stream())  // Stream of all orders, flattened

// flatMapToInt/Long/Double: flatMap to primitive stream (avoids boxing)
orders.stream().flatMapToInt(o -> IntStream.range(0, o.getItemCount()))

// distinct: remove duplicates (uses equals/hashCode)
ids.stream().distinct()

// sorted(): natural order; sorted(comparator): custom order
orders.stream().sorted(Comparator.comparing(Order::amount).reversed())

// limit(n): take at most n elements
orders.stream().limit(10)

// skip(n): discard first n elements
orders.stream().skip(pageNumber * pageSize).limit(pageSize)  // Pagination

// peek: observe without modifying (debugging only — don't use in production logic)
orders.stream()
    .peek(o -> log.debug("Before filter: {}", o.id()))
    .filter(o -> o.status().equals("ACTIVE"))
    .peek(o -> log.debug("After filter: {}", o.id()))
    .collect(toList())

// --- TERMINAL OPERATIONS ---

// collect: reduce to a container
List<Order> list = stream.collect(Collectors.toList());
Set<String> ids = stream.map(Order::id).collect(Collectors.toSet());
Map<String, List<Order>> byCustomer = stream.collect(Collectors.groupingBy(Order::customerId));

// reduce: fold elements to single value
Optional<BigDecimal> total = orders.stream()
    .map(Order::amount)
    .reduce(BigDecimal::add);

BigDecimal sum = orders.stream()
    .map(Order::amount)
    .reduce(BigDecimal.ZERO, BigDecimal::add);

// count
long activeCount = orders.stream().filter(o -> o.status().equals("ACTIVE")).count();

// min/max
Optional<Order> largest = orders.stream().max(Comparator.comparing(Order::amount));

// anyMatch / allMatch / noneMatch (short-circuits)
boolean hasLargeOrder = orders.stream().anyMatch(o -> o.amount().compareTo(TEN_THOUSAND) > 0);

// findFirst / findAny
Optional<Order> first = orders.stream().filter(o -> o.customerId().equals(id)).findFirst();
// findAny is faster for parallel streams (returns any match)

// forEach (side effects — prefer functional style when possible)
orders.stream().forEach(o -> processOrder(o));  // order NOT guaranteed for parallel

// toArray
Order[] arr = orders.stream().filter(...).toArray(Order[]::new);
```

---

## 6.5 Collectors Deep Dive

```java
// groupingBy: group by key
Map<String, List<Order>> byStatus = orders.stream()
    .collect(Collectors.groupingBy(Order::status));

// groupingBy with downstream collector:
Map<String, Long> countByStatus = orders.stream()
    .collect(Collectors.groupingBy(Order::status, Collectors.counting()));

Map<String, BigDecimal> sumByStatus = orders.stream()
    .collect(Collectors.groupingBy(
        Order::status,
        Collectors.mapping(Order::amount, 
                          Collectors.reducing(BigDecimal.ZERO, BigDecimal::add))
    ));

// partitioningBy: split into two groups (true/false)
Map<Boolean, List<Order>> partitioned = orders.stream()
    .collect(Collectors.partitioningBy(o -> o.amount().compareTo(LARGE_ORDER) > 0));

List<Order> largeOrders = partitioned.get(true);
List<Order> normalOrders = partitioned.get(false);

// joining: concatenate strings
String csv = orders.stream()
    .map(Order::id)
    .collect(Collectors.joining(", ", "[", "]"));
// → "[id1, id2, id3]"

// toMap: convert to a Map
Map<String, BigDecimal> orderAmounts = orders.stream()
    .collect(Collectors.toMap(
        Order::id,
        Order::amount,
        (existing, replacement) -> existing  // merge function: handle duplicate keys
    ));

// toUnmodifiableMap (Java 10+):
Map<String, Order> byId = orders.stream()
    .collect(Collectors.toUnmodifiableMap(Order::id, o -> o));

// Custom collector (advanced):
Collector<Order, BigDecimal[], BigDecimal> averageAmount = Collector.of(
    () -> new BigDecimal[]{BigDecimal.ZERO, BigDecimal.ZERO}, // supplier: [sum, count]
    (acc, order) -> { acc[0] = acc[0].add(order.amount()); acc[1] = acc[1].add(BigDecimal.ONE); },
    (acc1, acc2) -> new BigDecimal[]{acc1[0].add(acc2[0]), acc1[1].add(acc2[1])},
    acc -> acc[1].compareTo(BigDecimal.ZERO) == 0 ? BigDecimal.ZERO :
           acc[0].divide(acc[1], 2, RoundingMode.HALF_UP)
);
```

---

## 6.6 Optional — Correct Usage

> [!IMPORTANT]
> **Optional Design Intention**  
> `Optional` was designed exclusively as a method **return type** to explicitly communicate the absence of a value. Never use `Optional` as a method parameter, never store it in class fields (it does not implement `Serializable`), and never wrap collections in `Optional` (return empty collections instead).

```java
// Optional is for RETURN TYPES only — it is a way to express "may or may not return a value"
// NOT for method parameters, NOT for field types, NOT for collections

// WRONG: Optional as parameter (caller may pass Optional.empty() awkwardly):
public String processPayment(Optional<Payment> payment) { ... }  // BAD

// WRONG: Optional field:
class Order { Optional<Discount> discount; }  // BAD - just use Discount (nullable)

// WRONG: Optional.get() without isPresent():
String id = maybeOrder.get();  // Throws NoSuchElementException if empty! No better than null

// RIGHT:
Optional<Order> findOrder(String id) {
    return orderRepo.findById(id);  // Return Optional from repository
}

// Consume the result:
findOrder(id).ifPresent(order -> process(order));

findOrder(id)
    .filter(o -> o.status().equals("ACTIVE"))
    .map(Order::getTotal)
    .orElse(BigDecimal.ZERO);

findOrder(id)
    .orElseThrow(() -> new OrderNotFoundException(id));  // Throw if absent

findOrder(id)
    .orElseGet(() -> createDefaultOrder());  // Supplier: called only if empty

// map vs flatMap:
Optional<String> customerId = findOrder(id).map(Order::customerId);  // Optional<String>
Optional<Customer> customer = findOrder(id).flatMap(o -> findCustomer(o.customerId()));
// flatMap when mapping function returns Optional<T> (avoid Optional<Optional<T>>)

// ifPresentOrElse (Java 9+):
findOrder(id).ifPresentOrElse(
    order -> process(order),
    () -> log.warn("Order {} not found", id)
);

// or() (Java 9+): provide alternative Optional:
Optional<Order> resolved = findOrder(id)
    .or(() -> findArchivedOrder(id));  // Try archive if not in active orders
```

---

## 6.7 Method References

```java
// 4 types of method references:

// 1. Static method: ClassName::staticMethod
Function<String, Integer> parseInt = Integer::parseInt;
// Equivalent to: s -> Integer.parseInt(s)

// 2. Instance method (bound): instance::method
String prefix = "PYMT-";
Predicate<String> hasPrefix = prefix::equals;  // prefix is captured
// Equivalent to: s -> prefix.equals(s)

String str = "hello";
Supplier<String> upper = str::toUpperCase;  // bound to specific instance

// 3. Instance method (unbound): ClassName::instanceMethod  
Function<String, String> toUpper = String::toUpperCase;
// Equivalent to: s -> s.toUpperCase()
// First arg of Function is the receiver

Comparator<String> byLength = Comparator.comparing(String::length);
// String::length = Function<String, Integer>

// 4. Constructor: ClassName::new
Supplier<ArrayList<Order>> listFactory = ArrayList::new;
Function<Integer, ArrayList<Order>> sizedListFactory = ArrayList::new;
// chooses constructor matching functional interface signature
```

---

## 6.8 Parallel Streams — Danger Zone

```mermaid
flowchart TB
    subgraph CommonPool["ForkJoinPool.commonPool() (Shared JVM Wide)"]
        w1["Worker 1 (Stalled by HTTP I/O)"]
        w2["Worker 2 (Stalled by DB Query)"]
        w3["Worker 3 (Stalled by Socket Read)"]
    end
    CriticalTask["Parallel Stream Task (CPU bound)"] -.->|"BLOCKED! No available threads in common pool"| CommonPool
    
    style CommonPool fill:#ffebee,stroke:#c62828,stroke-width:2px;
    style CriticalTask fill:#fff3e0,stroke:#e65100,stroke-width:2px;
```


```java
// Parallel streams use ForkJoinPool.commonPool() — shared global resource
// Default size: Runtime.getRuntime().availableProcessors() - 1

// SAFE: stateless operations on large independent datasets
long count = largeList.parallelStream()
    .filter(this::isValid)
    .count();

// DANGER 1: Shared mutable state — data races
List<Order> largeOrders = new ArrayList<>();  // NOT thread-safe!
orders.parallelStream()
    .filter(o -> o.amount().compareTo(LARGE) > 0)
    .forEach(largeOrders::add);  // BUG: concurrent writes to ArrayList!

// Fix: use collectors (thread-safe)
List<Order> largeOrders = orders.parallelStream()
    .filter(o -> o.amount().compareTo(LARGE) > 0)
    .collect(Collectors.toList());  // toList() uses thread-safe accumulation

// DANGER 2: IO operations in parallel streams
orders.parallelStream()
    .map(o -> callExternalAPI(o))  // Blocks ForkJoinPool.commonPool()!
    // Starves other parallel streams + CompletableFuture that share commonPool

// Fix: use CompletableFuture with dedicated executor

// DANGER 3: Ordering — parallel stream may change encounter order
List<Integer> sorted = list.parallelStream()
    .sorted()
    .collect(toList());
// Correct — sorted() is stateful and gathers all elements before emitting
// But: forEachOrdered() ensures ordered consumption (performance cost)

// DANGER 4: Performance overhead for small collections
// Fork/Join has ~50-100 microseconds overhead
// Not worth it for < 10,000 elements with fast operations
// Always benchmark: parallelStream is NOT always faster!

// When parallel streams genuinely help:
// - Large collections (100K+ elements)
// - CPU-intensive per-element operations
// - Independence guaranteed (no shared state)
// - No IO calls in the pipeline
// - Order doesn't matter (or you use toList() which handles it)

// Custom pool for parallel stream (avoid common pool contamination):
ForkJoinPool customPool = new ForkJoinPool(4);
List<Result> results = customPool.submit(() ->
    orders.parallelStream()
        .map(this::compute)
        .collect(Collectors.toList())
).get();
```

---

## 6.9 Performance: Loops vs Streams

```java
// Benchmark insight (JMH results for 1M element sum):
// Sequential stream:  ~2.5 ms  — similar to for-loop after JIT optimizes
// For loop:           ~2.3 ms  — marginally faster (no pipeline overhead)
// IntStream (summing int):  ~1.5 ms  — no boxing: fastest
// Parallel stream:    ~0.9 ms  — meaningful gain for large + CPU-bound

// CRITICAL: avoid boxing in numeric operations
// SLOW (boxing):
long sum = numbers.stream()
    .mapToLong(Integer::longValue)   // actually: fine, toLong converts
    .sum();

// SLOWER (extra boxing):
long sum = numbers.stream()
    .map(n -> n * 2)      // Stream<Integer> — boxes each multiplication!
    .reduce(0, Integer::sum); // More boxing

// FAST: primitive streams
long sum = numbers.stream()
    .mapToLong(n -> n)    // Convert to LongStream once
    .map(n -> n * 2)      // No boxing — native long operations
    .sum();               // Terminal: no boxing

// IntStream.range for indexed iteration:
IntStream.range(0, 1_000_000)  // Primitive — no autoboxing
    .filter(i -> i % 2 == 0)
    .mapToLong(i -> (long) i * i)
    .sum();

// Stream memory implications:
// Stream pipeline itself: minimal (lazy)
// Intermediate List allocations: stream avoids them (vs collecting intermediate results)
// boxed() / mapToObj(): EXPLICIT boxing — red flag for hot paths
// But: collect(toList()) DOES allocate a new ArrayList
//     If you process elements but don't collect, streams avoid allocation entirely
```

---

## 6.10 Real-World Functional Patterns

### Event Processing Pipeline

```java
// FinTech transaction processing pipeline
record Transaction(String id, BigDecimal amount, String currency, String type,
                   String accountId, Instant timestamp) {}

class TransactionProcessor {
    
    public Map<String, BigDecimal> getDailySummary(List<Transaction> transactions,
                                                    LocalDate date) {
        return transactions.stream()
            .filter(t -> t.timestamp().atZone(UTC).toLocalDate().equals(date))
            .filter(t -> !"REVERSAL".equals(t.type()))
            .collect(Collectors.groupingBy(
                Transaction::accountId,
                Collectors.mapping(
                    Transaction::amount,
                    Collectors.reducing(BigDecimal.ZERO, BigDecimal::add)
                )
            ));
    }
    
    // Top N customers by spend
    public List<String> topSpenders(List<Transaction> txns, int n) {
        return txns.stream()
            .collect(Collectors.groupingBy(
                Transaction::accountId,
                Collectors.mapping(Transaction::amount,
                    Collectors.reducing(BigDecimal.ZERO, BigDecimal::add))
            ))
            .entrySet().stream()
            .sorted(Map.Entry.<String, BigDecimal>comparingByValue().reversed())
            .limit(n)
            .map(Map.Entry::getKey)
            .collect(Collectors.toList());
    }
    
    // Detect sequences of same-amount transactions within 5 minutes (fraud signal)
    public List<Transaction> detectSuspiciousSequences(List<Transaction> txns) {
        if (txns.size() < 2) return List.of();
        
        return IntStream.range(1, txns.size())
            .filter(i -> {
                Transaction prev = txns.get(i - 1);
                Transaction curr = txns.get(i);
                return prev.accountId().equals(curr.accountId())
                    && prev.amount().equals(curr.amount())
                    && Duration.between(prev.timestamp(), curr.timestamp())
                               .toMinutes() < 5;
            })
            .mapToObj(txns::get)
            .collect(Collectors.toList());
    }
}
```

### DSA with Streams

```java
// Two Sum — return indices of two numbers that sum to target
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    return IntStream.range(0, nums.length)
        .filter(i -> seen.containsKey(target - nums[i]))
        .mapToObj(i -> new int[]{seen.get(target - nums[i]), i})
        .findFirst()
        .orElseGet(() -> {
            // Side-effecting filling of map (use peek carefully in sequential streams)
            IntStream.range(0, nums.length).forEach(i -> seen.put(nums[i], i));
            return new int[]{-1, -1};
        });
}
// Note: for algorithmic correctness with streams, often cleaner to use direct loops
// Streams excel at data transformation, not imperative algorithms with state

// Flatten nested list
List<List<Integer>> nested = List.of(List.of(1,2), List.of(3,4), List.of(5));
List<Integer> flat = nested.stream().flatMap(Collection::stream).collect(Collectors.toList());

// Word frequency
Map<String, Long> freq = Arrays.stream(text.split("\\s+"))
    .map(String::toLowerCase)
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

---

## 6.11 Staff Engineer Perspective

### When Streams Hurt Readability (Use Loops Instead)

```java
// READABLE with stream:
List<String> activeIds = orders.stream()
    .filter(o -> "ACTIVE".equals(o.status()))
    .map(Order::id)
    .collect(toList());

// TOO COMPLEX — switch to loop:
// Streams with stateful lambdas, multiple accumulator variables, or complex side effects
// are harder to debug and maintain than equivalent for-loops.
// Rule: if you can't read the stream aloud as a sentence, use a loop.

// NEVER do this (mutable state in stream):
int[] counter = {0};  // Hack to get mutable int in lambda
orders.stream().forEach(o -> {
    counter[0]++;
    if (counter[0] % 100 == 0) flushBatch();  // BAD: stateful lambda
});
// Use loop instead — streams are not for stateful iteration

// GOOD use of stream — expressive data transformation:
Map<String, Optional<BigDecimal>> maxByCustomer = orders.stream()
    .collect(Collectors.groupingBy(
        Order::customerId,
        Collectors.mapping(Order::amount, Collectors.maxBy(Comparator.naturalOrder()))
    ));
```

### Functional Composition Patterns

```java
// Build a validator chain functionally:
List<Function<Order, ValidationResult>> validations = List.of(
    order -> validateAmount(order),
    order -> validateCurrency(order),
    order -> validateBlacklist(order)
);

ValidationResult result = validations.stream()
    .map(validator -> validator.apply(order))
    .filter(r -> !r.isValid())
    .findFirst()
    .orElse(ValidationResult.valid());

// Pipeline of transformations with error propagation using Result monad:
OrderResult result = OrderResult.of(rawOrder)
    .flatMap(this::normalizeOrder)
    .flatMap(this::validateOrder)
    .flatMap(this::enrichOrder)
    .flatMap(this::persistOrder)
    .onError(e -> notifyFailure(rawOrder, e));
```

---

## 6.12 MCQ Questions

**Q1.** What happens when you call `stream()` on a `List` and chain several `filter()` and `map()` operations without calling a terminal operation?

a) Each element is processed through all stages immediately  
b) Nothing — the pipeline is lazy; no work happens until terminal operation  
c) A new `List` is created for each intermediate operation  
d) A `NullPointerException` is thrown if any element is null  

**Answer: b)** — Streams are lazy. Intermediate operations (`filter`, `map`, `sorted`, etc.) build a pipeline description but do NOT process any elements until a terminal operation (`collect`, `count`, `findFirst`, etc.) is called.

---

**Q2.** Which of the following will cause a `ConcurrentModificationException`?

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
list.stream().filter(s -> { list.remove(s); return true; }).collect(toList());
```

a) Stream operations don't modify collections so it's fine  
b) Yes — modifying the backing collection during stream traversal throws CME  
c) Only if the stream is parallel  
d) Only for `LinkedList`, not `ArrayList`  

**Answer: b)** — Modifying the source collection during stream traversal violates the stream's non-interference requirement. `ArrayList`'s fail-fast iterator detects structural modification and throws `ConcurrentModificationException`.

---

**Q3.** What does `flatMap()` do that `map()` cannot?

a) Applies a `Predicate` instead of `Function`  
b) Processes null elements safely  
c) Flattens a stream of streams: `Stream<Stream<T>>` → `Stream<T>`  
d) Transforms elements in parallel  

**Answer: c)** — `map()` produces `Stream<Stream<T>>` if the mapping function returns a `Stream`. `flatMap()` additionally merges (flattens) all those inner streams into a single `Stream<T>`.

---

**Q4.** Why is using `parallelStream()` for IO-bound operations (like database calls) dangerous?

a) Parallel streams cannot handle checked exceptions  
b) They use ForkJoinPool.commonPool(), and blocking tasks starve other applications  
c) They require the collection to be thread-safe  
d) IO operations automatically serialize in parallel streams  

**Answer: b)** — `parallelStream()` uses `ForkJoinPool.commonPool()`, which is shared with `CompletableFuture` and other parallel operations. Blocking IO tasks tie up this shared pool, starving other async operations in the JVM.

---

**Q5.** What is the difference between `Optional.map()` and `Optional.flatMap()`?

a) `map()` can receive `null` return; `flatMap()` cannot  
b) `flatMap()` avoids `Optional<Optional<T>>` when the mapping function returns `Optional<T>`  
c) `map()` works for `Stream`; `flatMap()` works for `Optional` only  
d) `flatMap()` unwraps the inner value; `map()` does not  

**Answer: b)** — When your mapping function returns `Optional<T>`, `map()` produces `Optional<Optional<T>>` (awkward). `flatMap()` "flattens" this to `Optional<T>` — the outer Optional absorbs the inner one.

---

**Q6.** Which statement about `Collectors.toList()` in Java 10+ vs `Stream.toList()` in Java 16+ is TRUE?

a) They are identical; `Stream.toList()` is just an alias  
b) `Stream.toList()` returns an **unmodifiable** list; `Collectors.toList()` returns a modifiable `ArrayList`  
c) `Stream.toList()` preserves encounter order; `Collectors.toList()` does not  
d) `Collectors.toList()` is faster because it avoids boxing  

**Answer: b)** — `Stream.toList()` (Java 16+) returns an unmodifiable list (per the spec). `Collectors.toList()` returns a mutable `ArrayList` (implementation may vary). Use `Stream.toList()` when modification is not needed.

---

**Q7.** What is the correct way to get an element count that would require a `BigDecimal` (avoiding int overflow)?

a) `stream.count()` — returns `long` which is sufficient  
b) `stream.collect(Collectors.counting())` — returns `Long` which can overflow  
c) `stream.mapToLong(e -> 1L).sum()`  
d) All of the above return the correct count  

**Answer: a)** — `Stream.count()` returns `long` which holds up to ~9.2 × 10^18 elements - sufficient for any real collection. `Collectors.counting()` also returns `Long` (same range). There is no overflow concern for `count()` in practice.

---

**Q8.** Which is the MOST efficient way to sum an `int[]` using streams?

a) `Arrays.stream(arr).reduce(0, Integer::sum)` — boxing Integer class  
b) `Arrays.stream(arr).sum()` — returns IntStream with primitive sum  
c) `Arrays.stream(arr).boxed().collect(Collectors.summingInt(i -> i))`  
d) `Arrays.stream(arr).mapToObj(i -> i).mapToInt(i -> i).sum()`  

**Answer: b)** — `Arrays.stream(int[])` returns an `IntStream` (primitive). `.sum()` is a native primitive operation with no boxing. Options a, c, d either box unnecessarily or add layers of indirection.

---

**Q9.** What does `Comparator.comparing(Order::amount).thenComparing(Order::id)` do?

a) Creates a comparator that sorts by amount, then by id if amounts are equal  
b) Creates a comparator that sorts by both amount AND id simultaneously  
c) Throws an error because comparators cannot be chained  
d) Creates a parallel sorting comparator  

**Answer: a)** — `thenComparing()` is used as a tiebreaker: it only compares by `id` when `amount` values are equal. This is the correct idiom for multi-level sorting.

---

**Q10.** A lambda inside a stream operation captures a local variable from the enclosing method. Why must that variable be effectively final?

a) Because lambda runs on a different thread and might see stale values  
b) Because lambdas are compiled to static methods, and non-final locals cannot be captured by value safely — mutating after capture would cause an inconsistency  
c) Because the JVM only supports references to static fields  
d) To prevent side effects in stream operations  

**Answer: b)** — Local variables live on the stack and are gone when the method returns. Lambdas capture them by **value** (copy). If the variable could change after capture, the lambda would hold a stale copy — a logical error. The "effectively final" rule enforces consistency between the captured copy and the original.

---

## 6.13 Coding Exercises

### Exercise 1 — Stream-Based Report Generator

```java
// Generate a financial report from transaction data using only stream operations
record Transaction(String id, String type, BigDecimal amount, String currency,
                   String desk, Instant at) {}

class FinancialReport {
    
    // Total PnL by desk
    public Map<String, BigDecimal> pnlByDesk(List<Transaction> txns) {
        return txns.stream()
            .collect(Collectors.groupingBy(
                Transaction::desk,
                Collectors.collectingAndThen(
                    Collectors.toList(),
                    list -> list.stream()
                        .map(t -> "DEBIT".equals(t.type()) ? t.amount().negate() : t.amount())
                        .reduce(BigDecimal.ZERO, BigDecimal::add)
                )
            ));
    }
    
    // Top 3 desks by transaction volume (count)
    public List<String> top3DesksByVolume(List<Transaction> txns) {
        return txns.stream()
            .collect(Collectors.groupingBy(Transaction::desk, Collectors.counting()))
            .entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .limit(3)
            .map(Map.Entry::getKey)
            .collect(Collectors.toList());
    }
    
    // Hourly transaction count for a specific day
    public Map<Integer, Long> hourlyDistribution(List<Transaction> txns, LocalDate day) {
        return txns.stream()
            .filter(t -> t.at().atZone(ZoneOffset.UTC).toLocalDate().equals(day))
            .collect(Collectors.groupingBy(
                t -> t.at().atZone(ZoneOffset.UTC).getHour(),
                Collectors.counting()
            ));
    }
    
    // Find any suspicious transactions: same desk, same amount, within 3 minutes
    public List<Transaction> findDuplicateSuspects(List<Transaction> txns) {
        return txns.stream()
            .sorted(Comparator.comparing(Transaction::desk).thenComparing(Transaction::at))
            .collect(Collectors.collectingAndThen(
                Collectors.toList(),
                sorted -> IntStream.range(1, sorted.size())
                    .filter(i -> {
                        Transaction a = sorted.get(i - 1), b = sorted.get(i);
                        return a.desk().equals(b.desk())
                            && a.amount().equals(b.amount())
                            && Duration.between(a.at(), b.at()).toSeconds() < 180;
                    })
                    .mapToObj(sorted::get)
                    .collect(Collectors.toList())
            ));
    }
}
```

### Exercise 2 — Functional Validator Chain

```java
// Build a composable validation system using functional interfaces

@FunctionalInterface
public interface Validator<T> {
    Optional<String> validate(T value);  // empty = valid, non-empty = error message
    
    default Validator<T> and(Validator<T> other) {
        return value -> {
            Optional<String> result = this.validate(value);
            return result.isPresent() ? result : other.validate(value);
        };
    }
    
    static <T> Validator<T> of(Predicate<T> predicate, String errorMessage) {
        return value -> predicate.test(value) ? Optional.empty() : Optional.of(errorMessage);
    }
}

class PaymentValidators {
    static final Validator<BigDecimal> POSITIVE = 
        Validator.of(amount -> amount.compareTo(BigDecimal.ZERO) > 0, "Amount must be positive");
    
    static final Validator<BigDecimal> REASONABLE_AMOUNT = 
        Validator.of(amount -> amount.compareTo(new BigDecimal("1000000")) < 0, "Amount exceeds maximum");
    
    static final Validator<String> VALID_CURRENCY = 
        Validator.of(currency -> Set.of("USD", "EUR", "GBP").contains(currency), "Unsupported currency");
    
    static Validator<BigDecimal> amountValidator() {
        return POSITIVE.and(REASONABLE_AMOUNT);
    }
}

// Usage:
Optional<String> error = PaymentValidators.amountValidator()
    .validate(paymentAmount);
error.ifPresent(msg -> { throw new PaymentValidationException(msg); });
```

### Exercise 3 — Frequency Analysis with Primitive Streams

```java
// Analyze N items and return character frequency heatmap (ASCII strings)
public Map<Character, Long> characterFrequency(List<String> words) {
    return words.stream()
        .flatMapToInt(String::chars)        // IntStream of char code points
        .filter(c -> Character.isLetter(c)) // Only letters
        .mapToObj(c -> (char) c)            // Convert int to char
        .map(Character::toLowerCase)
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
}

// Top 10 most common characters:
public List<Map.Entry<Character, Long>> top10(List<String> words) {
    return characterFrequency(words).entrySet().stream()
        .sorted(Map.Entry.<Character, Long>comparingByValue().reversed())
        .limit(10)
        .collect(Collectors.toList());
}
```

---

## 6.14 Debugging Scenarios

### Debugging Scenario 1 — Stream Consumed Twice

> [!WARNING]
> **Single-Use Stream Invariant**  
> A Java `Stream` represents a one-time traversal of elements. Once a terminal operation (`collect`, `forEach`, `reduce`, `findFirst`) is invoked, the stream is closed and linked. Any subsequent terminal operation on the same stream reference throws `IllegalStateException: stream has already been operated upon or closed`.

**Symptoms**: `IllegalStateException: stream has already been operated upon or closed`

```java
// The bug:
Stream<Order> stream = orders.stream().filter(o -> o.isActive());

long count = stream.count();          // Terminal: stream is now CLOSED
List<Order> list = stream.collect(toList());  // BUG: stream already consumed!

// Streams are single-use — like an iterator. Once a terminal operation runs, stream is closed.

// Fix 1: create separate streams
long count = orders.stream().filter(Order::isActive).count();
List<Order> list = orders.stream().filter(Order::isActive).collect(toList());

// Fix 2: collect once, derive count
List<Order> list = orders.stream().filter(Order::isActive).collect(toList());
long count = list.size();

// Fix 3: teeing collector (Java 12+) for two results in one pass
record Result(Long count, List<Order> list) {}

Result result = orders.stream()
    .filter(Order::isActive)
    .collect(Collectors.teeing(
        Collectors.counting(),
        Collectors.toList(),
        Result::new
    ));
```

---

### Debugging Scenario 2 — Parallel Stream Race Condition

**Symptoms**: Missing elements in result list, `ArrayIndexOutOfBoundsException`, inconsistent `size()` result.

```java
// The bug:
List<Order> results = new ArrayList<>();  // NOT thread-safe!
orders.parallelStream()
    .filter(Order::isActive)
    .forEach(results::add);  // Multiple threads call add() concurrently — RACE CONDITION

// Possible outcomes: duplicate elements, missing elements, corrupted internal array

// Fix: use thread-safe collection operations
List<Order> results = orders.parallelStream()
    .filter(Order::isActive)
    .collect(Collectors.toList());  // Collectors handle thread safety internally

// Or: toUnmodifiableList() for read-only result
List<Order> results = orders.parallelStream()
    .filter(Order::isActive)
    .toList();  // Java 16+, unmodifiable, thread-safe accumulation
```

---

## 6.15 Architecture-Level Interview Question

**Question:**

> *"You have a streaming data pipeline reading 500K financial transactions per minute from Kafka. Each transaction needs: currency conversion (external API call, ~20ms latency), fraud scoring (in-memory model, ~5ms), and PnL aggregation (per desk+currency). Design a Java pipeline that handles this with <500ms end-to-end latency per transaction, proper error handling, back-pressure, and memory-efficient aggregation. What Java constructs would you use?"*

**Model Answer:**

### Architecture Overview

```mermaid
flowchart LR
    Kafka["Kafka Consumer
(Unbounded Event Stream)"] --> Route["Router & Filter
(Predicate Chain)"]
    Route --> Enrich["Parallel Enrichment
(CompletableFuture Async IO)"]
    Enrich --> Group["Windowed Aggregation
(Collectors.groupingByConcurrent)"]
    Group --> Sink["High-Throughput Sink
(Alert / Low-Latency Storage)"]

    style Kafka fill:#e8eaf6,stroke:#283593,stroke-width:2px;
    style Group fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style Sink fill:#fff3e0,stroke:#e65100,stroke-width:2px;
```


```text
Kafka Consumer → Routing → [Currency Conv | Fraud] → Aggregator → Output

Thread allocation:
 - Kafka polling thread: 1 (I/O bound)
 - Currency conversion: 30 threads (500K/min ÷ 60s × 20ms = need ~167 concurrent)
   Capped at 30 with 200ms SLA — use caching for common pairs
 - Fraud scoring: 8 threads (CPU-bound, 500K/min ÷ 60s × 5ms = 41 concurrent)
 - PnL aggregation: 4 threads (atomic accumulators)
```

### Implementation Sketch

```java
class TradingPipeline {
    // Bounded queue for back-pressure
    BlockingQueue<Transaction> inboundQueue = new ArrayBlockingQueue<>(50_000);
    
    // Currency cache: atomic reference swap on update
    AtomicReference<Map<String, BigDecimal>> fxRates = new AtomicReference<>(new HashMap<>());
    
    // PnL accumulators: LongAdder per desk+currency (avoid false sharing)
    ConcurrentHashMap<DeskCurrency, LongAdder> pnlAccumulators = new ConcurrentHashMap<>();
    
    // CompletableFuture pipeline per transaction:
    CompletableFuture<Void> process(Transaction txn) {
        return CompletableFuture
            .supplyAsync(() -> {
                // Currency conversion: check cache first (lock-free read)
                BigDecimal rate = fxRates.get().get(txn.currency());
                if (rate == null) {
                    rate = fxService.getRate(txn.currency());  // ~20ms external call
                }
                return txn.withAmountInUSD(txn.amount().multiply(rate));
            }, currencyExecutor)      // dedicated IO executor
            .thenApplyAsync(enriched ->
                fraudModel.score(enriched),   // ~5ms CPU bound
                fraudExecutor)
            .thenAcceptAsync(scored -> {
                if (scored.fraudScore() < FRAUD_THRESHOLD) {
                    DeskCurrency key = new DeskCurrency(scored.desk(), scored.currency());
                    pnlAccumulators
                        .computeIfAbsent(key, k -> new LongAdder())
                        .add(scored.pnlCents());  // LongAdder: optimized for concurrent increment
                }
            }, aggregationExecutor)
            .exceptionally(ex -> {
                deadLetterQueue.offer(new FailedTransaction(txn, ex));
                return null;
            });
    }
    
    // Drain results every second for reporting:
    Map<DeskCurrency, Long> snapshotPnL() {
        return pnlAccumulators.entrySet().stream()
            .collect(Collectors.toMap(
                Map.Entry::getKey,
                e -> e.getValue().sum()  // sum() is thread-safe
            ));
    }
}
```

### Key Design Decisions

| Decision | Rationale |
|---|---|
| `ArrayBlockingQueue` for inbound | Bounded backpressure — Kafka polling slows if downstream can't keep up |
| `CompletableFuture` pipeline | Non-blocking async chaining; stages run on correct executor |
| `AtomicReference<Map>` for FX rates | Lock-free reads; atomic swap on price update |
| `LongAdder` for PnL | Better than `AtomicLong` under contention — uses striped counters |
| `ConcurrentHashMap.computeIfAbsent` | Atomic initialization of accumulator per desk+currency pair |
| Separate executors per stage | Currency IO doesn't block fraud CPU; sizing can be tuned per SLA |
| DLQ for failures | Preserves failed transactions for replay; doesn't halt pipeline |

---

## Chapter Navigation

| [← Part 5: Concurrency & Parallelism](Part5_Chapter5_Concurrency.md) | [Master Index (README)](README.md) | [Part 7: JVM Performance & Profiling →](Part7_Chapter7_JVM_Performance.md) |
|:---:|:---:|:---:|
| 🧵 **Threads, Locks & JMM** | 📚 **Curriculum Portal** | 🔬 **GC Internals, JIT & Profiling** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
