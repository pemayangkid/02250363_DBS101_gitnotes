## 5.1 Features of Good Relational Designs

The core idea behind good relational design is simple: each table should represent exactly one thing. When a table tries to capture two different concepts at once, problems follow almost immediately.

### What Good Design Looks Like

A well-designed schema has a few recognisable properties.

**Minimal redundancy** means the same fact should be stored in exactly one place. If the city where a department is located appears in every employee row, that is redundancy. One change to the city now requires updating dozens of rows.

**No update anomalies** means you should be able to change a single fact by updating a single row. If changing a department name requires touching 50 rows, the design has an update anomaly.

**No insertion anomalies** means you should be able to add new data without being forced to add unrelated data at the same time. If you cannot create a department record until at least one employee joins it, that is an insertion anomaly.

**No deletion anomalies** means deleting one piece of data should not accidentally wipe out another unrelated piece. If deleting the last employee in a department also destroys all knowledge of that department, that is a deletion anomaly.

**Lossless-join decomposition** means if you split a table into two smaller tables, joining them back together should always reproduce the original table exactly, with no extra rows and no missing rows.

**Dependency preservation** means the rules (functional dependencies) you care about should still be checkable on the decomposed tables without having to join them first.

### A Concrete Example of the Problem

Look at this table:

| StudentID | StudentName | DeptName | DeptOffice |
|-----------|-------------|----------|------------|
| S1 | Sonam | CSE | Block A |
| S2 | Karma | CSE | Block A |
| S3 | Pema | ECE | Block B |

The office for the CSE department is stored twice. If CSE moves to Block C, two rows need to be updated. If you add a new department before any students join it, you cannot store it here. If the last ECE student leaves, you lose the knowledge that ECE is in Block B. All three anomalies are present in this one table.

The fix is to separate student facts from department facts. This motivation drives everything in normalisation.

---

## 5.2 Functional Dependencies

Before you can normalise a schema, you need a way to describe the relationships between attributes formally. That is what functional dependencies do.

### What a Functional Dependency Is

A functional dependency (FD) says: if you know the value of one attribute (or group of attributes), you can always determine the value of another attribute.

Written as **X → Y**, this means "X functionally determines Y." In practice it means: any two rows that agree on X must also agree on Y.

**Example:** In an employee table, `EmpID → EmpName` because every employee ID maps to exactly one name. But `EmpName → EmpID` would not hold if two employees share the same name.

### Important Vocabulary

**Determinant** is the left-hand side of an FD. In `DeptID → DeptName`, DeptID is the determinant.

**Dependent** is the right-hand side. DeptName is what gets determined.

**Trivial FD** is one where the right side is already part of the left side, like `AB → A`. These are always true and carry no useful information.

**Nontrivial FD** is one where Y is not a subset of X. These are the interesting ones.

**Superkey** is a set of attributes that uniquely identifies every row in the table. `{StudentID, CourseID}` might be a superkey in an enrollment table.

**Candidate key** is the minimal version of a superkey: remove any attribute and it no longer uniquely identifies rows.

### Armstrong's Axioms

These three rules let you infer new FDs from existing ones. They are sound (they never produce wrong conclusions) and complete (they can derive every valid FD).

**Reflexivity:** If Y is a subset of X, then X → Y. For example, `{A, B} → A` is always true.

**Augmentation:** If X → Y, then adding the same attribute to both sides still holds: XZ → YZ.

**Transitivity:** If X → Y and Y → Z, then X → Z. This is the most practically useful rule.

### Derived Rules

Three more rules can be derived from Armstrong's axioms:

**Union:** If X → Y and X → Z, then X → YZ. You can combine the right sides.

**Decomposition:** If X → YZ, then X → Y and X → Z. You can split the right side.

**Pseudotransitivity:** If X → Y and WY → Z, then WX → Z.

### Attribute Closure

The closure of an attribute set X, written as X+, is all the attributes that X can functionally determine, directly or through chains of FDs.

To compute X+ under a set of FDs F:

