# Introduction to DBMS

## 1. What is Data?
- **Data** is a collection of raw facts, such as text, numbers, observations, figures, and symbols.
- Data has no clear meaning or purpose on its own. It becomes useful after it is processed.
- Data is usually represented in a form that a computer can store and process.

**Example:** `20, 25, 30` are raw data values. Their meaning is unclear until we know what they represent.

## 2. Types of Data

### A. Quantitative Data
- Data represented in **numbers**.
- Examples: weight, volume, and cost.

### B. Qualitative Data
- **Descriptive** data that is not numerical.
- Examples: name, gender, and hair colour.

## 3. What is Information?
- **Information** is data that has been processed, organized, and given meaning.
- It provides context and helps in decision-making.
- Information is created by analyzing and interpreting data.

**Example:** From data about 100 senior citizens, we may find:
- The sex ratio is 1:1.
- There are 100 newborn babies.

These meaningful conclusions are information.

## 4. Data vs Information

| Data | Information |
|---|---|
| Raw facts. | Processed and organized data. |
| May not have a clear meaning on its own. | Has meaning and context. |
| Individual facts or values. | Gives a useful picture or conclusion. |
| Not enough for proper decision-making. | Helps in decision-making. |

**Remember:** Information depends on data, but data does not depend on information.

## 5. What is a Database?
- A **database** is an organized collection of data stored in a way that makes it easy to access, manage, and update.
- A database helps store data systematically.

## 6. What is a DBMS?
- **DBMS (Database Management System)** is a collection of related data and programs used to access and manage that data.
- The collection of data is called the **database**.
- A DBMS helps users and applications store, retrieve, and manage data efficiently.
- It supports operations such as:
  - **Addition** (inserting data)
  - **Access** (retrieving data)
  - **Updating** (changing data)
  - **Deletion** (removing data)

### Basic DBMS Structure

```text
             +---------+
             |   App   |
             +----+----+
                  |
                 API
                  |
+----------+   +--v---+   +----------+
| Database |<->| DBMS |<->|   User   |
+----------+   +--+---+   +----------+
                  |
                 API
                  |
             +----v----+
             |   App   |
             +---------+
```

The DBMS acts as an interface between the database and users or applications.

## 7. DBMS vs File Systems

A traditional file-processing system has several disadvantages. A DBMS helps address these problems.

| File System Problem | Simple Meaning |
|---|---|
| Data redundancy and inconsistency | The same data may be stored in multiple places, causing duplicates or conflicting values. |
| Difficulty in accessing data | Finding the required data can be difficult. |
| Data isolation | Data is stored in separate files, making it hard to combine. |
| Integrity problems | It can be difficult to maintain correct and valid data. |
| Atomicity problems | A task may be left incomplete if a failure occurs in the middle. |
| Concurrent-access anomalies | Simultaneous updates by multiple users may cause incorrect results. |
| Security problems | Controlling who can view or change data can be difficult. |

**Why use a DBMS?** It helps reduce these problems by providing organized data management, controlled access, and reliable data operations.
