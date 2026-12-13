# Extended ER (EER) Features

## 1. Why Do We Need Extended ER Features?

- Basic ER features are enough for many database designs.
- When a database becomes more complex, we use **Extended ER (EER) features** to represent extra details more clearly.
- EER features help show relationships between general entities and their specialised types.

**Example:** A `Person` may be a `Student` or an `Employee`. Both are people, but each type has some different attributes.

## 2. Specialisation

- **Specialisation** means dividing one general entity set into smaller, more specific sub-entity sets based on their features or functions.
- It follows a **top-down approach**: start with a general entity and create specialised sub-entities.
- The general entity is called the **superclass**.
- The specialised entities are called **subclasses**.
- The relationship between them is an **is-a relationship**.
- In an EER diagram, specialisation is represented using a triangle component.

### Example: Person specialisation

The diagram below is a **two-level specialisation hierarchy** (two `is-a` steps).

**Level 1 - from `Person`**

- **`Person`** is the superclass. Its attributes are `name` and `address` (ovals linked to the entity).
- An **`is-a`** triangle connects `Person` to two subclasses:
  - **`Customer`** - adds `cust-ID` (underlined primary key), `profile pic`, and `membership period`.
  - **`Employee`** - adds `Role` and `Salary`.
- Every customer and every employee **is a** person, so they share the idea of `name` and `address` at the general level.

**Level 2 - from `Employee`**

- A second **`is-a`** triangle specialises **`Employee`** into three further subclasses: **`HR manager`**, **`Developer`**, and **`Housekeeper`**.
- These are more specific employee types; they inherit from `Employee` and, through `Employee`, from `Person`.

**Notation in the figure:** rectangles = entity sets, ovals = attributes, triangles labelled **is-a** = specialisation (superclass → subclass).

![EER diagram: Person specialised into Customer and Employee; Employee further specialised into HR manager, Developer, and Housekeeper](assets/extended-er-features.png)

### Why Do We Use Specialisation?

1. Some attributes apply only to certain members of the parent entity.
2. It allows the database designer to show the unique features of each sub-entity.
3. It makes the database design more organised and refined.

## 3. Generalisation

- **Generalisation** is the reverse of specialisation.
- It combines two or more similar entity sets into one common, higher-level entity set.
- It follows a **bottom-up approach**: start with specific entities and create a general entity.
- The new general entity becomes the **superclass**.
- Common attributes are moved to the superclass to avoid repetition.

### Example: Car and Bus Generalisation

Suppose `Car` and `Bus` both have `Registration_No` and `Colour`.

- Combine their common features into a general entity called `Vehicle`.
- `Vehicle` becomes the superclass.
- `Car` and `Bus` become subclasses.

```mermaid
flowchart TB
    C[Car<br/>Car-specific details] --> T((ISA))
    B[Bus<br/>Bus-specific details] --> T
    T --> V[Vehicle<br/>Registration_No, Colour]
```

### Why Do We Use Generalisation?

1. Makes the database design more refined and simpler.
2. Avoids repeating common attributes in multiple entity sets.

### Specialisation vs Generalisation

| Specialisation | Generalisation |
|---|---|
| Divides a general entity into specific entities. | Combines specific entities into a general entity. |
| Top-down approach. | Bottom-up approach. |
| Example: Person → Student, Employee. | Example: Car, Bus → Vehicle. |

## 4. Attribute Inheritance

- Both specialisation and generalisation support **attribute inheritance**.
- A subclass automatically receives the attributes of its superclass.
- The subclass can also have its own additional attributes.

### Example

If `Person` has `Name` and `Address`:

- `Student` inherits `Name` and `Address`, and may additionally have `Roll_No`.
- `Employee` inherits `Name` and `Address`, and may additionally have `Salary`.

```mermaid
classDiagram
    Person <|-- Student
    Person <|-- Employee
    class Person {
      Name
      Address
    }
    class Student {
      Roll_No
    }
    class Employee {
      Salary
    }
```

**Remember:** Subclasses inherit the superclass's attributes. They do not need to define those common attributes again.


## 5. Participation Inheritance

- Participation inheritance means that if a **parent/superclass entity set** participates in a relationship, its child/subclass entity sets also participate in that relationship.

### Example

Suppose `Person` participates in a relationship called `Owns` with `Vehicle`.

If `Student` and `Employee` are subclasses of `Person`, then they also inherit the participation in the `Owns` relationship.

```mermaid
flowchart TB
    P[Person] --> T((ISA))
    T --> S[Student]
    T --> E[Employee]
    P --- R{Owns}
    R --- V[Vehicle]
```

**In simple words:** A subclass inherits not only the parent's attributes but also its participation in relationships.

## 6. Aggregation

- **Aggregation** is used to represent a relationship between relationships, or to treat a relationship set as a higher-level entity for another relationship.
- It is a form of abstraction: a relationship is treated as a single unit (sometimes described as an abstract entity).
- It helps avoid redundancy when another entity needs to relate to an existing relationship.

### Example: Manager managing

The diagram below shows **aggregation**: a whole relationship is boxed and then treated as one unit in another relationship.

**Inside the box (the relationship being aggregated)**

- Three entity sets participate in a ternary relationship **`works on`**: **`Employee`**, **`Job`**, and **`Branch`**.
- One instance of `works on` means: a particular employee works on a particular job at a particular branch.
- The white rectangle around these four shapes is the **aggregation**. It means “this whole assignment is one object.”

**Outside the box (the relationship that uses the aggregation)**

- **`Manager`** is connected to the boxed unit through **`manages`**.
- The manager is not linked only to `Employee`, only to `Job`, or only to `Branch`. The manager **manages the work assignment as a whole**.

**Why aggregation is needed:**
1. Relationship among relationships: Allows a relationship to participate in another relationship.
2. Abstraction: Treats an existing relationship as a higher-level entity.
3. Avoids redundancy: Prevents unnecessary repetition while representing complex relationships.

**Notation in the figure:** rectangles = entity sets, diamonds = relationships, the enclosing rectangle = aggregation of `works on`.

![EER diagram: Employee, Job, and Branch participate in works on; that relationship is aggregated so a Manager can manage the assignment](assets/aggregation-extended-er.png)

**Key idea:** Aggregation lets us connect another entity to a relationship as a whole, instead of creating an unclear or repeated relationship.
