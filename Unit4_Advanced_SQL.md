# Unit IV: Intermediate and Advanced SQL

SQL goes far beyond simple SELECT statements. This unit covers the features that make SQL a truly powerful language for real-world database applications, from joining tables and creating views to writing stored procedures and handling recursive queries.

---

## 4.1 Join Expressions

A join lets you combine rows from two or more tables based on a related column. This is the backbone of relational databases.

### Types of Joins

**Inner Join** returns only the rows where there is a match in both tables.

```sql
SELECT student.name, course.title
FROM student
INNER JOIN enrollment ON student.id = enrollment.student_id
INNER JOIN course ON enrollment.course_id = course.id;
```

**Left Outer Join** returns all rows from the left table, and matched rows from the right. If there is no match, NULL fills the gaps.

```sql
SELECT student.name, enrollment.course_id
FROM student
LEFT JOIN enrollment ON student.id = enrollment.student_id;
-- Students who never enrolled will still appear, with NULL for course_id
```

**Right Outer Join** is the mirror of the left join. All rows from the right table are returned.

**Full Outer Join** returns all rows from both tables. Where there is no match on either side, NULLs are used.

```sql
SELECT s.name, e.course_id
FROM student s
FULL OUTER JOIN enrollment e ON s.id = e.student_id;
```

**Natural Join** automatically joins on columns that share the same name and data type in both tables.

```sql
SELECT name, course_id
FROM student NATURAL JOIN enrollment;
-- Joins on any column with the same name in both tables
```

Be careful with natural joins in production. If a new column is added to a table with an accidental name match, the join behaviour silently changes.

**Cross Join** (Cartesian Product) produces every combination of rows from two tables.

```sql
SELECT * FROM colors CROSS JOIN sizes;
-- 5 colors × 3 sizes = 15 rows
```

### Self Join

A self join is when a table is joined with itself. This is useful for hierarchical data like employees and their managers.

```sql
SELECT e.name AS employee, m.name AS manager
FROM employee e
JOIN employee m ON e.manager_id = m.id;
```

### Using Clause

If both tables have the same column name for the join condition, you can use USING instead of ON.

```sql
SELECT name, course_id
FROM student JOIN enrollment USING (student_id);
```

---

## 4.2 Views

A view is a saved SQL query that you can treat like a table. It does not store data itself; it just stores the query definition.

### Creating a View

```sql
CREATE VIEW faculty_courses AS
SELECT instructor.name, course.title, course.credits
FROM instructor
JOIN teaches ON instructor.id = teaches.instructor_id
JOIN course ON teaches.course_id = course.id;
```

Now you can query this view as if it were a real table:

```sql
SELECT * FROM faculty_courses WHERE credits > 3;
```

### Why Views Are Useful

Views serve several purposes in real applications. They simplify complex queries by wrapping them behind a clean name. They provide a security layer by exposing only certain columns to certain users. They also help maintain backward compatibility when the underlying table structure changes.

For example, if you expose a view called `public_employee_info` that omits salary and SSN columns, a developer using that view never accidentally leaks sensitive data.

### Updatable Views

Some views can be updated directly, but only under strict conditions. The view must reference a single base table, must not use aggregation, DISTINCT, GROUP BY, or HAVING, and must include the primary key.

```sql
CREATE VIEW cs_students AS
SELECT id, name, gpa
FROM student
WHERE department = 'CS';

-- This update will work because the view is simple enough
UPDATE cs_students SET gpa = 3.8 WHERE id = 101;
```

### Materialized Views

A materialized view actually stores the query results on disk, unlike a regular view. This makes reads much faster, but the data can become stale.

```sql
CREATE MATERIALIZED VIEW department_summary AS
SELECT department, COUNT(*) AS total_students, AVG(gpa) AS avg_gpa
FROM student
GROUP BY department;

-- Refresh when data changes
REFRESH MATERIALIZED VIEW department_summary;
```

Materialized views are commonly used in data warehouses and reporting systems where the underlying data does not change every second.

---

## 4.3 Transactions

A transaction is a group of SQL operations treated as a single unit. Either all of them succeed, or none of them do. This is critical in banking, e-commerce, and any application where data consistency matters.

### ACID Properties

Every transaction must satisfy four properties.

