# Relational Model

## 1. What is the Relational Model?

The **Relational Model (RM)** organises data in the form of **relations**, which are commonly represented as tables.

- A **Relational Database** is a collection of tables.
- Each table has a unique name.
- A table stores related information in rows and columns.
- Examples of relational DBMSs: Oracle, IBM, MySQL, and MS Access.

### Example: `Student` relation

| Student_ID | Name | Age |
|---|---|---:|
| 101 | Asha | 20 |
| 102 | Rahul | 21 |
| 103 | Neha | 19 |

In this example:

- **Relation:** `Student` (the table).
- **Tuple:** One complete row, such as `(101, Asha, 20)`.
- **Attributes:** `Student_ID`, `Name`, and `Age` (the columns).
- **Domain:** The set of permitted values for an attribute. For example, `Age` may contain valid whole-number ages.
- **Relation schema:** The design/structure of the table: `Student(Student_ID, Name, Age)`.

### Degree and Cardinality

| Term | Meaning | Example above |
|---|---|---:|
| **Degree** | Number of attributes (columns) in a relation | 3 |
| **Cardinality** | Number of tuples (rows) in a relation | 3 |

**Remember:** Degree = columns; Cardinality = rows.

## 2. Important Properties of a Relation (Table)

1. Every relation must have a unique name.
2. Each cell should contain an **atomic value**, meaning one indivisible value.
3. Every attribute/column in a table must have a unique name.
4. Every tuple/row must be unique.
5. The order of rows and columns does not have significance.
6. Tables must follow integrity constraints to maintain consistent data.

### What does atomic mean?

| Student_ID | Name | Phone |
|---|---|---|
| 101 | Asha | 900000000 |

The `Phone` cell contains one value. A cell containing `910000000, 920000000` would store multiple values in one field, so it would not be atomic in the basic relational model.

## 3. Relational Model Keys

A **key** is an attribute or a set of attributes used to identify rows in a table.

### 3.1 Super Key (SK)

A **Super Key** is any set of one or more attributes that can uniquely identify each row.

Example: Assume `Student_ID` is unique in the following table.

| Student_ID | Email | Name |
|---|---|---|
| 101 | asha@example.com | Asha |
| 102 | rahul@example.com | Rahul |

Possible super keys include:

- `{Student_ID}`
- `{Email}` (assuming every email is unique)
- `{Student_ID, Name}`

A super key may contain extra attributes that are not needed for unique identification.

### 3.2 Candidate Key (CK)

A **Candidate Key** is a minimal super key. It uniquely identifies a row and has no unnecessary attribute.

For the example above, assuming both `Student_ID` and `Email` are unique:

- Candidate key: `Student_ID`
- Candidate key: `Email`
- `{Student_ID, Name}` is not a candidate key because `Name` is unnecessary.

A candidate key must not be NULL.

### 3.3 Primary Key (PK)

A **Primary Key** is the candidate key selected to identify rows in a table.

- It must be unique.
- It cannot be NULL.
- A table has one selected primary key (which may consist of more than one column).

Example: `Student_ID` is selected as the primary key.

| Student_ID (PK) | Name |
|---|---|
| 101 | Asha |
| 102 | Rahul |

### 3.4 Alternate Key (AK)

An **Alternate Key** is a candidate key that was not selected as the primary key.

In the example, if `Student_ID` is the primary key and `Email` is also a candidate key, then `Email` is an alternate key.

### Key types at a glance

| Key | Simple meaning |
|---|---|
| Super Key | Any attribute set that uniquely identifies a row; may contain extra attributes |
| Candidate Key | Minimal super key; no unnecessary attributes |
| Primary Key | Candidate key selected as the main identifier |
| Alternate Key | Candidate key not selected as the primary key |

**Relationship:** Every candidate key is a super key, but every super key is not necessarily a candidate key.

### 3.5 Foreign Key (FK)

A **Foreign Key** is an attribute (or set of attributes) in one table that refers to a key, usually the primary key, in another table.

It connects two tables and helps cross-reference their records.

#### Example

**Department table (parent/referenced table)**

| Dept_ID (PK) | Department_Name |
|---|---|
| 10 | CSE |
| 20 | ECE |

**Student table (child/referencing table)**

| Student_ID (PK) | Name | Dept_ID (FK) |
|---|---|---|
| 101 | Asha | 10 |
| 102 | Rahul | 20 |
| 103 | Neha | NULL |

- `Department.Dept_ID` is the **Primary Key**.
- `Student.Dept_ID` is the **Foreign Key**.
- `Department` is the **referenced/parent** table.
- `Student` is the **referencing/child** table.
- `Student.Dept_ID = 10` refers to the CSE department.
- A foreign key can be NULL when the relationship is optional, unless the column is also declared `NOT NULL`.

```mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : has
    DEPARTMENT {
        int Dept_ID PK
        string Department_Name
    }
    STUDENT {
        int Student_ID PK
        string Name
        int Dept_ID FK
    }
```

### 3.6 Composite Key

A **Composite Key** is a primary key formed using two or more attributes.

Example: A student can enrol in many courses, and a course can have many students. The pair `(Student_ID, Course_ID)` identifies one enrolment.

| Student_ID (PK part) | Course_ID (PK part) | Grade |
|---|---|---|
| 101 | DBMS | A |
| 101 | OS | B |
| 102 | DBMS | A |

Here, the combined key `(Student_ID, Course_ID)` is unique. Neither column alone is enough to identify an enrolment row.

### 3.7 Compound Key

**Compound Key** is a primary key formed using two foreign keys.

Example: In the `Enrollment` table, both `Student_ID` and `Course_ID` are foreign keys and together form the primary key.

| Student_ID (FK, PK part) | Course_ID (FK, PK part) |
|---|---|
| 101 | DBMS |
| 101 | OS |
| 102 | DBMS |

Composite key: primary key formed using at least two attributes.  
Compound key: primary key formed using two foreign keys.

### 3.8 Surrogate Key

A **Surrogate Key** is an artificial/synthetic key generated by the database, usually an integer. It can be used as a primary key.

Example:

| Order_ID (generated PK) | Customer_Name |
|---:|---|
| 1 | Asha |
| 2 | Rahul |
| 3 | Neha |

The database generates `Order_ID`; it does not need to come from a real-world property of the customer or order.

## 4. Integrity Constraints

**Integrity constraints** are rules that keep database data correct and consistent. They help prevent invalid or accidental changes during CRUD operations.

CRUD means:

- **C**reate: insert new data.
- **R**ead: retrieve data.
- **U**pdate: modify existing data.
- **D**elete: remove data.

### 4.1 Domain Constraints

A **Domain Constraint** restricts the values that can be stored in an attribute. It defines the allowed domain and data type.

Examples:

| Attribute | Domain / Rule |
|---|---|
| `Age` | Must be an integer within an allowed range |
| `Email` | Must follow the chosen email format |
| `Birth_Year` | For a particular enrolment rule, must be less than 2002 |

Enrolment should be allowed only for a candidate whose birth year is earlier than 2002.

### 4.2 Entity Constraints

An **Entity Constraint** requires every relation (table) to have a primary key.

- A primary key must uniquely identify each row.
- A primary key cannot be NULL.

Example: `Student_ID` must be present and unique for every student.

### 4.3 Referential Constraints

A **Referential Constraint** is specified between two relations (tables). It maintains consistency between their rows.

Rule: Every non-NULL foreign-key value in the referencing (child) table must match a key value in the referenced (parent) table.

Example:

**Department (parent)**

| Dept_ID (PK) | Name |
|---|---|
| 10 | CSE |
| 20 | ECE |

**Student (child)**

| Student_ID | Dept_ID (FK) | Valid? |
|---|---:|---|
| 101 | 10 | Yes: 10 exists in Department |
| 102 | 20 | Yes: 20 exists in Department |
| 103 | NULL | Allowed if the relationship is optional |
| 104 | 99 | No: 99 does not exist in Department |

This prevents a student record from referring to a department that does not exist.

## 5. Six Key Constraints

| Constraint | Meaning | Example |
|---|---|---|
| **NOT NULL** | A column must have a value; it cannot be NULL | Student name is required |
| **UNIQUE** | Values in a column (or column combination) must be unique | No two students share the same email |
| **DEFAULT** | Supplies a value when no value is provided | Status defaults to `Active` |
| **CHECK** | Allows only values that satisfy a condition | Age must be at least 16 |
| **PRIMARY KEY** | Uniquely identifies each row; must be unique and NOT NULL | `Student_ID` |
| **FOREIGN KEY** | Links one table to a key in another table | `Dept_ID` in Student refers to Department |

### SQL Example

```sql
CREATE TABLE Department (
    Dept_ID INT PRIMARY KEY,
    Department_Name VARCHAR(50) NOT NULL
);

CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(60) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age >= 16),
    Status VARCHAR(20) DEFAULT 'Active',
    Dept_ID INT,
    FOREIGN KEY (Dept_ID) REFERENCES Department(Dept_ID)
);
```

What the constraints do here:

- `Student_ID INT PRIMARY KEY`: unique and not NULL.
- `Name ... NOT NULL`: every student must have a name.
- `Email ... UNIQUE`: duplicate email values are not allowed.
- `Age ... CHECK (Age >= 16)`: age must satisfy the condition.
- `Status ... DEFAULT 'Active'`: uses `Active` when no value is supplied.
- `Dept_ID ... FOREIGN KEY`: department reference must exist in the parent table, or be NULL if allowed.
