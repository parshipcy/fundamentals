# DBMS Architecture

## 1. View of Data: Three-Schema Architecture

A DBMS stores data, but different users do not need to see every detail. **Data abstraction** means hiding unnecessary details and showing each user only the information they need.

The three-schema architecture divides the database into three levels. Its main purpose is to let different users have different views of the same database while the data is stored only once.

### A. Physical Level (Internal Level)

- The **lowest level** of abstraction.
- Explains **how and where data is physically stored**.
- Deals with low-level storage structures, storage allocation, compression, encryption, and efficient ways to access data.
- **Goal:** Store and access data efficiently.

**Example:** A college database may store student records in files on a disk and use an index to find a student's record faster. These storage details belong to the physical level.

### B. Logical Level (Conceptual Level)

- Describes **what data is stored** and **how different data items are related**.
- Defines the overall logical design of the database.
- Users working at this level do not need to know how the data is physically stored.
- The DBA uses this level to decide what information the database should contain.
- **Goal:** Make the database structure easy to understand and use.

**Example:** A college database contains `Student`, `Course`, and `Teacher` entities, with relationships such as a student enrolling in a course. The logical level describes these entities and relationships, not the disk location of their records.

### C. View Level (External Level)

- The **highest level** of abstraction.
- Shows each user or user group only the part of the database they need.
- A view is also called an **external schema** or **subschema**.
- Different users can have different views of the same database.
- Views also help with security by hiding restricted data.

**Example:** In a college database:
- A student can see their own marks and course details.
- A teacher can see marks for the students in their classes.
- The accounts department can see fee information.

Each user sees a relevant view instead of the entire database.

### Three levels at a glance

| Level | Main question | What it describes |
|---|---|---|
| External / View | What does this user see? | A user's view of selected data |
| Logical / Conceptual | What data is stored? | Data, entities, and relationships |
| Physical / Internal | How is data stored? | Files, storage structures, and access methods |

### Three-Schema Architecture Diagram

```text
       USER GROUP A                  USER GROUP B
            |                             |
     +--------------+              +--------------+
     | External     |              | External     |
     | Schema A     |              | Schema B     |
     +--------------+              +--------------+
             \                         /
              \  External-Conceptual  /
               \      Mapping        /
                +-------------------+
                |  Conceptual Level |
                | (Logical Schema)  |
                +-------------------+
                         |
                 Conceptual-Internal
                       Mapping
                         |
                +-------------------+
                |   Internal Level  |
                | (Physical Schema) |
                +-------------------+
                         |
                    +----------+
                    | Database |
                    +----------+
```

**Remember:** External = user view, Logical = database design, Physical = storage details.

---

## 2. Instances and Schemas

These two terms describe different things in a database.

### Instance

An **instance** is the actual data stored in the database at a particular moment. It can change whenever records are inserted, updated, or deleted.

**Example:** At 10 AM, a student table contains 100 records. After a new student is added, it contains 101 records. The database instance has changed.

### Schema

A **schema** is the overall structure or design of the database. It defines things such as tables, fields, and their data types. It usually does not change frequently.

**Example:** A `Student` table may be defined with `Student_ID`, `Name`, and `Age` columns. This table structure is part of the schema. The actual student rows are the instance.

```text
SCHEMA (structure)                  INSTANCE (actual data)
+----------------------+            +-----------------------------+
| Student              |            | Student_ID | Name | Age      |
|----------------------|            |------------|------|----------|
| Student_ID: INTEGER  |            | 101        | Amit | 20       |
| Name: TEXT           |            | 102        | Riya | 21       |
| Age: INTEGER         |            | 103        | John | 19       |
+----------------------+            +-----------------------------+
       Usually stable                    Can change frequently
```

### Types of Schema

1. **Physical schema:** Describes how data is stored.
2. **Logical schema:** Describes what data is stored and its structure. It is especially important to application programmers because applications are built around this structure.
3. **External schemas (subschemas):** Describe the different views provided to users.

### Physical Data Independence

**Physical data independence** means that changes to the physical storage structure should not require changes to the logical schema or application programs.

**Example:** The database administrator changes how student records are stored on disk. The application that displays student details should continue to work without needing to know about that storage change.

---

## 3. Data Models

A **data model** is a set of concepts used to describe the design of a database at the logical level.

It helps describe:
- The data stored in the database.
- Relationships between data items.
- The meaning of the data (data semantics).
- Rules that keep data valid and consistent (consistency constraints).

### Common Data Models

- **ER (Entity-Relationship) model:** Describes entities and the relationships between them.
- **Relational model:** Organizes data into tables made of rows and columns.
- **Object-oriented model:** Represents data using objects.
- **Object-relational model:** Combines ideas from relational and object-oriented models.

**Example:** In a college database, the ER model can describe `Student` and `Course` as entities and `Enrolls` as their relationship. In a relational database, this information can be represented using tables.

---

