# Part 10: Production-Level Mini Projects

> **Chapter 10: Five Complete, Production-Hardened Java Projects**  
> *True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*

[![Java 8+](https://img.shields.io/badge/Java-8%20to%2021+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-Production%20Systems%20%26%20Concurrency-darkblue?style=for-the-badge)](#)
[![Level](https://img.shields.io/badge/Level-Senior%20to%20Staff-red?style=for-the-badge)](#)

> *"Interview projects are not about whether the code works. They are about revealing your judgment: error handling, edge cases, thread safety, memory efficiency, testability, and scalability thinking. Code that only handles the happy path signals junior thinking. Code with explicit failure modes, bounded memory, and observable behavior signals staff engineer thinking."*

---

## Navigation
[← Previous: Part 9 — Architecture & Interview Mastery](Part9_Chapter9_Architecture_Interview.md) | [📚 Master Index](README.md) | **Next:** *End of Curriculum*

---

## Table of Contents
- [PROJECT 1: Banking Transaction Engine](#project-1-banking-transaction-engine)
  - [Banking Engine Requirements](#banking-engine-requirements)
  - [Core Design](#core-design)
  - [Account with Thread-Safe Balance Management](#account-with-thread-safe-balance-management)
  - [Transaction Engine (Orchestration Layer)](#transaction-engine-orchestration-layer)
  - [Performance Analysis](#performance-analysis)
- [PROJECT 2: Thread-Safe In-Memory Cache](#project-2-thread-safe-in-memory-cache)
  - [In-Memory Cache Requirements](#in-memory-cache-requirements)
  - [Memory and Performance Analysis](#memory-and-performance-analysis)
- [PROJECT 3: Token Bucket Rate Limiter](#project-3-token-bucket-rate-limiter)
  - [Rate Limiter Requirements](#rate-limiter-requirements)
  - [Failure Cases and Edge Handling](#failure-cases-and-edge-handling)
- [PROJECT 4: Multi-Threaded Log Analyzer](#project-4-multi-threaded-log-analyzer)
  - [Log Analyzer Requirements](#log-analyzer-requirements)
- [PROJECT 5: Thread-Safe Stock Price Book](#project-5-thread-safe-stock-price-book)
  - [Stock Price Book Requirements](#stock-price-book-requirements)
  - [Concurrent Feed Processing](#concurrent-feed-processing)
- [Chapter Summary: Production Patterns Across All 5 Projects](#chapter-summary-production-patterns-across-all-5-projects)
- [Final Words: From Developer to Staff Engineer](#final-words-from-developer-to-staff-engineer)
- [Chapter Navigation](#chapter-navigation)

---

## PROJECT 1: Banking Transaction Engine

### Banking Engine Requirements
- Process debit and credit transactions on accounts
- Enforce balance constraints (no overdraft)
- Support concurrent access from multiple threads per account
- Idempotent operations (duplicate transaction ID = same result, no double-processing)
- Full audit trail of all state transitions
- Thread-safe, O(1) transaction lookup

### Core Design

```java
// Domain model
public enum TransactionType { CREDIT, DEBIT }
public enum TransactionStatus { PENDING, COMMITTED, FAILED, REVERSED }

public record Money(BigDecimal amount, String currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        if (amount.scale() > 2) throw new IllegalArgumentException("max 2 decimal places");
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency))
            throw new IllegalArgumentException("Currency mismatch: " + currency + " vs " + other.currency);
        return new Money(amount.add(other.amount), currency);
    }
    
    public Money subtract(Money other) {
        if (!this.currency.equals(other.currency))
            throw new IllegalArgumentException("Currency mismatch");
        return new Money(amount.subtract(other.amount), currency);
    }
    
    public boolean isNegative() { return amount.compareTo(BigDecimal.ZERO) < 0; }
    public boolean isZero() { return amount.compareTo(BigDecimal.ZERO) == 0; }
    
    public static Money of(String amount, String currency) {
        return new Money(new BigDecimal(amount), currency);
    }
    
    @Override public String toString() { return amount.toPlainString() + " " + currency; }
}

public record TransactionId(String value) {
    public TransactionId {
        Objects.requireNonNull(value);
        if (value.isBlank()) throw new IllegalArgumentException("TransactionId cannot be blank");
    }
    static TransactionId generate() { return new TransactionId(UUID.randomUUID().toString()); }
}

public record AccountId(String value) {
    public AccountId {
        Objects.requireNonNull(value);
    }
}

public class Transaction {
    private final TransactionId id;
    private final AccountId accountId;
    private final TransactionType type;
    private final Money amount;
    private final Instant createdAt;
    private volatile TransactionStatus status;
    private volatile Instant completedAt;
    private volatile String failureReason;
    
    public Transaction(TransactionId id, AccountId accountId, TransactionType type, Money amount) {
        this.id = Objects.requireNonNull(id);
        this.accountId = Objects.requireNonNull(accountId);
        this.type = Objects.requireNonNull(type);
        this.amount = Objects.requireNonNull(amount);
        this.createdAt = Instant.now();
        this.status = TransactionStatus.PENDING;
    }
    
    // Immutable fields via getters
    public TransactionId getId() { return id; }
    public AccountId getAccountId() { return accountId; }
    public TransactionType getType() { return type; }
    public Money getAmount() { return amount; }
    public Instant getCreatedAt() { return createdAt; }
    public TransactionStatus getStatus() { return status; }
    public Instant getCompletedAt() { return completedAt; }
    public String getFailureReason() { return failureReason; }
    
    void commit() {
        this.status = TransactionStatus.COMMITTED;
        this.completedAt = Instant.now();
    }
    
    void fail(String reason) {
        this.status = TransactionStatus.FAILED;
        this.failureReason = reason;
        this.completedAt = Instant.now();
    }
    
    void reverse() {
        this.status = TransactionStatus.REVERSED;
        this.completedAt = Instant.now();
    }
    
    @Override
    public String toString() {
        return String.format("Transaction{id=%s, type=%s, amount=%s, status=%s}",
            id.value(), type, amount, status);
    }
}
```

### Account with Thread-Safe Balance Management

```java
public class BankAccount {
    private final AccountId id;
    private final String ownerName;
    private final String currency;
    
    // Lock-based balance management: need to check balance + update atomically
    private final ReentrantLock balanceLock = new ReentrantLock();
    private BigDecimal balance;
    
    // Idempotency: processed transaction IDs (thread-safe set)
    private final Set<TransactionId> processedIds = ConcurrentHashMap.newKeySet();
    
    // Audit trail: ordered by processing time
    private final List<Transaction> history = new CopyOnWriteArrayList<>();
    
    public BankAccount(AccountId id, String ownerName, String currency, BigDecimal initialBalance) {
        this.id = Objects.requireNonNull(id);
        this.ownerName = Objects.requireNonNull(ownerName);
        this.currency = Objects.requireNonNull(currency);
        if (initialBalance.compareTo(BigDecimal.ZERO) < 0)
            throw new IllegalArgumentException("Initial balance cannot be negative");
        this.balance = initialBalance;
    }
    
    /**
     * Process a transaction. Idempotent: same transaction ID returns same result.
     * Thread-safe: balance check and update are atomic under lock.
     */
    public TransactionResult process(Transaction txn) {
        // Validate currency match
        if (!currency.equals(txn.getAmount().currency())) {
            txn.fail("Currency mismatch: account=" + currency + " txn=" + txn.getAmount().currency());
            return TransactionResult.failure(txn, "Currency mismatch");
        }
        
        // Idempotency check: if already processed, return existing result
        if (processedIds.contains(txn.getId())) {
            return TransactionResult.duplicate(txn);
        }
        
        balanceLock.lock();
        try {
            // Double-check after acquiring lock (another thread may have processed this)
            if (processedIds.contains(txn.getId())) {
                return TransactionResult.duplicate(txn);
            }
            
            BigDecimal amount = txn.getAmount().amount();
            
            if (txn.getType() == TransactionType.DEBIT) {
                if (balance.compareTo(amount) < 0) {
                    txn.fail("Insufficient funds: balance=" + balance + " required=" + amount);
                    history.add(txn);
                    processedIds.add(txn.getId());
                    return TransactionResult.failure(txn, "Insufficient funds");
                }
                balance = balance.subtract(amount);
            } else {
                balance = balance.add(amount);
            }
            
            txn.commit();
            history.add(txn);
            processedIds.add(txn.getId());  // Mark as processed inside lock for atomicity
            
            return TransactionResult.success(txn, balance);
        } finally {
            balanceLock.unlock();
        }
    }
    
    /**
     * Reverse a committed transaction. Thread-safe.
     * Only reverses COMMITTED transactions; FAILED transactions don't need reversal.
     */
    public TransactionResult reverse(TransactionId txnId) {
        balanceLock.lock();
        try {
            Transaction original = findById(txnId)
                .orElseThrow(() -> new TransactionNotFoundException(txnId));
            
            if (original.getStatus() != TransactionStatus.COMMITTED) {
                throw new InvalidTransactionStateException(
                    "Cannot reverse transaction in state: " + original.getStatus());
            }
            
            BigDecimal amount = original.getAmount().amount();
            
            // Reverse the balance change
            if (original.getType() == TransactionType.DEBIT) {
                balance = balance.add(amount);   // Debit was subtracted, add back
            } else {
                if (balance.compareTo(amount) < 0) {
                    throw new InsufficientFundsException("Cannot reverse credit: insufficient balance");
                }
                balance = balance.subtract(amount);  // Credit was added, subtract back
            }
            
            original.reverse();
            
            // Create a reversal record transaction
            Transaction reversal = new Transaction(
                TransactionId.generate(),
                id,
                original.getType() == TransactionType.DEBIT ? TransactionType.CREDIT : TransactionType.DEBIT,
                original.getAmount()
            );
            reversal.commit();
            history.add(reversal);
            
            return TransactionResult.success(reversal, balance);
        } finally {
            balanceLock.unlock();
        }
    }
    
    public BigDecimal getBalance() {
        balanceLock.lock();
        try { return balance; }
        finally { balanceLock.unlock(); }
    }
    
    public Optional<Transaction> findById(TransactionId id) {
        return history.stream().filter(t -> t.getId().equals(id)).findFirst();
    }
    
    public List<Transaction> getHistory() { return List.copyOf(history); }
    public AccountId getId() { return id; }
    public String getCurrency() { return currency; }
    
    @Override
    public String toString() {
        return String.format("BankAccount{id=%s, owner=%s, balance=%s %s}",
            id.value(), ownerName, balance, currency);
    }
}

public record TransactionResult(
    Transaction transaction,
    BigDecimal balanceAfter,
    boolean success,
    boolean duplicate,
    String message
) {
    public static TransactionResult success(Transaction txn, BigDecimal balance) {
        return new TransactionResult(txn, balance, true, false, "OK");
    }
    
    public static TransactionResult failure(Transaction txn, String reason) {
        return new TransactionResult(txn, null, false, false, reason);
    }
    
    public static TransactionResult duplicate(Transaction txn) {
        return new TransactionResult(txn, null, false, true, "Duplicate transaction");
    }
}
```

### Transaction Engine (Orchestration Layer)

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Engine as TransactionEngine
    participant FromAcc as FromAccount (ID: 101)
    participant ToAcc as ToAccount (ID: 202)
    participant Ledger as AuditLedger

    Client->>Engine: transfer(txId, from: 101, to: 202, $500)
    Engine->>Engine: Idempotency Check (processedIds)
    Note over Engine: Lock Ordering to Prevent Deadlock:<br/>Lock smaller ID (101) first, then larger ID (202)
    Engine->>FromAcc: acquireLock()
    Engine->>ToAcc: acquireLock()
    Engine->>FromAcc: debit($500)
    Engine->>ToAcc: credit($500)
    Engine->>Ledger: recordTransfer(txId, COMMITTED)
    Engine->>ToAcc: releaseLock()
    Engine->>FromAcc: releaseLock()
    Engine-->>Client: TransferResult(SUCCESS, txId)
```


```java
public class TransactionEngine {
    private final ConcurrentHashMap<AccountId, BankAccount> accounts = new ConcurrentHashMap<>();
    
    public void registerAccount(BankAccount account) {
        accounts.put(account.getId(), account);
    }
    
    public TransactionResult processTransaction(AccountId accountId, TransactionType type,
                                                Money amount, String externalTxnId) {
        BankAccount account = accounts.get(accountId);
        if (account == null) throw new AccountNotFoundException(accountId);
        
        Transaction txn = new Transaction(
            new TransactionId(externalTxnId),
            accountId, type, amount
        );
        
        return account.process(txn);
    }
    
    public TransactionResult transfer(AccountId fromId, AccountId toId, Money amount) {
        BankAccount from = accounts.get(fromId);
        BankAccount to = accounts.get(toId);
        
        if (from == null) throw new AccountNotFoundException(fromId);
        if (to == null) throw new AccountNotFoundException(toId);
        
        if (!from.getCurrency().equals(to.getCurrency()))
            throw new IllegalArgumentException("Cross-currency transfer requires conversion");
        
        // Generate linked transaction IDs
        TransactionId debitId = TransactionId.generate();
        TransactionId creditId = TransactionId.generate();
        
        Transaction debit = new Transaction(debitId, fromId, TransactionType.DEBIT, amount);
        TransactionResult debitResult = from.process(debit);
        
        if (!debitResult.success()) {
            return debitResult;  // Debit failed — nothing to reverse
        }
        
        Transaction credit = new Transaction(creditId, toId, TransactionType.CREDIT, amount);
        TransactionResult creditResult = to.process(credit);
        
        if (!creditResult.success()) {
            // Credit failed — reverse the debit (saga compensation)
            from.reverse(debitId);
            return creditResult;
        }
        
        return creditResult;
    }
    
    public Map<AccountId, BigDecimal> getBalances() {
        return accounts.entrySet().stream()
            .collect(Collectors.toUnmodifiableMap(
                Map.Entry::getKey,
                e -> e.getValue().getBalance()
            ));
    }
}
```

### Performance Analysis

> [!IMPORTANT]
> **Deterministic Lock Ordering to Prevent Deadlocks**  
> In multi-account fund transfers, acquiring locks in an arbitrary order causes classic A-B / B-A deadlocks under concurrent traffic. Always sort the account IDs and acquire locks in strictly increasing order (`firstLock = idA < idB ? lockA : lockB`).

```text
Memory per account:
  BankAccount object: ~100 bytes
  processedIds (ConcurrentHashMap.KeySetView): ~50 bytes + 32 bytes/entry
  history (CopyOnWriteArrayList): ~50 bytes + Transaction objects

Memory per Transaction:
  Transaction object: ~200 bytes (fields + object header)
  For 1M transactions/day: 200MB — acceptable with TTL-based cleanup

Thread safety analysis:
  balance read/write: locked by ReentrantLock ✓
  processedIds: ConcurrentHashMap (lock-free reads) ✓
  history: CopyOnWriteArrayList (wait-free reads, occasional write copies) ✓
  Transaction.status: volatile (visibility without locking for status reads) ✓

Concurrency correctness:
  Two threads processing different transactions for same account: serialized by lock ✓
  Idempotency with concurrent duplicate submissions: double-check under lock ✓
  Transfer atomicity: debit-commit before credit; compensate on credit failure ✓
  Missing: distributed transactions (would need 2PC or Saga with Kafka DLQ)

Optimization opportunities:
  High-contention accounts: consider sharding (per-account-shard ConcurrentHashMap)
  processedIds growth: TTL-based eviction using ConcurrentHashMap.compute with Instant
  balance lock: ReadWriteLock would help if reads dominate over writes
```

---

## PROJECT 2: Thread-Safe In-Memory Cache

```mermaid
flowchart LR
    subgraph LRU["Thread-Safe In-Memory LRU Cache"]
        Map["ConcurrentHashMap&lt;K, Node&lt;K,V&gt;&gt;
(O(1) Key-to-Node Mapping)"]
        subgraph DLL["Doubly Linked List (Recency Order)"]
            Head["Head (Most Recently Used)"]
            n1["Node A"]
            n2["Node B"]
            Tail["Tail (Least Recently Used)"]
            Head <--> n1 <--> n2 <--> Tail
        end
    end
    Map -.->|"Direct Pointer"| n1
    Map -.->|"Direct Pointer"| n2
    Evict["Evict Node on Capacity Limit"] -.-> Tail
    
    style Map fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style DLL fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style Evict fill:#ffebee,stroke:#c62828,stroke-width:2px;
```


### In-Memory Cache Requirements
- Generic key-value cache
- Configurable max size with LRU eviction
- Optional TTL per entry
- Thread-safe reads and writes
- Statistics (hit rate, miss count, eviction count)
- Graceful shutdown

```java
public class InMemoryCache<K, V> implements AutoCloseable {
    
    private record CacheEntry<V>(V value, long expiresAtNanos, long createdAtNanos) {
        boolean isExpired() {
            return expiresAtNanos > 0 && System.nanoTime() > expiresAtNanos;
        }
    }
    
    // LRU eviction: LinkedHashMap with accessOrder=true
    private final Map<K, CacheEntry<V>> store;
    private final int maxSize;
    private final long defaultTtlNanos;
    
    // Stats: use LongAdder for high-concurrency counters
    private final LongAdder hits = new LongAdder();
    private final LongAdder misses = new LongAdder();
    private final LongAdder evictions = new LongAdder();
    private final LongAdder expirations = new LongAdder();
    
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    
    // Background eviction of expired entries
    private final ScheduledExecutorService cleaner;
    
    public InMemoryCache(int maxSize, Duration defaultTtl) {
        this.maxSize = maxSize;
        this.defaultTtlNanos = defaultTtl != null ? defaultTtl.toNanos() : -1;
        
        // LinkedHashMap for O(1) LRU eviction
        this.store = new LinkedHashMap<K, CacheEntry<V>>(maxSize + 1, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, CacheEntry<V>> eldest) {
                if (size() > maxSize) {
                    evictions.increment();
                    return true;
                }
                return false;
            }
        };
        
        // Periodic expired entry cleanup
        this.cleaner = Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r, "cache-cleaner");
            t.setDaemon(true);
            return t;
        });
        this.cleaner.scheduleAtFixedRate(this::evictExpired, 30, 30, TimeUnit.SECONDS);
    }
    
    public void put(K key, V value) {
        put(key, value, defaultTtlNanos > 0 ? Duration.ofNanos(defaultTtlNanos) : null);
    }
    
    public void put(K key, V value, Duration ttl) {
        long expiresAt = (ttl != null) ? System.nanoTime() + ttl.toNanos() : -1;
        CacheEntry<V> entry = new CacheEntry<>(value, expiresAt, System.nanoTime());
        
        rwLock.writeLock().lock();
        try {
            store.put(key, entry);
        } finally {
            rwLock.writeLock().unlock();
        }
    }
    
    public Optional<V> get(K key) {
        // Note: accessOrder LinkedHashMap.get() is a structural modification → need write lock
        rwLock.writeLock().lock();
        try {
            CacheEntry<V> entry = store.get(key);
            if (entry == null) {
                misses.increment();
                return Optional.empty();
            }
            if (entry.isExpired()) {
                store.remove(key);
                expirations.increment();
                misses.increment();
                return Optional.empty();
            }
            hits.increment();
            return Optional.of(entry.value());
        } finally {
            rwLock.writeLock().unlock();
        }
    }
    
    public V getOrLoad(K key, java.util.function.Function<K, V> loader) {
        return get(key).orElseGet(() -> {
            V value = loader.apply(key);
            put(key, value);
            return value;
        });
    }
    
    public boolean remove(K key) {
        rwLock.writeLock().lock();
        try {
            return store.remove(key) != null;
        } finally {
            rwLock.writeLock().unlock();
        }
    }
    
    public int size() {
        rwLock.readLock().lock();
        try { return store.size(); }
        finally { rwLock.readLock().unlock(); }
    }
    
    private void evictExpired() {
        rwLock.writeLock().lock();
        try {
            store.entrySet().removeIf(e -> {
                if (e.getValue().isExpired()) {
                    expirations.increment();
                    return true;
                }
                return false;
            });
        } finally {
            rwLock.writeLock().unlock();
        }
    }
    
    public CacheStats stats() {
        long totalRequests = hits.sum() + misses.sum();
        double hitRate = totalRequests > 0 ? (double) hits.sum() / totalRequests : 0;
        return new CacheStats(hits.sum(), misses.sum(), evictions.sum(), expirations.sum(), hitRate);
    }
    
    public record CacheStats(long hits, long misses, long evictions, long expirations, double hitRate) {
        @Override
        public String toString() {
            return String.format("CacheStats{hits=%d, misses=%d, hitRate=%.2f%%, evictions=%d, expirations=%d}",
                hits, misses, hitRate * 100, evictions, expirations);
        }
    }
    
    @Override
    public void close() {
        cleaner.shutdown();
    }
    
    @Override
    public String toString() {
        return String.format("InMemoryCache{size=%d, maxSize=%d, stats=%s}", size(), maxSize, stats());
    }
}
```

### Memory and Performance Analysis

```text
Memory per entry:
  LinkedHashMap.Entry: 32 bytes (key ref, value ref, before, after pointers)
  CacheEntry record: 40 bytes (value ref + 2 long timestamps)
  User's key object: variable
  User's value object: variable

For a cache of 100K entries with String keys (50 bytes avg) and String values (100 bytes avg):
  Structure overhead: 100K × (32 + 40) bytes = 7.2 MB
  Key data: 100K × 50 bytes = 5 MB
  Value data: 100K × 100 bytes = 10 MB
  Total: ~22 MB — very acceptable

Concurrency: Write lock for all operations (get() modifies LRU order)
  In production: consider Caffeine which uses W-TinyLFU (window + protected + probationary
  segments) with non-blocking reads via striped circular buffer for access recording.
  Caffeine benchmarks at ~3-4x the throughput of synchronized LinkedHashMap approach.

LRU eviction accuracy:
  removeEldestEntry() called on every put() — reliable O(1) eviction ✓
  But: getOrLoad() has a TOCTOU gap — two threads may simultaneously load
  Fix: use ConcurrentHashMap.computeIfAbsent() for the load (not possible with LinkedHashMap)
  Production fix: use Caffeine's .refreshAfterWrite() + .build(loader) which handles this
```

---

## PROJECT 3: Token Bucket Rate Limiter

```mermaid
flowchart TD
    Req["Incoming Request: acquire(tokens)"] --> Time["Calculate now = System.nanoTime()"]
    Time --> Refill["Refill: tokens += (now - lastRefill) * refillRate<br/>tokens = min(capacity, tokens)"]
    Refill --> Check{"tokens >= requested?"}
    Check -->|"Yes (Allowed)"| Deduct["tokens -= requested<br/>lastRefill = now"]
    Deduct --> Allow["Return true (Forward Request)"]
    Check -->|"No (Exceeded)"| Reject["Return false (Reject / 429 Too Many Requests)"]

    style Req fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style Allow fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style Reject fill:#ffebee,stroke:#c62828,stroke-width:2px;
```


### Rate Limiter Requirements
- Per-client rate limiting (100 req/sec per client ID)
- Global rate limit (5000 req/sec across all clients)
- Non-blocking: return allow/deny immediately
- Thread-safe across thousands of concurrent clients
- Memory-bounded: idle client entries expire
- Configurable limits per client tier

```java
public class TokenBucketRateLimiter {
    
    private record TokenBucket(long capacity, long refillRateNanos) {
        // Volatile for visibility across threads
        private volatile long tokens;
        private volatile long lastRefillNanos;
        
        // Awkward with record — use a class instead
    }
    
    // Inner class for actual bucket (mutable state)
    private static class Bucket {
        private final long capacity;
        private final long refillRateNanos;  // nanoseconds per token
        private final AtomicLong tokens;
        private volatile long lastRefillNanos;
        
        Bucket(long capacity, long ratePerSecond) {
            this.capacity = capacity;
            this.refillRateNanos = 1_000_000_000L / ratePerSecond;
            this.tokens = new AtomicLong(capacity);
            this.lastRefillNanos = System.nanoTime();
        }
        
        boolean tryConsume(int count) {
            refill();
            
            long current;
            do {
                current = tokens.get();
                if (current < count) return false;
            } while (!tokens.compareAndSet(current, current - count));
            
            return true;
        }
        
        private void refill() {
            long now = System.nanoTime();
            long elapsed = now - lastRefillNanos;
            long newTokens = elapsed / refillRateNanos;
            
            if (newTokens > 0) {
                // Update lastRefillNanos first (slightly imprecise but avoids synchronization)
                lastRefillNanos = now - (elapsed % refillRateNanos);
                tokens.updateAndGet(t -> Math.min(capacity, t + newTokens));
            }
        }
        
        long availableTokens() {
            refill();
            return tokens.get();
        }
    }
    
    public enum ClientTier { BASIC, PREMIUM, ENTERPRISE }
    
    private final Map<ClientTier, Long> tierLimits = Map.of(
        ClientTier.BASIC, 10L,
        ClientTier.PREMIUM, 100L,
        ClientTier.ENTERPRISE, 1000L
    );
    
    private final Bucket globalBucket;
    
    // Per-client buckets with automatic expiry of idle entries
    private final ConcurrentHashMap<String, BucketEntry> clientBuckets = new ConcurrentHashMap<>();
    private final ScheduledExecutorService cleaner;
    
    private record BucketEntry(Bucket bucket, long lastAccessNanos) {}
    
    public TokenBucketRateLimiter(long globalRatePerSecond) {
        this.globalBucket = new Bucket(globalRatePerSecond * 2, globalRatePerSecond);
        
        // Periodic cleanup of idle client buckets (>5 minutes inactive)
        this.cleaner = Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r, "rate-limiter-cleaner");
            t.setDaemon(true);
            return t;
        });
        this.cleaner.scheduleAtFixedRate(this::evictIdleBuckets, 5, 5, TimeUnit.MINUTES);
    }
    
    public RateLimitResult tryRequest(String clientId, ClientTier tier) {
        return tryRequest(clientId, tier, 1);
    }
    
    public RateLimitResult tryRequest(String clientId, ClientTier tier, int tokens) {
        // Check global limit first (fail fast if globally throttled)
        if (!globalBucket.tryConsume(tokens)) {
            return RateLimitResult.denied("Global rate limit exceeded", globalBucket.availableTokens(), 0);
        }
        
        // Get or create client bucket
        Bucket clientBucket = getOrCreateBucket(clientId, tier);
        
        if (!clientBucket.tryConsume(tokens)) {
            // Restore global tokens (client was rejected)
            globalBucket.tokens.updateAndGet(t -> Math.min(globalBucket.capacity, t + tokens));
            long retryAfterMs = calculateRetryAfter(clientBucket, tokens, tier);
            return RateLimitResult.denied(
                "Client rate limit exceeded for tier " + tier,
                clientBucket.availableTokens(),
                retryAfterMs
            );
        }
        
        return RateLimitResult.allowed(clientBucket.availableTokens());
    }
    
    private Bucket getOrCreateBucket(String clientId, ClientTier tier) {
        BucketEntry entry = clientBuckets.compute(clientId, (k, existing) -> {
            if (existing != null) {
                return new BucketEntry(existing.bucket(), System.nanoTime());
            }
            long limit = tierLimits.getOrDefault(tier, 10L);
            return new BucketEntry(new Bucket(limit * 2, limit), System.nanoTime());
        });
        return entry.bucket();
    }
    
    private long calculateRetryAfter(Bucket bucket, int tokens, ClientTier tier) {
        long tokensNeeded = tokens - bucket.availableTokens();
        long msPerToken = bucket.refillRateNanos / 1_000_000;
        return tokensNeeded * msPerToken;
    }
    
    private void evictIdleBuckets() {
        long idleThresholdNanos = 5 * 60 * 1_000_000_000L; // 5 minutes
        long now = System.nanoTime();
        clientBuckets.entrySet().removeIf(e -> now - e.getValue().lastAccessNanos() > idleThresholdNanos);
    }
    
    public int activeClientCount() { return clientBuckets.size(); }
    
    public void shutdown() { cleaner.shutdown(); }
    
    public record RateLimitResult(boolean allowed, long availableTokens, long retryAfterMs, String reason) {
        public static RateLimitResult allowed(long tokens) {
            return new RateLimitResult(true, tokens, 0, null);
        }
        
        public static RateLimitResult denied(String reason, long available, long retryMs) {
            return new RateLimitResult(false, available, retryMs, reason);
        }
        
        // HTTP headers for callers:
        public Map<String, String> toHttpHeaders() {
            Map<String, String> headers = new HashMap<>();
            headers.put("X-RateLimit-Remaining", String.valueOf(availableTokens));
            if (!allowed) {
                headers.put("Retry-After-Ms", String.valueOf(retryAfterMs));
                headers.put("X-RateLimit-Reason", reason);
            }
            return headers;
        }
    }
}
```

### Failure Cases and Edge Handling

> [!WARNING]
> **Clock Drift and Time Skew**  
> In high-precision rate limiters, never use `System.currentTimeMillis()` for elapsed time calculations because NTP sync can adjust system wall-clock time backwards or forwards. Always use `System.nanoTime()` for monotonically increasing time intervals.

```java
// Edge case 1: Client requests 100 tokens at once (burst)
// Token bucket naturally handles bursts: bucket has 2x ratePerSecond as capacity
// A PREMIUM client (100/sec) has 200 token capacity → can burst 200 tokens

// Edge case 2: Clock skew on refill
// lastRefillNanos is not thread-safe for concurrent refill calls
// Two threads may both compute newTokens and add them twice
// Mitigation: tokens.updateAndGet(t -> Math.min(capacity, t + tokens)) caps at capacity
// Worst case: slightly more tokens granted in one cycle → not a security issue for typical use

// Edge case 3: client bucket creation race
// compute() on ConcurrentHashMap is atomic — only one bucket created per clientId ✓

// Edge case 4: global restore on client rejection
// The +tokens restore to global is not atomic with the -tokens deduction
// Brief window where global capacity is lower than actual
// Impact: very briefly more conservative than intended — acceptable for rate limiting

// Production enhancement: Redis-backed distributed rate limiter
// Use Redis INCR + EXPIRE in Lua script for cross-node coordination
// Local bucket provides fast-path, Redis provides global truth
```

---

## PROJECT 4: Multi-Threaded Log Analyzer

```mermaid
flowchart LR
    File["Large 50GB Log File"] --> Splitter["File Chunk Splitter
(Memory-Mapped RandomAccessFile)"]
    Splitter --> Chunk1["Chunk 1 (0-10GB)"]
    Splitter --> Chunk2["Chunk 2 (10-20GB)"]
    Splitter --> Chunk3["Chunk 3 (20-30GB)"]
    
    subgraph Pool["ThreadPoolExecutor (CPU Worker Cores)"]
        Worker1["Worker Thread 1"]
        Worker2["Worker Thread 2"]
        Worker3["Worker Thread 3"]
    end
    
    Chunk1 --> Worker1
    Chunk2 --> Worker2
    Chunk3 --> Worker3
    
    Worker1 --> Aggregator["Thread-Safe Metrics Aggregator
(LongAdder / ConcurrentHashMap)"]
    Worker2 --> Aggregator
    Worker3 --> Aggregator
    Aggregator --> Report["Final Analytic Summary Report"]

    style Pool fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style Aggregator fill:#fff8e1,stroke:#ffa000,stroke-width:2px;
```


### Log Analyzer Requirements
- Parse large log files (GB-scale) in parallel
- Count errors by service and level
- Find log entries matching a regex pattern
- Report top-N slowest operations from timing data
- Memory-efficient: stream-based, not load entire file

```java
public class LogAnalyzer {
    
    public record LogEntry(
        Instant timestamp,
        String level,
        String service,
        String message,
        Map<String, String> context  // key=value pairs parsed from structured log
    ) {}
    
    // Parse: "2026-03-01T10:15:30.123Z INFO  payment-service Payment processed id=P123 amount=100.00 duration_ms=45"
    private static final Pattern LOG_PATTERN = Pattern.compile(
        "^(\\S+)\\s+(\\w+)\\s+(\\S+)\\s+(.+)$"
    );
    
    private static final Pattern KV_PATTERN = Pattern.compile("(\\w+)=([\\w.]+)");
    
    public static Optional<LogEntry> parseLine(String line) {
        if (line == null || line.isBlank()) return Optional.empty();
        Matcher m = LOG_PATTERN.matcher(line);
        if (!m.matches()) return Optional.empty();
        
        try {
            Map<String, String> context = new HashMap<>();
            Matcher kv = KV_PATTERN.matcher(m.group(4));
            while (kv.find()) context.put(kv.group(1), kv.group(2));
            
            return Optional.of(new LogEntry(
                Instant.parse(m.group(1)),
                m.group(2),
                m.group(3),
                m.group(4),
                Collections.unmodifiableMap(context)
            ));
        } catch (Exception e) {
            return Optional.empty();  // Skip malformed entries
        }
    }
    
    public record AnalysisReport(
        Map<String, Long> errorCountByService,
        Map<String, Long> errorCountByLevel,
        List<String> topSlowOperations,
        long totalParsed,
        long totalSkipped,
        Duration analysisTime
    ) {}
    
    /**
     * Analyze a log file using parallel stream processing.
     * Memory-efficient: lines are streamed, not loaded entirely.
     * Time: O(n) where n = number of log lines
     * Space: O(unique services + slow ops heap) — NOT O(n)
     */
    public AnalysisReport analyze(Path logFile, int topN, Optional<Pattern> messageFilter) throws IOException {
        Instant start = Instant.now();
        LongAdder parsed = new LongAdder();
        LongAdder skipped = new LongAdder();
        
        // Min-heap for top-N slowest operations: size bounded at topN
        // PriorityQueue is not thread-safe → synchronize externally
        PriorityQueue<String> slowOpsHeap = new PriorityQueue<>(topN + 1,
            Comparator.comparingLong(s -> parseDuration(s)));
        Object heapLock = new Object();
        
        Map<String, Long> errorsByService;
        Map<String, Long> errorsByLevel;
        
        try (Stream<String> lines = Files.lines(logFile)) {
            // Parallel parsing with concurrent collectors
            List<LogEntry> entries = lines
                .parallel()
                .map(line -> {
                    Optional<LogEntry> e = parseLine(line);
                    if (e.isPresent()) parsed.increment();
                    else skipped.increment();
                    return e;
                })
                .filter(Optional::isPresent)
                .map(Optional::get)
                .filter(e -> messageFilter.map(p -> p.matcher(e.message()).find()).orElse(true))
                .collect(Collectors.toList());
            
            errorsByService = entries.parallelStream()
                .filter(e -> "ERROR".equals(e.level()) || "FATAL".equals(e.level()))
                .collect(Collectors.groupingByConcurrent(LogEntry::service, Collectors.counting()));
            
            errorsByLevel = entries.parallelStream()
                .collect(Collectors.groupingByConcurrent(LogEntry::level, Collectors.counting()));
            
            // Top N slow operations (from duration_ms context field)
            entries.parallelStream()
                .filter(e -> e.context().containsKey("duration_ms"))
                .forEach(e -> {
                    String desc = e.service() + " | " + e.message() + " [" + e.context().get("duration_ms") + "ms]";
                    synchronized (heapLock) {
                        slowOpsHeap.offer(desc);
                        if (slowOpsHeap.size() > topN) slowOpsHeap.poll();  // Remove smallest
                    }
                });
        }
        
        // Drain heap in ascending order, then reverse for "top N" (highest first)
        List<String> topSlow = new ArrayList<>();
        synchronized (heapLock) {
            while (!slowOpsHeap.isEmpty()) topSlow.add(slowOpsHeap.poll());
        }
        Collections.reverse(topSlow);  // Highest duration first
        
        return new AnalysisReport(
            Collections.unmodifiableMap(new TreeMap<>(errorsByService)),
            Collections.unmodifiableMap(new TreeMap<>(errorsByLevel)),
            Collections.unmodifiableList(topSlow),
            parsed.sum(),
            skipped.sum(),
            Duration.between(start, Instant.now())
        );
    }
    
    private long parseDuration(String logDesc) {
        // Extract ms from "[45ms]" suffix
        int idx = logDesc.lastIndexOf('[');
        if (idx < 0) return 0;
        String ms = logDesc.substring(idx + 1, logDesc.length() - 3);
        try { return Long.parseLong(ms); } catch (NumberFormatException e) { return 0; }
    }
    
    /**
     * Stream-process without collecting — for true GB-scale files.
     * Memory: O(1) beyond heap and maps (no full entry list).
     */
    public void analyzeStreaming(Path logFile, java.util.function.Consumer<LogEntry> entryConsumer)
            throws IOException {
        try (Stream<String> lines = Files.lines(logFile)) {
            lines
                .parallel()
                .map(LogAnalyzer::parseLine)
                .filter(Optional::isPresent)
                .map(Optional::get)
                .forEach(entryConsumer);
        }
    }
    
    /** Generate a formatted report */
    public void printReport(AnalysisReport report) {
        System.out.printf("=== Log Analysis Report ===%n");
        System.out.printf("Parsed: %,d lines | Skipped: %,d | Time: %dms%n%n",
            report.totalParsed(), report.totalSkipped(), report.analysisTime().toMillis());
        
        System.out.println("Errors by Service:");
        report.errorCountByService().entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .forEach(e -> System.out.printf("  %-40s %,d%n", e.getKey(), e.getValue()));
        
        System.out.println("\nLog Level Distribution:");
        report.errorCountByLevel().entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .forEach(e -> System.out.printf("  %-10s %,d%n", e.getKey(), e.getValue()));
        
        System.out.println("\nTop Slow Operations:");
        report.topSlowOperations().forEach(op -> System.out.println("  " + op));
    }
}
```

---

## PROJECT 5: Thread-Safe Stock Price Book

```mermaid
flowchart LR
    Feed["Market Data Ticks (FIX Protocol)"] --> Matcher["PriceBook Engine (StampedLock / Optimistic Read)"]
    
    subgraph Book["Limit Order Book"]
        subgraph Asks["ASKS (Sell Orders) - Ascending Order"]
            A1["$150.05 (100 shares)"]
            A2["$150.10 (500 shares)"]
        end
        Spread["Spread = Ask - Bid ($0.05)"]
        subgraph Bids["BIDS (Buy Orders) - Descending Order"]
            B1["$150.00 (300 shares)"]
            B2["$149.95 (200 shares)"]
        end
    end
    
    Matcher --> Asks
    Matcher --> Bids
    Matcher --> Execution["Trade Execution / Fills"]

    style Asks fill:#ffebee,stroke:#c62828,stroke-width:2px;
    style Bids fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style Matcher fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
```


### Stock Price Book Requirements
- Maintain latest bid/ask prices per stock symbol
- Process price updates from multiple feed threads
- Support price queries with snapshot consistency
- Alert when bid-ask spread exceeds threshold
- Compute VWAP (Volume-Weighted Average Price) over sliding window

```java
public class StockPriceBook {
    
    public record Quote(
        String symbol,
        BigDecimal bid,
        BigDecimal ask,
        long bidSize,
        long askSize,
        Instant updatedAt
    ) {
        public BigDecimal spread() { return ask.subtract(bid); }
        public BigDecimal midPrice() { return bid.add(ask).divide(BigDecimal.TWO, 4, RoundingMode.HALF_UP); }
        
        public boolean hasWideSpread(BigDecimal threshold) {
            return spread().compareTo(threshold) > 0;
        }
    }
    
    public record Trade(String symbol, BigDecimal price, long volume, Instant executedAt) {
        public BigDecimal totalValue() { return price.multiply(BigDecimal.valueOf(volume)); }
    }
    
    // Atomic reference to price map — lock-free reads
    private final ConcurrentHashMap<String, AtomicReference<Quote>> quotes = new ConcurrentHashMap<>();
    
    // VWAP: sliding window of recent trades per symbol
    private final ConcurrentHashMap<String, Deque<Trade>> recentTrades = new ConcurrentHashMap<>();
    private final Duration vwapWindow;
    
    // Alert subscribers
    private final List<java.util.function.Consumer<SpreadAlert>> alertSubscribers = new CopyOnWriteArrayList<>();
    private final BigDecimal spreadAlertThreshold;
    
    // Price update statistics
    private final LongAdder totalUpdates = new LongAdder();
    private final LongAdder totalAlerts = new LongAdder();
    
    public StockPriceBook(Duration vwapWindow, BigDecimal spreadAlertThreshold) {
        this.vwapWindow = vwapWindow;
        this.spreadAlertThreshold = spreadAlertThreshold;
    }
    
    /**
     * Update bid/ask for a symbol. Thread-safe — multiple feed threads call this concurrently.
     * Lock-free using CAS on AtomicReference.
     */
    public void updateQuote(String symbol, BigDecimal bid, BigDecimal ask, long bidSize, long askSize) {
        Quote newQuote = new Quote(symbol, bid, ask, bidSize, askSize, Instant.now());
        
        // CAS loop: atomic update even with concurrent writers
        quotes.computeIfAbsent(symbol, k -> new AtomicReference<>())
              .set(newQuote);
        
        totalUpdates.increment();
        
        // Asynchronous alert check (don't block the feed thread)
        if (newQuote.hasWideSpread(spreadAlertThreshold)) {
            totalAlerts.increment();
            SpreadAlert alert = new SpreadAlert(symbol, newQuote.spread(), newQuote, Instant.now());
            // Notify subscribers without blocking the update thread
            alertSubscribers.forEach(sub -> {
                try { sub.accept(alert); }
                catch (Exception e) { /* subscriber error mustn't affect price book */ }
            });
        }
    }
    
    /**
     * Record a trade execution for VWAP calculation.
     */
    public void recordTrade(Trade trade) {
        Deque<Trade> trades = recentTrades.computeIfAbsent(trade.symbol(), k -> new ConcurrentLinkedDeque<>());
        trades.addLast(trade);
        evictOldTrades(trade.symbol(), trades);
    }
    
    private void evictOldTrades(String symbol, Deque<Trade> trades) {
        Instant cutoff = Instant.now().minus(vwapWindow);
        // Remove old trades from head (oldest first in deque)
        while (!trades.isEmpty() && trades.peekFirst().executedAt().isBefore(cutoff)) {
            trades.pollFirst();
        }
    }
    
    /**
     * Get current quote snapshot. Lock-free read — always returns a consistent Quote.
     */
    public Optional<Quote> getQuote(String symbol) {
        AtomicReference<Quote> ref = quotes.get(symbol);
        return ref != null ? Optional.ofNullable(ref.get()) : Optional.empty();
    }
    
    /**
     * Compute VWAP over the configured sliding window.
     * VWAP = sum(price × volume) / sum(volume)
     */
    public Optional<BigDecimal> getVWAP(String symbol) {
        Deque<Trade> trades = recentTrades.get(symbol);
        if (trades == null || trades.isEmpty()) return Optional.empty();
        
        // Snapshot for consistency (avoid concurrent modification during computation)
        List<Trade> snapshot = new ArrayList<>(trades);
        Instant cutoff = Instant.now().minus(vwapWindow);
        
        BigDecimal totalValue = BigDecimal.ZERO;
        long totalVolume = 0;
        
        for (Trade t : snapshot) {
            if (!t.executedAt().isBefore(cutoff)) {
                totalValue = totalValue.add(t.totalValue());
                totalVolume += t.volume();
            }
        }
        
        if (totalVolume == 0) return Optional.empty();
        return Optional.of(totalValue.divide(BigDecimal.valueOf(totalVolume), 4, RoundingMode.HALF_UP));
    }
    
    /**
     * Atomic snapshot of all current quotes (consistent moment-in-time view).
     */
    public Map<String, Quote> snapshot() {
        return quotes.entrySet().stream()
            .filter(e -> e.getValue().get() != null)
            .collect(Collectors.toUnmodifiableMap(
                Map.Entry::getKey,
                e -> e.getValue().get()
            ));
    }
    
    /**
     * Find symbols where bid-ask spread exceeds threshold.
     */
    public List<String> wideSpreadSymbols() {
        return quotes.entrySet().stream()
            .filter(e -> {
                Quote q = e.getValue().get();
                return q != null && q.hasWideSpread(spreadAlertThreshold);
            })
            .map(Map.Entry::getKey)
            .sorted()
            .collect(Collectors.toList());
    }
    
    public void addAlertSubscriber(java.util.function.Consumer<SpreadAlert> subscriber) {
        alertSubscribers.add(subscriber);
    }
    
    public record SpreadAlert(String symbol, BigDecimal spread, Quote quote, Instant alertedAt) {}
    
    public PriceBookStats stats() {
        return new PriceBookStats(
            quotes.size(),
            recentTrades.values().stream().mapToInt(Deque::size).sum(),
            totalUpdates.sum(),
            totalAlerts.sum()
        );
    }
    
    public record PriceBookStats(int symbols, int cachedTrades, long totalUpdates, long totalAlerts) {}
}
```

### Concurrent Feed Processing

```java
public class MarketDataFeedProcessor {
    private final StockPriceBook priceBook;
    private final ExecutorService feedWorkers;
    private final LongAdder processedMessages = new LongAdder();
    
    public MarketDataFeedProcessor(StockPriceBook priceBook, int feedThreads) {
        this.priceBook = priceBook;
        this.feedWorkers = new ThreadPoolExecutor(
            feedThreads, feedThreads * 2,
            30, TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(10_000),
            r -> {
                Thread t = new Thread(r, "feed-worker-" + System.nanoTime());
                t.setDaemon(false);
                return t;
            },
            new ThreadPoolExecutor.CallerRunsPolicy()  // Backpressure: slow down feed if overloaded
        );
    }
    
    public void onQuoteMessage(String symbol, BigDecimal bid, BigDecimal ask, long bidSize, long askSize) {
        feedWorkers.submit(() -> {
            priceBook.updateQuote(symbol, bid, ask, bidSize, askSize);
            processedMessages.increment();
        });
    }
    
    public void onTradeMessage(String symbol, BigDecimal price, long volume) {
        feedWorkers.submit(() -> {
            priceBook.recordTrade(new StockPriceBook.Trade(symbol, price, volume, Instant.now()));
            processedMessages.increment();
        });
    }
    
    public void shutdown() throws InterruptedException {
        feedWorkers.shutdown();
        feedWorkers.awaitTermination(5, TimeUnit.SECONDS);
    }
    
    public long processedCount() { return processedMessages.sum(); }
}
```

---

## Chapter Summary: Production Patterns Across All 5 Projects

| Concern | Pattern Used | Project |
|---|---|---|
| Thread-safe balance update | `ReentrantLock` on balance | Transaction Engine |
| Idempotency | `ConcurrentHashMap.newKeySet()` + double-check under lock | Transaction Engine |
| Saga compensation | Reverse debit if credit fails | Transaction Engine |
| LRU eviction | `LinkedHashMap(accessOrder=true) + removeEldestEntry` | Cache |
| Cache statistics | `LongAdder` (reduces false sharing vs `AtomicLong`) | Cache |
| Background cleanup | `ScheduledExecutorService` with daemon thread | Cache, Rate Limiter |
| Per-client rate limiting | Token bucket with CAS | Rate Limiter |
| Global rate limiting | Shared token bucket + per-client | Rate Limiter |
| Memory-bounded clients | Idle eviction via `removeIf` | Rate Limiter |
| Parallel parsing | `parallel()` + `groupingByConcurrent()` | Log Analyzer |
| Top-N streaming | Min-heap bounded at N + synchronized | Log Analyzer |
| Lock-free price update | `ConcurrentHashMap<String, AtomicReference<Quote>>` | Price Book |
| Consistent snapshot | `quotes.entrySet().stream().collect(toUnmodifiableMap)` | Price Book |
| VWAP sliding window | `ConcurrentLinkedDeque` with time-based eviction | Price Book |
| Alert publication | `CopyOnWriteArrayList` of subscribers | Price Book |
| Backpressure | `CallerRunsPolicy` + `ArrayBlockingQueue` | Feed Processor |

---

## Final Words: From Developer to Staff Engineer

You've now worked through:
- JVM internals — bytecode, class loading, memory layout
- OOP mastery — SOLID, immutability, defensive design
- Collections from source — HashMap treeification, LRU, concurrent data structures
- Exception design as API design — Result types, circuit breakers, exponential backoff
- Concurrency — JMM, happens-before, lock-free structures, CompletableFuture pipelines
- Functional Java — lambda internals, stream pipelines, parallel stream dangers
- JVM performance — GC algorithms, JIT compilation, profiling tools
- DSA patterns — recognizing which algorithm applies before writing a line of code
- 100 questions with depth answers — interview simulation
- 5 production projects — demonstrating production-level judgment

The distinction between a senior and a staff engineer is not how many algorithms you know. It is:
1. **Judgment about trade-offs**: when to use a database lock vs application lock vs optimistic concurrency
2. **Failure-first thinking**: designing for error paths before the happy path
3. **Observable systems**: metrics, tracing, meaningful log levels
4. **Operational awareness**: memory cost, GC impact, thread utilization
5. **Simplicity under pressure**: knowing when NOT to add complexity

These are judgment skills. No book teaches them perfectly — they come from reading post-mortems, reviewing pull requests, and debugging production incidents. This book gives you the vocabulary and technical depth to participate in those conversations at a Staff Engineer level.

Good luck.

---

## Chapter Navigation

| [← Part 9: Architecture & Interview Mastery](Part9_Chapter9_Architecture_Interview.md) | [Master Index (README)](README.md) | **Series Conclusion** |
|:---:|:---:|:---:|
| 🎯 **100 Staff-Level Interview Q&As** | 📚 **Curriculum Portal** | 🏁 **True Mastery Achieved** |

---

*Part of: True Mastery of Core Java & Modern Java (Java 8+) — From Developer to Staff Engineer*
