## 7.1 Simple Transaction Models

### What a Transaction Is

A transaction is a sequence of database operations that together form a single logical unit of work. The key idea is that these operations either all succeed together or all fail together. There is no halfway.

The most classic example is a bank transfer. Suppose Sonam wants to transfer Nu. 5,000 from her savings account to Karma's account.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 5000 WHERE account_id = 'S001';
UPDATE accounts SET balance = balance + 5000 WHERE account_id = 'K001';
COMMIT;
```

These two UPDATE statements are not independent operations. They are two halves of one atomic fact: money left one account and arrived in another. If the first update succeeds but the system crashes before the second, Nu. 5,000 has vanished from the database. Transactions prevent exactly this situation.

### Transaction States

A transaction moves through a series of states during its lifetime.

**Active** is the initial state. The transaction is executing its operations.

**Partially committed** means the last operation has executed but the changes have not yet been permanently written to disk.

**Committed** means all changes have been permanently saved. The transaction is complete and its effects are durable.

**Failed** means a normal execution can no longer proceed, perhaps due to an error or a system crash.

**Aborted** means the transaction has been rolled back and the database has been restored to the state it was in before the transaction began.

```
Active → Partially Committed → Committed
  ↓                ↓
Failed  →       Aborted
```

Once a transaction reaches the committed state, its changes are permanent. Once it reaches the aborted state, it is as if the transaction never happened.

### COMMIT and ROLLBACK

These two commands are the bookends of every transaction.

`COMMIT` tells the database that all operations in the current transaction have completed successfully and the changes should be made permanent.

`ROLLBACK` tells the database to undo all operations in the current transaction and restore the database to its state before the transaction started.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 5000 WHERE account_id = 'S001';
-- Suppose we detect an error here
ROLLBACK;
-- The deduction never happened
```

---

## 7.2 Transaction Atomicity, Isolation and Durability

These three properties, together with Consistency, form the ACID guarantees that every reliable database system must provide.

### Atomicity

Atomicity means a transaction is treated as an indivisible unit. Either every operation inside the transaction succeeds and is committed, or none of them take effect.

Think of it as all-or-nothing. The bank transfer either moves Nu. 5,000 from Sonam to Karma in full, or neither account is touched at all.

The database achieves atomicity through logging. Before making any change, the database writes a record of what the change will be (and what the old value was) to a log file. If the system crashes mid-transaction, the database uses the log to undo any partial changes during recovery.

### Isolation

Isolation means that even though many transactions may be running at the same time, each transaction appears to execute as if it were the only one running. Intermediate states of a transaction are invisible to other transactions.

Consider what happens without isolation. Karma checks her account balance and sees Nu. 10,000. At that exact moment, Sonam's transfer is halfway through: Sonam's account has been debited but Karma's has not yet been credited. Karma's balance check reads an inconsistent state.

Isolation prevents this by ensuring that Karma's query either sees the state before the transfer started or after it fully completes. Never the in-between state.

### Consistency

Consistency means a transaction brings the database from one valid state to another valid state. All integrity constraints, rules, and relationships that held before the transaction must still hold after it.

If a constraint says that account balances cannot be negative, no transaction should be allowed to leave a negative balance. Consistency is partly the database's job (enforcing constraints) and partly the application developer's job (writing transactions that maintain logical correctness).

### Durability

Durability means once a transaction has been committed, its changes are permanent. Even if the power goes out, the operating system crashes, or the hardware fails immediately after the COMMIT, the committed data will still be there when the system comes back up.

Durability is achieved by writing committed changes to non-volatile storage (disk) and maintaining write-ahead logs that can be replayed to reconstruct committed state after a crash.

### The ACID Summary

| Property | Meaning | How It Is Achieved |
|---|---|---|
| Atomicity | All or nothing | Logging and rollback |
| Consistency | Valid state to valid state | Constraints and application logic |
| Isolation | Transactions do not interfere | Concurrency control protocols |
| Durability | Committed changes survive crashes | Write-ahead logging and disk writes |

