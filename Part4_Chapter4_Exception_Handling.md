# Part 4: Exception Handling & Defensive Systems

> **Chapter 4: Exception Handling — Building Fault-Tolerant APIs**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-Defensive%20Design%20%26%20Fault%20Tolerance-blueviolet?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Exceptions are not just about error messages. They are your API's contract about failure modes. Designing them poorly makes systems fragile; designing them well makes failure recovery systematic."*

---

## Navigation
[← Previous: Part 3 — Collections Internals](Part3_Chapter3_Collections_Internals.md) | [📚 Master Index](README.md) | [Next: Part 5 — Concurrency & Parallelism →](Part5_Chapter5_Concurrency.md)

---

## Table of Contents
- [4.1 The Exception Hierarchy](#41-the-exception-hierarchy)
- [4.2 Checked vs Unchecked — The Real Trade-Off](#42-checked-vs-unchecked--the-real-trade-off)
  - [When Checked Exceptions Make Sense](#when-checked-exceptions-make-sense)
  - [Why Modern Frameworks Use Unchecked](#why-modern-frameworks-use-unchecked)
- [4.3 Exception Design Patterns](#43-exception-design-patterns)
  - [Exception Wrapping — Preserving Original Cause](#exception-wrapping--preserving-original-cause)
  - [Custom Exception Hierarchy for a Payment System](#custom-exception-hierarchy-for-a-payment-system)
  - [Anti-Patterns](#anti-patterns)
- [4.4 try-with-resources — The Correct Pattern](#44-try-with-resources--the-correct-pattern)
  - [Suppressed Exceptions](#suppressed-exceptions)
- [4.5 Designing Fault-Tolerant APIs](#45-designing-fault-tolerant-apis)
  - [The Result Type Pattern (Avoid Exceptions for Expected Failures)](#the-result-type-pattern-avoid-exceptions-for-expected-failures)
  - [Retry Logic with Exponential Backoff](#retry-logic-with-exponential-backoff)
  - [Circuit Breaker Pattern](#circuit-breaker-pattern)
- [4.6 Production Debugging Scenarios](#46-production-debugging-scenarios)
  - [Scenario 1 — StackOverflowError in Recursive XML Parser](#scenario-1--stackoverflowerror-in-recursive-xml-parser)
  - [Scenario 2 — Exception Information Leakage](#scenario-2--exception-information-leakage)
- [4.7 Staff Engineer Perspective](#47-staff-engineer-perspective)
  - [How Mid-Level Engineers Think](#how-mid-level-engineers-think)
  - [How Senior Engineers Think](#how-senior-engineers-think)
  - [How Staff Engineers Think](#how-staff-engineers-think)
- [4.8 MCQ Questions](#48-mcq-questions)
- [4.9 Coding Exercises](#49-coding-exercises)
  - [Exercise 1 — Exception Hierarchy for a Banking System](#exercise-1--exception-hierarchy-for-a-banking-system)
  - [Exercise 2 — Safe Resource Cleanup](#exercise-2--safe-resource-cleanup)
  - [Exercise 3 — Implement a Resilient HTTP Client](#exercise-3--implement-a-resilient-http-client)
- [4.10 Architecture-Level Interview Question](#410-architecture-level-interview-question)
  - [1. Error Classification Taxonomy](#1-error-classification-taxonomy)
  - [2. HTTP API Error Contract](#2-http-api-error-contract)
  - [3. Kafka Error Handling](#3-kafka-error-handling)
  - [4. Distributed Tracing](#4-distributed-tracing)
  - [5. Circuit Breakers at Service Boundaries](#5-circuit-breakers-at-service-boundaries)
- [Chapter Navigation](#chapter-navigation)

---

## 4.1 The Exception Hierarchy

```mermaid
flowchart TD
    Throwable["java.lang.Throwable
(Root of all JVM throwables)"]
    
    Error["java.lang.Error
(JVM-level, fatal: OOM, StackOverflow)
DO NOT CATCH"]
    Exception["java.lang.Exception
(Application-level recoverable)"]
    
    RuntimeException["java.lang.RuntimeException
(Unchecked: Programmer bugs, pre-conditions)"]
    Checked["Checked Exceptions
(Must declare in throws or catch)"]
    
    Throwable --> Error
    Throwable --> Exception
    Exception --> RuntimeException
    Exception --> Checked
    
    RuntimeException --> NPE["NullPointerException"]
    RuntimeException --> IAE["IllegalArgumentException"]
    RuntimeException --> ISE["IllegalStateException"]
    
    Checked --> IO["IOException"]
    Checked --> SQL["SQLException"]
    Checked --> Custom["DomainCheckedException"]

    style Throwable fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    style Error fill:#ffebee,stroke:#b71c1c,stroke-width:2px;
    style Exception fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    style RuntimeException fill:#fff3e0,stroke:#e65100,stroke-width:2px;
```

```text
java.lang.Throwable
    ├── java.lang.Error (JVM-level, don't catch)
    │       ├── OutOfMemoryError
    │       ├── StackOverflowError
    │       ├── AssertionError
    │       └── ThreadDeath
    │
    └── java.lang.Exception
            ├── java.lang.RuntimeException (Unchecked)
            │       ├── NullPointerException
            │       ├── IllegalArgumentException
            │       ├── IllegalStateException
            │       ├── ClassCastException
            │       ├── IndexOutOfBoundsException
            │       └── ArithmeticException
            │
            └── Checked Exceptions (must be declared/caught)
                    ├── java.io.IOException
                    ├── java.sql.SQLException
                    ├── java.lang.InterruptedException
                    └── your custom checked exceptions
```

---

## 4.2 Checked vs Unchecked — The Real Trade-Off

This is one of the most debated topics in Java. Most modern Java code (Spring, Guava, etc.) prefers unchecked exceptions. Here's the honest analysis.

### When Checked Exceptions Make Sense

A checked exception is justified when **ALL** of these are true:
1. The caller can reasonably recover from the failure
2. The failure is not a programming error (that would be unchecked)
3. The failure is not catastrophic/unrecoverable (that would be Error)
4. The exception carries information the caller needs to act on

```java
// Good checked exception: caller CAN recover (retry with backup server)
public interface PaymentGatewayClient {
    PaymentResult charge(PaymentRequest request) throws GatewayUnavailableException;
    // Caller can: retry, use backup gateway, show "try again" to user
}

// Bad checked exception: what exactly should the caller do?
public byte[] readFileBytes(String path) throws IOException {
    // Yes this is the Java standard... but callers often CAN'T handle this meaningfully
    // Modern approach: wrap in unchecked and let fault-tolerance layer handle it
}
```

### Why Modern Frameworks Use Unchecked

```java
// Spring's philosophy: translate checked to unchecked at the infrastructure boundary
// JDBC throws checked SQLException → Spring wraps in DataAccessException (unchecked)
// This separates "what can go wrong" from "how you express it to callers"

// The cascade problem with checked exceptions:
interface Repository<T> {
    T findById(long id) throws SQLException;  // Forces implementation detail into interface!
    // Now every caller must handle SQLException, even if using a non-SQL store
    // Changing to DynamoDB requires changing the interface
}

// Better: checked at infra layer, unchecked at domain layer
interface Repository<T> {
    T findById(long id);  // No declared exception
    // Implementation wraps SQLException in unchecked DataAccessException
}

class PostgresRepository<T> implements Repository<T> {
    @Override
    public T findById(long id) {
        try {
            return jdbc.query("...", id);
        } catch (SQLException e) {
            throw new DataAccessException("Failed to find entity: " + id, e);
            // DataAccessException is unchecked — callers decide whether to handle
        }
    }
}
```

---

## 4.3 Exception Design Patterns

### Exception Wrapping — Preserving Original Cause

```java
// WRONG: Swallowing cause — production debugging nightmare
catch (SQLException e) {
    throw new ServiceException("Database error");  // Original cause LOST
}

// WRONG: Logging and rethrowing — double logging in production
catch (SQLException e) {
    log.error("Error: " + e.getMessage());
    throw new ServiceException("Database error", e);  // logged TWICE: here and at top
}

// CORRECT: Wrap with cause preserved, log ONCE at top boundary
catch (SQLException e) {
    throw new PaymentPersistenceException(
        "Failed to persist payment: " + paymentId,
        e  // cause preserved — full stack trace available at top-level handler
    );
}
// Only ONE place in the application logs the error: the top-level exception handler
```

### Custom Exception Hierarchy for a Payment System

```java
// Base exception for the payment domain
public class PaymentException extends RuntimeException {
    private final String errorCode;
    private final String paymentId;
    
    public PaymentException(String errorCode, String paymentId, String message) {
        super(message);
        this.errorCode = errorCode;
        this.paymentId = paymentId;
    }
    
    public PaymentException(String errorCode, String paymentId, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
        this.paymentId = paymentId;
    }
    
    public String getErrorCode() { return errorCode; }
    public String getPaymentId() { return paymentId; }
}

// Specific exceptions in the hierarchy:
public class InsufficientFundsException extends PaymentException {
    private final BigDecimal available;
    private final BigDecimal requested;
    
    public InsufficientFundsException(String paymentId, BigDecimal available, BigDecimal requested) {
        super("INSUFFICIENT_FUNDS", paymentId,
            String.format("Insufficient funds for payment %s: available=%s, requested=%s",
                paymentId, available, requested));
        this.available = available;
        this.requested = requested;
    }
    // Callers can inspect available/requested to display meaningful message
}

public class DuplicatePaymentException extends PaymentException {
    private final String originalPaymentId;
    
    public DuplicatePaymentException(String newPaymentId, String originalPaymentId) {
        super("DUPLICATE_PAYMENT", newPaymentId,
            "Duplicate payment detected. Original payment: " + originalPaymentId);
        this.originalPaymentId = originalPaymentId;
    }
}

public class PaymentGatewayException extends PaymentException {
    private final boolean retryable;
    
    public PaymentGatewayException(String paymentId, String message, boolean retryable, Throwable cause) {
        super("GATEWAY_ERROR", paymentId, message, cause);
        this.retryable = retryable;
    }
    
    public boolean isRetryable() { return retryable; }
}
```

### Anti-Patterns

> [!CAUTION]
> **Dangerous Anti-Patterns to Ban in Code Review**  
> 1. **Swallowing exceptions**: `catch (Exception e) {}` — silent system corruption.
> 2. **Catching `Throwable` or `Error`**: Prevents JVM from handling `OutOfMemoryError` or `StackOverflowError`.
> 3. **Log and Rethrow**: Logs duplicated at every stack level without adding context.
> 4. **Losing Root Cause**: `throw new CustomException(e.getMessage())` discards the original stack trace!

```java
// ANTI-PATTERN 1: Catching Throwable or Exception too broadly
try {
    processPayment(payment);
} catch (Exception e) {  // catches RuntimeException, Error, everything!
    log.error("Error", e);
    return PaymentResult.failure("UNKNOWN_ERROR");
    // Hides NullPointerException (programming bug) as "unknown error"
    // Hides OutOfMemoryError as "unknown error" — JVM in distress, should propagate!
}

// ANTI-PATTERN 2: Empty catch block
try {
    cache.invalidate(key);
} catch (Exception e) {
    // Intentionally empty — cache is best-effort
    // WRONG: Silent failure; debugging blind; what if this causes data corruption?
}
// Fix: at minimum, log at WARN level with context

// ANTI-PATTERN 3: Exception as flow control
// Checked exception used for "not found" (expected condition, not failure)
try {
    Order order = orderService.getOrder(id);  // throws OrderNotFoundException if missing
    return Response.ok(order).build();
} catch (OrderNotFoundException e) {
    return Response.status(404).build();
}
// Fix: use Optional<Order> for expected "not found"
Optional<Order> order = orderService.findOrder(id);
return order.map(o -> Response.ok(o).build())
            .orElse(Response.status(404).build());
```

---

## 4.4 try-with-resources — The Correct Pattern

```java
// Before Java 7: manual resource cleanup (buggy in face of exceptions)
Connection conn = null;
PreparedStatement ps = null;
try {
    conn = dataSource.getConnection();
    ps = conn.prepareStatement(sql);
    // ...
} finally {
    // BUG: if ps.close() throws, conn.close() never called!
    if (ps != null) try { ps.close(); } catch (SQLException e) { /* ignore */ }
    if (conn != null) try { conn.close(); } catch (SQLException e) { /* ignore */ }
}

// Java 7+: try-with-resources — correct and concise
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    // use resources
    // Both ps and conn.close() called automatically in reverse order
    // Even if body throws, BOTH are closed
    // If close() also throws: suppressed exception mechanism
}

// The AutoCloseable contract:
class TransactionContext implements AutoCloseable {
    private final Connection connection;
    private boolean committed = false;
    
    public TransactionContext(Connection connection) throws SQLException {
        this.connection = connection;
        this.connection.setAutoCommit(false);
    }
    
    public void commit() throws SQLException {
        connection.commit();
        committed = true;
    }
    
    @Override
    public void close() throws SQLException {
        if (!committed) {
            connection.rollback();  // Revert uncommitted changes
        }
        connection.close();
    }
}

// Usage:
try (TransactionContext txn = new TransactionContext(dataSource.getConnection())) {
    performOperations(txn);
    txn.commit();
    // If exception thrown before commit: close() → rollback() automatically
}
```

### Suppressed Exceptions

> [!IMPORTANT]
> **Preserving Secondary Failures in Closables**  
> In `try-with-resources`, if both the `try` block and `close()` throw an exception, the `try` block exception is propagated to the caller, while the `close()` exception is attached as a **suppressed exception** (`Throwable.getSuppressed()`). Hand-rolled `finally` blocks routinely swallow the primary exception!

```java
// What happens when both body AND close() throw?
try (Resource r = new Resource()) {
    throw new RuntimeException("body exception");
    // close() also throws: CloseException
}
// Result: RuntimeException (body) is the primary exception
//         CloseException is SUPPRESSED (attached to primary exception)
// Access suppressed exceptions:
catch (RuntimeException e) {
    for (Throwable suppressed : e.getSuppressed()) {
        log.warn("Suppressed: " + suppressed.getMessage());
    }
}
```

---

## 4.5 Designing Fault-Tolerant APIs

### The Result Type Pattern (Avoid Exceptions for Expected Failures)

```java
// Instead of throwing for expected payment outcomes, return a Result type
public sealed interface PaymentResult permits PaymentResult.Success, PaymentResult.Failure {
    
    record Success(String transactionId, BigDecimal amount, Instant processedAt) 
        implements PaymentResult {}
    
    record Failure(String errorCode, String message, boolean retryable) 
        implements PaymentResult {}
    
    static PaymentResult success(String txnId, BigDecimal amount) {
        return new Success(txnId, amount, Instant.now());
    }
    
    static PaymentResult failure(String code, String msg, boolean retryable) {
        return new Failure(code, msg, retryable);
    }
    
    default boolean isSuccess() { return this instanceof Success; }
}

// Consumer uses pattern matching (Java 16+):
PaymentResult result = paymentService.process(payment);
switch (result) {
    case PaymentResult.Success s -> 
        System.out.println("Processed: " + s.transactionId());
    case PaymentResult.Failure f when f.retryable() -> 
        retryQueue.enqueue(payment);
    case PaymentResult.Failure f -> 
        alertService.notifyDecline(payment, f.errorCode());
}
```

### Retry Logic with Exponential Backoff

```java
public class RetryableOperation {
    
    public static <T> T withRetry(
            Callable<T> operation,
            int maxAttempts,
            Duration initialDelay,
            double backoffMultiplier,
            Predicate<Exception> retryPredicate) throws Exception {
        
        Duration delay = initialDelay;
        Exception lastException = null;
        
        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return operation.call();
            } catch (Exception e) {
                lastException = e;
                
                if (!retryPredicate.test(e)) {
                    throw e;  // Non-retryable: fail immediately
                }
                
                if (attempt < maxAttempts) {
                    try {
                        Thread.sleep(delay.toMillis());
                    } catch (InterruptedException ie) {
                        Thread.currentThread().interrupt();
                        throw new RuntimeException("Interrupted during retry backoff", ie);
                    }
                    // Exponential backoff with jitter
                    long jitter = (long)(Math.random() * delay.toMillis() * 0.1);
                    delay = Duration.ofMillis((long)(delay.toMillis() * backoffMultiplier) + jitter);
                }
                
                System.err.printf("Attempt %d/%d failed: %s. Retrying in %dms%n",
                    attempt, maxAttempts, e.getMessage(), delay.toMillis());
            }
        }
        
        throw new MaxRetriesExceededException("Failed after " + maxAttempts + " attempts", lastException);
    }
}

// Usage:
PaymentResult result = RetryableOperation.withRetry(
    () -> gatewayClient.charge(request),
    3,                                                 // max 3 attempts
    Duration.ofMillis(100),                            // initial delay: 100ms
    2.0,                                               // double each time: 100 → 200 → 400
    e -> e instanceof PaymentGatewayException pe && pe.isRetryable()
);
```

### Circuit Breaker Pattern

```mermaid
stateDiagram-v2
    [*] --> CLOSED : Normal Operations
    CLOSED --> OPEN : Failure rate exceeds threshold (e.g. 50% over 10s)
    OPEN --> HALF_OPEN : Reset timeout expires (e.g. 30s probe window)
    HALF_OPEN --> CLOSED : Probe requests succeed (Health restored)
    HALF_OPEN --> OPEN : Probe request fails (Downstream still degraded)
```


```java
public class CircuitBreaker {
    
    public enum State { CLOSED, OPEN, HALF_OPEN }
    
    private volatile State state = State.CLOSED;
    private final AtomicInteger failureCount = new AtomicInteger(0);
    private volatile long lastFailureTime = 0;
    
    private final int failureThreshold;
    private final Duration timeout;
    
    public CircuitBreaker(int failureThreshold, Duration timeout) {
        this.failureThreshold = failureThreshold;
        this.timeout = timeout;
    }
    
    public <T> T execute(Callable<T> operation) throws Exception {
        if (state == State.OPEN) {
            if (System.currentTimeMillis() - lastFailureTime > timeout.toMillis()) {
                state = State.HALF_OPEN;  // Allow one probe request through
            } else {
                throw new CircuitBreakerOpenException("Circuit is OPEN — failing fast");
            }
        }
        
        try {
            T result = operation.call();
            onSuccess();
            return result;
        } catch (Exception e) {
            onFailure();
            throw e;
        }
    }
    
    private synchronized void onSuccess() {
        failureCount.set(0);
        state = State.CLOSED;
    }
    
    private synchronized void onFailure() {
        lastFailureTime = System.currentTimeMillis();
        if (failureCount.incrementAndGet() >= failureThreshold) {
            state = State.OPEN;
        }
    }
    
    public State getState() { return state; }
}
```

---

## 4.6 Production Debugging Scenarios

### Scenario 1 — StackOverflowError in Recursive XML Parser

```java
// Root cause: unbounded recursion on deeply nested XML
public XmlNode parse(Element element) {
    XmlNode node = new XmlNode(element.getTagName());
    for (Element child : getChildElements(element)) {
        node.addChild(parse(child));  // Recursive — no depth limit!
    }
    return node;
}
// With 8000+ nested elements: StackOverflowError
// Default thread stack: 512KB, each frame ~100-200 bytes → ~2500-5000 max depth

// Fix 1: Iterative parsing with explicit stack
public XmlNode parseIterative(Element root) {
    Deque<Pair<Element, XmlNode>> stack = new ArrayDeque<>();
    XmlNode rootNode = new XmlNode(root.getTagName());
    stack.push(Pair.of(root, rootNode));
    
    while (!stack.isEmpty()) {
        Pair<Element, XmlNode> current = stack.pop();
        for (Element child : getChildElements(current.first())) {
            XmlNode childNode = new XmlNode(child.getTagName());
            current.second().addChild(childNode);
            stack.push(Pair.of(child, childNode));
        }
    }
    return rootNode;
}

// Fix 2: Add depth guard
public XmlNode parse(Element element, int depth) {
    if (depth > 100) throw new XmlParseException("XML nesting depth exceeds 100");
    XmlNode node = new XmlNode(element.getTagName());
    for (Element child : getChildElements(element)) {
        node.addChild(parse(child, depth + 1));
    }
    return node;
}
```

---

### Scenario 2 — Exception Information Leakage

```java
// Security bug: stack trace leaked to API response
@RestController
class PaymentController {
    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleError(Exception e) {
        // DANGEROUS: returns full stack trace to client
        return ResponseEntity.status(500).body(e.toString());
        // Exposes: class names, method names, line numbers, internal URLs, SQL queries
    }
}

// Correct: sanitize before returning
@RestController
class PaymentController {
    private static final Logger log = LoggerFactory.getLogger(PaymentController.class);
    
    @ExceptionHandler(PaymentException.class)
    public ResponseEntity<ErrorResponse> handlePaymentError(PaymentException e, HttpServletRequest req) {
        String traceId = UUID.randomUUID().toString();
        // Log internally with full detail
        log.error("[traceId={}] Payment error for payment={}: {}", 
            traceId, e.getPaymentId(), e.getMessage(), e);
        
        // Return sanitized response to client
        return ResponseEntity.status(determineHttpStatus(e))
            .body(new ErrorResponse(e.getErrorCode(), e.getMessage(), traceId));
        // Client gets: error code, user-safe message, trace ID (for support tickets)
        // Client does NOT get: stack traces, SQL details, internal class names
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericError(Exception e, HttpServletRequest req) {
        String traceId = UUID.randomUUID().toString();
        log.error("[traceId={}] Unexpected error on {}: {}", traceId, req.getPathInfo(), e);
        
        // Generic message — no internal detail exposed
        return ResponseEntity.status(500)
            .body(new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred", traceId));
    }
}
```

---

## 4.7 Staff Engineer Perspective

### How Mid-Level Engineers Think

- Uses try/catch around everything "to be safe"
- Logs exceptions at every catch block
- Throws `new Exception("something went wrong")` with no additional context
- Uses checked exceptions for everything "to force callers to handle it"
- Treats `NullPointerException` as "that's just Java"

### How Senior Engineers Think

- Chooses between checked and unchecked intentionally
- Designs exception hierarchies aligned with business domains
- Wraps infrastructure exceptions (SQL, IO) at the repository boundary
- Uses `Optional<T>` for expected "not found" cases
- Logs once at the boundary, not at every layer

### How Staff Engineers Think

**Exception design is API design.** When you throw `PaymentGatewayException(retryable=true)`, you're making a promise to callers: "You can retry this safely." When you throw `DuplicatePaymentException`, you're saying: "Don't retry — this is idempotent protection."

**Error codes over messages.** Error messages change (localization, rebranding). Error codes are stable. Design error codes that clients can switch on. Message is for humans; code is for code.

**Root cause preservation is SRE's best friend.** When you `throw new ServiceException("error")` without the `cause`, you've just deleted the stack trace that would have solved the incident in 5 minutes instead of 5 hours.

**Exception handling as observability.** Every exception that reaches the boundary should emit a metric:
```java
meterRegistry.counter("payment.exceptions",
    "type", e.getClass().getSimpleName(),
    "errorCode", e.getErrorCode(),
    "retryable", String.valueOf(e.isRetryable()))
    .increment();
```

---

## 4.8 MCQ Questions

**Q1.** Which exception type should represent "the caller provided a null argument where it's not allowed"?

a) `NullPointerException`  
b) `IllegalArgumentException`  
c) `IllegalStateException`  
d) Checked exception  

**Answer: b) IllegalArgumentException** — `NullPointerException` is typically thrown by the JVM on null dereference. For explicit null validation with a meaningful message, `IllegalArgumentException` (or `Objects.requireNonNull()` which throws NPE with message in Java 9+) is conventional.

---

**Q2.** What is "exception swallowing" and why is it dangerous?

a) Catching an exception and doing nothing with it  
b) Catching an exception and rethrowing it  
c) Catching a broad exception type  
d) Using checked exceptions for flow control  

**Answer: a)** — Swallowing exceptions (empty catch blocks) hides failures silently. The system continues in an undefined state. Production failures become invisible.

---

**Q3.** `InterruptedException` should be handled by:

a) Logging and ignoring it  
b) Converting it to RuntimeException without restoring interrupt status  
c) Catching it, restoring the interrupt flag, and propagating if needed  
d) Rethrowing as a checked exception  

**Answer: c)** — When `InterruptedException` is caught, the interrupt status is cleared. If you can't propagate the checked exception, restore it: `Thread.currentThread().interrupt()`. Ignoring it can cause threads in thread pools to become unresponsive to shutdown signals.

---

**Q4.** Which statement about `try-with-resources` is TRUE?

a) Resources are closed in the order they were declared  
b) Resources are closed in REVERSE order of declaration  
c) Only the first resource's close() exception is preserved  
d) `close()` is only called if no exception occurred in the body  

**Answer: b)** — Resources are closed in reverse order: last-declared resource is closed first. This mirrors the stack-unwinding order (last opened, first closed).

---

**Q5.** What is the difference between `Error` and `Exception`?

a) `Error` is for programming bugs; `Exception` is for system failures  
b) `Error` indicates JVM-level problems that should generally not be caught; `Exception` is for application-level failures  
c) `Error` is always unchecked; `Exception` is always checked  
d) `Error` can be recovered from; `Exception` cannot  

**Answer: b)** — `Error` (like `OutOfMemoryError`, `StackOverflowError`) indicates JVM/system failures that are generally unrecoverable. Catching `Error` is almost always wrong (except for logging/cleanup before shutdown).

---

**Q6.** Which pattern is BEST for a method that might not find a requested entity?

a) Return `null`  
b) Throw `EntityNotFoundException` (checked)  
c) Throw `EntityNotFoundException` (unchecked)  
d) Return `Optional<T>`  

**Answer: d) Optional<T>** — "Not found" is an expected condition, not an error. Returning `Optional<T>` forces callers to handle the empty case explicitly without exception overhead.

---

**Q7.** In a layered architecture (Controller → Service → Repository), where should a `SQLException` from the Repository be converted to a domain exception?

a) In the Controller  
b) In the Service  
c) In the Repository itself  
d) At the JVM boundary  

