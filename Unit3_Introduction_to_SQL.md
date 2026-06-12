# Unit III: Introduction to SQL

## Learning Outcomes

By the end of this unit, you should be able to:

- Understand what SQL is and why it matters in database systems
- Use DDL commands to define and modify database structure
- Write SELECT queries with conditions, sorting, and grouping
- Apply set operations to combine query results
- Handle NULL values correctly in queries
- Use aggregate functions to summarize data
- Write nested subqueries for complex data retrieval
- Modify database content using INSERT, UPDATE, and DELETE

---

## 3.1 Overview of SQL Query Language

**SQL** stands for **Structured Query Language**. It is the standard language used to communicate with relational databases. Whether you want to create a table, add data, search for specific records, or delete outdated information — SQL is how you do it.

Think of SQL as the way you "talk" to a database. Just like you use English to give instructions to a person, you use SQL to give instructions to a database management system (DBMS). Almost every major database system — MySQL, PostgreSQL, Oracle, Microsoft SQL Server — understands and uses SQL.

SQL is organized into several categories depending on what kind of task you are performing. **DDL (Data Definition Language)** is used to define and modify structure using commands like CREATE, ALTER, and DROP. **DML (Data Manipulation Language)** is used to insert, update, and delete data. **DQL (Data Query Language)** is used to retrieve data using SELECT. **DCL (Data Control Language)** controls access and permissions using GRANT and REVOKE. **TCL (Transaction Control Language)** manages transactions using COMMIT and ROLLBACK.

Throughout this unit, we will work with a simple Student table to illustrate all concepts:

```
StudentID   Name    Age
1           John    20
2           Alice   22
3           Bob     18
4           Anna    20
5           Mike    17
```

---

## 3.2 SQL Data Definition (DDL)

Before you can store any data, you need to define where it will live. This is what **Data Definition Language (DDL)** is for. DDL commands let you create the structure of your database — the tables, columns, data types, and constraints.

### CREATE TABLE

The `CREATE TABLE` command builds a new table and defines its columns along with the type of data each column will hold.

```sql
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name      VARCHAR(50),
    Age       INT
);
```

Breaking this down, `StudentID INT PRIMARY KEY` creates an integer column that uniquely identifies each row. `Name VARCHAR(50)` creates a text column that can hold up to 50 characters. `Age INT` creates an integer column for the student's age.

### ALTER TABLE

Once a table exists, you might need to modify it — for example, adding a new column you forgot during the initial design.

```sql
ALTER TABLE Student ADD Email VARCHAR(100);
```

This adds an `Email` column to the existing Student table without losing any data already stored in it.

### DROP TABLE

When a table is no longer needed, you can permanently delete it along with all its data.

```sql
DROP TABLE Student;
```

{% hint style="danger" %}
Be very careful with DROP TABLE. It permanently deletes the table and all its data. There is no undo unless you have a backup.
{% endhint %}

### Constraints

Constraints are rules you attach to columns to protect data quality. They are defined inside `CREATE TABLE` and enforced automatically by the database.

`PRIMARY KEY` uniquely identifies each row and cannot be NULL — for example, `StudentID INT PRIMARY KEY`. `FOREIGN KEY` links a column to the primary key of another table, creating a relationship between them. `NOT NULL` prevents a column from being left empty, ensuring every row has a value for that field. `UNIQUE` ensures all values in a column are different so no two rows share the same value.

Here is an example of a table with a foreign key linking it to the Student table:

```sql
CREATE TABLE Course (
    CourseID   INT PRIMARY KEY,
    CourseName VARCHAR(100),
    StudentID  INT,
    FOREIGN KEY (StudentID) REFERENCES Student(StudentID)
);
```

This means every `StudentID` in the Course table must already exist in the Student table. The database will reject any entry that references a student who does not exist — this is called **referential integrity**.

---

## 3.3 Basic Structure of SQL Queries

The `SELECT` statement is by far the most used command in SQL. It retrieves data from one or more tables. A well-written SELECT query tells the database exactly what data you want, where to find it, and how to organize it.

The general structure of a SELECT query looks like this:

```sql
SELECT column(s)
FROM table_name
WHERE condition
ORDER BY column
GROUP BY column
HAVING condition;
```

Not every clause is required in every query. You pick the ones you need for your specific task.

### SELECT and FROM

The simplest possible query retrieves all columns from a table:

```sql
SELECT * FROM Student;
```

The `*` means "all columns." You can also retrieve only specific columns:

```sql
SELECT Name, Age FROM Student;
```

This returns only the Name and Age columns for every student in the table.

### WHERE Clause

The `WHERE` clause filters rows based on a condition. Only rows that satisfy the condition are included in the result.

```sql
SELECT Name FROM Student WHERE Age > 18;
```