1. Start with result = X
2. For every FD A → B in F, if A ⊆ result, add B to result
3. Repeat until result stops changing

**Example:**

Given: R(A, B, C, D) with FDs: A → B, B → C, A → D

Compute A+:

Start: {A}
A → B applies, so add B: {A, B}
B → C applies, so add C: {A, B, C}
A → D applies, so add D: {A, B, C, D}

So A+ = {A, B, C, D}, which means A is a superkey (it determines every attribute).

**What closure is useful for:**

It tells you whether a set of attributes is a superkey (if X+ contains all attributes), whether a specific FD X → Y is implied by F (check if Y ⊆ X+), and helps identify candidate keys.

### Canonical Cover

A canonical cover Fc is a simplified, minimal set of FDs that is equivalent to the original set F. It has no redundant FDs and no extraneous attributes on either side of any FD.

It is used in the 3NF synthesis algorithm to keep decomposed schemas lean and clean.

---

## 5.3 Normal Forms

Normal forms are benchmarks. They tell you how well-structured a schema is. Each form builds on the previous one and eliminates a specific type of redundancy or problem.

### The Full Progression

**1NF** removes non-atomic values and repeating groups.
**2NF** removes partial dependencies on composite keys.
**3NF** removes transitive dependencies between non-key attributes.
**BCNF** is a stricter version of 3NF where every determinant must be a superkey.
**4NF** removes redundancy from independent multivalued facts.
**5NF** removes redundancy from join dependencies.

Most practical database design targets at least 3NF, and often BCNF.

---

## 5.3.1 First Normal Form (1NF)

### The Rule

A table is in 1NF if every cell contains exactly one atomic value. No cell should contain a list, a set, or a nested structure.

### Why This Matters

The relational model is built on the assumption that each cell holds a single value. SQL operations like WHERE, JOIN, and GROUP BY only make sense when values are atomic. A cell containing "17111111, 17222222" cannot be filtered or joined cleanly.

### Example: Not in 1NF

| StudentID | Name | PhoneNumbers |
|-----------|------|--------------|
| S1 | Sonam | 17111111, 17222222 |
| S2 | Karma | 17333333 |

The PhoneNumbers column violates 1NF because it stores multiple values in one cell.

### Converting to 1NF

Split the multivalued column into separate rows:

| StudentID | Name | PhoneNumber |
|-----------|------|-------------|
| S1 | Sonam | 17111111 |
| S1 | Sonam | 17222222 |
| S2 | Karma | 17333333 |

Now every cell holds exactly one value. The primary key becomes (StudentID, PhoneNumber) since a student can have multiple phone numbers.

Another version of the violation is repeating column groups like Phone1, Phone2, Phone3. These are structurally atomic per cell, but logically they represent the same type of data repeated across columns. The fix is the same: separate rows.

---

## 5.3.2 Second Normal Form (2NF)

### The Rule

A table is in 2NF if it is in 1NF and every non-prime attribute is fully functionally dependent on the entire candidate key, not just part of it.

This only becomes relevant when the candidate key is composite (made up of more than one attribute). A table with a single-attribute key cannot have partial dependencies, so it is automatically in 2NF if it is already in 1NF.

**Prime attribute** is one that appears in at least one candidate key.
**Non-prime attribute** is one that does not appear in any candidate key.
**Partial dependency** is when a non-prime attribute depends on only part of a composite key.

### Example: Not in 2NF

Consider:

**ENROLLMENT(StudentID, CourseID, StudentName, CourseName, Grade)**

The composite key is (StudentID, CourseID).

Functional dependencies present:

- StudentID → StudentName
- CourseID → CourseName
- (StudentID, CourseID) → Grade

The problem is that StudentName depends only on StudentID, not on the full key. CourseName depends only on CourseID. Only Grade depends on both parts of the key together.

These partial dependencies mean the table is not in 2NF. Every time you add a new enrollment for Sonam, you repeat her name. If her name changes, multiple rows need updating.

### Converting to 2NF