**Answer: c) In the Repository** — The Repository layer owns the data access concern. It should translate infrastructure exceptions (SQL, network) into domain exceptions before exposing them to the Service layer, which should not know about SQL.

---

**Q8.** What does `Throwable.getSuppressed()` return?

a) The exception that caused this one  
b) Exceptions suppressed during `try-with-resources` close() operations  
c) Exceptions logged but not thrown  
d) Child exceptions in a multi-cause scenario  

**Answer: b)** — When a `try-with-resources` block's body throws, and then `close()` also throws, the close exception is attached as a suppressed exception to the body exception. `getSuppressed()` returns these.

---

**Q9.** What's wrong with `catch (Exception e) { return null; }`?

a) Nothing — returning null is valid Java  
b) It swallows all failures including programming errors (NPE) and system errors, making bugs invisible  
c) `Exception` is abstract and cannot be caught  
d) `null` return causes `NullPointerException` in callers  

**Answer: b)** — Catching `Exception` too broadly hides `NullPointerException` (programming bug), `OutOfMemoryError` (JVM problem), and `ClassCastException`. The caller gets null with no idea why.

---

**Q10.** The Circuit Breaker pattern's HALF_OPEN state is designed to:

a) Allow unlimited requests when reopening  
b) Permanently disable the circuit after too many failures  
c) Allow a probe request to test if the downstream service has recovered  
d) Reject all requests silently  

