# Unit II: Database Design

## 2.1 Overview of the Design Process

Database design is the process of creating a database structure that efficiently stores data while ensuring **data integrity**, **consistency**, and **minimal redundancy**. Think of it like designing a building — you need a blueprint before you start laying bricks. Jumping straight into building tables without a proper design leads to messy, inconsistent, and hard-to-maintain databases.

The design process generally follows these stages:

### Stage 1: Requirements Collection and Analysis

This is where everything begins. Before writing a single line of SQL, you need to fully understand what the system needs to store and how it will be used.

Key activities at this stage include gathering information from the people who will use the system, understanding the rules the business follows, and figuring out how different pieces of data relate to each other.

> **Example:** A university system needs to manage data about students, courses, instructors, and enrolments. Before designing anything, you would interview lecturers, students, and administrators to understand exactly what information is needed and how it flows.

### Stage 2: Conceptual Database Design

Once you understand the requirements, you move on to creating a high-level representation of the data using the **Entity-Relationship (ER) model**. At this stage, you are not thinking about any specific database software — you are simply modeling the real world.

The output of this stage is an **ER Diagram** that shows entities (things), their attributes (properties), and the relationships between them.

### Stage 3: Logical Database Design

Here, the conceptual ER model is converted into actual database tables. You define which attributes become columns, assign primary keys, create foreign keys to link tables together, and apply normalization to remove any remaining redundancy.

### Stage 4: Physical Database Design

This final technical stage decides how the database will actually be stored on disk. It covers storage structures, indexes for faster querying, access paths, and performance optimization. This stage is specific to the DBMS being used (e.g., MySQL, PostgreSQL).

The whole goal of this process is to produce a clean, efficient database schema that supports all the required applications and queries without wasting storage or causing data problems.

---

## 2.2 Relational Modelling

The **relational model** is the foundation of most modern databases. It organizes data into **relations** (tables) made up of rows and columns. This model was introduced by Edgar F. Codd in 1970 and remains the dominant approach to database design today.

### Key Concepts

**Relation** is simply a table with rows and columns. Each table represents one type of real-world object or concept.

```
Students Table:
+----------+-------+-------+
|StudentID | Name  | Major |
+----------+-------+-------+
| 101      | Sonam | IT    |
| 102      | Karma | CS    |
+----------+-------+-------+
```

A **tuple** is a single row in a table — it represents one specific instance of that object. For example, `(101, Sonam, IT)` is one tuple representing one student.

An **attribute** is a column in the table — it represents one property of the object. In the Students table, `StudentID`, `Name`, and `Major` are all attributes.

A **domain** is the set of allowed values for a given attribute. For example, the domain of `Age` would be integers between 0 and 120. You cannot store the value "hello" in an Age column because it falls outside the domain.

### Properties of Relations

A well-formed relation always follows these rules:

- The order of rows does not matter — the table has the same meaning regardless of how rows are arranged
- Each row must be unique — no two rows can be completely identical
- Attribute values must be **atomic** — each cell holds one single value, not a list
- Each attribute must have a defined domain

---

## 2.3 The Entity-Relationship (ER) Model

The **Entity-Relationship (ER) model** is a visual tool used during conceptual database design. It represents the real-world data structure using three core components: entities, attributes, and relationships. When you look at an ER diagram, you are essentially seeing a map of how real-world objects connect to each other.

### Entities

An **entity** is any real-world object or concept that we want to store information about. In ER diagrams, entities are drawn as **rectangles**.

Examples of entities: `Student`, `Course`, `Instructor`, `Department`

An **entity set** is a collection of similar entities. For example, all students currently enrolled at CST form the `Student` entity set.

### Attributes

**Attributes** describe the properties of an entity. They are drawn as **ellipses (ovals)** connected to the entity.

For the `Student` entity, the attributes might be:
- `StudentID`
- `Name`
- `DateOfBirth`
- `Email`
- `Address`

### Relationships

A **relationship** describes how two entities are associated with each other. Relationships are drawn as **diamonds** in ER diagrams.

