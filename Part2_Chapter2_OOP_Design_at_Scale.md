# Part 2: Object-Oriented Design at Scale

> **Chapter 2: OOP Principles, SOLID, and FinTech-Grade Design**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-OOP%20Architecture%20%26%20SOLID-green?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Any developer can write a class. A Staff Engineer designs objects that survive production — concurrent, immutable, and failure-aware."*

---

## Navigation
[← Previous: Part 1 — JVM Foundations](Part1_Chapter1_JVM_Foundations.md) | [📚 Master Index](README.md) | [Next: Part 3 — Collections Internals →](Part3_Chapter3_Collections_Internals.md)

---

## Table of Contents
- [2.1 OOP Principles — Beyond the Textbook](#21-oop-principles--beyond-the-textbook)
  - [Encapsulation — The Real Goal](#encapsulation--the-real-goal)
  - [Polymorphism — Interface vs Implementation Polymorphism](#polymorphism--interface-vs-implementation-polymorphism)
  - [Inheritance — When It Helps and When It Destroys](#inheritance--when-it-helps-and-when-it-destroys)
- [2.2 SOLID Principles — Production Depth](#22-solid-principles--production-depth)
  - [S — Single Responsibility Principle](#s--single-responsibility-principle)
  - [O — Open/Closed Principle](#o--openclosed-principle)
  - [L — Liskov Substitution Principle](#l--liskov-substitution-principle)
  - [I — Interface Segregation Principle](#i--interface-segregation-principle)
  - [D — Dependency Inversion Principle](#d--dependency-inversion-principle)
- [2.3 Composition vs Inheritance — The Production Decision](#23-composition-vs-inheritance--the-production-decision)
  - [The Problem with Inheritance](#the-problem-with-inheritance)
  - [Composition Solves It](#composition-solves-it)
  - [When Inheritance IS Appropriate](#when-inheritance-is-appropriate)
- [2.4 Immutable Object Design](#24-immutable-object-design)
  - [Rules for Immutable Classes (Josh Bloch's Criteria)](#rules-for-immutable-classes-josh-blochs-criteria)
  - [Defensive Copying — When Classes Contain Mutable Fields](#defensive-copying--when-classes-contain-mutable-fields)
  - [Immutability with Collections](#immutability-with-collections)
- [2.5 Builder Pattern — When and Why](#25-builder-pattern--when-and-why)
- [2.6 FinTech Transaction Modeling — Real Production Design](#26-fintech-transaction-modeling--real-production-design)
  - [Domain Model](#domain-model)
  - [Core Value Objects](#core-value-objects)
  - [Thread-Safe Object Design](#thread-safe-object-design)
- [2.7 DSA Integration — Custom Data Structures](#27-dsa-integration--custom-data-structures)
  - [Implementing a Type-Safe Pair](#implementing-a-type-safe-pair)
  - [LLD Design Problem: Order Management System](#lld-design-problem-order-management-system)
- [2.8 Staff Engineer Perspective](#28-staff-engineer-perspective)
  - [How Mid-Level Engineers Think](#how-mid-level-engineers-think)
  - [How Senior Engineers Think](#how-senior-engineers-think)
  - [How Staff Engineers Think](#how-staff-engineers-think)
  - [Common Real-World Bugs](#common-real-world-bugs)
- [2.9 MCQ Questions](#29-mcq-questions)
- [2.10 Coding Exercises](#210-coding-exercises)
  - [Exercise 1 — Apply SOLID to a Violation](#exercise-1--apply-solid-to-a-violation)
  - [Exercise 2 — Immutable FinTech Domain Object](#exercise-2--immutable-fintech-domain-object)
  - [Exercise 3 — State Machine Design](#exercise-3--state-machine-design)
  - [Exercise 4 — Breaking LSP Detection](#exercise-4--breaking-lsp-detection)
  - [Exercise 5 — Saga Pattern Implementation](#exercise-5--saga-pattern-implementation)
- [2.11 Debugging Scenarios](#211-debugging-scenarios)
  - [Debugging Scenario 1 — Silent Data Loss from Mutable Key](#debugging-scenario-1--silent-data-loss-from-mutable-key)
  - [Debugging Scenario 2 — Builder Thread Safety](#debugging-scenario-2--builder-thread-safety)
- [2.12 Architecture-Level Interview Question](#212-architecture-level-interview-question)
  - [1. Core Value Objects (Immutable Foundation)](#1-core-value-objects-immutable-foundation)
  - [2. Position Entity](#2-position-entity)
  - [3. Concurrent Data Structure Choice](#3-concurrent-data-structure-choice)
  - [4. P&L Calculation Design](#4-pl-calculation-design)
  - [5. Market Data Feed Integration](#5-market-data-feed-integration)
  - [6. Trade-offs Summary](#6-trade-offs-summary)
- [Chapter Navigation](#chapter-navigation)

---

## 2.1 OOP Principles — Beyond the Textbook

Every Java developer knows the four pillars. What separates staff engineers is understanding the *failure modes* of each pillar and knowing when to break the rules.

### Encapsulation — The Real Goal

Encapsulation is not just "make fields private." It is about controlling the **invariants** of an object — the conditions that must always be true.

```java
// WEAK encapsulation: fields private but invariants not protected
public class BankAccount {
    private double balance;
    
    public void setBalance(double balance) {
        this.balance = balance; // WRONG: allows negative balance, NaN, Infinity
    }
    
    public double getBalance() { return balance; }
}

// STRONG encapsulation: invariants enforced at every mutation point
public final class BankAccount {
    private final String accountId;
    private BigDecimal balance;
    private static final BigDecimal ZERO = BigDecimal.ZERO;
    
    public BankAccount(String accountId, BigDecimal initialBalance) {
        this.accountId = Objects.requireNonNull(accountId, "accountId required");
        if (initialBalance == null || initialBalance.compareTo(ZERO) < 0) {
            throw new IllegalArgumentException("Initial balance cannot be null or negative");
        }
        this.balance = initialBalance;
    }
    
    // domain operation (not a setter)
    public void credit(BigDecimal amount) {
        validateAmount(amount, "credit");
        this.balance = this.balance.add(amount);
    }
    
    public void debit(BigDecimal amount) {
        validateAmount(amount, "debit");
        if (amount.compareTo(this.balance) > 0) {
            throw new InsufficientFundsException(accountId, amount, this.balance);
        }
        this.balance = this.balance.subtract(amount);
    }
    
    private void validateAmount(BigDecimal amount, String operation) {
        if (amount == null || amount.compareTo(ZERO) <= 0) {
            throw new IllegalArgumentException(operation + " amount must be positive, got: " + amount);
        }
    }
    
    public BigDecimal getBalance() { return balance; }  // BigDecimal is immutable — safe to return
    public String getAccountId() { return accountId; }
}
```

**Staff insight**: Encapsulation enables you to change internal representation without breaking callers. If `balance` were `double`, switching to `BigDecimal` for precision would require changing every caller. Encapsulation hid the representation.

### Polymorphism — Interface vs Implementation Polymorphism

```java
// Interface polymorphism (preferred in production systems):
interface PaymentProcessor {
    PaymentResult process(Payment payment);
    boolean supports(PaymentMethod method);
}

class StripeProcessor implements PaymentProcessor { ... }
class PayPalProcessor implements PaymentProcessor { ... }
class BraintreeProcessor implements PaymentProcessor { ... }

// Runtime dispatch — add new processors without changing client code
class PaymentRouter {
    private final List<PaymentProcessor> processors;
    
    public PaymentResult route(Payment payment) {
        return processors.stream()
            .filter(p -> p.supports(payment.getMethod()))
            .findFirst()
            .orElseThrow(() -> new UnsupportedPaymentMethodException(payment.getMethod()))
            .process(payment);
    }
}
// Adding a 4th processor = 0 changes to existing code (Open/Closed Principle)
```

### Inheritance — When It Helps and When It Destroys

```java
// Fragile base class problem — a real production pitfall:
class BaseCache {
    protected int missCount = 0;
    protected int hitCount = 0;
    
    public Object get(String key) {
        Object value = lookup(key);
        if (value == null) {
            missCount++;  // Subclass now depends on this being called
        } else {
            hitCount++;
        }
        return value;
    }
    
    protected Object lookup(String key) { /* ... */ return null; }
}

class InstrumentedCache extends BaseCache {
    @Override
    public Object get(String key) {
        Object value = super.get(key);
        logMetric("cache.get", key, value != null);
        return value;
    }
    
    @Override
    protected Object lookup(String key) {
        // If base class changes get() internals to not call lookup(),
        // or calls it twice, this whole subclass breaks silently
        return super.lookup(key);
    }
}
// Solution: favor composition — BaseCache should be a collaborator, not a parent
```

---

## 2.2 SOLID Principles — Production Depth

```mermaid
flowchart TD
    subgraph SOLID["SOLID Principles for Scalable Systems"]
        S["<b>S</b>RP: Single Responsibility<br/>One reason to change; cohesive boundaries"]
        O["<b>O</b>CP: Open / Closed<br/>Open for extension via polymorphism, closed for modification"]
        L["<b>L</b>SP: Liskov Substitution<br/>Subtypes must honor base contracts without breaking callers"]
        I["<b>I</b>SP: Interface Segregation<br/>Lean, client-specific interfaces over fat god-interfaces"]
        D["<b>D</b>IP: Dependency Inversion<br/>High-level policy depends on abstractions, not concretions"]
    end
    S --> O --> L --> I --> D
    style SOLID fill:#f1f8e9,stroke:#558b2f,stroke-width:2px;
    style S fill:#e8f5e9,stroke:#2e7d32;
    style O fill:#e0f2f1,stroke:#00695c;
    style L fill:#e0f7fa,stroke:#00838f;
    style I fill:#e1f5fe,stroke:#0277bd;
    style D fill:#ede7f6,stroke:#4527a0;
```


### S — Single Responsibility Principle

**A class should have one reason to change.**

```java
// VIOLATION: One class does 4 things
public class OrderService {
    public void processOrder(Order order) {
        // 1. Validate
        if (order.getItems().isEmpty()) throw new IllegalArgumentException("Empty order");
        
        // 2. Persist to DB
        Connection conn = DriverManager.getConnection("...");
        PreparedStatement ps = conn.prepareStatement("INSERT INTO orders ...");
        // ...
        
        // 3. Send email
        MimeMessage msg = new MimeMessage(session);
        // setup email...
        Transport.send(msg);
        
        // 4. Publish event
        kafkaProducer.send(new ProducerRecord<>("orders", order.getId(), order));
    }
}

// Reasons to change: DB schema change, email template change, Kafka topic change, validation rules change
// Each is a separate concern → SRP violation

// CORRECT: Decompose by reason to change
public class OrderProcessor {
    private final OrderValidator validator;
    private final OrderRepository repository;
    private final OrderNotificationService notifier;
    private final OrderEventPublisher publisher;
    
    public OrderResult process(Order order) {
        validator.validate(order);                    // throws if invalid
        Order saved = repository.save(order);         // persists
        notifier.notifyOrderPlaced(saved);            // async email
        publisher.publishOrderPlaced(saved);          // Kafka event
        return OrderResult.success(saved.getId());
    }
}
// Each dependency has exactly one reason to change
// Unit testing is now simple — mock each dependency independently
```

### O — Open/Closed Principle

**Open for extension, closed for modification.**

```java
// VIOLATION: Adding a new discount type requires modifying this class
public class DiscountCalculator {
    public BigDecimal calculate(Order order, String discountType) {
        switch (discountType) {
            case "PERCENTAGE": return order.getTotal().multiply(new BigDecimal("0.10"));
            case "FLAT":       return new BigDecimal("50.00");
            case "BUY_2_GET_1": // ... complex logic
            // Adding "LOYALTY_POINTS" requires modifying this method
            default: return BigDecimal.ZERO;
        }
    }
}

// CORRECT: Strategy pattern — each discount type is a separate class
@FunctionalInterface
public interface DiscountStrategy {
    BigDecimal calculate(Order order);
}

public class PercentageDiscount implements DiscountStrategy {
    private final BigDecimal rate;
    public PercentageDiscount(BigDecimal rate) { this.rate = rate; }
    
    @Override
    public BigDecimal calculate(Order order) {
        return order.getTotal().multiply(rate);
    }
}

public class FlatDiscount implements DiscountStrategy {
    private final BigDecimal amount;
    
    @Override
    public BigDecimal calculate(Order order) {
        return amount.min(order.getTotal()); // can't discount more than total
    }
}

// New discount type = new class, zero modification to existing code
public class LoyaltyPointsDiscount implements DiscountStrategy {
    @Override
    public BigDecimal calculate(Order order) {
        long points = order.getCustomer().getLoyaltyPoints();
        return BigDecimal.valueOf(points).multiply(new BigDecimal("0.01"));
    }
}
```

### L — Liskov Substitution Principle

**Subtypes must be substitutable for their base types without altering correctness.**

This is the deepest and most commonly violated principle.

```java
// LSP VIOLATION — the classic Rectangle/Square problem in production context:
class Rectangle {
    protected int width, height;
    
    public void setWidth(int w)  { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int area() { return width * height; }
}

class Square extends Rectangle {
    @Override
    public void setWidth(int w) {
        this.width = w;
        this.height = w;  // Square constraint: width == height
    }
    
    @Override
    public void setHeight(int h) {
        this.width = h;
        this.height = h;
    }
}

// Client code relying on Rectangle behavior fails with Square:
void testArea(Rectangle r) {
    r.setWidth(5);
    r.setHeight(10);
    assert r.area() == 50; // FAILS for Square: area = 100 (10×10)
}

// Fix: Remove inheritance. Use separate interface.
interface Shape { int area(); }
record Rectangle(int width, int height) implements Shape {
    public int area() { return width * height; }
}
record Square(int side) implements Shape {
    public int area() { return side * side; }
}
```

**Real production LSP violation:**
```java
// Precondition strengthening (LSP violation):
class BasePaymentProcessor {
    public void processPayment(Payment p) {
        // Accepts any payment >= 0
    }
}

class PremiumPaymentProcessor extends BasePaymentProcessor {
    @Override
    public void processPayment(Payment p) {
        if (p.getAmount().compareTo(new BigDecimal("10.00")) < 0) {
            throw new IllegalArgumentException("Minimum payment is $10"); // STRONGER precondition!
        }
        // Clients using BasePaymentProcessor can't safely substitute PremiumPaymentProcessor
    }
}
// Rule: Subtype should WEAKEN preconditions (accept more) and STRENGTHEN postconditions (guarantee more)
```

### I — Interface Segregation Principle

**Clients should not be forced to depend on interfaces they don't use.**

```java
// FAT INTERFACE — violation:
interface UserRepository {
    User findById(long id);
    List<User> findAll();
    void save(User user);
    void delete(long id);
    List<User> findByEmail(String email);
    List<User> findByDepartment(String dept);
    void bulkImport(List<User> users);
    Report generateAuditReport(DateRange range);  // This doesn't belong with CRUD!
}

// Client only needs read → forced to depend on write methods it doesn't use
class UserDisplayService {
    private final UserRepository repo;  // has write access it should NEVER have
    
    public UserDto getUser(long id) {
        return toDto(repo.findById(id));
    }
}

// CORRECT: Split into focused interfaces
interface UserReader {
    User findById(long id);
    List<User> findAll();
    List<User> findByEmail(String email);
}

interface UserWriter {
    void save(User user);
    void delete(long id);
    void bulkImport(List<User> users);
}

interface UserAuditService {
    Report generateAuditReport(DateRange range);
}

// Implementation can implement all three
class UserRepositoryImpl implements UserReader, UserWriter, UserAuditService { ... }

// Clients depend only on what they need
class UserDisplayService {
    private final UserReader repo;  // read-only contract enforced by type system
}
```

### D — Dependency Inversion Principle

**High-level modules should not depend on low-level modules. Both should depend on abstractions.**

```java
// VIOLATION: High-level module (PaymentService) depends on low-level (MySQLPaymentRepository)
public class PaymentService {
    private MySQLPaymentRepository repository;  // concrete dependency
    
    public PaymentService() {
        this.repository = new MySQLPaymentRepository("jdbc:mysql://...");  // hardcoded
    }
    
    public void processPayment(Payment p) {
        repository.save(p);
    }
}
// Switching to PostgreSQL or DynamoDB requires modifying PaymentService

// CORRECT: Depend on abstraction
public interface PaymentRepository {
    void save(Payment payment);
    Optional<Payment> findById(String id);
}

public class PaymentService {
    private final PaymentRepository repository;  // abstraction, not implementation
    
    public PaymentService(PaymentRepository repository) {  // DI via constructor
        this.repository = Objects.requireNonNull(repository);
    }
    
    public void processPayment(Payment payment) {
        repository.save(payment);
    }
}

// Now: any implementation works
class MySQLPaymentRepository implements PaymentRepository { ... }
class DynamoDBPaymentRepository implements PaymentRepository { ... }
class InMemoryPaymentRepository implements PaymentRepository { ... }  // for tests!!
```

---

## 2.3 Composition vs Inheritance — The Production Decision

> [!TIP]
> **Core Architectural Heuristic: Effective Java Rule #1**  
> **Prefer composition over inheritance.** Inheritance breaks encapsulation across version boundaries; composition creates explicit contracts that preserve loose coupling.


### The Problem with Inheritance

```mermaid
classDiagram
    class StackInheritance["Bad: Inheritance (Stack extends Vector)"] {
        +push(e)
        +pop()
        +insertElementAt(e, index) <<Breaks LIFO!>>
    }
    
    class StackComposition["Good: Composition (InstrumentedSet)"] {
        -Set targetSet
        +add(e)
        +addAll(c)
    }
    class TargetSet["Set Interface"]
    StackComposition --> TargetSet : forwards calls to
```


```java
// Inheritance creates tight coupling to implementation details:
class LoggingList<E> extends ArrayList<E> {
    private int addCount = 0;
    
    @Override
    public boolean add(E e) {
        addCount++;
        return super.add(e);
    }
    
    @Override
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }
    
    public int getAddCount() { return addCount; }
}

// TEST:
LoggingList<String> list = new LoggingList<>();
list.addAll(List.of("a", "b", "c"));
System.out.println(list.getAddCount()); // Expected: 3. ACTUAL: 6!!

// Why? ArrayList.addAll() internally calls add() for each element.
// Each call to overridden add() increments addCount AGAIN.
// We double-counted. This is a fragile base class bug — the spec of addAll()
// doesn't say it will or won't call add(). It's an implementation detail.
```

### Composition Solves It

```java
// Composition: wrap, don't extend
class LoggingList<E> implements List<E> {
    private final List<E> delegate;  // the real list
    private int addCount = 0;
    
    public LoggingList(List<E> delegate) {
        this.delegate = Objects.requireNonNull(delegate);
    }
    
    @Override
    public boolean add(E e) {
        addCount++;
        return delegate.add(e);
    }
    
    @Override
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return delegate.addAll(c);  // delegate handles it — no double-counting
    }
    
    public int getAddCount() { return addCount; }
    
    // Forward all other List methods to delegate
    @Override public int size() { return delegate.size(); }
    @Override public E get(int index) { return delegate.get(index); }
    // ... all other List methods delegated
}
```

### When Inheritance IS Appropriate

Inheritance is appropriate when:
1. The subtype **is genuinely a specialization** of the base type (LSP holds)
2. You control both the superclass and subclass (no fragile base class risk)
3. The hierarchy is **shallow** (1–2 levels deep)
4. Java abstract class for **template method pattern**

```java
// Good use of inheritance: Template Method Pattern
public abstract class ReportGenerator {
    // Template method: defines the algorithm skeleton
    public final Report generate(ReportRequest request) {
        validateRequest(request);          // common
        List<DataRow> data = fetchData(request);   // varies
        List<DataRow> processed = processData(data);  // varies
        return format(processed);         // varies
        // "final" prevents subclass from altering the overall algorithm
    }
    
    protected abstract List<DataRow> fetchData(ReportRequest request);
    protected abstract List<DataRow> processData(List<DataRow> data);
    protected abstract Report format(List<DataRow> data);
    
    private void validateRequest(ReportRequest request) {
        Objects.requireNonNull(request, "request required");
        // common validation...
    }
}

class SalesReport extends ReportGenerator {
    @Override
    protected List<DataRow> fetchData(ReportRequest request) { /* query sales DB */ return List.of(); }
    @Override
    protected List<DataRow> processData(List<DataRow> data) { /* aggregate by region */ return data; }
    @Override
    protected Report format(List<DataRow> data) { /* CSV format */ return new Report(); }
}
```

---

## 2.4 Immutable Object Design

Immutability is the single most effective technique for writing thread-safe code.

### Rules for Immutable Classes (Josh Bloch's Criteria)

> [!IMPORTANT]
> **Josh Bloch's Inviolable Criteria for Immutability**  
> 1. Don't provide any methods that modify the object's state (mutators).
> 2. Ensure that the class cannot be extended (`final` class).
> 3. Make all fields `final`.
> 4. Make all fields `private`.
> 5. Ensure exclusive access to any mutable components (defensive copies on entry and exit).

```java
public final class Money {                    // Rule 1: final class (no subclassing)
    private final Currency currency;          // Rule 2: all fields final
    private final BigDecimal amount;          // Rule 3: all fields private
    
    public Money(Currency currency, BigDecimal amount) {
        this.currency = Objects.requireNonNull(currency, "currency required");
        this.amount = Objects.requireNonNull(amount, "amount required")
                             .setScale(2, RoundingMode.HALF_UP);  // normalize
    }
    
    // Rule 4: no mutating methods — return NEW objects instead
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new CurrencyMismatchException(this.currency, other.currency);
        }
        return new Money(this.currency, this.amount.add(other.amount));
    }
    
    public Money multiply(BigDecimal factor) {
        return new Money(this.currency, this.amount.multiply(factor)
                                                    .setScale(2, RoundingMode.HALF_UP));
    }
    
    // Rule 5: ensure exclusive access to mutable components
    // BigDecimal is already immutable — no defensive copy needed
    
    public Currency getCurrency() { return currency; }  // Currency is enum — safe
    public BigDecimal getAmount() { return amount; }    // BigDecimal is immutable — safe
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Money)) return false;
        Money other = (Money) o;
        return currency == other.currency
            && amount.compareTo(other.amount) == 0;  // BigDecimal value equality
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(currency, amount.stripTrailingZeros());
    }
    
    @Override
    public String toString() {
        return amount + " " + currency.getCode();
    }
}
```

**Thread safety**: A `Money` instance can be freely shared across threads with no synchronization — there is nothing to synchronize.

### Defensive Copying — When Classes Contain Mutable Fields

```java
import java.util.Date;

// PROBLEM: Date is mutable — returning direct reference breaks immutability
public final class Appointment {
    private final Date startTime;  // Date is mutable!
    private final String title;
    
    public Appointment(String title, Date startTime) {
        this.title = Objects.requireNonNull(title);
        this.startTime = new Date(startTime.getTime());  // DEFENSIVE COPY on input
    }
    
    public Date getStartTime() {
        return new Date(startTime.getTime());  // DEFENSIVE COPY on output
        // Without this: caller can do appointment.getStartTime().setTime(0) — corrupts state!
    }
}

// Modern approach: Use java.time (immutable by design, no defensive copy needed)
public final class Appointment {
    private final Instant startTime;   // Instant is immutable — no copy needed
    private final String title;
    
    public Appointment(String title, Instant startTime) {
        this.title = Objects.requireNonNull(title);
        this.startTime = Objects.requireNonNull(startTime);
    }
    
    public Instant getStartTime() { return startTime; }  // Safe — Instant is immutable
}
```

### Immutability with Collections

```java
public final class Portfolio {
    private final String portfolioId;
    private final List<Position> positions;  // What if Position is mutable? What if List is mutable?
    
    public Portfolio(String portfolioId, List<Position> positions) {
        this.portfolioId = Objects.requireNonNull(portfolioId);
        // Defensive copy + make unmodifiable
        this.positions = List.copyOf(Objects.requireNonNull(positions));
        // List.copyOf(): copies the list AND returns unmodifiable view
        // Throws NullPointerException if any element is null
    }
    
    public List<Position> getPositions() {
        return positions;  // Already unmodifiable — safe to return directly
    }
    
    public Portfolio withNewPosition(Position newPosition) {  // "with" pattern
        List<Position> newPositions = new ArrayList<>(positions);
        newPositions.add(newPosition);
        return new Portfolio(portfolioId, newPositions);
    }
}
```

---

## 2.5 Builder Pattern — When and Why

The Builder pattern solves three problems:
1. Telescoping constructors (many parameters)
2. Partially constructed invalid objects
3. Named parameters clarity in Java

```java
// The problem it solves:
// new Transaction("TXN001", "ACC001", "ACC002", new BigDecimal("1000"), 
//                 TransactionType.WIRE, Currency.USD, "Payment for services",
//                 true, LocalDateTime.now(), null, null);
// Which param is what? Is null valid? Can you create a Transaction without an amount?

public final class Transaction {
    // Required fields
    private final String transactionId;
    private final String sourceAccountId;
    private final String destinationAccountId;
    private final BigDecimal amount;
    private final TransactionType type;
    private final Currency currency;
    
    // Optional fields
    private final String description;
    private final boolean fraudCheckRequired;
    private final LocalDateTime scheduledTime;
    private final String referenceCode;
    
    // Private constructor — only Builder can call it
    private Transaction(Builder builder) {
        this.transactionId = builder.transactionId;
        this.sourceAccountId = builder.sourceAccountId;
        this.destinationAccountId = builder.destinationAccountId;
        this.amount = builder.amount;
        this.type = builder.type;
        this.currency = builder.currency;
        this.description = builder.description;
        this.fraudCheckRequired = builder.fraudCheckRequired;
        this.scheduledTime = builder.scheduledTime;
        this.referenceCode = builder.referenceCode;
    }
    
    public static final class Builder {
        // Required — validated in build()
        private String transactionId;
        private String sourceAccountId;
        private String destinationAccountId;
        private BigDecimal amount;
        private TransactionType type;
        private Currency currency;
        
        // Optional — reasonable defaults
        private String description = "";
        private boolean fraudCheckRequired = true;  // default: always check fraud
        private LocalDateTime scheduledTime = null;  // null = immediate
        private String referenceCode = null;
        
        public Builder transactionId(String txnId) {
            this.transactionId = txnId;
            return this;  // fluent API
        }
        
        public Builder from(String sourceAccountId) {
            this.sourceAccountId = sourceAccountId;
            return this;
        }
        
        public Builder to(String destinationAccountId) {
            this.destinationAccountId = destinationAccountId;
            return this;
        }
        
        public Builder amount(BigDecimal amount) {
            this.amount = amount;
            return this;
        }
        
        public Builder type(TransactionType type) {
            this.type = type;
            return this;
        }
        
        public Builder currency(Currency currency) {
            this.currency = currency;
            return this;
        }
        
        public Builder description(String description) {
            this.description = description;
            return this;
        }
        
        public Builder skipFraudCheck() {
            this.fraudCheckRequired = false;
            return this;
        }
        
        public Builder scheduledFor(LocalDateTime time) {
            this.scheduledTime = time;
            return this;
        }
        
        public Transaction build() {
            // Validate all required fields BEFORE constructing
            Objects.requireNonNull(transactionId, "transactionId required");
            Objects.requireNonNull(sourceAccountId, "sourceAccountId required");
            Objects.requireNonNull(destinationAccountId, "destinationAccountId required");
            Objects.requireNonNull(amount, "amount required");
            Objects.requireNonNull(type, "type required");
            Objects.requireNonNull(currency, "currency required");
            
            if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                throw new IllegalArgumentException("amount must be positive: " + amount);
            }
            if (sourceAccountId.equals(destinationAccountId)) {
                throw new IllegalArgumentException("source and destination cannot be the same");
            }
            
            return new Transaction(this);  // Object only created when fully valid
        }
    }
    
    // Getters...
    public String getTransactionId() { return transactionId; }
    public BigDecimal getAmount() { return amount; }
    // ...
}

// Usage — reads like a sentence:
Transaction txn = new Transaction.Builder()
    .transactionId("TXN-" + UUID.randomUUID())
    .from("ACC-001")
    .to("ACC-002")
    .amount(new BigDecimal("5000.00"))
    .type(TransactionType.WIRE)
    .currency(Currency.USD)
    .description("Q4 supplier payment")
    .scheduledFor(LocalDateTime.now().plusHours(1))
    .build();
```

---

## 2.6 FinTech Transaction Modeling — Real Production Design

Let's design a production-quality domain model for a payment processing system.

### Domain Model

```text
+------------+     has-many    +-------------+
|  Customer  |─────────────────│   Account   │
+------------+                 +-------------+
                                      │ participates-in
                               +------┴-------+
                               │  Transaction  │
                               +------┬-------+
                                      │ has
                               +------┴-------+
                               │   LineItem    │
                               └──────────────┘
```

### Core Value Objects

```java
// Money – immutable value object
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount, "amount");
        Objects.requireNonNull(currency, "currency");
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Money cannot be negative");
        }
        amount = amount.setScale(currency.getDefaultFractionDigits(), RoundingMode.HALF_UP);
    }
    
    public Money add(Money other) {
        assertSameCurrency(other);
        return new Money(this.amount.add(other.amount), this.currency);
    }
    
    public Money subtract(Money other) {
        assertSameCurrency(other);
        BigDecimal result = this.amount.subtract(other.amount);
        if (result.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Subtraction results in negative money");
        }
        return new Money(result, this.currency);
    }
    
    public boolean isGreaterThan(Money other) {
        assertSameCurrency(other);
        return this.amount.compareTo(other.amount) > 0;
    }
    
    private void assertSameCurrency(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new CurrencyMismatchException(this.currency, other.currency);
        }
    }
    
    public static Money of(String amount, Currency currency) {
        return new Money(new BigDecimal(amount), currency);
    }
    
    public static Money zero(Currency currency) {
        return new Money(BigDecimal.ZERO, currency);
    }
}

// AccountId – value object wrapping identity
public record AccountId(String value) {
    public AccountId {
        Objects.requireNonNull(value, "AccountId value cannot be null");
        if (!value.matches("ACC-[A-Z0-9]{8,20}")) {
            throw new IllegalArgumentException("Invalid account ID format: " + value);
        }
    }
    
    @Override
    public String toString() { return value; }
}

// TransactionStatus – enum with behavior
public enum TransactionStatus {
    PENDING {
        @Override public boolean canTransitionTo(TransactionStatus next) {
            return next == PROCESSING || next == CANCELLED;
        }
    },
    PROCESSING {
        @Override public boolean canTransitionTo(TransactionStatus next) {
            return next == COMPLETED || next == FAILED;
        }
    },
    COMPLETED {
        @Override public boolean canTransitionTo(TransactionStatus next) {
            return next == REVERSED;
        }
    },
    FAILED {
        @Override public boolean canTransitionTo(TransactionStatus next) {
            return false;  // Terminal state
        }
    },
    CANCELLED {
        @Override public boolean canTransitionTo(TransactionStatus next) {
            return false;  // Terminal state
        }
    },
    REVERSED {
        @Override public boolean canTransitionTo(TransactionStatus next) {
            return false;  // Terminal state
        }
    };
    
    public abstract boolean canTransitionTo(TransactionStatus next);
}
```

```mermaid
stateDiagram-v2
    [*] --> PENDING : Transaction Created
    PENDING --> AUTHORIZED : Reserve Funds OK
    PENDING --> REJECTED : Insufficient Funds / Limits Exceeded
    AUTHORIZED --> SETTLED : Capture Payment
    AUTHORIZED --> CANCELLED : Release / Expire Authorization
    SETTLED --> REFUNDED : Post-Settlement Dispute
    REJECTED --> [*]
    CANCELLED --> [*]
    REFUNDED --> [*]
```


### Thread-Safe Object Design

```java
// Designing atomic state transitions for concurrent access:
public final class PaymentTransaction {
    private final String id;
    private final AccountId from;
    private final AccountId to;
    private final Money amount;
    
    // Mutable state — use AtomicReference for lock-free atomic transitions
    private final AtomicReference<TransactionStatus> status;
    private final AtomicReference<String> failureReason;
    private final AtomicLong lastUpdated;  // epoch millis
    
    public PaymentTransaction(String id, AccountId from, AccountId to, Money amount) {
        this.id = Objects.requireNonNull(id);
        this.from = Objects.requireNonNull(from);
        this.to = Objects.requireNonNull(to);
        this.amount = Objects.requireNonNull(amount);
        this.status = new AtomicReference<>(TransactionStatus.PENDING);
        this.failureReason = new AtomicReference<>(null);
        this.lastUpdated = new AtomicLong(System.currentTimeMillis());
    }
    
    /**
     * Attempts to transition status. Returns true if successful, false if invalid transition.
     * Thread-safe: uses compare-and-set for atomic transition.
     */
    public boolean transition(TransactionStatus expectedCurrent, TransactionStatus next) {
        // Validate transition is allowed by state machine
        if (!expectedCurrent.canTransitionTo(next)) {
            throw new InvalidStateTransitionException(id, expectedCurrent, next);
        }
        
        // Atomic compare-and-swap: only succeeds if current status == expectedCurrent
        // If another thread already changed status, this returns false
        boolean transitioned = status.compareAndSet(expectedCurrent, next);
        if (transitioned) {
            lastUpdated.set(System.currentTimeMillis());
        }
        return transitioned;
    }
    
    public boolean markFailed(String reason) {
        TransactionStatus current = status.get();
        if (current != TransactionStatus.PROCESSING) return false;
        failureReason.set(reason);
        return status.compareAndSet(TransactionStatus.PROCESSING, TransactionStatus.FAILED);
    }
    
    public TransactionStatus getStatus() { return status.get(); }
    public String getId() { return id; }
    public Money getAmount() { return amount; }
    public Optional<String> getFailureReason() { return Optional.ofNullable(failureReason.get()); }
}
```

---

## 2.7 DSA Integration — Custom Data Structures

### Implementing a Type-Safe Pair

```java
// Generic pair — useful for returning two values without a custom class
public record Pair<A, B>(A first, B second) {
    public static <A, B> Pair<A, B> of(A first, B second) {
        return new Pair<>(first, second);
    }
    
    public Pair<B, A> swap() {
        return new Pair<>(second, first);
    }
}

// Usage in transaction processing:
Pair<Account, BigDecimal> result = processDebit(accountId, amount);
Account updatedAccount = result.first();
BigDecimal processingFee = result.second();
```

### LLD Design Problem: Order Management System

```java
// Simplified LLD: Online order management with inventory check
interface InventoryService {
    boolean reserve(String productId, int quantity);
    void release(String productId, int quantity);
}

interface PaymentGateway {
    PaymentResult charge(String customerId, Money amount);
    void refund(String transactionId);
}

interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(String orderId);
    void updateStatus(String orderId, OrderStatus status);
}

public class OrderManagementService {
    private final InventoryService inventory;
    private final PaymentGateway payment;
    private final OrderRepository repository;
    private final OrderEventPublisher events;
    
    // Constructor injection (DI)
    public OrderManagementService(
            InventoryService inventory,
            PaymentGateway payment,
            OrderRepository repository,
            OrderEventPublisher events) {
        this.inventory = Objects.requireNonNull(inventory);
        this.payment = Objects.requireNonNull(payment);
        this.repository = Objects.requireNonNull(repository);
        this.events = Objects.requireNonNull(events);
    }
    
    /**
     * Places an order with saga-style compensation on failure.
     * 
     * Steps: Reserve inventory → Charge payment → Confirm order
     * Compensation: Any failure → release inventory → refund payment
     */
    public OrderResult placeOrder(OrderRequest request) {
        // Step 1: Validate
        validateRequest(request);
        
        // Step 2: Reserve inventory (can be undone)
        boolean reserved = inventory.reserve(request.productId(), request.quantity());
        if (!reserved) {
            return OrderResult.failure("INVENTORY_UNAVAILABLE", 
                "Product " + request.productId() + " is out of stock");
        }
        
        // Step 3: Charge payment (can be undone via refund)
        PaymentResult paymentResult;
        try {
            paymentResult = payment.charge(request.customerId(), request.totalAmount());
        } catch (Exception e) {
            // Compensate: release inventory
            inventory.release(request.productId(), request.quantity());
            return OrderResult.failure("PAYMENT_FAILED", e.getMessage());
        }
        
        if (!paymentResult.isSuccess()) {
            inventory.release(request.productId(), request.quantity());
            return OrderResult.failure("PAYMENT_DECLINED", paymentResult.getMessage());
        }
        
        // Step 4: Create and save order
        Order order;
        try {
            order = Order.builder()
                .id(UUID.randomUUID().toString())
                .customerId(request.customerId())
                .productId(request.productId())
                .quantity(request.quantity())
                .amount(request.totalAmount())
                .status(OrderStatus.CONFIRMED)
                .placedAt(Instant.now())
                .paymentTransactionId(paymentResult.getTransactionId())
                .build();
            
            order = repository.save(order);
        } catch (Exception e) {
            // Compensate: refund payment + release inventory
            payment.refund(paymentResult.getTransactionId());
            inventory.release(request.productId(), request.quantity());
            return OrderResult.failure("PERSISTENCE_FAILED", "Order could not be saved");
        }
        
        // Step 5: Publish event (best-effort, non-compensating)
        try {
            events.publishOrderPlaced(order);
        } catch (Exception e) {
            // Log but don't fail — event publishing is non-critical
            System.err.println("Failed to publish order event: " + e.getMessage());
        }
        
        return OrderResult.success(order.getId());
    }
    
    private void validateRequest(OrderRequest request) {
        Objects.requireNonNull(request, "request required");
        if (request.quantity() <= 0) throw new IllegalArgumentException("quantity must be positive");
        if (request.totalAmount().isGreaterThan(Money.of("1000000", request.totalAmount().currency()))) {
            throw new IllegalArgumentException("Order exceeds maximum allowed amount");
        }
    }
}
```

---

## 2.8 Staff Engineer Perspective

### How Mid-Level Engineers Think

- Override `equals()` when asked to in code review
- Add `private` to fields because "that's OOP"
- Extend classes to reuse code
- Build God classes (one class per feature)
- Use setters everywhere "for flexibility"

### How Senior Engineers Think

- Understands SOLID — applies Open/Closed consciously
- Uses Builder when constructors have > 4 parameters
- Prefers composition over inheritance
- Makes domain objects immutable where possible
- Designs for testability (DI, interfaces)

### How Staff Engineers Think

**1. Invariant-first design:**
Before writing a single field, define: *What conditions must always be true for this object to be valid?* Design the constructor and mutation methods to enforce these invariants at every state transition.

**2. Failure mode analysis:**
For every design decision, ask: *What breaks if this component is called concurrently? What breaks if a dependency is slow or unavailable? What breaks if an invariant is violated?*

**3. Evolutionary design:**
A class that's easy to change is more valuable than one that's "perfectly designed" today. Use dependency injection, interfaces, and composition to make future changes localized.

**4. Memory cost as a first-class concern:**
```java
// In a system processing 10M transactions/day stored in memory for 5 minutes:
// Transaction with 10 fields (String, BigDecimal, etc.) ≈ 200-300 bytes each
// 10M × 300 bytes ≈ 3 GB just for transactions
// Staff Engineer: designs Flyweight pattern or compresses inactive records
// Mid-level: adds more fields "it's fine, RAM is cheap"
```

### Common Real-World Bugs

```java
// Bug 1: Returning internal mutable collection
public class ShoppingCart {
    private List<CartItem> items = new ArrayList<>();
    
    public List<CartItem> getItems() { return items; }  // DANGER: caller can modify!
    
    // Caller:
    cart.getItems().clear();  // Empties the cart silently — no CartItemsRemovedEvent fired
    
    // Fix: return unmodifiable view or copy
    public List<CartItem> getItems() { return Collections.unmodifiableList(items); }
}

// Bug 2: Builder reuse without reset
Transaction.Builder builder = new Transaction.Builder()
    .from("ACC-001")
    .type(TransactionType.WIRE);

Transaction t1 = builder.to("ACC-002").amount(new BigDecimal("100")).build();
Transaction t2 = builder.to("ACC-003").amount(new BigDecimal("200")).build();
// t2.from() == "ACC-001" ← stale state from builder reuse
// Fix: never reuse builders; create a new Builder per Transaction

// Bug 3: equals() using mutable fields
public class Session {
    private String userId;
    private String sessionToken;
    private Instant expiresAt;  // mutable field used in equals/hashCode
    
    @Override public boolean equals(Object o) {
        if (!(o instanceof Session)) return false;
        Session s = (Session) o;
        return sessionToken.equals(s.sessionToken) && expiresAt.equals(s.expiresAt);
    }
    
    @Override public int hashCode() {
        return Objects.hash(sessionToken, expiresAt);
    }
    
    // Bug: if expiresAt is extended, this Session becomes unfindable in HashMap
    // Rule: hashCode should only use immutable fields when object is used as a map key
}
```

---

## 2.9 MCQ Questions

**Q1.** Which SOLID principle is violated when `CustomerService` depends directly on `MySQLCustomerRepository` instead of `CustomerRepository` interface?

a) SRP  
b) OCP  
c) LSP  
d) DIP  

**Answer: d) DIP** — High-level module depends on a concrete low-level module, not an abstraction.

---

**Q2.** Which of the following CORRECTLY identifies an LSP violation?

a) A subclass adds new methods not in the parent  
b) A subclass throws a new checked exception not declared in the parent's method  
c) A subclass overrides a method to call `super()` first  
d) A subclass has fewer fields than the parent  

**Answer: b)** — This strengthens the contract (client code must now handle a new exception type it wasn't prepared for). LSP requires subtypes to adhere to the same contract.

---

**Q3.** Which pattern is most appropriate when a class has 8 optional constructor parameters with default values?

a) Factory Method  
b) Abstract Factory  
c) Builder  
d) Prototype  

**Answer: c) Builder** — Builder pattern is specifically designed for objects with many optional parameters, preventing telescoping constructors and ensuring objects are always in a valid state when built.

---

**Q4.** What is the primary thread-safety benefit of immutable objects?

a) They use internal synchronization  
b) They can be garbage collected faster  
c) They need no synchronization — their state cannot change after construction  
d) They are automatically stored in CPU cache  

**Answer: c)** — Immutable objects have no mutable state, so no thread can ever see a partially constructed or modified state. They can be freely shared.

---

**Q5.** The Fragile Base Class problem occurs when:

a) A base class has too many methods  
b) A subclass breaks because of a change in the base class's internal implementation  
c) A class extends more than one parent  
d) A class fails to call `super()` in its constructor  

**Answer: b)** — The subclass depends on implementation details of the base class that are not part of the contract, making it fragile to internal changes.

---

**Q6.** In defensive copying, when should you copy an incoming mutable argument in a constructor?

a) Only when the argument is a collection  
b) Always, for all object arguments  
c) When the class is supposed to be immutable and the argument is mutable  
d) Only when implementing Serializable  

**Answer: c)** — Defensive copy prevents the caller from modifying the object's internal state after construction by retaining a reference to the original.

---

**Q7.** Given: `class Square extends Rectangle`. Which statement is TRUE?

a) This is always a valid design because a Square IS-A Rectangle  
b) This violates LSP because `setWidth()` on a Square changes both dimensions  
c) This is valid as long as Square overrides `area()` correctly  
d) This is a Fragile Base Class problem only if Rectangle overrides `Object.equals()`  

**Answer: b)** — Client code that calls `setWidth()` and `setHeight()` independently and expects them to be independent dimensions will break with Square. LSP is violated.

---

**Q8.** What is the advantage of returning `List.copyOf(items)` from a getter over `Collections.unmodifiableList(items)`?

a) `List.copyOf` is faster at runtime  
b) `List.copyOf` creates a completely independent copy — mutations to original don't affect it  
c) `Collections.unmodifiableList` throws exceptions on read operations  
d) `List.copyOf` supports null elements  

**Answer: b)** — `Collections.unmodifiableList()` is a view; if the backing list changes, the view reflects it. `List.copyOf()` is a snapshot — independent of the original.

---

**Q9.** The Composition over Inheritance principle is PRIMARILY motivated by:

a) Memory efficiency — composed objects use less memory  
b) Avoiding the fragile base class problem and enabling more flexible designs  
c) Faster method dispatch at runtime  
d) Enabling multiple inheritance in Java  

**Answer: b)** — Composition avoids tight coupling to superclass internals, enables changing implementations at runtime, and avoids the complexities of inheritance hierarchies.

---

**Q10.** Which of the following is a violation of the Interface Segregation Principle?

a) An interface with a single abstract method  
b) A class implementing two separate interfaces  
c) A `UserService` interface that includes both `getUser()` and `generateAuditReport()`  
d) An interface that extends two other interfaces  

**Answer: c)** — `UserService` mixes two different concerns (user retrieval and audit reporting). Clients that only need user retrieval are forced to depend on audit functionality they don't use.

---

## 2.10 Coding Exercises

### Exercise 1 — Apply SOLID to a Violation

**Problem**: Refactor the following class to comply with SRP, OCP, and DIP.

```java
// Start: Violation
public class ReportService {
    public void generateAndSend(String reportType, String email) {
        String report;
        if (reportType.equals("SALES")) {
            // fetch from DB and build report string
            report = "Sales report: " + fetchSalesData();
        } else if (reportType.equals("INVENTORY")) {
            report = "Inventory: " + fetchInventoryData();
        } else {
            throw new IllegalArgumentException("Unknown: " + reportType);
        }
        
        // send via email
        Properties props = new Properties();
        // configure SMTP...
        // send email...
        System.out.println("Sent to " + email + ": " + report);
    }
    
    private String fetchSalesData() { return "..."; }
    private String fetchInventoryData() { return "..."; }
}
```

```java
// Solution: SOLID refactoring
@FunctionalInterface  // OCP: new report types without modifying existing code
interface ReportGenerator {
    String generate();
}

interface EmailSender {  // DIP: depend on abstraction
    void send(String recipient, String subject, String body);
}

// SRP: each class has one job
class SalesReportGenerator implements ReportGenerator {
    private final SalesRepository salesRepo;
    public SalesReportGenerator(SalesRepository salesRepo) { this.salesRepo = salesRepo; }
    @Override
    public String generate() { return "Sales report: " + salesRepo.fetchSalesData(); }
}

class InventoryReportGenerator implements ReportGenerator {
    private final InventoryRepository inventoryRepo;
    public InventoryReportGenerator(InventoryRepository inventoryRepo) { this.inventoryRepo = inventoryRepo; }
    @Override
    public String generate() { return "Inventory: " + inventoryRepo.fetchInventoryData(); }
}

class SmtpEmailSender implements EmailSender {
    @Override
    public void send(String recipient, String subject, String body) {
        // SMTP implementation
    }
}

// High-level module: orchestrates, doesn't implement
class ReportService {
    private final Map<String, ReportGenerator> generators;
    private final EmailSender emailSender;
    
    public ReportService(Map<String, ReportGenerator> generators, EmailSender emailSender) {
        this.generators = Map.copyOf(generators);
        this.emailSender = emailSender;
    }
    
    public void generateAndSend(String reportType, String email) {
        ReportGenerator generator = generators.get(reportType);
        if (generator == null) throw new IllegalArgumentException("Unknown report type: " + reportType);
        
        String report = generator.generate();
        emailSender.send(email, reportType + " Report", report);
    }
}
// Adding "HR_REPORT" = new HrReportGenerator implements ReportGenerator
// Zero changes to ReportService — OCP satisfied ✓
```

---

### Exercise 2 — Immutable FinTech Domain Object

**Problem**: Implement an immutable `FxRate` (foreign exchange rate) class.

```java
public final class FxRate {
    private final Currency baseCurrency;
    private final Currency quoteCurrency;
    private final BigDecimal rate;          // how many quote per 1 base
    private final Instant asOf;
    private final String source;            // e.g., "ECB", "Bloomberg"
    
    private FxRate(Builder b) {
        this.baseCurrency  = b.baseCurrency;
        this.quoteCurrency = b.quoteCurrency;
        this.rate          = b.rate;
        this.asOf          = b.asOf;
        this.source        = b.source;
    }
    
    /** Converts an amount from base currency to quote currency */
    public Money convert(Money baseAmount) {
        if (!baseAmount.currency().equals(baseCurrency)) {
            throw new CurrencyMismatchException(baseCurrency, baseAmount.currency());
        }
        BigDecimal converted = baseAmount.amount().multiply(rate).setScale(
            quoteCurrency.getDefaultFractionDigits(), RoundingMode.HALF_UP);
        return new Money(converted, quoteCurrency);
    }
    
    /** Returns the inverse rate (quote → base) */
    public FxRate invert() {
        return new Builder()
            .baseCurrency(quoteCurrency)
            .quoteCurrency(baseCurrency)
            .rate(BigDecimal.ONE.divide(rate, 10, RoundingMode.HALF_UP))
            .asOf(asOf)
            .source(source + " (inverted)")
            .build();
    }
    
    // Getters, equals, hashCode, toString...
    
    public boolean isStale(Duration maxAge) {
        return Duration.between(asOf, Instant.now()).compareTo(maxAge) > 0;
    }
    
    public static final class Builder {
        private Currency baseCurrency;
        private Currency quoteCurrency;
        private BigDecimal rate;
        private Instant asOf = Instant.now();
        private String source = "MANUAL";
        
        public Builder baseCurrency(Currency c) { this.baseCurrency = c; return this; }
        public Builder quoteCurrency(Currency c) { this.quoteCurrency = c; return this; }
        public Builder rate(BigDecimal r) { this.rate = r; return this; }
        public Builder asOf(Instant t) { this.asOf = t; return this; }
        public Builder source(String s) { this.source = s; return this; }
        
        public FxRate build() {
            Objects.requireNonNull(baseCurrency, "baseCurrency");
            Objects.requireNonNull(quoteCurrency, "quoteCurrency");
            Objects.requireNonNull(rate, "rate");
            if (baseCurrency.equals(quoteCurrency)) throw new IllegalArgumentException("Same currency pair");
            if (rate.compareTo(BigDecimal.ZERO) <= 0) throw new IllegalArgumentException("Rate must be positive");
            return new FxRate(this);
        }
    }
}
```

---

### Exercise 3 — State Machine Design

**Problem**: Implement a `PaymentStateMachine` that enforces valid transitions.

```java
public class PaymentStateMachine {
    private final String paymentId;
    private TransactionStatus status;
    private final List<StatusTransition> history;
    
    public PaymentStateMachine(String paymentId) {
        this.paymentId = paymentId;
        this.status = TransactionStatus.PENDING;
        this.history = new ArrayList<>();
    }
    
    public synchronized boolean transition(TransactionStatus newStatus) {
        if (!status.canTransitionTo(newStatus)) {
            return false; // Invalid transition
        }
        history.add(new StatusTransition(status, newStatus, Instant.now()));
        this.status = newStatus;
        return true;
    }
    
    public synchronized TransactionStatus getStatus() { return status; }
    public synchronized List<StatusTransition> getHistory() { return List.copyOf(history); }
    
    record StatusTransition(TransactionStatus from, TransactionStatus to, Instant at) {}
    
    public static void main(String[] args) {
        PaymentStateMachine sm = new PaymentStateMachine("PMT-001");
        System.out.println(sm.transition(TransactionStatus.PROCESSING)); // true
        System.out.println(sm.transition(TransactionStatus.PENDING));    // false (invalid)
        System.out.println(sm.transition(TransactionStatus.COMPLETED));  // true
        System.out.println(sm.transition(TransactionStatus.REVERSED));   // true
        System.out.println(sm.transition(TransactionStatus.PENDING));    // false (terminal)
        sm.getHistory().forEach(System.out::println);
    }
}
```

---

### Exercise 4 — Breaking LSP Detection

**Problem**: Review the following code and identify which interface method creates an LSP violation in the implementation.

```java
interface Shape {
    double area();
    double perimeter();
    void resize(double factor);  // PROBLEM: What does this mean for concrete shapes?
}

class Circle implements Shape {
    private double radius;
    
    @Override public double area() { return Math.PI * radius * radius; }
    @Override public double perimeter() { return 2 * Math.PI * radius; }
    @Override public void resize(double factor) { this.radius *= factor; }
}

class ImmutableSquare implements Shape {
    private final double side;
    
    ImmutableSquare(double side) { this.side = side; }
    
    @Override public double area() { return side * side; }
    @Override public double perimeter() { return 4 * side; }
    
    @Override
    public void resize(double factor) {
        throw new UnsupportedOperationException("ImmutableSquare cannot be resized");
        // LSP VIOLATION: client code calling shape.resize() must now handle UnsupportedOperationException
        // This was not in the interface contract
    }
}

// FIX: Separate mutable and immutable shape concerns
interface Shape {
    double area();
    double perimeter();
}

interface ResizableShape extends Shape {
    void resize(double factor);
}

class Circle implements ResizableShape { /* ... */ }
class ImmutableSquare implements Shape { /* no resize */ }
// Now clients that don't need resize only depend on Shape
// Clients that need resize depend on ResizableShape
// No UnsupportedOperationException surprises
```

---

### Exercise 5 — Saga Pattern Implementation

**Problem**: Implement a simple saga for order placement with compensation.

(See Section 2.6 above for the `OrderManagementService` implementation — it demonstrates the saga pattern with compensation logic.)

Build on it: add a `SagaLog` that records each step's success/failure for idempotent replay.

```java
public class SagaLog {
    private final List<SagaStep> steps = new ArrayList<>();
    
    public void recordStep(String stepName, String reference, boolean succeeded) {
        steps.add(new SagaStep(stepName, reference, succeeded, Instant.now()));
        System.out.printf("[SAGA] %s: %s (%s)%n", 
            stepName, succeeded ? "SUCCESS" : "FAILED", reference);
    }
    
    public boolean hasSucceeded(String stepName) {
        return steps.stream()
            .filter(s -> s.stepName().equals(stepName) && s.succeeded())
            .findFirst()
            .isPresent();
    }
    
    public List<SagaStep> getFailedSteps() {
        return steps.stream()
            .filter(s -> !s.succeeded())
            .collect(Collectors.toList());
    }
    
    record SagaStep(String stepName, String reference, boolean succeeded, Instant at) {}
}
```

---

## 2.11 Debugging Scenarios

### Debugging Scenario 1 — Silent Data Loss from Mutable Key

> [!CAUTION]
> **Production Failure Vector: Hash Mutation**  
> Mutating an object after inserting it as a key into a `HashMap` alters its hash code, corrupting internal bucket lookup and causing silent data loss.

**Context**: A trading system uses a `Position` object as a HashMap key to track P&L per position. After a market update, positions are "lost."

```java
// The bug:
class Position {
    String symbol;
    int quantity;  // Mutable!
    
    @Override public int hashCode() { return Objects.hash(symbol, quantity); }
    @Override public boolean equals(Object o) {
        if (!(o instanceof Position)) return false;
        Position p = (Position) o;
        return symbol.equals(p.symbol) && quantity == p.quantity;
    }
}

Map<Position, BigDecimal> pnlMap = new HashMap<>();
Position pos = new Position("AAPL", 100);
pnlMap.put(pos, new BigDecimal("5000"));

pos.quantity = 150;  // Market update changed the position size

pnlMap.get(pos);  // null! hashCode changed → wrong bucket
pnlMap.containsKey(pos); // false!
// The P&L data for this position is now orphaned in the wrong bucket
```

**Detection**: Use `jmap -histo` or `VisualVM` to see HashMap with unexpected entry counts. Unit test with mutation after insertion.

**Fix**: Make `Position` an `immutable record`:
```java
record Position(String symbol, int quantity) {}
// Records are immutable by default → hashCode never changes after insertion
```

---

### Debugging Scenario 2 — Builder Thread Safety

> [!WARNING]
> **Concurrency Trap: Non-Atomic Builder Instantiation**  
> Builders are inherently mutable during accumulation. Sharing a builder instance across multiple threads without synchronization results in race conditions and half-constructed domain entities.

**Context**: A shared `Transaction.Builder` is used across multiple threads for performance (avoid creating new builders). Transactions end up with mixed fields.

```java
// Anti-pattern: sharing a mutable builder
class TransactionProcessor {
    private final Transaction.Builder sharedBuilder = new Transaction.Builder();  // SHARED MUTABLE STATE
    
    void processRequest(Request req) {
        // Thread 1 and Thread 2 both call this:
        Transaction txn = sharedBuilder  // RACE CONDITION — both threads write to sharedBuilder
            .from(req.getSourceAccount())
            .to(req.getDestAccount())
            .amount(req.getAmount())
            .build();  // Transaction may have field from Thread 1 mixed with Thread 2!
    }
}
```

**Fix**: Builders are inherently NOT thread-safe. Always create a new Builder per use:
```java
void processRequest(Request req) {
    Transaction txn = new Transaction.Builder()  // new instance per request
        .from(req.getSourceAccount())
        .to(req.getDestAccount())
        .amount(req.getAmount())
        .build();
}
```

If Builder creation cost is a concern, use an immutable prototype pattern or `ThreadLocal<Builder>` with reset.

---

## 2.12 Architecture-Level Interview Question

**Question:**

> *"Design the domain model for a multi-currency portfolio management system. The system must track positions across multiple asset classes (equities, FX, bonds), compute real-time P&L in a base currency, and support concurrent position updates from a market data feed at 10,000 updates/second. What are your design decisions?"*

**Model Answer:**

---

### 1. Core Value Objects (Immutable Foundation)

```text
Money(amount: BigDecimal, currency: Currency)  — immutable
InstrumentId(value: String)                     — immutable wrapper
Quantity(value: BigDecimal)                     — immutable, handles fractional shares
FxRate(base, quote, rate, asOf)                 — immutable, has expiry
```

### 2. Position Entity

```java
// Position is mutable (quantity changes), identified by (portfolioId, instrumentId)
// But use AtomicReference<PositionSnapshot> for snapshots to avoid locks on reads
class Position {
    final PositionKey key;  // (portfolioId + instrumentId) — immutable, used as map key
    volatile Quantity quantity;  // volatile for visibility, writes through update()
    volatile Money averageCost;
    
    // Lock-free read
    PositionSnapshot snapshot() {
        return new PositionSnapshot(key, quantity, averageCost, Instant.now());
    }
    
    // Synchronized write
    synchronized void updateQuantity(Quantity delta) { ... }
}
```

```mermaid
flowchart LR
    MarketFeed["Market Data Feed
(Tick price updates)"] --> Ingest["MarketDataService
(Thread-safe updates)"]
    TradeFeed["Trade Execution Feed
(Filled orders)"] --> Execution["PositionManager
(Double-entry ledger)"]
    
    Ingest --> PositionMap["ConcurrentHashMap&lt;PositionKey, Position&gt;"]
    Execution --> PositionMap
    
    PositionMap --> PnLEngine["P&L Calculation Engine
(Unrealized & Realized P&L)"]
    PnLEngine --> RiskView["Risk & Audit Dashboard"]

    style PositionMap fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style PnLEngine fill:#fff3e0,stroke:#e65100,stroke-width:2px;
```


### 3. Concurrent Data Structure Choice

```text
Portfolio → ConcurrentHashMap<PositionKey, Position>

WHY ConcurrentHashMap:
- Segment-level locking (no full table lock)
- O(1) get — no lock needed for non-modifying reads
- Atomic computeIfAbsent for new positions
- 10,000 updates/sec: ConcurrentHashMap handles this comfortably
  (benchmark: ~50M ops/sec for read-heavy workload)

WHY NOT synchronized HashMap:
- Full table lock on every write → all 10K updates/sec serialized → bottleneck

WHY NOT CopyOnWriteArrayList:
- Writes create full array copy → O(n) per write → unacceptable at 10K/sec
```

### 4. P&L Calculation Design

```java
// P&L = (current market price - average cost) × quantity
// In base currency: requires FxRate if position is in foreign currency

class PnlCalculator {
    private final FxRateProvider rates;
    
    Money calculatePnl(Position p, MarketPrice currentPrice, Currency baseCurrency) {
        Money marketValue = currentPrice.getPrice().multiply(p.getQuantity());
        Money costBasis = p.getAverageCost().multiply(p.getQuantity());
        
        Money pnlInInstrumentCurrency = marketValue.subtract(costBasis);
        
        if (pnlInInstrumentCurrency.currency().equals(baseCurrency)) {
            return pnlInInstrumentCurrency;
        }
        
        FxRate rate = rates.getRate(pnlInInstrumentCurrency.currency(), baseCurrency);
        if (rate.isStale(Duration.ofSeconds(5))) {
            throw new StaleRateException(rate);
        }
        return rate.convert(pnlInInstrumentCurrency);
    }
}
```

### 5. Market Data Feed Integration

```java
// Disruptor pattern for 10K updates/sec (ring buffer, lock-free)
// or simple producer-consumer with ArrayBlockingQueue for simpler implementation

// For 10K/sec with low GC pressure: pre-allocate event objects (object pool)
// Avoid creating new MarketUpdate objects per event → GC pressure would spike
class MarketUpdatePool {
    private final Queue<MarketUpdate> pool = new ArrayDeque<>(1000);
    
    MarketUpdate acquire() {
        MarketUpdate u = pool.poll();
        return u != null ? u : new MarketUpdate();
    }
    
    void release(MarketUpdate u) {
        u.reset();
        pool.offer(u);  // return to pool
    }
}
```

### 6. Trade-offs Summary

| Decision | Choice | Reason |
|---|---|---|
| Position storage | ConcurrentHashMap | Lock-free reads, segment locks for writes |
| Value objects | Immutable records | Thread-safe sharing, no defensive copies needed |
| P&L calculation | On-demand compute | Avoid stale cache; positions change frequently |
| FX rate staleness | 5-second threshold | Balance freshness vs rate provider latency |
| Event processing | ArrayBlockingQueue | Backpressure built-in; simpler than Disruptor for <100K/sec |
| Object allocation | Pool for hot path | Reduce GC pressure from 10K events/sec |

---

## Chapter Navigation

| [← Part 1: JVM Foundations](Part1_Chapter1_JVM_Foundations.md) | [Master Index (README)](README.md) | [Part 3: Collections Internals →](Part3_Chapter3_Collections_Internals.md) |
|:---:|:---:|:---:|
| ⚙️ **JVM Memory & Bytecode** | 📚 **Curriculum Portal** | ⚡ **Nanosecond Collections** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