Remove the partial dependencies by splitting the table:

**STUDENT(StudentID, StudentName)**

**COURSE(CourseID, CourseName)**

**ENROLLMENT(StudentID, CourseID, Grade)**

Now every non-prime attribute depends on the whole key of its respective table. StudentName depends fully on StudentID. CourseName depends fully on CourseID. Grade depends fully on (StudentID, CourseID). The schema is in 2NF.

---

## 5.3.3 Third Normal Form (3NF)

### The Rule

A table is in 3NF if it is in 2NF and no non-prime attribute is transitively dependent on a candidate key.

A transitive dependency means: the key determines an intermediate attribute, and that intermediate attribute determines another non-key attribute. The second attribute depends on the key indirectly through the middle attribute.

The formal definition: for every nontrivial FD X → A, either X is a superkey, or A is a prime attribute.

### Example: Not in 3NF

**EMPLOYEE(EmpID, EmpName, DeptID, DeptName)**

EmpID is the candidate key.

Functional dependencies:

- EmpID → EmpName, DeptID
- DeptID → DeptName

So EmpID → DeptID and DeptID → DeptName, which means EmpID → DeptName transitively.

DeptName is a non-prime attribute that is transitively dependent on EmpID through DeptID. This is a 3NF violation. Every employee in the same department stores that department's name redundantly.

### Converting to 3NF

Remove the transitive dependency by splitting:

**EMPLOYEE(EmpID, EmpName, DeptID)**

**DEPARTMENT(DeptID, DeptName)**

Now DeptName lives only in the DEPARTMENT table where it belongs. There is no transitive dependency in either table. The schema is in 3NF.

### Why 3NF Is the Practical Target

3NF eliminates the most common redundancy problems in real schemas. It also tends to preserve functional dependencies, meaning constraints can be checked without joining tables. For these reasons, most real-world database designs aim for at least 3NF.

---

## 5.3.4 Boyce-Codd Normal Form (BCNF)

BCNF is a stricter version of 3NF. The rule is: for every nontrivial FD X → Y, X must be a superkey. Period. The exception that 3NF makes for prime attributes does not exist in BCNF.

### When BCNF and 3NF Differ

Most relations in 3NF are also in BCNF. The difference only shows up in tables with overlapping composite candidate keys.

**Example:**

TEACH(Student, Course, Teacher)

Suppose each teacher teaches only one course, but each course can be taught by multiple teachers. FDs: Teacher → Course and (Student, Course) → Teacher.

Candidate keys: (Student, Course) and (Student, Teacher).

The FD Teacher → Course has a left side that is not a superkey, which violates BCNF. But since Course is a prime attribute (part of a candidate key), it does not violate 3NF.

### The Trade-off

BCNF decomposition is always lossless but may not preserve all functional dependencies. 3NF synthesis always preserves dependencies and guarantees lossless join, but allows slightly more redundancy. In practice, BCNF is preferred when dependency preservation is not critical.

### Normal Form Comparison

| Normal Form | Main Condition | What It Removes |
|---|---|---|
| 1NF | Atomic values only | Repeating groups and multivalued cells |
| 2NF | No partial dependency | Redundancy from composite key part-dependence |
| 3NF | No transitive dependency | Redundancy among non-key attributes |
| BCNF | Every determinant is a superkey | Stronger redundancy, may lose some FD preservation |
| 4NF | No non-trivial multivalued dependencies | Redundancy from independent multivalued facts |
| 5NF | No non-trivial join dependencies | Redundancy from join patterns |

---

## 5.4 Functional Dependency Theory

This section digs deeper into the formal machinery behind FDs: how to reason about them systematically, find candidate keys, and simplify sets of dependencies.

### Testing for Superkeys

To check if a set of attributes K is a superkey, compute K+ and check if it contains every attribute in the relation. If yes, K is a superkey.

**Example:**

R(A, B, C, D, E) with FDs: AB → C, C → D, D → E

Is AB a superkey?

