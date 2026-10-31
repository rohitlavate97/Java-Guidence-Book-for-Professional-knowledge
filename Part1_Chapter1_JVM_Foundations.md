# Part 1: Java Foundations & JVM Internals

> **Chapter 1: The JVM Universe — From Source to Execution**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Architecture](https://img.shields.io/badge/Focus-JVM%20Internals%20%26%20Memory-blue?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Most developers write Java. Staff Engineers understand what Java does to the machine."*

---

## Navigation
**Previous:** *Beginning of Series* | **Master Index:** [README.md](README.md) | **Next:** [Part 2: OOP Design at Scale →](Part2_Chapter2_OOP_Design_at_Scale.md)

---

## Table of Contents
- [1.1 History & Evolution — Why Java Was Designed This Way](#11-history--evolution--why-java-was-designed-this-way)
  - [The Problem Java Solved (1991–1995)](#the-problem-java-solved-19911995)
  - [Key Design Decisions and Their Performance Consequences](#key-design-decisions-and-their-performance-consequences)
  - [Java's Evolution Timeline (What Changed and Why)](#javas-evolution-timeline-what-changed-and-why)
- [1.2 JDK vs JRE vs JVM — A Precise Model](#12-jdk-vs-jre-vs-jvm--a-precise-model)
  - [Production Relevance](#production-relevance)
- [1.3 The Compilation Process — What Really Happens](#13-the-compilation-process--what-really-happens)
  - [What `javac` Does](#what-javac-does)
  - [Bytecode Is Not Machine Code](#bytecode-is-not-machine-code)
  - [JIT Compilation — The Performance Bridge](#jit-compilation--the-performance-bridge)
- [1.4 ClassLoader Hierarchy — Deep Internals](#14-classloader-hierarchy--deep-internals)
  - [The Three-Tier Hierarchy (Pre-Java 9)](#the-three-tier-hierarchy-pre-java-9)
  - [Parent Delegation Model](#parent-delegation-model)
  - [The ClassCastException Across ClassLoaders](#the-classcastexception-across-classloaders)
  - [Custom ClassLoader Use Cases (Production)](#custom-classloader-use-cases-production)
- [1.5 JVM Runtime Data Areas — Memory Architecture](#15-jvm-runtime-data-areas--memory-architecture)
  - [The Stack — Per-Thread Memory](#the-stack--per-thread-memory)
  - [Stack vs Heap Performance Implications](#stack-vs-heap-performance-implications)
  - [The Heap — Object Allocation Space](#the-heap--object-allocation-space)
  - [Metaspace — Replacing PermGen](#metaspace--replacing-permgen)
- [1.6 Object Memory Layout — The True Cost of Objects](#16-object-memory-layout--the-true-cost-of-objects)
  - [Object Header Structure (64-bit JVM, Compressed OOPs)](#object-header-structure-64-bit-jvm-compressed-oops)
  - [Approximate Object Size Calculation](#approximate-object-size-calculation)
  - [Primitive vs Object Overhead — Real Impact](#primitive-vs-object-overhead--real-impact)
- [1.7 String Pool Internals — The Most Misunderstood Topic](#17-string-pool-internals--the-most-misunderstood-topic)
  - [How Strings Are Stored](#how-strings-are-stored)
  - [String Identity vs Equality](#string-identity-vs-equality)
  - [String Immutability — Design and Security](#string-immutability--design-and-security)
  - [Java 9 Compact Strings (Performance Win)](#java-9-compact-strings-performance-win)
  - [String Concatenation Internals](#string-concatenation-internals)
- [1.8 equals() and hashCode() Contract — Production Impact](#18-equals-and-hashcode-contract--production-impact)
  - [The Contract](#the-contract)
  - [What Happens When You Violate the Contract](#what-happens-when-you-violate-the-contract)
  - [HashMap Internal Lookup Process](#hashmap-internal-lookup-process)
  - [Correct and Production-Quality Implementation](#correct-and-production-quality-implementation)
  - [Java 14+ Records — Correct by Construction](#java-14-records--correct-by-construction)
  - [Hash Collision — Performance Degradation](#hash-collision--performance-degradation)
- [1.9 DSA Integration — Big-O, Arrays, and Strings](#19-dsa-integration--big-o-arrays-and-strings)
  - [Big-O Fundamentals — What Every Staff Engineer Knows Cold](#big-o-fundamentals--what-every-staff-engineer-knows-cold)
  - [Array Internals — Why Arrays Are Fast](#array-internals--why-arrays-are-fast)
  - [String Algorithm Patterns](#string-algorithm-patterns)
- [1.10 Staff Engineer Perspective](#110-staff-engineer-perspective)
  - [How Mid-Level Engineers Think About This Material](#how-mid-level-engineers-think-about-this-material)
  - [How Senior Engineers Think](#how-senior-engineers-think)
  - [How Staff Engineers Think](#how-staff-engineers-think)
  - [Memory Cost Considerations](#memory-cost-considerations)
  - [Performance Implications](#performance-implications)
  - [Failure Scenarios](#failure-scenarios)
  - [Common Real-World Bugs](#common-real-world-bugs)
- [1.11 Chapter Summary — Key Takeaways](#111-chapter-summary--key-takeaways)
- [1.12 MCQ Questions](#112-mcq-questions)
- [1.13 Coding Exercises](#113-coding-exercises)
  - [Exercise 1 — Analyze Object Memory Cost](#exercise-1--analyze-object-memory-cost)
  - [Exercise 2 — Fix the equals/hashCode Violation](#exercise-2--fix-the-equalshashcode-violation)
  - [Exercise 3 — Custom ClassLoader](#exercise-3--custom-classloader)
  - [Exercise 4 — String Algorithm: Minimum Window Substring](#exercise-4--string-algorithm-minimum-window-substring)
  - [Exercise 5 — JVM Warm-Up Benchmark](#exercise-5--jvm-warm-up-benchmark)
- [1.14 Debugging Scenarios](#114-debugging-scenarios)
  - [Debugging Scenario 1 — The Disappearing Transaction](#debugging-scenario-1--the-disappearing-transaction)
  - [Debugging Scenario 2 — Metaspace Memory Leak](#debugging-scenario-2--metaspace-memory-leak)
- [1.15 Architecture-Level Interview Question](#115-architecture-level-interview-question)
  - [Architecture: Multi-Tenant Plugin ClassLoader Design](#architecture-multi-tenant-plugin-classloader-design)
- [Chapter Navigation](#chapter-navigation)

---

## 1.1 History & Evolution — Why Java Was Designed This Way

Understanding Java's design decisions is not academic trivia. It directly explains why the JVM behaves the way it does in production systems, and why certain performance characteristics exist.

### The Problem Java Solved (1991–1995)

In 1991, Sun Microsystems initiated *Project Green* under James Gosling. The original target was embedded systems — set-top boxes and consumer electronics — where:

- Hardware varied wildly (different CPUs, different instruction sets)
- C/C++ code had to be recompiled per platform
- Memory was scarce and deterministic behavior was critical

The insight was: **write once, run anywhere**. Instead of compiling to native machine code, compile to an intermediate representation — **bytecode** — and run that on a virtual machine that abstracts the hardware.

Java 1.0 launched in 1995. The language borrowed heavily from C/C++ for syntax, added garbage collection from Lisp/Smalltalk, and introduced a mandatory runtime (the JVM).

### Key Design Decisions and Their Performance Consequences

| Decision | Reason | Production Consequence |
|---|---|---|
| Bytecode + JVM | Platform independence | JIT warm-up cost; cold start latency |
| Garbage Collection | Safety, no manual memory | GC pause spikes; tuning required |
| Everything is an object (almost) | OOP purity | Boxing overhead; cache-miss cost |
| Single inheritance | Avoid diamond problem | Forces interface-based design |
| Checked exceptions | Force error handling | API verbosity; over-catching bugs |
| Strong typing | Safety and tooling | Verbose generics; type erasure limits |
| Write-once semantics | Portability | JIT needed to reach native performance |

### Java's Evolution Timeline (What Changed and Why)

```text
Java 1.0  (1996) - Core language, AWT, applets
Java 1.2  (1998) - Collections framework, JIT compiler introduced
Java 1.4  (2002) - NIO, assert, regex
Java 5    (2004) - Generics, Autoboxing, Enum, Varargs, Enhanced for-loop, Annotations
Java 6    (2006) - Performance improvements, JDBC 4.0
Java 7    (2011) - try-with-resources, diamond operator, NIO.2, fork/join
Java 8    (2014) - Lambdas, Streams, Optional, Default methods, Date/Time API *** MAJOR ***
Java 9    (2017) - Modules (Project Jigsaw), JShell
Java 10   (2018) - Local variable type inference (var)
Java 11   (2018) - LTS. String methods, HttpClient, removed deprecated APIs
Java 14   (2020) - Records (preview), Pattern matching (preview)
Java 16   (2021) - Records stable, instanceof pattern matching stable
Java 17   (2021) - LTS. Sealed classes, strong encapsulation
Java 21   (2023) - LTS. Virtual Threads (Project Loom), Pattern matching switch, Sequenced Collections
```

> [!NOTE]
> **Staff Engineer Insight**  
> Most production systems run Java 11 or Java 17 LTS. Knowing what changed between versions helps you answer: *"Why does this code behave differently on Java 8 vs Java 17?"* — a common production debugging scenario.

---

## 1.2 JDK vs JRE vs JVM — A Precise Model

This distinction matters for containerized deployments, minimal Docker images, and licensing decisions.

```mermaid
flowchart TD
    subgraph JDK["JDK (Java Development Kit)"]
        subgraph JRE["JRE (Java Runtime Environment)"]
            subgraph JVM["JVM (Java Virtual Machine)"]
                CL["Class Loader Subsystem"]
                RDA["Runtime Data Areas (Heap, Stack, Metaspace)"]
                EE["Execution Engine (Interpreter + JIT + GC)"]
                JNI["Native Method Interface (JNI)"]
            end
            LIBS["Core Libraries (java.base, java.util, java.io)"]
        end
        TOOLS["Developer Tools (javac, javadoc, jdb, jstat, jcmd, jshell)"]
    end
    style JDK fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style JRE fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    style JVM fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
```

```text
+--------------------------------------------------------------+
|                          JDK                                 |
|  (Java Development Kit - for developers)                     |
|                                                              |
|  +---------------------------------------------------+       |
|  |                    JRE                            |       |
|  |  (Java Runtime Environment - for running apps)   |       |
|  |                                                   |       |
|  |  +------------------------------------------+    |       |
|  |  |               JVM                         |    |       |
|  |  |  (Java Virtual Machine - executes bytecode)|   |       |
|  |  |                                            |    |       |
|  |  |  - Class Loader                            |    |       |
|  |  |  - Runtime Data Areas                      |    |       |
|  |  |  - Execution Engine (JIT + Interpreter)    |    |       |
|  |  |  - Garbage Collector                       |    |       |
|  |  |  - Native Method Interface (JNI)           |    |       |
|  |  +------------------------------------------+    |       |
|  |                                                   |       |
|  |  + Core Libraries (java.lang, java.util, etc.)    |       |
|  +---------------------------------------------------+       |
|                                                              |
|  + Compiler (javac)                                          |
|  + Debugger (jdb)                                            |
|  + Profiler (jvisualvm, jconsole)                            |
|  + Documentation (javadoc)                                   |
|  + Jar tool, jshell, jlink, jmod                             |
+--------------------------------------------------------------+
```

### Production Relevance

- **Docker images**: Use `eclipse-temurin:17-jre` (JRE only) instead of `-jdk` for production containers — reduces image size by ~150MB.
- **Java 11+ note**: The JRE as a separate distribution was removed. You now use `jlink` to create a custom minimal runtime.
- **GraalVM Native Image**: Compiles Java to native binary — no JVM at runtime. Eliminates warm-up cost at the expense of AOT compilation time.

---

## 1.3 The Compilation Process — What Really Happens

```text
YourCode.java
     |
     |  javac (compiler)
     v
YourCode.class  (bytecode - platform independent)
     |
     |  JVM ClassLoader (loads at runtime)
     v
     |  Bytecode Verifier (security check)
     v
     |  Interpreter (initial execution)
     v
     |  JIT Compiler (compiles hot paths to native code)
     v
Native Machine Code (executed by CPU)
```

### What `javac` Does

The Java compiler performs:
1. **Lexical analysis** — tokenizes source code
2. **Parsing** — builds Abstract Syntax Tree (AST)
3. **Semantic analysis** — type checking, symbol resolution
4. **Desugaring** — converts syntactic sugar (`for-each` → `Iterator`, `String switch` → `hashCode()` dispatch, generics erasure)
5. **Bytecode generation** — emits `.class` files

**Key insight**: `javac` does very little optimization. It trusts the JIT to optimize.

### Bytecode Is Not Machine Code

Let's see what a simple method compiles to:

```java
public int add(int a, int b) {
    return a + b;
}
```

Bytecode (via `javap -c`):
```java
public int add(int, int);
  Code:
     0: iload_1        // push local var 1 (a) onto operand stack
     1: iload_2        // push local var 2 (b) onto operand stack
     2: iadd           // pop 2 ints, add, push result
     3: ireturn        // return int from top of stack
```

The JVM is a **stack-based** virtual machine. Operations consume from and produce to an **operand stack**. This is different from register-based architectures (like x86), which is why JIT compilation is necessary for performance.

### JIT Compilation — The Performance Bridge

The JVM uses a **tiered compilation** strategy (since Java 7):

```text
Method invocation count:
  0        -> Interpreted (Tier 0)
  ~2,000   -> C1 compiled (Tier 3) - fast compile, basic optimization
  ~15,000  -> C2 compiled (Tier 4) - aggressive optimizations

Optimizations at Tier 4:
- Inlining (eliminates method call overhead)
- Escape analysis (stack allocate objects that don't escape)
- Loop unrolling
- Dead code elimination
- Intrinsics (replace with native CPU instructions)
```

**Production implication — Cold Start / Warm-Up:**

```java
// Benchmark timing pattern you MUST know:
// First 10,000 iterations → slow (interpreted, C1)
// After 15,000 iterations → fast (C2 compiled)
// Measuring latency before JIT warms up = misleading results
```

This is why production systems in fintech often **pre-warm** their JVM by sending dummy traffic before routing real load. It's also why **JMH (Java Microbenchmark Harness)** has a warmup phase.

---

## 1.4 ClassLoader Hierarchy — Deep Internals

The ClassLoader system is the JVM's security boundary and module boundary. Misunderstanding it causes `ClassCastException` across ClassLoaders — a non-obvious production bug.

### The Three-Tier Hierarchy (Pre-Java 9)

```mermaid
flowchart TD
    Bootstrap["Bootstrap ClassLoader
(Native C++ | java.base, core runtime)"]
    Platform["Platform ClassLoader (formerly Extension)
(JDK modules, non-base platform classes)"]
    App["Application / System ClassLoader
(Application Classpath & -cp / -jar)"]
    Custom["Custom ClassLoaders
(PluginLoaders, Tomcat WebAppLoader, OSGi)"]

    Bootstrap -->|"Parent of"| Platform
    Platform -->|"Parent of"| App
    App -->|"Parent of"| Custom

    Custom -.->|"1. Delegates Up"| App
    App -.->|"2. Delegates Up"| Platform
    Platform -.->|"3. Delegates Up"| Bootstrap
    Bootstrap -.->|"4. If not found, resolves down"| Platform
    Platform -.->|"5. If not found, resolves down"| App
    App -.->|"6. If not found, resolves down"| Custom

    style Bootstrap fill:#ffebee,stroke:#c62828,stroke-width:2px;
    style Platform fill:#fff3e0,stroke:#ef6c00,stroke-width:2px;
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style Custom fill:#e1f5fe,stroke:#0277bd,stroke-width:2px;
```

```text
Bootstrap ClassLoader  (C++ code, built into JVM)
    |   loads: java.lang.*, java.util.*, rt.jar
    |
Platform ClassLoader  (was Extension ClassLoader pre-Java 9)
    |   loads: Java SE platform APIs, modules
    |
Application ClassLoader  (System ClassLoader)
        loads: your application classes, classpath
```

### Parent Delegation Model

```java
// Pseudocode of ClassLoader.loadClass():
Class<?> loadClass(String name) {
    // 1. Check if already loaded (cache)
    Class<?> c = findLoadedClass(name);
    if (c != null) return c;
    
    // 2. Delegate to PARENT first (parent delegation)
    try {
        c = parent.loadClass(name);  // Ask parent before self
        if (c != null) return c;
    } catch (ClassNotFoundException e) { }
    
    // 3. Parent didn't find it — find ourselves
    return findClass(name);
}
```

**Why parent delegation?**
- Security: prevents malicious code from shadowing `java.lang.String`
- Uniqueness: ensures only one version of a class loaded per ClassLoader

### The ClassCastException Across ClassLoaders

```java
// This is a real production bug pattern in plugin systems, OSGi, and application servers:

ClassLoader loader1 = new URLClassLoader(urls);
ClassLoader loader2 = new URLClassLoader(urls);  // Different instance, same URLs

Class<?> clazz1 = loader1.loadClass("com.example.Service");
Class<?> clazz2 = loader2.loadClass("com.example.Service");

// clazz1 != clazz2 (different ClassLoader = different Class objects)
Object obj = clazz1.newInstance();
clazz2.cast(obj);  // THROWS ClassCastException even though same class name!
```

**Staff Engineer Note:** This is the root cause of issues in Tomcat (webapp classloaders), Spring's hot-reload, and Java EE/Jakarta EE container classloading bugs.

### Custom ClassLoader Use Cases (Production)

- **Hot code reload**: Discard old ClassLoader, create new one, reload classes
- **Plugin/OSGi systems**: Isolated classloaders per plugin
- **Bytecode instrumentation**: Load modified bytecode (used by APM tools like New Relic, Datadog)
- **Encrypted JAR loading**: Decrypt and load classes at runtime

```java
public class HotReloadClassLoader extends ClassLoader {
    private final Path classDir;
    
    public HotReloadClassLoader(Path classDir, ClassLoader parent) {
        super(parent);
        this.classDir = classDir;
    }
    
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        Path classFile = classDir.resolve(name.replace('.', '/') + ".class");
        try {
            byte[] bytes = Files.readAllBytes(classFile);
            return defineClass(name, bytes, 0, bytes.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name, e);
        }
    }
}
```

---

## 1.5 JVM Runtime Data Areas — Memory Architecture

This is the most critical section for performance engineering, GC tuning, and memory leak analysis.

```text
+=====================================================================+
|                        JVM Memory Layout                           |
|                                                                     |
|  +--------------------+    +--------------------+                  |
|  |   Thread Stack 1   |    |   Thread Stack 2   |  ...             |
|  |  (per-thread)      |    |  (per-thread)      |                  |
|  |  - Stack Frames    |    |  - Stack Frames    |                  |
|  |  - Local Variables |    |  - Local Variables |                  |
|  |  - Operand Stack   |    |  - Operand Stack   |                  |
|  |  - Return Address  |    |  - Return Address  |                  |
|  +--------------------+    +--------------------+                  |
|                                                                     |
|  +---------------------------------------------------------------+ |
|  |                        HEAP                                   | |
|  |  (shared across all threads)                                  | |
|  |                                                               | |
|  |  +-----------------------+  +----------------------------+    | |
|  |  |    Young Generation   |  |      Old Generation        |    | |
|  |  |  +------+  +--------+ |  |  (Tenured Space)           |    | |
|  |  |  | Eden |  |Survivor| |  |  Long-lived objects        |    | |
|  |  |  |      |  | S0 | S1| |  |  Large objects             |    | |
|  |  |  +------+  +--------+ |  +----------------------------+    | |
|  |  |  New short-lived objs |                                     | |
|  |  +-----------------------+                                     | |
|  +---------------------------------------------------------------+ |
|                                                                     |
|  +---------------------------------------------------------------+ |
|  |                      METASPACE                                | |
|  |  (off-heap, native memory — replaces PermGen pre-Java 8)     | |
|  |  - Class metadata                                             | |
|  |  - Method bytecodes                                           | |
|  |  - Static variables (references, not objects)                 | |
|  |  - Interned Strings (moved to heap in Java 7+)                | |
|  +---------------------------------------------------------------+ |
|                                                                     |
|  +---------------------------+                                      |
|  |    Code Cache             |                                      |
|  |  JIT-compiled native code |                                      |
|  +---------------------------+                                      |
+=====================================================================+
```

### The Stack — Per-Thread Memory

Each thread gets its own stack. Each method call creates a **stack frame**:

```text
Thread Stack (default: 512KB - 1MB per thread)
│
├── Frame: main()
│   ├── Local Variables: args[]
│   └── Operand Stack
│
├── Frame: processOrder()
│   ├── Local Variables: order, total, discount
│   └── Operand Stack
│
└── Frame: calculateDiscount()
    ├── Local Variables: price, rate
    └── Operand Stack  ← current executing frame
```

**What lives on the stack:**
- Primitive values (`int`, `long`, `double`, `boolean`, etc.)
- Object **references** (not objects themselves)
- Return addresses
- Method arguments

**What does NOT live on the stack:**
- Objects (they live on the heap)
- Arrays (heap-allocated)

```java
void example() {
    int x = 42;           // x (int value) lives ON stack
    String s = "hello";   // s (reference/pointer) ON stack, String object ON heap
    Object obj = new Object(); // obj reference ON stack, Object ON heap
}
```

### Stack vs Heap Performance Implications

| Aspect | Stack | Heap |
|---|---|---|
| Allocation speed | O(1) — just decrement stack pointer | Slower — needs free space finding |
| Deallocation | Automatic (method return) | GC required |
| Size | Small (MB range) | Large (GB range) |
| Thread safety | Thread-local, no contention | Shared, GC must coordinate |
| Cache behavior | Excellent (CPU cache friendly) | Variable (pointer chasing) |
| Fragmentation | None | Possible without compaction |

**Production implication:** JIT escape analysis can detect objects that don't escape a method scope and **stack-allocate** them — completely bypassing heap allocation and GC. This is a significant optimization for short-lived objects.

```java
// JIT MAY stack-allocate this (escape analysis):
void process() {
    Point p = new Point(1, 2);   // p never escapes this method
    int sum = p.x + p.y;
    System.out.println(sum);
    // p is stack-allocated: no GC pressure
}

// JIT CANNOT stack-allocate (escapes):
Point createPoint() {
    return new Point(1, 2);  // escapes: returned to caller → heap allocation
}
```

### The Heap — Object Allocation Space

The heap is divided into **generations** based on the generational hypothesis: *most objects die young*.

```text
Young Generation (minor GC - fast, frequent):
  Eden:       New objects born here
  Survivor 0: Objects that survived 1+ minor GC
  Survivor 1: Objects that survived 1+ minor GC

Flow: Eden → (Minor GC) → Survivor → (age threshold ~15) → Old Gen

Old Generation (major/full GC - slow, infrequent):
  Long-lived objects
  Promoted from Young Gen after surviving GC cycles

Default sizes (Java 17, G1GC):
  Heap: -Xms=256m to -Xmx (max)
  Young Gen: ~25% of heap by default
```

### Metaspace — Replacing PermGen

Prior to Java 8, class metadata was stored in **PermGen** (Permanent Generation), which was part of the heap with a fixed maximum (`-XX:MaxPermSize`). It was a constant source of `OutOfMemoryError: PermGen space` in production.

Java 8 replaced PermGen with **Metaspace**:

| Feature | PermGen (< Java 8) | Metaspace (Java 8+) |
|---|---|---|
| Location | Heap (fixed size) | Native memory (OS managed) |
| Default max | 64MB–256MB (fixed) | Unlimited (bounded by OS) |
| OOM risk | High (fixed limit) | Lower (dynamic growth) |
| GC trigger | Full GC to collect | Triggered by class unloading |
| Tuning flag | -XX:MaxPermSize | -XX:MaxMetaspaceSize |

**Production bug:** Even with Metaspace, you can still get `OutOfMemoryError: Metaspace` if ClassLoaders are leaked (common in servlet containers when redeploying without restarting).

---

## 1.6 Object Memory Layout — The True Cost of Objects

Every Java object on the heap has overhead beyond its fields. Understanding this is essential for memory-sensitive systems.

### Object Header Structure (64-bit JVM, Compressed OOPs)

```text
+------------------+------------------+
|   Mark Word      |  Class Pointer   |
|   (8 bytes)      |  (4 bytes w/COOP)|
+------------------+------------------+
|      Instance Data (fields)         |
|   (aligned to 8-byte boundary)      |
+------------------+------------------+
|      Padding (if needed)            |
|   (to 8-byte alignment)             |
+------------------+------------------+
```

**Mark Word contains (depending on state):**
- Identity hash code (unused bits)
- GC age (4 bits — max 15 before promotion)
- Lock state (biased locking info or monitor pointer)
- GC marking bits

### Approximate Object Size Calculation

```text
Minimum object size = Header + fields + padding

Example: Integer object
  Header:     12 bytes (8 mark word + 4 class pointer w/COOP)
  int value:   4 bytes
  Total:      16 bytes  (already 8-byte aligned)

Compare:
  int primitive:   4 bytes
  Integer object: 16 bytes  ← 4x overhead

Example: Empty ArrayList
  Header:       12 bytes
  elementData:   4 bytes (reference to array)
  size:          4 bytes (int)
  modCount:      4 bytes (int)
  Total:        24 bytes + array overhead
  
Array header:   16 bytes (mark word + class pointer + length int + padding)
Object[] empty:  16 bytes (header only)

So new ArrayList() ~ 24 + 16 = 40 bytes before any elements
```

**Tool to verify:** Use `jol-core` (Java Object Layout):

```xml
<!-- In pom.xml -->
<dependency>
    <groupId>org.openjdk.jol</groupId>
    <artifactId>jol-core</artifactId>
    <version>0.17</version>
</dependency>
```

```java
import org.openjdk.jol.info.ClassLayout;

public class MemoryInspector {
    public static void main(String[] args) {
        System.out.println(ClassLayout.parseInstance(new Integer(42)).toPrintable());
        System.out.println(ClassLayout.parseClass(String.class).toPrintable());
    }
}
```

### Primitive vs Object Overhead — Real Impact

```java
// Memory cost analysis
int[]     arr1 = new int[1_000_000];       
// 16 (array header) + 4 * 1_000_000 = ~4 MB

Integer[] arr2 = new Integer[1_000_000];   
// 16 (array header) + 4 * 1_000_000 (refs) + 16 * 1_000_000 (Integer objects)
// = ~20 MB  ← 5x more memory
// PLUS: cache misses from pointer chasing → much slower iteration

// In fintech: processing 1M transaction amounts
// double[] → fast, cache-friendly
// Double[] → slow, GC pressure, 5x memory
```

**Interview question:** *"Why is an ArrayList<Integer> slower than an int[] for numeric computation?"*

Answer involves:
1. Boxing/unboxing overhead on every access
2. Memory: 16 bytes per Integer vs 4 bytes per int
3. Cache misses: Integer[] stores references (pointer chasing), int[] is contiguous
4. GC pressure: many Integer objects in heap

---

## 1.7 String Pool Internals — The Most Misunderstood Topic

Strings are the most common object in Java applications. Understanding the pool is critical for both performance and memory management.

### How Strings Are Stored

```text
+----------------------------------------------------+
|                  HEAP                              |
|                                                    |
|   [String Pool / Interned Strings Area]            |
|   (part of heap since Java 7; was PermGen before)  |
|                                                    |
|   "hello" ─────────────────┐                      |
|   "world" ─────────┐       │                      |
|                     │       │                      |
|   s1 ──────────────►│String │                      |
|   s2 ──────────────►│object │                      |
|   (same reference!) │"hello"│                      |
|                     └───────┘                      |
|                                                    |
|   s3 = new String("hello") → NEW String object     |
|   (NOT in pool, different reference)               |
+----------------------------------------------------+
```

### String Identity vs Equality

```java
String s1 = "hello";           // Pool entry
String s2 = "hello";           // Same pool entry
String s3 = new String("hello"); // New heap object, NOT in pool
String s4 = s3.intern();       // Returns pool entry (same as s1)

System.out.println(s1 == s2);  // true  (same pool reference)
System.out.println(s1 == s3);  // false (different object)
System.out.println(s1 == s4);  // true  (intern() returned pool entry)
System.out.println(s1.equals(s3)); // true (value equality)
```

### String Immutability — Design and Security

```java
// String is final and char[] value is private final:
public final class String {
    private final byte[] value;  // Java 9+: compact strings (byte[] not char[])
    private final byte coder;    // LATIN1 or UTF16
    private int hash;            // cached hashcode, lazily computed
}
```

**Why immutable?**
1. **Thread safety**: Can be shared across threads without synchronization
2. **String pool safety**: Pool only works if strings can't change
3. **HashMap key safety**: Hash doesn't change, safe as key
4. **Security**: Passwords/filenames can't be altered after validation

### Java 9 Compact Strings (Performance Win)

Before Java 9: `char[]` (each char = 2 bytes, even for ASCII)
Java 9+: `byte[]` with `coder` flag:
- If all chars are Latin-1: 1 byte per char
- If any char needs more: 2 bytes per char (UTF-16)

**Memory impact:**
```text
"hello" (5 ASCII chars):
  Java 8:  12 (header) + 4 (array header base) + 10 (5 chars × 2) = ~40 bytes
  Java 9+: 12 (header) + 4 (array header base) + 5  (5 chars × 1) = ~32 bytes
  
For ASCII-heavy workloads (English text, JSON keys, SQL queries):
  ~20-30% reduction in String memory footprint
```

### String Concatenation Internals

```java
// Source code:
String result = "Hello" + name + "! You are " + age + " years old.";

// Java 8 compiled to (roughly):
String result = new StringBuilder()
  .append("Hello")
  .append(name)
  .append("! You are ")
  .append(age)
  .append(" years old.")
  .toString();

// Java 9+ uses invokedynamic + StringConcatFactory
// More efficient: avoids intermediate StringBuilder in some cases
// JIT can optimize further
```

**Anti-Pattern — String concatenation in loops:**

```java
// BAD: O(n²) time and memory — each += creates a new String
String result = "";
for (int i = 0; i < 10000; i++) {
    result += data[i];  // New String object every iteration!
}

// GOOD: O(n) — StringBuilder reuses internal buffer
StringBuilder sb = new StringBuilder(10000 * avgLength);
for (int i = 0; i < 10000; i++) {
    sb.append(data[i]);
}
String result = sb.toString();
```

---

## 1.8 equals() and hashCode() Contract — Production Impact

This is one of the most critical correctness topics in Java. Violations cause silent data corruption in `HashMap`, `HashSet`, and all associative data structures.

### The Contract

```text
If a.equals(b) == true, then a.hashCode() == b.hashCode() MUST be true.

Contrapositive: If a.hashCode() != b.hashCode(), then a.equals(b) == false.

Note: a.hashCode() == b.hashCode() does NOT imply a.equals(b) == true.
      (hash collision is allowed — but should be rare)
```

**Corollary**: If you override `equals()`, you MUST override `hashCode()`.

### What Happens When You Violate the Contract

```java
// Broken class: overrides equals() but NOT hashCode()
class BrokenKey {
    String id;
    
    BrokenKey(String id) { this.id = id; }
    
    @Override
    public boolean equals(Object o) {
        return o instanceof BrokenKey && this.id.equals(((BrokenKey)o).id);
    }
    // hashCode() NOT overridden → uses Object.hashCode() (identity-based)
}

Map<BrokenKey, String> map = new HashMap<>();
BrokenKey key1 = new BrokenKey("TXN-001");
map.put(key1, "transaction data");

BrokenKey key2 = new BrokenKey("TXN-001"); // Same id, different object
System.out.println(map.get(key2)); // null !!! DATA LOST
// key1.hashCode() != key2.hashCode() → HashMap looks in wrong bucket
```

### HashMap Internal Lookup Process

```text
HashMap.get(key):
  1. Compute key.hashCode()
  2. Apply hash spreading: (h = key.hashCode()) ^ (h >>> 16)
  3. Compute bucket index: hash & (capacity - 1)
  4. Find bucket (linked list or tree)
  5. For each entry in bucket: entry.key == key || entry.key.equals(key)
  6. Return value if found, else null

If hashCode() is inconsistent: Step 3 gives wrong bucket → miss
If equals() is inconsistent: Step 5 never matches → miss
```

### Correct and Production-Quality Implementation

```java
public final class TransactionId {
    private final String prefix;
    private final long sequence;
    
    public TransactionId(String prefix, long sequence) {
        // Defensive null check
        this.prefix = Objects.requireNonNull(prefix, "prefix cannot be null");
        this.sequence = sequence;
    }
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                        // identity shortcut
        if (!(o instanceof TransactionId)) return false;   // null-safe type check
        TransactionId other = (TransactionId) o;
        return this.sequence == other.sequence 
            && Objects.equals(this.prefix, other.prefix);  // null-safe comparison
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(prefix, sequence);  // consistent with equals
        // Internally: 31 * (31 * 1 + prefix.hashCode()) + Long.hashCode(sequence)
    }
    
    @Override
    public String toString() {
        return prefix + "-" + sequence;
    }
}
```

### Java 14+ Records — Correct by Construction

```java
// Records automatically generate correct equals, hashCode, toString
record TransactionId(String prefix, long sequence) {
    // Compact constructor for validation
    TransactionId {
        Objects.requireNonNull(prefix, "prefix cannot be null");
    }
}
// equals(): compares all components by value ✓
// hashCode(): consistent with equals ✓
// Immutable by default ✓
```

### Hash Collision — Performance Degradation

```java
// Pathological hashCode (all same value) → O(n) HashMap
class BadKey {
    int id;
    
    @Override
    public int hashCode() { return 42; } // ALL objects → same bucket
    
    @Override
    public boolean equals(Object o) {
        return o instanceof BadKey && ((BadKey)o).id == this.id;
    }
}

// HashMap degrades from O(1) to O(n) — all entries in one bucket (linked list)
// Java 8+ treeification: after 8 entries in bucket, converts to Red-Black Tree
// Improves worst-case to O(log n) but still far from O(1)
```

**Security note:** Hash flooding attacks exploit this. An adversary sends crafted HTTP request parameters where all keys have the same hash, causing server-side HashMap to degrade to O(n). Java 7+ uses randomized hash seeds to mitigate this.

---

## 1.9 DSA Integration — Big-O, Arrays, and Strings

### Big-O Fundamentals — What Every Staff Engineer Knows Cold

```text
Notation  Growth      Example                    Practical Example
O(1)      Constant    Array access a[i]          HashMap get (amortized)
O(log n)  Logarithmic Binary search              TreeMap get
O(n)      Linear      Array scan                 ArrayList contains
O(n log n) Linearithm Merge sort                 Collections.sort()
O(n²)     Quadratic   Nested loops               Bubble sort
O(2^n)    Exponential Recursive subset gen       Brute force combinations
O(n!)     Factorial   Permutation generation     TSP brute force

Space complexity uses same notation for memory.
```

**Critical**: An algorithm can have O(1) amortized time but O(n) worst case (e.g., `ArrayList.add()` during resize). In latency-sensitive systems, worst-case matters more than average.

### Array Internals — Why Arrays Are Fast

```java
// Arrays in Java:
int[] arr = new int[5];

// Memory layout (contiguous):
// [header 16 bytes][0][1][2][3][4]
// All elements adjacent in memory → CPU cache lines fetched efficiently

// Cache line = 64 bytes → fits 16 ints or 8 longs in one fetch

// Array element access: O(1)
// arr[i] = base_address + (i * element_size)
// This is a single arithmetic operation + memory read
```

### String Algorithm Patterns

**Pattern 1: Two Pointer — Palindrome Check**

```java
// O(n) time, O(1) space
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) return false;
        left++;
        right--;
    }
    return true;
}
// Note: s.charAt(i) is O(1) — direct array access
// Avoid s.toCharArray() if memory is a concern (creates new array O(n) space)
```

**Pattern 2: Sliding Window — Longest Substring Without Repeating**

```java
// O(n) time, O(min(m,n)) space where m = charset size
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> lastSeen = new HashMap<>();
    int maxLen = 0, windowStart = 0;
    
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (lastSeen.containsKey(c) && lastSeen.get(c) >= windowStart) {
            windowStart = lastSeen.get(c) + 1;  // shrink window
        }
        lastSeen.put(c, i);
        maxLen = Math.max(maxLen, i - windowStart + 1);
    }
    return maxLen;
}
// Space analysis: lastSeen holds at most charset size entries
// For ASCII: max 128 entries regardless of input size → O(1) space
// For Unicode: O(k) where k = unique chars in input
```

**Pattern 3: Frequency Map — Anagram Detection**

```java
// O(n) time, O(1) space (bounded by alphabet size)
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    
    int[] freq = new int[26]; // Only lowercase English letters
    for (int i = 0; i < s.length(); i++) {
        freq[s.charAt(i) - 'a']++;
        freq[t.charAt(i) - 'a']--;
    }
    for (int count : freq) {
        if (count != 0) return false;
    }
    return true;
}
// Why int[26] instead of HashMap<Character, Integer>?
// int[26]: ~120 bytes stack-allocated, cache-line friendly
// HashMap: ~hundreds of bytes heap-allocated, 4 objects per entry minimum
// For alphabet-bounded problems, array wins on both memory and speed
```

---

## 1.10 Staff Engineer Perspective

### How Mid-Level Engineers Think About This Material

- "I know to use `equals()` instead of `==` for Strings."
- "I know the heap is for objects and stack is for primitives."
- "I know the JVM runs bytecode."
- Uses `String` concatenation in loops without thinking about it.
- Rarely thinks about object header overhead.
- Treats `Integer` and `int` as interchangeable.

### How Senior Engineers Think

- Understands that `String` immutability has a memory design reason.
- Knows that `new Integer(42)` costs 16 bytes vs `int` at 4 bytes — and chooses primitives where performance matters.
- Questions ClassLoader behavior when debugging `ClassCastException` in a multi-tier application.
- Profiles memory with JOL before claiming "this design is fine."
- Knows JIT warm-up affects benchmark results and uses JMH.

### How Staff Engineers Think

**Real production trade-offs:**

1. **String Interning Decision:**
   - "Should we intern transaction IDs that repeat frequently across cache keys?"
   - Risk: `intern()` is a global pool — memory never released until class unloads; lock contention under high throughput
   - Better: use dedicated caches with eviction (Guava Cache, Caffeine)

2. **ClassLoader Leak in Microservices:**
   - "Our service has a memory leak on hot-reload."
   - Diagnosis: ClassLoader is held alive by a static ThreadLocal reference in a library. Old classes never unloaded. Metaspace grows unbounded.
   - Fix: Use JVM flags + profiler to identify GC roots holding ClassLoaders.

3. **HashMap Initial Capacity:**
   ```java
   // Anti-pattern in high-allocation path:
   Map<String, Transaction> map = new HashMap<>();  // default capacity 16
   // Adding 1000 entries → 6+ resizing operations, each allocating new array
   
   // Better: pre-size with load factor awareness
   // capacity = expectedSize / loadFactor + 1
   Map<String, Transaction> map = new HashMap<>(1340); // for 1000 entries at 0.75 LF
   ```

4. **Escape Analysis Awareness:**
   ```java
   // Profile before optimizing.
   // JIT's escape analysis may already stack-allocate your "small" objects.
   // Use -XX:+PrintEscapeAnalysis or async-profiler to verify.
   // Premature manual optimization can prevent JIT from making better choices.
   ```

### Memory Cost Considerations

| Component | Approximate Size | Notes |
|---|---|---|
| Object header | 12–16 bytes | JVM + compressed OOPs mode |
| Integer | 16 bytes | 4x an int |
| Long | 24 bytes | 3x a long |
| Double | 24 bytes | 3x a double |
| Empty String | ~40 bytes | Header + char[] header + encoding |
| Empty ArrayList | ~40 bytes | Header + backing array header |
| HashMap.Entry | ~32 bytes | Key ref + value ref + hash + next |

### Performance Implications

- JIT warm-up: plan for 30–60 seconds of ramp traffic before full performance
- Stack allocation via escape analysis: design methods to not leak local objects
- Metaspace: set `-XX:MaxMetaspaceSize` in containers to prevent native OOM
- Object header: for billions of objects, 12 bytes overhead × 10^9 = 12 GB

### Failure Scenarios

1. **StackOverflowError**: Unbounded recursion → stack frames fill thread stack
2. **OutOfMemoryError: Java heap space**: Heap exhausted, GC cannot free enough
3. **OutOfMemoryError: Metaspace**: ClassLoader leak, too many dynamically generated classes
4. **OutOfMemoryError: unable to create native thread**: Too many threads, stack memory exhausted
5. **ClassCastException across ClassLoaders**: Plugin/container misuse

### Common Real-World Bugs

```java
// Bug 1: String == comparison from deserialization
// Deserialized objects don't share pool references
String fromDB = resultSet.getString("status");  // "ACTIVE"
if (fromDB == "ACTIVE") { ... }  // WRONG: always false
if (fromDB.equals("ACTIVE")) { ... }  // CORRECT

// Bug 2: Integer cache boundary
Integer a = 127;
Integer b = 127;
System.out.println(a == b);  // true (cached range -128 to 127)

Integer c = 128;
Integer d = 128;
System.out.println(c == d);  // FALSE (outside cache, different objects)

// Bug 3: HashMap with mutable keys
class MutableKey {
    int value;
    @Override public int hashCode() { return value; }
    @Override public boolean equals(Object o) { ... }
}

MutableKey key = new MutableKey();
key.value = 1;
map.put(key, "data");

key.value = 2;  // Mutating the key! Now hash is different
System.out.println(map.get(key));  // null — lost the entry!
// Rule: HashMap keys must be immutable (String, Integer, records are safe)
```

---

## 1.11 Chapter Summary — Key Takeaways

| Topic | Core Insight |
|---|---|
| Compilation | javac produces bytecode; JIT converts to native after warm-up |
| ClassLoader | Parent delegation prevents class shadowing; ClassLoader identity matters |
| Stack | Per-thread, stores primitives + references; fast, limited size |
| Heap | Shared, generational; Young Gen → Old Gen promotion |
| Metaspace | Off-heap, replaces PermGen; can leak with ClassLoader leaks |
| Object Header | 12-16 bytes overhead per object; matters at scale |
| String Pool | Heap-based since Java 7; `==` vs `.equals()` critical |
| equals/hashCode | Violating contract corrupts HashMaps silently |

---

## 1.12 MCQ Questions

**Q1.** What is the minimum size of an object on a 64-bit JVM with Compressed OOPs enabled?

a) 4 bytes  
b) 8 bytes  
c) 12 bytes  
d) 16 bytes  

**Answer: d) 16 bytes** (12 byte header + padding to 8-byte alignment minimum rounds up to 16)

---

**Q2.** Which statement about String interning is TRUE?

a) `new String("abc").intern()` always creates a new object in the pool  
b) String literals are automatically interned  
c) Interned strings are stored in Metaspace (Java 8+)  
d) `intern()` is thread-unsafe and requires synchronization by the caller  

**Answer: b)** String literals are automatically interned. Java 7+ moved interned strings to the heap (not Metaspace). `intern()` returns existing pool entry if available.

---

**Q3.** A class overrides `equals()` but not `hashCode()`. What happens when used as a `HashMap` key?

a) Compilation error  
b) Runtime exception  
c) `get()` may return `null` for logically equal keys  
d) Works correctly but with performance degradation  

**Answer: c)** Different objects with same logical value will have different hashCodes (from `Object`), landing in different buckets — `get()` returns null.

---

**Q4.** In the ClassLoader delegation model, what happens when `AppClassLoader` receives a `loadClass("java.lang.String")` request?

a) Loads `String` from the application classpath immediately  
b) Throws `SecurityException`  
c) Delegates to parent (Platform), which delegates to Bootstrap, which loads it  
d) Returns null since String is already loaded  

**Answer: c)** Parent delegation: AppClassLoader → PlatformClassLoader → BootstrapClassLoader, which finds `java.lang.String` in the JDK core libraries.

---

**Q5.** What is the primary risk of using `String.intern()` heavily in a high-throughput application?

a) Strings become mutable  
b) intern() is not thread-safe  
c) String pool can grow unbounded, and access contention on the global pool  
d) Interned strings cannot be compared with `equals()`  

**Answer: c)** String pool is global and synchronized internally. Under high throughput, intern() becomes a contention point. The pool also holds strings indefinitely until class unloading.

---

**Q6.** Which JVM memory area stores JIT-compiled native code?

a) Old Generation  
b) Metaspace  
c) Code Cache  
d) Thread Stack  

**Answer: c)** Code Cache holds JIT-compiled native machine code. Its size is bounded by `-XX:ReservedCodeCacheSize` (default ~240MB in Java 11+).

---

**Q7.** What does the JVM Tiered Compilation Tier 4 (C2) primarily aim to do?

a) Reduce startup time  
b) Apply aggressive optimizations including inlining and escape analysis  
c) Verify bytecode safety  
d) Handle class loading  

**Answer: b)** C2 (server compiler) applies aggressive optimizations: method inlining, escape analysis, loop unrolling, intrinsic replacements. It takes longer to compile but produces the fastest code.

---

**Q8.** Which of the following CORRECTLY explains why iterating over `int[]` is faster than `Integer[]` for numeric computation?

a) `int[]` elements are boxed, making comparison faster  
b) `int[]` is stored in the stack, `Integer[]` in the heap  
c) `int[]` is contiguous in memory with no pointer indirection; `Integer[]` requires pointer chasing  
d) `Integer[]` cannot be used with enhanced for-loop  

**Answer: c)** `int[]` stores values contiguously → CPU prefetching and cache-line efficiency. `Integer[]` stores references → each element access is an independent heap pointer dereference.

---

**Q9.** What was the main motivation for replacing PermGen with Metaspace in Java 8?

a) PermGen caused excessive GC pauses  
b) PermGen had a fixed size limit causing frequent `OutOfMemoryError: PermGen space`  
c) PermGen was stored off-heap which caused security vulnerabilities  
d) PermGen could not store class metadata efficiently  

**Answer: b)** PermGen's fixed maximum size (`-XX:MaxPermSize`) was a common source of OOM errors, especially during hot deploys and when applications used heavy use of reflection or CGLIB proxies.

---

**Q10.** Consider: `Integer a = 128; Integer b = 128; System.out.println(a == b);` What is the output?

a) `true`  
b) `false`  
c) Compile error  
d) Depends on JVM implementation  

**Answer: b) false** Integer cache covers -128 to 127. 128 is outside this range, so two distinct Integer objects are created. `==` compares references, not values. Use `.equals()` for value comparison.

---

## 1.13 Coding Exercises

### Exercise 1 — Analyze Object Memory Cost

**Problem**: Without using external tools, estimate the heap memory cost (in bytes) for an array of 1,000,000 `Long` objects vs a `long[]` of the same size. Then implement both and add timing for sequential sum.

```java
public class MemoryAnalysis {
    
    // Long object: header(12) + long(8) + padding(4) = 24 bytes
    // Long[]: array header(16) + 1_000_000 references × 4 bytes (COOP) = 4,000,016 bytes
    //         + 1_000_000 Long objects × 24 bytes = 24,000,000 bytes
    //         Total: ~28 MB
    //
    // long[]: array header(16) + 1_000_000 × 8 bytes = 8,000,016 bytes
    //         Total: ~8 MB (3.5x less)
    
    public static long sumPrimitive(long[] arr) {
        long sum = 0;
        for (long v : arr) sum += v;  // No unboxing needed
        return sum;
    }
    
    public static long sumBoxed(Long[] arr) {
        long sum = 0;
        for (Long v : arr) sum += v;  // Unboxing: Long → long per element
        return sum;
    }
    
    public static void main(String[] args) {
        int size = 1_000_000;
        
        long[] primitive = new long[size];
        Long[] boxed = new Long[size];
        for (int i = 0; i < size; i++) {
            primitive[i] = i;
            boxed[i] = (long) i;  // autoboxing: outside Integer cache for most values
        }
        
        // Warm up JIT
        for (int w = 0; w < 5; w++) {
            sumPrimitive(primitive);
            sumBoxed(boxed);
        }
        
        long start = System.nanoTime();
        long result1 = sumPrimitive(primitive);
        long primitiveTime = System.nanoTime() - start;
        
        start = System.nanoTime();
        long result2 = sumBoxed(boxed);
        long boxedTime = System.nanoTime() - start;
        
        System.out.printf("Primitive: %d ns, Boxed: %d ns, Ratio: %.2fx%n",
            primitiveTime, boxedTime, (double) boxedTime / primitiveTime);
    }
}
```

**Expected observation**: Primitive array 2–5x faster due to cache efficiency and no unboxing.

---

### Exercise 2 — Fix the equals/hashCode Violation

**Problem**: The following `Account` class has a contract violation. Identify it, explain the failure mode, and fix it.

```java
// BROKEN CODE:
public class Account {
    private String accountNumber;
    private BigDecimal balance;
    
    public Account(String accountNumber, BigDecimal balance) {
        this.accountNumber = accountNumber;
        this.balance = balance;
    }
    
    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Account)) return false;
        Account a = (Account) o;
        return accountNumber.equals(a.accountNumber);
    }
    // Missing: hashCode()
}
```

```java
// FIXED CODE:
public final class Account {
    private final String accountNumber;
    private final BigDecimal balance;
    
    public Account(String accountNumber, BigDecimal balance) {
        this.accountNumber = Objects.requireNonNull(accountNumber);
        this.balance = Objects.requireNonNull(balance);
    }
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Account)) return false;
        Account a = (Account) o;
        // Note: account equality based only on accountNumber (business key)
        // NOT balance — two Account objects with same number are the same account
        return accountNumber.equals(a.accountNumber);
    }
    
    @Override
    public int hashCode() {
        // MUST be consistent with equals: only use accountNumber
        return accountNumber.hashCode();
    }
    
    // Getters...
}
```

---

### Exercise 3 — Custom ClassLoader

**Problem**: Implement a `ByteArrayClassLoader` that loads a class from a byte array, and demonstrate that two classes with the same name loaded from different ClassLoaders are not equal.

```java
public class ByteArrayClassLoaderDemo {
    
    static class ByteArrayClassLoader extends ClassLoader {
        private final byte[] classBytes;
        private final String className;
        
        ByteArrayClassLoader(byte[] classBytes, String className, ClassLoader parent) {
            super(parent);
            this.classBytes = classBytes;
            this.className = className;
        }
        
        @Override
        protected Class<?> findClass(String name) throws ClassNotFoundException {
            if (name.equals(className)) {
                return defineClass(name, classBytes, 0, classBytes.length);
            }
            throw new ClassNotFoundException(name);
        }
    }
    
    public static void main(String[] args) throws Exception {
        // Read compiled bytecode of some class
        String className = "com.example.SimpleBean";
        byte[] bytecode = readClassBytes(className); // read .class file bytes
        
        ClassLoader loader1 = new ByteArrayClassLoader(bytecode, className, null);
        ClassLoader loader2 = new ByteArrayClassLoader(bytecode, className, null);
        
        Class<?> class1 = loader1.loadClass(className);
        Class<?> class2 = loader2.loadClass(className);
        
        System.out.println("Same class? " + (class1 == class2)); // false
        System.out.println("Same name? " + class1.getName().equals(class2.getName())); // true
        
        Object obj1 = class1.getDeclaredConstructor().newInstance();
        try {
            class2.cast(obj1); // ClassCastException!
        } catch (ClassCastException e) {
            System.out.println("ClassCastException across ClassLoaders: " + e.getMessage());
        }
    }
    
    private static byte[] readClassBytes(String className) throws IOException {
        String path = className.replace('.', '/') + ".class";
        try (InputStream is = ClassLoader.getSystemResourceAsStream(path)) {
            return is.readAllBytes();
        }
    }
}
```

---

### Exercise 4 — String Algorithm: Minimum Window Substring

**Problem**: Find the minimum window in string `s` that contains all characters of string `t`. Return "" if not possible.

```java
// O(|s| + |t|) time, O(|t|) space
public String minWindow(String s, String t) {
    if (s.isEmpty() || t.isEmpty()) return "";
    
    // Frequency map for required characters
    Map<Character, Integer> need = new HashMap<>();
    for (char c : t.toCharArray()) {
        need.merge(c, 1, Integer::sum);
    }
    
    int required = need.size();  // distinct chars needed
    int formed = 0;              // distinct chars in window with required frequency
    Map<Character, Integer> window = new HashMap<>();
    
    int left = 0, right = 0;
    int minLen = Integer.MAX_VALUE;
    int[] result = {-1, 0, 0}; // [length, left, right]
    
    while (right < s.length()) {
        char c = s.charAt(right);
        window.merge(c, 1, Integer::sum);
        
        if (need.containsKey(c) && window.get(c).intValue() == need.get(c).intValue()) {
            formed++;
        }
        
        // Try to contract window
        while (left <= right && formed == required) {
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                result[0] = minLen;
                result[1] = left;
                result[2] = right;
            }
            
            char leftChar = s.charAt(left);
            window.merge(leftChar, -1, Integer::sum);
            if (need.containsKey(leftChar) && window.get(leftChar) < need.get(leftChar)) {
                formed--;
            }
            left++;
        }
        right++;
    }
    
    return result[0] == -1 ? "" : s.substring(result[1], result[2] + 1);
}
/*
Complexity:
  Time:  O(|s| + |t|) — each char visited at most twice (right and left pointer)
  Space: O(|t|) — window and need maps bounded by unique chars in t
         For fixed charset (ASCII): O(1)

Memory insight:
  Using HashMap: ~32 bytes per entry (key Character obj 16B + value Integer obj 16B)
  For small alphabets, int[128] would be significantly more efficient
  
Production application: Search within large log files for error patterns
*/
```

---

### Exercise 5 — JVM Warm-Up Benchmark

**Problem**: Demonstrate JIT warm-up effect by timing a computation before and after warm-up.

```java
public class JITWarmupDemo {
    
    // Compute sum using somewhat complex logic to prevent dead code elimination
    static volatile long sink; // volatile prevents JIT from eliminating the result
    
    static long compute(int n) {
        long sum = 0;
        for (int i = 1; i <= n; i++) {
            sum += (long)(i * i) % 1000003;  // modulo prevents overflow optimization
        }
        return sum;
    }
    
    public static void main(String[] args) {
        int N = 100_000;
        int iterations = 20;
        
        System.out.println("Iteration | Time (μs) | Phase");
        System.out.println("----------|-----------|------");
        
        for (int i = 0; i < iterations; i++) {
            long start = System.nanoTime();
            sink = compute(N);
            long elapsed = (System.nanoTime() - start) / 1000; // convert to microseconds
            
            String phase;
            if (i < 3) phase = "Interpreted";
            else if (i < 8) phase = "C1 Compiling";
            else phase = "C2 Compiled (steady)";
            
            System.out.printf("    %2d    |   %5d    | %s%n", i + 1, elapsed, phase);
        }
    }
}
/*
Expected output pattern:
Iteration 1-3:  ~500-1000 μs  (interpreted, slow)
Iteration 4-8:  ~200-500 μs   (C1 compiled, faster)
Iteration 9+:   ~50-100 μs    (C2 compiled, fast and stable)

Ratio first:last can be 10x or more on complex code.

Production implication:
- Kubernetes: always use readiness probes + warm-up traffic before routing production load
- Lambda/serverless: JVM cold start penalty is significant (~seconds for large JARs)
- Solution: GraalVM Native Image, Quarkus, Micronaut for serverless Java
*/
```

---

## 1.14 Debugging Scenarios

### Debugging Scenario 1 — The Disappearing Transaction

**Context**: A payment processing service uses `TransactionKey` as a `HashMap` key. After a code change, `map.get(key)` starts returning `null` even for keys that were just inserted.

**Code under investigation:**
```java
public class TransactionKey {
    private String txnId;
    private LocalDate date;
    private BigDecimal amount;  // NEW FIELD added in recent commit
    
    // ... constructor ...
    
    @Override
    public boolean equals(Object o) {
        if (!(o instanceof TransactionKey)) return false;
        TransactionKey other = (TransactionKey) o;
        return txnId.equals(other.txnId) 
            && date.equals(other.date)
            && amount.equals(other.amount);  // Added to equals
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(txnId, date);  // FORGOT to add amount here!
    }
}
```

**Diagnosis Steps:**

```text
Step 1: Identify the contract violation
  - equals() uses: txnId + date + amount
  - hashCode() uses: txnId + date
  - Violation: two keys with same txnId+date but different amount
    → equals() returns false (correct)
    → hashCode() returns same value (wrong! implies they should match)
  
  Wait — that's the wrong direction. The real bug:
  - Two keys with same txnId+date+amount (genuinely equal keys)
    but different amounts in older vs newer objects... no.

Actual bug scenario:
  Key k1 = new TransactionKey("TXN-1", today, new BigDecimal("100.00"));
  map.put(k1, data);
  
  Key k2 = new TransactionKey("TXN-1", today, new BigDecimal("100.0"));
  map.get(k2); // null!
  
  BigDecimal.equals() is scale-sensitive:
  new BigDecimal("100.00").equals(new BigDecimal("100.0")) → FALSE
  100.00 != 100.0 in equals() (different scale)
  But both have same hashCode via Objects.hash() path due to BigDecimal.hashCode()
  
  DOUBLE BUG:
  1. hashCode doesn't include amount
  2. BigDecimal.equals() is scale-sensitive (use .compareTo() == 0 for value equality)
```

**Fix:**
```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof TransactionKey)) return false;
    TransactionKey other = (TransactionKey) o;
    return txnId.equals(other.txnId) 
        && date.equals(other.date)
        && amount.compareTo(other.amount) == 0;  // Scale-insensitive comparison
}

@Override
public int hashCode() {
    // BigDecimal.stripTrailingZeros() normalizes scale for consistent hashing
    return Objects.hash(txnId, date, amount.stripTrailingZeros());
}
```

**Lesson:** BigDecimal equality is a well-known Java trap. `equals()` is scale-sensitive; use `compareTo() == 0` for value equality. Always use `stripTrailingZeros()` before hashing BigDecimal.

---

### Debugging Scenario 2 — Metaspace Memory Leak

**Context**: A batch processing application using Spring dynamically generates proxy classes. Memory usage grows with each batch run. Eventually: `OutOfMemoryError: Metaspace`.

**Symptoms:**
```text
GC logs show: Full GC triggered repeatedly but heap stays low
Memory profiler: Metaspace growing from 64MB to 512MB+ over time
Thread dump: no unusual thread count
```

**Investigation:**

```bash
# JVM flags to diagnose:
-XX:+PrintGCDetails -XX:+PrintGCDateStamps   # GC log
-XX:MaxMetaspaceSize=256m                     # Cap it to fail faster (in dev)
-XX:+TraceClassLoading -XX:+TraceClassUnloading  # See what's being loaded/unloaded

# Result: Many classes named:
# com.example.Service$$EnhancerBySpringCGLIB$$a1b2c3d4
# com.example.Service$$EnhancerBySpringCGLIB$$e5f6a7b8
# ... thousands more ...
# And NONE are being unloaded!
```

**Root cause:**
```java
// Anti-pattern: Creating new Spring ApplicationContext per batch run
// Each context creates new CGLIB proxies → new classes in new ClassLoader
// Old ClassLoader held alive by static ThreadLocal in logging framework

@Scheduled(fixedRate = 60000)
public void processBatch() {
    // BUG: Creating new context every time, never closing old one
    ApplicationContext ctx = new ClassPathXmlApplicationContext("batch-context.xml");
    ctx.getBean(BatchService.class).process();
    // ctx not closed → ClassLoader not eligible for GC → Metaspace grows
}
```

**Fix:**
```java
// Option 1: Reuse the application context (correct approach)
// Inject shared context rather than creating new ones.

// Option 2: Always close the context
@Scheduled(fixedRate = 60000)
public void processBatch() {
    try (ConfigurableApplicationContext ctx = 
             new ClassPathXmlApplicationContext("batch-context.xml")) {
        ctx.getBean(BatchService.class).process();
    } // ctx.close() called → beans destroyed → ClassLoader GC eligible
}

// Option 3: Use weak references in ThreadLocal
// Ensure ThreadLocal.remove() is called after use to prevent ClassLoader retention
```

**Lesson:** ClassLoader leaks are the primary cause of `OutOfMemoryError: Metaspace`. Spring CGLIB, reflection-heavy frameworks, and hot-reload all create classes. Always close `ApplicationContext`, remove `ThreadLocal` entries, and monitor Metaspace in production.

---

## 1.15 Architecture-Level Interview Question

**Question:**

> *"You are building a multi-tenant payment processing platform on the JVM. Each tenant's code is deployed as a plugin JAR at runtime without restarting the server. Describe the ClassLoader architecture you would design. Address isolation, security, hot-reload capability, Metaspace management, and how you would handle ClassCastException between tenant code and platform code."*

**Model Answer (Staff Engineer Level):**

---

### Architecture: Multi-Tenant Plugin ClassLoader Design

```mermaid
flowchart TD
    Bootstrap["Bootstrap ClassLoader (JDK core)"]
    Platform["Platform ClassLoader (Platform core)"]
    PlatformCode["Shared Platform Application ClassLoader
(Shared APIs: PaymentPlugin, TransactionEvent)"]
    
    TenantA["Tenant-A ClassLoader
(Isolated URLClassLoader)
loads: tenant-a.jar"]
    TenantB["Tenant-B ClassLoader
(Isolated URLClassLoader)
loads: tenant-b.jar"]
    TenantC["Tenant-C ClassLoader
(Isolated URLClassLoader)
loads: tenant-c.jar"]
    
    Bootstrap --> Platform
    Platform --> PlatformCode
    PlatformCode --> TenantA
    PlatformCode --> TenantB
    PlatformCode --> TenantC

    style Bootstrap fill:#efebe9,stroke:#4e342e;
    style Platform fill:#eceff1,stroke:#37474f;
    style PlatformCode fill:#e8eaf6,stroke:#283593,stroke-width:2px;
    style TenantA fill:#e0f2f1,stroke:#00695c,stroke-width:2px;
    style TenantB fill:#e0f7fa,stroke:#00838f,stroke-width:2px;
    style TenantC fill:#e1f5fe,stroke:#0277bd,stroke-width:2px;
```

```text
Bootstrap ClassLoader
    └── Platform ClassLoader
            └── Platform ClassLoader (Shared Platform Code)
                    ├── Tenant-A ClassLoader (isolated)
                    │   └── loads: tenant-a.jar (isolated)
                    ├── Tenant-B ClassLoader (isolated)
                    │   └── loads: tenant-b.jar (isolated)
                    └── Tenant-C ClassLoader (isolated)
                        └── loads: tenant-c.jar (isolated)
```

**1. Isolation Strategy:**
- Each tenant gets its own `URLClassLoader` with parent = Platform ClassLoader
- Tenant classes cannot see other tenants' classes (sibling classloaders are opaque to each other)
- Platform interfaces (`PaymentPlugin`, `TransactionEvent`) loaded by Platform ClassLoader — shared across all tenants
- Communication between tenant and platform only through these shared interfaces

**2. ClassCastException Prevention:**
```java
// Platform ClassLoader loads the interface
interface PaymentPlugin {
    void process(TransactionEvent event);
}

// Tenant ClassLoader loads the implementation
// BUT the interface was loaded by Platform ClassLoader → same Class object
class TenantPaymentPlugin implements PaymentPlugin { ... }

// This is safe ↓
PaymentPlugin plugin = (PaymentPlugin) tenantClassLoader.loadClass("TenantPaymentPlugin")
                                                          .getDeclaredConstructor()
                                                          .newInstance();
// Interface Class loaded by parent (Platform) — no ClassCastException
// Only concrete classes are in tenant ClassLoader
```

**3. Hot-Reload Without Server Restart:**
```java
// SPI pattern for hot reload:
class TenantPluginManager {
    private final Map<String, URLClassLoader> loaders = new ConcurrentHashMap<>();
    private final Map<String, PaymentPlugin> plugins = new ConcurrentHashMap<>();
    
    void reload(String tenantId, Path newJar) throws Exception {
        // 1. Create new ClassLoader with new JAR
        URLClassLoader newLoader = new URLClassLoader(
            new URL[]{newJar.toUri().toURL()},
            platformClassLoader  // parent
        );
        
        // 2. Instantiate new plugin
        Class<?> newClass = newLoader.loadClass(pluginClassName(tenantId));
        PaymentPlugin newPlugin = (PaymentPlugin) newClass.getDeclaredConstructor().newInstance();
        
        // 3. Atomic swap (no downtime)
        URLClassLoader oldLoader = loaders.put(tenantId, newLoader);
        plugins.put(tenantId, newPlugin);
        
        // 4. Close old ClassLoader (allows GC of old classes → Metaspace freed)
        if (oldLoader != null) {
            oldLoader.close();  // Java 7+ URLClassLoader is Closeable
        }
    }
}
```

**4. Metaspace Management:**
- Each tenant ClassLoader's classes occupy Metaspace
- On `oldLoader.close()`, JVM marks classes as unloadable
- Next Full GC cycle unloads unreferenced classes → Metaspace reclaimed
- Monitor: `-XX:MaxMetaspaceSize` + Prometheus `jvm_memory_bytes_used{area="nonheap"}`
- Alert threshold: Metaspace > 80% of max → trigger reload health check

**5. Security Boundaries:**
- Use `SecurityManager` (Java < 17) or Java modules to restrict tenant code capabilities
- Tenant ClassLoader should NOT have access to platform internals — only public API interfaces
- Use a restricted classpath for tenant loaders (no platform implementation JARs)
- Sanitize and validate all tenant interactions through platform API boundaries

**6. Failure Scenarios:**
- **Tenant ClassLoader leak**: Held by `ThreadLocal` in tenant code → `ThreadLocal.remove()` enforcement
- **Classloading deadlock**: Two ClassLoaders waiting for each other → use `ClassLoader.registerAsParallelCapable()`
- **OOM during hot-reload**: Old and new classes in Metaspace simultaneously → size Metaspace for 2× peak tenant load

---

This architecture is exactly what OSGi, Java EE/Jakarta EE containers (Tomcat, WildFly), and modern plugin systems (IntelliJ IDEA's plugin system) implement.

---

## Chapter Navigation

| [← Master Index (README)](README.md) | [Part 2: OOP Design at Scale →](Part2_Chapter2_OOP_Design_at_Scale.md) |
|:---:|:---:|
| 📚 **Complete Curriculum Portal** | 🚀 **Next: FinTech Domain Modeling & SOLID** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
