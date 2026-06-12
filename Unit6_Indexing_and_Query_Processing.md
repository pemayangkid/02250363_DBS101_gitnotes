## 6.1 Basic Concepts of Indexing

### The Problem Indexing Solves

Imagine a library with ten thousand books arranged in no particular order. To find a book about databases, you would have to check every single shelf. Now imagine the library has a card catalogue organised by subject. You look up "databases," find the shelf number, and walk straight there.

That card catalogue is an index. A database index works exactly the same way.

When you run a query like:

```sql
SELECT * FROM Student WHERE Name = 'Sonam';
```

Without an index, the database reads every row in the Student table from top to bottom until it finds all rows where Name is Sonam. For a table with a million rows, that is a million reads. With an index on Name, it goes directly to Sonam's rows in a fraction of the time.

### What an Index Actually Stores

An index is a separate data structure that stores two things side by side: the search key value and a pointer to where the actual record lives on disk.

```
Index on Name:
Karma  →  pointer to row 2
Pema   →  pointer to row 3
Sonam  →  pointer to row 1
```

The original table stays untouched. The index is a lightweight companion structure that the database maintains automatically as data changes.

### Why Indexing Matters in Practice

The main bottleneck in database performance is disk I/O, meaning how many times the database has to read data from storage. Reading from disk is orders of magnitude slower than reading from memory. An index dramatically reduces how many disk reads a query requires.

The benefits show up in three areas. Search time drops because the database no longer scans irrelevant data. Disk I/O operations drop because fewer blocks need to be read. SELECT query performance improves across the board for columns that are frequently filtered or joined.

The trade-off is that indexes take up extra storage space and add a small overhead to INSERT, UPDATE, and DELETE operations because the index must be updated every time the table changes. For this reason, you should index columns that are frequently searched, not every column in every table.

---

## 6.2 Indexing Structures

Different indexing structures suit different situations. The choice of structure affects how fast searches run, how much space the index consumes, and what kinds of queries it can support efficiently.

### Single-Level Index

The simplest form of indexing is a flat list of key values with pointers to the corresponding records.

```
Key   →  Disk Block
10    →  Block 1
20    →  Block 2
30    →  Block 3
```

This is fast for small datasets and easy to understand. The problem is that as the table grows to millions of rows, scanning through even this index list becomes slow. A single-level index does not scale well.

### Multi-Level Index

The natural solution to the single-level scaling problem is to build an index on top of your index. The outer index is much smaller and points into ranges of the inner index. You search the small outer index first, narrow down to a section of the inner index, then find your record.

This layered approach is what ultimately leads to tree-based index structures, which generalize the idea of multiple levels into an elegant, self-managing structure.

### B-Tree

A B-tree is a self-balancing tree where every node can have more than two children. All paths from the root to any leaf node have the same length, which is what "balanced" means. The height of the tree is logarithmic in the number of records, so searches take O(log n) time regardless of how much data is in the table.

B-trees store data pointers at every node, including internal (non-leaf) nodes. Key properties:

- All leaf nodes are at the same level
- No empty subtrees exist above the leaf level
- The tree height stays as low as possible, adjusting automatically on every insertion or deletion

### B+ Tree (The One Databases Actually Use)

The B+ tree is the structure that virtually every major database system uses for indexing, including MySQL, PostgreSQL, and Oracle. It is a refinement of the B-tree with one critical difference: data pointers are stored only at the leaf nodes. Internal nodes store only keys, which are used purely for navigation.

```
Internal nodes: keys only (for routing)
       [20 | 40]
      /    |    \
   [10]  [30]  [50]

Leaf nodes: keys + data pointers (linked together)
[10→data] → [20→data] → [30→data] → [40→data] → [50→data]
```

Because internal nodes hold only keys and not full data records, they are much smaller. A single internal node can hold many more keys, which means the tree is shorter and requires fewer disk reads to traverse.

The linked list of leaf nodes is the other crucial feature. Once you reach the first matching leaf, you can scan forward through the linked list to retrieve all records in a range without going back up the tree. This is what makes B+ trees excellent for range queries.