**Answer: c)** — After the timeout period, HALF_OPEN allows one probe request. If it succeeds, the circuit closes (normal operation). If it fails, the circuit reopens and the timeout resets.

---

## 4.9 Coding Exercises

### Exercise 1 — Exception Hierarchy for a Banking System

```java
// Design a proper exception hierarchy for a banking API
public abstract class BankingException extends RuntimeException {
    private final String errorCode;
    
    protected BankingException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
    
    protected BankingException(String errorCode, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
    }
    
    public String getErrorCode() { return errorCode; }
}

public class AccountNotFoundException extends BankingException {
    public AccountNotFoundException(String accountId) {
        super("ACCOUNT_NOT_FOUND", "Account not found: " + accountId);
    }
}

public class InsufficientFundsException extends BankingException {
    public InsufficientFundsException(String accountId, BigDecimal balance, BigDecimal amount) {
        super("INSUFFICIENT_FUNDS",
            String.format("Account %s balance %s insufficient for amount %s", accountId, balance, amount));
    }
}

public class AccountFrozenException extends BankingException {
    public AccountFrozenException(String accountId, String reason) {
        super("ACCOUNT_FROZEN", String.format("Account %s is frozen: %s", accountId, reason));
    }
}

public class TransactionLimitExceededException extends BankingException {
    public TransactionLimitExceededException(BigDecimal limit, BigDecimal attempted) {
        super("LIMIT_EXCEEDED",
            String.format("Transaction amount %s exceeds limit %s", attempted, limit));
    }
}
```