AB+ starts as {A, B}
AB → C adds C: {A, B, C}
C → D adds D: {A, B, C, D}
D → E adds E: {A, B, C, D, E}

AB+ = all attributes, so AB is a superkey. Since removing A or B alone would not give a superkey, AB is actually a candidate key.

### Finding All Candidate Keys

To find all candidate keys systematically:

Start by noting which attributes never appear on the right side of any FD. Those attributes must be in every candidate key because nothing determines them. Then use closure to find minimal superkey combinations.

### Extraneous Attributes

An attribute is extraneous in an FD if removing it does not change what the FD set can derive. For example, if you have ABC → D and you can already derive D from AB alone, then C is extraneous in the left side.

Removing extraneous attributes is part of computing the canonical cover.

### Computing a Canonical Cover

The canonical cover Fc is the minimal equivalent of F. To compute it:

1. Apply the union rule to combine FDs with the same left side.
2. For each FD, try removing each attribute from the left side. If removing it still lets you derive the same thing, it is extraneous. Remove it.
3. Try removing each entire FD. If the remaining FDs still imply everything, that FD is redundant. Remove it.

The result is a lean, non-redundant set of FDs used as input to the 3NF synthesis algorithm.

---

## 5.5 Algorithms for Decomposition Using Functional Dependencies

There are two main algorithms for decomposing a schema: one targets BCNF and one targets 3NF.

### BCNF Decomposition Algorithm

1. Start with the original relation R and its set of FDs F.
2. Find a nontrivial FD X → Y in R where X is not a superkey. This is the BCNF violation.
3. Decompose R into:
   - R1 = X ∪ Y (the violating attributes)
   - R2 = R (Y − X) (the original minus the attributes pulled into R1, keeping X as the link)
4. Repeat on R1 and R2 until every relation is in BCNF.

**Guarantees:** Lossless-join decomposition is always achieved. Dependency preservation is not guaranteed.

**Example:**

R(A, B, C) with FDs: A → B, B → C

B → C violates BCNF because B is not a superkey.

Decompose into:
- R1(B, C) to capture B → C
- R2(A, B) to capture A → B

Both are now in BCNF.

### 3NF Synthesis Algorithm

This is the preferred approach when you need to preserve all dependencies.

1. Compute the canonical cover Fc of F.
2. For each FD X → Y in Fc, create a relation schema containing X ∪ Y.
3. Check if any of the created schemas contains a candidate key of the original R. If not, add a new schema that contains just a candidate key.
4. Remove any schema that is entirely contained within another schema.

**Guarantees:** Lossless join, dependency preservation, and all resulting schemas in 3NF.

**Example:**

R(A, B, C, D) with FDs: A → B, B → C, A → D

Canonical cover: same FDs (no redundancy here)

Schemas created:
- From A → B: {A, B}
- From B → C: {B, C}
- From A → D: {A, D}

A is a candidate key. The schema {A, B} contains A, so the candidate key is already represented.

Final schemas: R1(A, B), R2(B, C), R3(A, D). All in 3NF, all dependencies preserved.

### BCNF vs 3NF: When to Choose Which

Use BCNF when stronger redundancy elimination is the priority and you are willing to enforce some constraints at the application level. Use 3NF when you need all constraints to be checkable directly on the individual tables without joins. 3NF is more commonly used in production systems for this reason.

---

## 5.6 Decomposition Using Multivalued Dependencies

Some redundancy cannot be explained by functional dependencies alone. Multivalued dependencies (MVDs) capture a different kind of independence between attributes.

### What a Multivalued Dependency Is

A multivalued dependency X →→ Y means that for a given value of X, the set of Y values is completely independent of the remaining attributes in the relation.

Think of it this way: if a student can have multiple hobbies and multiple languages, and these two facts are independent of each other, then:

- Student →→ Hobby
- Student →→ Language

If you store all three in one table STUDENT(Student, Hobby, Language), you have to list every combination of hobby and language for each student, even though they have nothing to do with each other.