**Why B+ trees are preferred over B-trees for indexing:**

Since data pointers exist only at the leaf level, all actual record lookups go through the leaves. This makes access patterns consistent and predictable. The leaf-level linked list enables efficient ordered scans. Internal nodes are compact, allowing the tree to stay shallow.

### Hash Index

Hash indexes use a hash function to map a key value directly to a bucket where the data lives. For exact-match queries like `WHERE email = 'sonam@example.com'`, a hash index can be faster than a B+ tree because it computes the location in constant time, O(1).

The limitation is that hash indexes cannot support range queries at all. `WHERE age > 20` has no meaningful answer from a hash index because hashing scrambles the natural ordering of values. Use hash indexes only when you exclusively need equality lookups.

---

## 6.3 Ordered and Unordered Indices

Beyond the internal structure, indexes can also be categorized by whether the data they point to is stored in sorted order.

### Ordered Index

In an ordered index, records in the underlying file are physically stored in sorted order based on the index key. The index itself reflects this ordering.

```
Key    →  Record Location
10     →  Block 1, Position 1
20     →  Block 1, Position 2
30     →  Block 2, Position 1
```

Because the data is sorted, finding a range of values is efficient. A query like `WHERE age BETWEEN 20 AND 30` can find the first matching record and then scan forward sequentially, reading blocks in order. Sequential disk reads are much faster than random reads.

The drawback is that insertions can be expensive. When a new record arrives with a key that belongs in the middle of the sorted sequence, data may need to be shifted to make room, or an overflow mechanism must be used.

### Unordered Index (Heap File)

In an unordered file, new records are simply appended wherever there is free space. There is no maintained sort order.

```
Insertion order:
30 → Block 3
10 → Block 1
20 → Block 2
```

Insertions are fast because no reshuffling is ever needed. The cost is that searches require scanning through records that may be scattered across many disk blocks, even with an index pointing to each record individually. Range queries are particularly painful because matching records could be anywhere on disk.

### Side-by-Side Comparison

| Feature | Ordered Index | Unordered Index |
|---|---|---|
| Search speed | Fast (binary search possible) | Slow (sequential scan) |
| Range queries | Efficient | Inefficient |
| Insertion speed | Slower (maintains order) | Fast (append only) |
| Storage pattern | Sequential, predictable | Scattered, random |
| Best for | Read-heavy, range queries | Write-heavy, exact match |

In practice, most production databases use ordered indexes built on B+ trees, because read performance and range query support matter more than raw insertion speed in the majority of applications.

---

## 6.4 Indexing of Temporal and Spatial Data

Standard B+ tree indexes work well for scalar values like names, ages, and IDs. But some data has more complex structure: time intervals, geographic coordinates, and multi-dimensional regions. These require specialized indexing approaches.

### Temporal Data Indexing

Temporal data tracks how facts change over time. A salary history table, a patient medication record, or an account balance log are all examples of temporal data. Each record is associated with a time period rather than a single point in time.

A simple ordered index on a date column works for point-in-time lookups:

```
Date        →  Record
2023-01-01  →  Data block A
2024-01-01  →  Data block B
2025-01-01  →  Data block C
```

For interval-based data where records have both a start and end time, standard indexes become less effective because a query asking "what was true on 2024-06-15?" needs to find all records whose interval contains that date. This requires specialized interval indexes or carefully designed composite indexes on (StartDate, EndDate).

Temporal indexes are used heavily in financial systems for tracking historical prices, in healthcare for patient history, and in any audit log where you need to reconstruct the state of the database at a past point in time.

### Spatial Data Indexing

Spatial data represents locations, shapes, and regions in physical or geometric space. Maps, GPS systems, and geographic information systems all deal with spatial data.

A standard B+ tree cannot index spatial data effectively because spatial relationships like "find all restaurants within 5 km of this point" have no natural ordering that a one-dimensional sorted structure can exploit.

