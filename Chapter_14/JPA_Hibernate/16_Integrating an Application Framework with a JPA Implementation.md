# Lecture 16 — Spring Data JPA over Hibernate: Integrating an Application Framework with a JPA Implementation

> **Lecture goal:** This is the capstone of the playlist. Having studied Hibernate/JPA internals in lessons 1–15 (persistence context, `EntityManager`, transactions, JPQL, Criteria API, entity graphs), we now see how a framework (**Spring Boot + Spring Data**) *hides* that machinery. The key message: **Spring Data JPA is not magic — it is an abstraction layer over exactly what you already learned.**

---

## Table of Contents

1. [Why This Lecture Exists (Mental Model)](#1-why-this-lecture-exists-mental-model)
2. [Project Setup (Spring Initializr)](#2-project-setup-spring-initializr)
3. [Spring Data ≠ Spring Data JPA](#3-spring-data--spring-data-jpa)
4. [The Layered Architecture Diagram](#4-the-layered-architecture-diagram)
5. [Entities Are Unchanged](#5-entities-are-unchanged)
6. [The Repository Layer](#6-the-repository-layer)
7. [Derived Query Methods vs. `@Query` (Best Practice)](#7-derived-query-methods-vs-query-best-practice)
8. [Return Types: `Optional`, `List`, `Set`, `Collection`, `Iterable`](#8-return-types)
9. [Repository Hierarchy: `Repository` → `CrudRepository` → `JpaRepository`](#9-repository-hierarchy)
10. [Criteria API, JPQL, and Over-Engineering](#10-criteria-api-jpql-and-over-engineering)
11. [Q&A & Key Clarifications](#11-qa--key-clarifications)
12. [Lecture Summary & Key Takeaways](#12-lecture-summary--key-takeaways)

---

## 1. Why This Lecture Exists (Mental Model)

- The purpose of the whole playlist was **not** just to write code, but to understand the **internals and philosophy of a JPA implementation** — what an ORM really is — so you understand *why* code solves a problem, not only *how*.
- When you use Spring Data JPA you must be able to **"see through the clouds" of abstraction** and know what happens underneath:
  - There is a **persistence context**.
  - There is an **`EntityManager`** executing operations against that context.
  - At the end of the **transaction**, the context is **flushed/mirrored** to the database.
- This lecture is **not** a Spring Data tutorial. Its aim is to clarify **Spring Data JPA vs. JPA vs. Hibernate**. For learning Spring Data in depth (pagination, filtering, etc.), use the dedicated Spring playlist (and the instructor's book *Spring Start Here*).

> **Rule of Thumb:** Behind every Spring Data abstraction, the persistence context and `EntityManager` are still there. Don't develop a "JDBC mentality" (thinking in rows and statements) when you are really operating on a JPA context.

---

## 2. Project Setup (Spring Initializr)

### Choices made in the demo

| Setting | Choice | Notes |
|---|---|---|
| Build tool | **Maven** | "Going simple" |
| Java version | 21 (latest at the time) | **Version barely matters** here — 17 works fine |
| Web | Spring Web | A simple web application |
| Database driver | **MySQL Driver** | The JDBC driver for the chosen DB |
| Persistence | **Spring Data JPA** | The topic of this lecture |

### Mapping to the "three dependencies" from earlier lessons

In the earlier (non-Spring) lessons we manually declared three dependencies:

| Earlier lessons (manual) | With Spring Boot |
|---|---|
| Hibernate (the JPA implementation) | Pulled in by **`spring-boot-starter-data-jpa`** |
| MySQL JDBC driver | You still add it explicitly (it depends on *your* database) |
| HikariCP connection pool | **Added automatically by convention** — no manual dependency |

```xml
<!-- Spring Boot starter: brings Spring Data JPA + Hibernate + HikariCP -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- Web layer -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- JDBC driver for MySQL: you choose this depending on your database -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

> **Convention over configuration:** Spring Boot detects that you use a database (JDBC driver on the classpath) and **automatically provides the Hikari connection pool** — you don't have to think about it.

### Demo environment notes (practical lesson)

The instructor's local MySQL server kept stopping and the connection from MySQL Workbench / IntelliJ failed (access denied, "no drivers found"). He fell back to showing code only. 

> **Practical takeaway:** Always verify your database server and credentials *before* a demo/working session.

---

## 3. Spring Data ≠ Spring Data JPA

A very common developer misconception is to treat **"Spring Data"** and **"Spring Data JPA"** as equivalent. They are not.

- **Spring Data** is a **larger umbrella** providing abstractions to connect to your persistence layer **in several ways** — SQL *and* NoSQL.
- **Spring Data JPA** is just **one module** of it.

### Modules mentioned

| Category | Module |
|---|---|
| JPA-based (SQL) | **Spring Data JPA** (used in this lecture because this is a JPA playlist) |
| Direct JDBC (SQL) | **Spring Data JDBC** |
| Reactive SQL | **Spring Data R2DBC** (reactive JDBC-style access) |
| NoSQL | Redis, MongoDB, Elasticsearch, Cassandra, Couchbase, Neo4j |

- For many NoSQL stores there are **two variants**: **reactive** and **non-reactive**.
- With **Spring Reactive (Project Reactor)** you use `Mono`/`Flux` and want **non-blocking** operations down to the database level — so you would use neither blocking JPA nor blocking JDBC, but a **reactive implementation**.

### When to choose Spring Data JDBC over JPA

Spring Data JDBC can be the better choice when:

- You **don't have complex relationships** (or don't care much about them).
- Your transactions operate over **large amounts of records**.

> **Architectural rule:** There is **no silver bullet.** Choose dependencies according to many factors; every option has advantages and disadvantages. Spring Data JPA is **not always the best solution** — it is used here only because this is a JPA playlist.

---

## 4. The Layered Architecture Diagram

### Option A — Using plain JDBC

```
┌─────────────────────┐
│   Business layer    │   ← where your logic lives
└─────────┬───────────┘
          │
┌─────────▼───────────┐
│     JDBC layer      │
└─────────┬───────────┘
          │
┌─────────▼───────────┐
│      Database       │
└─────────────────────┘
```

### Option B — Adding a JPA implementation (Hibernate)

```
┌─────────────────────┐
│   Business layer    │
└─────────┬───────────┘
          │
┌─────────▼───────────────────────────────────────┐
│ Hibernate (JPA implementation)                  │
│   EntityManagerFactory → EntityManager          │
│   → Persistence Context (mirrors transaction)   │
└─────────┬───────────────────────────────────────┘
          │  (Hibernate uses JDBC underneath)
┌─────────▼───────────┐
│        JDBC         │
└─────────┬───────────┘
          │
┌─────────▼───────────┐
│      Database       │
└─────────────────────┘
```

This is **everything discussed since lesson 1**.

### The pain points of raw Hibernate/JPA

Working directly with Hibernate involves **boilerplate** that could be avoided:

- Creating the **`EntityManagerFactory`**.
- Creating the **`EntityManager`**.
- **Starting, committing** (and rolling back) the **transaction**.
- **Closing resources**.

### Option C — Spring Data JPA

Frameworks like Spring exist to **help the developer avoid boilerplate**. So Spring Data sits **between the business layer and Hibernate**:

```
Business layer  →  Spring Data JPA  →  Hibernate (context, EntityManager)  →  JDBC  →  DB
```

> **What Spring Data JPA is:** *nothing special regarding JPA.* It is **only a way to hide the unnecessary-to-be-seen code**. It is like a normal Hibernate application, except that instead of making you write all the Hibernate code, it **simplifies the communication between the business layer and Hibernate**.

### Option D — Spring Data JDBC

```
Business layer  →  Spring Data JDBC  →  JDBC  →  DB
```

(the stack is shorter)

### Spring Data JPA vs. Spring Data JDBC — Comparison

| Aspect | **Spring Data JPA** | **Spring Data JDBC** |
|---|---|---|
| Underlying tech | JPA implementation (Hibernate) over JDBC | Directly JDBC |
| Persistence context | **Yes** — you have a context and an `EntityManager` | **No context** |
| Query capabilities | **Criteria Query, JPQL, entity graphs** — everything we discussed | Only **native queries** |
| Mental equivalent | Hibernate with the boilerplate hidden | Writing your own `PreparedStatement`s, without writing all the code yourself |
| Typical use | Rich entity relationships | Simpler models, bulk-oriented transactions |

> **Key idea:** Instead of writing a dozen lines for a simple operation, you write **one query**; the framework fills in the rest. For NoSQL stores (e.g., Mongo), there is no JDBC driver at all — Spring Data is simply a way of **making things more abstract**.

---

## 5. Entities Are Unchanged

Everything you learned about entities with plain Hibernate **applies identically** through Spring Data JPA, because Spring Data JPA **only creates an abstraction layer over Hibernate and does nothing else**.

- Use the **same Jakarta Persistence annotations** you already know.
- **Same code** — nothing Spring-specific is needed in the entity.

```java
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "authors")                // table name from the previous lesson
public class Author {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)   // DB auto-increment
    private Integer id;

    // other fields omitted — they don't matter for this demo

    // getters / setters
}
```

> **Rule of Thumb:** Anything you learned to use directly with Hibernate is automatically available through Spring Data JPA.

---

## 6. The Repository Layer

The application layer that talks to the database is conventionally called the **repository layer**.

### The "magic": you only write an interface

- To work with an entity, you just create an **interface**.
- Spring **implements it automatically behind the scenes** via a **dynamic process** (dynamic proxies / runtime generation). The details are covered in the Spring playlist.
- Conceptually: the framework generates **the boilerplate you don't need to see** — code that doesn't define the *real* persistence actions — and **integrates the parts that you configure** (query, entity type, etc.).

### Marking an interface as a Spring Data repository

For Spring to know an interface is a Spring Data repository, it **must extend a Spring Data type**. The minimum is the root contract: **`Repository<T, ID>`**.

```java
import org.springframework.data.repository.Repository;

// Repository<EntityType, IdType>
public interface AuthorRepository extends Repository<Author, Integer> {
    // empty -> inherits NOTHING
}
```

### The `Repository` interface is a *marker* interface

- It is the **top of the hierarchy** and **defines no operations**.
- Extending only it gives you a valid Spring Data repository, but you **inherit literally nothing** — every operation must be declared by you.
- Spring Data **segregates** its interfaces following the **Interface Segregation Principle (SOLID)**, so you can choose exactly which operations to inherit out of the box.
- Generic parameters: **entity type** and **ID type** (here `Author` and `Integer`).

---

## 7. Derived Query Methods vs. `@Query` (Best Practice)

### 7.1 Derived query methods (query from method name)

Declare a method and Spring **derives the query from its name**:

```java
public interface AuthorRepository extends Repository<Author, Integer> {

    // Spring generates, behind the scenes, the equivalent of:
    //   SELECT a FROM Author a WHERE a.id = :id
    Author findAuthorById(Integer id);
}
```

- The generated query is the **JPQL** you would otherwise have written yourself.
- The method can then be called and it "just works". The method name could encode **any combination** of properties.

### 7.2 Why **not** to rely on method names

> **Best practice (instructor's strong recommendation):** **Never rely solely on the method name in a real-world application.** Always use the **`@Query`** annotation — even for simple queries.

Reasons:

1. **Readability:** For anything beyond trivial queries, the method name becomes **horrible — very long and hard to read** (a multi-line query would produce an enormous name).
2. **Clarity of intent:** Once you know SQL/JPQL, it is **easier to read the query** than to decode what a method name will generate.
3. **Correctness:** Writing the query explicitly makes you "pretty much sure" you don't make mistakes.
4. **Relationships and joins:** Especially with **joins/relationships**, always use `@Query` with JPQL (as covered in previous lessons).

```java
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.Repository;
import org.springframework.data.repository.query.Param;

public interface AuthorRepository extends Repository<Author, Integer> {

    // Explicit JPQL — method name is free to be short and meaningful
    @Query("SELECT a FROM Author a WHERE a.id = :id")
    Optional<Author> findAuthorById(@Param("id") Integer id);
}
```

### 7.3 Text blocks for multi-line queries (Java 15+/17)

Text blocks make long JPQL readable:

```java
@Query("""
       SELECT a
       FROM Author a
       WHERE a.name = :name
         AND a.country = :country
       """)
List<Author> findByNameAndCountry(@Param("name") String name,
                                  @Param("country") String country);
```

> **Tip:** Text blocks (available from Java 17 as a baseline in the course) let multi-line queries "still look pretty nice."

### Comparison: Method-name derivation vs. `@Query`

| Aspect | Derived from method name | `@Query` annotation |
|---|---|---|
| Readability (simple query) | Fine | Fine |
| Readability (complex query) | **Horrible, very long names** | Clear, multi-line with text blocks |
| Joins / relationships | Risky / not recommended | **Recommended** |
| Risk of mistakes | Higher (you infer what is generated) | Lower (query is explicit) |
| Instructor's recommendation | Avoid | **Always use** |

---

## 8. Return Types

### 8.1 Single result → prefer `Optional`

If the query might not find a row, a plain return type yields **`null`**:

```java
Author findAuthorById(Integer id);        // returns null if no author exists
```

> **Warning / Best practice:** Avoid using **`null`** as a return value or parameter. Use **`Optional<T>`** (introduced in Java 8) when a value may be absent.

```java
Optional<Author> findAuthorById(Integer id);
```

- Spring knows to return an **empty `Optional`** or an `Optional` containing the instance.
- It **forces the caller** to decide what happens when the author doesn't exist — exactly the purpose of `Optional`.

### 8.2 Multiple results

For queries returning more than one value, you can use **`List`**, **`Set`**, or **`Collection`**; Spring Data handles it:

```java
@Query("SELECT a FROM Author a")
List<Author> findAllAuthors();
```

### 8.3 Why do some methods return `Iterable`?

- `Iterable` is an interface representing something that can be **iterated** — basically a collection but **more abstract**.
- The instructor's guess: the Spring Data designers simply wanted **a more abstract contract** than `Collection`; there was probably no other special reason.

---

## 9. Repository Hierarchy

You almost never extend the bare `Repository`. Spring Data provides richer contracts that **ultimately extend `Repository`** (which is how Spring knows what to implement).

```
Repository<T, ID>              ← marker, no methods
   └── CrudRepository<T, ID>   ← basic CRUD (findById, save, delete, ...)
          └── ... 
               └── JpaRepository<T, ID>   ← JPA-specific (flush, batch ops, collections)
```

| Contract | What you get | Notes |
|---|---|---|
| **`Repository<T, ID>`** | Nothing — marker interface | You define every method yourself |
| **`CrudRepository<T, ID>`** | Plenty of basic operations (e.g., `findById`) | Extends `Repository`; interface can be **completely empty** if you only need basics |
| **`JpaRepository<T, ID>`** | CRUD + **JPA-specific** operations | e.g., **`flush()`** — only meaningful with an `EntityManager`/persistence context; returns collections (`List`) for easier use |

```java
// Empty interface — all basic operations are inherited
public interface AuthorRepository extends CrudRepository<Author, Integer> {
}

// Most common choice when working with JPA
public interface AuthorRepository extends JpaRepository<Author, Integer> {

    @Query("SELECT a FROM Author a WHERE a.name = :name")
    Optional<Author> findByAuthorName(@Param("name") String name);
}
```

- **`flush`** is an operation that **only makes sense with an `EntityManager`** — you flush the **context**. This is why it appears in `JpaRepository` and not in the technology-agnostic `CrudRepository`.
- The instructor noted that `JpaRepository` does **not** expose `merge` (though the concept exists in the underlying `EntityManager`).

> **Rule of Thumb:** When working with JPA you will very likely extend **`JpaRepository`**. Technology-specific repository contracts exist so that things common to *that* technology are available. You always extend *some* interface that ultimately extends the top `Repository` — that is how Spring knows to create the implementation.

---

## 10. Criteria API, JPQL, and Over-Engineering

### Using JPQL
Simple via Spring Data — just use `@Query` as shown above.

### Using the Criteria API
If you need **Criteria Query**, you must **inject the `EntityManager` directly** (possible in any application framework; in Spring, with `@Autowired` / `@PersistenceContext`).

```java
@Repository
public class AuthorCustomRepository {

    @PersistenceContext      // or @Autowired EntityManager em
    private EntityManager em;

    public List<Author> findDynamically(String name) {
        CriteriaBuilder cb = em.getCriteriaBuilder();
        CriteriaQuery<Author> cq = cb.createQuery(Author.class);
        Root<Author> root = cq.from(Author.class);

        cq.select(root);
        if (name != null) {
            cq.where(cb.equal(root.get("name"), name));
        }
        return em.createQuery(cq).getResultList();
    }
}
```

> **Warning — don't over-engineer:** Criteria Query adds complexity. The instructor once saw a project that used Criteria Query **for everything**, even "get all values of a table" — which can take **10–15 lines of code** for something trivial. Our target is to **minimize** the code we write, not maximize it.

### JPQL vs. Criteria API — when to use which

| Aspect | **JPQL (`@Query`)** | **Criteria API** |
|---|---|---|
| Complexity | Easy | More complex, verbose |
| Typical use | Most queries | **Dynamically building the query itself** (conditions vary at runtime) |
| Lines of code for simple query | 1 annotation | 10–15 lines |
| Recommendation | Default choice | Only when truly necessary |

> **Rule of Thumb:** *Any tool has downsides and upsides; there is no silver bullet.* Use JPQL by default; use Criteria Query **only when you must create the query dynamically**.

---

## 11. Q&A & Key Clarifications

### Q1. `EntityManager`/`EntityManagerFactory` vs. `Session`/`SessionFactory` — which should I use, and what's the difference?

**Historical background:**

1. **Hibernate existed before the JPA specification.** Its original API consisted of **`SessionFactory`** and **`Session`**.
2. When **JPA** appeared, Hibernate wanted to **fulfill the specification** so applications could be portable across implementations and aligned with the then-current Java specifications.
3. Hibernate therefore created **wrappers over `Session`/`SessionFactory`** that implement **`EntityManagerFactory`/`EntityManager`**.

| Concept (JPA spec) | Hibernate-native equivalent |
|---|---|
| `EntityManagerFactory` | `SessionFactory` |
| `EntityManager` | `Session` |

- **They are effectively the same thing**: `EntityManager(Factory)` uses `Session(Factory)` behind the scenes. Both still exist in Hibernate.
- You **use `EntityManagerFactory`/`EntityManager`** because you go **with the specification, not only with the implementation** — they adapt Hibernate to the JPA spec.

> **Rule of Thumb:** Code against the **JPA specification types** (`EntityManager`), not Hibernate-specific types (`Session`), unless you need Hibernate-only features.

---

### Q2. Is `javax` the same as `jakarta`?

- **Jakarta is the future (successor) of Java EE / `javax`.**
- When **Oracle open-sourced Java EE** (around **2019**, to the instructor's recollection), the project had to be **renamed**, becoming **Jakarta EE**.
- It is the *same lineage* but **not "the same features"** — different **versions** have different features. Analogy: Java 17 vs. Java 8 — same language, but 17 has more features because it is a newer version.
- Today, **Jakarta is the only name** for what we previously knew as Java EE, so we just use `jakarta.*` packages.

---

### Q3. Any advice for a beginner diving into the Spring Framework?

- Start with the **free Spring playlist on the same channel** (it will always be free).
- Also consider the instructor's book **"Spring Start Here."**
- This lecture is *not* teaching Spring; it only clarifies "what is Spring Data JPA over JPA over Hibernate."

---

### Q4. Can we write a query using a field name from another related class (via method name)?

- Likely possible via method-name derivation across a relationship, but the instructor **never recommends it** — especially with **joins and relationships**.
- **Always** express relationships through **JPQL in `@Query`**, as covered in earlier lessons.

> **Best practice:** Use `@Query` — literally always.

---

### Q5. How do I generate a dynamic query?

- Covered earlier in the playlist — **around lessons 12–13 (Criteria Query)**. Review them.
- Dynamic query construction is **the** legitimate use case for the Criteria API (see §10).

---

### Q6. Are Spring microservices a good idea / why link Spring with microservices?

- **Microservices** are an **architectural style** whose defining characteristic is **polyglotism** — freedom to use a variety of technologies per service.
- Forcing a microservice architecture to use *only* Spring would be an **anti-pattern**.
- Spring is a fine option, but **microservices ≠ Spring**. (Deeper discussion deferred to another topic.)

---

### Q7. Why do some Spring Data methods return `Iterable` instead of `Collection`?

- `Iterable` is a more abstract contract; the instructor believes the designers simply wanted more abstraction. See §8.3.

---

### Q8. Pagination and filtering?

- Supported by Spring Data, but **out of scope** here — examples exist in the **Spring playlist**.

---

### Q9. Suggestion: a series on testing / building small apps.

- Instructor has no firm plan yet; will decide after finishing this playlist. **Testing** is a good option.

---

## 12. Lecture Summary & Key Takeaways

### Concepts

- [ ] **Spring Data JPA is an abstraction over Hibernate** — it hides boilerplate (`EntityManagerFactory`, `EntityManager`, transaction begin/commit, resource closing) but changes **nothing** about how JPA works.
- [ ] Underneath, there is **always** the **persistence context**, the **`EntityManager`**, and **transaction-boundary flushing**.
- [ ] **Spring Data ≠ Spring Data JPA.** Spring Data also covers **JDBC, R2DBC (reactive)** and NoSQL (**Redis, MongoDB, Elasticsearch, Cassandra, Couchbase, Neo4j**), often in reactive and non-reactive flavors.
- [ ] **Spring Data JPA** → context, `EntityManager`, JPQL, Criteria, entity graphs. **Spring Data JDBC** → no context, native queries only, simpler model.
- [ ] Spring Data JDBC suits **simple relationships** and **bulk-oriented transactions**; reactive stacks need **reactive data access**.
- [ ] **No silver bullet** — choose technology based on trade-offs.
- [ ] **`Session`/`SessionFactory`** are Hibernate-native; **`EntityManager`/`EntityManagerFactory`** wrap them to satisfy the **JPA spec** — prefer the spec types.
- [ ] **`javax` → `jakarta`:** rename after Java EE was open-sourced; Jakarta is now the standard name/future.

### Practical rules

- [ ] **Entities remain identical** — same Jakarta Persistence annotations.
- [ ] A **repository** is just an **interface** extending a Spring Data contract; Spring implements it dynamically at runtime.
- [ ] `Repository<T, ID>` = **marker** (no methods); `CrudRepository` = basic CRUD; `JpaRepository` = JPA-specific extras (e.g., `flush`). Follows the **Interface Segregation Principle**.
- [ ] You can extend `CrudRepository`/`JpaRepository` with an **empty interface** and still get basic operations (`findById`, etc.).
- [ ] Derived-from-method-name queries work but **don't rely on them** → **always use `@Query`** (with JPQL, text blocks for readability).
- [ ] **Never return/accept `null`** where a value may be absent → return **`Optional<T>`**.
- [ ] Multi-value results: **`List` / `Set` / `Collection`** (`Iterable` is just a more abstract contract).
- [ ] **Criteria API** requires injecting the **`EntityManager`** directly; use it **only for dynamic queries**. Don't over-engineer — **minimize code**.
- [ ] Pagination/filtering & deeper Spring Data usage → see the **Spring playlist**.

> **Final Rule of Thumb:** Use frameworks to **reduce boilerplate, not to forget what's behind the scenes.** Understanding the context and `EntityManager` is what separates "writing code" from truly understanding the solution.