| Student | Hobby | Language |
|---------|-------|----------|
| Sonam | Chess | Dzongkha |
| Sonam | Chess | English |
| Sonam | Reading | Dzongkha |
| Sonam | Reading | English |

If Sonam picks up a new hobby, every language row needs to be duplicated. This redundancy is not caused by any FD violation.

### Fourth Normal Form (4NF)

A relation is in 4NF if, for every nontrivial multivalued dependency X →→ Y, X is a superkey.

To fix the above example, decompose into:

STUDENT_HOBBY(Student, Hobby)
STUDENT_LANGUAGE(Student, Language)

Now there is no cross-product redundancy. Each table captures one independent multivalued fact.

### Relationship Between MVDs and FDs

Every FD is also an MVD. If X → Y, then X →→ Y as well (the set of Y values for a given X just happens to contain exactly one value). The reverse is not true. MVDs are a strictly more general concept.

---

## 5.7 More Normal Forms

Normal form theory extends beyond BCNF and 4NF for completeness, though these higher forms are less common in practice.

### Fifth Normal Form (5NF) / Project-Join Normal Form (PJNF)

A relation is in 5NF if every nontrivial join dependency is implied by its candidate keys. A join dependency says that a relation can be reconstructed by joining several of its projections.

5NF matters in rare scenarios where a table can be losslessly split into three or more projections in ways that are not explained by FDs or MVDs. In practice, reaching 4NF usually handles all the redundancy that most databases encounter.

### Domain-Key Normal Form (DKNF)

A schema is in DKNF if every constraint that applies to it is a logical consequence of domain constraints (what values an attribute can take) and key constraints alone. This is a theoretical ideal: a DKNF relation has no anomalies by construction. However, it is very difficult to achieve in practice, and most design work stops at BCNF or 4NF.

### Practical Guidance on How Far to Normalise

For most undergraduate and professional database work: 1NF through 3NF are the essential baseline. BCNF is the target when possible. 4NF matters when attributes have genuinely independent multivalued data. 5NF and DKNF are academic completeness markers, not everyday design targets.

Interestingly, sometimes designers deliberately de-normalise (move away from higher normal forms) in data warehouses and reporting systems to gain query performance. Normalisation is the right starting point, but the right stopping point depends on the application's actual needs.

---

## 5.8 Atomic Domains and First Normal Form

1NF was introduced in section 5.3, but it is worth revisiting the concept of atomic domains more carefully because whether a value is atomic is not always obvious.

### What Atomic Means

An atomic domain contains values that the database treats as indivisible. This is context-dependent. A full name might be atomic in a simple contact list but should be split into first name and last name in a system that needs to sort or search by last name. An address might be atomic for a logging system but should be split into street, city, and postal code for a delivery system.

The question is not whether a value looks like a single thing, but whether the application needs to access its internal parts separately. If it does, the domain is not atomic for that application.

### Why This Still Matters

Modern databases sometimes offer structured types, arrays, and JSON columns. From a relational theory perspective, storing a JSON object in a single column violates 1NF because the column contains structured, non-atomic data. Whether this is acceptable depends on whether you ever need to query or filter based on the JSON content. If you do, the design is problematic. If you truly treat the JSON as an opaque blob, it is arguably atomic for your purposes.

The original relational model was strict: all domains must be atomic. Practical databases are more flexible, but the underlying reasoning still applies.

---

## 5.9 Database Design Process

Designing a database is not a single step. It is a structured process that moves from understanding what data is needed to deciding exactly how to store it.

### Stage 1: Requirements Analysis

This is the starting point. Talk to users, study existing systems, understand what transactions the application needs to support, what reports it must produce, and what business rules apply. The output is a clear description of data items, constraints, and usage patterns.

### Stage 2: Conceptual Design

Build a high-level model, usually an Entity-Relationship (ER) diagram. Identify entities (the real-world things being modelled), their attributes, and the relationships between them. Define cardinalities (one-to-many, many-to-many) and participation constraints. This stage is database-system independent; it represents meaning, not implementation.

### Stage 3: Logical Design