**R-Tree** is the most widely used structure for spatial indexing. It groups nearby objects together into minimum bounding rectangles (MBRs) and builds a hierarchy of these rectangles. A spatial query narrows down the candidate records by checking which bounding rectangles overlap with the query region, then checks the actual records only within those rectangles.

```
Spatial region divided into bounding boxes:
+----------+----------+
|    R1    |    R2    |
|  (shops) | (parks)  |
+----------+----------+
|    R3    |    R4    |
| (schools)|(offices) |
+----------+----------+
```

**Quad-tree** divides space into four equal quadrants recursively, similar to how binary search works but in two dimensions. Each node represents a region of space, and subdivision continues until regions contain few enough objects.

Spatial indexes are used in location-based services, ride-sharing apps that match drivers to nearby passengers, delivery routing systems, and geographic data analysis.

---

## 6.5 Indexing for Search

Understanding which index to use for which query is one of the most practical skills in database work. Not all indexes help all query types equally.

### Exact Match Queries

```sql
SELECT * FROM Student WHERE Name = 'Sonam';
```

Any index on Name helps here. A hash index would be theoretically fastest (O(1)), but a B+ tree index also performs very well (O(log n)) and has the advantage of supporting other query types too.

### Range Queries

```sql
SELECT * FROM Student WHERE Age > 20;
SELECT * FROM Orders WHERE OrderDate BETWEEN '2025-01-01' AND '2025-06-30';
```

Range queries absolutely need an ordered index, specifically a B+ tree. The tree finds the first matching key, then follows the leaf-level linked list to collect all remaining matches in order. A hash index is completely useless for range queries.

### Pattern Matching

```sql
SELECT * FROM Student WHERE Name LIKE 'S%';
```

A B+ tree index on Name can help with prefix patterns like `S%` because names starting with S are contiguous in the sorted order. The index cannot help with mid-string patterns like `%onam%` because those matching records could be anywhere in the sorted order.

### Composite Index Queries

```sql
SELECT * FROM Orders WHERE CustomerID = 101 AND OrderDate > '2025-01-01';
```

A composite index on (CustomerID, OrderDate) handles this efficiently. The leftmost column in a composite index must appear in the query for the index to be used. An index on (CustomerID, OrderDate) helps `WHERE CustomerID = 101` but does not help `WHERE OrderDate > '2025-01-01'` alone.

### How Much of a Difference Does an Index Make?

For a table with n rows, a full table scan requires checking all n rows: O(n). A B+ tree lookup takes O(log n). For a table with one million rows, log₂(1,000,000) is about 20. An index turns a million-step search into a twenty-step search.

The improvement compounds when queries join large tables together. Without indexes on join columns, every row from one table must be compared against every row of the other: O(n × m). With indexes, the join can be resolved with far fewer comparisons.

### When Not to Add an Index

Indexes are not free. Each index slows down every INSERT, UPDATE, and DELETE on that table because the index must be updated along with the data. A table that receives thousands of inserts per second with very few reads might actually perform better with fewer or no indexes.

Good candidates for indexes are columns that appear frequently in WHERE clauses, columns used in JOIN conditions, and columns used in ORDER BY when sorted results are queried often. Poor candidates are columns with very few distinct values (like a boolean flag), columns that are rarely queried, and columns on very small tables where a full scan is fast anyway.

---

## 6.6 Query Processing and Optimization

Writing an SQL query tells the database what you want. Query processing is the database's job of figuring out the best way to actually get it.

### The Journey from SQL to Results

When you submit an SQL query, the database does not execute it directly. It goes through a pipeline of steps before any data is touched.

```
Your SQL query
      ↓
   Parsing
      ↓
Translation to relational algebra
      ↓
   Optimization
      ↓
   Execution
      ↓
   Results
```

### Step 1: Parsing

The parser reads your SQL and checks it for correctness. It verifies that the syntax is valid, that the tables you referenced actually exist, that the column names are correct, and that the data types are compatible.

A query with a missing comma or a reference to a non-existent column fails at this stage with an error message. If parsing succeeds, the query is handed off as a parse tree representing its logical structure.

### Step 2: Translation to Relational Algebra