**Atomicity** means all operations complete or none do. If a bank transfer deducts $100 from one account but then crashes before adding it to another, the entire operation is rolled back.

**Consistency** means the database must remain in a valid state before and after the transaction. All integrity constraints must still hold.

**Isolation** means concurrent transactions do not interfere with each other. A transaction reads data as if it is the only one running.

**Durability** means once a transaction is committed, the changes are permanent even if the system crashes immediately after.

### Basic Transaction Syntax

```sql
BEGIN;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT;
-- Both updates are saved permanently
```

If something goes wrong:

```sql
BEGIN;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
-- Error occurs here

ROLLBACK;
-- The deduction is undone as if it never happened
```

### Savepoints

Savepoints let you roll back to a specific point within a transaction without cancelling the whole thing.

```sql
BEGIN;

INSERT INTO orders VALUES (1001, 'laptop', 1200);
SAVEPOINT order_placed;

INSERT INTO payments VALUES (1001, 1200, 'credit');
-- Suppose the payment fails

ROLLBACK TO order_placed;
-- The order still exists, but payment is undone

COMMIT;
```

### Isolation Levels

SQL defines four isolation levels that trade off consistency against performance.

Read Uncommitted lets a transaction read data that another transaction has modified but not yet committed. This can lead to dirty reads.

Read Committed only lets you read committed data. The default in many databases including PostgreSQL.

Repeatable Read ensures that if you read a row twice in the same transaction, you get the same result each time.

Serializable is the strictest level. Transactions execute as if they were running one after the other, not concurrently.

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN;
-- Your queries here
COMMIT;
```

---

## 4.4 Integrity Constraints

Constraints are rules you define on your data to prevent garbage from entering the database. They enforce correctness at the schema level rather than relying on application code.

### NOT NULL

Prevents a column from holding a NULL value.

```sql
CREATE TABLE student (
  id INT NOT NULL,
  name VARCHAR(100) NOT NULL,
  gpa DECIMAL(3,2)  -- gpa can be NULL if not yet calculated
);
```

### UNIQUE

Ensures all values in a column are distinct.

```sql
CREATE TABLE employee (
  id INT PRIMARY KEY,
  email VARCHAR(150) UNIQUE
);
```

### PRIMARY KEY

A combination of NOT NULL and UNIQUE. Every table should have one.

```sql
CREATE TABLE course (
  course_id CHAR(8) PRIMARY KEY,
  title VARCHAR(100) NOT NULL
);
```

### FOREIGN KEY

Enforces referential integrity between tables.

```sql
CREATE TABLE enrollment (
  student_id INT REFERENCES student(id),
  course_id CHAR(8) REFERENCES course(course_id),
  semester VARCHAR(10),
  PRIMARY KEY (student_id, course_id, semester)
);
```

You can also control what happens when the referenced row is deleted:

```sql
FOREIGN KEY (student_id) REFERENCES student(id)
  ON DELETE CASCADE      -- Delete enrollment when student is deleted
  ON UPDATE SET NULL     -- Set to NULL when student id changes
```

### CHECK Constraint

Lets you define a custom rule using any Boolean expression.

```sql
CREATE TABLE employee (
  id INT PRIMARY KEY,
  salary DECIMAL(10,2) CHECK (salary > 0),
  age INT CHECK (age >= 18 AND age <= 70)
);
```

### Assertion

An assertion is a database-wide constraint, not tied to a specific table. Not all databases support this well, but the concept is important.

```sql
CREATE ASSERTION min_enrollment CHECK (
  NOT EXISTS (
    SELECT course_id FROM enrollment
    GROUP BY course_id
    HAVING COUNT(*) < 1
  )
);
-- Every course must have at least one enrolled student
```

---

## 4.5 SQL Data Types and Schemas

### Built-in Data Types

**Character types** store text. CHAR(n) is fixed length and padded with spaces. VARCHAR(n) is variable length and more storage-efficient for text of varying size.

**Numeric types** include INT, SMALLINT, BIGINT for integers and DECIMAL(p,s) or NUMERIC(p,s) for exact decimals where p is total digits and s is digits after the decimal point. Use DECIMAL for money, never FLOAT.

**Date and Time types** include DATE (stores year, month, day), TIME (stores hours, minutes, seconds), TIMESTAMP (stores both date and time), and INTERVAL (stores a duration like 3 days or 2 hours).

```sql
CREATE TABLE event (
  event_id INT PRIMARY KEY,
  name VARCHAR(200),
  start_time TIMESTAMP,
  duration INTERVAL,
  registration_deadline DATE
);