---

## 7.3 Transaction Isolation Levels

Full isolation is expensive. Ensuring that every transaction sees a perfectly consistent view of the data requires a lot of coordination between concurrent transactions. For some applications, a weaker guarantee is acceptable in exchange for better performance.

SQL defines four isolation levels, each allowing progressively more concurrency in exchange for progressively weaker consistency guarantees.

### The Problems That Can Occur Without Full Isolation

**Dirty Read** happens when a transaction reads data that another transaction has modified but not yet committed. If the other transaction later rolls back, the first transaction was working with data that never officially existed.

```
Transaction T1: UPDATE salary SET amount = 80000 WHERE emp_id = 1;
Transaction T2: SELECT amount FROM salary WHERE emp_id = 1; -- reads 80000
Transaction T1: ROLLBACK; -- amount goes back to 70000
-- T2 read a value that was never committed
```

**Non-repeatable Read** happens when a transaction reads the same row twice and gets different values because another transaction modified and committed that row in between.

```
T1: SELECT balance FROM account WHERE id = 1; -- reads 10000
T2: UPDATE account SET balance = 8000 WHERE id = 1; COMMIT;
T1: SELECT balance FROM account WHERE id = 1; -- reads 8000
-- T1 got different values for the same row in the same transaction
```

**Phantom Read** happens when a transaction executes the same query twice and the second time returns rows that did not exist during the first execution, because another transaction inserted new rows in between.

```
T1: SELECT * FROM orders WHERE amount > 1000; -- returns 5 rows
T2: INSERT INTO orders VALUES (new high-value order); COMMIT;
T1: SELECT * FROM orders WHERE amount > 1000; -- returns 6 rows
-- A new "phantom" row appeared
```

### The Four Isolation Levels

**Read Uncommitted** is the loosest level. A transaction can read data that other transactions have modified but not yet committed. Dirty reads are possible. This is rarely used in practice.

**Read Committed** prevents dirty reads. A transaction only reads data that has been committed by other transactions. This is the default in PostgreSQL and Oracle. Non-repeatable reads and phantom reads are still possible.

**Repeatable Read** prevents dirty reads and non-repeatable reads. Once a transaction reads a row, that row will not change for the duration of the transaction even if another transaction commits changes to it. Phantom reads are still possible. This is the default in MySQL.