The parse tree is converted into a relational algebra expression, which is the internal mathematical representation the database works with.

The query:

```sql
SELECT name, age FROM Student WHERE age > 20;
```

becomes something like:

```
π(name, age) [ σ(age > 20) [Student] ]
```

Which means: from the Student relation, select rows where age > 20, then project (keep) only the name and age columns. This algebraic form is what the optimizer actually works with.

### Step 3: Query Optimization

This is where the real intelligence lives. The optimizer looks at the relational algebra expression and asks: what is the cheapest way to evaluate this?

For even a moderately complex query, there can be dozens of valid execution plans. The optimizer estimates the cost of each plan and picks the one that minimizes the total cost, where cost is dominated by disk I/O.

**For a simple filter query:**

```sql
SELECT name FROM Student WHERE age > 20;
```

Plan A: Read every block of the Student table, check every row. Cost depends on table size.
Plan B: Use a B+ tree index on age, directly locate rows with age > 20. Cost depends on how many rows match.

If the Student table has 100,000 rows and only 500 have age > 20, Plan B reads roughly 500 rows instead of 100,000.

**For a join query:**

```sql
SELECT s.name, e.course_id
FROM Student s JOIN Enrollment e ON s.id = e.student_id
WHERE s.department = 'CS';
```

The optimizer considers multiple join strategies and also considers whether to filter students by department before the join or after. Filtering first is almost always better because it reduces the size of the data being joined.

### 6.6.1 Measures of Query Cost

The optimizer needs a way to compare plans numerically. The primary cost measure is the number of disk block transfers, because disk I/O is the dominant performance bottleneck in most database workloads.

Additional factors include the number of disk seeks (positioning the disk head), CPU time for comparisons and computations, and memory usage for buffering data during operations like sorting and hashing.

The optimizer uses statistics stored in the system catalog to estimate costs. These statistics include the number of rows in each table, the number of distinct values in each column, and the distribution of values (histograms). When these statistics are stale, the optimizer can make poor choices. This is why databases provide commands like `ANALYZE` or `UPDATE STATISTICS` to refresh them.

**The key insight: minimizing disk reads = faster query.**

### 6.6.2 Evaluation of Expressions

A relational algebra expression can be evaluated in different ways, and the order of operations matters enormously.

Consider filtering and then joining versus joining and then filtering:

```
Option 1: Filter Student first, then join
σ(dept='CS')[Student]  →  join with Enrollment

Option 2: Join first, then filter
(Student JOIN Enrollment)  →  σ(dept='CS')
```

If 90% of students are not in the CS department, Option 1 handles a much smaller table during the join. Option 2 joins the full Student table with Enrollment first, producing a large intermediate result, and then discards most of it.

Pushing selections (filters) down through the expression tree to apply them as early as possible is one of the most impactful optimizations the optimizer performs. It is called predicate pushdown.

### 6.6.3 Choice of Evaluation Plans and Join Strategies

For join operations specifically, the optimizer chooses between several algorithms:

**Nested Loop Join** is the conceptually simple approach: for every row in table A, scan through all rows in table B looking for matches. This is O(n × m) in the worst case, which is acceptable for small tables but very expensive for large ones. However, if an index exists on the join column of the inner table, the inner scan becomes an index lookup instead, dramatically reducing cost. This variant is called an index nested loop join and is extremely common in practice.

```
For each row in A:
    Use index on B to find matching rows
```

**Hash Join** works by building a hash table from the smaller table using the join column as the key, then probing that hash table for each row of the larger table. This is O(n + m) and works very well when both tables are large and no useful index exists.

```
Phase 1: Hash(Student) → build hash table on student_id
Phase 2: For each Enrollment row, probe hash table
```

**Sort-Merge Join** sorts both tables on the join column, then merges them in a single pass. This requires O(n log n + m log m) for sorting but then the merge itself is O(n + m). If one or both tables are already sorted (perhaps because of an ordered index), the sort cost is eliminated and this becomes extremely efficient.

```
Sort Student by id
Sort Enrollment by student_id
Merge the two sorted sequences
```
