# Software Engineering Design — Exam Ready Answers

## Question 1 — Short Questions `[10 Marks]`

### 1(a) Define Information Hiding (Encapsulation). `[2 Marks]`

**Answer:**

Information hiding is the principle of **hiding the internal data and implementation details** of a class from outside objects.

**Encapsulation** combines data and methods inside a class and controls access to them.

**Example:**  
A class keeps its variables `private` and provides `public` methods to access them.

---

### 1(b) Write the Formula of LCOM2. `[2 Marks]`

**Answer:**

LCOM2 (Lack of Cohesion in Methods 2) is calculated as:

\[
LCOM2 = 1 - \frac{\sum_{j=1}^{a} \mu(A_j)}{m \times a}
\]

Where:

- `m` = number of methods
- `a` = number of attributes
- `μ(Aj)` = number of methods that use attribute `Aj`

A **higher LCOM2** generally means **lower cohesion**.

---

### 1(c) In a Layered Architecture, on which layer does each layer depend? `[2 Marks]`

**Answer:**

In a traditional layered architecture, each layer depends on the **layer directly below it**.

For example:

```text
Presentation Layer
        ↓
Business Logic Layer
        ↓
Data Access Layer
        ↓
Database
```

So, a higher layer uses the services provided by the lower layer.

---

### 1(d) State the Intent of the Strategy Pattern. `[2 Marks]`

**Answer:**

The intent of the **Strategy Pattern** is to **define a family of algorithms, put each algorithm in a separate class, and make them interchangeable**.

It allows the algorithm to be changed without changing the main class.

---

### 1(e) What is Foreign Key Mapping? `[2 Marks]`

**Answer:**

Foreign Key Mapping is a database mapping technique used to represent an **object relationship** using a **foreign key** in a database table.

For example, if one `Department` has many `Students`, the `Student` table can contain:

```text
department_id (Foreign Key)
```

This connects each student with a department.

---

# Question 2 — Architectural Design vs Detailed Design `[3 Marks]`

### Answer:

**Architectural design** describes the **overall structure of a software system**. It identifies major components, layers, subsystems, and how they communicate.

**Detailed design** describes the **internal details of those components**, such as classes, methods, attributes, algorithms, and relationships.

| Architectural Design | Detailed Design |
|---|---|
| High-level design | Low-level design |
| Defines major components | Defines classes and methods |
| Shows system structure | Shows implementation details |
| Focuses on components and communication | Focuses on internal behavior |

### Outcome of the Design Process

The outcome is a **software design specification** that describes how the system will be structured and implemented.

### Why is the Rationale Recorded?

The rationale explains **why a particular design decision was made**.

It is recorded because:

- It helps future developers understand the decision.
- It helps maintain the system.
- It makes it easier to change or review the design later.

---

# Question 3 — Design Metrics `[4 Marks]`

## 3(a) Calculate LCOM2 `[2 Marks]`

Given:

- Number of methods, `m = 3`
- Number of attributes, `a = 4`
- Attribute usage = `2, 2, 3, 3`

LCOM2 formula:

\[
LCOM2 = 1 - \frac{\sum \mu(A_j)}{m \times a}
\]

First, calculate the total attribute usage:

\[
\sum \mu(A_j) = 2+2+3+3 = 10
\]

Now:

\[
LCOM2 = 1 - \frac{10}{3\times4}
\]

\[
= 1-\frac{10}{12}
\]

\[
=1-0.8333
\]

\[
\boxed{LCOM2 \approx 0.167}
\]

### Interpretation:

The LCOM2 value is approximately **0.167**, which is relatively low.

Therefore, the `Rectangle` class has **good cohesion** because its methods use the class attributes reasonably well.

> **Exam Point:** Low LCOM2 → High cohesion.  
> High LCOM2 → Low cohesion.

---

## 3(b) What does WMC measure? How is the McCabe version calculated? `[2 Marks]`

### WMC

**WMC (Weighted Methods per Class)** measures the **complexity of a class** based on the complexity of its methods.

A class with a high WMC may be **more difficult to understand, test, and maintain**.

### McCabe Version

In the McCabe version, WMC is calculated by adding the **cyclomatic complexity** of all methods.

\[
WMC = \sum_{i=1}^{m} CC_i
\]

Where:

- `m` = number of methods
- `CCᵢ` = cyclomatic complexity of method `i`

For a method:

\[
CC = E-N+2
\]

Where:

- `E` = number of edges
- `N` = number of nodes

A higher WMC means the class is generally more complex.

---

# Question 4 — Architectural Styles `[3 Marks]`

## Event-Based Architecture

In an **event-based architecture**, components communicate by producing and responding to **events**.

One component generates an event, and other components that are interested in that event receive and process it.

### Example:

```text
User clicks "Buy"
       ↓
Order Created Event
       ↓
 ┌─────┼─────┐
 ↓     ↓     ↓
Payment Email Inventory
```

The components do not need to directly call each other.

---

## Pipes and Filters Architecture

In the **pipes and filters architecture**, a system is divided into a series of processing components called **filters**.

Data moves from one filter to another through **pipes**.

```text
Input
  ↓
Filter 1
  ↓
Filter 2
  ↓
Filter 3
  ↓
Output
```

Each filter performs one specific processing task.

### Example:

A **compiler** can use pipes and filters:

```text
Source Code
    ↓
Lexical Analysis
    ↓
Syntax Analysis
    ↓
Semantic Analysis
    ↓
Code Generation
    ↓
Machine Code
```

---

# Question 5 — Strategy Pattern `[5 Marks]`

## What is the Strategy Pattern?