> **Example:** A `Student` *enrols in* a `Course`. The relationship here is "enrols in" and it connects the two entities.

```
[Student] ---- <enrols in> ---- [Course]
```

### ER Diagram Symbols Summary

| Symbol | Shape | Represents |
|--------|-------|------------|
| Rectangle | `[ ]` | Entity |
| Ellipse / Oval | `( )` | Attribute |
| Diamond | `< >` | Relationship |
| Double Rectangle | `[[ ]]` | Weak Entity |
| Double Ellipse | `(( ))` | Multivalued Attribute |
| Dashed Ellipse | `(- -)` | Derived Attribute |
| Line | `—` | Connection between components |

---

## 2.4 Complex Attributes

Not all attributes are simple single values. Attributes can be classified into several types depending on their nature.

### Simple Attributes

These are the most basic type — they cannot be broken down any further and hold a single atomic value.

> **Example:** `Age`, `StudentID`, `Price`

### Composite Attributes

These can be divided into smaller meaningful sub-parts. In an ER diagram, a composite attribute has its own sub-attributes branching off it.

> **Example:** `Name` can be split into `FirstName` and `LastName`. `Address` can be split into `Street`, `City`, and `Country`.

```
Address
├── Street
├── City
└── Country
```

### Multivalued Attributes

An entity can have **more than one value** for this type of attribute. In ER diagrams, multivalued attributes are drawn with a **double ellipse**.

> **Example:** A student might have multiple phone numbers: `Phone = {17123456, 77654321}`. A person might have multiple email addresses or multiple skills.

### Derived Attributes

These attributes are not stored directly in the database — their values are **calculated from other stored attributes**. They are shown with a **dashed ellipse** in ER diagrams.

> **Example:** `Age` can be derived from `DateOfBirth`. `YearsOfExperience` can be derived from `JoiningDate`. Since these can be calculated whenever needed, storing them separately would create redundancy.

### Summary Table

| Type | Description | ER Symbol | Example |
|------|-------------|-----------|---------|
| Simple | Single, atomic value | Regular oval | Age, StudentID |
| Composite | Can be subdivided | Oval with sub-ovals | Name, Address |
| Multivalued | Multiple values possible | Double oval | Phone Numbers, Skills |
| Derived | Calculated from other data | Dashed oval | Age from DOB |

---

## 2.5 Mapping Cardinalities

**Cardinality** defines how many entities on one side of a relationship can be associated with entities on the other side. Understanding cardinality is essential for correctly designing relationships between tables.

### One-to-One (1:1)

Each entity in set A is related to at most one entity in set B, and vice versa.

> **Example:** One `Person` holds one `Passport`. One passport belongs to one person.

```
[Person] ——1—— <holds> ——1—— [Passport]
```

### One-to-Many (1:N)

One entity in set A can relate to many entities in set B, but each entity in B relates to only one entity in A.

> **Example:** One `Department` has many `Employees`. But each employee belongs to only one department.

```
[Department] ——1—— <has> ——N—— [Employee]
```

### Many-to-One (N:1)

This is simply the reverse perspective of One-to-Many.

> **Example:** Many `Students` belong to one `Department`.

### Many-to-Many (M:N)

Many entities in set A can relate to many entities in set B.

> **Example:** A `Student` can enrol in many `Courses`, and a `Course` can have many `Students` enrolled in it.

```
[Student] ——M—— <enrols in> ——N—— [Course]
```

{% hint style="info" %}
Many-to-many relationships cannot be directly stored in a relational database. They must be converted into a separate **junction table** (also called a bridge or associative table) during logical design. For example, the `Enrolment(StudentID, CourseID)` table resolves the many-to-many relationship between Students and Courses.
{% endhint %}

---

## 2.6 Primary Key

A **primary key** is one or more attributes that uniquely identify each record (tuple) in a table. No two rows in a table can have the same primary key value, and it can never be left empty (NULL).

### Characteristics of a Primary Key