INSERT INTO event VALUES (
  1,
  'Annual Conference',
  '2025-09-15 09:00:00',
  INTERVAL '2 days',
  '2025-09-01'
);
```

### Large Object Types

BLOB (Binary Large Object) stores binary data like images and files. CLOB (Character Large Object) stores very large text.

### User-defined Types

SQL allows you to create your own types.

```sql
CREATE TYPE currency AS DECIMAL(12,2);
CREATE TYPE address AS (
  street VARCHAR(100),
  city VARCHAR(50),
  postal_code VARCHAR(10)
);
```

### Schemas

A schema is a namespace that groups related database objects together.

```sql
CREATE SCHEMA university;

CREATE TABLE university.student (
  id INT PRIMARY KEY,
  name VARCHAR(100)
);

SET search_path TO university, public;
-- Now you can write just "student" instead of "university.student"
```

Schemas are essential in large applications where multiple modules share a single database. You can have a billing schema, an inventory schema, and a users schema all living cleanly in the same database.

---

## 4.6 Index Definition in SQL

An index is a data structure that speeds up data retrieval. Without indexes, the database scans every row to find matches. With the right indexes, it jumps directly to the relevant rows.

### Creating an Index

```sql
CREATE INDEX idx_student_name ON student(name);
-- Queries like WHERE name = 'Alice' are now fast

CREATE UNIQUE INDEX idx_email ON employee(email);
-- Enforces uniqueness and speeds up lookups

CREATE INDEX idx_dept_gpa ON student(department, gpa);
-- Composite index useful for queries filtering on both columns
```

### When to Use Indexes

Indexes help with columns that appear frequently in WHERE clauses, JOIN conditions, and ORDER BY clauses. They slow down INSERT, UPDATE, and DELETE operations slightly because the index also needs to be updated.

Do not add indexes to every column. A table with 20 indexes can be slower to write to than a table with 3 well-chosen indexes.

### Dropping an Index

```sql
DROP INDEX idx_student_name;
```

### How Indexes Work in Practice

Imagine a table with 10 million customer records. A query like `WHERE email = 'alice@example.com'` without an index performs a full table scan reading all 10 million rows. With an index on email, it finds the row in milliseconds.

---

## 4.7 Authorization

SQL has a built-in permission system that controls who can do what in the database.

### Granting Privileges

```sql
GRANT SELECT ON student TO alice;
-- alice can now read the student table

GRANT SELECT, INSERT, UPDATE ON enrollment TO bob;
-- bob can read and modify enrollments

GRANT ALL PRIVILEGES ON course TO admin_user;
-- admin_user has full control
```

### Revoking Privileges

```sql
REVOKE INSERT ON enrollment FROM bob;
-- bob can no longer insert rows
```

### The WITH GRANT OPTION

This lets the recipient pass on their privilege to others.

```sql
GRANT SELECT ON student TO alice WITH GRANT OPTION;
-- alice can now grant SELECT to other users
```

### Roles

Managing permissions user by user becomes unmanageable in large systems. Roles solve this by grouping permissions together.

```sql
CREATE ROLE readonly_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;

CREATE ROLE data_entry;
GRANT SELECT, INSERT ON enrollment TO data_entry;

GRANT readonly_user TO alice;
GRANT data_entry TO bob;
-- alice gets read access, bob gets read+insert
```

### Column-level and Row-level Security

You can grant access to specific columns only:

```sql
GRANT SELECT (name, email) ON employee TO hr_staff;
-- hr_staff cannot see salary or other sensitive columns
```

Row-level security (supported in PostgreSQL) restricts which rows a user can see:

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY user_orders ON orders
  USING (user_id = current_user_id());
-- Each user only sees their own orders
```

---

## 4.8 Accessing SQL from Programming Languages

Raw SQL in a terminal is fine for administration, but real applications need to talk to the database from code.

### Embedded SQL

Some languages let you write SQL directly in the source code. A preprocessor converts it to standard API calls before compilation.

