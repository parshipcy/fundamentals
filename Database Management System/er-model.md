# Entity-Relationship (ER) Model
 
## 1. Data Model

A **data model** is a collection of concepts used to describe:

- What data is stored.
- How different data items are related.
- What the data means.
- What rules or constraints the data must follow.

**Example:** In a college database, a data model describes Students, Courses, and the relationship between them (a student attends a course).

## 2. ER Model

The **Entity-Relationship (ER) Model** is a high-level data model. It represents a real-world system using:

1. **Entities:** The objects we want to store information about.
2. **Relationships:** The connections between those objects.
3. **Attributes:** The properties that describe those objects.

An **ER diagram (ERD)** is the graphical representation of an ER model. It acts like a blueprint for designing a database before creating its tables.

## 3. Entity

An **entity** is a real-world object or thing that can be identified separately from other objects.

Examples: a student, customer, employee, book, or loan.

A college student is one entity. Another student is a different entity.

### 3.1 Strong Entity

A **strong entity** can be uniquely identified using its own attributes. It has its own primary key.

**Example:** `STUDENT` can be identified by `Student_ID`.

### 3.2 Weak Entity

A **weak entity** cannot be uniquely identified using only its own attributes. It depends on a strong (owner) entity for identification and existence.

**Example:**

- `LOAN` is the strong entity.
- `PAYMENT` is the weak entity because a payment belongs to a particular loan.
- Each loan may have payment numbers such as 1, 2, and 3. A payment number may repeat for another loan.

So, a payment can be identified using both `Loan_No` and `Installment_No`.

**Remember:** A weak entity depends on its owner entity. It usually has a **partial key** (also called a discriminator), which identifies it only within its owner.

### 3.3 Entity Set

An **entity set** is a collection of entities of the same type that share the same attributes.

- One student = an entity.
- All students in a college = the `STUDENT` entity set.
- All bank customers = the `CUSTOMER` entity set.

## 4. Attributes

An **attribute** is a property or characteristic of an entity. Each entity has a value for its attributes.

Example: A `STUDENT` entity may have:

- `Student_ID`
- `Name`
- `Standard`
- `Course`
- `Batch`
- `Contact_Number`
- `Address`

### Domain of an Attribute

A **domain** is the set of permitted values for an attribute.

**Examples:**

- `Age`: valid positive whole numbers within the allowed range.
- `Gender`: values allowed by the database design.
- `Student_ID`: values that follow the college's ID format.

### 4.1 Types of Attributes

#### A. Simple Attribute

Cannot be meaningfully divided into smaller attributes.

**Examples:** Student ID, account number, roll number.

#### B. Composite Attribute

Can be divided into smaller components.

**Examples:**

- `Name` -> First_Name, Middle_Name, Last_Name.
- `Address` -> Street, City, State, PIN_Code.

Use a composite attribute when the database may need to access its parts separately.

#### C. Single-Valued Attribute

Has only one value for each entity.

**Examples:** Student_ID, date of birth, loan number.

#### D. Multi-Valued Attribute

Can have more than one value for a single entity.

**Examples:** Contact numbers of a student, nominee names, or an employee's skills.

A limit can be applied, such as allowing at most two contact numbers.

#### E. Derived Attribute

Its value is calculated from another attribute or set of attributes.

**Example:** Age can be calculated from Date of Birth.

> An attribute can belong to more than one category. For example, a phone number is usually simple and single-valued, while a student's contact numbers are multi-valued.

## 5. NULL Value

`NULL` means an attribute does not currently have a value. It is different from zero, an empty string, or `false`.

A NULL value may mean:

1. **Not applicable:** The value does not apply to the entity.
   - Example: Middle name is NULL for a person who has no middle name.
2. **Unknown / not yet known:** The value exists, but it is not known yet.
   - Example: An employee's salary has not yet been confirmed.
3. **Missing:** The value should have been recorded, but the entry is missing.
   - Example: A customer's name field was accidentally left blank.

**Important:** NULL does not tell us which of these meanings applies unless the database or application provides that context.

## 6. Relationships

A **relationship** is an association between two or more entities.

Examples:

