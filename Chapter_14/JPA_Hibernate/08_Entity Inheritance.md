# Lecture 8 — Entity Inheritance in JPA / Hibernate

> **Series context:** JPA & Hibernate playlist, lesson 8. This lesson closes the **entity modeling** section (primary keys, `@Table`/`@Column` mappings, relationships, and now inheritance). The next big section is **writing JPQL queries** (joins, inner queries, etc.).

---

## Table of Contents

1. [Where We Are in the Course](#1-where-we-are-in-the-course)
2. [Inheritance: From OOP to Persistence](#2-inheritance-from-oop-to-persistence)
3. [Building the Example Hierarchy](#3-building-the-example-hierarchy)
4. [Inheritance Strategies — Overview](#4-inheritance-strategies--overview)
5. [Strategy 1: `SINGLE_TABLE`](#5-strategy-1-single_table)
6. [Strategy 2: `JOINED`](#6-strategy-2-joined)
7. [Strategy 3: `TABLE_PER_CLASS`](#7-strategy-3-table_per_class)
8. [Strategy Comparison & Decision Guide](#8-strategy-comparison--decision-guide)
9. [Why an Abstract Parent Is Still an `@Entity`](#9-why-an-abstract-parent-is-still-an-entity)
10. [`@MappedSuperclass` vs `@Entity` Parent](#10-mappedsuperclass-vs-entity-parent)
11. [Q&A & Key Clarifications](#11-qa--key-clarifications)
12. [Debugging Habits: Logging & Profiling](#12-debugging-habits-logging--profiling)
13. [Lecture Summary & Key Takeaways](#13-lecture-summary--key-takeaways)

---

## 1. Where We Are in the Course

| Topic covered so far | Status |
|---|---|
| Primary keys | Covered |
| Field mapping with `@Table`, `@Column` etc. | Covered |
| Relationships between entities | Covered |
| **Inheritance** | **This lesson** |
| `@Embeddable` / `@Embedded` | **Missed earlier** — the instructor plans to cover it separately (it is a small topic) |
| JPQL queries | Next section (starting next lesson) |

After this lesson, you have the essential toolkit for **modeling objects for the persistence layer**.

> **Why inheritance matters:** it is not used very often, but when you need it, it is a very handy tool — and a skill worth having. Understanding it also shows how **object design influences the queries and tables** your application produces.

**What JPQL will cover (preview):** JPQL covers almost everything you know from SQL — joins, inner queries, etc. — but with new, object-oriented syntax.

---

## 2. Inheritance: From OOP to Persistence

### OOP refresher

- A class can **inherit from only one parent class** in Java (no multiple class inheritance).
- A class can **implement multiple interfaces** (contracts) — that is why it is called *implementing*.
- Inheritance lets you design an object starting from an already-designed prototype, giving:
  - **Polymorphism**
  - **Code reuse**

### The persistence question

> Relational databases have no native concept of "inheritance". So: **how is an object hierarchy represented in tables (and relationships between tables)?**

JPA answers with **three inheritance strategies** (Section 4).

---

## 3. Building the Example Hierarchy

### Domain

To keep the example simple, there is a `Product` parent and **two** subtypes (you could have many):

- `Book` — has an `author`
- `ElectronicDevice` — has a `voltage`

They are intentionally unrelated kinds of product.

### Step 1 — Entity rules (first-principles)

An `@Entity` **must have a primary key** (simple or composite). IntelliJ flags an error otherwise.

> **Key insight:** the `@Id` does **not** have to be declared on the entity itself — it can be **inherited** from a parent class.

Recall from the primary-keys lesson: even though some technologies allow skipping a primary key, **in JPA you must define one**. If no single column uniquely identifies a record, use a composite key (worst case: composed of all columns).

### Step 2 — Code

Because both `Book` and `ElectronicDevice` are identified by an ID, the `@Id` is placed in the **parent**:

```java
// Parent: defines the identifier (and any column common to all children)
@Entity
public abstract class Product {   // may be abstract — see Section 9

    @Id
    private int id;

    // getters and setters
}
```

```java
@Entity
public class Book extends Product {

    private String author;        // specific to Book

    // getters and setters, toString()
}
```

```java
@Entity
public class ElectronicDevice extends Product {

    private int voltage;          // specific to ElectronicDevice

    // getters and setters, toString()
}
```

### Gotchas encountered while coding

| Observation | Explanation |
|---|---|
| IntelliJ error persisted on `ElectronicDevice` after moving `@Id` to the parent | It was an **IDE inspection issue**, not a JPA issue (visibility/protected-ness of inherited field). Not a persistence problem. |
| Error persisted until `@Entity` added to every class | **Every** class in the hierarchy needs either `@Entity` (or `@MappedSuperclass` for a non-entity parent — see Section 10). |

> **Design principle:** the parent holds the **ID and all columns common to its children** (code reuse). Each child extends the parent and adds **only what differs**.

---

## 4. Inheritance Strategies — Overview

You select the strategy with the `@Inheritance` annotation **on the parent class**, using the `strategy` attribute with the `InheritanceType` enum:

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)   // or JOINED, TABLE_PER_CLASS
public abstract class Product { ... }
```

| `InheritanceType` | Idea |
|---|---|
| `SINGLE_TABLE` | One table for the whole hierarchy |
| `JOINED` | One table per class; child tables joined to parent via the primary key |
| `TABLE_PER_CLASS` | One table per concrete class; parent columns duplicated |

> **Rule of thumb:** a developer/architect must know **how to choose** among these — each has distinct trade-offs.

### Project setup note (plain Hibernate vs. Spring)

Because this is **plain Hibernate in a Maven project** (no Spring or similar framework), the **managed class names must be listed manually** (e.g. in `persistence.xml`):

```xml
<persistence-unit name="my-persistence-unit">
    <class>entities.Product</class>
    <class>entities.Book</class>
    <class>entities.ElectronicDevice</class>
    <properties>
        <!-- DDL auto-generation: demo only! -->
        <property name="hibernate.hbm2ddl.auto" value="create"/>
        <!-- show generated SQL so we can inspect it -->
        <property name="hibernate.show_sql" value="true"/>
    </properties>
</persistence-unit>
```

> With Spring (or a similar framework) this registration is handled for you.

### Demo `main` used throughout the lecture

```java
EntityManager em = emf.createEntityManager();
em.getTransaction().begin();

Book b = new Book();
b.setId(1);
b.setAuthor("Some Author");

ElectronicDevice d = new ElectronicDevice();
d.setId(2);
d.setVoltage(220);

em.persist(b);
em.persist(d);

em.getTransaction().commit();
```

Expected result: **two records** — one book, one electronic device — stored according to the chosen strategy.

> ⚠️ **Warning:** `hbm2ddl.auto` (DDL auto-generation) is used **only for demos**. **Never use it in production** — you always write the DB scripts yourself (and then you control column order, constraints, etc.).

---

## 5. Strategy 1: `SINGLE_TABLE`

### How it works

- **Exactly one table** holds **all** products (books *and* electronic devices).
- Because rows of different types share a table, you need a way to tell them apart → a **discriminator column**.

### The discriminator column

| Property | Detail |
|---|---|
| Added by | The JPA implementation (Hibernate) — automatically |
| Default column name | `DTYPE` (the instructor saw `D type`) |
| Default value | **The entity class name** (e.g. `Book`, `ElectronicDevice`) |
| Customization | Via the `@DiscriminatorColumn` annotation (change the name; value customizable too) — "not really relevant", just know it exists |
| Visible in code? | **No.** The application/object side has no knowledge of this column |

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
public abstract class Product {
    @Id
    private int id;
}
```

> Column order in the auto-generated table may look "scrambled" — irrelevant, since you'll write your own scripts in real projects.

### Querying — you never reference the discriminator

> **Key mental model:** JPA/Hibernate is an **ORM**. Respect the philosophy of the framework: work **object-oriented** — refer to **types**, not to columns.

**JPQL preview** (syntax to be covered in depth in the next section):

```java
// 1) All products (polymorphic query on the parent)
var query = em.createQuery("select p from Product p", Product.class);
query.getResultList().forEach(System.out::println);   // add toString() to entities to see readable output
```

- Generated native SQL has **no condition on the discriminator** → returns **both** the book and the electronic device.

```java
// 2) Only books
var query = em.createQuery("select b from Book b", Book.class);
```

- Hibernate **automatically adds** `WHERE dtype = 'Book'` to the native query.
- This `WHERE` appears in the SQL log but **nowhere in your code**.

You should **never** write something like `select p from Product p where dtype = 'Book'`.

### Pros & Cons

| ✅ Advantages | ❌ Disadvantages |
|---|---|
| Simplest: **one table** | Needs an **extra discriminator column** |
| **No joins, no unions** — queries always hit a single table | Lots of **`NULL` values**: `author` is null for devices, `voltage` is null for books |
| Best potential read performance | **All subtype-specific columns must be nullable** → cannot use `NOT NULL` constraints; weaker DB-level integrity |

> **Best practice:** avoid nullable columns in persistence as much as possible. With `SINGLE_TABLE` you **cannot escape them** — a book has no voltage, and a device has no author, so every subclass-specific column must allow `NULL`.

---

## 6. Strategy 2: `JOINED`

### Switching the strategy

```java
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public abstract class Product { ... }
```

> When re-running, drop the old tables (or let Hibernate recreate them) and make sure the property enabling DDL generation is active — the instructor hit an exception because it was commented out.

### Resulting schema — **three tables**

| Table | Contains |
|---|---|
| `product` | Only columns defined by `Product` (here: just `id`) |
| `book` | `id` (PK **and** FK to `product.id`) + `author` |
| `electronic_device` | `id` (PK **and** FK to `product.id`) + `voltage` |

- The **same ID appears in the parent table and the child table**.
- The child's **primary key doubles as a foreign key** to the parent — avoiding an extra FK column.
- To get a complete object you **always join on the ID**.

```sql
-- Conceptually generated by Hibernate (you don't write this join):
SELECT p.id, b.author, e.voltage
FROM product p
LEFT JOIN book b ON b.id = p.id
LEFT JOIN electronic_device e ON e.id = p.id;
```

> **Important:** you do **not** write the join yourself — **Hibernate does it behind the scenes**. (You *can* write joins explicitly in JPQL — that's a later topic — but it's not needed for inheritance.)

### Pros & Cons

| ✅ Advantages | ❌ Disadvantages |
|---|---|
| **Strongly defined columns** — each table models exactly one type | Every read **requires joins** across tables |
| Columns can be **`NOT NULL`** (e.g. all books must have an author) | Somewhat **less performant** — harder for the DBMS to search several tables than one |
| Constraints enforced **at the database level** → avoids inconsistencies that `SINGLE_TABLE` risks | More complex generated queries |
| **Normalized**; no duplicated common columns | |

### Why `JOINED` is still very popular

> Modern DBMSs are very smart: they can search millions of records in milliseconds. With **proper indexes** and a **well-normalized model**, joins are **not necessarily a problem** unless you have a very large amount of data.

> **Rule of thumb:** `JOINED` is **often chosen** because it keeps the database **more consistent**.

---

## 7. Strategy 3: `TABLE_PER_CLASS`

> The instructor **does not recommend** this strategy — but shows it for completeness.

```java
@Entity
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
public abstract class Product { ... }
```

### How it works

- A **separate, self-contained table per concrete class** (here: `book` and `electronic_device`).
- The parent's columns are **copied into each child table**.

### Support note

- The JPA specification states that `TABLE_PER_CLASS` is **optional** for providers to support (the instructor wasn't sure whether any implementation skips it).
- **Hibernate does support it.**

### Problem 1 — Duplicated columns

The instructor added a `name` attribute to `Product` to demonstrate:

```java
public abstract class Product {
    @Id
    private int id;
    private String name;   // common column
}
```

Result: **both** `book` and `electronic_device` get their own `id` and `name` columns. This contrasts with `JOINED`, where common columns live **once** in the parent table.

### Problem 2 — Polymorphic queries produce `UNION`

Querying `select p from Product p` makes Hibernate generate a **`UNION`** between the two tables:

```sql
-- Conceptually
SELECT id, name, author, NULL AS voltage FROM book
UNION ALL
SELECT id, name, NULL AS author, voltage FROM electronic_device;
```

**Why is that a concern?**

> Unions are not supported by **JPQL** as the instructor presented it (as the course will see in the queries section). Hibernate can generate them natively under the hood, but **when *you* need to write a query that unions** the tables, you can't do so in JPQL.

> **Best practice:** as much as possible, **don't design in a way that forces you to rely on `UNION`**, because you can't write them yourself in JPQL.

> **Editor's note (not from the lecture):** this limitation depends on the version. Standard JPQL historically had no `UNION`; newer Hibernate 6 HQL and the newer JPA specification add support for set operations. Check the version you are using. The design caution (duplicated columns, unions in every polymorphic query) still stands.

---

## 8. Strategy Comparison & Decision Guide

| Aspect | `SINGLE_TABLE` | `JOINED` | `TABLE_PER_CLASS` |
|---|---|---|---|
| **Number of tables** | 1 | 1 per class (parent + each child) | 1 per concrete class |
| **Discriminator column** | **Yes** (`DTYPE`) | No | No |
| **Common columns** | In the single table | In the parent table only | **Duplicated** in every child table |
| **Nullable columns forced?** | **Yes** — all subtype columns | No — `NOT NULL` is possible | No |
| **DB-level integrity** | Weakest | **Strongest** | Good (but duplicated) |
| **Joins on read** | **None** | **Yes** (on primary key) | None (but **unions**) |
| **`UNION` in polymorphic queries** | No | No | **Yes** |
| **Read performance** | Best | Slower (joins) | Slower (unions) |
| **Typical usage** | Sometimes | **Most often** | Rarely — avoid |
| **Recommendation** | When avoiding joins is critical | **Default choice** | **Avoid** |

### Decision guide

> **Rule of thumb:** the real choice is almost always between **`SINGLE_TABLE`** and **`JOINED`**.
>
> - Choose **`JOINED`** in **most cases** (consistency, `NOT NULL` constraints, normalized model).
> - Choose **`SINGLE_TABLE`** when you have **many queries** on these tables and **joins would hurt performance** — i.e. you really want to avoid joins. Analyze the situation first.
> - **Avoid `TABLE_PER_CLASS`** (duplicated columns + unions that JPQL can't express).

---

## 9. Why an Abstract Parent Is Still an `@Entity`

This looks contradictory at first. By definition, an entity is something you can **instantiate and manage in the persistence context** through the `EntityManager`. Yet `Product` is `abstract` and can never be instantiated.

**Explanation — JPQL is polymorphic:**

- You can run `select p from Product p` even though `Product` is abstract.
- Hibernate understands that "Product" refers to **all of its subtypes** (books and electronic devices).
- You mark the parent as an `@Entity` **to be able to query via the parent** and get all children.

> **Design tip:** making the parent `abstract` ensures nobody creates raw `Product` instances in code, while `@Entity` keeps the parent **queryable polymorphically**. What you can really persist are `Book` and `ElectronicDevice`.

---

## 10. `@MappedSuperclass` vs `@Entity` Parent

If you **only** want a superclass that holds common attributes (code reuse) and **don't need polymorphic queries**, mark it `@MappedSuperclass` instead of `@Entity`:

```java
@MappedSuperclass
public abstract class Product {
    @Id
    private int id;
    private String name;
}

@Entity
public class Book extends Product { private String author; }

@Entity
public class ElectronicDevice extends Product { private int voltage; }
```

### Consequences

| | Parent is `@Entity` | Parent is `@MappedSuperclass` |
|---|---|---|
| Part of an **entity hierarchy**? | Yes | **No** |
| Can be used in a query (`select p from Product p`) | **Yes** (polymorphic) | **No** — IntelliJ flags it; Product is not an entity |
| Can query children individually (`select b from Book b`) | Yes | Yes |
| Can query "all of them" via parent | **Yes** | **No** |
| Needs `@Inheritance` strategy | Yes | No (not an entity hierarchy) |
| Mapped columns inherited by children | Yes | Yes |
| Main purpose | Polymorphism + reuse | **Reuse of common attributes only** |

> **Key insight:** with `@MappedSuperclass`, the children are seen as **two independent entities** that merely share some mapped attributes. They are **no longer a parent/child entity hierarchy**, so you lose polymorphic queries.

---

## 11. Q&A & Key Clarifications

### Why mark every class as `@Entity` when it looks strange?
> Because the parent must be queryable polymorphically. If you don't need that, use `@MappedSuperclass` (Section 10).

### Does the `@Id` have to live in the entity class?
> No. It can be **defined by the class** or **inherited** from a parent.

### Does my code know the discriminator column exists?
> No. You work with **types** (`Book`, `ElectronicDevice`). Hibernate adds `WHERE dtype = ...` in native SQL automatically. Never write the discriminator in JPQL.

### Does `JOINED` need me to write joins?
> No. Hibernate generates them. (You can write explicit joins in JPQL later, but inheritance doesn't require it.)

### Viewer question: "If we use `@Immutable` in inheritance, will it be applied only on the superclass?"
> The instructor **did not know the answer** and said he would **research it** and discuss it in the comments. **Treat this as unanswered** — verify in the Hibernate documentation before relying on any behavior (this is a Hibernate-specific annotation, not part of the JPA spec).

### Why isn't `TABLE_PER_CLASS` recommended?
> Duplicated common columns across tables, plus unions for every polymorphic query — and unions can't be written by you in JPQL.

### When would I choose `SINGLE_TABLE` over `JOINED`?
> When there are many queries on these specific tables and you want to avoid joins at all costs because of measured performance concerns — at the price of nullable columns and weaker integrity.

---

## 12. Debugging Habits: Logging & Profiling

The instructor emphasizes a crucial professional habit:

> What you write in **JPQL can differ significantly** from the **native SQL** executed. In this lesson alone, `select b from Book b` silently became either:
> - `SELECT ... FROM product WHERE dtype = 'Book'` (single table), or
> - a **join** of multiple tables (joined strategy), or
> - a **union** (table per class).

**What every developer should do:**

1. **Enable SQL logging** to verify the generated queries are what you intend.
2. **Use profiling tools** on queries to inspect them and detect various kinds of errors.

```properties
# Hibernate logging (examples)
hibernate.show_sql=true
hibernate.format_sql=true
```

> **Rule of thumb:** *always* be aware of what happens behind the scenes. The queries will be examined with this mindset in the JPQL section starting next lesson.

---

## 13. Lecture Summary & Key Takeaways

### Checklist

- [ ] Every entity needs a **primary key**; it can be **inherited** from a parent class.
- [ ] Java allows **one parent class** (many interfaces) — inheritance gives **polymorphism** and **code reuse**.
- [ ] JPA offers **3 inheritance strategies**, selected with `@Inheritance(strategy = InheritanceType.X)` **on the parent**.
- [ ] **`SINGLE_TABLE`**: one table + **discriminator column** (`DTYPE`, default = class name, customizable via `@DiscriminatorColumn`); **no joins**, but **nullable columns** are forced.
- [ ] **`JOINED`**: one table per class; child PK is also **FK to the parent**; Hibernate **joins automatically**; allows **`NOT NULL`** and strong DB integrity; usually the **best default**.
- [ ] **`TABLE_PER_CLASS`**: separate tables, **duplicated common columns**, **`UNION`** in polymorphic queries (not expressible in JPQL by you) → **avoid**. Optional per spec; Hibernate supports it.
- [ ] You **never reference the discriminator** in JPQL — query by **type**; Hibernate adds the `WHERE` automatically.
- [ ] **JPQL is polymorphic**: `select p from Product p` returns all subtypes; this is **why an abstract parent is still an `@Entity`**.
- [ ] Use **`@MappedSuperclass`** only for sharing common attributes — **you lose polymorphic queries on the parent**.
- [ ] In plain Hibernate (no Spring), **register managed classes manually**.
- [ ] **Never use auto DDL in production**; write your own scripts.
- [ ] **Enable SQL logging and profile queries** — always verify the native SQL.
- [ ] `@Immutable` + inheritance: **open question** from the lecture — research before relying on it.
- [ ] `@Embeddable` / `@Embedded`: **not yet covered** — to be added separately.

### Quick Decision Rule

> **Default to `JOINED`. Consider `SINGLE_TABLE` if avoiding joins is a measured, real need. Avoid `TABLE_PER_CLASS`. Use `@MappedSuperclass` when you only want shared attributes and no polymorphic queries.**

### Up Next
**Lesson 9:** Writing **JPQL queries** — joins, inner queries, and the object-oriented query syntax, always compared with the generated native SQL.
