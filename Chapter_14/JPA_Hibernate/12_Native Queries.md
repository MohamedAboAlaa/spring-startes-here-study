# Lecture 12 — Native Queries with JPA & Hibernate

> **Lecture theme:** When (and when *not*) to use native SQL in an ORM-based application, and how to avoid needing native queries by moving complexity into the database through **Views** and **Stored Procedures**.

---

## Table of Contents

1. [Context & Setup](#1-context--setup)
2. [What Is a Native Query? (JPQL vs. Native SQL)](#2-what-is-a-native-query-jpql-vs-native-sql)
3. [Why Native Queries Are Normally Avoided](#3-why-native-queries-are-normally-avoided)
4. [How to Execute a Native Query](#4-how-to-execute-a-native-query)
5. [When Native Queries *Are* Appropriate](#5-when-native-queries-are-appropriate)
6. [Avoiding Native Queries, Technique 1: Database Views](#6-avoiding-native-queries-technique-1-database-views)
7. [Avoiding Native Queries, Technique 2: Stored Procedures](#7-avoiding-native-queries-technique-2-stored-procedures)
8. [Views vs. Stored Procedures](#8-views-vs-stored-procedures)
9. [Q&A & Key Clarifications](#9-qa--key-clarifications)
10. [Lecture Summary & Key Takeaways](#10-lecture-summary--key-takeaways)

---

## 1. Context & Setup

- The lecture reuses the project from previous lessons (plain Java + Hibernate, **no Spring**, executing inside an explicit transaction as in earlier lessons).
- Database: **MySQL**, client: **MySQL Workbench**.
- Schema: three tables — `course`, `enrollment`, `student`. Only **`student`** is used today because **relationships are not the focus**; this lecture is purely about "technicalities" of querying.
- Previously covered (prerequisites):
  - Operations directly on the **persistence context** (`persist`, `find`, `merge`, ...).
  - **JPQL** queries created with `createQuery(...)`.
  - **Named queries** created with `createNamedQuery(...)`.
  - Relationships of various kinds.
- **Upcoming (not yet covered):** the **Criteria API** — mentioned as a future lesson.

---

## 2. What Is a Native Query? (JPQL vs. Native SQL)

A **native query** is a query written **directly in the query language of the underlying database** (e.g., MySQL SQL dialect). It can be copy-pasted straight into a DB client (e.g., Workbench) and run unchanged.

```sql
-- Native SQL: runs as-is in MySQL Workbench
SELECT * FROM student;
```

```java
// JPQL: only understood by the JPA provider (Hibernate), NOT by the database
"SELECT s FROM Student s"
```

### The conceptual difference (mental model)

| Aspect | **JPQL** | **Native SQL** |
|---|---|---|
| `Student` refers to… | A **Java class / entity** (object model) | A **database table** |
| `s` in `FROM Student s` | An **alias / declared object variable** (standard object-declaration syntax) | N/A (table-oriented syntax) |
| Where it is "executed" | Conceptually **on the JPA context** (translated by the provider into SQL) | **Directly on the table(s)** in the database |
| Who translates it | Hibernate → generates SQL (possibly "strangely named", optimized SQL) | Nobody — passed through **verbatim** |
| Portability | DB-independent (specification-level) | Tied to a specific DB dialect/features |

> **Key mental model:** In JPQL you query **objects**; in native SQL you query **tables**. Same-looking text, fundamentally different meaning.

---

## 3. Why Native Queries Are Normally Avoided

> **Rule of thumb:** *Avoid native queries with ORM frameworks (especially JPA implementations like Hibernate) as much as possible.*

### 3.1 You bypass what the framework gives you

By writing SQL directly, you **step over the entire philosophy of the framework** you chose. Items the instructor listed as being skipped or weakened:

- **Caching** support out of the box.
- Built-in **protection mechanisms** (e.g., SQL-injection checks in some cases).
- **Performance improvements** and query optimizations (including query translation/indexing-related improvements).

> You chose an **ORM (Object-Relational Mapping)** framework because you want to **work with objects** and let something abstract behind the scenes translate operations into the most performant DB calls. Native queries undercut that choice.

### 3.2 Loss of independence from the database

- Native SQL ties your persistence layer to **one DB technology/dialect**.
- Counter-argument raised by the instructor himself: *changing DB technology is rare* — he has seen a full persistence-layer migration (e.g., Postgres → Oracle) only "once or twice in a career".
- **But** DB portability is **not the only reason** to use an ORM. The other is **keeping architectural layers decoupled** as much as possible.

### 3.3 The real-world anti-pattern: "Native because I'm comfortable with SQL"

Instructor's observations from real projects:

- Developers use native queries because **they are not comfortable with JPQL**, or **don't even know JPQL / Criteria API exist**, or are simply *afraid* of JPQL.
- Some projects use native queries in **almost the whole application** → then **"why use Hibernate at all?"** (maybe only for relationships) — you skip *"maybe three quarters of what Hibernate offers"*.
- The fear is **psychological**: JPQL is **very similar** to SQL (proved in earlier lessons). Learn it — it matters and makes sense for a Hibernate-based application.

> **Warning:** Being comfortable with SQL (from learning JDBC first) is **not** a valid justification for using native queries throughout a JPA application.

---

## 4. How to Execute a Native Query

The API is parallel to the JPQL one:

| Purpose | Method |
|---|---|
| JPQL query | `entityManager.createQuery(...)` |
| Named query | `entityManager.createNamedQuery(...)` |
| **Native query** | **`entityManager.createNativeQuery(...)`** |

### 4.1 Mapping the result

- If the selected columns map to an **existing entity**, pass the entity class as the second argument so you get managed entity instances.
- Otherwise results come back as a generic **collection of raw values** (e.g., `Object[]` rows) — **harder to parse**.
- The behavior is **analogous to projections in JPQL** (covered earlier): *what you get depends on what you select*.

### 4.2 Code

```java
// Native query mapped to the Student entity
Query query = entityManager.createNativeQuery(
        "SELECT * FROM student",   // raw SQL, executed as-is
        Student.class              // map each row to a Student entity
);

// Parameters can be set exactly as with JPQL (e.g., positional / named)
// query.setParameter(1, someValue);

@SuppressWarnings("unchecked")
List<Student> students = query.getResultList();

students.forEach(System.out::println);   // simple demo: print to console
```

### 4.3 Important API quirk: no `TypedQuery` for native queries

> **Note:** All `createNativeQuery(...)` overloads return the plain **`Query`** — **never** `TypedQuery<T>`, even if you pass the result class. The instructor didn't know why the API designers chose this.
>
> - `TypedQuery` **extends** `Query`, so `Query` is the **"super contract"**.
> - You have **no alternative** — you must accept `Query` (and handle the unchecked cast / `@SuppressWarnings`).

### 4.4 Execution behavior

- Whether the query is trivial or very large, **the way you call it is identical**.
- **Hibernate runs exactly the SQL you wrote** (visible in the SQL log) — *no translation, no rewriting*.

| JPQL | Native |
|---|---|
| Translated by Hibernate into (often optimized) SQL; generated SQL can look different from what you expect | Executed **verbatim** — "nothing spectacular happens" |
| Risk if design is poor: **N+1 queries**, **unneeded updates** | You get exactly what you wrote — for better or worse |

---

## 5. When Native Queries *Are* Appropriate

Native queries **exist for a reason** — there are legitimate cases.

> **The one case recommended by the instructor:** use native queries **only** when the use case **can only be achieved through a native function/capability of your specific database technology** and **cannot reasonably be solved otherwise**.

### Decision rule

1. Can it be expressed in **JPQL**? → Use JPQL.
2. Can it be expressed with the **Criteria API** (or other Hibernate/JPA-specific abstractions, i.e., specification level)? → Use that.
3. Can complexity be moved into the DB via a **View** or **Stored Procedure** while keeping the app code JPA-based? → Do that (see §6, §7).
4. **Only if none of the above work** → use a native query.

> **Rule of Thumb:** Use native stuff **only if it is the only thing that can solve your case.** In all other cases, prefer the JPA-/Hibernate-level abstraction.

---

## 6. Avoiding Native Queries, Technique 1: Database Views

### 6.1 The real-world problem

- Real JPQL is rarely `select s from Student s` — queries can be **very large** with joins, operators, etc.
- Developers often **avoid translating** big queries to JPQL, especially when:
  - A **DBA** hands them a large SQL query and the dev is **lazy or doesn't know how to translate** it.
  - The dev thinks: "It's too big, I'll just paste it as native."
- What they often **miss**: in many cases the complexity can be **pushed into a DB view**.

### 6.2 The technique

> **Mental model:** **Views are to JPQL what tables are to JPQL** — a view can be mapped as an **entity** and queried exactly like a table-backed entity.

Steps:

1. **Analyze** the large query; extract the big/complex part.
2. **Create a view** in the database containing that part.
3. **Map an entity to the view** (`@Entity` + `@Table(name = "<view name>")`).
4. Query the entity with **simple JPQL** (or Criteria API) from the application.

### 6.3 Demo: create the view

The instructor's example is intentionally trivial ("a dumb example" — you wouldn't normally create a view just for `DISTINCT`, since JPQL supports it too). The goal is only to demonstrate the mechanics.

```sql
-- Create a view containing the "complex" part of the query
CREATE VIEW unique_students AS
SELECT DISTINCT *          -- (demo only; real views would contain joins/aggregations/etc.)
FROM student;
```

### 6.4 Map an entity to the view

```java
import jakarta.persistence.Entity;      // or javax.persistence.* depending on version
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "unique_students")   // NOTE: the @Table name can be a VIEW name, not only a table
public class DistinctStudent {

    @Id
    private Integer id;

    private String name;
    // Mirror the columns of the view. Same as Student, but
    // WITHOUT relationships (not needed for this demo).

    // getters, setters, toString() ...
}
```

Key points:

- It's a **normal entity** from Hibernate's point of view — `@Entity` + `@Table`.
- Despite the annotation being called `@Table`, you **put the view's name** there.
- **Views are read-only/immutable** — they are for **displaying/reporting data**; you **cannot modify data** through them.
  - Therefore this entity should be treated as **read-only**.
- **Better real-world practice:** instead of mapping an *entity* for a view used only for reading, create a **DTO** (e.g., a **Java `record`** if your Java version supports it, or an **immutable class**) and use DTOs for selection. (Skipped in the demo to save time.)

### 6.5 Register the entity (plain Hibernate only)

Because the demo uses **plain Hibernate without a framework**, the new entity must be **manually registered** (e.g., in `persistence.xml` or the equivalent configuration):

```xml
<persistence-unit name="demo-pu">
    <class>com.example.Student</class>
    <class>com.example.DistinctStudent</class> <!-- must add manually -->
    <!-- ... -->
</persistence-unit>
```

> **Note:** In a real Spring-based application, **entity scanning** does this automatically, so you normally wouldn't do it by hand.

### 6.6 Query the view with JPQL (no native query!)

```java
// JPQL against the entity that represents the view -> can use TypedQuery!
TypedQuery<DistinctStudent> query = entityManager.createQuery(
        "SELECT s FROM DistinctStudent s",   // note: don't forget the FROM clause!
        DistinctStudent.class
);

List<DistinctStudent> students = query.getResultList();
students.forEach(System.out::println);       // requires a toString() on the entity
```

Observations from the live session:

- Because it's `createQuery` (JPQL) and **not** `createNativeQuery`, you **can use `TypedQuery`**.
- **Live-coding mistakes (instructive):**
  - First attempt failed with a **"mismatched input 's'"** parser error — the **`FROM` keyword was missing** in the JPQL.
  - Output looked unhelpful until a **`toString()`** was added to the entity.
- The **generated SQL** selects **from the view** (with the usual Hibernate-style alias naming), confirming that the "native" part now lives in the database.

### 6.7 Limitations

> **Limitation:** This works **only for `SELECT`-type use cases** (reporting/reading). Since views can't be used to change data, it can't replace native DML. Still, **most queries are selects**, so this covers the majority of cases.

> **Trick summary:** *Move the native part into the database (view), keep the application code on JPQL.*

---

## 7. Avoiding Native Queries, Technique 2: Stored Procedures

A **more powerful** alternative: move logic into **functions / stored procedures** and call them from JPA.

> Instructor's note: even for the pagination question raised in chat (see Q&A), stored procedures could be a possible solution for hard cases.

### 7.1 Why stored procedures are more powerful than views

- A **view** = just a stored **query** → produces a virtual table; **reporting only**; **cannot change data**.
- A **stored procedure** can contain **logic** (control flow, multiple statements) and **can do more than read data**.

### 7.2 Demo: create a simple stored procedure in MySQL

Simple example (imagine it instead being a complex query/logic):

```sql
-- Change the delimiter so MySQL doesn't terminate the procedure at the first ';'
DELIMITER $$

CREATE PROCEDURE get_student(IN p_id INT)
BEGIN
    SELECT *
    FROM student s
    WHERE s.id = p_id;       -- parameter named p_id to avoid ambiguity with the column "id"
END $$

DELIMITER ;                   -- IMPORTANT: restore the delimiter back to ';'

-- Test directly in the DB client
CALL get_student(1);
```

Live-coding notes:

- The instructor first named the parameter `ID` and noted it's **"not the best choice"** because it's **ambiguous vs. the column name** — he then used an alias (`s.id = ID`) to disambiguate. A distinct parameter name like `p_id` is cleaner.
- He initially **forgot to change the delimiter back to `;`** — a common gotcha when creating procedures in MySQL clients.

### 7.3 Calling the stored procedure from JPA/Hibernate

Hibernate generates the `CALL ...` statement for you — you don't write it by hand.

```java
import jakarta.persistence.ParameterMode;
import jakarta.persistence.StoredProcedureQuery;

StoredProcedureQuery query = entityManager.createStoredProcedureQuery(
        "get_student",          // name of the stored procedure in the DB
        Student.class           // result class (what each returned row maps to)
);

// Register every parameter: name, Java type, and mode
query.registerStoredProcedureParameter(
        "p_id",                 // parameter name as declared in the procedure
        Integer.class,          // Java type (Long would also work if the PK were a long)
        ParameterMode.IN        // IN / OUT / INOUT / REF_CURSOR
);

// Provide the value
query.setParameter("p_id", 1);

// StoredProcedureQuery is also a Query -> same result API
@SuppressWarnings("unchecked")
List<Student> students = query.getResultList();
students.forEach(System.out::println);
```

Key points:

- The returned `StoredProcedureQuery` **is a `Query`** — so you can use it as `Query` or `StoredProcedureQuery`, and call `getResultList()` as usual.
- You can **register multiple parameters**, each with **name + type + mode**.
- The instructor's demo output matched exactly what the DB client returned when calling the procedure manually; the SQL log showed Hibernate generating the `CALL` itself.
- The code is **commented and will be pushed to the instructor's GitHub** after the live session (latest by the next day).

### 7.4 Parameter modes

| Mode | Meaning |
|---|---|
| `IN` | Input parameter (value passed into the procedure) |
| `OUT` | Output parameter (value returned by the procedure) |
| `INOUT` | Both input and output |
| `REF_CURSOR` | Cursor-type result (the instructor said he doesn't know what the cursor mode fully does) |

> **Warning (DB-dependent behavior):** Which modes are supported — and the **syntax** of procedures — **differs by database technology** (MySQL vs. PostgreSQL vs. Oracle, etc.). Be careful and check what your DB supports. The `ParameterMode` enum simply supplies **constants representing the parameter kinds**.

### 7.5 Why this is still "decoupled"

By moving the complex/native piece into a **DB-side procedure**, the application code only contains a **procedure call via JPA API** — avoiding raw native SQL sprinkled across the code base.

---

## 8. Views vs. Stored Procedures

| Aspect | **View** | **Stored Procedure** |
|---|---|---|
| What it is | A stored (named) **query** exposed as a virtual table | A stored **routine** that can contain logic |
| Can modify data? | **No** — read/reporting only | **Yes** — "much more than that" |
| Contains logic / control flow? | No | Yes |
| Parameters | None (filter in JPQL against the mapped entity) | **IN / OUT / INOUT / (cursor)** |
| JPA integration | Map as an **`@Entity`** (`@Table(name="view")`) → use **JPQL / Criteria** | **`createStoredProcedureQuery`** + `registerStoredProcedureParameter` |
| Can use `TypedQuery`? | **Yes** (it's JPQL) | Returns `StoredProcedureQuery` (a `Query`) |
| Portability | Fairly portable SQL | Syntax/features **vary by DB** |
| Best for | Reusing a complex **SELECT** | Complex logic, multi-step operations, DB-specific features |

### Native Query vs. Alternatives — overview

| Approach | App-level code | Keeps JPA benefits? | Typical use |
|---|---|---|---|
| **JPQL / Criteria** | JPQL | ✅ Fully | Default choice |
| **Native query** | Raw SQL | ❌ Largely bypassed | Only when a DB-specific feature is unavoidable |
| **View + entity** | JPQL on view entity | ✅ Mostly | Large/complex read queries |
| **Stored procedure** | `StoredProcedureQuery` | ⚠️ Partially | Complex logic, DB-side processing |

---

## 9. Q&A & Key Clarifications

### Q1. "With basic annotations, primitive types are always fetched eagerly — and even `LAZY` doesn't help. Correct?"

- **Per the JPA specification** and how implementations work, basic attributes can be marked lazy; **Hibernate behaves correctly** — a `LAZY` attribute is **not retrieved** as long as it is **not used**.
- **The common misconception:** *any usage* of the attribute triggers loading — including:
  - Printing it / logging it.
  - **Looking at it in the debugger** (debug mode evaluates getters/fields and triggers the load!).
- **Takeaway:** **LAZY = "not retrieved unless used"** — and "used" includes accidental use via logs or the debugger.

> **Warning:** If you think lazy loading "isn't working", check whether you (or your debugger/logging/`toString()`) are **touching the attribute**.

### Q2. "Complex JOIN query + pageable results — how?"

- The **complexity of a query does not affect pagination**. You can paginate a query that's 100+ lines long.
- The instructor asked for a concrete example to clarify (couldn't fully answer without one).
- If there's a genuinely hard case, the **view / stored-procedure** techniques above might offer a solution.

### Q3. (Spring Data JPA) "Two repositories, same `@Transactional` service method — same persistence context or two?"

- The **persistence context is scoped per transaction**.
- If both repositories are used inside **one transaction**, the entities obtained from both are in the **same persistence context**.
- **Prerequisite:** place the transaction at the **service layer** (`@Transactional` on the service method), so there is **one transaction per use case**.
  - Without it, the default is **one transaction per repository call**, meaning **separate contexts**.

> **Best practice:** **One transaction per use case**, demarcated at the **service layer** — then all instances from all repositories used by that use case share **one persistence context**.

### Q4. "Stored procedures can have IN and OUT parameters, right?"

- Yes. Hence `ParameterMode` — multiple kinds exist (`IN`, `OUT`, `INOUT`, and a cursor type). Support **varies by DB** (MySQL / PostgreSQL / Oracle) — be careful.

### Q5. Community tooling mentioned (instructor did not use these)

- **P6Spy** and **Hibernate logging tools** were suggested by viewers. The instructor had **no experience** with them (used standard logging and **profiling** to inspect queries) but noted them for future learning.
- A viewer requested a **Thymeleaf** series — instructor acknowledged it as a possibility.

---

## 10. Lecture Summary & Key Takeaways

### ✅ Concepts

- [ ] **Native query** = SQL written in the DB's own dialect; runs **verbatim** against **tables**. **JPQL** = query over **entities/objects**, translated by the JPA provider.
- [ ] Native queries **bypass** ORM benefits: **caching**, built-in safety checks (e.g., injection), **performance optimizations/translation**.
- [ ] They reduce **DB independence** and **layer decoupling** (though DB switching is rare in practice).
- [ ] Don't use native queries merely because you're **comfortable with SQL / JDBC** or **afraid of JPQL** — JPQL is very close to SQL. If an app is *all* native queries, **why use Hibernate?**
- [ ] Hibernate-translated JPQL can cause **N+1 queries** or **unneeded updates** if poorly designed; native queries give *exactly* what you wrote.

### ✅ API Reminders

- [ ] `entityManager.createNativeQuery(sql, Entity.class)` → returns **`Query`** (**never `TypedQuery`**; `Query` is the "super contract").
- [ ] Without a result class, rows come back as raw/generic collections (harder to parse).
- [ ] Parameters are set like in JPQL; calling convention is identical regardless of query size.
- [ ] Stored procedures: `createStoredProcedureQuery(name, ResultClass)` → `registerStoredProcedureParameter(name, type, ParameterMode)` → `setParameter(...)` → `getResultList()`.
- [ ] `ParameterMode`: **IN, OUT, INOUT, REF_CURSOR** — support is **DB-dependent**.

### ✅ When to use what (decision order)

1. [ ] **JPQL** → 2. [ ] **Criteria API** → 3. [ ] **View + mapped entity (or DTO)** for complex **reads** → 4. [ ] **Stored procedure** for logic/complex operations → 5. [ ] **Native query** *only* when a DB-specific capability makes it the **sole** option.

### ✅ Views

- [ ] A **view** is mapped with `@Entity` + `@Table(name = "<view_name>")`.
- [ ] Views are **read-only** (reporting only) → treat the entity as **immutable**; better yet, use a **DTO (record / immutable class)**.
- [ ] Remember to **register the entity** manually in plain Hibernate (Spring scans automatically).
- [ ] Query the view with **JPQL → `TypedQuery` works**.

### ✅ Stored Procedures

- [ ] More powerful than views: **logic + can modify data**.
- [ ] Syntax and parameter modes **vary by DB**; remember to **reset `DELIMITER` to `;`** after creating a procedure in MySQL.
- [ ] Hibernate generates the `CALL ...` for you.

### ✅ Misconception Busters

- [ ] **`LAZY` works** — but **any access** (print, log, `toString()`, **debugger**) triggers loading.
- [ ] **Query complexity ≠ pagination problem.**
- [ ] **Persistence context is per transaction** → put `@Transactional` at the **service layer** so multiple repositories share one context per use case.

> **Final Rule of Thumb:** *Native queries are the exception, not the default. Reach for them only when the database offers something JPQL/Criteria truly cannot express — and even then, consider hiding the native complexity behind a **view** or **stored procedure**.*