**Output:**
```
Name
John
Alice
Anna
```

Mike (age 17) and Bob (age 18) are excluded because they do not satisfy `Age > 18`. Bob is excluded because the condition uses strictly greater than, not greater than or equal to.

### ORDER BY

`ORDER BY` sorts the results. You can sort in ascending (`ASC`) or descending (`DESC`) order. Ascending is the default if you do not specify.

```sql
SELECT Name, Age FROM Student ORDER BY Age DESC;
```

**Output:**
```
Name    Age
Alice   22
John    20
Anna    20
Bob     18
Mike    17
```

### GROUP BY

`GROUP BY` groups rows that share the same value in a specified column. It is almost always used together with aggregate functions like `COUNT()`.

```sql
SELECT Age, COUNT(*)
FROM Student
GROUP BY Age;
```

**Output:**
```
Age     COUNT(*)
17      1
18      1
20      2
22      1
```

### HAVING

`HAVING` filters the results after grouping — it works like `WHERE` but for grouped data. You cannot use `WHERE` to filter grouped results, which is why HAVING exists.

```sql
SELECT Age, COUNT(*)
FROM Student
GROUP BY Age
HAVING COUNT(*) > 1;
```

**Output:**
```
Age     COUNT(*)
20      2
```

Only age 20 has more than one student, so only that group appears in the result.

{% hint style="info" %}
**WHERE vs HAVING:** WHERE filters individual rows before grouping happens. HAVING filters groups after GROUP BY has been applied. Think of it this way — WHERE narrows down the rows, then GROUP BY groups them, then HAVING narrows down the groups.
{% endhint %}

---

## 3.4 Additional Basic Operations

SQL provides several extra operators that make your queries more flexible and expressive when filtering data.

### AND, OR, NOT

These logical operators let you combine multiple conditions in a WHERE clause. With AND, both conditions must be true. With OR, at least one condition must be true. NOT reverses a condition.

```sql
-- AND: both conditions must be true
SELECT * FROM Student
WHERE Age > 18 AND Name = 'John';
```

**Output:**
```
StudentID   Name    Age
1           John    20
```

```sql
-- OR: at least one condition must be true
SELECT * FROM Student
WHERE Age = 17 OR Age = 22;
```

### LIKE

`LIKE` is used for pattern matching in text columns. It uses two wildcard characters. The `%` symbol matches any sequence of characters including none, and the `_` symbol matches exactly one character.

```sql
SELECT * FROM Student
WHERE Name LIKE 'A%';
```

This finds all students whose name starts with the letter A.

**Output:**
```
StudentID   Name    Age
2           Alice   22
4           Anna    20
```

### BETWEEN

`BETWEEN` selects values within an inclusive range. It works with numbers, dates, and text.

```sql
SELECT * FROM Student
WHERE Age BETWEEN 18 AND 20;
```

**Output:**
```
StudentID   Name    Age
1           John    20
3           Bob     18
4           Anna    20
```

Both 18 and 20 are included in the result because BETWEEN is inclusive on both ends.

### IN

`IN` checks whether a value matches any value in a provided list. It is a cleaner alternative to writing multiple OR conditions.

```sql
SELECT * FROM Student
WHERE Age IN (18, 20, 22);
```

**Output:**
```
StudentID   Name    Age
1           John    20
2           Alice   22
3           Bob     18
4           Anna    20
```

---

## 3.5 Set Operations

Set operations allow you to combine the results of two or more SELECT queries into a single result. The concept comes directly from mathematical set theory — just like how you can combine or compare sets of numbers, you can do the same with query results.

For set operations to work correctly, both queries must return the same number of columns and those columns must have compatible data types.

To demonstrate these operations, we will use three sample tables. The Student table contains John, Alice, Bob, and Emma. The Teacher table contains Alice, David, and Emma. The Alumni table contains Bob, Emma, and Henry.

### UNION

UNION combines results from both queries and removes duplicate rows. Alice and Emma appear in both Student and Teacher, but UNION ensures they appear only once.

```sql
SELECT Name FROM Student
UNION
SELECT Name FROM Teacher;
```

**Output:**
```
Name
John
Alice
Bob
Emma
David
```

### UNION ALL

UNION ALL also combines results from both queries but this time it keeps all duplicates. If the same name appears in both tables, it will appear twice in the output.

```sql
SELECT Name FROM Student
UNION ALL
SELECT Name FROM Teacher;
```

**Output:**
```
Name
John
Alice
Bob
Emma
Alice
David
Emma
```

Now Alice and Emma appear twice because UNION ALL does not filter out duplicates. Use UNION ALL when you specifically need to keep duplicates or when performance is a concern, since UNION requires extra processing to remove duplicates.

### INTERSECT

