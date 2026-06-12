# Unit I: Introduction to Database Systems

## 1.1 View of Data

### What is Data?

Data refers to raw, unprocessed facts and figures — such as a student's name, age, or marks. On its own, data has little meaning. When data is organized and given context, it becomes **information** that can be used for decision-making.

A **database** is a structured collection of related data stored electronically so that it can be easily accessed, managed, and updated.

### The Three Levels of Data Abstraction

Because databases are used by people with very different technical backgrounds — from programmers to everyday users — databases are designed with **three levels of abstraction** that hide complexity at each layer:

| Level | Name | Description | Who Uses It |
|-------|------|-------------|-------------|
| 1 | **Physical Level** | Describes *how* data is physically stored on disk (files, blocks, storage structures) | Database administrators, system engineers |
| 2 | **Logical Level** | Describes *what* data is stored and the relationships between them, without worrying about physical storage | Application developers, database designers |
| 3 | **View Level** | Shows only a *portion* of the database relevant to a specific user, hiding everything else | End users, business staff |

> **Example:** In a university system:
> - The **physical level** handles how student records are saved in binary on a hard drive.
> - The **logical level** defines tables like `Students(ID, Name, GPA)`.
> - The **view level** shows a lecturer only their students' names and grades — not salary or HR records.

This separation is called **data abstraction**, and it allows changes at one level without affecting the others. For instance, the physical storage can be moved to a new server without changing how the application interacts with the data.

---

## 1.2 Purpose of Database Systems

### Problems with Traditional File Systems

Before databases existed, organizations stored data in flat **file systems** — separate files managed by individual applications. This caused serious problems:

- **Data redundancy** — The same data (e.g., a student's address) was stored in multiple files, wasting space.
- **Data inconsistency** — Updating one file but not another meant different files held conflicting information.
- **Difficulty accessing data** — Retrieving specific data required writing custom programs for every query.
- **Integrity problems** — There was no way to enforce rules like "a student's GPA cannot exceed 4.0."
- **Security issues** — No centralized access control meant anyone could read or change any file.
- **Concurrency issues** — Multiple users editing the same file at the same time could corrupt data.

### How Databases Solve These Problems

A **Database Management System (DBMS)** is software that manages the storage, retrieval, and manipulation of data. It solves all the above problems by:

- Centralizing data storage to **eliminate redundancy**
- Enforcing **integrity constraints** automatically
- Providing **user authentication** and access control
- Supporting **concurrent access** by multiple users safely
- Offering **backup and recovery** mechanisms

{% hint style="info" %}
**Key Definition:** A DBMS is a software system that enables users to define, create, maintain, and control access to a database.
{% endhint %}

---

## 1.3 History of Database Systems

Understanding the history of databases helps explain why modern systems are designed the way they are.

| Era | System | Description |
|-----|--------|-------------|
| 1950s–60s | **File Systems** | Data stored in flat files; no relationships between files; high redundancy |
| 1960s–70s | **Hierarchical Databases** | Data organized in a tree structure (parent-child); e.g., IBM's IMS; rigid and hard to modify |
| 1970s | **Network Databases** | Improved on hierarchical model; allowed many-to-many relationships; still complex |
| 1970s–80s | **Relational Databases** | Introduced by Edgar F. Codd (1970); data stored in tables; SQL developed; e.g., Oracle, MySQL |
| 1990s | **Object-Oriented Databases** | Stored data as objects; suited for complex data like images and multimedia |
| 2000s–Present | **NoSQL Databases** | Designed for large-scale, unstructured data; e.g., MongoDB, Cassandra, Redis |
| Present | **NewSQL / Cloud Databases** | Combines relational reliability with NoSQL scalability; e.g., Google Spanner, Amazon Aurora |

### Modern Database Trends

- **Big Data** systems handling petabytes of unstructured data
- **Cloud databases** hosted on platforms like AWS and Google Cloud
- **In-memory databases** (e.g., Redis) for ultra-fast access
- **Distributed databases** where data is spread across multiple servers globally

---

## 1.4 Database-System Applications

Databases are the backbone of virtually every digital system we interact with today.

| Application Domain | Example System | What Data It Stores |
|--------------------|---------------|---------------------|
| **Banking & Finance** | ATM systems, online banking | Accounts, transactions, loans |
| **University Systems** | Student registration portals | Student records, grades, courses |
| **E-Commerce** | Amazon, Drukmart | Products, orders, customer data |
| **Healthcare** | Hospital management systems | Patient records, prescriptions, lab results |
| **Social Media** | Facebook, Instagram | User profiles, posts, connections |
| **Telecommunications** | Bhutan Telecom billing | Call records, subscriptions, billing |
| **Government** | National ID systems | Citizen records, tax data, licenses |
| **Airlines** | Booking systems | Flight schedules, reservations, passengers |

In all these cases, a database allows thousands of users to simultaneously read and write data reliably and securely — something impossible with traditional file systems.

---

## 1.5 Database Languages

A DBMS provides several specialized languages that allow users to interact with the database in different ways.

### DDL — Data Definition Language

Used to **define and modify the structure** (schema) of a database.

```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    GPA DECIMAL(3,2)
);

ALTER TABLE Students ADD Email VARCHAR(100);

DROP TABLE Students;
```

### DML — Data Manipulation Language

Used to **insert, update, retrieve, and delete** data.

```sql
SELECT * FROM Students WHERE GPA > 3.5;

INSERT INTO Students VALUES (001, 'Tashi', 3.8, 'tashi@cst.edu.bt');

UPDATE Students SET GPA = 3.9 WHERE StudentID = 001;

DELETE FROM Students WHERE StudentID = 001;
```

### DCL — Data Control Language

Used to **control access** and permissions.

```sql
GRANT SELECT ON Students TO lecturer;

REVOKE SELECT ON Students FROM lecturer;
```

### TCL — Transaction Control Language

Used to **manage transactions** and ensure data integrity.

```sql
COMMIT;    -- Save all changes permanently

ROLLBACK;  -- Undo changes since last commit
```

### Summary Table

| Language | Full Name | Purpose | Key Commands |
|----------|-----------|---------|--------------|
| DDL | Data Definition Language | Define structure | CREATE, ALTER, DROP |
| DML | Data Manipulation Language | Manipulate data | SELECT, INSERT, UPDATE, DELETE |
| DCL | Data Control Language | Control access | GRANT, REVOKE |
| TCL | Transaction Control Language | Manage transactions | COMMIT, ROLLBACK |

---

## 1.6 Database Design

Database design is the process of creating a structured and efficient plan for how data will be stored. A poorly designed database leads to redundancy, inconsistency, and poor performance.

### Stages of Database Design

**1. Requirements Analysis**
Understand what data needs to be stored and how it will be used. Interview stakeholders and collect sample data.

**2. Conceptual Design**
Create an **Entity-Relationship (ER) Diagram** to model real-world entities and their relationships without worrying about implementation.

**3. Logical Design**
Convert the ER diagram into a relational schema (tables, attributes, keys). Apply normalization to remove redundancy.

**4. Physical Design**
Decide how data is stored physically — file structures, indexing, and partitioning. This is database-engine specific.

**5. Implementation**
Write the actual SQL code to create and populate the database.

**6. Testing and Optimization**
Test queries, check performance, and optimize with indexing.

---

## 1.7 Database Engine

The **database engine** (also called the storage engine) is the core software component of a DBMS responsible for:

- **Storing data** on disk in an organized way
- **Retrieving data** efficiently in response to queries
- **Processing queries** by parsing and executing SQL
- **Managing transactions** to ensure ACID properties
- **Handling concurrency** when multiple users access data simultaneously

### ACID Properties

The database engine enforces ACID properties to guarantee data reliability:

| Property | Meaning | Real-World Example |
|----------|---------|--------------------|
| **Atomicity** | A transaction is "all or nothing" | Bank transfer: both debit and credit happen, or neither does |
| **Consistency** | Transactions take the database from one valid state to another | Account balance cannot go negative |
| **Isolation** | Concurrent transactions don't interfere with each other | Two students registering for the last seat — only one succeeds |
| **Durability** | Committed data is permanently saved, even after a crash | Confirmed online order stays in the system after a power cut |

#### Atomicity — "All or Nothing"

A transaction must either complete fully or not happen at all. If any part fails, the entire transaction is rolled back.

> **Example:** Bank transfer of Nu. 1000 from Account A to Account B:
> - Step 1: Deduct Nu. 1000 from A
> - Step 2: Add Nu. 1000 to B
>
> If the system crashes after Step 1, the database cancels the transaction and restores the original balance. Either **both steps happen**, or **neither happens**.

#### Consistency — "Rules Must Be Followed"

A transaction must take the database from one valid state to another valid state, always respecting integrity constraints.

> **Example:** If a rule says "account balance cannot be negative," then a transaction trying to withdraw Nu. 500 from an account with only Nu. 200 will be **rejected**.

#### Isolation — "No Interference"

When multiple transactions run at the same time, each transaction behaves as if it is running alone.

> **Example:** Two students try to register for the last seat in a course at the same time. Isolation ensures only one transaction succeeds — the other will fail or wait. This prevents data conflicts.

#### Durability — "Changes Are Permanent"

Once a transaction is committed, it remains saved permanently — even after a power failure, system crash, or hardware problem.

> **Example:** After a bank transfer is completed and confirmed, the transaction is stored in permanent logs so it cannot disappear.

{% hint style="success" %}
**Easy Way to Remember ACID — Online Food Ordering:**
- **Atomicity** → Either the order is fully placed or fully cancelled
- **Consistency** → Payment must match the order price
- **Isolation** → Two users cannot buy the last item at the same time
- **Durability** → Once the order is confirmed, it stays in the system
{% endhint %}

---

## 1.8 Database and Application Architecture

How an application connects to and uses a database depends on its **architecture**.

### Single-Tier Architecture

The database and the application exist on the **same machine**. Used in simple desktop applications. Not scalable for large systems.

### Two-Tier Architecture (Client-Server)

| Tier | Name | Role |
|------|------|------|
| 1st | **Client Tier** | User interface (desktop app or browser) |
| 2nd | **Server Tier** | Database server |

The client sends queries directly to the database. Simple and fast, but business logic is often mixed with the UI, making it hard to maintain.

### Three-Tier Architecture

This is the most common architecture for modern web applications:

| Tier | Name | Role | Example |
|------|------|------|---------|
| 1st | **Presentation Tier** | User interface | Web browser, mobile app |
| 2nd | **Application Tier** | Business logic and processing | Web server (Node.js, Django) |
| 3rd | **Data Tier** | Database storage | MySQL, PostgreSQL |

**Advantages of three-tier architecture:**

- Each tier can be updated independently
- More secure — users never access the database directly
- More scalable — additional application servers can be added as users grow

> **Example:** When you log in to your university portal, the **browser** (tier 1) sends your credentials to the **application server** (tier 2), which checks your details in the **database** (tier 3) and sends back the result.

---

## 1.9 Database Users and Administrators

Different people interact with a database in different ways, depending on their role and technical knowledge.

### Types of Database Users

| User Type | Role | Technical Level | Example |
|-----------|------|-----------------|---------|
| **Naive Users** | Use pre-built applications without knowing SQL | Low | Student checking grades on a portal |
| **Application Programmers** | Write applications that interact with the database | Medium–High | Developer building a student registration system |
| **Sophisticated Users** | Write SQL queries directly to analyze data | High | Business analyst running custom reports |
| **Database Administrators (DBAs)** | Manage the entire database system | Very High | IT team managing the CST student database |

### Database Administrator (DBA) Responsibilities

The DBA is the most critical role in database management. Their responsibilities include:

- **Schema definition** — Creating and modifying the database structure
- **Storage and access method management** — Deciding how data is stored physically
- **Authorization control** — Granting and revoking user permissions
- **Routine maintenance** — Backups, performance monitoring, patching
- **Recovery management** — Restoring the database after failures