### Exercise 2 — Safe Resource Cleanup

```java
// Implement a database batch operation with proper resource cleanup
public class BatchPaymentProcessor {
    
    public BatchResult processBatch(List<Payment> payments, DataSource dataSource) {
        int processed = 0, failed = 0;
        
        try (Connection conn = dataSource.getConnection()) {
            conn.setAutoCommit(false);
            
            try (PreparedStatement ps = conn.prepareStatement(
                    "INSERT INTO payments(id, amount, status) VALUES (?, ?, ?)")) {
                
                for (Payment payment : payments) {
                    try {
                        ps.setString(1, payment.getId());
                        ps.setBigDecimal(2, payment.getAmount());
                        ps.setString(3, "PROCESSED");
                        ps.addBatch();
                        processed++;
                    } catch (SQLException e) {
                        failed++;
                        // Log individual failure but continue batch
                        System.err.println("Failed to add payment " + payment.getId() + ": " + e.getMessage());
                    }
                }
                
                ps.executeBatch();
                conn.commit();
                
            } catch (SQLException e) {
                conn.rollback();  // Rollback all changes on batch failure
                throw new PaymentPersistenceException("Batch processing failed", e);
            }
            
        } catch (SQLException e) {
            throw new PaymentPersistenceException("Database connection failed", e);
        }
        
        return new BatchResult(processed, failed);
    }
}
```