INTERSECT returns only the rows that appear in both queries. Think of it as finding the overlap between two result sets.

```sql
SELECT Name FROM Student
INTERSECT
SELECT Name FROM Alumni;
```

**Output:**
```
Name
Bob
Emma
```

Only Bob and Emma are common to both the Student and Alumni tables, so only they appear.

### EXCEPT

EXCEPT returns rows from the first query that do not appear in the second query. It essentially subtracts the second result from the first.

```sql
SELECT Name FROM Student
EXCEPT
SELECT Name FROM Alumni;
```

**Output:**
```
Name
John
Alice
```

Bob and Emma are removed because they also appear in Alumni. John and Alice remain because they are only in the Student table.

---

## 3.6 Null Values

A **NULL value** in SQL means the data is missing, unknown, or not yet available. It is important to understand what NULL is not — it is not zero, it is not an empty string, and it is not a blank space. NULL is a special marker that says "we do not know this value."

Because of its special nature, you cannot use regular comparison operators like `=` or `!=` with NULL. Doing so will always return no results, which is a very common beginner mistake.

We will use this sample data throughout the examples:

```
StudentID   Name    Age     Email
1           John    20      john@email.com
2           Alice   NULL    alice@email.com
3           Bob     19      NULL
4           Emma    21      emma@email.com
5           David   NULL    NULL
```

### IS NULL

Used to find rows where a value is missing.

```sql
SELECT * FROM Student
WHERE Age IS NULL;
```

**Output:**
```
StudentID   Name    Age     Email
2           Alice   NULL    alice@email.com
5           David   NULL    NULL
```

### IS NOT NULL

Used to find rows where a value is present.

```sql
SELECT * FROM Student
WHERE Age IS NOT NULL;
```

**Output:**
```
StudentID   Name    Age     Email
1           John    20      john@email.com
3           Bob     19      NULL
4           Emma    21      emma@email.com
```

### Updating a Value to NULL

```sql
UPDATE Student
SET Age = NULL
WHERE StudentID = 2;
```

This marks Alice's age as unknown. After this update, Alice's Age column will show NULL instead of 22.

{% hint style="warning" %}
**Important NULL rules to remember:** `NULL = NULL` is not true in SQL — you cannot compare NULL to anything using `=`. Always use `IS NULL` or `IS NOT NULL` to check for missing values. Aggregate functions like `AVG()`, `SUM()`, and `COUNT(column)` automatically ignore NULL values in their calculations.
{% endhint %}

---

## 3.7 Aggregate Functions

**Aggregate functions** perform a calculation across multiple rows and return a single result. They are extremely useful for summarizing and analyzing data — things like counting records, finding averages, or identifying the highest and lowest values.

The five most common aggregate functions are `COUNT()` which counts the number of rows, `SUM()` which adds up all values, `AVG()` which calculates the average, `MAX()` which returns the highest value, and `MIN()` which returns the lowest value.

We will use this table for all examples:

```
StudentID   Name    Age     Marks
1           John    20      80
2           Alice   22      90
3           Bob     20      75
4           Emma    21      88
5           David   20      70
```

### COUNT

```sql
SELECT COUNT(*) FROM Student;
```

**Output:** `5` — there are 5 rows in the table.

### AVG

```sql
SELECT AVG(Age) FROM Student;
```

Calculation: (20 + 22 + 20 + 21 + 20) / 5 = **20.6**

**Output:** `20.6`

### MAX and MIN

```sql
SELECT MAX(Marks), MIN(Marks) FROM Student;
```

**Output:**
```
MAX(Marks)  MIN(Marks)
90          70
```

### SUM

```sql
SELECT SUM(Marks) FROM Student;
```

Calculation: 80 + 90 + 75 + 88 + 70 = **403**

**Output:** `403`

### GROUP BY with Aggregate Functions

`GROUP BY` groups rows that share the same value so you can apply an aggregate function to each group separately rather than the whole table.

```sql
SELECT Age, COUNT(*)
FROM Student
GROUP BY Age;
```

**Output:**
```
Age     COUNT(*)
20      3
21      1
22      1
```

Three students are 20 years old, one is 21, and one is 22.

### HAVING with GROUP BY

`HAVING` filters the grouped results. Here we only want to see age groups that have more than 2 students:

```sql
SELECT Age, COUNT(*)
FROM Student
GROUP BY Age
HAVING COUNT(*) > 2;
```

**Output:**
```
Age     COUNT(*)
20      3
```

Only age 20 has more than 2 students, so it is the only group shown in the result.

---

## 3.8 Nested Subqueries

A **subquery** is a SELECT query written inside another SELECT query. The inner query runs first, and its result is then used by the outer query. This allows you to break complex problems into smaller, manageable steps instead of trying to solve everything in one go.