```c
EXEC SQL BEGIN DECLARE SECTION;
  char name[100];
  int id;
EXEC SQL END DECLARE SECTION;

EXEC SQL SELECT name INTO :name FROM student WHERE id = :id;
```

### JDBC (Java)

JDBC is the standard API for connecting Java applications to relational databases.

```java
Connection conn = DriverManager.getConnection(
  "jdbc:postgresql://localhost/university", "user", "pass"
);

PreparedStatement stmt = conn.prepareStatement(
  "SELECT name, gpa FROM student WHERE department = ?"
);
stmt.setString(1, "CS");
ResultSet rs = stmt.executeQuery();

while (rs.next()) {
  System.out.println(rs.getString("name") + " - " + rs.getDouble("gpa"));
}
rs.close();
conn.close();
```

Always use PreparedStatement instead of concatenating strings into queries. String concatenation opens the door to SQL injection attacks.

### Python with psycopg2

```python
import psycopg2

conn = psycopg2.connect("dbname=university user=postgres")
cur = conn.cursor()

cur.execute("SELECT name, gpa FROM student WHERE department = %s", ("CS",))
rows = cur.fetchall()
for name, gpa in rows:
    print(f"{name}: {gpa}")

cur.close()
conn.close()
```

### SQL Injection

This is one of the most common security vulnerabilities in web applications. It happens when user input is inserted directly into an SQL string.

```python
# DANGEROUS - never do this
name = input("Enter name: ")
cur.execute("SELECT * FROM student WHERE name = '" + name + "'")
# If user enters: ' OR '1'='1, all rows are returned
```

Always use parameterized queries where the database driver handles escaping for you.

---

## 4.9 Functions and Stored Procedures

Functions and procedures let you package SQL logic into reusable blocks that live inside the database.

### SQL Functions

```sql
CREATE FUNCTION get_avg_gpa(dept VARCHAR)
RETURNS DECIMAL AS $$
  SELECT AVG(gpa)
  FROM student
  WHERE department = dept;
$$ LANGUAGE SQL;

-- Using it:
SELECT get_avg_gpa('CS');
```

### PL/pgSQL Procedures (PostgreSQL)

For more complex logic with conditionals and loops, you use a procedural extension like PL/pgSQL.

```sql
CREATE OR REPLACE FUNCTION classify_student(student_gpa DECIMAL)
RETURNS VARCHAR AS $$
BEGIN
  IF student_gpa >= 3.7 THEN
    RETURN 'Distinction';
  ELSIF student_gpa >= 3.0 THEN
    RETURN 'Merit';
  ELSIF student_gpa >= 2.0 THEN
    RETURN 'Pass';
  ELSE
    RETURN 'Fail';
  END IF;
END;
$$ LANGUAGE plpgsql;

SELECT name, gpa, classify_student(gpa) AS grade
FROM student;
```

### Stored Procedures

Stored procedures are similar to functions but are called with CALL and do not necessarily return a value. They can also manage transactions internally.

```sql
CREATE PROCEDURE enroll_student(s_id INT, c_id CHAR(8), sem VARCHAR)
LANGUAGE plpgsql AS $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM student WHERE id = s_id) THEN
    RAISE EXCEPTION 'Student % not found', s_id;
  END IF;

  IF NOT EXISTS (SELECT 1 FROM course WHERE course_id = c_id) THEN
    RAISE EXCEPTION 'Course % not found', c_id;
  END IF;

  INSERT INTO enrollment (student_id, course_id, semester)
  VALUES (s_id, c_id, sem);

  RAISE NOTICE 'Student % enrolled in course %', s_id, c_id;
END;
$$;

CALL enroll_student(101, 'CS301', 'Fall2025');
```

Stored procedures are commonly used to enforce business rules at the database level so that no matter which application inserts data, the rules always apply.

---

## 4.10 Triggers

A trigger is a procedure that automatically runs when a specific event occurs on a table, such as an INSERT, UPDATE, or DELETE.

### Creating a Trigger