### Exercise 3 — Implement a Resilient HTTP Client

```java
public class ResilientPaymentGateway {
    private final HttpClient httpClient;
    private final CircuitBreaker circuitBreaker;
    private final int maxRetries = 3;
    
    public PaymentResult processPayment(PaymentRequest request) {
        try {
            return circuitBreaker.execute(() -> callWithRetry(request));
        } catch (CircuitBreakerOpenException e) {
            // Circuit is open: fail fast, don't attempt call
            return PaymentResult.failure("GATEWAY_UNAVAILABLE", 
                "Payment gateway temporarily unavailable", true);
        } catch (MaxRetriesExceededException e) {
            return PaymentResult.failure("GATEWAY_TIMEOUT", 
                "Gateway did not respond after " + maxRetries + " attempts", true);
        } catch (Exception e) {
            throw new PaymentGatewayException(request.getPaymentId(), 
                "Unexpected gateway error", false, e);
        }
    }
    
    private PaymentResult callWithRetry(PaymentRequest request) throws Exception {
        return RetryableOperation.withRetry(
            () -> executeHttpCall(request),
            maxRetries,
            Duration.ofMillis(200),
            2.0,
            e -> isRetryableHttpError(e)
        );
    }
    
    private boolean isRetryableHttpError(Exception e) {
        if (e instanceof HttpTimeoutException) return true;
        if (e instanceof ConnectException) return true;
        if (e instanceof HttpResponseException hre) {
            // Retry on 503 (service unavailable) and 429 (rate limited)
            return hre.getStatusCode() == 503 || hre.getStatusCode() == 429;
        }
        return false;
    }
}
```