**Serializable** is the strictest level. All three problems are prevented. Transactions execute as if they were run one after the other, even though they may actually run concurrently. This provides the strongest consistency but the most coordination overhead.

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN;
-- Your queries here
COMMIT;
```

### Isolation Level Comparison

| Isolation Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible |
| Serializable | Prevented | Prevented | Prevented |

Choosing the right isolation level is a judgement call. A stock trading system needs Serializable. A dashboard showing approximate user counts can comfortably use Read Committed.

---

## 7.4 Serializability

Serializability is the formal correctness criterion for concurrent transaction execution. It answers the question: when multiple transactions run at the same time, how do we know the result is correct?

### The Core Idea

A schedule is the order in which operations from multiple transactions are interleaved and executed. A schedule is **serializable** if its result is equivalent to some serial schedule, meaning some ordering where transactions run one completely after another with no interleaving.

Serial execution is always correct because transactions do not interfere with each other at all. If we can prove that a concurrent schedule produces the same result as some serial ordering, that concurrent schedule is also correct.

### A Practical Example

Suppose two transactions are running simultaneously:

**Transaction T1:** Transfer Nu. 5,000 from Account A to Account B.
**Transaction T2:** Calculate the total balance across Account A and Account B.

Account A starts with Nu. 10,000 and Account B starts with Nu. 8,000. The total should be Nu. 18,000.

**Bad interleaving (not serializable):**

```
T2: Read Account A    → sees 10,000
T1: Deduct 5,000 from A → A is now 5,000
T1: Add 5,000 to B   → B is now 13,000
T1: COMMIT
T2: Read Account B   → sees 13,000
T2: Total = 10,000 + 13,000 = 23,000  ← WRONG
```

T2 read Account A before the transfer and Account B after. It saw an inconsistent snapshot and computed a wrong total that does not match any valid state of the database.

**Good interleaving (serializable):**

Both reads from T2 happen either before T1 starts or after T1 commits. Either way, T2 sees a consistent state and computes Nu. 18,000.

### Conflict Serializability

Two operations conflict if they access the same data item and at least one of them is a write. Conflicting operations from different transactions cannot be swapped without potentially changing the result.

A schedule is **conflict serializable** if you can transform it into a serial schedule by swapping non-conflicting operations. In practice, databases check for conflict serializability using precedence graphs (also called serialization graphs).

In a precedence graph, each transaction is a node. A directed edge from T1 to T2 means T1 must come before T2 in the equivalent serial schedule (because they have a conflicting operation and T1's version runs first). If the graph has no cycles, the schedule is conflict serializable.

---

## 7.5 Lock-Based Protocols

The most widely used method for achieving isolation and serializability is locking. Before a transaction reads or writes a data item, it must acquire a lock on it. Other transactions that need conflicting access must wait.

### Shared and Exclusive Locks

**Shared lock (S-lock):** Allows a transaction to read a data item. Multiple transactions can hold shared locks on the same item simultaneously. Reading the same data from multiple places at once causes no conflict.

**Exclusive lock (X-lock):** Allows a transaction to write (modify) a data item. Only one transaction can hold an exclusive lock on an item at a time. No other transaction can hold any lock (shared or exclusive) on that item simultaneously.

```
Lock compatibility:
            S-lock held    X-lock held
Request S   Compatible     Wait
Request X   Wait           Wait
```

### Two-Phase Locking (2PL)

Two-phase locking is the standard protocol that guarantees conflict serializability. It has two phases:

**Growing phase:** The transaction may acquire new locks but cannot release any.

**Shrinking phase:** The transaction may release locks but cannot acquire any new ones.

The point where a transaction switches from growing to shrinking is called the lock point.

```
Growing phase:          Shrinking phase:
Acquire S(A)            Release S(A)
Acquire X(B)            Release X(B)
Acquire S(C)            Release S(C)
       ↑
   Lock point
```

By following this protocol, the database guarantees that the interleaved execution of transactions is equivalent to some serial order.

**Strict 2PL** is a common variant where all locks are held until the transaction commits or aborts. This prevents cascading rollbacks, where one transaction's abort forces other transactions to also abort.

### A Locking Example with Multiple Users

Imagine two students, Sonam and Karma, registering for the last available seat in CS301 at the same time.

```
T1 (Sonam registering):          T2 (Karma registering):
Lock(CS301_seats) in X mode      -- Must wait, T1 holds X lock
Read seats = 1
Deduct: seats = 0
Write seats = 0
COMMIT and release lock
                                 Lock(CS301_seats) in X mode -- now acquired
                                 Read seats = 0
                                 0 seats available, reject registration
                                 ROLLBACK and release lock
