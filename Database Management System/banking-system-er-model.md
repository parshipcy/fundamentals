# ER Diagram Construction (Banking System)

## 1. Steps to Draw an ER Diagram

An **Entity-Relationship (ER) diagram** represents the data in a system, the attributes of that data, and how the entities are connected.

Follow these steps:

1. **Identify entity sets:** Find the main objects about which data must be stored.
2. **Identify attributes and their types:** List the properties of each entity, such as its ID, name, and address. Mark keys, composite, multivalued, and derived attributes.
3. **Identify relationships and constraints:** Decide how entities are connected. Specify:
   - **Mapping cardinality:** 1:1, 1:N, N:1, or M:N.
   - **Participation:** Total or partial.

**Example:** In a college system, `Student` and `Course` are entities, `Student_ID` and `Course_ID` are attributes, and `Attends` is a relationship between them.

## 2. Banking System: Understand the Scenario

Its main requirements are:

- A bank has many branches.
- Customers have accounts and can borrow loans.
- A customer is associated with a banker (an employee).
- The bank has employees.
- Accounts can be **Savings Accounts** or **Current Accounts**.
- A loan is originated by a branch.
- A loan can have multiple payments or instalments.

## 3. Identify the Entity Sets

An **entity** is a distinguishable real-world object. An **entity set** is a collection of similar entities.

| Entity set | Meaning | Type |
|---|---|---|
| `Branch` | A bank branch | Strong entity |
| `Customer` | A person who uses banking services | Strong entity |
| `Employee` | A bank employee / banker | Strong entity |
| `Account` | Common account information | Generalised entity (superclass) |
| `Saving_Account` | A savings account | Subclass of Account |
| `Current_Account` | A current account | Subclass of Account |
| `Loan` | A loan issued by the bank | Strong entity |
| `Payment` | An instalment/payment belonging to a loan | Weak entity |

### Strong and weak entities in this model

- **Strong entities:** Branch, Customer, Employee, and Loan. Each has its own key.
- **Weak entity:** Payment. It depends on a Loan for its identification and existence. It is drawn with a double rectangle and connected to Loan through the identifying relationship `loan-payment`.
- **Account:** A generalised entity used to store attributes shared by Savings and Current Accounts.

**Weak-entity example:** A payment is meaningful as an instalment of a particular loan. A typical key for it is the combination `(Loan_Number, Payment_No)`, where `Payment_No` identifies an instalment within that loan.

## 4. Identify the Attributes

An **attribute** describes a property of an entity. A **primary key (PK)** uniquely identifies an entity.

### 4.1 Attributes of each entity

| Entity | Attributes |
|---|---|
| Branch | `Name`, `City`, `Assets`, `Liabilities` |
| Customer | `Cust_ID` (PK), `Name`, `Address`, `Contact_No`, `DOB`, `Age` |
| Employee | `Emp_ID` (PK), `Name`, `Contact_No`, `Start_Date`, `Dependent_Name`, `Years_of_Service` |
| Account | `Account_No` (PK), `Balance` |
| Saving_Account | `Interest_Rate`, `Daily_Withdrawal_Limit` |
| Current_Account | `Per_Transaction_Charges`, `Overdraft_Amount` |
| Loan | `Loan_Number` (PK), `Amount` |
| Payment | `Payment_No`, `Payment_Date`, `Payment_Amount` |

The Savings and Current Account subclasses **inherit** `Account_No` and `Balance` from `Account`. Do not repeat those common attributes in both subclasses.

### 4.2 Types of attributes used in the banking model

| Attribute type | Meaning | Banking example |
|---|---|---|
| Key attribute | Uniquely identifies an entity | `Cust_ID`, `Emp_ID`, `Loan_Number` |
| Simple attribute | Cannot be meaningfully divided further | `Name` |
| Composite attribute | Can be divided into smaller parts | `Address` → Street, City, State, PIN Code |
| Multivalued attribute | Can have more than one value for one entity | Customer `Contact_No`; Employee `Dependent_Name` in the attribute list |
| Derived attribute | Calculated from another stored value | `Age` from `DOB`; `Years_of_Service` from `Start_Date` |
| Single-valued attribute | Has one value for each entity | Employee `Start_Date` |

**Example of a derived attribute:** If a customer was born in 2004, their age can be calculated from their date of birth. Therefore, the database may store `DOB` and derive `Age` when needed.

**Example of a composite attribute:** An address can be stored as separate parts:

```text
Address
├── Street
├── City
├── State
└── PIN_Code
```

## 5. Generalisation: Account, Savings Account and Current Account

A **generalised entity** stores the attributes common to multiple specialised entity sets.

Both Savings Accounts and Current Accounts have an account number and a balance. These common attributes are placed in the superclass `Account`.

- `Account`: `Account_No`, `Balance`
- `Saving_Account`: `Interest_Rate`, `Daily_Withdrawal_Limit`
- `Current_Account`: `Per_Transaction_Charges`, `Overdraft_Amount`

```mermaid
flowchart TD
    A[Account<br/>Account_No, Balance]
    ISA{{IS-A}}
    S[Saving Account<br/>Interest_Rate<br/>Daily_Withdrawal_Limit]
    C[Current Account<br/>Per_Transaction_Charges<br/>Overdraft_Amount]
    A --- ISA
    ISA --- S
    ISA --- C
```