---

## 4.10 Architecture-Level Interview Question

**Question:**

> *"In a microservices payment system, how would you design consistent error handling and propagation across service boundaries? Consider HTTP APIs, Kafka event streams, and async callbacks. How do you ensure errors are observable, actionable, and don't cause cascading failures?"*

**Model Answer:**

### 1. Error Classification Taxonomy

```text
TRANSIENT:  Retry safe (network hiccup, rate limit, lock contention)
IDEMPOTENT: Retry safe (duplicate key, duplicate transaction)
PERMANENT:  Don't retry (invalid input, insufficient funds, account frozen)
FATAL:      Alert immediately (database corruption, security violation)
```

### 2. HTTP API Error Contract

```json
{
  "errorCode": "INSUFFICIENT_FUNDS",
  "message": "Insufficient funds for transaction",
  "traceId": "a1b2c3d4-...",
  "timestamp": "2026-03-01T10:30:00Z",
  "retryable": false,
  "details": {
    "accountId": "ACC-001",
    "availableBalance": "100.00",
    "requestedAmount": "500.00"
  }
}
```

HTTP status codes: 400 BAD_REQUEST (permanent), 422 UNPROCESSABLE (business), 429 TOO_MANY_REQUESTS (rate limit, retryable), 503 SERVICE_UNAVAILABLE (transient, retryable).