```

Without locking, both transactions might read 1 seat available, both subtract one, and both succeed. The seat count would become -1, or one student would be enrolled without a seat. Locking prevents this completely.

---

## 7.6 Deadlock Handling

Locking prevents data corruption, but it introduces a new problem: deadlock. A deadlock occurs when two or more transactions are each waiting for a lock held by one of the others, and none can proceed.

### A Classic Deadlock

```
T1: Lock(Account A) in X mode   -- success
T2: Lock(Account B) in X mode   -- success
T1: Request Lock(Account B)     -- must wait, T2 holds it
T2: Request Lock(Account A)     -- must wait, T1 holds it
Both are waiting forever        -- DEADLOCK
```

T1 is waiting for T2. T2 is waiting for T1. Neither can move forward. The database would hang indefinitely without intervention.

### Deadlock Detection

The database maintains a wait-for graph where each node is an active transaction and a directed edge from T1 to T2 means T1 is waiting for a lock held by T2. A deadlock exists if and only if there is a cycle in this graph.

```
Wait-for graph showing deadlock:
T1 → T2 → T3 → T1  (cycle = deadlock)
```

When a cycle is detected, the database chooses a victim transaction to abort. The victim is typically the transaction that has done the least work so far, making it cheapest to undo. After the victim is aborted and its locks are released, the other transactions in the cycle can proceed.

### Deadlock Prevention

An alternative to detecting deadlocks after they happen is preventing them from occurring in the first place. Two timestamp-based schemes are commonly used.

**Wait-Die:** If an older transaction requests a lock held by a younger transaction, it waits. If a younger transaction requests a lock held by an older transaction, it dies (aborts and restarts with its original timestamp). Older transactions are never aborted by younger ones.

**Wound-Wait:** If an older transaction requests a lock held by a younger transaction, it wounds (forces the abort of) the younger transaction. If a younger transaction requests a lock held by an older transaction, it waits. Younger transactions are never allowed to block older ones.

Both schemes prevent deadlocks because they ensure a consistent ordering of transactions. Cycles cannot form if waiting always goes in one direction.

### Deadlock Timeout

The simplest approach is a timeout: if a transaction has been waiting for a lock for longer than a threshold (say, 30 seconds), it is automatically aborted and restarted. This is easy to implement but can abort transactions that were not actually deadlocked, just waiting for a slow transaction.

---

## 7.7 Concurrency Control Mechanisms

Beyond basic locking, databases use several more sophisticated techniques to achieve high concurrency without sacrificing correctness.

### Multiple Granularity Locking

So far, locking has been discussed at the level of individual rows or items. In practice, locking granularity matters enormously for performance.

Locking individual rows gives maximum concurrency (many transactions can work on different rows simultaneously) but creates enormous overhead if a transaction needs to lock millions of rows.

Locking entire tables is simple but kills concurrency.

Multiple granularity locking allows transactions to lock at different levels: database, table, page (block), or row. To make this work safely, an additional lock type called an intention lock is used.

**Intention Shared (IS):** Signals that the transaction intends to acquire shared locks on some items below this level.

**Intention Exclusive (IX):** Signals that the transaction intends to acquire exclusive locks on some items below this level.

**Shared Intention Exclusive (SIX):** The transaction holds a shared lock on this node and intends to acquire exclusive locks on some items below.

Before locking a fine-grained item (like a row), a transaction places intention locks on all ancestors in the hierarchy (database → table → page → row). This allows the database to quickly detect conflicts at higher levels without scanning every row-level lock.

### Timestamp-Based Protocols

Instead of using locks, timestamp-based concurrency control assigns each transaction a unique timestamp when it starts. This timestamp determines the transaction's priority and defines the correct serial order.

Each data item tracks two timestamps: the timestamp of the last transaction that read it (read timestamp) and the timestamp of the last transaction that wrote it (write timestamp).

When a transaction requests an operation, the database checks whether that operation is consistent with the timestamps. If a younger transaction has already read or written a data item, an older transaction cannot modify it without violating the serial order implied by timestamps.

Timestamp-based protocols are optimistic in the sense that they do not use locks and allow high concurrency. The cost is that transactions may need to be aborted and restarted more frequently when conflicts are detected.

### Optimistic Concurrency Control

Optimistic concurrency control is based on the observation that in many real workloads, conflicts between transactions are rare. Rather than pessimistically acquiring locks before every operation, transactions proceed without any locking and check for conflicts only at commit time.

Each transaction goes through three phases:

**Read phase:** The transaction executes all its reads and writes on private copies of the data. No changes are yet applied to the actual database.

**Validation phase:** At commit time, the transaction checks whether any of the data it read has been modified by another transaction that committed after this transaction started. If a conflict exists, the transaction is aborted and restarted.

**Write phase:** If validation passes, the changes are written to the database.

Optimistic control performs very well when conflicts are rare. It performs poorly when many transactions compete for the same data, because many aborts and restarts occur.

### Multiversion Concurrency Control (MVCC)

MVCC is the approach used by PostgreSQL, Oracle, and many other modern databases. The key idea is that instead of making readers wait for writers and writers wait for readers, the database maintains multiple versions of each data item.

When a transaction writes a data item, it creates a new version rather than overwriting the old one. Read operations always read the most recent version that was committed before the transaction started. This means readers never block writers and writers never block readers.

```
Account A versions:
Version 1: balance=10000, committed at time 100
Version 2: balance=5000, committed at time 200

