# Part 3: Collections Internals (Source-Level Thinking)

> **Chapter 3: Collections — From API to Nanoseconds**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-Collections%20%26%20Nanosecond%20Performance-blue?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Choosing the wrong collection in a fintech hot path is a performance incident waiting to happen. A Map.get() on a HashMap is not the same as on a TreeMap. A senior engineer knows this; a staff engineer can prove it with numbers."*

---

## Navigation
[← Previous: Part 2 — OOP Design at Scale](Part2_Chapter2_OOP_Design_at_Scale.md) | [📚 Master Index](README.md) | [Next: Part 4 — Exception Handling →](Part4_Chapter4_Exception_Handling.md)

---

## Table of Contents
- [3.1 The Collections Hierarchy — A Precise Map](#31-the-collections-hierarchy--a-precise-map)
- [3.2 ArrayList Internals — Source-Level Analysis](#32-arraylist-internals--source-level-analysis)
  - [Internal Structure](#internal-structure)
  - [The Add Operation — Analysis](#the-add-operation--analysis)
  - [Resizing Timeline](#resizing-timeline)
  - [Performance Implications](#performance-implications)
  - [`Arrays.copyOf` — What It Actually Does](#arrayscopyof--what-it-actually-does)
- [3.3 LinkedList — Memory Cost vs Use Cases](#33-linkedlist--memory-cost-vs-use-cases)
  - [Why LinkedList Is Rarely Used in Real Systems](#why-linkedlist-is-rarely-used-in-real-systems)
  - [When LinkedList CAN Be Justified](#when-linkedlist-can-be-justified)
- [3.4 HashMap Internals — The Core Data Structure](#34-hashmap-internals--the-core-data-structure)
  - [Architecture Overview](#architecture-overview)
  - [The put() Operation — Step by Step](#the-put-operation--step-by-step)
  - [HashMap Resize — The Expensive Operation](#hashmap-resize--the-expensive-operation)
  - [Load Factor Impact](#load-factor-impact)
  - [Treeification in Java 8](#treeification-in-java-8)
- [3.5 Custom HashMap Implementation](#35-custom-hashmap-implementation)
- [3.6 ConcurrentHashMap Internals](#36-concurrenthashmap-internals)
  - [Java 7 vs Java 8 Implementation](#java-7-vs-java-8-implementation)
  - [ConcurrentHashMap Atomic Operations](#concurrenthashmap-atomic-operations)
- [3.7 Implementing LRU Cache](#37-implementing-lru-cache)
  - [Approach: LinkedHashMap](#approach-linkedhashmap)
  - [Approach: HashMap + Doubly Linked List (Interview Standard)](#approach-hashmap--doubly-linked-list-interview-standard)
- [3.8 Memory Footprint Analysis](#38-memory-footprint-analysis)
  - [HashMap Per-Entry Cost](#hashmap-per-entry-cost)
  - [When to Use Which Map](#when-to-use-which-map)
- [3.9 The 15 Coding Challenges](#39-the-15-coding-challenges)
  - [Challenge 1 — First Non-Repeating Character](#challenge-1--first-non-repeating-character)
  - [Challenge 2 — Group Anagrams](#challenge-2--group-anagrams)
  - [Challenge 3 — Top K Frequent Elements](#challenge-3--top-k-frequent-elements)
  - [Challenge 4 — Two Sum (All Pairs)](#challenge-4--two-sum-all-pairs)
  - [Challenge 5 — LFU Cache (Least Frequently Used)](#challenge-5--lfu-cache-least-frequently-used)
  - [Challenge 6 — Subarray Sum Equals K](#challenge-6--subarray-sum-equals-k)
  - [Challenge 7 — Word Frequency Counter](#challenge-7--word-frequency-counter)
  - [Challenge 8 — Find Duplicate in Array](#challenge-8--find-duplicate-in-array)
  - [Challenge 9 — Implement a Stack Using Two Queues](#challenge-9--implement-a-stack-using-two-queues)
  - [Challenge 10 — Sliding Window Maximum](#challenge-10--sliding-window-maximum)
  - [Challenge 11 — Consistent Hashing for Distributed Cache](#challenge-11--consistent-hashing-for-distributed-cache)
  - [Challenge 12 — Word Ladder (BFS with Set)](#challenge-12--word-ladder-bfs-with-set)
  - [Challenge 13 — Verify if ArrayList Copy is Shallow or Deep](#challenge-13--verify-if-arraylist-copy-is-shallow-or-deep)
  - [Challenge 14 — Implement a Thread-Safe Counter Map](#challenge-14--implement-a-thread-safe-counter-map)
  - [Challenge 15 — HashMap Benchmarking Analysis](#challenge-15--hashmap-benchmarking-analysis)
- [3.10 Staff Engineer Perspective](#310-staff-engineer-perspective)
  - [Memory Footprint Decisions](#memory-footprint-decisions)
  - [ConcurrentHashMap vs Synchronized HashMap](#concurrenthashmap-vs-synchronized-hashmap)
  - [Resizing Cost in Production](#resizing-cost-in-production)
- [3.11 MCQ Questions](#311-mcq-questions)
- [3.12 Debugging Scenarios](#312-debugging-scenarios)
  - [Debugging Scenario 1 — ConcurrentModificationException](#debugging-scenario-1--concurrentmodificationexception)
  - [Debugging Scenario 2 — HashMap Memory Bloat](#debugging-scenario-2--hashmap-memory-bloat)
- [3.13 Architecture-Level Interview Question](#313-architecture-level-interview-question)
  - [Layer 1: Local In-Process Cache (L1)](#layer-1-local-in-process-cache-l1)
  - [Layer 2: Distributed Cache Ring (L2)](#layer-2-distributed-cache-ring-l2)
  - [Layer 3: Write-Behind Queue](#layer-3-write-behind-queue)
  - [Failure Handling](#failure-handling)
  - [Collection Choice Summary](#collection-choice-summary)
- [Chapter Navigation](#chapter-navigation)

---

## 3.1 The Collections Hierarchy — A Precise Map

```mermaid
graph TD
    Iterable["java.lang.Iterable"] --> Collection["java.util.Collection"]
    Collection --> List["java.util.List"]
    Collection --> Set["java.util.Set"]
    Collection --> Queue["java.util.Queue"]
    
    List --> ArrayList["ArrayList
(Contiguous array, O(1) random access)"]
    List --> LinkedList["LinkedList
(Doubly linked, cache-unfriendly)"]
    List --> COWList["CopyOnWriteArrayList
(Array clone on write)"]
    
    Set --> HashSet["HashSet
(Backed by HashMap)"]
    Set --> LinkedHashSet["LinkedHashSet
(Insertion/access ordered)"]
    Set --> TreeSet["TreeSet
(NavigableSet backed by TreeMap)"]
    
    Queue --> PriorityQueue["PriorityQueue
(Binary min-heap)"]
    Queue --> ArrayDeque["ArrayDeque
(Circular ring buffer)"]
    
    Map["java.util.Map
(Independent Interface)"] --> HashMap["HashMap
(Bucket array + Red-Black trees)"]
    Map --> LinkedHashMap["LinkedHashMap
(Hash table + doubly linked list)"]
    Map --> TreeMap["TreeMap
(Red-Black balanced search tree)"]
    Map --> CHM["ConcurrentHashMap
(CAS + bucket-level sync)"]
```

```text
java.lang.Iterable
    └── java.util.Collection
            ├── java.util.List
            │       ├── ArrayList
            │       ├── LinkedList
            │       ├── Vector (legacy, synchronized)
            │       └── CopyOnWriteArrayList (concurrent)
            │
            ├── java.util.Set
            │       ├── HashSet (backed by HashMap)
            │       ├── LinkedHashSet (insertion order)
            │       ├── TreeSet (sorted, backed by TreeMap)
            │       └── CopyOnWriteArraySet (concurrent)
            │
            └── java.util.Queue
                    ├── LinkedList (also implements Deque)
                    ├── PriorityQueue (min-heap)
                    ├── ArrayDeque (resizable array deque)
                    └── Concurrent variants...

java.util.Map (separate hierarchy — NOT a Collection)
    ├── HashMap
    ├── LinkedHashMap (insertion/access order)
    ├── TreeMap (sorted by key)
    ├── WeakHashMap (GC-friendly keys)
    ├── IdentityHashMap (== key equality)
    ├── EnumMap (enum keys)
    └── Concurrent variants:
            ├── ConcurrentHashMap
            ├── ConcurrentSkipListMap (sorted, concurrent)
```

---

## 3.2 ArrayList Internals — Source-Level Analysis

### Internal Structure

```java
// From OpenJDK source (simplified):
public class ArrayList<E> extends AbstractList<E> implements List<E> {
    
    private static final int DEFAULT_CAPACITY = 10;
    private static final Object[] EMPTY_ELEMENTDATA = {};
    private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};
    
    transient Object[] elementData;  // backing array, package-private for nested class access
    private int size;                // number of elements (NOT array length!)
    
    // Default constructor: LAZY initialization — no array allocated yet!
    public ArrayList() {
        this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
        // size = 0 implicitly
    }
    
    // Capacity constructor: pre-allocates array
    public ArrayList(int initialCapacity) {
        if (initialCapacity > 0) {
            this.elementData = new Object[initialCapacity];
        } else if (initialCapacity == 0) {
            this.elementData = EMPTY_ELEMENTDATA;
        } else {
            throw new IllegalArgumentException("Illegal Capacity: " + initialCapacity);
        }
    }
}
```

### The Add Operation — Analysis

```java
// From OpenJDK source:
public boolean add(E e) {
    modCount++;  // For fail-fast iterators
    add(e, elementData, size);
    return true;
}

private void add(E e, Object[] elementData, int s) {
    if (s == elementData.length) {
        elementData = grow();  // resize needed
    }
    elementData[s] = e;
    size = s + 1;
}

private Object[] grow() {
    return grow(size + 1);
}

private Object[] grow(int minCapacity) {
    return elementData = Arrays.copyOf(elementData, newCapacity(minCapacity));
}

private int newCapacity(int minCapacity) {
    int oldCapacity = elementData.length;
    int newCapacity = oldCapacity + (oldCapacity >> 1);  // 1.5x growth factor
    // oldCapacity >> 1 = oldCapacity / 2
    // newCapacity = 1.5 * oldCapacity
    
    if (newCapacity - minCapacity <= 0) {
        // Array not yet initialized (DEFAULTCAPACITY_EMPTY_ELEMENTDATA)
        if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
            return Math.max(DEFAULT_CAPACITY, minCapacity);  // first add → capacity 10
        }
        return minCapacity;
    }
    return (newCapacity - MAX_ARRAY_SIZE <= 0) ? newCapacity : hugeCapacity(minCapacity);
}
```

### Resizing Timeline

```text
Initial state after new ArrayList():
  elementData = {} (length 0, lazy)
  size = 0

First add():
  elementData = new Object[10]  (DEFAULT_CAPACITY = 10)
  elementData[0] = element
  size = 1

After 10 adds (size==10):
  elementData = Arrays.copyOf(old, 15)  (10 + 10/2 = 15)
  ← full array copy: O(n)

After 15 adds:
  elementData = Arrays.copyOf(old, 22)  (15 + 15/2 = 22, rounded down)

Capacity growth: 0 → 10 → 15 → 22 → 33 → 49 → 73 → ...
Doubling-ish: roughly 50% growth per resize

Number of resizes for n elements: O(log n)
Total copy work: 10 + 15 + 22 + ... = O(n)
Amortized cost of add(): O(1)
Worst-case cost of add(): O(n)  ← during resize
```

### Performance Implications

```java
// ANTI-PATTERN: Unknown size list used in hot path
List<Transaction> transactions = new ArrayList<>();  // capacity 0
for (Transaction t : source) {
    transactions.add(t);  // May trigger multiple resizes with full array copies
}
// If source has 100,000 elements: ~17 resize operations, each copying entire array

// BEST PRACTICE: Pre-size when count is known or estimable
List<Transaction> transactions = new ArrayList<>(100_000);  // single allocation
for (Transaction t : source) {
    transactions.add(t);  // O(1) every time, no resize
}

// BEST PRACTICE: Use stream collection with known estimate
List<Transaction> transactions = source.stream()
    .filter(t -> t.getAmount().compareTo(threshold) > 0)
    .collect(Collectors.toCollection(() -> new ArrayList<>(source.size())));
```

### `Arrays.copyOf` — What It Actually Does

```java
// Arrays.copyOf calls System.arraycopy internally:
// System.arraycopy is a JVM intrinsic → becomes a native SIMD memory copy
// For primitive arrays: extremely fast, essentially memcpy speed
// For Object arrays: still fast (copying references, not objects themselves)

// Benchmark insight:
// ArrayList resize (System.arraycopy for 1M refs): ~1-2 ms
// That's why pre-sizing matters for latency-sensitive code
```

---

## 3.3 LinkedList — Memory Cost vs Use Cases

### Why LinkedList Is Rarely Used in Real Systems

> [!WARNING]
> **Production Cache-Line Inefficiency**  
> `LinkedList` stores data non-contiguously in memory, suffering frequent CPU L1/L2/L3 cache misses. Furthermore, each node imposes a 24-byte object overhead (12-byte header + 2 4-byte references + 4-byte padding) per element. In real-world benchmarks, `ArrayList` consistently outperforms `LinkedList` even for insertions and removals!

```java
// LinkedList.Node structure:
private static class Node<E> {
    E item;      // payload reference: 4 bytes (COOP)
    Node<E> next; // next pointer: 4 bytes (COOP)
    Node<E> prev; // prev pointer: 4 bytes (COOP)
    // Header: 12 bytes
    // Total per node: 12 (header) + 4 (item) + 4 (next) + 4 (prev) = 24 bytes
}

// Memory comparison for 1,000,000 String elements:
// ArrayList<String>: 16 (header) + 4*1M (refs) ≈ 4 MB
// LinkedList<String>: 24 bytes × 1M nodes = 24 MB  ← 6x more memory
//                   + LinkedList header ≈ 24 bytes

// Cache performance:
// ArrayList: elements[i] = contiguous block → cache-line prefetching works
// LinkedList: each Node is a separate heap object → cache miss per element
//             Traversal is O(n) but with cache miss cost per step
//             On modern CPUs: 40-200ns per cache miss vs ~1ns for L1 hit
//             For 1M element traversal: LinkedList can be 10-100x slower than ArrayList
```

### When LinkedList CAN Be Justified

```java
// LinkedList valid use cases:
// 1. Frequent insertions/deletions at KNOWN head/tail positions (Deque)
//    - LinkedList as Queue/Deque: add/remove at ends is O(1)
//    - BUT: ArrayDeque is almost always faster (no object allocation per op)

// 2. Iterator-based traversal with removal:
//    - Iterator.remove() on LinkedList: O(1) (just pointer update)
//    - Iterator.remove() on ArrayList: O(n) (shift elements left)

// 3. Very small lists (< 20 elements) where insertion is frequent
//    - The absolute cost difference is tiny; cache miss cost negligible

// Production recommendation: Use ArrayDeque instead of LinkedList for Queue/Deque
ArrayDeque<Task> taskQueue = new ArrayDeque<>();  // Faster than LinkedList<Task>
taskQueue.offer(task);                            // O(1) amortized
Task next = taskQueue.poll();                     // O(1)
// ArrayDeque: circular array, no object allocation per element, cache-friendly
```

---

## 3.4 HashMap Internals — The Core Data Structure

### Architecture Overview

```mermaid
flowchart LR
    subgraph Table["table: Node&lt;K,V&gt;[] (Capacity = 16)"]
        b0["[0] null"]
        b1["[1] Node A"]
        b2["[2] null"]
        b3["[3] TreeNode Root"]
    end
    
    subgraph CollisionList["LinkedList Chain (binCount < 8)"]
        b1 --> n1["Node A
(hash, key, val)"] --> n2["Node B
(hash, key, val)"] --> n3["Node C
(hash, key, val)"]
    end
    
    subgraph Treeified["Red-Black Tree (binCount >= 8 & cap >= 64)"]
        b3 --> tr["TreeNode Root (Black)"]
        tr --> tl["TreeNode Left (Red)"]
        tr --> tr2["TreeNode Right (Black)"]
    end
    
    style Table fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style CollisionList fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    style Treeified fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
```


```text
HashMap internal structure:

  table: Node<K,V>[]  (the bucket array)
  size: 12             (number of entries)
  threshold: 16 * 0.75 = 12   (resize threshold)
  loadFactor: 0.75

  Bucket 0: null
  Bucket 1: [Node: key="apple", hash=X, value=1] -> null
  Bucket 2: null
  Bucket 3: [Node: key="banana", hash=Y, value=2] -> [Node: key="cherry", hash=Y, value=3] -> null
             (collision: banana and cherry hash to same bucket)
  Bucket 4: null
  ...
  Bucket 15: [Node: key="date", hash=Z, value=4] -> null

After Java 8: if a bucket's linked list length >= 8 AND table.length >= 64:
  convert linked list to Red-Black Tree (TREEIFY_THRESHOLD = 8)
```

### The put() Operation — Step by Step

```java
// OpenJDK HashMap.put() pseudocode:
public V put(K key, V value) {
    return putVal(hash(key), key, value, false, true);
}

// hash() applies spreading to reduce collisions:
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
    // XOR upper 16 bits with lower 16 bits
    // Why? hashCode() may have poor distribution in lower bits
    // Spreading improves bucket distribution
    // null keys always go to bucket 0
}

final V putVal(int hash, K key, V value, boolean onlyIfAbsent, boolean evict) {
    Node<K,V>[] tab;
    int n, i;
    
    // 1. If table is null/empty, initialize (lazy initialization)
    if ((tab = table) == null || (n = tab.length) == 0) {
        n = (tab = resize()).length;  // initialize with capacity 16
    }
    
    // 2. Compute bucket index: (n-1) & hash
    // n is always a power of 2, so (n-1) is a bitmask
    // Example: n=16, n-1=0b1111, hash & 0b1111 = lower 4 bits of hash
    if ((tab[i = (n - 1) & hash]) == null) {
        // 3a. Empty bucket: direct placement
        tab[i] = newNode(hash, key, value, null);
    } else {
        // 3b. Collision: traverse linked list or tree
        Node<K,V> e = null;
        K k;
        
        // Check if first node matches
        if (tab[i].hash == hash && ((k = tab[i].key) == key || (key != null && key.equals(k)))) {
            e = tab[i];
        } else if (tab[i] instanceof TreeNode) {
            // Bucket is a Red-Black Tree
            e = ((TreeNode<K,V>)tab[i]).putTreeVal(this, tab, hash, key, value);
        } else {
            // Traverse linked list
            for (int binCount = 0; ; ++binCount) {
                if ((e = tab[i].next) == null) {
                    tab[i].next = newNode(hash, key, value, null);
                    if (binCount >= TREEIFY_THRESHOLD - 1) { // >= 7
                        treeifyBin(tab, hash);  // Convert to tree if >= 8 nodes
                    }
                    break;
                }
                if (e.hash == hash && ((k = e.key) == key || (key != null && key.equals(k)))) {
                    break;  // Found existing entry
                }
                tab[i] = e;  // advance
            }
        }
        
        if (e != null) {  // Key exists: update value
            V oldValue = e.value;
            if (!onlyIfAbsent || oldValue == null) e.value = value;
            return oldValue;
        }
    }
    
    ++modCount;
    
    // 4. Check if resize needed
    if (++size > threshold) {
        resize();  // doubles capacity
    }
    
    return null;  // New key
}
```

### HashMap Resize — The Expensive Operation

```java
// resize(): doubles capacity, rehashes all entries
// O(n) operation — all entries redistributed
// That's why initial capacity matters

final Node<K,V>[] resize() {
    // Old capacity doubled → newCap = oldCap << 1 (bit shift = *2)
    // Entries are redistributed:
    // Key insight: since newCap = 2*oldCap, every entry either:
    //   a) Stays in same bucket (high bit of hash is 0)
    //   b) Moves to bucket (oldIndex + oldCap) (high bit of hash is 1)
    // This elegant property avoids re-hashing — just checks one bit
}
```

### Load Factor Impact

```java
// loadFactor default = 0.75 (75% full before resize)
// threshold = capacity * loadFactor

// loadFactor 0.75 is a balanced choice:
// Lower (e.g., 0.5): fewer collisions, more memory wasted
// Higher (e.g., 1.0): more collisions, less memory used, slower lookups

// Impact on collision probability (Birthday Problem approximation):
// At 50% full (LF=0.5): avg chain length ~1.08
// At 75% full (LF=0.75): avg chain length ~1.44
// At 100% full (LF=1.0): avg chain length ~2.25
// (For random keys with good hash distribution)

// Pre-sizing formula:
// To hold n entries without resizing:
// capacity = (int)(n / loadFactor) + 1
// Example: 1000 entries → capacity = (int)(1000/0.75) + 1 = 1334

// Guava provides this helper:
// Maps.newHashMapWithExpectedSize(1000)  ← handles the formula for you
```

### Treeification in Java 8

Before Java 8, worst-case HashMap was O(n) — all keys in one bucket, traversing the whole linked list. A hash flooding attack could exploit this to make servers spend O(n²) doing HashMap operations.

Java 8 fix: treeify (convert to Red-Black Tree) when a bucket exceeds 8 entries.

```java
// Treeification thresholds:
static final int TREEIFY_THRESHOLD = 8;    // min list length to convert to tree
static final int UNTREEIFY_THRESHOLD = 6;  // min tree size to convert back to list
static final int MIN_TREEIFY_CAPACITY = 64; // min table size before treeifying
// (below 64 buckets, resize instead of treeify)

// After treeification:
// Worst case get/put: O(log n) instead of O(n)
// Memory cost: TreeNode is ~twice the size of Node
// Normal case: if hash distribution is good, treeification never happens
```

---

## 3.5 Custom HashMap Implementation

```java
/**
 * Simplified HashMap implementation to understand internals.
 * Open-addressing separate chaining, no generics for readability.
 */
public class SimpleHashMap<K, V> {
    
    private static final int DEFAULT_CAPACITY = 16;
    private static final float LOAD_FACTOR = 0.75f;
    
    private static class Entry<K, V> {
        final K key;
        V value;
        final int hash;
        Entry<K, V> next;
        
        Entry(K key, V value, int hash, Entry<K, V> next) {
            this.key = key;
            this.value = value;
            this.hash = hash;
            this.next = next;
        }
    }
    
    private Entry<K, V>[] table;
    private int size;
    private int threshold;
    
    @SuppressWarnings("unchecked")
    public SimpleHashMap() {
        table = new Entry[DEFAULT_CAPACITY];
        threshold = (int)(DEFAULT_CAPACITY * LOAD_FACTOR);
    }
    
    private int hash(K key) {
        if (key == null) return 0;
        int h = key.hashCode();
        return h ^ (h >>> 16);  // Spreading (mirror OpenJDK)
    }
    
    private int bucketIndex(int hash) {
        return hash & (table.length - 1);  // table.length is always power of 2
    }
    
    public V put(K key, V value) {
        int hash = hash(key);
        int idx = bucketIndex(hash);
        
        // Search existing entries
        for (Entry<K, V> e = table[idx]; e != null; e = e.next) {
            if (e.hash == hash && (e.key == key || (key != null && key.equals(e.key)))) {
                V old = e.value;
                e.value = value;
                return old;  // Update existing key
            }
        }
        
        // Insert at head of chain (O(1))
        table[idx] = new Entry<>(key, value, hash, table[idx]);
        size++;
        
        if (size > threshold) {
            resize();
        }
        return null;
    }
    
    public V get(K key) {
        int hash = hash(key);
        int idx = bucketIndex(hash);
        
        for (Entry<K, V> e = table[idx]; e != null; e = e.next) {
            if (e.hash == hash && (e.key == key || (key != null && key.equals(e.key)))) {
                return e.value;
            }
        }
        return null;
    }
    
    @SuppressWarnings("unchecked")
    private void resize() {
        Entry<K, V>[] old = table;
        int newCap = old.length * 2;
        table = new Entry[newCap];
        threshold = (int)(newCap * LOAD_FACTOR);
        
        // Rehash all entries
        for (Entry<K, V> head : old) {
            for (Entry<K, V> e = head; e != null; ) {
                Entry<K, V> next = e.next;
                int idx = e.hash & (newCap - 1);
                e.next = table[idx];  // prepend
                table[idx] = e;
                e = next;
            }
        }
    }
    
    public int size() { return size; }
}
```

---

## 3.6 ConcurrentHashMap Internals

### Java 7 vs Java 8 Implementation

```mermaid
flowchart TD
    subgraph CHM["ConcurrentHashMap (Java 8+) Lock-Striped Architecture"]
        subgraph Buckets["table: Node&lt;K,V&gt;[]"]
            b0["bucket[0]: null (Unoccupied)"]
            b1["bucket[1]: Node Head (Occupied)"]
            b2["bucket[2]: TreeRoot (Treeified)"]
        end
        InsertEmpty["CAS Insert into Empty Bin
(Lock-Free via Unsafe / VarHandle)"] -.-> b0
        InsertColl["synchronized(headNode)
(Locks ONLY single bucket bin!)"] -.-> b1
    end
    style CHM fill:#ede7f6,stroke:#512da8,stroke-width:2px;
    style Buckets fill:#e8eaf6,stroke:#303f9f,stroke-width:2px;
```


```text
Java 7 ConcurrentHashMap:
  - Segment-based locking
  - 16 segments by default (each is a small HashMap)
  - Locks individual segment for write operations
  - get() is lock-free (volatile reads)
  - Concurrency level = number of concurrent writers without contention

Java 8+ ConcurrentHashMap:
  - Table striping: lock individual buckets, not segments
  - Uses synchronized on bucket head node for writes
  - Lock-free get() via volatile reads
  - CAS (Compare-And-Swap) for empty bucket insertion
  - TreeBins for treeification (same as HashMap)
  - computeIfAbsent(), merge(), compute() are atomic
```

```java
// Java 8 ConcurrentHashMap.put() simplified:
final V putVal(K key, V value, boolean onlyIfAbsent) {
    int hash = spread(key.hashCode());
    
    for (Node<K,V>[] tab = table;;) {
        int n = tab.length;
        int i = (n - 1) & hash;
        Node<K,V> f = tabAt(tab, i);  // volatile read
        
        if (f == null) {
            // Empty bucket: CAS insertion (no lock needed)
            if (casTabAt(tab, i, null, new Node<>(hash, key, value))) {
                break;  // CAS succeeded
            }
            // CAS failed: another thread beat us → retry loop
        } else {
            synchronized (f) {  // Lock on bucket head (not the whole map!)
                // Insert into linked list or tree
                // This is the only locked section
            }
        }
    }
    addCount(1L, binCount);
    return null;
}
```

### ConcurrentHashMap Atomic Operations

```java
// These are ATOMIC — use instead of get + check + put patterns:

// Pattern: count occurrences
Map<String, AtomicInteger> counts = new ConcurrentHashMap<>();
// WRONG (non-atomic):
counts.put(key, counts.getOrDefault(key, new AtomicInteger(0)));  // race condition!

// CORRECT: atomic merge
counts.merge(key, 1, Integer::sum);  // atomic increment

// Pattern: cache-aside (compute if absent)
Map<String, ExpensiveResult> cache = new ConcurrentHashMap<>();
// WRONG:
if (!cache.containsKey(key)) {           // check
    cache.put(key, compute(key));         // put — race! two threads may compute
}

// CORRECT: computeIfAbsent is atomic
ExpensiveResult result = cache.computeIfAbsent(key, k -> compute(k));
// Only one thread runs the lambda per key, others wait (key-level locking)
// WARNING: lambda must be non-blocking — holding the bucket lock!
// DON'T do I/O, DB calls, or anything that might block inside computeIfAbsent lambda

// Pattern: conditional update
// WRONG:
if (cache.get(key).isExpired()) {
    cache.put(key, refresh(key));  // race between get and put
}

// CORRECT: compute for conditional replace
cache.compute(key, (k, existing) -> {
    if (existing == null || existing.isExpired()) {
        return refresh(k);
    }
    return existing;  // keep existing if still valid
});
```

---

## 3.7 Implementing LRU Cache

LRU (Least Recently Used) Cache is a classic DSA problem and a real production pattern.

### Approach: LinkedHashMap

```java
public class LRUCache<K, V> {
    private final int capacity;
    // LinkedHashMap with accessOrder=true maintains access order
    private final LinkedHashMap<K, V> cache;
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        // Initial capacity, load factor, accessOrder=true (access-ordered, not insertion-ordered)
        this.cache = new LinkedHashMap<K, V>(capacity, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
                return size() > capacity;  // Evict oldest entry when over capacity
            }
        };
    }
    
    public synchronized V get(K key) {
        // LinkedHashMap with accessOrder moves accessed entry to tail
        return cache.getOrDefault(key, null);
    }
    
    public synchronized void put(K key, V value) {
        cache.put(key, value);
        // removeEldestEntry() called automatically if size > capacity
    }
    
    public synchronized int size() { return cache.size(); }
}
```

### Approach: HashMap + Doubly Linked List (Interview Standard)

```java
/**
 * O(1) get and put.
 * Doubly linked list maintains recency order; HashMap provides O(1) lookup.
 */
public class LRUCacheManual<K, V> {
    
    private final int capacity;
    private final Map<K, Node<K,V>> map;
    private final Node<K,V> head;  // dummy head (oldest end)
    private final Node<K,V> tail;  // dummy tail (newest end)
    
    private static class Node<K, V> {
        K key;
        V value;
        Node<K, V> prev, next;
        
        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }
    
    public LRUCacheManual(int capacity) {
        this.capacity = capacity;
        this.map = new HashMap<>(capacity * 2);  // pre-size to avoid resizing
        
        // Initialize dummy head and tail
        head = new Node<>(null, null);
        tail = new Node<>(null, null);
        head.next = tail;
        tail.prev = head;
    }
    
    public V get(K key) {
        Node<K, V> node = map.get(key);
        if (node == null) return null;
        moveToTail(node);   // Mark as recently used
        return node.value;
    }
    
    public void put(K key, V value) {
        if (map.containsKey(key)) {
            Node<K, V> node = map.get(key);
            node.value = value;
            moveToTail(node);
        } else {
            if (map.size() == capacity) {
                evictLRU();  // Remove least recently used
            }
            Node<K, V> newNode = new Node<>(key, value);
            addToTail(newNode);
            map.put(key, newNode);
        }
    }
    
    private void moveToTail(Node<K, V> node) {
        removeNode(node);
        addToTail(node);
    }
    
    private void removeNode(Node<K, V> node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
    
    private void addToTail(Node<K, V> node) {
        node.prev = tail.prev;
        node.next = tail;
        tail.prev.next = node;
        tail.prev = node;
    }
    
    private void evictLRU() {
        Node<K, V> lru = head.next;  // Node after dummy head is least recently used
        removeNode(lru);
        map.remove(lru.key);
    }
    
    /*
    Visual state after put("a"), put("b"), put("c") with capacity=3:
    HEAD <-> [a] <-> [b] <-> [c] <-> TAIL
    
    After get("a"):
    HEAD <-> [b] <-> [c] <-> [a] <-> TAIL  (a moved to tail = recently used)
    
    After put("d") with capacity=3:
    HEAD <-> [c] <-> [a] <-> [d] <-> TAIL  (b evicted = least recently used)
    */
    
    public int size() { return map.size(); }
}
```

**Complexity:**
- `get()`: O(1) — HashMap lookup + O(1) linked list pointer updates
- `put()`: O(1) — HashMap insert + O(1) linked list operations
- Space: O(capacity) — HashMap + nodes

---

## 3.8 Memory Footprint Analysis

### HashMap Per-Entry Cost

```java
// HashMap.Node structure:
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;         // 4 bytes
    final K key;            // 4 bytes (reference, COOP)
    V value;                // 4 bytes (reference, COOP)
    Node<K,V> next;         // 4 bytes (reference, COOP)
    // Object header: 12 bytes
    // Total: 12 + 16 = 28 bytes → padded to 32 bytes (8-byte alignment)
}

// Total HashMap memory for n entries:
// 1. table array: 16 (header) + 4n (references at 75% LF) ≈ 5n bytes
//    (n entries → table.length ≈ n/0.75 → ~1.33n slots, each 4 bytes)
// 2. Node objects: 32 bytes × n
// 3. Key and Value objects: depends on type
//
// For HashMap<String, Integer> with short strings and small ints:
//   ~String(40B) + Integer(16B) + Node(32B) + metadata ≈ ~100 bytes per entry
//
// For HashMap<Long, Long> comparison:
//   ~Long(24B) + Long(24B) + Node(32B) ≈ ~80 bytes per entry vs 16 bytes for long[][]

// For memory-dense numeric maps, consider:
// Eclipse Collections: LongLongHashMap — stores primitives, no boxing
// Koloboke: primitive collection library — 3-5x less memory than HashMap<Long, Long>
```

### When to Use Which Map

| Map | When to Use | Not For |
|---|---|---|
| `HashMap` | Default — unordered, fast O(1) | Sorted order, concurrent writes |
| `LinkedHashMap` | Iteration in insertion order, LRU cache | High-performance concurrent |
| `TreeMap` | Sorted by key, range queries (`subMap`, `headMap`) | Performance-critical hot paths |
| `EnumMap` | Enum keys — backed by array, extremely fast | Non-enum keys |
| `ConcurrentHashMap` | Concurrent read/write | Sorted access |
| `ConcurrentSkipListMap` | Sorted + concurrent | Non-sorted needs |
| `IdentityHashMap` | Reference equality keys (`==` not `equals`) | Value equality |
| `WeakHashMap` | Cache with automatic GC eviction | Strong reference storage |

---

## 3.9 The 15 Coding Challenges

### Challenge 1 — First Non-Repeating Character

```java
// O(n) time, O(1) space (bounded charset)
public char firstNonRepeating(String s) {
    int[] freq = new int[26];
    for (char c : s.toCharArray()) freq[c - 'a']++;
    for (char c : s.toCharArray()) if (freq[c - 'a'] == 1) return c;
    return '\0'; // not found
}
// Why int[26] not HashMap? See Chapter 1.9 — array beats map for small fixed charset
```

### Challenge 2 — Group Anagrams

```java
// O(n * k log k) where k = max string length
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);  // Sorted form is the canonical key
        String key = new String(chars);
        groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(groups.values());
}
// Better O(n*k) approach using frequency array as key:
public List<List<String>> groupAnagramsOptimal(String[] strs) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String s : strs) {
        int[] count = new int[26];
        for (char c : s.toCharArray()) count[c - 'a']++;
        // Build key: "1#0#0#2#..." for each char count
        // Avoids sorting (O(k log k)) → O(k) per string
        StringBuilder sb = new StringBuilder();
        for (int c : count) sb.append(c).append('#');
        groups.computeIfAbsent(sb.toString(), k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(groups.values());
}
```

### Challenge 3 — Top K Frequent Elements

```java
// O(n log k) with min-heap
public int[] topKFrequent(int[] nums, int k) {
    // Count frequencies
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    
    // Min-heap of size k: keeps top k by frequency
    PriorityQueue<Map.Entry<Integer, Integer>> heap =
        new PriorityQueue<>(Comparator.comparingInt(Map.Entry::getValue));
    
    for (Map.Entry<Integer, Integer> e : freq.entrySet()) {
        heap.offer(e);
        if (heap.size() > k) heap.poll();  // Remove element with lowest frequency
    }
    
    int[] result = new int[k];
    for (int i = k - 1; i >= 0; i--) {
        result[i] = heap.poll().getKey();
    }
    return result;
}
// O(n) alternative: Bucket sort (frequency-indexed buckets)
public int[] topKFrequentBucket(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    
    // Bucket[i] = list of numbers with frequency i
    List<Integer>[] buckets = new List[nums.length + 1];
    for (Map.Entry<Integer, Integer> e : freq.entrySet()) {
        int f = e.getValue();
        if (buckets[f] == null) buckets[f] = new ArrayList<>();
        buckets[f].add(e.getKey());
    }
    
    List<Integer> result = new ArrayList<>();
    for (int i = buckets.length - 1; i > 0 && result.size() < k; i--) {
        if (buckets[i] != null) result.addAll(buckets[i]);
    }
    return result.stream().mapToInt(Integer::intValue).toArray();
}
```

### Challenge 4 — Two Sum (All Pairs)

```java
// O(n) time, O(n) space
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (seen.containsKey(complement)) {
            return new int[]{seen.get(complement), i};
        }
        seen.put(nums[i], i);
    }
    return new int[]{};
}
```

### Challenge 5 — LFU Cache (Least Frequently Used)

```java
// O(1) get and put
public class LFUCache {
    private final int capacity;
    private int minFreq;
    private final Map<Integer, Integer> keyToVal;
    private final Map<Integer, Integer> keyToFreq;
    private final Map<Integer, LinkedHashSet<Integer>> freqToKeys;
    // LinkedHashSet maintains insertion order within same frequency
    
    public LFUCache(int capacity) {
        this.capacity = capacity;
        this.minFreq = 0;
        this.keyToVal = new HashMap<>();
        this.keyToFreq = new HashMap<>();
        this.freqToKeys = new HashMap<>();
    }
    
    public int get(int key) {
        if (!keyToVal.containsKey(key)) return -1;
        increaseFreq(key);
        return keyToVal.get(key);
    }
    
    public void put(int key, int value) {
        if (capacity <= 0) return;
        
        if (keyToVal.containsKey(key)) {
            keyToVal.put(key, value);
            increaseFreq(key);
            return;
        }
        
        if (keyToVal.size() >= capacity) {
            removeLFU();
        }
        
        keyToVal.put(key, value);
        keyToFreq.put(key, 1);
        freqToKeys.computeIfAbsent(1, k -> new LinkedHashSet<>()).add(key);
        minFreq = 1;
    }
    
    private void increaseFreq(int key) {
        int freq = keyToFreq.get(key);
        keyToFreq.put(key, freq + 1);
        freqToKeys.get(freq).remove(key);
        if (freqToKeys.get(freq).isEmpty()) {
            freqToKeys.remove(freq);
            if (minFreq == freq) minFreq++;
        }
        freqToKeys.computeIfAbsent(freq + 1, k -> new LinkedHashSet<>()).add(key);
    }
    
    private void removeLFU() {
        Set<Integer> minKeys = freqToKeys.get(minFreq);
        int evictKey = minKeys.iterator().next();  // Oldest among least frequent
        minKeys.remove(evictKey);
        if (minKeys.isEmpty()) freqToKeys.remove(minFreq);
        keyToVal.remove(evictKey);
        keyToFreq.remove(evictKey);
    }
}
```

### Challenge 6 — Subarray Sum Equals K

```java
// Prefix sum + HashMap: O(n) time
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixSumCount = new HashMap<>();
    prefixSumCount.put(0, 1);  // Empty prefix
    
    int count = 0, prefixSum = 0;
    for (int num : nums) {
        prefixSum += num;
        // If (prefixSum - k) exists as a previous prefix, those subarrays sum to k
        count += prefixSumCount.getOrDefault(prefixSum - k, 0);
        prefixSumCount.merge(prefixSum, 1, Integer::sum);
    }
    return count;
}
// Insight: sum(i..j) = prefixSum[j] - prefixSum[i-1]
// We want sum(i..j) == k → prefixSum[j] - prefixSum[i-1] == k
//                        → prefixSum[i-1] == prefixSum[j] - k
// So for each j, count previous prefix sums equal to (currentPrefix - k)
```

### Challenge 7 — Word Frequency Counter

```java
// Real-world: count word frequencies in a large text file
public Map<String, Long> wordFrequency(String text) {
    return Arrays.stream(text.toLowerCase().split("[^a-zA-Z]+"))
        .filter(w -> !w.isEmpty())
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
    // Returns sorted by frequency:
}

public List<Map.Entry<String, Long>> topNWords(String text, int n) {
    return wordFrequency(text).entrySet().stream()
        .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
        .limit(n)
        .collect(Collectors.toList());
}
```

### Challenge 8 — Find Duplicate in Array

```java
// Using HashSet: O(n) time, O(n) space
public int findDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int n : nums) {
        if (!seen.add(n)) return n;
    }
    return -1;
}

// Floyd's Cycle Detection: O(n) time, O(1) space (for 1..n range)
public int findDuplicateOptimal(int[] nums) {
    // Treat array as linked list: index i → nums[i]
    int slow = nums[0], fast = nums[0];
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);
    
    // Find cycle entrance
    slow = nums[0];
    while (slow != fast) {
        slow = nums[slow];
        fast = nums[fast];
    }
    return slow;
}
```

### Challenge 9 — Implement a Stack Using Two Queues

```java
public class StackUsingQueues<T> {
    private Queue<T> q1 = new ArrayDeque<>();  // main queue
    private Queue<T> q2 = new ArrayDeque<>();  // temp queue
    
    // O(n) push
    public void push(T item) {
        q2.offer(item);
        while (!q1.isEmpty()) q2.offer(q1.poll());
        Queue<T> temp = q1; q1 = q2; q2 = temp; // swap references
    }
    
    // O(1) pop and peek
    public T pop() {
        if (q1.isEmpty()) throw new EmptyStackException();
        return q1.poll();
    }
    
    public T peek() {
        if (q1.isEmpty()) throw new EmptyStackException();
        return q1.peek();
    }
    
    public boolean isEmpty() { return q1.isEmpty(); }
}
```

### Challenge 10 — Sliding Window Maximum

```java
// O(n) using ArrayDeque (monotonic deque)
public int[] maxSlidingWindow(int[] nums, int k) {
    if (nums.length == 0 || k == 0) return new int[0];
    
    int n = nums.length;
    int[] result = new int[n - k + 1];
    Deque<Integer> deque = new ArrayDeque<>();  // Stores indices, decreasing by value
    
    for (int i = 0; i < n; i++) {
        // Remove elements outside the window
        while (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
            deque.pollFirst();
        }
        
        // Remove smaller elements from back (they can never be max)
        while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
            deque.pollLast();
        }
        
        deque.offerLast(i);
        
        // Window is full
        if (i >= k - 1) {
            result[i - k + 1] = nums[deque.peekFirst()];
        }
    }
    return result;
}
/*
Insight: Monotonic deque maintains elements in decreasing order.
Front of deque is always the maximum in the current window.
When we add a new element, we remove all smaller elements from back
(they're useless — will never be max while this larger element is in window).
*/
```

### Challenge 11 — Consistent Hashing for Distributed Cache

```java
// Production use: distribute cache keys across multiple nodes with minimal reshuffling
public class ConsistentHashRing {
    private final TreeMap<Integer, String> ring = new TreeMap<>();
    private final int virtualNodes;
    
    public ConsistentHashRing(int virtualNodes) {
        this.virtualNodes = virtualNodes;
    }
    
    public void addNode(String node) {
        for (int i = 0; i < virtualNodes; i++) {
            int hash = hash(node + "#" + i);
            ring.put(hash, node);
        }
    }
    
    public void removeNode(String node) {
        for (int i = 0; i < virtualNodes; i++) {
            ring.remove(hash(node + "#" + i));
        }
    }
    
    public String getNode(String key) {
        if (ring.isEmpty()) return null;
        int hash = hash(key);
        Map.Entry<Integer, String> entry = ring.ceilingEntry(hash);
        if (entry == null) entry = ring.firstEntry();  // Wrap around
        return entry.getValue();
    }
    
    private int hash(String key) {
        // Use MurmurHash or FNV for better distribution than String.hashCode
        return key.hashCode();
    }
}
// TreeMap.ceilingEntry(hash): O(log n) — finds first entry with key >= hash
// virtualNodes: multiple virtual nodes per physical node = more even distribution
```

### Challenge 12 — Word Ladder (BFS with Set)

```java
public int ladderLength(String beginWord, String endWord, List<String> wordList) {
    Set<String> wordSet = new HashSet<>(wordList);
    if (!wordSet.contains(endWord)) return 0;
    
    Queue<String> queue = new ArrayDeque<>();
    queue.offer(beginWord);
    int steps = 1;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            String word = queue.poll();
            char[] chars = word.toCharArray();
            
            for (int j = 0; j < chars.length; j++) {
                char original = chars[j];
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == original) continue;
                    chars[j] = c;
                    String next = new String(chars);
                    
                    if (next.equals(endWord)) return steps + 1;
                    
                    if (wordSet.remove(next)) {  // remove to mark as visited
                        queue.offer(next);
                    }
                }
                chars[j] = original;  // restore
            }
        }
        steps++;
    }
    return 0;
}
// HashSet.remove() used as visited set: O(1) lookup + prevents revisit
// BFS guarantees shortest path
// Time: O(M² × N) where M = word length, N = word list size
```

### Challenge 13 — Verify if ArrayList Copy is Shallow or Deep

```java
public class ShallowVsDeepCopy {
    record MutablePoint(int[] coords) {
        // coords is mutable array
    }
    
    public static void main(String[] args) {
        List<MutablePoint> original = new ArrayList<>();
        original.add(new MutablePoint(new int[]{1, 2}));
        original.add(new MutablePoint(new int[]{3, 4}));
        
        // Shallow copy:
        List<MutablePoint> copy = new ArrayList<>(original);
        
        System.out.println(original == copy);  // false: different list objects
        System.out.println(original.get(0) == copy.get(0));  // true: SAME point objects
        
        // Mutate through copy:
        copy.get(0).coords()[0] = 99;  // Modifies shared object!
        System.out.println(original.get(0).coords()[0]);  // 99 ← original affected!
        
        // Deep copy:
        List<MutablePoint> deepCopy = original.stream()
            .map(p -> new MutablePoint(Arrays.copyOf(p.coords(), p.coords().length)))
            .collect(Collectors.toList());
        
        deepCopy.get(1).coords()[0] = 77;
        System.out.println(original.get(1).coords()[0]);  // 3 ← unaffected
    }
}
```

### Challenge 14 — Implement a Thread-Safe Counter Map

```java
// CounterMap: thread-safe, concurrent increment by key
public class ConcurrentCounterMap {
    private final ConcurrentHashMap<String, LongAdder> counters = new ConcurrentHashMap<>();
    
    public void increment(String key) {
        // computeIfAbsent is atomic: only one LongAdder created per key
        counters.computeIfAbsent(key, k -> new LongAdder()).increment();
        // LongAdder: more efficient than AtomicLong under high contention
        // Uses per-thread cells, sums them lazily → reduces CAS contention
    }
    
    public long getCount(String key) {
        LongAdder adder = counters.get(key);
        return adder != null ? adder.sum() : 0L;
    }
    
    public Map<String, Long> snapshot() {
        Map<String, Long> result = new HashMap<>(counters.size() * 2);
        counters.forEach((k, v) -> result.put(k, v.sum()));
        return result;
    }
}
```

### Challenge 15 — HashMap Benchmarking Analysis

```java
/**
 * Analyze how initial capacity affects performance.
 * Run with JMH for accurate results; this shows the concept.
 */
public class HashMapCapacityBenchmark {
    
    public static void main(String[] args) {
        int n = 100_000;
        
        // No initial capacity (multiple resizes)
        long start = System.nanoTime();
        Map<Integer, String> m1 = new HashMap<>();
        for (int i = 0; i < n; i++) m1.put(i, "value" + i);
        long t1 = System.nanoTime() - start;
        
        // With initial capacity (no resizes)
        start = System.nanoTime();
        int capacity = (int)(n / 0.75) + 1;
        Map<Integer, String> m2 = new HashMap<>(capacity);
        for (int i = 0; i < n; i++) m2.put(i, "value" + i);
        long t2 = System.nanoTime() - start;
        
        System.out.printf("Without pre-sizing: %,d ns%n", t1);
        System.out.printf("With pre-sizing:    %,d ns%n", t2);
        System.out.printf("Speedup: %.2fx%n", (double)t1 / t2);
        
        // Typical result: 1.2x - 2x faster with pre-sizing
        // Real-world impact: in a service allocating 1000 HashMaps/sec,
        // each avoiding 6 resize operations saves significant GC pressure
    }
}
```

---

## 3.10 Staff Engineer Perspective

### Memory Footprint Decisions

```java
Collection choice = O(1) performance is not the only factor.

For a trading system caching 10M positions:
  HashMap<Long, Position>:
    Long key: 24 bytes × 10M = 240 MB
    Position per object: 64 bytes × 10M = 640 MB
    HashMap.Node: 32 bytes × 10M = 320 MB
    Total: ~1.2 GB just for metadata + keys
    
  Alternative: Eclipse Collections LongObjectHashMap<Position>
    Primitive long key (no boxing): 8 bytes × 10M = 80 MB
    Position: 64 bytes × 10M = 640 MB
    Total: ~720 MB — 40% less, less GC pressure
    
  Staff engineer asks: what's the latency difference?
    HashMap<Long,Position>: Long key = boxing + object header = cache miss risk
    LongObjectHashMap: primitive array = cache-line efficient
```

### ConcurrentHashMap vs Synchronized HashMap

```text
At 10K ops/sec read-heavy (95% reads, 5% writes):
  synchronized HashMap: read lock held → readers block each other
  ConcurrentHashMap: reads never block → 10x+ throughput

At 100 ops/sec with complex transactions:
  synchronized HashMap inside synchronized block works fine
  ConcurrentHashMap.compute() is sufficient

Staff engineer: design the synchronization boundary to match the access pattern,
not the default "use ConcurrentHashMap everywhere"
```

### Resizing Cost in Production

> [!TIP]
> **Pre-size Maps in Production**  
> To store `N` items without triggering a costly rehash and table reallocation:  
> `initialCapacity = (int) Math.ceil(N / loadFactor) + 1`  
> For 100,000 items with default 0.75 load factor: `new HashMap<>(133334)`.

```text
Scenario: Credit card authorization system
  During peak holiday season, HashMap for session data resizes at exactly
  the wrong moment → 50ms pause for the resize → authorization timeouts
  
  Fix: Pre-size based on P99 session count + 20% buffer
  Monitor: track HashMap.size() and threshold with micrometer metrics
  Alert: when size > 80% of threshold → trigger pre-emptive resize
         (HashMap.ensureCapacity() or pre-create new larger map and swap)
```

---

## 3.11 MCQ Questions

**Q1.** What is the **amortized** time complexity of `ArrayList.add(element)` (adding to end)?

a) O(1) always  
b) O(n) always  
c) O(1) amortized, O(n) worst case  
d) O(log n) amortized  

**Answer: c)** — Most adds are O(1) (direct array write). Occasional resize is O(n) (array copy). Amortized over n operations: O(1) total per operation.

---

**Q2.** In a Java 8+ `HashMap`, when does a bucket's linked list convert to a Red-Black Tree?

a) When the bucket has more than 4 entries  
b) When the bucket has >= 8 entries AND the table size >= 64  
c) When the bucket has >= 8 entries, regardless of table size  
d) When the load factor is exceeded  

**Answer: b)** — `TREEIFY_THRESHOLD=8` and `MIN_TREEIFY_CAPACITY=64`. Below 64 buckets, HashMap resizes instead of treeifying.

---

**Q3.** Which collection should you use for a bounded FIFO queue in a producer-consumer scenario?

a) `LinkedList`  
b) `ArrayList`  
c) `ArrayBlockingQueue`  
d) `TreeSet`  

**Answer: c)** — `ArrayBlockingQueue` is thread-safe, bounded (blocks on full/empty), designed for producer-consumer patterns, and more memory-efficient than `LinkedList` for queuing.

---

**Q4.** You have 1 million short strings that need to be checked for uniqueness (order doesn't matter). Which is the most memory-efficient choice?

a) `ArrayList<String>` + sort + scan  
b) `TreeSet<String>`  
c) `HashSet<String>`  
d) `LinkedHashSet<String>`  

**Answer: c)** — `HashSet<String>` uses less memory than `TreeSet<String>` (no TreeNode overhead) and `LinkedHashSet<String>` (no extra prev/next pointers). `ArrayList` + sort is less memory but O(n log n) for lookup.

---

**Q5.** What does `HashMap.computeIfAbsent(key, mappingFunction)` guarantee in a `ConcurrentHashMap`?

a) The mapping function is called exactly once per key, ever  
b) The mapping function is called at most once per key per JVM session  
c) At most one thread will compute the value for a given absent key  
d) The mapping function result is immediately persisted to disk  

**Answer: c)** — `ConcurrentHashMap.computeIfAbsent()` guarantees that only one thread computes and inserts a value for an absent key. Other threads block on that key until computation completes.

---

**Q6.** Which collection choice is most appropriate for a sorted set of stock symbols where range queries like "all symbols between 'AAPL' and 'GOOG'" are frequent?

a) `HashSet`  
b) `ArrayList` with binary search  
c) `TreeSet`  
d) `LinkedHashSet`  

**Answer: c)** — `TreeSet` is backed by a Red-Black Tree, provides `subSet(from, to)` in O(log n), and maintains sorted order. `ArrayList` binary search is O(log n) but insertion is O(n).

---

**Q7.** What is printed by: `Map<String, Integer> m = new LinkedHashMap<>(); m.put("c", 3); m.put("a", 1); m.put("b", 2); System.out.println(m.keySet());`

a) `[a, b, c]`  
b) `[c, a, b]`  
c) Order is undefined  
d) `[b, a, c]`  

**Answer: b) [c, a, b]** — `LinkedHashMap` maintains insertion order. Items were inserted in order: c, a, b.

---

**Q8.** What is the worst-case time complexity of `HashMap.get()` in Java 7?

a) O(1)  
b) O(log n)  
c) O(n)  
d) O(n log n)  

**Answer: c) O(n)** — In Java 7, hash collision chains were linked lists. A pathological hash function (all keys to same bucket) made `get()` traverse the entire chain: O(n).

---

**Q9.** Which is the best structure for implementing a priority-based task scheduler where the highest-priority task is always served next?

a) `LinkedList` sorted by priority  
b) `PriorityQueue<Task>`  
c) `TreeMap<Priority, Task>`  
d) `ArrayList<Task>` with sorting on each get  

**Answer: b) PriorityQueue<Task>** — `PriorityQueue` is a binary heap: `offer()` is O(log n), `poll()` (get highest priority) is O(log n). `TreeMap` works too but more overhead. `LinkedList` sorting is O(n log n) per sort.

---

**Q10.** Why is `EnumMap` faster than `HashMap` for enum keys?

a) `EnumMap` uses less memory per entry  
b) `EnumMap` uses the enum's ordinal as array index — O(1) with no hashing or collision  
c) `EnumMap` is thread-safe by default  
d) `EnumMap` uses sorted keys for binary search  

**Answer: b)** — `EnumMap` is internally an array indexed by `enum.ordinal()`. `get()` is a direct array access: zero hash computation, zero collision, O(1) with excellent cache locality. Much faster than `HashMap` for enum keys.

---

## 3.12 Debugging Scenarios

### Debugging Scenario 1 — ConcurrentModificationException

> [!CAUTION]
> **Fail-Fast Iterator Violation**  
> `ArrayList` and `HashMap` iterators maintain an internal `expectedModCount`. Modifying the collection structure directly during iteration throws `ConcurrentModificationException`. Always use `Iterator.remove()` or `Collection.removeIf()`.

**Context**: A financial reconciliation service iterates over a `HashMap` and removes stale entries. Intermittent `ConcurrentModificationException` in production.

```java
// BROKEN CODE:
public void removeStaleEntries(Map<String, Position> positions, Instant cutoff) {
    for (Map.Entry<String, Position> entry : positions.entrySet()) {
        if (entry.getValue().getLastUpdated().isBefore(cutoff)) {
            positions.remove(entry.getKey());  // ConcurrentModificationException!
            // modCount incremented by remove() != expected modCount in iterator
        }
    }
}

// FIX 1: Iterator remove (correct for single-threaded):
public void removeStaleEntries(Map<String, Position> positions, Instant cutoff) {
    Iterator<Map.Entry<String, Position>> iter = positions.entrySet().iterator();
    while (iter.hasNext()) {
        Map.Entry<String, Position> entry = iter.next();
        if (entry.getValue().getLastUpdated().isBefore(cutoff)) {
            iter.remove();  // Safe: uses iterator's own remove
        }
    }
}

// FIX 2: Java 8 removeIf (cleaner):
positions.entrySet().removeIf(e -> e.getValue().getLastUpdated().isBefore(cutoff));

// FIX 3: Collect first, then remove:
List<String> toRemove = positions.entrySet().stream()
    .filter(e -> e.getValue().getLastUpdated().isBefore(cutoff))
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());
toRemove.forEach(positions::remove);
```

---

### Debugging Scenario 2 — HashMap Memory Bloat

**Context**: A session management service experiences OutOfMemoryError after 2 hours. Heap dump analysis shows HashMap with 10M entries but only 50K active sessions.

**Root cause:**
```java
class SessionManager {
    // Using String keys (session IDs) that are NEVER removed
    private final Map<String, Session> sessions = new ConcurrentHashMap<>();
    
    public Session getOrCreate(String sessionId) {
        return sessions.computeIfAbsent(sessionId, k -> new Session(k));
        // Sessions created on every request, but NEVER evicted!
        // After 2 hours of traffic: millions of expired sessions in memory
    }
}
```

**Fix:**
```java
class SessionManager {
    // Option 1: Caffeine cache with TTL eviction
    private final Cache<String, Session> sessions = Caffeine.newBuilder()
        .maximumSize(100_000)
        .expireAfterAccess(30, TimeUnit.MINUTES)
        .build();
    
    // Option 2: WeakHashMap (GC will evict when key is not otherwise referenced)
    // But: requires careful key lifecycle management
    
    // Option 3: Scheduled cleanup task
    @Scheduled(fixedRate = 60_000)
    public void evictExpiredSessions() {
        sessions.entrySet().removeIf(e -> e.getValue().isExpired());
    }
}
```

---

## 3.13 Architecture-Level Interview Question

```mermaid
flowchart LR
    Client["Trading Engine / Order Gateway"] --> L1["Layer 1: Local In-Process Cache
(Caffeine / CHM: sub-microsecond)"]
    L1 -.->|"Cache Miss"| L2["Layer 2: Distributed Cache Ring
(Redis Cluster / Aerospike: ~1ms)"]
    L2 -.->|"Cache Miss"| DB[(Database / Persistence)]
    
    L1 -->|"Async Mutations"| RingQueue["Write-Behind RingBuffer (Disruptor)"]
    RingQueue --> L2
    RingQueue --> DB
    
    style L1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style L2 fill:#e1f5fe,stroke:#0277bd,stroke-width:2px;
    style RingQueue fill:#fff3e0,stroke:#e65100,stroke-width:2px;
```


**Question:**

> *"Design a Read-Through, Write-Behind distributed cache for a payment platform. The cache must handle 100K reads/second, 10K writes/second, support TTL-based expiration, have a consistent hashing ring for horizontal scaling, and handle cache-node failures gracefully. Discuss your Java collection choices at each layer and their performance implications."*

**Model Answer:**

### Layer 1: Local In-Process Cache (L1)

```java
// Per-instance Caffeine cache (in-process, fastest)
// Java data structure: Caffeine uses ConcurrentHashMap + FrequencySketch (probabilistic)
Cache<String, Payment> l1Cache = Caffeine.newBuilder()
    .maximumSize(50_000)            // LRU eviction when full
    .expireAfterWrite(30, SECONDS)  // TTL
    .recordStats()                  // Prometheus metrics
    .build();

// Collections used internally by Caffeine:
// - ConcurrentHashMap for key → node lookup (O(1))
// - LRU eviction: Clock-Pro approximation (better than pure LRU under scan workloads)
// - FrequencySketch: int[4096] bit array for admission policy (no boxing!)
```

### Layer 2: Distributed Cache Ring (L2)

```java
// Consistent hashing ring using TreeMap
class PaymentCacheRing {
    private final TreeMap<Long, CacheNode> ring = new TreeMap<>();
    private final int virtualNodes = 150;
    
    // TreeMap.ceilingEntry(): O(log(totalVirtualNodes)) to find correct node
    // 10 physical nodes × 150 virtual = 1500 ring entries
    // O(log 1500) ≈ O(11) comparisons per route → negligible overhead
    
    public CacheNode locateNode(String key) {
        long hash = murmurHash(key);
        Map.Entry<Long, CacheNode> entry = ring.ceilingEntry(hash);
        return entry != null ? entry.getValue() : ring.firstEntry().getValue();
    }
}
```

### Layer 3: Write-Behind Queue

```java
// Write-behind: acknowledge write immediately, persist asynchronously
// Collections: ArrayBlockingQueue (bounded, backpressure built-in)
class WriteBehindQueue {
    private final ArrayBlockingQueue<WriteJob> queue = new ArrayBlockingQueue<>(100_000);
    
    // Producer (on write path):
    public void enqueue(WriteJob job) {
        if (!queue.offer(job, 10, MILLISECONDS)) {
            // Queue full → either block or circuit-break
            circuitBreaker.recordFailure();
        }
    }
    
    // Consumer threads (background DB writers):
    // Process batches of max 500 or every 50ms — whichever comes first
    void consumeLoop() {
        List<WriteJob> batch = new ArrayList<>(500);
        while (running) {
            queue.drainTo(batch, 500);  // Non-blocking drain up to 500 elements
            if (!batch.isEmpty()) {
                dbWriter.batchWrite(batch);
                batch.clear();
            } else {
                Thread.sleep(50);
            }
        }
    }
}
```

### Failure Handling

```java
// Node failure detection: scheduled health checks
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);
scheduler.scheduleAtFixedRate(() -> {
    for (CacheNode node : allNodes) {
        if (!node.isHealthy()) {
            ring.removeNode(node);        // Remove from ring
            redistributeKeys(node);       // Redistribute its portion of keyspace
        }
    }
}, 0, 5, SECONDS);
```

### Collection Choice Summary

| Component | Collection | Reason |
|---|---|---|
| L1 lookup | `ConcurrentHashMap` | O(1) concurrent reads, no read lock |
| Consistent hashing | `TreeMap` | O(log n) ceiling lookup for ring routing |
| Write queue | `ArrayBlockingQueue` | Bounded backpressure, thread-safe |
| Batch accumulation | `ArrayList(500)` | Pre-sized, no resizing during drain |
| Virtual node → physical node | `HashMap<Long, CacheNode>` | O(1) lookup during ring rebuild |
| Node health tracking | `ConcurrentHashMap<NodeId, Status>` | Concurrent writes from health check threads |

---

## Chapter Navigation

| [← Part 2: OOP Design at Scale](Part2_Chapter2_OOP_Design_at_Scale.md) | [Master Index (README)](README.md) | [Part 4: Exception Handling →](Part4_Chapter4_Exception_Handling.md) |
|:---:|:---:|:---:|
| 🏛️ **Domain Models & SOLID** | 📚 **Curriculum Portal** | 🛡️ **Fault-Tolerant Systems** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