**Remember:** Savings Account *is an* Account, and Current Account *is an* Account. Both inherit `Account_No` and `Balance`.

## 6. Identify Relationships and Mapping Cardinalities

A **relationship** describes an association between two or more entity sets. **Mapping cardinality** tells how many entities can be associated through that relationship.

### 6.1 Relationships in the banking system

| Relationship | Cardinality | Meaning |
|---|---|---|
| Customer **borrows** Loan | M:N | A customer may borrow multiple loans; a loan may have multiple customers (for example, a joint loan). |
| Loan **originated by** Branch | N:1 | Each loan is originated by one branch; one branch can originate many loans. |
| Loan **has** Payment | 1:N | One loan can have multiple payments; each payment belongs to one loan. |
| Customer **deposits in** Account | M:N | A customer may use multiple accounts; an account may be associated with multiple customers. |
| Customer **has banker** Employee | N:1 | Many customers can be associated with one employee acting as their banker. |
| Employee **managed by** Employee | N:1 | Many employees can report to one manager, who is also an employee. This is a recursive relationship. |

### 6.2 Understand each relationship

**1. Customer borrows Loan (M:N)**

- One customer can borrow more than one loan.
- One loan can have more than one customer, such as a joint loan.

```mermaid
flowchart LR
    C[Customer] ---|M| B{Borrows}
    B ---|N| L[Loan]
```

**2. Loan originated by Branch (N:1)**

- One branch can originate many loans.
- Each loan is originated by one branch.

```mermaid
flowchart LR
    L[Loan] ---|N| O{Originated By}
    O ---|1| B[Branch]
```

**3. Loan has Payment (1:N)**

- One loan can have many instalments/payments.
- Each payment belongs to one loan.
- `Payment` is weak, so it depends on `Loan` for identification.

```mermaid
flowchart LR
    L[Loan] ---|1| R{Loan-Payment}
    R ---|N| P[[Payment - Weak Entity]]
```

**4. Customer deposits in Account (M:N)**

- One customer may deposit money in multiple accounts.
- An account may be jointly held by multiple customers.

```mermaid
flowchart LR
    C[Customer] ---|M| D{Deposits In}
    D ---|N| A[Account]
```

**5. Customer has a Banker (N:1)**

- Many customers can have the same banker.
- The banker is an Employee.

```mermaid
flowchart LR
    C[Customer] ---|N| R{Has Banker}
    R ---|1| E[Employee]
```

**6. Employee managed by Employee (N:1)**

- An employee is managed by another employee.
- One manager can manage multiple employees.
- This is a **recursive (unary) relationship** because the same entity set, Employee, participates twice in the relationship.

```mermaid
flowchart LR
    E1[Employee - Subordinate] ---|N| M{Managed By}
    M ---|1| E2[Employee - Manager]
```

## 7. Participation Constraints

Participation tells whether every entity must take part in a relationship.

- **Total participation:** Every entity in that entity set must participate in the relationship. It is shown by a **double line** in Chen notation.
- **Partial participation:** Participation is optional for some entities. It is shown by a **single line**.

### Examples from the banking model

- **Loan-Branch:** Every Loan must be originated by a Branch. Therefore, Loan has total participation in `Originated_By`.
- **Payment-Loan:** Every Payment must belong to a Loan. Therefore, Payment has total participation in the identifying `Loan_Payment` relationship.

A double line on the Payment side does **not** mean every Loan must already have a payment. It means every Payment must be connected to a Loan.

## 8. Complete Banking System ER Overview

The figure below puts the entity sets, attributes, and relationships from the sections above into one banking ER diagram.

![Complete banking system ER diagram](assets/think-formulate-er-diagram.png)

**What the diagram shows:**

- **Entities:** `Customer`, `Employee`, `Branch`, `Loan`, `Payment` (weak), `Dependent` (weak), `Account`, plus `Current a/c` and `Saving a/c` under `Account`.
- **Customer ↔ Loan:** `borrow` is M:N. **Loan ↔ Branch:** `originated by` is N:1. **Loan ↔ Payment:** `loan payment` is 1:N (payment is identified through the loan).
- **Customer ↔ Account:** `deposit` is M:N. **Account** specialises (`is-a`) into current and savings accounts, each with its own extra attributes.
- **Customer ↔ Employee:** `banker` is N:1. **Employee ↔ Employee:** `managed by` is a recursive N:1 relationship. **Dependent** hangs off `Employee`.
- **Attribute notation in the sketch:** dashed oval = derived (`age`, `years of service`); double oval = multivalued (`contact no`); composite `address` splits into street, city, state, and pincode.

## 9. Important ER Diagram Symbols

| Symbol in Chen notation | Meaning |
|---|---|
| Rectangle | Strong entity |
| Double rectangle | Weak entity |
| Oval | Attribute |
| Underlined attribute | Primary key |
| Double oval | Multivalued attribute |
| Dashed oval | Derived attribute |
| Oval with sub-ovals | Composite attribute |
| Diamond | Relationship |
| Double diamond | Identifying relationship for a weak entity |
| Double line | Total participation |
| Single line | Partial participation |
| Triangle | IS-A / specialisation-generalisation |