The **Strategy Pattern** is a behavioral design pattern that allows different algorithms to be used interchangeably.

Instead of putting many algorithms inside one class, each algorithm is placed in a separate strategy class.

### Intent

The intent is to:

> **Define a family of algorithms, encapsulate each one, and make them interchangeable.**

This allows the algorithm to change independently from the class that uses it.

---

## Participants

The main participants are:

### 1. Strategy

Defines a common interface for all algorithms.

### 2. Concrete Strategy

Implements a specific algorithm.

For example:

```text
Strategy
   ↑
   ├── PaymentByCard
   ├── PaymentByBkash
   └── PaymentByCash
```

### 3. Context

Uses a Strategy object to perform the required operation.

---

## Example

A payment system can have different payment strategies:

```text
PaymentStrategy
      ↑
 ┌────┼─────┐
 ↓    ↓     ↓
Card  bKash Cash
```

The user can select any payment method without changing the main payment system.

---

## Benefits

### 1. Easy to change algorithms

We can change the algorithm at runtime without changing the main class.

### 2. Reduces complex conditional statements

It avoids large `if-else` or `switch` statements for selecting algorithms.

---

## Liability

The main disadvantage is that it can **increase the number of classes** in the system.

The client also needs to know which strategy should be selected.

---

# Question 6 — Command Pattern `[5 Marks]`

## What is the Command Pattern?

The **Command Pattern** is a behavioral design pattern that **encapsulates a request as an object**.

This allows a request to be stored, passed, executed, or undone independently.

### Intent

The intent is to:

> **Encapsulate a request as an object so that it can be parameterized, queued, logged, or undone.**

---

## Participants

Any four participants are:

### 1. Command

Defines the common operation, usually:

```text
execute()
```

### 2. Concrete Command

Implements the command and connects the request to the Receiver.

### 3. Invoker

Asks the command to execute.

### 4. Receiver

Performs the actual operation.

### Example

```text
Client
  ↓
Concrete Command
  ↓
Invoker
  ↓
Receiver
```

Example of a remote control:

```text
Remote Button → Command → TV
```

The button does not directly control the TV. It executes a command object.

---

## Benefit

The Command Pattern **decouples the sender from the receiver**.

It also makes it easier to support:

- Undo/Redo
- Queuing
- Logging
- Macro commands

---

## Liability

It can create **many small command classes**, which increases the complexity of the system.

---

# Question 7 — Page Controller and Front Controller `[5 Marks]`

## Page Controller

A **Page Controller** is a controller that handles requests for **one specific page or screen**.

Each page has its own controller.

### Structure:

```text
Request
  ↓
Page Controller
  ↓
Specific Page
```

### Example:

```text
Login Page → LoginController
Product Page → ProductController
Order Page → OrderController
```

### Best suited for:

Page Controller works particularly well for **small and simple websites** where each page has relatively independent functionality.

---

# Front Controller

A **Front Controller** is a single controller that handles **all requests** for a website or application.

It receives the request and then decides which action or page should handle it.

### Structure:

```text
Request
   ↓
Front Controller
   ↓
 ┌──────┼──────┐
 ↓      ↓      ↓
Login Product Order
```

### Best suited for:

Front Controller works particularly well for **large and complex websites** where many pages share common services such as:

- Authentication
- Security
- Logging
- Request processing
- Session management

---

## Main Difference

| Page Controller | Front Controller |
|---|---|
| One controller per page | One controller for all requests |
| Simple structure | Centralized structure |
| Good for small websites | Good for large websites |
| Less centralized control | Better centralized control |

---

# Question 8 — Foreign Key Mapping and Association Table Mapping `[5 Marks]`

## Foreign Key Mapping

**Foreign Key Mapping** represents an object relationship by storing a **foreign key in one of the related tables**.

It is commonly used for **one-to-one** and **one-to-many** relationships.

### Example: One Department has Many Students

Object relationship:

```text
Department
     |
     | 1
     |
     | *
   Student
```

Database:

```text
DEPARTMENT
-----------
department_id
name


STUDENT
-----------
student_id
name
department_id  ← Foreign Key
```

Here, `department_id` in the `STUDENT` table is a foreign key.

So, the relationship is stored directly using the foreign key.

---

# Association Table Mapping

**Association Table Mapping** uses a **separate table** to represent a relationship between objects.

It is mainly used for **many-to-many relationships**.

### Example

One student can take many courses, and one course can have many students.

```text
Student
   *
   |
   |
   *
 Course
```

This is a **many-to-many relationship**.

We create a separate table:

```text
STUDENT
-----------
student_id
name


COURSE
-----------
course_id
name


STUDENT_COURSE
----------------
student_id
course_id
```

The `STUDENT_COURSE` table is the **association table**.

---

## Why is a Separate Table Needed?

A separate table is needed because a many-to-many relationship **cannot be represented efficiently by putting only one foreign key in either table**.

The association table stores multiple combinations of objects.

For example:

```text
STUDENT_COURSE

student_id | course_id
-----------|----------
101        | C01
101        | C02
102        | C01
103        | C03
```

This allows one student to have many courses and one course to have many students.

---

## Difference Between the Two

| Foreign Key Mapping | Association Table Mapping |
|---|---|
| Uses a foreign key in an existing table | Uses a separate association table |
| Commonly maps 1:1 or 1:N | Maps M:N |
| Simple and direct | Needed for many-to-many relationships |
| No extra table is usually required | Requires an extra table |

### Final Exam Point
Foreign Key Mapping → One-to-One / One-to-Many

Association Table Mapping → Many-to-Many
**Foreign Key Mapping → One-to-One / One-to-Many**

**Association Table Mapping → Many-to-Many**
