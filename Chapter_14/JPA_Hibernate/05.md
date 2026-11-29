# Lecture 5 — JPA / Hibernate Fundamentals: The One-to-One Relationship

> **Series context:** Lesson 5 of the JPA/Hibernate fundamentals series. This is the first lesson on **relationships between entities** (one-to-one → later one-to-many → many-to-many).
> **Prerequisites:** basic SQL and database knowledge, plus the earlier lessons (connecting to a DB, `EntityManager`, persistence context, `persist` / `merge` / `detach` / `refresh` / `remove`, ID generation strategies including the custom UUID generator).

---

## Table of Contents

1. [Core Mental Model: Entities, Not Tables](#1-core-mental-model-entities-not-tables)
2. [What Is a One-to-One Relationship?](#2-what-is-a-one-to-one-relationship)
3. [Project Setup (Recap)](#3-project-setup-recap)
4. [Defining the Entities](#4-defining-the-entities)
5. [Unidirectional vs. Bidirectional Relationships](#5-unidirectional-vs-bidirectional-relationships)
6. [Implementing the Unidirectional `@OneToOne`](#6-implementing-the-unidirectional-onetoone)
7. [Persisting the Entities (and Why Order Doesn't Matter)](#7-persisting-the-entities-and-why-order-doesnt-matter)
8. [`flush()` Explained](#8-flush-explained)
9. [Customizing the Foreign Key: `@JoinColumn`](#9-customizing-the-foreign-key-joincolumn)
10. [Why Direction Matters: Querying with JPQL](#10-why-direction-matters-querying-with-jpql)
11. [Bidirectional Relationship: Owner vs. Inverse Side](#11-bidirectional-relationship-owner-vs-inverse-side)
12. [Cascading](#12-cascading)
13. [Fetch Type: Eager vs. Lazy](#13-fetch-type-eager-vs-lazy)
14. [Other `@OneToOne` Attributes](#14-other-onetoone-attributes)
15. [DB Relationships ≠ Object Relationships](#15-db-relationships--object-relationships)
16. [`@SecondaryTable`: One Entity Across Multiple Tables](#16-secondarytable-one-entity-across-multiple-tables)
17. [Q&A & Key Clarifications](#17-qa--key-clarifications)
18. [Lecture Summary & Key Takeaways](#18-lecture-summary--key-takeaways)

---

## 1. Core Mental Model: Entities, Not Tables

> **Key point:** The instructor deliberately says *"relationships between **entities**"*, not tables. JPA/Hibernate is an **ORM (Object-Relational Mapping)** framework — the **object** is the key concept. You think in objects first; the database schema is the *result* of the mapping.

This distinction is repeated throughout the lesson because it explains several apparent "paradoxes" (see [section 15](#15-db-relationships--object-relationships)):

- Not every table is an entity.
- Not every DB-level relationship between tables is an object-level relationship between entities.
- One entity can be spread over several tables.

---

## 2. What Is a One-to-One Relationship?

A relationship where **an instance of entity A is linked to at most one instance of entity B, and vice versa.**

**Running example: `Person` ↔ `Passport`**

- A person has **one** passport.
- A passport belongs to **one** person.

> **Simplification:** In reality a person can have several passports (e.g., dual citizenship). For the demo, we assume exactly one.

---

## 3. Project Setup (Recap)

- Starting point: the previous example project, cleaned up. It is a **vanilla JPA project** (no Spring) that simply connects to a database via `persistence.xml` / `EntityManagerFactory`.
- Connecting to the DB was covered in Lesson 1 and is not repeated.
- Because there is **no Spring**, **managed classes must be listed explicitly** (see the gotcha in [section 7](#7-persisting-the-entities-and-why-order-doesnt-matter)).

---

## 4. Defining the Entities

Both entities follow the rules from earlier lessons:

- Annotated with `@Entity`.
- A mandatory identifier annotated with `@Id`.
- A (non-mandatory) generation strategy via `@GeneratedValue`.
- Getters/setters (and, later, a `toString()` for demo output).

```java
import jakarta.persistence.*;   // or javax.persistence.* on older versions

@Entity
public class Person {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // DB auto-increment
    private int id;

    private String name;

    // getters / setters / toString
}
```

```java
@Entity
public class Passport {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // DB auto-increment
    private int id;

    private String number;

    // getters / setters
}
```

> **Reminder:** `@Id` is **mandatory** for every entity — the IDE/JPA provider complains without it. `GenerationType.IDENTITY` delegates ID generation to the DBMS (self-incremented values). Custom generators (e.g., UUID) were covered previously.

---

## 5. Unidirectional vs. Bidirectional Relationships

JPA classifies relationships by **who knows about whom**:

| Aspect | **Unidirectional** | **Bidirectional** |
|---|---|---|
| Who holds a reference? | Only **one** entity references the other | **Both** entities reference each other |
| Example | `Person` has a `Passport` field; `Passport` has no idea who owns it | `Person` has a `Passport` **and** `Passport` has a `Person` |
| Complexity | Simpler | More complex (must keep both sides in sync) |
| Queries possible | Only **from the owning direction** | From **both directions** |
| Annotations | `@OneToOne` (+ optional `@JoinColumn`) on one side | `@OneToOne` on both; **`mappedBy`** on the inverse side |

Either direction can be the unidirectional one (Person→Passport *or* Passport→Person). The instructor starts with **Person → Passport**.

---

## 6. Implementing the Unidirectional `@OneToOne`

If you simply declare a field of an entity type with no annotation, the IDE (and Hibernate/the JPA provider) complains:

> A field of a non-basic type cannot be mapped to a single column. You must **explicitly tell the JPA provider what kind of relationship this is** (and, implicitly, which table it relates to).

You do that with one of the **relationship annotations**; for this lesson: **`@OneToOne`**.

```java
@Entity
public class Person {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String name;

    @OneToOne                 // <-- tells JPA: single-valued association to another entity
    private Passport passport;

    // getters / setters / toString
}
```

By default, JPA creates a **foreign key column in the `Person` table** pointing to the `Passport` primary key.

---

## 7. Persisting the Entities (and Why Order Doesn't Matter)

### 7.1 Persistence code

```java
EntityManager em = emf.createEntityManager();
em.getTransaction().begin();

Person person = new Person();
person.setName("John");            // no ID – it's auto-generated

Passport passport = new Passport();
passport.setNumber("ABC123");

// VERY IMPORTANT: link the instances in memory
person.setPassport(passport);

// Without cascading, you must persist BOTH
em.persist(person);
em.persist(passport);              // order is irrelevant (see below)

em.getTransaction().commit();      // <-- inserts actually happen here
```

### 7.2 Three rules to remember

1. **You must link the instances yourself** (`person.setPassport(passport)`) — JPA does not infer it.
2. **By default, `persist` is *not* applied to the related entity.** Persisting only `person` won't persist `passport` (no cascading by default).
3. **The order of `persist` calls is irrelevant.**

> **Why order doesn't matter (first-principles):**
> **`persist` is NOT an `INSERT`.** It just adds a *reference* to the entity into the **persistence context**. The real `INSERT` statements are executed when the context is **synchronized ("mirrored") with the database** — at **transaction commit**, or at an explicit **`flush()`**. By then JPA knows about the whole object graph and orders the SQL correctly.
>
> Common misconception: *"If I persist the person before the passport, the person row gets created without a passport."* — **False.** Nothing hits the DB at `persist` time.

### 7.3 Gotcha: managed classes must be registered (no Spring)

Running the first time throws an exception because the provider doesn't know the new classes. Without a framework like Spring (which scans the classpath via reflection), you must **list the managed classes yourself**:

```xml
<!-- persistence.xml -->
<persistence-unit name="demo">
    <class>com.example.entity.Person</class>
    <class>com.example.entity.Passport</class>
    <!-- ... properties (JDBC URL, hbm2ddl, show_sql, etc.) ... -->
</persistence-unit>
```

> *(In the lecture the classes were registered in the project's persistence configuration — same concept as in earlier lessons, whether done in XML or programmatically.)*

### 7.4 What the result looks like

- Hibernate generates the tables (schema generation was enabled — the `create`-type setting from earlier lessons; a harmless "table doesn't exist" message appears from the preceding drop attempt).
- It issues **inserts**, followed by an **update** (the instructor notes this is a characteristic of the way the relationship is persisted; he defers the explanation to later).
- Schema result:
  - `passport(id PK, number)`
  - `person(id PK, name, passport_id FK → passport.id)`
- Hibernate's **default foreign-key column name** follows its naming convention: `<fieldName>_<referencedPrimaryKeyColumn>` → **`passport_id`**.

---

## 8. `flush()` Explained

*(Triggered by a live-chat question: "What is the purpose of `flush` after `persist` or `merge`?")*

- Remember: the persistence context is synchronized to the DB **at the end of the transaction (commit)**.
- **`em.flush()`** tells the JPA provider: **"Don't wait for the commit — mirror the context to the database now."**
- The transaction **continues** afterwards; further changes will be synchronized again later (at the next flush/commit), based on the differences accumulated since.
- Use case: you want the SQL to actually be executed at a specific point (e.g., right after `persist`).

```java
em.persist(person);
em.flush();   // SQL is sent now; the transaction is still open and uncommitted
```

> **Rule of thumb:** `persist`/`merge` change the **context**; `flush` pushes context changes to the **DB**; `commit` flushes **and** ends the transaction.

---

## 9. Customizing the Foreign Key: `@JoinColumn`

To override the default FK column name (`passport_id`), use **`@JoinColumn`**:

```java
@OneToOne
@JoinColumn(name = "passport")      // FK column in PERSON table will be named "passport"
private Passport passport;
```

- After re-running, the `person` table's FK column is **`passport`** instead of `passport_id`.
- The name `@JoinColumn` makes sense: foreign keys are what you **join** on in SQL.
- **Don't confuse `@Column` with `@JoinColumn`:** `@JoinColumn` is specifically for **relationship** (FK) columns.
- Often you'll see people using `@JoinColumn` simply because they **don't want to rely on Hibernate's default naming convention**.

> **Rule:** The entity that has the **`@JoinColumn`** (i.e., where the **foreign key lives in the table**) is called the **owner of the relationship**.

---

## 10. Why Direction Matters: Querying with JPQL

A preview of **JPQL** (Java Persistence Query Language) — covered in depth in a later lesson. All persistence operations go through the **`EntityManager`** (the manager of the persistence context), including queries.

### 10.1 Query that works (from `Person` → `Passport` direction)

```java
TypedQuery<Person> q = em.createQuery(
        "SELECT p FROM Person p WHERE p.passport.number = :number",
        Person.class);
q.setParameter("number", "ABC123");

List<Person> result = q.getResultList();
System.out.println(result);        // works nicely with an overridden toString()
```

- `createQuery(...)` returns a **`TypedQuery<T>`** for the given entity type.
- JPQL is written against **entities and their attributes**, not tables/columns. The IDE autocompletes `p.passport.number` — a nice confirmation that the path is valid.
- This works **because `Person` has a reference to `Passport`**.

### 10.2 Query that does NOT work

```java
// "Give me the passport of the person named X" — INVALID in the unidirectional setup:
// SELECT p FROM Passport p WHERE p.person.name = :name   // Passport has no 'person' attribute!
```

> **Why:** `Passport` has no attribute pointing back to `Person`, so JPQL cannot navigate that way.

### 10.3 So, how do you choose the direction?

> **Rule of thumb:** **Choose the direction(s) based on the queries you need to write.**
> - Queries start from `Person` and navigate to `Passport` → put the relationship in `Person`.
> - Queries start from `Passport` and navigate to `Person` → the relationship must be in `Passport` (and `Passport` becomes the **owner**).
> - Need both → **bidirectional**.

---

## 11. Bidirectional Relationship: Owner vs. Inverse Side

To navigate in both directions, add the reverse reference in `Passport`:

```java
@Entity
public class Passport {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String number;

    // INVERSE side: no FK column here; points to the field name on the OWNER side
    @OneToOne(mappedBy = "passport")
    private Person person;

    // getters / setters
}
```

```java
@Entity
public class Person {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String name;

    // OWNING side: holds the FK column
    @OneToOne
    @JoinColumn(name = "passport")      // optional – only to customize the FK name
    private Passport passport;

    // getters / setters / toString
}
```

### 11.1 Owner vs. inverse side

| | **Owner side** | **Inverse (non-owning) side** |
|---|---|---|
| Table contains the FK? | **Yes** | No |
| Annotation | `@OneToOne` (+ optional `@JoinColumn`) | `@OneToOne(mappedBy = "...")` |
| `mappedBy` | Not used | **Required** — value = the **field name** on the owner side |
| Example here | `Person.passport` | `Passport.person` |

> **Rules:**
> - `@JoinColumn` always goes on the **owner** side (= where the FK lives in the table).
> - On the **opposite** side you **always** add **`mappedBy`**, naming the owner-side field.
> - `@JoinColumn` is optional; omit it if the default naming (`passport_id`) is fine.

### 11.2 You must link BOTH sides in memory

```java
person.setPassport(passport);
passport.setPerson(person);     // required for a bidirectional relationship
```

> **Warning:** You might test it and see it "work" with only one side set in some cases — **don't rely on it.** The JPA specification does **not guarantee** correct behavior if you don't consistently set both sides of a bidirectional relationship in the context. **Always keep both sides in sync.**

### 11.3 Trade-off

> **Best practice:** Bidirectional relationships **add complexity**. **Avoid them unless you really need queries from both directions.** Prefer a unidirectional relationship when it's sufficient.

---

## 12. Cascading

### 12.1 What & why

**Cascading** = "when an operation is applied to *this* entity instance, also apply it to the related entity instance(s)."

Without cascading, you must manually `persist(passport)` as well. With cascading, `persist(person)` automatically persists the passport.

```java
@OneToOne(cascade = CascadeType.PERSIST)
@JoinColumn(name = "passport")
private Passport passport;
```

```java
person.setPassport(passport);
em.persist(person);          // passport is persisted too – no explicit persist(passport) needed
```

### 12.2 Cascade types

The values of `CascadeType` correspond to **`EntityManager` operations** from earlier lessons:

| `CascadeType` | Corresponds to |
|---|---|
| `PERSIST` | `em.persist(...)` |
| `MERGE` | `em.merge(...)` |
| `DETACH` | `em.detach(...)` |
| `REFRESH` | `em.refresh(...)` |
| `REMOVE` | `em.remove(...)` |
| `ALL` | All of the above |

You can cascade several operations by passing an array:

```java
@OneToOne(cascade = { CascadeType.PERSIST, CascadeType.REMOVE })
private Passport passport;
```

### 12.3 Best practice (a major warning)

> **Avoid `CascadeType.ALL` unless you truly need every operation.**
> One of the **biggest beginner mistakes** with ORMs/JPA/Hibernate is using `CascadeType.ALL` everywhere ("anything that happens to the parent should happen to the child").
>
> Why it's dangerous:
> - It creates **many unintended scenarios** you won't test.
> - It gives **too much flexibility** → **unexpected behavior**.
>
> **Cascade only exactly what your use case needs** (e.g., only `PERSIST`; only `REMOVE`; or `{PERSIST, REMOVE}`). Be **aware and deliberate** about every cascaded operation and understand its implications.

Cascading saves code (especially in real apps where you'd otherwise persist in multiple places) — but only if used consciously.

---

## 13. Fetch Type: Eager vs. Lazy

*(Full treatment deferred to the lesson on collections, where fetching causes real difficulties.)*

### 13.1 Default for single-valued associations

For **non-collection** relationships (single object, like `@OneToOne`) the default is **`FetchType.EAGER`**: when you load a `Person`, the `Passport` is loaded too — **in one query with a JOIN**.

```java
@OneToOne(fetch = FetchType.LAZY)   // override the default
private Passport passport;
```

### 13.2 Comparison

| | **EAGER** (default for single-valued) | **LAZY** |
|---|---|---|
| When is the related entity loaded? | Immediately, with the owner | Only when first accessed |
| SQL | **One query with a JOIN** | **Two queries**: first the person (no join), later the passport on first use |
| Data transferred | Slightly more, more complex query — but only once | Less at first, but an extra round trip later |
| Result in context | Everything available immediately | Passport loaded on demand |

### 13.3 Why EAGER is the default here

> **Don't assume LAZY is "automatically better."** Database **I/O and round trips are the usual source of performance problems**. With a single join, one query that fetches everything once is often **faster** than two separate queries. **In most cases eager is more performant for simple (single-valued) associations**, which is *why* it is the default.
>
> Lazy only helps if you frequently load the owner **without** ever needing the related entity. Think about your access patterns before changing it.

---

## 14. Other `@OneToOne` Attributes

| Attribute | Purpose | Notes |
|---|---|---|
| `cascade` | Operations to propagate | See [section 12](#12-cascading) |
| `fetch` | `EAGER` (default) / `LAZY` | See [section 13](#13-fetch-type-eager-vs-lazy) |
| `mappedBy` | Marks the **inverse side** of a bidirectional relationship | See [section 11](#11-bidirectional-relationship-owner-vs-inverse-side) |
| `optional` | Whether the association may be `null` | **Default `true`** → a person may have **no** passport. Set `false` to **enforce** that every person always has one (a business-logic decision, e.g., an airport gate application where you can't interact without a passport). Cardinality "zero-or-one" vs. "exactly one". |
| `targetEntity` | Specify the target type explicitly | **Very old / legacy** — only needed if the field type is a supertype (e.g., `Object`) so Hibernate can't infer the entity. You'll only meet it in ugly legacy code; don't bother. |
| `orphanRemoval` | Remove the related ("child") entity when it is no longer referenced / its parent is removed | The instructor flags it as **rarely needed**; seeing it often **suggests a questionable design**. He defers the related "soft delete" question to a later lesson. |

```java
@OneToOne(optional = false)   // every Person MUST have a Passport (also makes the FK NOT NULL)
@JoinColumn(name = "passport")
private Passport passport;
```

> **Note on `orphanRemoval`:** In the lecture it is described loosely as dealing with the child entity's lifecycle relative to the parent's removal. Be precise in practice: with `orphanRemoval = true`, JPA **deletes** the child entity once it is **orphaned** (de-referenced from its parent, or when the parent is removed). Read the spec/docs before using it, and treat its use as a design smell — consistent with the instructor's advice.

---

## 15. DB Relationships ≠ Object Relationships

> **Key insight:** A relationship at the **database level** between tables does **not necessarily** correspond to a relationship between **entities/objects**. Beginners find this surprising ("how can there be a relationship in the DB but not between objects?!"), because **not every table is an entity.**

Two examples:

1. **Join table** (for many-to-many): the third, linking table has **no entity** of its own (covered in the many-to-many lesson).
2. **Secondary table** (less common; usually **legacy** databases): a **one-to-one at the DB level** that is **not** a relationship at the object level — it is just **one entity stored across several tables**. Covered next.

> **Mantra (repeated across the series):** Think **object-relational**: the **object** is the key concept, not the table.

---

## 16. `@SecondaryTable`: One Entity Across Multiple Tables

### 16.1 The scenario (legacy design)

A legacy schema split what is logically **one** thing into two tables:

- `users(id, name, ...)`
- `user_details(user_id, description, ...)`

To the application, `description` is just an **attribute of `User`**. So you want **one entity** `User`, not two entities with a relationship.

> **Caveats from the instructor:**
> - It's **not a desired or best-practice design**, but you may well meet it in legacy systems.
> - You can have **more than two** tables per entity.

### 16.2 Mapping

```java
@Entity
@SecondaryTable(
    name = "user_details",                                   // the secondary table
    pkJoinColumns = @PrimaryKeyJoinColumn(name = "user_id")  // how it links to the primary table's PK
)
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String name;                                     // in the PRIMARY table (users)

    @Column(table = "user_details")                          // MUST declare it lives in the secondary table
    private String description;

    // getters / setters
}
```

- **`@SecondaryTable`** — declares the extra table.
- **`@PrimaryKeyJoinColumn`** — defines the **link (FK/PK join)** between primary and secondary tables. The column name is up to you (e.g., `id`, `user_id`).
- There is also **`@PrimaryKeyJoinColumns`** (plural) for the case of a **composite primary key** — mentioned, but not explored.
- Multiple secondary tables are possible (`@SecondaryTables`).

### 16.3 The mistake that taught a lesson

First run: the `user_details` table was created but the **`description` was empty / not stored correctly**.

> **Cause:** When an entity spans multiple tables, you **must explicitly state which table each attribute belongs to** using `@Column(table = "...")`. Without it, Hibernate assumes attributes live in the **primary** table and doesn't know where to find `description`.

(A second, unrelated slip during the demo: the `name`/`description` values weren't set on the instance before persisting — after fixing that, the data appeared correctly in both tables.)

### 16.4 Demo

```java
User user = new User();
user.setName("Some user");
user.setDescription("Some description");

em.persist(user);       // inside a transaction
```

Also remember: **register `User` as a managed class** (same gotcha as before — in vanilla JPA without a framework).

**Result:** one entity (`User`) → **two tables**, with the data correctly split. Updating `description` generates an **`UPDATE` on the right table** (`user_details`).

```java
user.setDescription("Another description");
// at commit/flush → UPDATE user_details SET description = ... WHERE user_id = ...
```

### 16.5 Comparison: `@OneToOne` vs. `@SecondaryTable`

| | **`@OneToOne` (Person–Passport)** | **`@SecondaryTable` (User + user_details)** |
|---|---|---|
| Number of entities | **Two** distinct entities | **One** entity |
| Number of tables | Two | Two (or more) |
| DB relationship | One-to-one via FK | One-to-one via shared PK |
| Object-level relationship? | **Yes** (field referencing another entity) | **No** — just a composition of one entity |
| Typical situation | Genuinely distinct concepts (a passport is its own thing) | Legacy schema where attributes are split across tables |
| Key annotations | `@OneToOne`, `@JoinColumn`, `mappedBy` | `@SecondaryTable`, `@PrimaryKeyJoinColumn`, `@Column(table=...)` |

> **Rule of thumb:** Distinguish *a real one-to-one between two concepts* (use `@OneToOne`) from *one concept whose data is merely split across tables* (use `@SecondaryTable`).

---

## 17. Q&A & Key Clarifications

**Q1. What is the purpose of `flush()` after `persist`/`merge`?**
`flush()` synchronizes ("mirrors") the persistence context to the database **immediately**, instead of waiting for commit. The transaction remains open; later changes are synchronized again. See [section 8](#8-flush-explained).

**Q2. Does the order of `persist()` calls matter (passport before/after person)?**
No. `persist` only registers the entity reference in the context; actual `INSERT`s happen at flush/commit. See [section 7](#7-persisting-the-entities-and-why-order-doesnt-matter).

**Q3. When do I choose a unidirectional vs. bidirectional relationship?**
Based on the **queries** you need. Navigate from Person → Passport only? Unidirectional on `Person`. Need both ways? Bidirectional (with the added complexity and the duty to keep both sides in sync). Prefer unidirectional when sufficient.

**Q4. Is `orphanRemoval` / soft delete something to use?**
`orphanRemoval` is rarely recommended; seeing it often hints at design issues. The **soft-delete** question is **deferred** to a later lesson.

**Q5. Is it good or bad to put `@NamedQuery` above the entity?**
**Deferred** to the lesson on **named queries** (the instructor notes they aren't evil — whether to use them depends on your application; pros/cons will be covered then). In this lesson only **typed queries** (`createQuery`) were used, without detailed explanation.

**Q6. What is the best schema for one-to-one: table per entity or something else?**
This is a **database-design** question, not JPA-specific, hence outside the scope (possibly a separate video). SQL/DB basics are a stated prerequisite.

**Q7. Why generate a separate table for `Passport` instead of one table with all attributes?**
Because they are **two logically distinct entities** — a passport is its own object, not part of the person; in the real world they are different things, so modeling them as separate tables reflects that. Merging them (e.g., for performance) is a DB-design decision that can be valid in some cases but is beyond the JPA focus here.

**Q8. What happens if I change the `description` of the `User` (secondary-table entity)?**
Hibernate generates an **`UPDATE`** against the **appropriate (secondary) table**.

**Clarification — why did the first run show an `UPDATE` after the inserts?**
The instructor noticed an `UPDATE` after the `INSERT`s for the unidirectional relationship and said it is a characteristic related to how the relationship is persisted, which he will explain later. (Not elaborated in this lecture — flag it as a topic to revisit.)

---

## 18. Lecture Summary & Key Takeaways

### Checklist for quick revision

- [ ] **ORM thinking:** relationships are between **entities (objects)**, not tables.
- [ ] **One-to-one:** one instance of A ↔ at most one instance of B (e.g., Person ↔ Passport).
- [ ] A field of an entity type **must** be annotated with a relationship annotation — `@OneToOne` here.
- [ ] **Unidirectional**: only one entity holds the reference. **Bidirectional**: both do.
- [ ] **Choose direction by the queries you need.** JPQL can only navigate along existing attributes.
- [ ] **Owner side** = the side with the **foreign key** = the side with **`@JoinColumn`**.
- [ ] **Inverse side** = the side with **`mappedBy = "<ownerFieldName>"`**.
- [ ] Default FK column name: `<field>_<pkColumn>` (e.g., `passport_id`); customize with `@JoinColumn(name = "...")`.
- [ ] `@Column` ≠ `@JoinColumn` — the latter is for relationship FKs.
- [ ] **Always set the link in memory** (`person.setPassport(...)`; for bidirectional, set **both** sides — the spec doesn't guarantee behavior otherwise).
- [ ] **`persist` ≠ `INSERT`.** It adds a reference to the persistence context; SQL runs at **flush/commit**, so **persist order is irrelevant**.
- [ ] **`flush()`** = synchronize the context to the DB now, without ending the transaction.
- [ ] Without cascading, **persist both entities**; with `cascade = PERSIST`, persisting the parent persists the child.
- [ ] **Cascade selectively** — avoid `CascadeType.ALL` unless truly needed (beginner trap!).
- [ ] **Default fetch** for single-valued associations is **EAGER** (one JOIN query) — usually **more performant**; LAZY means **two queries** and isn't automatically better.
- [ ] `optional = false` enforces that the association is mandatory (business-driven).
- [ ] `targetEntity` = legacy; `orphanRemoval` = rare / possible design smell.
- [ ] **Vanilla JPA (no Spring):** register all **managed classes** explicitly or you'll get an exception.
- [ ] **Not every DB relationship is an object relationship** (join tables, secondary tables).
- [ ] **`@SecondaryTable`** + `@PrimaryKeyJoinColumn` + `@Column(table = "...")` maps **one entity over multiple tables** (legacy scenario). Forgetting `@Column(table=...)` leaves attributes unmapped to the right table.

### Rule-of-thumb quotes

> - **Think objects first, tables second.**
> - **`persist` puts a reference in the context; `commit`/`flush` writes to the DB.**
> - **Bidirectional only if you need it. Cascade only what you need.**
> - **Eager isn't evil — measure before switching to lazy.**

### Next lesson

**One-to-many relationships.** Recommended homework: get the example from the instructor's GitHub, experiment with unidirectional/bidirectional, cascading, fetch types, `@JoinColumn`, and `@SecondaryTable` until comfortable.