Transaction T3 started at time 150:
T3 reads Account A → sees Version 1 (balance=10000)
because Version 2 was committed after T3 started
```

MVCC provides each transaction with a consistent snapshot of the database as it existed when the transaction began. This is why it is sometimes described as snapshot isolation.

Old versions are eventually cleaned up by a background process (called vacuum in PostgreSQL) once no active transaction needs them anymore.

---

## 7.8 Recovery Algorithms

No matter how carefully a database is designed, things go wrong. A disk fails, the power cuts out, a transaction aborts halfway through, or a software bug causes unexpected behaviour. The recovery system ensures the database can always be restored to a consistent, correct state.

### Types of Failures

**Transaction failure** occurs when a transaction cannot complete normally, either because of a logical error (like trying to debit more money than exists) or an internal error (like a division by zero). The transaction is rolled back.

**System crash** occurs when the database software or the operating system fails unexpectedly. The contents of main memory are lost, but data that was written to disk before the crash survives.

**Disk failure** occurs when the storage medium itself is damaged and data is permanently lost from disk. This requires backup and archival recovery.

### Write-Ahead Logging (WAL)

Write-ahead logging is the foundation of almost all database recovery systems. The rule is simple: before any change is written to the database on disk, a log record describing that change must be written to the log file on disk first.

The log is a sequential record of all changes made by all transactions. Each log record contains the transaction ID, the data item being modified, the old value (before the change), and the new value (after the change).

```
Log record format:
[LSN, TransactionID, DataItem, OldValue, NewValue, PrevLSN]

Example log:
[001, T1, AccountA, 10000, 5000, null]
[002, T1, AccountB, 8000, 13000, 001]
[003, T1, COMMIT, null, null, 002]
```

LSN stands for Log Sequence Number, a unique identifier for each log record that allows them to be ordered and replayed.

Because the log is written before the data, the database can always reconstruct what happened by reading the log, even if the main database files are in a partially updated state.

### ARIES Recovery Algorithm

ARIES (Algorithm for Recovery and Isolation Exploiting Semantics) is the standard recovery algorithm used by most major database systems. It works in three phases.

**Phase 1: Analysis**

The database scans the log forward from the last checkpoint. A checkpoint is a point in time where the database wrote all dirty (modified but not yet disk-written) pages to disk and recorded the state of all active transactions. The analysis phase determines which transactions were active at the time of the crash and which pages may need to be redone.

**Phase 2: Redo**

The database replays all logged changes in order from the start of the analysis point, regardless of whether the transaction committed or not. This brings the database back to exactly the state it was in at the moment of the crash, including all uncommitted changes.

The reason uncommitted changes are also redone is that the log records are already on disk and the changes may have been partially written to the data pages before the crash. Redo makes the state consistent with the log.

**Phase 3: Undo**

The database then undoes the effects of all transactions that were active (had not yet committed) at the time of the crash. It scans the log backwards, using the old values recorded in each log record to reverse the changes.

```
System crash at time T:

Analysis:  → Identify active transactions at crash
Redo:      → Replay all log records forward
Undo:      → Reverse uncommitted transactions backward
Result:    → Database reflects all committed work, none of the uncommitted work
```

### Checkpointing

A checkpoint is a snapshot that the database takes periodically to limit how far back the log needs to be replayed during recovery. Without checkpoints, a crash recovery might need to replay the entire history of the log, which could be days or weeks long.

During a checkpoint, the database writes all dirty pages to disk and records a checkpoint record in the log. Recovery only needs to go back to the most recent checkpoint, dramatically reducing recovery time.

```sql
-- In PostgreSQL, checkpoints happen automatically based on configuration
-- You can also force one manually:
CHECKPOINT;
```

### Transaction Rollback

When a transaction is explicitly rolled back (either by the user or due to an error), the database uses the log to undo that transaction's changes. It follows the log records for that transaction backwards, using the old values to restore each modified data item.

The undo process itself generates new log records (called compensation log records or CLRs) so that if the system crashes during the rollback, the undo work that has already been done is not repeated.

---

## 7.10 Remote Backup Systems

A single database server, no matter how well designed, is a single point of failure. If the data centre floods, catches fire, or loses power for an extended period, the database is unavailable and possibly destroyed. Remote backup systems address this by maintaining copies of the database at geographically separate locations.

### The Basic Architecture

A remote backup system has a primary site where normal database operations happen and one or more remote backup sites that maintain synchronized copies of the primary.

```
Primary Site (Bhutan)          Remote Backup Site (India)
┌──────────────┐               ┌──────────────────────┐
│  Live DB     │  Log shipping │  Backup DB           │
│  Processes   │ ─────────────►│  (hot standby)       │
│  all writes  │               │  Replays logs        │
└──────────────┘               └──────────────────────┘
```

### Log Shipping

The most common approach to keeping the backup site synchronized is log shipping. The primary site sends its log records to the backup site continuously (or at regular intervals). The backup site replays these log records to apply the same changes to its copy of the database.

The lag between the primary and backup determines how much data could be lost in the event of a primary failure. A system that ships logs every second might lose up to one second of transactions. A system that ships logs every hour might lose up to one hour of transactions.

### Hot Standby vs Warm Standby

A **hot standby** is a backup server that is always running and continuously applying log records from the primary. It can take over within seconds of a primary failure. Some systems allow the hot standby to serve read-only queries, spreading the read load across both servers.

A **warm standby** is a backup server that receives log shipments but applies them in batches rather than continuously. Failover takes longer (minutes rather than seconds) because the standby needs to catch up before it can take over.

A **cold standby** keeps backups on disk but does not have a running database instance. Failover requires starting the database, restoring from backup, and replaying logs. This can take hours but is the cheapest option.

### Recovery Time Objective and Recovery Point Objective

Two metrics define what a backup strategy needs to achieve.

**Recovery Point Objective (RPO)** is the maximum acceptable amount of data loss measured in time. An RPO of zero means no data loss is acceptable (synchronous replication is needed). An RPO of one hour means the business can tolerate losing up to one hour of transactions.

**Recovery Time Objective (RTO)** is the maximum acceptable time for the database to be unavailable after a failure. An RTO of five minutes means the system must be back online within five minutes.

These objectives drive architectural decisions. A financial trading system might need RPO = 0 and RTO = 30 seconds, requiring synchronous replication to a hot standby. A university course catalogue might accept RPO = 24 hours and RTO = 4 hours, where nightly backups suffice.

### Synchronous vs Asynchronous Replication

In **synchronous replication**, a write transaction does not commit on the primary until the backup site confirms it has received and written the log records. This guarantees zero data loss but adds latency to every transaction. The application must wait for the network round trip to the backup site on every commit.

In **asynchronous replication**, the primary commits transactions immediately without waiting for the backup to confirm receipt. Log records are sent to the backup in the background. This adds no latency to normal operations but means a window of potential data loss exists. If the primary fails before a log record reaches the backup, that transaction is lost.

```
Synchronous:
Client → Primary → Backup confirms → COMMIT returned to client
(safer, but slower due to network round trip)

Asynchronous:
Client → Primary → COMMIT returned to client → Backup updated later
(faster, but small window of potential data loss)
```