### 3. Kafka Error Handling

```mermaid
flowchart LR
    Event["payment.process Topic
(Incoming Event)"] --> Processor["Payment Processor Worker"]
    Processor --> Route{"Processing Result"}
    
    Route -->|"Success"| Output["payment.completed Topic"]
    Route -->|"Transient Failure"| RetryQueue["payment.retry Topic
(Exponential Backoff Delay)"]
    RetryQueue -.->|"Retry Attempts <= 3"| Processor
    Route -->|"Non-Retryable / Max Retries Exceeded"| DLQ["payment.dlq Topic
(Dead Letter Queue + Alert)"]
    
    style Processor fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style RetryQueue fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    style DLQ fill:#ffebee,stroke:#c62828,stroke-width:2px;
```


Dead-letter queues for permanent failures; retry topics with exponential backoff for transient:

```text
payment.process → [Processor] → 
  Success: payment.completed topic
  Transient failure: payment.process.retry-1 (delay 30s)
                     payment.process.retry-2 (delay 2m)
                     payment.process.retry-3 (delay 10m)
  Permanent failure: payment.process.dlq (alert + human review)
```

### 4. Distributed Tracing

Every cross-service call carries `X-Trace-Id` header. All errors logged with trace ID. Correlate exceptions across services in Jaeger/Datadog using trace ID as search key.

### 5. Circuit Breakers at Service Boundaries

```text
PaymentService → [CB: OPEN if >5 failures in 10s] → GatewayService
                 Timeout: 500ms
                 Half-open: try every 30s
                 Fallback: return cached result or fail-fast with 503
```

This prevents one downstream failure from cascading into full system outage.

---

## Chapter Navigation

| [← Part 3: Collections Internals](Part3_Chapter3_Collections_Internals.md) | [Master Index (README)](README.md) | [Part 5: Concurrency & Parallelism →](Part5_Chapter5_Concurrency.md) |
|:---:|:---:|:---:|
| ⚡ **Nanosecond Collections** | 📚 **Curriculum Portal** | 🧵 **Threads, Locks & JMM** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