- **Unique** — no two rows share the same value
- **Not NULL** — every row must have a value for the primary key
- **Minimal** — it should use as few attributes as possible while still being unique

> **Example:** In a Students table, `StudentID` is the primary key because every student has a unique ID. Using `Name` would not work because two students might share the same name.

```
Students Table:
+----------+-------+
|StudentID | Name  |   <-- StudentID is the Primary Key
+----------+-------+
| 101      | Sonam |
| 102      | Karma |
+----------+-------+
```

### Candidate Key

A **candidate key** is any attribute (or combination of attributes) that *could* serve as the primary key — meaning it is unique and not null. A table may have several candidate keys, but only one is chosen as the actual primary key.

> **Example:** In a Students table, both `StudentID` and `Email` are candidate keys because both are unique per student. We choose `StudentID` as the primary key.

### Composite Key

A **composite key** is a primary key made up of two or more attributes working together to uniquely identify a record.

> **Example:** In an `Enrolment` table, neither `StudentID` nor `CourseID` alone is unique — a student can enrol in many courses and a course has many students. But the *combination* of `(StudentID, CourseID)` is unique for each enrolment.

```
Enrolment Table:
+----------+----------+
|StudentID | CourseID |   <-- Composite Primary Key
+----------+----------+
| 101      | CS101    |
| 101      | CS102    |
| 102      | CS101    |
+----------+----------+
```

---

## 2.7 Removing Redundant Attributes in Entity Sets

**Redundancy** happens when the same data is stored more than once across a database. It might seem harmless at first, but it causes serious problems over time.

### Problems Caused by Redundancy

When the same data is stored in multiple places, updating it becomes dangerous. If you update one copy but forget another, you end up with **inconsistent data**. This is called an **update anomaly**. Similarly, deleting one record might accidentally remove information that was needed elsewhere (**deletion anomaly**), and inserting new data might require duplicating information (**insertion anomaly**).

### Example of Redundancy

Consider this poorly designed table:

```
+----------+-------+------------+----------------+
|StudentID | Name  | Department | DeptLocation   |
+----------+-------+------------+----------------+
| 101      | Sonam | IT         | Building A     |
| 102      | Karma | IT         | Building A     |
| 103      | Pema  | CS         | Building B     |
+----------+-------+------------+----------------+
```

Here, `DeptLocation` is repeated for every student in the same department. If the IT department moves to Building C, you would have to update multiple rows — and missing even one causes inconsistency.

### The Solution: Split the Tables

```
Department Table:
+--------+------------+----------------+
| DeptID | DeptName   | DeptLocation   |
+--------+------------+----------------+
| D01    | IT         | Building A     |
| D02    | CS         | Building B     |
+--------+------------+----------------+

Student Table:
+----------+-------+--------+
|StudentID | Name  | DeptID |
+----------+-------+--------+
| 101      | Sonam | D01    |
| 102      | Karma | D01    |
| 103      | Pema  | D02    |
+----------+-------+--------+
```

Now `DeptLocation` is stored only once. This is the core principle behind **normalization**, which we cover in detail in Unit V.

---

## 2.8 Reducing ER Diagrams to Relational Schemas

Once you have designed your ER diagram, you need to convert it into actual database tables. This process follows a set of standard rules.

### Rule 1: Every Entity Becomes a Table

Each entity in the ER diagram becomes its own table. The attributes of the entity become the columns of that table, and the primary key of the entity becomes the primary key of the table.

```
Entity: Student (StudentID, Name, Age)

Becomes:
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    Age INT
);
```

### Rule 2: Relationships Become Foreign Keys or New Tables

How a relationship is converted depends on its cardinality.

For a **one-to-many relationship**, you add a **foreign key** to the "many" side table that references the "one" side.

> **Example:** One Department has many Students. Add `DeptID` as a foreign key in the Student table.

For a **many-to-many relationship**, you create a **new junction table** with the primary keys of both entities as a composite primary key.

> **Example:** Students enrol in Courses (M:N). Create an `Enrolment(StudentID, CourseID)` table.

