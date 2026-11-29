

# UML Workspace : https://iammoubee.github.io/Classical-Cipher-Visualizer/ #
# Software Engineering Design
## Exam-Ready Questions & Answers

**Name:** Sadia Kabir Mou  
**IT:** 24016  

---

# Table of Contents

1. [Question 1 — Short Questions](#question-1--short-questions)
2. [Question 2 — Architectural Design vs Detailed Design](#question-2--architectural-design-vs-detailed-design)
3. [Question 3 — Design Metrics](#question-3--design-metrics)
4. [Question 4 — Architectural Styles](#question-4--architectural-styles)
5. [Question 5 — Strategy Pattern](#question-5--strategy-pattern)
6. [Question 6 — Command Pattern](#question-6--command-pattern)
7. [Question 7 — Page Controller and Front Controller](#question-7--page-controller-and-front-controller)
8. [Question 8 — Foreign Key Mapping and Association Table Mapping](#question-8--foreign-key-mapping-and-association-table-mapping)

---

# Question 1 — Short Questions
### `[10 Marks]`

## 1(a) Define Information Hiding (Encapsulation).
### `[2 Marks]`

**Answer:**

Information hiding means **hiding the internal details of a class** from other classes.

**Encapsulation** means combining data and methods inside a class and controlling access to the data.

### Example:

```text
Class
 ├── Private Data
 └── Public Methods
```

The outside user does not directly access the internal data. They use the provided methods.

---

## 1(b) Write the Formula of LCOM2.
### `[2 Marks]`

**Answer:**

The formula of **LCOM2 (Lack of Cohesion in Methods 2)** is:

\[
LCOM2 = 1 - \frac{\sum \mu(A_j)}{m \times a}
\]

Where:

- `m` = Number of methods
- `a` = Number of attributes
- `μ(Aj)` = Number of methods that use attribute `Aj`

### Interpretation:

- **Low LCOM2 → High cohesion**
- **High LCOM2 → Low cohesion**

---

## 1(c) In a Layered Architecture, on which layer does each layer depend?
### `[2 Marks]`

**Answer:**

In a traditional layered architecture, each layer depends on the **layer directly below it**.

### Example:

```text
Presentation Layer
        ↓
Business Logic Layer
        ↓
Data Access Layer
        ↓
Database
```

Therefore, a higher layer uses the services provided by the lower layer.

---

## 1(d) State the Intent of the Strategy Pattern.
### `[2 Marks]`

**Answer:**

The intent of the **Strategy Pattern** is to:

> Define a family of algorithms, encapsulate each algorithm separately, and make them interchangeable.

It allows an algorithm to be changed without changing the class that uses it.

---

## 1(e) What is Foreign Key Mapping?
### `[2 Marks]`

**Answer:**

**Foreign Key Mapping** is a database mapping technique that represents an object relationship by using a **foreign key** in a database table.

### Example:

```text
STUDENT
----------------
student_id
name
department_id  ← Foreign Key
```

Here, `department_id` connects the student with the related department.

---

# Question 2 — Architectural Design vs Detailed Design
### `[3 Marks]`

## Answer

**Architectural Design** describes the **overall structure of a software system**. It identifies the major components, layers, subsystems, and their relationships.

**Detailed Design** describes the **internal details of those components**, such as classes, methods, attributes, algorithms, and relationships.

### Difference

| Architectural Design | Detailed Design |
|---|---|
| High-level design | Low-level design |
| Defines major components | Defines classes and methods |
| Shows overall system structure | Shows implementation details |
| Focuses on components and communication | Focuses on internal behavior |

### Outcome of the Design Process

The outcome is a **software design specification** that describes how the system will be structured and implemented.

### Why is Design Rationale Recorded?

Design rationale explains **why a particular design decision was made**.

It is recorded because:

1. It helps future developers understand the decision.
2. It helps maintain the software.
3. It makes future changes easier.
4. It helps compare alternative design decisions.

---

# Question 3 — Design Metrics
### `[4 Marks]`

## 3(a) Calculate LCOM2
### `[2 Marks]`

### Given:

- Number of methods, `m = 3`
- Number of attributes, `a = 4`
- Attribute usage = `2, 2, 3, 3`

### Formula:

\[
LCOM2 = 1 - \frac{\sum \mu(A_j)}{m \times a}
\]

### Step 1: Calculate total attribute usage

\[
\sum \mu(A_j) = 2+2+3+3
\]

\[
=10
\]

### Step 2: Put the values into the formula

\[
LCOM2 = 1 - \frac{10}{3\times4}
\]

\[
=1-\frac{10}{12}
\]

\[
=1-0.8333
\]

\[
\boxed{LCOM2 \approx 0.167}
\]

### Interpretation

The LCOM2 value is approximately **0.167**, which is relatively low.

Therefore, the `Rectangle` class has **good cohesion** because its methods use the class attributes reasonably well.

> **Remember:**  
> Low LCOM2 → High Cohesion  
> High LCOM2 → Low Cohesion

---

## 3(b) Explain WMC and the McCabe Version.
### `[2 Marks]`

### What is WMC?

**WMC (Weighted Methods per Class)** measures the **complexity of a class** based on the complexity of its methods.

A class with a high WMC is generally:

- More difficult to understand
- More difficult to test
- More difficult to maintain

### McCabe Version

In the McCabe version, WMC is calculated by adding the **cyclomatic complexity** of all methods.

\[
WMC = \sum_{i=1}^{m} CC_i
\]

Where:

- `m` = Number of methods
- `CCi` = Cyclomatic complexity of method `i`

For a control-flow graph:

\[
CC = E-N+2
\]

Where:

- `E` = Number of edges
- `N` = Number of nodes

### Key Point

**Higher WMC → Higher class complexity.**

---

# Question 4 — Event-Based and Pipes & Filters Architecture
### `[3 Marks]`

## Event-Based Architecture

In an **event-based architecture**, components communicate through **events**.

One component produces an event, and other components that are interested in that event respond to it.

### Example:

```text
User Action
     ↓
  Event
     ↓
 ┌───┼────┐
 ↓   ↓    ↓
Email Payment Inventory
```

The components do not need to directly communicate with each other.

---

## Pipes and Filters Architecture

In a **pipes and filters architecture**, the system is divided into several processing units called **filters**.

Data passes between filters through **pipes**.

### Structure:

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

Each filter performs a specific processing task.

### Example: Compiler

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

Here, each processing stage acts as a filter.

---

# Question 5 — Strategy Pattern
### `[5 Marks]`

## Definition

The **Strategy Pattern** is a behavioral design pattern that allows different algorithms to be used interchangeably.

Each algorithm is placed in a separate class.

---

## Intent

The intent is:

> Define a family of algorithms, encapsulate each one, and make them interchangeable.

This allows the algorithm to be changed without changing the main class.

---

## Participants

The main participants are:

### 1. Strategy

Defines a common interface for all algorithms.

### 2. Concrete Strategy

Implements a specific algorithm.

### 3. Context

Uses a Strategy object to perform the required operation.

### Example

```text
             Strategy
                 ↑
       ┌─────────┼─────────┐
       ↓         ↓         ↓
   CardPay    BkashPay   CashPay
```

The payment system can select any payment strategy.

---

## Benefits

### 1. Easy to Change Algorithms

Different algorithms can be selected without modifying the main class.

### 2. Reduces Conditional Statements

It reduces large `if-else` or `switch` statements used to select different algorithms.

---

## Liability

The main disadvantage is that it can **increase the number of classes**.

The client may also need to know which strategy should be selected.

---

# Question 6 — Command Pattern
### `[5 Marks]`

## Definition

The **Command Pattern** is a behavioral design pattern that **encapsulates a request as an object**.

This allows a request to be stored, passed, executed, logged, or undone.

---

## Intent

The intent is:

> Encapsulate a request as an object so that it can be parameterized, queued, logged, or undone.

---

## Participants

Any four important participants are:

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

---

## Structure

```text
Client
  ↓
Concrete Command
  ↓
Invoker
  ↓
Receiver
```

### Example: Remote Control

```text
Remote Button
      ↓
   Command
      ↓
      TV
```

The remote button does not directly control the TV. It executes a command object.

---

## Benefit

The Command Pattern **reduces the dependency between the sender and receiver**.

It also supports:

- Undo/Redo
- Queuing
- Logging
- Macro commands

---

## Liability

It can create **many small command classes**, which may increase the complexity of the system.

---

# Question 7 — Page Controller and Front Controller
### `[5 Marks]`

## Page Controller

A **Page Controller** is a controller that handles requests for **one specific page or screen**.

Each page has its own controller.

### Structure

```text
Request
   ↓
Page Controller
   ↓
Specific Page
```

### Example

```text
Login Page   → Login Controller
Product Page → Product Controller
Order Page   → Order Controller
```

### Suitable Website

Page Controller works particularly well for **small and simple websites** where each page has independent functionality.

---

# Front Controller

A **Front Controller** is a **single controller that handles all requests** for a website or application.

It receives a request and decides which action or page should process it.

### Structure

```text
             Request
                ↓
        Front Controller
                ↓
       ┌────────┼────────┐
       ↓        ↓        ↓
     Login   Product    Order
```

### Suitable Website

Front Controller works particularly well for **large and complex websites**.

It is useful when many pages need common services such as:

- Authentication
- Security
- Logging
- Session management
- Request processing

---

## Main Difference

| Page Controller | Front Controller |
|---|---|
| One controller for each page | One controller handles all requests |
| Simple structure | Centralized structure |
| Good for small websites | Good for large websites |
| Less centralized control | More centralized control |

### Easy Way to Remember

```text
Small Website  → Page Controller
Large Website  → Front Controller
```

---

# Question 8 — Foreign Key Mapping and Association Table Mapping
### `[5 Marks]`

## Foreign Key Mapping

**Foreign Key Mapping** represents an object relationship by storing a **foreign key in one of the related database tables**.

It is commonly used for:

- One-to-One relationships
- One-to-Many relationships

### Example: Department and Student

One department can have many students.

```text
Department
    1
    |
    |
    *
  Student
```

Database:

```text
DEPARTMENT
----------------
department_id
name


STUDENT
----------------
student_id
name
department_id  ← Foreign Key
```

The `department_id` in the `STUDENT` table represents the relationship.

---

# Association Table Mapping

**Association Table Mapping** represents an object relationship using a **separate association table**.

It is mainly used for **Many-to-Many relationships**.

### Example: Student and Course

One student can take many courses.

One course can have many students.

```text
Student
   *
   |
   |
   *
 Course
```

This is a **Many-to-Many relationship**.

### Database Structure

```text
STUDENT
----------------
student_id
name


COURSE
----------------
course_id
name


STUDENT_COURSE
----------------
student_id
course_id
```

`STUDENT_COURSE` is the **association table**.

---

## Why is a Separate Table Needed?

A separate table is needed for a **Many-to-Many relationship** because one foreign key in either table cannot properly represent all the relationships.

The association table stores multiple combinations.

### Example

```text
STUDENT_COURSE

student_id | course_id
-----------|----------
101        | C01
101        | C02
102        | C01
103        | C03
```

This means:

- Student 101 takes C01 and C02.
- Student 102 takes C01.
- Student 103 takes C03.

Therefore, the separate table can store many relationships between students and courses.

---

## Comparison

| Foreign Key Mapping | Association Table Mapping |
|---|---|
| Uses a foreign key in an existing table | Uses a separate table |
| Commonly used for 1:1 and 1:N | Mainly used for M:N |
| Simple and direct | More flexible for many-to-many |
| Usually no extra table is needed | Requires an extra association table |

---

# Quick Revision Sheet

## Important Definitions

| Topic | Remember This |
|---|---|
| Information Hiding | Hide internal implementation details |
| Encapsulation | Combine data and methods and control access |
| LCOM2 | Measures lack of cohesion |
| WMC | Measures class complexity |
| Strategy | Interchangeable algorithms |
| Command | Request as an object |
| Page Controller | One controller per page |
| Front Controller | One controller for all requests |
| Foreign Key Mapping | Relationship using a foreign key |
| Association Table Mapping | M:N relationship using a separate table |

---

# Important Formulas

### LCOM2

\[
\boxed{LCOM2 = 1 - \frac{\sum \mu(A_j)}{m \times a}}
\]

### WMC

\[
\boxed{WMC = \sum_{i=1}^{m} CC_i}
\]

### Cyclomatic Complexity

\[
\boxed{CC = E-N+2}
\]

---

# One-Minute Exam Revision

```text
LCOM2
↓
Low value = Good Cohesion

WMC
↓
High value = High Complexity

Layered Architecture
↓
Each layer depends on the layer below

Strategy Pattern
↓
Different algorithms → Interchangeable

Command Pattern
↓
Request → Object

Page Controller
↓
One controller → One page

Front Controller
↓
One controller → All requests

Foreign Key Mapping
↓
1:1 / 1:N

Association Table Mapping
↓
M:N
```

---

# Final Exam Tips

- For **2-mark questions**, give the definition + one important point.
- For **3–5 mark questions**, use **definition → explanation → example → key point**.
- For pattern questions, remember **Intent + Participants + Benefits + Liability**.
- For mapping questions, remember:

> **Foreign Key → 1:1 / 1:N**  
> **Association Table → M:N**

- For LCOM2, remember:

> **Low LCOM2 = High Cohesion**

- For WMC, remember:

> **High WMC = High Complexity**