Convert the ER diagram into a relational schema. Each entity becomes a table. Many-to-many relationships become junction tables. Primary keys and foreign keys are defined. The output is a set of table definitions with attribute names, data types, and constraints.

### Stage 4: Schema Refinement and Normalisation

Apply the normalisation process. Identify functional dependencies, compute closures and canonical covers, check for BCNF or 3NF violations, and decompose as needed. This stage ensures the logical schema is free of redundancy and anomalies.

### Stage 5: Physical Design

Choose indexes, decide on clustering and storage organisation, estimate table sizes, and tune for the expected query workload. This stage is database-system specific. The same logical design may have very different physical implementations in PostgreSQL versus Oracle versus MySQL.

### Stage 6: Security, Authorisation, and Application Design

Define user roles and access privileges. Create views that expose only the data each user should see. Design transaction boundaries. Build application logic that interacts with the database through parameterised queries and stored procedures.

### The Process Is Iterative

In practice, database design does not flow in one clean direction. You will often discover during normalisation that your ER diagram missed a relationship. You will discover during application design that a query pattern you did not anticipate is extremely common, pushing you back to reconsider indexes or even schema structure. Good design involves cycling through these stages with increasing refinement.

---

## 5.10 Modelling Temporal Data

Most relational tables capture the current state of the world. But many real applications need to track how data changes over time, not just what it is right now.

### The Core Problem

A standard employee salary table might look like:

| EmpID | Salary |
|-------|--------|
| E1 | 45000 |

This tells you what the current salary is. It cannot answer: "What was Sonam's salary in 2022?" or "When did this salary take effect?" For these questions, you need temporal data.

### Valid Time vs Transaction Time

**Valid time** is the period during which a fact is true in the real world. For example, an employee had a salary of 45000 from January 2022 to December 2023, then 52000 from January 2024 onwards. Valid time represents real-world truth.

**Transaction time** is the period during which a fact was stored in the database. This records when data was entered or corrected. It is useful for auditing (what did the database say on a given date?) and for recovering from accidental changes.

**Bitemporal data** stores both valid time and transaction time. This is the most complete picture but also the most complex to design and query.

### How to Model Temporal Data Practically

The most common approach is to add start and end date columns to a table:

```sql
CREATE TABLE EmployeeSalary (
  EmpID INT,
  Salary DECIMAL(10,2),
  StartDate DATE,
  EndDate DATE,
  PRIMARY KEY (EmpID, StartDate)
);
```

A currently active record can have EndDate set to a very large date like '9999-12-31' or NULL to indicate it is open-ended.

| EmpID | Salary | StartDate | EndDate |
|-------|--------|-----------|---------|
| E1 | 45000 | 2022-01-01 | 2023-12-31 |
| E1 | 52000 | 2024-01-01 | 9999-12-31 |

To find a salary as of a specific date:

```sql
SELECT Salary
FROM EmployeeSalary
WHERE EmpID = 'E1'
  AND StartDate <= '2023-06-15'
  AND EndDate >= '2023-06-15';
```

### Complications Temporal Design Introduces

Keys become more complex. A primary key on EmpID alone no longer works because the same employee appears in multiple rows. You usually key on (EmpID, StartDate) or use a surrogate key.

Constraints become harder to enforce. You need to ensure that salary periods for the same employee do not overlap, and that there are no gaps unless intended. Standard SQL constraints cannot express these period-based rules cleanly; they typically require triggers or application-level checks.

Queries become more verbose. Simple lookups now require date range filters. Joins between two temporal tables require matching valid time periods, which is significantly more complex than a standard join.

### Where Temporal Modelling Is Used

Temporal modelling appears in payroll systems (track salary history), healthcare (track medication prescribed over a time period), legal and compliance systems (what policy was in effect on a given date), financial systems (track account balances over time), and auditing systems (who changed what, and when).

Newer SQL standards (SQL:2011 and later) have introduced native support for temporal tables with PERIOD definitions and built-in temporal query syntax, but many production databases still use the manual start/end date approach.