There are three common types. A **single-row subquery** returns exactly one value and is often used with comparison operators. A **multiple-row subquery** returns a list of values and is often used with IN. A **correlated subquery** refers to the outer query and runs once for every row the outer query processes.

We will use these tables for the examples. The Student table has StudentID, Name, Age, and Marks columns. The Course table has CourseID, StudentID, and CourseName columns with entries linking students 1, 2, and 4 to courses DBMS, OS, and Python respectively.

### Example 1: Compare with an Average

Find all students whose age is above the average age of all students.

```sql
SELECT Name
FROM Student
WHERE Age > (SELECT AVG(Age) FROM Student);
```

The inner query runs first and calculates the average age: (20 + 22 + 19 + 21) / 4 = 20.5. The outer query then finds all students with an age greater than 20.5.

**Output:**
```
Name
Alice
Emma
```

### Example 2: Using IN with a Subquery

Find the names of students who are enrolled in at least one course.

```sql
SELECT Name
FROM Student
WHERE StudentID IN (
    SELECT StudentID FROM Course
);
```

The inner query returns the list `{1, 2, 4}`. The outer query then finds students whose IDs match any value in that list.

**Output:**
```
Name
John
Alice
Emma
```

### Example 3: Finding the Top Performer

Find the student who scored the highest marks.

```sql
SELECT Name, Marks
FROM Student
WHERE Marks = (
    SELECT MAX(Marks) FROM Student
);
```

The inner query returns `90`. The outer query finds the student whose marks equal that value.

**Output:**
```
Name    Marks
Alice   90
```

### Example 4: Correlated Subquery

A correlated subquery is special because it references a column from the outer query, which means it runs once for every row the outer query processes. To demonstrate this clearly, we use an Exam table with subjects and marks per student:

```
StudentID   Subject     Marks
1           DBMS        80
1           OS          70
2           DBMS        90
2           OS          85
3           DBMS        60
3           OS          75
```

Find all rows where a student scored above their own personal average:

```sql
SELECT StudentID, Subject, Marks
FROM Exam E
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Exam
    WHERE StudentID = E.StudentID
);
```

For each row, the inner query calculates the average marks for that specific student. Student 1's average is (80 + 70) / 2 = 75, so only the DBMS row (80) qualifies. Student 2's average is (90 + 85) / 2 = 87.5, so only the DBMS row (90) qualifies. Student 3's average is (60 + 75) / 2 = 67.5, so only the OS row (75) qualifies.

**Output:**
```
StudentID   Subject     Marks
1           DBMS        80
2           DBMS        90
3           OS          75
```

---

## 3.9 Modification of the Database

While SELECT retrieves data, three DML commands allow you to change the actual content of your tables. `INSERT` adds new rows, `UPDATE` modifies existing rows, and `DELETE` removes rows. These are powerful commands that should always be used carefully — especially when no WHERE clause is applied.

### INSERT

`INSERT` adds new rows to a table.

```sql
INSERT INTO Student (StudentID, Name, Age)
VALUES (1, 'John', 20);
```

**Table after insertion:**
```
StudentID   Name    Age
1           John    20
```

You can also insert multiple rows one after another:

```sql
INSERT INTO Student VALUES (2, 'Alice', 22);
INSERT INTO Student VALUES (3, 'Bob', 19);
```

**Table after all insertions:**
```
StudentID   Name    Age
1           John    20
2           Alice   22
3           Bob     19
```

### UPDATE

`UPDATE` modifies existing rows in a table. The `WHERE` clause specifies which rows should be changed. Without it, every row gets updated.

```sql
UPDATE Student
SET Age = 21
WHERE StudentID = 1;
```

Before the update, John's age is 20. After the update, John's age becomes 21. Only the row where StudentID equals 1 is affected.

{% hint style="danger" %}
If you write `UPDATE Student SET Age = 21;` without a WHERE clause, every single row in the table will have its age changed to 21. Always double-check your WHERE condition before running an UPDATE.
{% endhint %}

### DELETE

`DELETE` removes rows from a table. Like UPDATE, it should almost always include a WHERE clause.

```sql
DELETE FROM Student
WHERE StudentID = 3;
```

Before the delete, the table has John, Alice, and Bob. After the delete, Bob's row is gone and only John and Alice remain.

To delete all rows but keep the table structure intact:

```sql
DELETE FROM Student;
```

This empties the table completely but the table itself still exists, ready to receive new data. This is different from `DROP TABLE`, which removes the table structure entirely.

It helps to know when to use each modification command. INSERT is for adding brand new data. UPDATE is for correcting or changing existing data. DELETE is for removing specific rows you no longer need. DROP TABLE is for when you want to get rid of the entire table permanently.
