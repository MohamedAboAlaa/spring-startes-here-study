# JPA Fundamentals — Lecture 2: Entities, the Persistence Context & Core Entity Manager Operations

> **Series context:** Episode 2 of the JPA Fundamentals series (JPA + Hibernate). Lecture 1 covered connecting to a database with Hibernate as the JPA implementation, via `persistence.xml` and via pure Java code. This lecture covers **defining entities**, the **first basic annotations**, and the **first entity manager operations** (`find`, `persist`, `merge`, plus an overview of the rest), all through the lens of the **persistence context**.

---

## Table of Contents

1. [Recap & Project Setup](#1-recap--project-setup)
2. [Clarification: Hard-Coded Configuration vs. Real-World Configuration](#2-clarification-hard-coded-configuration-vs-real-world-configuration)
3. [Defining Your First Entity](#3-defining-your-first-entity)
4. [Annotations: `@Entity`, `@Table`, `@Id`, `@Column`](#4-annotations-entity-table-id-column)
5. [The Jakarta Persistence Specification as Your Source of Truth](#5-the-jakarta-persistence-specification-as-your-source-of-truth)
6. [The Persistence Context: The Core Mental Model](#6-the-persistence-context-the-core-mental-model)
7. [Entity Manager Lifecycle in a Use Case](#7-entity-manager-lifecycle-in-a-use-case)
8. [Operation 1: `find`](#8-operation-1-find)
9. [Automatic Dirty Checking: Why There Is No `update`](#9-automatic-dirty-checking-why-there-is-no-update)
10. [Operation 2: `remove` (and the "no queries" experiment)](#10-operation-2-remove-and-the-no-queries-experiment)
11. [Overview of All Entity Manager Operations](#11-overview-of-all-entity-manager-operations)
12. [Operation 3: `merge` vs. an Unmanaged Instance](#12-operation-3-merge-vs-an-unmanaged-instance)
13. [Q&A & Key Clarifications](#13-qa--key-clarifications)
14. [Lecture Summary & Key Takeaways](#14-lecture-summary--key-takeaways)

---

## 1. Recap & Project Setup

### What was covered in Lecture 1
- **JPA is a specification**; **Hibernate is one of the frameworks implementing it.**
- Two ways to connect to a database: a `persistence.xml` file, and programmatic Java configuration.

### Project dependencies (`pom.xml`)

Three dependencies are used:

| Dependency | Why it is needed |
|---|---|
| **Hibernate Core** | The JPA implementation (the ORM framework). |
| **Database JDBC driver** (here: MySQL) | Hibernate does **not** talk to the database directly — it uses **JDBC behind the scenes**. |
| **HikariCP** | A connection-pool `DataSource` (considered today's best-in-class pool). Used by the custom persistence unit info. |

```xml
<dependencies>
    <!-- JPA implementation -->
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-core</artifactId>
        <version><!-- your version --></version>
    </dependency>

    <!-- Vendor-provided JDBC driver: choose the one for YOUR database -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version><!-- your version --></version>
    </dependency>

    <!-- Connection pool / DataSource -->
    <dependency>
        <groupId>com.zaxxer</groupId>
        <artifactId>HikariCP</artifactId>
        <version><!-- your version --></version>
    </dependency>
</dependencies>
```

> **First-principles insight — interfaces vs. vendor implementations:** Java separates *interfaces* (in the JDK) from *implementations* (provided by vendors). That is why, no matter how you connect to a relational database, **you always need the vendor's JDBC driver**: MySQL driver for MySQL, Postgres driver for Postgres, Oracle driver for Oracle, and so on. An ORM sits **on top of** JDBC; it does not replace it.

### Decision: no more `persistence.xml` in examples
The instructor will use **code-based configuration** from now on, because:
- Modern projects (e.g., **Spring Boot**) no longer use XML configuration.
- It avoids XML clutter in the examples.

---

## 2. Clarification: Hard-Coded Configuration vs. Real-World Configuration

Several students asked after Lecture 1 why connection details were hard-coded. This is the clarification.

### Recap: the `PersistenceUnitInfo` contract
To configure JPA in code, you implement the **`PersistenceUnitInfo`** interface. It is the **contract the JPA implementation uses to learn how to connect and what to manage**. You must override all methods, but you only need to *meaningfully* implement a few. The essential ones:

| Method / Concept | Purpose |
|---|---|
| **Persistence unit name** | Must be **unique**. Usually you have only one persistence unit, but its name must be unique if you have several. |
| **Persistence provider class name** ("main class of the implementation") | The specification cannot know which class is the entry point — **it comes from the implementation**. Different JPA implementation ⇒ different class name. |
| **Transaction type** | `RESOURCE_LOCAL` for a standalone app that manages its own transactions. `JTA` if a container provides Java Transaction API support. Today, most apps manage transactions themselves → `RESOURCE_LOCAL`. |
| **Data source** | Manages DB connections. The JPA implementation (Hibernate) **uses** the data source. |
| **List of managed entity class names** | Which classes are entities. |
| *(other methods)* | Covered in future lessons; the above is the **minimum**. |

### Why hard-coding is wrong in real apps

> **Warning:** Never hard-code credentials or environment-specific values in real code. Credentials belong in a secure place (e.g., a **vault**). Almost everything here is **environment-dependent** (dev, UAT, production, other test environments) and must come from external properties.

**Refactoring shape the instructor described** — inject values via the constructor instead of hard-coding:

```java
public class CustomPersistenceUnitInfo implements PersistenceUnitInfo {

    // Values come from outside (properties file, env variable, endpoint,
    // vault, or – unlikely – a database), NOT hard-coded
    private final String persistenceUnitName;
    private final Map<String, String> props;   // datasource / connection config

    public CustomPersistenceUnitInfo(String persistenceUnitName,
                                     Map<String, String> props) {
        this.persistenceUnitName = persistenceUnitName;
        this.props = props;
    }

    @Override
    public String getPersistenceUnitName() {
        return persistenceUnitName;
    }

    // ... the other overridden methods (provider class name,
    //     transaction type, data source built from props, entity class names)
}
```

```java
// Usage – values read from "somewhere" depending on the app
String puName = /* read from variable / file / endpoint / etc. */;
Map<String, String> props = new HashMap<>();   // also read from properties
PersistenceUnitInfo info = new CustomPersistenceUnitInfo(puName, props);
```

> **Spring Boot connection:** In Spring Boot you put these values in `application.properties`; the framework reads them and **creates the persistence unit info behind the scenes**, then builds everything else.

### Entity class listing
Normally you **don't enumerate entity classes manually**. Frameworks such as Spring **find entities through reflection**. (Manual listing is still possible, and is what the demo does.)

> **Rule of Thumb:** Hard-coding in examples is for **saving lecture time only**. In production: read config from external sources, keep secrets in a vault.

---

## 3. Defining Your First Entity

### The database table
A simple table named `employee` with three columns: **`id`**, **`name`**, **`address`**. It already contains data (e.g., a row for "John Doe").

### First step when using an ORM
> **Represent every database entity as a class.**

Create an `entities` package and an `Employee` class.

### What is an "entity"?
- An **entity** is any concept described by multiple attributes. In the database it becomes a **table**; the attributes are the **columns**.
- In the application:
  - **The class** describes how the table *looks*.
  - **Each instance** of the class **is one row/record**.

### Reconstructed `Employee` entity

```java
package entities;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity                       // marks this class as modeling a DB entity (mandatory)
@Table(name = "employee")     // optional here: class name already matches the table name
public class Employee {

    @Id                       // mandatory: every entity must have an identifier
    @Column(name = "id")      // optional here: field name already matches the column name
    private int id;           // (type per your schema; the demo uses a primary-key value like 1)

    private String name;
    private String address;   // for now a plain String (see note on @Embeddable below)

    // getters and setters ...

    @Override
    public String toString() {   // IntelliJ-generated default: shows id, name, address
        return "Employee{id=" + id + ", name='" + name + "', address='" + address + "'}";
    }
}
```

> **Note:** `@Table` and `@Column` are shown for teaching purposes. See the best-practice discussion in §4.

> **Future topic:** `address` could later become (a) a separate **entity**, or (b) an **embeddable class** — a class that does **not** define an entity itself but is **part of** an entity (possibly stored as a separate table). Embeddables will be covered in a later lesson.

---

## 4. Annotations: `@Entity`, `@Table`, `@Id`, `@Column`

All annotations come from the **Jakarta Persistence** API and live in `jakarta.persistence` (or its sub-packages).

### 4.1 `@Entity`
- **Sole purpose:** tell the JPA implementation *"this class models an entity (a table) from the database."*
- It has a `name` attribute, but that is rarely used (see below).

### 4.2 `@Table`
- **Purpose:** tell the implementation **how the table is named in the database**.
- **Not mandatory**, but **required when the table name differs from the class name.**
  - If class name and table name are **identical** (case is irrelevant — equal ignoring case), you can **skip** `@Table`; the framework uses the class name by default.
  - If the table is e.g. `employees` but the class is `Employee`, you **must** add `@Table(name = "employees")`.
- The name in `@Table` is the one **used in the SQL queries generated by the framework.**
- Other (less common) uses of `@Table`:
  - Specify a different **schema**.
  - Specify **constraints**.
  - Specify **indexes**.
  - Implementations *may* turn some of these into **query hints**, but this is **not guaranteed** — implementation-dependent.

### 4.3 `@Entity(name = ...)` vs. `@Table(name = ...)` ← (live chat question)

| Aspect | `@Entity(name = "...")` | `@Table(name = "...")` |
|---|---|---|
| **What it names** | The entity **as represented in the context** (the entity name used in the JPA world, e.g., in JPQL) | The **actual table in the database** |
| **Used in generated SQL?** | **No** | **Yes** |
| **How often you set it** | **Unlikely** in typical scenarios | Whenever table name ≠ class name (very common) |
| **Mandatory when…** | Never in a typical scenario | The table name differs from the class name |

> **Rule of Thumb:** The name that ends up in your SQL queries is the one on `@Table`. The name on `@Entity` is just how the entity is *called inside the context*.

### 4.4 `@Id` — the primary key is mandatory

> **Critical rule:** **Every entity has an ID. There is no such thing as an entity without an ID in JPA.** (IntelliJ flags an entity with no `@Id`.)

- The ID may be **declared in the class itself** or **inherited from a superclass** (inheritance will be covered later).
- **What if the DB table has no primary key?** Relational databases allow that, but JPA does not. You must find a column — or a **combination of columns** — that is unique:

| Scenario | Solution |
|---|---|
| 90%+ of cases | **Simple primary key** — an artificial key, e.g., auto-incremented `id` or sequence-backed |
| No natural single unique column | **Composed (composite) primary key** — a combination of columns *(how-to in a later lesson)* |
| Worst case | **All columns** of the table form the composed primary key |

> **Warning:** If even *all columns together* aren't unique, you have **duplicated rows in the database — which doesn't make sense** and signals a real data problem.

- The terms **"ID" and "primary key"** are used **synonymously** in this course.

### 4.5 `@Column`
- Table ↔ `@Table`; column ↔ `@Column`.
- Use it to specify **column details**, most commonly the **column name** when it differs from the field name (e.g., DB column `employee_id` but field `id`).
- **Default behavior (without `@Column`):** the implementation uses the **field name**.

### 4.6 Best practice: don't over-annotate

> **Best Practice:** Use **only the annotations you really need.** Don't put `@Table` and `@Column` everywhere.

| Position | Argument |
|---|---|
| **Always annotate** (some developers) | Protects against a class/field being renamed later and silently breaking the mapping. |
| **Annotate only when needed** (instructor's preference) | Renames-that-break-mapping are rare in practice; **less verbosity ⇒ easier to understand and maintain**. |

The instructor acknowledges this is **debatable**, but prefers minimal annotations.

---

## 5. The Jakarta Persistence Specification as Your Source of Truth

- The **Jakarta Persistence Specification** is a PDF of roughly **700 pages**.
- **Any implementation** claiming compliance (Hibernate or another) **must fulfill everything** in it.
- All JPA annotations belong to the `jakarta.persistence` package or its sub-packages.

> **Recommendation:** If you want to learn about an annotation or behavior, **go to the specification first** — *not* Stack Overflow, *not* forums, *not* ChatGPT. For example, the section on the **entity class** explains what an entity means, with examples.

The instructor will not read the document line by line during the lessons, but strongly recommends reading it.

---

## 6. The Persistence Context: The Core Mental Model

This is flagged as **one of the most important concepts** in the whole course.

> **Golden Rule:** When working with an ORM like Hibernate, **you never think about operations on the database directly. You work with the *context*.**

### Definition
The **persistence context** can be imagined as a **collection of entity instances**.

- It contains the instances **you want Hibernate to be aware of** for a specific use case.
- **Hibernate (or any JPA implementation) is aware of nothing other than what is inside this collection.**
- If you want Hibernate to **see** an object, or **work with** an object, **it must be in the context.**
- The **database itself is abstracted away** — you work with the context, and the implementation **mirrors the context to the database** (usually at the end of the transaction).

### Why this matters (and where bugs come from)
Depending on how you work with operations and configure the context, the framework might mirror it **well or badly**. Typical mistakes (future topics):
- **N+1 queries**
- **Unnecessary updates**

### JPA vs. JDBC mental model

| | **JDBC** | **JPA (Hibernate)** |
|---|---|---|
| Mindset | Imperative — direct control | You manipulate a **context**; SQL is a *consequence* |
| When SQL runs | Exactly when you call `executeQuery` / `executeUpdate` | **Not known in advance**; determined when the context is mirrored (flush / end of transaction), apart from queries needed to load data |
| Feeling | "In control" | Need to understand what will be mirrored at the end |
| Seeing the SQL | Obvious from code | Must **print/log the queries** (investigation techniques covered in a later lesson) |

---

## 7. Entity Manager Lifecycle in a Use Case

- You typically have **one `EntityManagerFactory`** (created from the data source) …
- … and you create **many `EntityManager`s** from it.
- **Each `EntityManager` represents one context.**
- An application normally uses **one context per use case**: create an `EntityManager` when the use case starts, and (if mutating data) **begin a transaction** that must be **committed** at the end.
- The **context is created together with the entity manager** and is initially **empty**.
- The entity manager **manages the context in both directions**: app ↔ context and context ↔ database.

> **Warning:** Transactions are a **must for mutating operations** (insert, update, delete).
>
> **Always close the context.** That is why vanilla JPA code always has `try { ... } finally { em.close(); }`. With higher-level abstractions like **Spring Data JPA**, this is handled for you.

### Startup sequence observed in the demo
1. A **DataSource** is created from the provided details.
2. An **`EntityManagerFactory`** is created from the data source.
3. **Contexts** (entity managers) are created from the factory as needed.

### Skeleton used in the demo (reconstructed)

```java
EntityManagerFactory emf = /* built from the custom PersistenceUnitInfo
                              via the Hibernate provider */;
EntityManager em = emf.createEntityManager();   // creates a new (empty) context

try {
    em.getTransaction().begin();

    // ... operations on the context go here ...

    em.getTransaction().commit();   // context is mirrored to the DB here
} finally {
    em.close();                     // always close the context
}
```

> **Debugging pitfall seen live:** The entity wasn't found because the persistence unit info still listed the **previous lesson's entity class name** (`Product`) from copy-pasted code. Since entities weren't correctly registered, `Employee` was not recognized. Fix: update the entity class name list to `entities.Employee`. *(Reminder: normally, frameworks detect entities via reflection, so you wouldn't list them manually.)*

---

## 8. Operation 1: `find`

### Purpose
Retrieve an entity **by its primary key** — and **add it to the context**.

```java
Employee e1 = em.find(Employee.class, 1);   // Type + value of the primary key
System.out.println(e1);                      // uses the overridden toString()
```

- **Parameter 1:** the entity type (`Employee.class`).
- **Parameter 2:** the **value of the primary key** (matching your ID's type).
- Even though it feels like "a query", `find` is an **operation on the entity manager (context manager)**.

### What `find` does, step by step
1. Checks **whether the instance is already in the context**.
2. If **not**, sends a `SELECT` to the database and retrieves the row.
3. **Creates an entity instance and places it in the context.**
4. Returns the instance.

### Consequence: repeated `find` calls hit the DB only once
> If you call `find` multiple times with the **same primary key** inside the same context, **only the first call queries the database.** Afterwards the instance is already in the context and is served from it.

> **Key insight:** "Even `find` itself, for the app, is from the context." The DB query is just what the implementation does *when the context doesn't yet have the object*.

---

## 9. Automatic Dirty Checking: Why There Is No `update`

### The experiment

```java
em.getTransaction().begin();

Employee e1 = em.find(Employee.class, 1);   // loaded + now in the context
e1.setName("Laurentiu");                     // only a change in the context – NO SQL yet

em.getTransaction().commit();                // context mirrored → UPDATE is sent
```

**Result:** the database row's name changes — **without any explicit "update" call.**

### Why it works
- At the **end of the transaction** (by default), the context is **mirrored to the database**.
- Hibernate **compares the state in the context with the loaded state** and detects the differences.
- It issues an `UPDATE` for what changed.

> **Critical timing point:** The update is **not** sent when `setName(...)` executes. Changing a field just changes an attribute **in the context**. The SQL is sent when the transaction ends.

### There is no `update` method
> **There is no `update` operation in the `EntityManager`** — not in Hibernate, not in any JPA implementation. The philosophy is: **change the managed object; the context is mirrored.**

### Common misconception: calling `save()` in Spring Data
In **Spring Data**, there is a `save` method. Developers often call `save()` after merely changing a value on an entity.

> **Misconception:** `save()` after changing a managed entity is **not needed**.
> `save` is relevant when **persisting** (it combines **persist** and **merge** operations — details later). When you only change values on an entity that is already in the context, the change is detected automatically.

### Experiment: change and revert → no query
```java
Employee e1 = em.find(Employee.class, 1);   // SELECT sent (context was empty)
e1.setName("John Doe");                      // no query
e1.setName("Laurentiu");                     // no query – back to the DB's current value
// commit → context identical to DB → NO UPDATE
```

**Explanation:** At the end of the transaction the context **already mirrors the database**, so **no update is sent**. Intermediate changes are irrelevant — only the **final state vs. loaded state** matters.

> **Mental model:** You cannot know which queries will be sent just by reading line-by-line; you only know **at the end** what the context diff is. Use SQL logging to inspect (future lesson).

---

## 10. Operation 2: `remove` (and the "no queries" experiment)

### Experiment shown
Remove the instance, then persist it again with the same details, ending up with the context identical to the DB:

```java
Employee e1 = em.find(Employee.class, 1);   // SELECT
em.remove(e1);                               // marks for removal – no SQL yet
em.persist(e1);                              // makes it a managed, to-be-kept entity again
// commit → state matches DB → NO DELETE/INSERT/UPDATE; only the SELECT occurred
```

**Takeaway:** This is an example of an app that **only sends a `SELECT`**: all other operations only manipulate the context, and at the end the context equals the DB.

### Self-correction by the instructor
Initially described as *"remove from the context"*. **Correction:**

> **`remove` marks the entity for removal** — it stays in the context but is scheduled to be deleted from the DB when the context is mirrored. (Taking an entity **out of the context** is `detach`.)

---

## 11. Overview of All Entity Manager Operations

| Operation | What it does (beginner mental model) |
|---|---|
| **`persist`** | **Adds** a *new* entity instance to the context and **marks it to be persisted** → results in an **`INSERT`** at the end of the transaction. (Slightly more than "add to context", but that's enough for now.) |
| **`find`** | Finds by **primary key**: gets from the DB (if not already in the context) and **adds to the context**. |
| **`remove`** | **Marks the entity for removal** (→ `DELETE` when mirrored). |
| **`merge`** | Takes an entity **created outside the context** and **brings it into the context** (see §12). |
| **`detach`** | **Takes the entity out of the context** (the opposite of `merge`); changes afterwards are no longer tracked. |
| **`refresh`** | **Mirrors the database into the context** — discard instance changes and reload DB state. |
| **`getReference`** | *(Forgotten during the lecture; mentioned at the end.)* Covered next lesson. |
| ~~`update`~~ | **Does not exist.** |

> **Next lesson:** the **entity lifecycle** — what you can do with an entity in the context using these operations.

---

## 12. Operation 3: `merge` vs. an Unmanaged Instance

### Experiment A — creating an instance with `new` does **nothing**

```java
em.getTransaction().begin();

Employee e1 = new Employee();   // created OUTSIDE the context
e1.setId(1);                    // same primary key as an existing row
e1.setName("John Doe");
e1.setAddress("something");

em.getTransaction().commit();   // NO update – e1 is not in the context
```

**Result:** The DB still shows the old name. **No update, no query.**

**Why:** Even though `e1` has the same PK and different values, **it is not part of the context**. At the end of the transaction, **only the context is mirrored.**

### Why the earlier `find` example *did* change the DB
`find` does two things: **(1) queries and returns the instance**, and **(2) makes sure the instance is in the context.** That's why `setName(...)` had an effect.

### Experiment B — `merge` pulls the instance into the context

```java
em.getTransaction().begin();

Employee e1 = new Employee();
e1.setId(1);
e1.setName("John Doe");
e1.setAddress("something");

em.merge(e1);                   // brings the detached/new-instance state into the context

em.getTransaction().commit();   // name changes in DB to "John Doe"
```

**Result:** The database row is updated (e.g., from "Mary" to "John Doe").

### Experiment C — change after creation but *without* `merge`
```java
Employee e1 = new Employee();
e1.setId(1);
e1.setName("John Doe");
// ... later
e1.setName("Alice");            // no merge, no find, no persist
// commit → NO impact; DB still "John Doe"
```

> **Key lesson:** Even though `Employee` is a class annotated with `@Entity`, **an instance is only tracked by Hibernate if it's in the context.** If it's not, changes to it are **ignored** (not mirrored).
>
> **Rule of Thumb:** *If you want something to impact the persistent layer, make sure — one way or another — that it is in the context.*

### `persist` vs. `merge`

| | **`persist`** | **`merge`** |
|---|---|---|
| Typical situation | A **brand-new** entity that does not yet exist in the DB | An instance **you created yourself** that **already exists** in the DB, but isn't in the context |
| Effect at commit | **`INSERT`** | **Update** for differing values (state is copied into the context) |
| Intent | "Add this new record" | "Force this externally created instance into the context so it can be operated on" |

### Three ways to get entities into the context (learned so far)

| # | Operation | Meaning |
|---|---|---|
| 1 | **`persist`** *(from Lecture 1)* | Add an entity representing a **new** record → marked for persistence → `INSERT` at end of transaction |
| 2 | **`find`** | Load by primary key from DB → entity is now in the context |
| 3 | **`merge`** | Take your own externally created instance and **force it into the context** |

Ways to get things **out of / change the status in** the context: **`detach`** (take out; no DB impact), **`remove`** (stays in context, marked for deletion), **`refresh`** (reload from DB, discarding instance changes).

---

## 13. Q&A & Key Clarifications

### Q1. What is the difference between `@Entity(name = ...)` and `@Table(name = ...)`?
- `@Entity`'s only purpose is to declare that the class models a database entity. Its `name` attribute gives the entity a **name inside the context** — it is **not used in queries**.
- `@Table(name = ...)` tells the implementation the **actual table name**, which **is used in the generated SQL**.
- You will rarely set a name on `@Entity`; you'll commonly use `@Table` when the table name differs from the class name. *(See §4.3.)*

### Q2. Why did you hard-code configuration? Is that real-world?
No. It was **for demonstration speed** (only ~1 hour per lesson). In real apps, values are read from properties/environment/vault; credentials are never in code. *(See §2.)*

### Q3. What is the definition of "the context"?
A **collection** that the JPA implementation works with — the place where you put the objects Hibernate will work with **for a specific use case**. **If it isn't in the context, Hibernate doesn't see it.** *(See §6.)*

### Q4. What if the table has no primary key?
JPA still requires an ID: use a unique column, a **composite key**, or — worst case — **all columns**. *(See §4.4.)*

### Q5. What would happen if we used `persist` instead of `merge` in the example (same PK already in DB)?
The instructor **wasn't certain** and promised to **check the specification**, guessing that since the PK already exists it might just put it into the context and result in an update. He noted such edge cases are not common in real apps — you normally don't persist something you know already exists.

> **⚠ Study note (clarification added to these notes):** Per the JPA specification and Hibernate's actual behavior, calling `persist` on a **new (transient) instance whose identifier already exists in the database** does **not** behave like `merge`. `persist` treats the object as a *new* record, so you'll get an **insert attempt that fails** with a primary-key/duplicate-key error (surfacing as `EntityExistsException`, `PersistenceException`, or a constraint violation at flush/commit, depending on ID generation strategy). `merge` is the correct operation for "existing record, instance created outside the context." Verify in the spec/your Hibernate version.

### Q6. Is `remove` removing from the DB or from the context?
`remove` is an operation on the **context** — it **marks the entity for removal**; the actual `DELETE` happens when the context is mirrored. *(See §10.)*

---

## 14. Lecture Summary & Key Takeaways

### Concepts checklist
- [ ] **JPA = specification; Hibernate = implementation.** Hibernate uses **JDBC** underneath, so you **always need the vendor JDBC driver**.
- [ ] Configuration (persistence unit name, provider class, transaction type, data source, entity list) comes from **external sources** in real apps — **never hard-code credentials**; use a vault.
- [ ] `PersistenceUnitInfo` is the contract used to configure JPA **in code**; the provider's main class must come from the **implementation**, not the spec.
- [ ] **`@Entity`** — marks a class as modeling a DB entity.
- [ ] **`@Table(name=...)`** — needed when the table name ≠ class name; also for schema, constraints, indexes. Name used in **generated SQL**.
- [ ] **`@Entity(name=...)`** — name **inside the context** only; rarely used; **not in SQL**.
- [ ] **`@Id`** — **mandatory**; no entity without an ID. Use a simple PK, a composite PK, or (worst case) all columns.
- [ ] **`@Column(name=...)`** — needed when column name ≠ field name; otherwise the field name is used.
- [ ] **Use only the annotations you need** — less verbosity, better maintainability.
- [ ] The **JPA specification (~700-page PDF)** is the authoritative source.
- [ ] **You work with the *context*, not the database.** Hibernate only sees what's **in the context**.
- [ ] **One `EntityManagerFactory`, many `EntityManager`s; one context per use case.** Always **close** the entity manager.
- [ ] Mutations need a **transaction**; the context is **mirrored to the DB at the end** of the transaction.
- [ ] **`find`**: by PK; loads into context; **repeated `find` on same PK = one query**.
- [ ] **Changing a managed entity's field is enough** — **no `update` method exists**; no need for `save()` in Spring Data after simple changes.
- [ ] SQL is **not sent at the `setX()` line**; it is sent when the context is mirrored. **Change-then-revert ⇒ no query.**
- [ ] **`new Employee()` is not managed** — changes to it are ignored until you bring it into the context.
- [ ] **`merge`**: bring an externally created instance (for an existing record) into the context.
- [ ] **`persist`**: for **new** records → `INSERT`.
- [ ] **`remove`**: marks for removal; **`detach`**: takes out of context; **`refresh`**: reload from DB; **`getReference`**: next lesson.

### Rules of thumb (quick revision)

> 1. **If it's not in the context, Hibernate doesn't see it.**
> 2. **There is no `update` — modify managed entities and let the context mirror.**
> 3. **Don't expect JDBC-style control over when SQL fires.**
> 4. **Every entity needs an ID.**
> 5. **Annotate only what's necessary.**
> 6. **Configuration comes from the environment; secrets from a vault.**

### Coming next
- Entity **lifecycle** and the remaining operations (`remove`, `detach`, `refresh`, `getReference`) with examples.
- Embeddable classes and composite primary keys.
- Relationships and more complex modeling.
- Inspecting/printing generated queries; N+1 and unnecessary updates.