```sql
-- Step 1: create the function the trigger will call
CREATE OR REPLACE FUNCTION log_grade_change()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO grade_audit (student_id, old_grade, new_grade, changed_at)
  VALUES (OLD.student_id, OLD.grade, NEW.grade, NOW());
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Step 2: attach the trigger to the table
CREATE TRIGGER grade_change_trigger
AFTER UPDATE OF grade ON enrollment
FOR EACH ROW
EXECUTE FUNCTION log_grade_change();
```

Now every time a grade is updated, an audit record is automatically created.

### BEFORE vs AFTER Triggers

A BEFORE trigger fires before the operation and can modify or cancel the row being inserted or updated. An AFTER trigger fires after the operation and is typically used for auditing or cascading changes.

### Enforcing Business Rules with Triggers

```sql
CREATE OR REPLACE FUNCTION check_course_capacity()
RETURNS TRIGGER AS $$
DECLARE
  current_count INT;
  max_capacity INT;
BEGIN
  SELECT enrolled, capacity INTO current_count, max_capacity
  FROM course WHERE course_id = NEW.course_id;

  IF current_count >= max_capacity THEN
    RAISE EXCEPTION 'Course % is full', NEW.course_id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER enforce_capacity
BEFORE INSERT ON enrollment
FOR EACH ROW
EXECUTE FUNCTION check_course_capacity();
```

Triggers should be used carefully. Too many triggers make it hard to trace what is happening when data changes. Document them thoroughly.

---

## 4.11 Recursive Queries

Some data is naturally hierarchical: org charts, file systems, bill of materials, and social networks. Recursive queries using Common Table Expressions (CTEs) let you traverse these structures cleanly.

### WITH Clause (CTE)

A CTE gives a name to a subquery so you can reference it later in the same statement.

```sql
WITH top_students AS (
  SELECT name, gpa FROM student WHERE gpa > 3.8
)
SELECT * FROM top_students WHERE name LIKE 'A%';
```

### Recursive CTE

A recursive CTE has two parts separated by UNION ALL: the base case that starts the recursion, and the recursive step that references the CTE itself.

```sql
-- Find all employees under manager with id = 1
WITH RECURSIVE org_chart AS (
  -- Base case: the top-level manager
  SELECT id, name, manager_id, 1 AS level
  FROM employee
  WHERE id = 1

  UNION ALL

  -- Recursive step: find direct reports of people already in the result
  SELECT e.id, e.name, e.manager_id, oc.level + 1
  FROM employee e
  INNER JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT id, name, level
FROM org_chart
ORDER BY level, name;
```

This would return the entire reporting hierarchy below employee 1, showing each person's level in the hierarchy.

### Finding Shortest Paths

Recursive CTEs are also used in graph traversal problems like finding all routes between two cities.

```sql
WITH RECURSIVE paths AS (
  SELECT origin, destination, distance, ARRAY[origin] AS visited
  FROM routes
  WHERE origin = 'Mumbai'

  UNION ALL

  SELECT r.origin, r.destination, p.distance + r.distance, p.visited || r.origin
  FROM routes r
  INNER JOIN paths p ON r.origin = p.destination
  WHERE NOT r.origin = ANY(p.visited)  -- prevent infinite loops
)
SELECT * FROM paths WHERE destination = 'Delhi'
ORDER BY distance;
```

---

## 4.12 Advanced Aggregation Features

Standard GROUP BY handles many cases, but real-world reporting often requires subtotals, cross-tabulations, and rankings that go beyond it.

### ROLLUP

ROLLUP generates subtotals at each grouping level and a grand total at the end.

```sql
SELECT department, semester, COUNT(*) AS enrollments
FROM enrollment
JOIN student USING (student_id)
GROUP BY ROLLUP (department, semester);
```

This gives you enrollments per department per semester, then totals per department, then a grand total across everything. It is perfect for summary reports.

### CUBE

CUBE is like ROLLUP but generates subtotals for every possible combination of the grouped columns.

```sql
SELECT region, product, SUM(sales)
FROM sales_data
GROUP BY CUBE (region, product);
-- Gives: per region+product, per region, per product, and grand total
```

### GROUPING SETS

GROUPING SETS lets you define exactly which combinations you want, without computing all possible combinations like CUBE does.

```sql
SELECT department, semester, COUNT(*)
FROM enrollment
JOIN student USING (student_id)
GROUP BY GROUPING SETS (
  (department, semester),
  (department),
  ()
);
-- () means the grand total row