### Rule 3: Multivalued Attributes Become Separate Tables

Since a single cell cannot hold multiple values (violates atomicity), multivalued attributes become their own table with a foreign key back to the original entity.

```
StudentPhone(StudentID, PhoneNumber)
```

### Rule 4: Weak Entities Include the Owner's Primary Key

A **weak entity** is one that cannot be uniquely identified by its own attributes alone — it depends on another entity (its owner). When converting to a table, the weak entity's table includes the primary key of the owner entity as part of its own composite key.

> **Example:** A `Dependent` (family member) of an employee cannot be identified without knowing which employee they belong to. The `Dependent` table includes `EmployeeID` as part of its key.

---

## 2.9 Extended ER Features (EER)

The **Enhanced Entity-Relationship (EER) model** extends the basic ER model with more powerful features to handle complex real-world scenarios that the basic model cannot represent well.

### Specialization

**Specialization** is the process of taking a general entity (superclass) and breaking it down into more specific subclasses. Each subclass inherits all attributes of the superclass but also has its own unique attributes.

> **Example:** `Employee` is a superclass. It can be specialized into `Manager` and `Engineer`. A Manager has an additional `Department` attribute. An Engineer has an additional `Specialization` attribute. Both still share the basic `EmployeeID` and `Name` attributes from Employee.

```
          [Employee]
         /          \
   [Manager]     [Engineer]
```

### Generalization

**Generalization** is the opposite of specialization — it combines multiple entity types with common features into one higher-level superclass.

> **Example:** `Car` and `Truck` both have attributes like `RegistrationNumber`, `Model`, and `Year`. These shared attributes can be generalized into a `Vehicle` superclass.

```
[Car]  [Truck]
   \   /
  [Vehicle]
```

### Inheritance

When a subclass is created through specialization, it **inherits** all the attributes and relationships of its superclass. This means you do not need to redefine shared attributes in every subclass.

> **Example:** `Manager` inherits `EmployeeID` and `Name` from `Employee` automatically.

### Categories (Union Types)

A **category** (or union type) represents a single entity that can belong to one of several different entity sets.

> **Example:** The owner of a vehicle could be either a `Person` or a `Company`. The `Owner` entity is a union of these two types.

---

## 2.10 Entity-Relationship Design Issues

Designing a good ER diagram requires making thoughtful decisions. Several common issues arise during the process.

### Choosing Between Entity and Attribute

Sometimes it is unclear whether something should be modelled as an entity or just as an attribute of another entity. The general rule is: if you only need to store one piece of information about it, make it an attribute. If it has its own properties or relates to other entities, make it an entity.

> **Example:** `PhoneNumber` could be a simple attribute of `Student` if each student has only one number. But if students can have multiple phone numbers with types like "home" and "mobile," then `Phone` should be its own entity.

### Choosing Between Entity and Relationship

Sometimes an interaction between entities is complex enough to deserve its own entity rather than just a relationship.

> **Example:** `Enrolment` could just be the relationship "Student enrols in Course." But if you also need to store the `EnrolmentDate` and `Grade`, then Enrolment should become an entity in its own right (called an **associative entity**).

### Binary vs Ternary Relationships

Most relationships are **binary** — they connect exactly two entities. But occasionally you need a **ternary relationship** that connects three entities at once.

> **Example:** A `Supplier` *supplies* a `Part` to a `Project`. All three entities are involved in the same single relationship, so a ternary relationship is needed.

---

## 2.11 Alternative Notations for Modelling Data

The ER diagram is not the only way to model a database. Different notations are used in different contexts.

### UML Class Diagrams

**Unified Modelling Language (UML)** is widely used in software engineering to model object-oriented systems. A UML class diagram represents entities as classes with attributes listed inside boxes, and shows relationships with connecting lines and cardinality symbols.

```
+------------------+
|     Student      |
+------------------+
| StudentID: int   |
| Name: string     |
| GPA: float       |
+------------------+
```

### Crow's Foot Notation

