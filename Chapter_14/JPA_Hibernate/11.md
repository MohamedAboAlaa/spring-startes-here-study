# Lecture 11 — JPQL: `GROUP BY`, `HAVING`, `ORDER BY` & Named Queries

> **Position in the series:** This is the **last JPQL lesson**. The next lesson moves on to **native queries**.
> **Topics covered:** (1) Why an aggregate query without `GROUP BY` "works" on MySQL, (2) `GROUP BY`, (3) `HAVING`, (4) `ORDER BY`, (5) Named queries (`@NamedQuery` / `@NamedQueries`), (6) Q&A on JDBC Template / Spring Data JDBC vs Spring Data JPA, and entities vs DTOs, (7) Recap of the whole JPQL block.

---

## 0. Context & Running Example

The lecture reuses the **same domain model from the previous lesson** (no new entity or configuration work):

| Entity | Role |
|---|---|
| `Student` | A student (has a `name`, etc.) |
| `Course` | A course |
| `Enrollment` | Links a student and a course. **Not a pure join table** — it carries its own data in addition to the relationship |

Relationships: two `@OneToMany` relationships (`Student` → `Enrollment`, `Course` → `Enrollment`).

`show_sql` is turned **on** so that the **native SQL generated behind the scenes** is visible in the console next to every JPQL query.

> **Prerequisite:** Previous lessons (entities, configuration, `EntityManager`, basic JPQL, joins, aggregate functions, inner queries, DTO projections). If you jump in here, review them first.

---

## 1. The "Mystery": An Aggregate Function Without `GROUP BY`

### 1.1 The starting query (from the previous lesson)

A DTO projection that selects a student together with `COUNT(...)`:

```java
// DTO used as a projection (constructor expression)
public class StudentCount {
    private final Student student;   // later changed to String name
    private final Long count;

    public StudentCount(Student student, Long count) {
        this.student = student;
        this.count = count;
    }
    // getters / toString
}
```

```java
// JPQL with an aggregate function but NO group by
TypedQuery<StudentCount> query = entityManager.createQuery(
    "SELECT new com.example.dto.StudentCount(s, COUNT(s)) FROM Student s",
    StudentCount.class
);
query.getResultList().forEach(System.out::println);
```

Generated SQL (conceptually): `select s.id, s.name, ..., count(s.id) from student s` — **no `GROUP BY`**.

### 1.2 What happened

- The query **ran without error** on **MySQL** and returned **one row**: *the first student* plus the **count of all rows (4)**.
- A viewer asked *"how is that even working?"* — the instructor realised he had **forgotten to cover `GROUP BY`/`ORDER BY`/`HAVING`**, hence this extra lesson.

### 1.3 Why it works — and why you must not rely on it