## 4. Database Languages

A database language is used to define the database structure and work with the data. SQL commonly provides both types of language features.

### A. DDL: Data Definition Language

DDL is used to **define or change the database schema**. It can also specify rules, called constraints, that help keep data valid. These constraints are checked when the database is updated.

**Example:** Creating a table and defining its columns is a DDL task.

```sql
CREATE TABLE Student (
    Student_ID INT,
    Name VARCHAR(50),
    Age INT
);
```

### B. DML: Data Manipulation Language

DML is used to work with the data stored in the database. Its main operations are:

1. **Retrieval:** Read or fetch data.
2. **Insertion:** Add new data.
3. **Deletion:** Remove data.
4. **Updating:** Modify existing data.

A **query language** is the part of DML used to request information from the database.

**Examples:**

```sql
-- Retrieval
SELECT * FROM Student;

-- Insertion
INSERT INTO Student (Student_ID, Name, Age)
VALUES (101, 'Amit', 20);

-- Updating
UPDATE Student SET Age = 21 WHERE Student_ID = 101;

-- Deletion
DELETE FROM Student WHERE Student_ID = 101;
```

---

## 5. How Do Application Programs Access a Database?

Applications written in **host programming languages** such as C, C++, or Java can interact with a DBMS.

They send database statements and receive results through an **API (Application Programming Interface)**.

**Example:** A banking application may be written in Java. When it needs to display an account balance, it sends a database query and receives the result.

### Common APIs

- **ODBC (Open Database Connectivity):** An API used by applications to communicate with databases.
- **JDBC (Java Database Connectivity):** An API used by Java applications to communicate with databases.

### Basic Flow

```text
Application (C / C++ / Java)
             |
             | Database API (ODBC / JDBC)
             v
            DBMS
             |
             v
          Database
             |
             v
      Result returned to app
```

---

## 6. Database Administrator (DBA)

A **Database Administrator (DBA)** is the person who has central control over the database and the programs that access it.

### Main Functions of a DBA

1. **Schema definition:** Defines the database structure.
2. **Storage and access methods:** Decides how data is stored and accessed.
3. **Schema and physical organization modifications:** Makes required changes to the database design or physical organization.
4. **Authorization control:** Decides who is allowed to access particular data.
5. **Routine maintenance:** Performs regular maintenance, including:
   - Periodic backups.
   - Applying security patches.
   - Installing upgrades.

**Example:** In a college database, the DBA may allow teachers to update marks but prevent students from changing them. The DBA also arranges backups to help recover data if something goes wrong.

---

## 7. DBMS Application Architectures

Application architecture describes how the application, client, application server, and database are arranged and communicate.

### A. One-Tier Architecture (1-Tier)

- The application, DBMS, and database are all present on the **same machine**.
- The user works directly on that machine.

**Example:** A simple database application installed and used on one computer, with its database stored on that same computer.

```text
+----------------------------------+
|           One Machine            |
|                                  |
|   User -> Application -> DBMS    |
|                         |        |
|                      Database   |
+----------------------------------+
```

### B. Two-Tier Architecture (2-Tier)

- The application is divided into **two components**: a client and a database server.
- The client runs the user-facing application and sends database queries to the DBMS on the server.
- APIs such as ODBC and JDBC can be used for communication between the client and server.

**Example:** A desktop banking application connects directly to a database server to retrieve account information.

```text
+----------------------+        Network       +----------------------+
|        CLIENT        |  ------------------>  |        SERVER        |
|                      |                       |                      |
|  User                |                       |  Database System     |
|    |                 |                       |        |             |
|  Application         |                       |    Database         |
+----------------------+                       +----------------------+
       Sends database queries --------------------->
       <--------------------- Returns query results
```

### C. Three-Tier Architecture (3-Tier)

The application is divided into **three logical components**:

1. **Client tier:** The frontend used by the user. It does not make direct database calls.
2. **Application server tier:** Handles business logic, meaning it decides what action should happen for a particular request or condition.
3. **Database tier:** Stores and manages the data.

The client communicates with the application server, and the application server communicates with the database.

**Example:** In an online shopping website, the browser sends an order request to the application server. The server checks the order rules and then reads or updates the database.

```text
+------------------------------+
|          CLIENT              |
|                              |
|  User -> Frontend / UI       |
+------------------------------+
               |
             Network
               |
               v
+------------------------------+
|      APPLICATION SERVER      |
|                              |
|  Business logic and rules    |
+------------------------------+
               |
               v
+------------------------------+
|        DATABASE SYSTEM       |
|                              |
|       Stored data            |
+------------------------------+
```

### Advantages of Three-Tier Architecture

1. **Scalability:** Multiple application servers can be distributed to handle more users or requests.
2. **Data integrity:** The application server acts as a middle layer and controls how clients access or change data, reducing the chances of data corruption.
3. **Security:** The client cannot directly access the database, which provides an additional layer of protection.