This is a popular notation used in many database design tools (like MySQL Workbench and Lucidchart). Instead of diamond shapes for relationships, it uses special symbols on the ends of connecting lines to show cardinality.

The symbols look like a crow's foot (three lines) for "many" and a single vertical line for "one."

```
Student ||----o{ Enrolment }o----|| Course
```

This reads as: one Student has zero or many Enrolments, and one Course has zero or many Enrolments.

### ORM (Object Role Modelling)

ORM is a more detailed modelling approach that focuses on the **roles** that objects play in relationships rather than just the objects and relationships themselves. It is useful for capturing complex business rules precisely.

---

## 2.12 Other Aspects of Database Design

Good database design goes beyond just drawing ER diagrams and creating tables. Several other important considerations must be addressed.

### Integrity Constraints

**Integrity constraints** are rules enforced by the database to make sure data always remains accurate and consistent.

Common types include:
- **Primary key constraints** — ensure every row is uniquely identifiable
- **Foreign key constraints** — ensure that a value in one table actually exists in the referenced table (referential integrity)
- **Domain constraints** — ensure attribute values fall within acceptable ranges
- **NOT NULL constraints** — prevent important fields from being left empty

### Normalisation

**Normalisation** is the process of structuring tables to minimize redundancy and avoid data anomalies. It involves applying a series of rules called **normal forms**. The most commonly used are 1NF, 2NF, 3NF, and BCNF. We will cover normalisation in full detail in Unit V.

### Performance Optimisation

A well-designed schema is not enough if the database runs slowly. Performance can be improved through:
- **Indexing** — creating data structures that speed up query lookups
- **Partitioning** — splitting large tables into smaller, more manageable pieces
- **Query optimisation** — writing efficient queries and letting the DBMS choose the best execution plan

### Security

Database security involves controlling who can access what data and ensuring sensitive information is protected.
- **Access control** — granting users only the permissions they need (principle of least privilege)
- **Encryption** — protecting sensitive data both in storage and during transmission
- **User privileges** — using GRANT and REVOKE to manage permissions precisely

---

## 2.13 Atomicity, Consistency, Isolation and Durability (ACID)

ACID properties were introduced in Unit I, but they are equally relevant to database design because every design decision you make affects how well these properties can be maintained.

When designing a database, you must ensure that the schema and application logic together support reliable transactions.

### Atomicity

A transaction must be treated as a single indivisible unit — it either completes entirely or not at all. If any step fails, the entire transaction is rolled back to the state before it started.

> **Example:** When transferring money between bank accounts, both the debit from Account A and the credit to Account B must succeed. If the credit fails after the debit, the debit must be undone automatically. You should never end up in a state where money has left one account but not arrived in the other.

### Consistency

Every transaction must take the database from one **valid state** to another valid state, always respecting all defined integrity constraints.

> **Example:** If a rule says "account balance cannot be negative," then a withdrawal transaction that would make the balance negative must be rejected. The database must remain consistent before and after every transaction.

### Isolation

When multiple transactions are running at the same time, each transaction must behave as though it is the only one running. Intermediate states of a transaction must not be visible to other transactions.

> **Example:** If two students try to register for the last remaining seat in a course simultaneously, isolation ensures that only one transaction can proceed. The other must wait or fail — they cannot both see "1 seat available" and both succeed, because that would overcommit the course.

### Durability

Once a transaction has been committed, its results are permanent. Even if the system crashes immediately after the commit, the data will survive.

> **Example:** After you successfully complete an online payment, the transaction record remains in the database even if the server crashes five seconds later. The data is written to permanent storage and protected by recovery logs.

{% hint style="success" %}
**Quick ACID Recap using Online Food Ordering:**
- **Atomicity** — Either the entire order is placed (payment taken, stock reduced, order created) or nothing happens
- **Consistency** — The payment amount must always match the order total; stock levels cannot go below zero
- **Isolation** — Two customers ordering the last item at the same time — only one gets it
- **Durability** — Once the order is confirmed, it stays in the system even if the app crashes right after
