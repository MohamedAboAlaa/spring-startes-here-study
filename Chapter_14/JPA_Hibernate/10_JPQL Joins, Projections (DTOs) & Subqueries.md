# Lecture 10 — JPQL Joins, Projections (DTOs) & Subqueries

> **Series context:** Continuation of the JPQL discussion started in Lesson 9 (simple queries). This lesson moves to *more complex* queries: **joins**, **multi-value projections**, **DTO projections**, and **inner queries (subqueries)**. Along the way, three important real-world pitfalls appear: the **N+1 query problem**, **`StackOverflowError` from `toString()` on bidirectional relationships**, and **`Stream`-based filtering anti-pattern**.
>
> **Still to come (not covered here):** `GROUP BY`, `HAVING`, `ORDER BY`, and **native queries** (next lessons), plus a dedicated lesson on `JOIN FETCH` / fetching strategies.

---

## Table of Contents

1. [Lesson Setup: The Domain Model](#1-lesson-setup-the-domain-model)
2. [Why Not `@ManyToMany`? Entity vs. Join Table](#2-why-not-manytomany-entity-vs-join-table)
3. [Writing JPQL with Java Text Blocks](#3-writing-jpql-with-java-text-blocks)
4. [Your First JPQL Join (Inner Join)](#4-your-first-jpql-join-inner-join)
5. [Executing the Query: `TypedQuery<Object[]>`](#5-executing-the-query-typedqueryobject)
6. [`getResultList()` vs `getSingleResult()` vs `getResultStream()`](#6-getresultlist-vs-getsingleresult-vs-getresultstream)
7. [Pitfall #1 — The N+1 Query Problem](#7-pitfall-1--the-n1-query-problem)
8. [Pitfall #2 — `StackOverflowError` from `toString()`](#8-pitfall-2--stackoverflowerror-from-tostring)
9. [Four Equivalent Ways to Write an Inner Join](#9-four-equivalent-ways-to-write-an-inner-join)
10. [LEFT JOIN and RIGHT JOIN](#10-left-join-and-right-join)
11. [Projections: From `Object[]` to DTOs (Records)](#11-projections-from-object-to-dtos-records)
12. [Subqueries (Inner Queries)](#12-subqueries-inner-queries)
13. [Q&A & Key Clarifications](#13-qa--key-clarifications)
14. [Lecture Summary & Key Takeaways](#14-lecture-summary--key-takeaways)

---

## 1. Lesson Setup: The Domain Model

The instructor prepared a project in advance with **three entities**, their tables, and sample data, so the lecture can focus purely on queries.

| Entity | Table | Relationships |
|---|---|---|
| `Student` | `student` | `@OneToMany` → `Enrollment` |
| `Course` | `course` | `@OneToMany` → `Enrollment` |
| `Enrollment` | `enrollment` | `@ManyToOne` → `Student`, `@ManyToOne` → `Course` |

```
Student 1 ────< Enrollment >──── 1 Course
```

- Relationships are **bidirectional** (`Student.enrollments`, `Course.enrollments`, `Enrollment.student`, `Enrollment.course`).
- The same boilerplate template used throughout the course is reused: an `EntityManager` built from the persistence unit, with a transaction opened and closed around the work.
- `show_sql` is **enabled** so the generated native SQL is visible in the console. This is essential for the lessons learned in this lecture.

> **Prerequisite warning:** If you jumped straight to this lesson without knowing how to create entities and map relationships (Lessons 1–9), go back first. The lecture assumes that knowledge.

> **Why bidirectional here?** It is **not a must**. The instructor made everything bidirectional purely *for demonstration flexibility* so he would not have to modify the entities while writing different queries. In a real application, **only keep the direction you actually need** (see [Section 8](#8-pitfall-2--stackoverflowerror-from-tostring) and [Section 7](#7-pitfall-1--the-n1-query-problem) for the costs of unnecessary bidirectionality).

---

## 2. Why Not `@ManyToMany`? Entity vs. Join Table

A very frequently asked question: *"Enrollment looks like a join table between Student and Course — shouldn't I have used `@ManyToMany`?"*

**Answer: it depends on whether the relationship table carries extra data.**

| Situation | Model it as |
|---|---|
| The table exists **only** to link two entities (just the two foreign keys, no other columns) | **Join table** → `@ManyToMany` |
| The table has **additional columns** (e.g., enrollment date, grade, status) | **Its own entity** with two `@ManyToOne` (i.e., two `@OneToMany` from the other sides) |

In this lecture, `Enrollment` has an **extra column**, so it is a full entity. (In larger real apps, there is usually more than one extra column.)

> **Rule of Thumb:** If the relationship needs to *carry data*, it is an **entity**. If it is *purely a link*, it is a **join table**.

---

## 3. Writing JPQL with Java Text Blocks

The instructor strongly prefers **Java Text Blocks** (`"""..."""`, introduced a few Java versions ago) for queries.

**Why:** They make multi-line strings far more readable — useful for **JPQL, SQL, HTML, XML, JSON**, anything that must be formatted a specific way inside a `String`.

```java
String jpql = """
        SELECT s, e
        FROM Student s
        JOIN s.enrollments e
        """;
```

### JPQL ≠ SQL (first-principles mental model)

> **Critical distinction:** JPQL never references **tables or columns**. It references **entities, their fields, and their relationships** (objects).
> - In JPQL: `Student s`, `s.enrollments` → *entities and object relationships*
> - In native SQL: `student`, `enrollment` → *tables and foreign keys*

This is why the instructor says "it's JPQL, not SQL" when writing queries — to avoid confusion.

---

## 4. Your First JPQL Join (Inner Join)

**Goal:** Get all students that have enrollments, together with their enrollments.

Because `Student` has a `@OneToMany` to `Enrollment`, we *join through the relationship property* — we don't write an `ON` clause manually.

```java
String jpql = """
        SELECT s, e
        FROM Student s
        INNER JOIN s.enrollments e
        """;
```

- `s` = alias for `Student`
- `s.enrollments` = the **relationship field** on the entity
- `e` = alias for each joined `Enrollment`
- Selecting **two** things (`s, e`) means each result row contains **two values**.

### Generated SQL (observed in console)

Behind the scenes Hibernate generates a native SQL **inner join** between `student` and `enrollment`, with the condition on the **foreign key in `enrollment`** matching the **primary key of `student`**:

```sql
-- Conceptual shape of what Hibernate generated
SELECT s.*, e.*
FROM student s
INNER JOIN enrollment e ON s.id = e.student_id;
```

> **Best practice:** Always check the generated SQL at least once after implementing queries to confirm it is **exactly what you expect** (more on this in the N+1 section).

---

## 5. Executing the Query: `TypedQuery<Object[]>`

Because the query selects **two different things** (`s` and `e`) that are not mapped into a single class, the result type must be `Object[]`.

```java
EntityManager em = emf.createEntityManager();
em.getTransaction().begin();

String jpql = """
        SELECT s, e
        FROM Student s
        INNER JOIN s.enrollments e
        """;

TypedQuery<Object[]> query = em.createQuery(jpql, Object[].class);

List<Object[]> results = query.getResultList();

results.forEach(row ->
        System.out.println(row[0] + " " + row[1])   // row[0] = Student, row[1] = Enrollment
);

em.getTransaction().commit();
em.close();
```

### Mental model of the result structure

```
List<Object[]>
 ├── [ Student(Alice), Enrollment(#1) ]
 ├── [ Student(Alice), Enrollment(#2) ]
 ├── [ Student(Bob),   Enrollment(#3) ]
 └── ...                                 // one array per resulting row
```

- **Index 0** → the first selected expression (`s` → `Student`)
- **Index 1** → the second selected expression (`e` → `Enrollment`)

> **Instructor's opinion:** `Object[]` works, but it's ugly and he **does not use it in real-world apps**. The better approach is a **DTO** (see [Section 11](#11-projections-from-object-to-dtos-records)).

### Why override `toString()`?

Without `toString()`, printing entities shows unreadable default `Class@hash` output. The instructor adds `toString()` to `Student`, `Enrollment`, and `Course` — **but carefully**, because this triggers a trap (see [Section 8](#8-pitfall-2--stackoverflowerror-from-tostring)).

---

## 6. `getResultList()` vs `getSingleResult()` vs `getResultStream()`

| Method | Use when | Behavior / Warning |
|---|---|---|
| `getResultList()` | You expect **0..N** results | Returns a `List`. Empty list if nothing found. |
| `getSingleResult()` | You expect **exactly one** result | **Throws an exception if there is no result** (and also if more than one). Always wrap in `try/catch` when "no result" is a valid scenario. |
| `getResultStream()` | — | Returns a `Stream`. **Instructor avoids it** (see below). |

> **Anti-pattern warning — `getResultStream()` + `.filter()`:**
> The instructor has seen juniors call `getResultStream()` and then use `.filter(...)` on it. **Don't do this.** Do filtering/logic **in the query** (the `WHERE` clause), not in Java after fetching all the data. Otherwise you load unnecessary rows from the database into memory.
>
> He avoids `getResultStream()` because it gives *"too much flexibility"* and is *"a very good temptation to make mistakes"*, especially for beginners with JPQL/Hibernate/JPA.

> **Rule of Thumb:** *Push as much logic as possible into the query itself.* Don't fetch everything and filter in Java.

---

## 7. Pitfall #1 — The N+1 Query Problem

### What happened

After running the join query with `show_sql` enabled, the console showed **4 SQL queries**:
- **1** = the expected initial join query.
- **3** = extra `SELECT`s on the **course** table that the instructor **did not intentionally write**.

The instructor stressed he **did not do this on purpose** — it came as a surprise, which makes it a great teaching moment.

### Why it happens

1. `Enrollment` has a `@ManyToOne` to `Course`.
2. **`@ManyToOne` is `EAGER` by default** — whenever an `Enrollment` is loaded, JPA automatically loads its `Course`.
3. But the JPQL query does **not** fetch `Course` in the same SQL (no `JOIN FETCH`). So Hibernate issues **one additional SELECT per distinct course** to satisfy the eager association.

```
1 initial query  (students JOIN enrollments)   → returns N rows
+ N extra queries (one per course to load)     → "N+1"
= N + 1 queries
```

### Why it matters

In the demo there are only 2–3 courses, so performance is unnoticeable. But:

> If the first query returned **a million** rows, you could trigger **a million additional queries**. This is a serious production performance problem.

### Possible solutions (depends on the app)

| Option | Idea |
|---|---|
| **Remove the unnecessary bidirectional/eager relationship** | Simplest if you don't need it |
| **Make the association `LAZY`** | Don't load `Course` unless accessed |
| **Use `JOIN FETCH` in the query** | Load the course in the same SQL statement (to be covered in a separate lesson) |

### Instructor's key advice

> **Always verify the generated queries.** Even an experienced JPA developer can't always predict exactly which SQL will be generated.
> - **At least once**, when you finish an implementation: enable `show_sql` and check that the queries are exactly what you expect.
> - **Or use a profiler.**
> - He recommends this to his teams and students alike — and admits he doesn't use JPA daily, so he double-checks himself.

*(There are other videos on the channel dedicated to N+1.)*

---

## 8. Pitfall #2 — `StackOverflowError` from `toString()`

### What happened

While rewriting the join (removing the `INNER` keyword), the app suddenly crashed. The cause was **not the join** — it was the generated `toString()` methods.

The instructor had generated `toString()` (IDE-generated "lazy" version) **including the relationship fields**:

```java
// ❌ DANGEROUS on bidirectional relationships
@Override
public String toString() {
    return "Student{id=" + id + ", name=" + name + ", enrollments=" + enrollments + "}";
}

// Enrollment.toString() includes "student=" + student ...
```

### Why it overflows

```
Student.toString()
  → Enrollment.toString()   (via enrollments)
     → Student.toString()   (via enrollment.student)
        → Enrollment.toString() ...
           → ... infinite recursion → StackOverflowError
```

The call stack fills with infinite mutual calls.

### Fix

**Remove relationship fields from `toString()`** — only print simple/basic attributes.

```java
// ✅ SAFE
@Override
public String toString() {
    return "Student{id=" + id + ", name='" + name + "'}";
}

@Override
public String toString() {
    return "Enrollment{id=" + id + "}";   // do NOT print student/course here
}
```

### Related advice

- This is also why the instructor recommends **being careful with Lombok on entities**: avoid `@Data` and `@ToString` (generated for *all* fields including relationships). **Define `toString()` yourself.**
- **Be careful with bidirectional relationships in general** — they add complexity you may not need.

> **Engineering principle (stated by the instructor):**
> - Keep only the **simplicity you need**.
> - **Never add things you don't need.**
> - **Never add things you don't understand** just because you found them on Stack Overflow / ChatGPT / elsewhere.
> - Think it through, find the **simplest implementation**, and **understand what you are doing**.

---

## 9. Four Equivalent Ways to Write an Inner Join

All of the following produce the **same result** (students with enrollments, plus the enrollment):

```java
// 1) Explicit INNER JOIN through the relationship
"""
SELECT s, e
FROM Student s
INNER JOIN s.enrollments e
"""

// 2) JOIN (INNER is OPTIONAL — plain JOIN is an inner join by default)
"""
SELECT s, e
FROM Student s
JOIN s.enrollments e
"""

// 3) Theta-style (implicit) join with a WHERE on IDs — no JOIN keyword
"""
SELECT s, e
FROM Student s, Enrollment e
WHERE s.id = e.student.id
"""

// 4) Same, comparing entities directly (without .id)
"""
SELECT s, e
FROM Student s, Enrollment e
WHERE e.student = s
"""
```

### Notes

- **`INNER` is optional.** You may write it for readability or because you'll encounter it in existing code. Usually a simple `JOIN` is enough.
- Approach 3 vs 4: the instructor **prefers referring to the IDs** (`s.id = e.student.id`) because it's clearer that it maps to primary/foreign keys, but comparing entities directly (`e.student = s`) also works.
- For approach 3/4, the **generated SQL has no `JOIN` keyword** (it's a cross join with a `WHERE`), but the **result is the same**.

### SQL knowledge is a prerequisite

> **Strong statement from the instructor:** The claim that *"using Hibernate/JPA/an ORM means you don't need SQL"* is **a lie**.
> - You must know SQL **very well** to use an ORM effectively.
> - Even when you end up writing JPQL, you must always know **what happens behind the scenes** and be able to **interpret the generated queries**.
> - That's why he doesn't re-explain SQL concepts (inner join, left join intersection logic, etc.) — it's an assumed prerequisite for the playlist.

---

## 10. LEFT JOIN and RIGHT JOIN

JPQL supports `LEFT JOIN` (and `RIGHT JOIN`) just like SQL.

### LEFT JOIN demo

To prove the difference, the instructor **added a new student ("Josh") with no enrollments**.

```java
String jpql = """
        SELECT s, e
        FROM Student s
        LEFT JOIN s.enrollments e
        """;
```

| Join type | Result for Josh (no enrollment) |
|---|---|
| `INNER JOIN` / `JOIN` | **Josh is NOT returned** (only the intersection: students *with* enrollments) |
| `LEFT JOIN` | **Josh IS returned**, with `null` as the enrollment (`row[1] == null`) |

> **Watch out:** With `LEFT JOIN`, `row[1]` (the enrollment) can be **`null`**. Handle that when reading the result.

The generated SQL shows `left join` in the native query — it maps exactly like native SQL (intersection of sets for inner join vs. all-from-left for left join).

### RIGHT JOIN

```java
String jpql = """
        SELECT s, e
        FROM Student s
        RIGHT JOIN s.enrollments e
        """;
```

- **Syntactically supported.**
- **Instructor's take:** He rarely/never uses `RIGHT JOIN` since you can **swap the sides** and use `LEFT JOIN` instead. (He admits he's not a SQL expert and there may be niche cases where right joins can't be replaced, but he's never needed one.)
- In *this* data model a `RIGHT JOIN` isn't very meaningful: **you can have students without enrollments, but not enrollments without students**, so it returns the same rows as the inner join. It was shown only to prove the syntax works.

---

## 11. Projections: From `Object[]` to DTOs (Records)

### The problem with `Object[]`

- Ugly, error-prone (positional indexes, casting).
- Not self-documenting.

### The solution: a **DTO** that represents the *shape of the response*

Define an object whose structure matches what you select, then **construct it directly inside the JPQL** using the **constructor expression** (`SELECT NEW ...`).

### Step 1 — Create the DTO as a Java `record`

```java
package com.example.dto;

// Immutable DTO representing the projection
public record EnrolledStudent(Student student, Enrollment enrollment) { }
```

### Step 2 — Use `SELECT NEW <fully.qualified.ClassName>(...)`

```java
String jpql = """
        SELECT NEW com.example.dto.EnrolledStudent(s, e)
        FROM Student s
        JOIN s.enrollments e
        """;

TypedQuery<EnrolledStudent> query = em.createQuery(jpql, EnrolledStudent.class);

query.getResultList().forEach(es -> {
    System.out.println(es.student());      // records: NO "get" prefix
    System.out.println(es.enrollment());
});
```

### Key points

- **Fully qualified class name** is required in `SELECT NEW`.
- The **constructor argument order/types** must match the selected expressions.
- The `TypedQuery` type is now the **DTO**, not `Object[]`.
- **Records' accessors have no `get` prefix** — `student()`, `enrollment()` — a deliberate departure from the classic JavaBean naming convention.
- The IDE (IntelliJ) may show a **red error** saying it can't see the constructor — this is **just an IDE inspection issue**; the code compiles and runs correctly. ("Don't mind the blood you see in there.")

### Records vs. classes for DTOs

| Option | Notes |
|---|---|
| **`record`** (Java 16+) | **Preferred.** Immutable by default, concise, accessors generated. |
| Immutable class | What the instructor used before records existed; still used if the Java version lacks records. |
| Mutable class | Possible, but **immutability is recommended** as a best practice. |

### Naming your projections (a design heuristic)

> **Business-meaning test:** In a real application, *every projection has a meaningful name* because the selected data means something in the business domain. In tutorials, names like `EnrolledStudent` are arbitrary only because the example is theoretical.
> **If you can't name your projection, you have a problem** — it likely means you're not sure what the query is for. Use this as a check on whether you're writing the query "the right way" from a business perspective.

### Native queries and DTO projection (preview)

- The `SELECT NEW ...` constructor-expression syntax is **JPQL-only** — it works because JPQL refers to **objects/entities**, while native SQL refers to **tables/relationships**.
- Native queries do support **result mapping**, but **not in this same way**. This will be covered in the next lesson.

### Why do we need a return type if we're only *reading* data?

*(Student question — see also [Q&A](#13-qa--key-clarifications))*

We don't *create* anything in the DB with a select, but the application needs to know **what shape to map the data into**. If you don't specify a type, you'd just get raw `Object` (the parent of all classes) — and then you'd need to **cast and extract details manually**, which is harder and error-prone. Specifying the type (entity, DTO, `Object[]`) tells JPA how to map the rows.

---

## 12. Subqueries (Inner Queries)

JPQL supports **nested queries** (a query inside a query), just like native SQL. They can be nested multiple times; whether to do so depends on the business logic.

**Two common places for subqueries:**
1. In the **`WHERE`** clause (or other clauses such as `HAVING` — covered later).
2. In the **projection** (`SELECT` clause).

### 12.1 Subquery in the `WHERE` clause

**Goal:** Select only students with more than *N* enrollments.

```java
String jpql = """
        SELECT s
        FROM Student s
        WHERE (
            SELECT COUNT(e)
            FROM Enrollment e
            WHERE e.student.id = s.id
        ) > 2
        """;

TypedQuery<Student> query = em.createQuery(jpql, Student.class);
List<Student> students = query.getResultList();
```

Key points:

- The subquery must produce a value that makes the overall condition a **boolean** — hence the comparison (`> 2`).
- `COUNT` returns a **`Long`**.
- Because we're selecting only `s`, the `TypedQuery` type is **`Student`**.
- The **generated SQL contains the subquery inside the `WHERE` clause** — verified in the console.

**Verifying with data:**
- With `> 2`: **no students** returned (no one has more than 2 enrollments).
- With `> 1`: **only Alice** is returned (she's the only student with more than one enrollment).
- The instructor also copied the generated native SQL and ran it directly against the DB to confirm the result.

> **Note from the instructor:** This particular query *could be written more simply* (e.g., with `GROUP BY` / `HAVING`, to be covered later). The point of the example is to **show the subquery syntax**, not the best way to write that specific query.

### 12.2 Subquery in the projection (`SELECT` clause)

**Goal:** For each student, return the student **and** their number of enrollments.

```java
String jpql = """
        SELECT s,
               (SELECT COUNT(e)
                FROM Enrollment e
                WHERE e.student = s)
        FROM Student s
        """;
```

- Each row now contains a **student** and a **`Long` count**.
- Results: Alice has **2**, Josh has **0**, the other two have **1** each.

### 12.3 Combining a subquery projection with a DTO

Because we're selecting a `Student` + a `Long`, we again prefer a DTO over `Object[]`:

```java
// DTO
public record CountedEnrollmentStudent(Student student, Long count) { }
```

```java
String jpql = """
        SELECT NEW com.example.dto.CountedEnrollmentStudent(
            s,
            (SELECT COUNT(e) FROM Enrollment e WHERE e.student = s)
        )
        FROM Student s
        """;

TypedQuery<CountedEnrollmentStudent> query =
        em.createQuery(jpql, CountedEnrollmentStudent.class);

query.getResultList().forEach(r ->
        System.out.println(r.student() + " -> " + r.count()));
```

> **Caveats stated by the instructor:**
> - These are **dummy queries** — the aim is to prove the syntax is available. A simple `COUNT` with `GROUP BY` could do the same job.
> - In real applications, JPQL queries are often **large and complex**; if you know which syntaxes are supported, you simply compose them for your case.
> - The instructor also had to fix a variable name (`s` is the student alias) and fix a mismatched type/parenthesis while live coding — double-check that the **select type, DTO constructor, and `TypedQuery` type all line up**.

---

## 13. Q&A & Key Clarifications

### Q1. Does it matter in industry which university you come from, or only skills?
**A:** Honestly, the instructor doesn't think the university matters much. People with a technical bachelor's degree have the advantage of 3–5 years of structured exposure to foundations, but **that doesn't mean you can't be a programmer without it**. If you want it enough and **invest the time to learn**, you can do it.

### Q2. Doesn't the Student–Enrollment–Course design mean I should use `@ManyToMany`?
**A:** It depends. If the join table has **extra data** → make it an **entity** (this case). If it only links two IDs → **join table / `@ManyToMany`**. (See [Section 2](#2-why-not-manytomany-entity-vs-join-table).)

### Q3. How does DTO projection work with **native SQL** queries?
**A:** Not with the same `SELECT NEW ...` syntax. JPQL operates on **objects/entities/relationships**, whereas native queries operate on **tables**. There are **result-mapping** ways for native queries, to be shown in the next lesson.
Additional teaser: **avoid native queries as much as possible.** When you truly need a **DB-specific function** (e.g., only in PostgreSQL or Oracle — JPQL only provides standard ones like `AVG`, `COUNT`, `MIN`, `MAX`, `SUM`), native may be necessary, but there are ways to stay **decoupled and object-oriented** even then (e.g., **database views** — to be shown).

### Q4. Why do we need a return type when we're not creating anything with a query?
**A:** Selecting doesn't create data, but your app must know **how to represent** the retrieved data. Without a specified type, it falls back to `Object`, which makes casting and accessing details harder. Declaring the type tells JPA **what shape** the results should take. (See [Section 11](#11-projections-from-object-to-dtos-records).)

### Q5. (Implicit) Why is `Object[]` bad?
**A:** Positional, untyped, needs casting, hard to read and maintain. Prefer a **DTO (record)**.

---

## 14. Lecture Summary & Key Takeaways

### Joins
- [ ] JPQL joins go **through entity relationship fields** (`JOIN s.enrollments e`), not table/column names.
- [ ] `INNER JOIN` ≡ `JOIN` (**`INNER` is optional**); returns only the **intersection**.
- [ ] `LEFT JOIN` returns **all left-side entities**, even without matches (right side is `null`).
- [ ] `RIGHT JOIN` is supported but rarely needed — swap sides and use `LEFT JOIN`.
- [ ] The same inner join can be written **4 ways** (INNER JOIN, JOIN, `WHERE s.id = e.student.id`, `WHERE e.student = s`).
- [ ] **Join table vs entity:** extra columns on the link table → make it an **entity**.

### Execution & Query API
- [ ] Use `TypedQuery<T>` with the proper type; selecting multiple values yields `Object[]` (or better, a DTO).
- [ ] `getResultList()` = 0..N; `getSingleResult()` **throws if no result** → use `try/catch`.
- [ ] **Avoid `getResultStream()` + `.filter()`** — filter in the query, not in Java.
- [ ] Use **text blocks** (`"""`) for readable JPQL.

### Projections & DTOs
- [ ] Prefer **DTOs** over `Object[]`; use **`SELECT NEW fully.qualified.Dto(...)`**.
- [ ] Prefer **`record`** (immutable); record accessors have **no `get` prefix**.
- [ ] If you can't give a projection a **meaningful business name**, rethink the query.
- [ ] Constructor-expression DTO syntax is **JPQL-only** (native queries use result mapping — next lesson).
- [ ] An IntelliJ red underline on `SELECT NEW` can be a **false positive**.

### Subqueries
- [ ] Subqueries are supported in **`WHERE`** (must resolve to a boolean condition) and in the **projection**.
- [ ] `COUNT` returns **`Long`**.
- [ ] Subqueries can be nested; verify the **generated SQL**.

### Pitfalls & Best Practices
- [ ] **N+1 problem:** `@ManyToOne` is **EAGER by default**; without `JOIN FETCH`, each eager association can cause extra queries. Fix by removing the unneeded relationship, using `LAZY`, or `JOIN FETCH`.
- [ ] **Always enable `show_sql` (or use a profiler) and verify generated queries** at least once.
- [ ] **`toString()` on bidirectional entities → `StackOverflowError`.** Never include relationship fields; avoid Lombok `@Data`/`@ToString` on entities.
- [ ] **Be careful with bidirectional relationships** — only add what you need and understand.
- [ ] **You must know SQL** to use JPA/Hibernate well — an ORM does not replace SQL knowledge.
- [ ] **Avoid native queries** when possible (details next lesson).

### Coming Up
- `GROUP BY`, `HAVING`, `ORDER BY` in JPQL
- Native queries (and result mapping, views, DB-specific functions)
- Fetching strategies / `JOIN FETCH` in depth
- Example code & SQL scripts will be published on the instructor's GitHub so you can populate your own DB and experiment (try your own entities and relationships!)