- A person owns a vehicle.
- A parent has a child.
- A customer borrows a loan.
- A student attends a course.

### 6.1 Strong and Weak Relationships

- **Strong relationship:** Connects independent (strong) entities. Example: `STUDENT` attends `COURSE`.
- **Weak / identifying relationship:** Connects a weak entity to its owner entity. Example: `LOAN` has `PAYMENT` records.

A weak entity depends on its owner for identification and existence.

### 6.2 Degree of a Relationship

The **degree** is the number of entity sets participating in a relationship.

| Degree | Meaning | Example |
|---|---|---|
| Unary (recursive) | One entity set participates | Employee (say a manager) manages Employee |
| Binary | Two entity sets participate | Student attends Course |
| Ternary | Three entity sets participate | Employee works on a Job at a Branch |

**Binary relationships are the most common.**

## 7. Relationship Constraints

Constraints specify how entities are allowed to participate in relationships. There are two main types:

1. Mapping cardinality (cardinality ratio).
2. Participation constraint (minimum cardinality).

### 7.1 Mapping Cardinality / Cardinality Ratio

It tells us how many entities of one entity set can be associated with an entity of another set.

| Type | Meaning | Example |
|---|---|---|
| One-to-one (1:1) | One A is related to at most one B, and one B to at most one A | Citizen - Aadhaar Card |
| One-to-many (1:N) | One A can be related to many B entities; each B is related to at most one A | Citizen - Vehicles |
| Many-to-one (N:1) | Many A entities can be related to one B entity | Many Courses - One Professor |
| Many-to-many (M:N) | Many A entities can be related to many B entities | Students - Courses |

**Easy way to remember:**

- `1:1` -> one on both sides.
- `1:N` -> one on the first side, many on the second.
- `N:1` -> many on the first side, one on the second.
- `M:N` -> many on both sides.

#### ER diagram: Student attends Course (many-to-many)

![Student attends Course ER diagram (many-to-many)](assets/student-course-er-diagram.png)

#### Student - Course ER Diagram

- **Entities:** Student and Course.
- **Attributes:**
  - Student: `Student_ID` (Primary Key), `Name`.
  - Course: `Course_ID` (Primary Key), `Course_Name`.
- **Relationship:** `Attends` connects Student and Course.
- **Cardinality:** Many-to-Many (M:N).
  - One student can attend multiple courses.
  - One course can have multiple students.
- **Student → Course:** Partial Participation. A student may not attend any course.
- **Course → Student:** Partial Participation. A course may have no students enrolled.
- **Single line on both sides:** Represents Partial Participation.

A student can attend multiple courses, and a course can be attended by multiple students.

### 7.2 Participation Constraints

Participation tells us whether participation in a relationship is compulsory or optional. It is also called a **minimum cardinality constraint**.

#### A. Partial Participation

Not every entity must participate in the relationship. Minimum participation is zero.

**Example:** A customer may exist in the bank database without borrowing any loan.

#### B. Total Participation

Every entity must participate in at least one instance of the relationship. Minimum participation is one.

**Example:** Every loan must belong to a customer. A loan cannot exist in the system without a customer.

**Important:** A weak entity has total participation in its identifying relationship because it cannot exist independently. A strong entity may have either partial or total participation. For example, payment can be a weak entity that depends on Loan for its existence and identification.

### Customer borrows Loan

![Customer borrows Loan ER diagram (partial and total participation)](assets/customer-loan-er-diagram.png)

One customer may borrow multiple loans; each loan belongs to one customer.

#### Customer – Loan ER Diagram

- **Entities:** Customer and Loan.
- **Attributes:**
  - Customer: `Cust_ID` (Primary Key), `Name`.
  - Loan: `Loan_no` (Primary Key), `Amount`.
- **Relationship:** `Borrow` connects Customer and Loan.
- **Customer → Loan:** Partial Participation. A customer may or may not take a loan.
- **Loan → Customer:** Total Participation. Every loan must belong to a customer.
- **Double line:** Represents Total Participation.
- **Single line:** Represents Partial Participation.

## 8. ER diagram figures and symbols

![Common ER diagram figures and symbols](assets/er-diagram-figures-symbols.jpg)