- **MySQL tolerates** mixing a non-aggregated column with an aggregate function without `GROUP BY` (it picks an arbitrary/first row's value for the non-aggregated column).
- **Oracle** (and standard SQL) **rejects** the same query.
- The instructor does not care about *how exactly* MySQL interprets it, because **you will rarely/never see this in real applications**.

> **Key lesson — know your database.** The myth *"I use Hibernate, so I don't need to know SQL"* is **false**. You must know SQL **and how your specific database behaves** — the same query can behave differently on MySQL vs Oracle.

> **Rule of thumb:** When you use an aggregate function (`COUNT`, `AVG`, `SUM`, `MIN`, `MAX`) next to non-aggregated attributes, **always use `GROUP BY`** on those non-aggregated attributes.

---

## 2. `GROUP BY` in JPQL

### 2.1 Core idea

- `GROUP BY` groups rows by the given attribute(s); the **aggregate function is then applied per group**.
- You group by **whatever is selected outside the aggregate function**.
- If you already know `GROUP BY` from native SQL, **you already know it in JPQL** — the syntax is the same. The only difference is that you think in **objects/attributes** (`s.name`) rather than tables/columns.

### 2.2 Step 1 — group by the entity itself

```java
"SELECT new com.example.dto.StudentCount(s, COUNT(s)) " +
"FROM Student s " +
"GROUP BY s"
```

Result: **4 rows** (one per student), each with count `1`. Technically correct but **pointless**: grouping by a unique entity means each group has exactly one element.

### 2.3 Step 2 — group by an attribute (`name`)

Grouping becomes meaningful when **multiple rows share the same value**. Change the DTO so that it matches the new projection (a `String` instead of a `Student`):

```java
public class StudentCount {
    private final String name;    // projection now returns the name
    private final Long count;

    public StudentCount(String name, Long count) {
        this.name = name;
        this.count = count;
    }
    // getters / toString
}
```

```java
TypedQuery<StudentCount> query = entityManager.createQuery(
    "SELECT new com.example.dto.StudentCount(s.name, COUNT(s.name)) " +
    "FROM Student s " +
    "GROUP BY s.name",
    StudentCount.class
);
```

> **Important:** When the projection changes, the **DTO constructor must change too** — the constructor expression must match the selected types/order.

With the original data → `Alice 1`, `Bob 1`, `Charlie 1`, `Josh 1`.

### 2.4 Proving it with duplicate data

Insert two more students: another **Alice** and another **Josh**. Re-run the data-insert code first so the rows are persisted, then re-run the query:

| name | count |
|---|---|
| Alice | **2** |
| Bob | 1 |
| Charlie | 1 |
| Josh | **2** |

You get **names (groups)**, **not all students**; the aggregate is applied to **each group**.

### 2.5 Further possibilities

- You can apply **any aggregate function** (`COUNT`, `AVG`, `SUM`, `MIN`, `MAX`) per group.
- You can **group by multiple attributes** (e.g. `GROUP BY s.name, s.age`) — any combination; the aggregate is applied to each resulting group.

---

## 3. `HAVING` in JPQL

### 3.1 Purpose

`HAVING` **restricts groups based on a condition**. It always accompanies `GROUP BY`.

### 3.2 Example — keep only groups whose name ends with `e`

```java
TypedQuery<StudentCount> query = entityManager.createQuery(
    "SELECT new com.example.dto.StudentCount(s.name, COUNT(s.name)) " +
    "FROM Student s " +
    "GROUP BY s.name " +
    "HAVING s.name LIKE '%e'",
    StudentCount.class
);
```

Result: only the groups **Alice** and **Charlie** (the only names ending in `e`).

### 3.3 `WHERE` vs `HAVING`

| | `WHERE` | `HAVING` |
|---|---|---|
| **When applied** | **Before** grouping (filters raw rows) | **After** grouping (filters groups) |
| **Requires `GROUP BY`?** | No | Yes (used together with it) |
| **Typical purpose** | Exclude rows from being grouped | Exclude groups from the result |

> **Rule of thumb:** If you want to exclude something **after** the grouping has been formed, use `HAVING`. A `WHERE` clause would be evaluated **first**, with priority, **before** the grouping — which is *not* what you want in this case.

---

## 4. `ORDER BY` in JPQL

```java
"SELECT new com.example.dto.StudentCount(s.name, COUNT(s.name)) " +
"FROM Student s " +
"GROUP BY s.name " +
"HAVING s.name LIKE '%e' " +
"ORDER BY s.name"          // ascending by default
```

- **Default order is ascending** (`ASC`) → Alice, then Charlie.
- `ASC` can be written explicitly (it exists in JPQL, but is **optional** because it is the default).
- Use **`DESC`** for descending order:

```java
"... ORDER BY s.name DESC"   // Charlie, then Alice
```

### 4.1 `GROUP BY` / `HAVING` / `ORDER BY` — JPQL vs native SQL

| Aspect | Native SQL | JPQL |
|---|---|---|
| Syntax of `GROUP BY` / `HAVING` / `ORDER BY` / `ASC` / `DESC` | Same | **Practically identical** |
| What you reference | Tables & columns | **Entities & attributes (objects)** |
| Mental model | Rows in tables | Objects in the persistence context |

> JPQL still operates on **objects**, so conceptually it differs — but *how you use these three clauses* is essentially the same as in native SQL. That is why knowing native SQL is a **prerequisite**.

---

## 5. ⚠️ Best Practice: Always Review the Generated SQL

> **Whenever you finish an implementation or a fix with any JPA implementation / ORM, review the native queries it generated, understand them, and make sure you agree with them.**
> This avoids unneeded `UPDATE`s, extra (N+1-style) `SELECT`s, and other things that can harm the data your application manages.
> **Don't be lazy here.** (The instructor calls himself one of the laziest developers — "but I know when to be lazy, and this is not the place.")

---

## 6. Named Queries

### 6.1 What is a named query?

- A **query with a name**, defined **once** and executed anywhere by **referring to its name**.
- Works like a **reusable template**; avoids repeating the same query string throughout the application.
- A named query can be **JPQL or native** (native ones are covered in the next lesson).

> **Don't confuse:** **Named queries ≠ native queries.**
> *Named* = the query has a name (can be JPQL **or** native). *Native* = raw SQL.

### 6.2 Where do you define them?

- With the **`@NamedQuery` annotation**, placed **on an entity class** (above the class declaration).
- **Only entities** — **not** services or arbitrary classes.
- Typical use case: **repetitive queries** that you don't want to rewrite everywhere.

### 6.3 Defining a single named query

```java
@Entity
@NamedQuery(
    name  = "get_all_enrolled_students",
    query = "SELECT s FROM Student s JOIN s.enrollments e WHERE s.id = e.student.id"
)
public class Student {
    // ... fields, relationships
}
```

> The instructor's example is the *"get all enrolled students"* query from the previous lesson (inner join between student and enrollment). The query content itself is not the focus here — only the **syntax** of named queries.

### 6.4 Defining multiple named queries — `@NamedQueries`

Historically, **repeatable annotations** were not allowed in Java (they were introduced in a later Java version — the instructor doesn't remember exactly which). To support several named queries, a **container annotation** with an **array** was used:

```java
@Entity
@NamedQueries({
    @NamedQuery(
        name  = "get_all_enrolled_students",
        query = "SELECT s FROM Student s JOIN s.enrollments e WHERE s.id = e.student.id"
    ),
    @NamedQuery(
        name  = "get_all_students",
        query = "SELECT s FROM Student s"
    )
    // ... as many as needed, separated by commas
})
public class Student { }
```

- `@NamedQueries.value` is an **array of `@NamedQuery`** — separate them with commas.
- In real apps, if you use named queries you will **often need more than one**.
- You can have different "templates" (e.g. *get all*, *get only names*, *get all starting with a given letter*, …) and select the right one **by name**.

### 6.5 Rules & facts

> **The name must be unique across the entire application (persistence unit).** The name is the **unique identifier** of the named query. Two named queries with the same name — even on different entities — are not allowed.

| Question | Answer |
|---|---|
| Is a named query limited to one entity? | **No.** It can select/join multiple entities. |
| Can I put it on *any* entity regardless of what it selects? | **Technically yes — it still works** (e.g. a student query on `Course`), but it is unnatural. |
| Can I put it on a non-entity class (e.g. a service)? | **No.** Must be on an **entity**. |
| Where *should* I put it? | On the entity that **best fits the query's purpose** (maintainability, not functionality). |

> **Recommendation:** Place a named query where you would **expect to find it later**. E.g., *"get all enrolled students"* returns students, so it belongs on `Student`, not `Enrollment` — even though both would work.

### 6.6 Naming = revealing the purpose of the projection

> **Rule of thumb:** The **name of a named query (or a DTO) should come from its projection / purpose.** Ask: *"Why am I selecting this? What is the purpose?"*
> **If you cannot find a good name for a DTO or named query, think twice — your purpose may be unclear.** In a real app you should always know why you select something.
> (In tutorials it is hard to name DTOs because examples have no real purpose; real apps do.)

### 6.7 Executing a named query

```java
// Typed version (RECOMMENDED)
TypedQuery<Student> query = entityManager.createNamedQuery(
    "get_all_enrolled_students",
    Student.class
);
List<Student> students = query.getResultList();
students.forEach(System.out::println);
```

**Two overloads of `createNamedQuery`:**

| Overload | Returns | Notes |
|---|---|---|
| `createNamedQuery(String name)` | `Query` (untyped) | You must **cast** results manually, like with untyped `createQuery` |
| `createNamedQuery(String name, Class<T> type)` | `TypedQuery<T>` | **Recommended** — maps directly to the desired type |

> **Best practice:** **Always use typed queries.** Legacy code using untyped queries should be **migrated** to typed ones for maintainability.

- With a named query you **no longer write the query string** at the call site — only its **name**.
- **Parameters are supported**, exactly like in regular JPQL queries: use the **`:paramName`** syntax in the query and bind with `setParameter(...)` on the query instance.

```java
@NamedQuery(
    name  = "get_students_by_name",
    query = "SELECT s FROM Student s WHERE s.name = :name"
)
```

```java
List<Student> result = entityManager
    .createNamedQuery("get_students_by_name", Student.class)
    .setParameter("name", "Alice")
    .getResultList();
```

### 6.8 Result of the demo

Running the named query *get all enrolled students* returned **Alice, Bob and Charlie** — the students that have an enrollment.
**Students with no enrollment are excluded because the query uses an `INNER JOIN`.** To include all students regardless of enrollments, you would need a **`LEFT JOIN`** (covered in the previous lesson, not repeated here).

> Previous experiments in the lesson were **commented out, not deleted**, so they remain available in the GitHub repo.

---

## 7. Q&A & Key Clarifications

### Q1. "Can I write JPQL with `JdbcTemplate` or Spring Data JDBC?"

**No.** Neither uses an ORM.

| Technology | What it is | ORM? | Query language |
|---|---|---|---|
| **`JdbcTemplate`** | Spring abstraction that **simplifies low-level JDBC** (`PreparedStatement`, `Statement`, `ResultSet`, … from `java.sql`) | ❌ No | **Native SQL only** |
| **Spring Data JDBC** | Higher-level abstraction within Spring Data over JDBC | ❌ No | **Native SQL only** |
| **Spring Data JPA** | Spring Data module built **on top of a JPA implementation** (Hibernate by default; another implementation is possible but rare) | ✅ Yes | **JPQL** (and native when needed) |

> If you want JPQL with Spring Data → choose **Spring Data JPA**.
> With `JdbcTemplate`/Spring Data JDBC it is **normal** to write native queries — it is a **different philosophy** from what this playlist teaches. **Don't mix the philosophies**, or you'll end up with wrong approaches.

### Q2. "In Spring Data JDBC we can still map a table to an entity and implement CRUD repositories, right?"

**Misconception to correct.** Even in JDBC-style frameworks you are **not mapping a table to an *entity*** — you are mapping to a **DTO**.

**First-principles distinction:**

> **An entity is not just "a class mapping a table".** Entities are **objects whose instances are managed in a persistence context by a framework** (the `EntityManager`). A DTO is just an object into which data is mapped to **store or transfer** it — **no one manages it**.

| | **Entity (JPA)** | **DTO / plain mapped class (Spring Data JDBC)** |
|---|---|---|
| Managed by a context? | ✅ Yes — by the `EntityManager` / persistence context | ❌ No |
| Uses `@Entity` and JPA annotations? | Yes | No |
| Relationships (`@OneToMany`, `@ManyToMany`, `@OneToOne`, …) | ✅ Supported | ❌ **Do not exist** — they are not entities, so they don't "relate" |
| What the framework does | Manages instances, tracks changes (context) | Merely **maps a projection to an object instance** |

> **Learn to think in the ORM way when using a JPA implementation.** If you think of entities as "classes mapping tables", you are **not yet thinking in a correct ORM way**.

### Q3. "Is a named query limited to one entity?"

**No.** It may select/join several entities. It can technically live on *any* entity, but should live on the one that fits best logically (see §6.5).

### Q4. "Can you put a named query on any class?"

**No — only on entities.** Not on service classes, etc.

### Q5. "Can you make a video about AOP?"

Off-topic housekeeping: the instructor says there is an existing video on **aspect-oriented programming** on the channel — search the channel or leave a comment.

---

## 8. Recap of the Whole JPQL Block (Lessons ~8–11)

| Lesson topic | Key point |
|---|---|
| Simplest JPQL queries | Querying **entities/attributes**, not tables |
| **JPQL vs native** | JPQL applies to **objects / the persistence context**; results are **added to the context managed by the `EntityManager`** |
| Complex JPQL | **Joins** (inner, left, …), **aggregate functions**, **inner queries (sub-queries)** |
| **No `UNION`** | The **`UNION` operator does not exist in JPQL** — you cannot union two JPQL queries |
| **This lesson** | `GROUP BY`, `HAVING`, `ORDER BY` and **named queries** (`@NamedQuery`) |

JPQL covers **~99% of cases**. Next lesson: **native queries** — *how* and *when* to use them, and how to use them properly.

---

## 9. Preview: Why Native Queries Should Be the Exception

> **When you use Hibernate / any JPA implementation, your first choice is always JPQL.** Think **three times** before reaching for a native query. Native queries are for **corner cases**, not the majority.
> Native queries are **very often abused** by developers who **don't understand JPQL** and are *afraid* of it ("why is `Student s` an object and not a table?").
> **"I use native queries because I don't know JPQL" is the wrong approach.** If you don't know JPQL — **learn it**.

---

## Lecture Summary & Key Takeaways

- [ ] **Aggregate + non-aggregated columns ⇒ use `GROUP BY`.** MySQL may tolerate the omission (returning an arbitrary first row + total count); **Oracle/standard SQL does not**. Know your specific database.
- [ ] **"Using Hibernate" ≠ "no SQL knowledge needed."** You need SQL *and* DB-specific behaviour.
- [ ] **`GROUP BY` in JPQL** works like in SQL, but on **entity attributes** (`GROUP BY s.name`); multiple attributes allowed.
- [ ] **Grouping by a unique entity** yields groups of size 1 — pointless; group by a **shared attribute**.
- [ ] When the **projection** changes, **update the DTO constructor** to match.
- [ ] **`HAVING`** filters **groups after grouping**; **`WHERE`** filters **rows before grouping**.
- [ ] **`ORDER BY`**: ascending is the default; `ASC` is optional; use **`DESC`** for descending.
- [ ] `GROUP BY` / `HAVING` / `ORDER BY` usage is practically **identical to native SQL** (knowing SQL is a prerequisite).
- [ ] **Always review the SQL generated** by your ORM after every implementation/fix — don't be lazy here.
- [ ] **Named query** = a reusable query with a **unique, application-wide name**; can be JPQL or native; **≠ native query**.
- [ ] Define with **`@NamedQuery`** on an **entity** (only entities); multiple → **`@NamedQueries({ ... })`** (array, comma-separated).
- [ ] Place a named query on the **entity that best fits its purpose** (maintainability), even though it technically works on any entity.
- [ ] A named query can involve **multiple entities** and supports **`:param` parameters** with `setParameter`.
- [ ] **Name = purpose of the projection.** Can't name a DTO/named query? Your purpose is unclear — rethink.
- [ ] Execute with **`entityManager.createNamedQuery(name, Type.class)`** → **typed query (recommended)**; the untyped version requires casting. Migrate legacy untyped queries.
- [ ] **`INNER JOIN`** excludes students with no enrollments; use **`LEFT JOIN`** to include them.
- [ ] **JPQL is not available** with `JdbcTemplate` or Spring Data JDBC (no ORM) — use **Spring Data JPA** for JPQL.
- [ ] **Entities ≠ DTOs:** entities are **managed in a persistence context** and support relationships; DTOs/plain mapped objects are **not managed** and have **no relationships**. Don't mix the philosophies.
- [ ] **`UNION` does not exist in JPQL.**
- [ ] **JPQL first, native queries only for corner cases** — never because you're afraid of JPQL. (Next lesson: native queries.)
