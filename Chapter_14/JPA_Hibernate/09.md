# Lecture 9 — JPQL Fundamentals (Java Persistence Query Language)

> **Series context:** JPA & Hibernate playlist, first lesson of the **querying** section. Earlier lessons covered EntityManager operations (`persist`, `merge`, `remove`, `refresh`, `find`), persistence-context management, and object-model design. This lesson introduces **JPQL**; later lessons cover joins/relationships, inner queries, named queries, native queries, stored procedures, and the Criteria API.

---

## Table of Contents

1. [Why Querying Matters](#1-why-querying-matters)
2. [Prerequisite: SQL Is Non-Negotiable](#2-prerequisite-sql-is-non-negotiable)
3. [Demo Setup: The `Product` Entity](#3-demo-setup-the-product-entity)
4. [Learning in Isolation (Why No Spring Yet)](#4-learning-in-isolation-why-no-spring-yet)
5. [`BigDecimal` vs `double` for Money](#5-bigdecimal-vs-double-for-money)
6. [Executing Queries: `Query` vs `TypedQuery`](#6-executing-queries-query-vs-typedquery)
7. [Your First JPQL Query & the ORM Mindset](#7-your-first-jpql-query--the-orm-mindset)
8. [Inspecting Generated SQL](#8-inspecting-generated-sql)
9. [JPQL Is Not Only SELECT: UPDATE / DELETE / No INSERT](#9-jpql-is-not-only-select-update--delete--no-insert)
10. [WHERE, AND/OR, Parentheses, LIKE](#10-where-andor-parentheses-like)
11. [Named Parameters](#11-named-parameters)
12. [`getResultStream()` and the Filtering Anti-Pattern](#12-getresultstream-and-the-filtering-anti-pattern)
13. [Aggregate & Built-in Functions](#13-aggregate--built-in-functions)
14. [`getSingleResult()` vs `getResultList()`](#14-getsingleresult-vs-getresultlist)
15. [Projections: Selecting Specific Attributes](#15-projections-selecting-specific-attributes)
16. [GROUP BY with Projections](#16-group-by-with-projections)
17. [`getSingleResult()` and `NoResultException`](#17-getsingleresult-and-noresultexception)
18. [Q&A & Key Clarifications](#18-qa--key-clarifications)
19. [What's Next](#19-whats-next)
20. [Lecture Summary & Key Takeaways](#20-lecture-summary--key-takeaways)

---

## 1. Why Querying Matters

- Earlier lessons covered **modeling objects** (the first important skill) — it applies to any app using a JPA implementation (Hibernate), with or without an application framework such as Spring.
- The **second important skill is querying**.
- With frameworks like **Spring Data**, the basic operations (`persist`, `merge`, `remove`, `refresh`, …) are very often **abstracted/hidden** from you. You should still understand them.
- **But you will never escape writing queries.** Hence you must understand deeply how to write them.

**Roadmap for the querying section**

| Topic | Status |
|---|---|
| **JPQL** (string-based queries) | Starting now |
| **Named queries** | Later in this section |
| **Native queries** | Later — and *when* (rarely) they are justified |
| **Stored procedures** | Possibly — compiled at DBMS level, sometimes essential |
| **Criteria queries** | Last, large section |
| **Spring integration** | Very end of the playlist |

> **Definition — JPQL:** *Java Persistence Query Language* — an adaptation of SQL **for objects** (entities) in the context of a JPA implementation.

---

## 2. Prerequisite: SQL Is Non-Negotiable

The instructor assumes you already know **SQL-92 fundamentals** and can write simple SQL queries. Watch this lesson when comfortable with SQL.

**Why SQL still matters even with an ORM:**

- Every operation — `persist`, `refresh`, `merge`, or a JPQL query — **ultimately translates to native SQL** behind the scenes.
- You must understand what the framework generates because the way you write code may:
  - Generate **more queries than needed** (e.g., N+1-type situations).
  - Generate **non-performant queries**.
- Without understanding the generated SQL you **cannot optimize** your solution.
- Applies to **every backend developer**, regardless of language (Java, Python, C#, C++, …). (A pure front-end developer may not need it.)

> **Rule of Thumb:** Using any JPA implementation **does not save you from learning SQL well.** Using abstracting frameworks does not either.

**ORM vs. native SQL stance:** Native SQL is **rarely recommended** in a persistence layer designed as an ORM — but you need to know it to understand what happens behind the scenes.

---

## 3. Demo Setup: The `Product` Entity

### 3.1 Database table (created manually in MySQL Workbench)

No relationships yet (those come next lesson, together with joins and a recap of unidirectional vs. bidirectional relationships).

```sql
-- Simple table; schema name used in the demo: demo
CREATE TABLE product (
    id    INT PRIMARY KEY AUTO_INCREMENT,
    name  VARCHAR(50),
    price DOUBLE            -- the instructor used DOUBLE in the DB; see BigDecimal note in Section 5
);

-- Two demonstrative records
INSERT INTO product (name, price) VALUES ('beer', 5);
INSERT INTO product (name, price) VALUES ('chocolate', 7);

SELECT * FROM product;   -- verify both rows exist
```

> Prices implied by the demo: **beer = 5**, **chocolate = 7** (the instructor says "make it cheap enough" for beer; the later average = 6 example confirms 5 and 7).

### 3.2 Entity class

Because the class has the **same name as the table**, **no `@Table` annotation** is needed.

```java
import jakarta.persistence.*;   // (javax.persistence.* on older versions)
import java.math.BigDecimal;

@Entity
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // DB auto-increment
    private Integer id;

    private String name;

    private BigDecimal price;   // BigDecimal, NOT double (see Section 5)

    // getters / setters ...

    @Override
    public String toString() {
        return "Product{id=" + id + ", name='" + name + "', price=" + price + "}";
    }
}
```

### 3.3 Register the entity in `persistence.xml`

> **Important:** Because this is a **plain Maven project without an application framework**, entities are **not auto-scanned**. You must **manually list the entity** as a managed class in the persistence unit info (programmatic `PersistenceUnitInfo` implementation → `getManagedClassNames()`), otherwise it will not be recognized.

```java
// In the PersistenceUnitInfo implementation used in this series
@Override
public List<String> getManagedClassNames() {
    return List.of("entities.Product");   // add every entity here
}
```

(In `persistence.xml` form, the equivalent is `<class>entities.Product</class>`.)

> With **Spring or another application framework**, you don't have this burden — the framework scans packages and registers entities for you.

---

## 4. Learning in Isolation (Why No Spring Yet)

The project is a **very plain Maven project** with only three dependencies: **Hibernate**, the **JDBC driver**, and the **connection pool**.

> **Best practice — learn technologies in isolation.**
> When you learn something new, isolate it from other technologies. Otherwise you won't know what each dependency does, and you can't tell whether Spring or Hibernate is doing something.

**Common developer misconception:** Many people start with Spring Boot / Spring Data directly and:

- confuse annotations (Hibernate vs. Spring Data vs. Spring),
- believe everything they see "is Spring," not realizing **Spring Boot is a project built on top of the Spring Framework**,
- have **no idea where to debug** when something breaks.

**Plan:** Learn Hibernate/JPA purely → later (end of the playlist) add an application framework and show how the pieces link.

---

## 5. `BigDecimal` vs `double` for Money

| Aspect | `double` / `Double` | `BigDecimal` |
|---|---|---|
| Ease of use | Simple, primitive/wrapper, common in tutorials | More verbose |
| Hibernate mapping | Mapped easily | Mapped easily |
| Precision guarantee | **No** — floating-point errors even in simple addition/subtraction | **Yes** — decimals preserved |
| Suitable for prices / sensitive values | ❌ | ✅ |

> **Rule of Thumb:** For **prices or any decimal-sensitive value**, **never use `double`**. Use `BigDecimal`. Otherwise you may end up hunting a bug caused by a tiny missing amount, which is very hard to find.

*(The instructor's "learn from others' mistakes" advice: it is good to learn from your own mistakes, but better to learn from others'.)*

---

## 6. Executing Queries: `Query` vs `TypedQuery`

Queries are created via `EntityManager#createQuery(...)`. Today the focus is on the **string-based** overloads (first parameter = plain JPQL). Other variants (named queries, native queries, criteria) come later.

### 6.1 The two relevant overloads

| Overload | Returns | Type info? | Usability |
|---|---|---|---|
| `createQuery(String jpql)` | `Query` | **No** — you don't know the result type | You must **map results manually** |
| `createQuery(String jpql, Class<T> resultClass)` | `TypedQuery<T>` | **Yes** — generic type `T` | Results are **mapped automatically** |

- `TypedQuery<T>` **extends** `Query`, which is why code assigning to `Query` also worked in earlier lessons.
- `TypedQuery` applies the generic type to all operations.

> **Best practice:** Prefer `createQuery(jpql, EntityClass.class)` → `TypedQuery`. It's the standard way to query in a plain Hibernate app.

### 6.2 `getResultList()`

The simplest result operation: returns a `List<T>` of all selected records.

- The generic type is known **because you provided the class**.
- If the provided type doesn't match what the query returns → **exception**.

---

## 7. Your First JPQL Query & the ORM Mindset

### 7.1 Code

```java
public class Main {
    public static void main(String[] args) {
        EntityManagerFactory emf = /* build with PersistenceUnitInfo + Hibernate */ null;
        EntityManager em = emf.createEntityManager();

        em.getTransaction().begin();

        // Extracted as a variable because it will be changed repeatedly
        String jpql = "SELECT p FROM Product p";

        TypedQuery<Product> query = em.createQuery(jpql, Product.class);
        List<Product> products = query.getResultList();

        products.forEach(System.out::println);   // requires toString() in Product

        em.getTransaction().commit();
        em.close();
    }
}
```

### 7.2 Native SQL vs JPQL — the key mental shift

| | Native SQL | JPQL |
|---|---|---|
| Query | `SELECT * FROM product` | `SELECT p FROM Product p` |
| Projection | `*` (columns) | `p` — **the alias of the entity instance** |
| `FROM` target | **Table** `product` | **Entity type** `Product` (the *object type* from the context) |
| Meaning | "Fetch all **columns** from table `product`" | "Fetch all **attributes** of the `Product` entity from the **context**" |

> **Critical mental model:** In JPQL, `Product` in the `FROM` clause is **not the table** — it is **the entity (object type)**. You **query the persistence context**, never tables.
>
> Whatever operation you do (`find`, `persist`, `merge`, `refresh`, a query…), you **work with the context**. It is the **framework's duty** to mirror the context to the database when necessary. **Think in terms of context, never in terms of tables.**

The syntax differences between JPQL and SQL exist **precisely because of this ORM way of thinking**.

---

## 8. Inspecting Generated SQL

Enable the **show SQL** property (already configured in the demo); the console then prints the native query Hibernate generated. You can copy it and run it in MySQL Workbench (prefix the table with the schema, e.g. `demo.product`, because the default schema isn't selected there).

**Observations:**

- Hibernate generates **unusual column/table aliases** (e.g., `p1_0.id`) — get used to reading them.
- JPQL and native SQL **look very similar**; once you learn the small differences you can translate easily in either direction.

> **Best practice:** When using a JPA implementation, **always inspect the generated native queries** to confirm they match your expectations. Hibernate is robust, but:
> - you may **misuse** it (we're human),
> - no software is bug-free.
>
> Verify that:
> 1. The **number of queries** isn't excessive.
> 2. The queries **use the indexes** you expect (performance).
> 3. The queries return the correct results (**functional**) *and* are performant (**non-functional**).

---

## 9. JPQL Is Not Only SELECT: UPDATE / DELETE / No INSERT

| Statement | Supported in JPQL? | Notes |
|---|---|---|
| `SELECT` | ✅ | Most used; focus of this lesson |
| `UPDATE` | ✅ | Called **batch updates** |
| `DELETE` | ✅ | Called **batch deletes** |
| `INSERT` | ❌ | **Does not exist in JPQL** |

> **Rule:** There is **no INSERT in JPQL**. To insert, use **`EntityManager#persist`**.

Once you master `SELECT`, `UPDATE`/`DELETE` are simple — from the `WHERE` clause onward they are used the same way. (Covered in more detail later.)

---

## 10. WHERE, AND/OR, Parentheses, LIKE

The `WHERE` (and `ORDER BY`) clauses work the same as in SQL; even joins are very similar to the simple SQL you already know.

### 10.1 Simple WHERE

```java
// Only chocolate (price 7) matches; beer's price is exactly 5, so "> 5" excludes it
String jpql = "SELECT p FROM Product p WHERE p.price > 5";
```

### 10.2 Combining conditions

- Use `AND`, `OR`, and **parentheses** to nest conditions (exactly like SQL).

### 10.3 `LIKE` with wildcards

```jpql
-- contains letter 'a' anywhere
p.name LIKE '%a%'
-- ends with 'a'
p.name LIKE '%a'
-- begins with 'a'
p.name LIKE 'a%'
```

Works precisely like native SQL.

### 10.4 Demonstrating `AND` semantics

Query: price greater than a value **AND** name contains `a`.

| Condition values | Beer (5, "beer") | Chocolate (7, "chocolate") | Result |
|---|---|---|---|
| price > 5, name LIKE `%a%` | price fails | both pass | **chocolate only** |
| price > 3, name LIKE `%a%` | price passes, **name has no 'a'** → fails | both pass | **chocolate only** |

> **Key point:** Because conditions are chained with `AND`, **both must be true**. Even though beer's price (5) > 3, beer doesn't contain "a", so it's excluded.

---

## 11. Named Parameters

Instead of concatenating values into the string, use **named parameters**.

```java
String jpql = """
        SELECT p FROM Product p
        WHERE p.price > :price AND p.name LIKE :name
        """;

TypedQuery<Product> query = em.createQuery(jpql, Product.class);
query.setParameter("price", new BigDecimal("5"));
query.setParameter("name", "%a%");     // wildcards go in the *value*

List<Product> result = query.getResultList();
result.forEach(System.out::println);   // -> chocolate
```

**Rules:**

- Prefix the parameter name with a **colon** (`:price`).
- > **Never put a space between the colon and the name** (`: price` ❌ → won't work). Spaces elsewhere are fine.
- You **must provide values** for **every** parameter, via `setParameter(name, value)` on the query.
- When using `LIKE`, you can include the wildcard operators (`%`) in the parameter value for prefix/suffix/contains matching.

> Under the hood these become **prepared-statement parameters** (protection against SQL injection and better plan caching).

---

## 12. `getResultStream()` and the Filtering Anti-Pattern

Newer Hibernate versions (and the **JPA specification itself**) let you retrieve results as a **Java 8 `Stream`**:

```java
Stream<Product> stream = query.getResultStream();
```

> ### ⚠️ Anti-Pattern — Never filter in Java what the database can filter
> If you find yourself writing `.filter(...)` after `getResultStream()`, **stop and ask**: *"Why didn't I put this in the `WHERE` clause?"*
>
> **Never** select all records and filter them in Java afterwards. Filtering at the **DBMS level** is always better for both **memory** and **CPU**.

**Broader rule:** Most operations you'd do with a stream (filtering, aggregating, counting…) can be done **directly in the query**, and writing them in the query is **always more efficient** than doing them in a stream.

**Acceptable use:** Only when a dependency/API *requires* data as a `Stream`, or for a pure **mapping** step afterwards. The instructor says he would **always avoid** `getResultStream()` unless there's such a reason.

```java
// ❌ BAD — loads everything, filters in memory
query.getResultStream()
     .filter(p -> p.getPrice().compareTo(new BigDecimal("5")) > 0)
     .forEach(System.out::println);

// ✅ GOOD — the database filters
em.createQuery("SELECT p FROM Product p WHERE p.price > 5", Product.class)
  .getResultList();
```

---

## 13. Aggregate & Built-in Functions

JPQL supports arithmetic/aggregate functions: **`AVG`, `SUM`, `MIN`, `MAX`, `COUNT`**, plus others such as `ABS`, `LENGTH`, `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP`, etc.

> **Tip:** If you're unsure which functions are supported, consult the **JPA specification PDF** (shown in lesson 1) — search for the section where all functions are enumerated.

### 13.1 Average

```java
String jpql = "SELECT AVG(p.price) FROM Product p";   // no WHERE → entire table

TypedQuery<Double> query = em.createQuery(jpql, Double.class);
Double avg = query.getSingleResult();     // 1 row, 1 value → getSingleResult
System.out.println(avg);                  // (5 + 7) / 2 = 6.0
```

- `AVG` of numeric values yields a **decimal** type (use `Double`).
- Because the result is **one value** (average of all selected prices), use **`getSingleResult()`**, not `getResultList()`.

### 13.2 Count — and the `ClassCastException` gotcha

```java
String jpql = "SELECT COUNT(p) FROM Product p";

TypedQuery<Long> query = em.createQuery(jpql, Long.class);   // Long, NOT Integer
Long count = query.getSingleResult();     // 2
```

> **Gotcha:** `COUNT` **always returns `Long`**, regardless of how many records there are. Using `Integer` produces a **`ClassCastException`** (the instructor hit this live). Same convention as the Java Streams `count()`.

### 13.3 Homework

Replace `COUNT`/`AVG` with **`SUM`, `MIN`, `MAX`** and observe the generated SQL and results (example code is on the instructor's GitHub).

---

## 14. `getSingleResult()` vs `getResultList()`

| Method | Use when | Return | If nothing found |
|---|---|---|---|
| `getResultList()` | 0..n rows expected | `List<T>` | **Empty list** |
| `getSingleResult()` | Exactly 1 row/value expected (e.g., aggregates) | `T` | **Throws `NoResultException`** (see Section 17) |

---

## 15. Projections: Selecting Specific Attributes

You don't have to select the whole entity. You can select **specific attributes**:

```java
// Select only name and price (no id)
String jpql = "SELECT p.name, p.price FROM Product p";

// No single entity type fits → use Object[]
TypedQuery<Object[]> query = em.createQuery(jpql, Object[].class);

for (Object[] row : query.getResultList()) {
    String name = (String) row[0];       // first selected attribute
    BigDecimal price = (BigDecimal) row[1];  // second selected attribute
    System.out.println(name + " -> " + price);
}
```

**Key points:**

- The result can no longer be mapped to `Product` (it's not a full entity) → results come back as **`Object[]`**; you need to **know the types** and positions yourself.
- Check the generated SQL: only `name` and `price` are selected — **not the `id`** (which *is* selected when you `SELECT p`).
- There are other ways to map such results (covered later), e.g., a map or DTO.

**When is this useful?**

- Usually not very common, but valuable when you want to **skip a relationship** or something defined as **eagerly fetched** that is **critical for performance**.
- When selecting from **multiple tables/entities** you can pull attributes from several entities (next lesson).

---

## 16. GROUP BY with Projections

You can mix attributes and aggregate functions, using `GROUP BY` exactly like SQL.

```java
// Java text blocks (Java 15+) make multi-line JPQL readable
String jpql = """
        SELECT p.name, AVG(p.price)
        FROM Product p
        GROUP BY p.name
        """;

TypedQuery<Object[]> query = em.createQuery(jpql, Object[].class);
query.getResultList().forEach(r -> System.out.println(r[0] + " -> " + r[1]));
```

> **Rule (same as SQL):** Every non-aggregated attribute in the select list must appear in `GROUP BY`.

**Demo with extra data:** insert a second beer.

```sql
INSERT INTO product (name, price) VALUES ('beer', 7);
```

| name | Records | Average |
|---|---|---|
| beer | 5 and 7 | **6** ((5+7)/2) |
| chocolate | 7 | **7** (only record) |

> The point of this example is **syntax**, not the result — more complicated queries come in later lessons.

---

## 17. `getSingleResult()` and `NoResultException`

```java
String jpql = "SELECT p FROM Product p WHERE p.name LIKE 'candy'";  // no candy exists
TypedQuery<Product> query = em.createQuery(jpql, Product.class);

Product p = query.getSingleResult();   // 💥 throws NoResultException
```

**Behavior to remember:**

- `getSingleResult()` does **not** return `null` and does **not** return `Optional`.
- If the query returns nothing → it **throws `jakarta.persistence.NoResultException`**. This is **by design**, not a bug.
- `NoResultException` is a **runtime (unchecked) exception**.

> **Best practice:** If a query **might** return nothing, wrap `getSingleResult()` in a **try/catch** and handle the "not found" case.
> If you are **certain** a result exists (e.g., aggregates like `AVG`/`COUNT` always return a row), you don't need to catch it.

```java
Product product;
try {
    product = em.createQuery("SELECT p FROM Product p WHERE p.name LIKE 'candy'", Product.class)
                .getSingleResult();
} catch (NoResultException e) {
    product = null;                         // or handle however your use case requires
}

// Pattern the instructor has seen used: convert to Optional
Optional<Product> opt;
try {
    opt = Optional.of(em.createQuery(jpql, Product.class).getSingleResult());
} catch (NoResultException e) {
    opt = Optional.empty();
}

opt.ifPresentOrElse(
    System.out::println,
    () -> System.out.println("No product")
);
```

> **Related caveat (standard JPA behavior):** `getSingleResult()` also throws **`NonUniqueResultException`** if more than one row matches — use it only when you truly expect a single row.

---

## 18. Q&A & Key Clarifications

### Q: "Will you provide logging examples that show bind variable values?"
- Yes, to see parameter values you add **one more logging property** (the instructor didn't recall the exact name).
- Even then, you will **not** see the full native query with values inlined: Hibernate uses a **`PreparedStatement`**, so logs show the **prepared statement followed by the values of each parameter**.
- To see the **complete executed query**, use **SQL profiling tools** — covered in other videos on the channel; may become part of this playlist later.

### Q: "Will there be a video on JPA services / repository structure?"
- Only **at the very end**. Priority now: **Hibernate and JPA itself**, not architecture/design. First be sure you know the framework well, *then* decide how to structure code. Logging, app structure, and Spring integration come last.

### Q: "Why don't you make a *Sprint* / marathon…?" (Zero-to-Hero idea)
- Instructor may do a full-day "zero to hero" marathon session after finishing the playlist.

### Q: "What is the difference between `JdbcTemplate` and Hibernate? `JdbcTemplate` gives me what I need."
- Already answered in **Lesson 1** — review it for why you'd use an **ORM like Hibernate instead of JDBC template**.

### Q: "Multiple client applications with one back end — should I use Hibernate or MyBatis?"
- Don't choose purely by architecture. Both are good frameworks covering **similar use cases**.
- Choose by **team experience**: Which does your team know better? Which will be **easier to hire for** in the future?

### Q: "Will there be a topic on dirty reads / repeatable read?"
- Yes, eventually. Already covered in the **Spring Framework playlist** (videos on **transaction isolation** and how it affects **data consistency**).

---

## 19. What's Next

- **Relationships and joins between entities** (analogies with SQL table joins).
- **Inner queries** / subqueries.
- More **complex real-world queries**, typically spanning **multiple tables**.
- Later: named queries, native queries (and the rare cases they are justified), stored procedures, Criteria API.

---

## 20. Lecture Summary & Key Takeaways

### ✅ Conceptual
- [ ] **JPQL = SQL adapted for entities**; it queries the **persistence context**, not tables.
- [ ] `FROM Product p` refers to the **entity type**, not the table `product`.
- [ ] `SELECT p ...` projects **entity attributes** (via the alias), not `*`.
- [ ] ORM doesn't remove the need for SQL knowledge — **learn SQL well**; every JPA operation becomes native SQL.
- [ ] **Learn technologies in isolation** (Hibernate before Spring) so you know what each layer does.

### ✅ API
- [ ] Use `createQuery(jpql, Entity.class)` → **`TypedQuery<T>`** (extends `Query`) rather than the untyped overload.
- [ ] `getResultList()` → `List<T>` (empty if none).
- [ ] `getSingleResult()` → single value; **throws `NoResultException`** if none (and `NonUniqueResultException` if >1).
- [ ] `getResultStream()` exists, but **avoid it** — don't filter in Java what the DB can filter.
- [ ] Use **named parameters** (`:name`, **no space** after the colon) + `setParameter(...)`; provide **all** values.

### ✅ JPQL Features
- [ ] `WHERE`, `AND`/`OR`, parentheses, `LIKE` (`%x%`, `x%`, `%x`), `ORDER BY` work as in SQL.
- [ ] **UPDATE** and **DELETE** are supported (batch operations); **INSERT is not** → use `persist`.
- [ ] Aggregate functions: `AVG`, `SUM`, `MIN`, `MAX`, `COUNT` (see the JPA spec for the full list).
- [ ] **`COUNT` returns `Long`** → using `Integer` causes `ClassCastException`.
- [ ] Select specific attributes → result is **`Object[]`**; `id` is not included unless selected.
- [ ] `GROUP BY` works like SQL; select-list non-aggregates must be grouped.
- [ ] Java **text blocks** (Java 15+) make multi-line JPQL readable.

### ✅ Best Practices & Warnings
- [ ] Use **`BigDecimal`** (not `double`) for prices/decimal-sensitive data.
- [ ] **Always inspect the generated SQL** (show SQL): check query count, index use, and correctness.
- [ ] To see bind values, add the extra logging property; to see the full executed query, use **SQL profiling**.
- [ ] Plain-Java (no framework) setups need entities **registered manually** (managed class names); Spring scans automatically.
- [ ] Wrap `getSingleResult()` in **try/catch** when a result might not exist.
- [ ] Choose frameworks (Hibernate vs. MyBatis) by **team experience**, not just architecture.

### 📝 Homework
- Replace `COUNT`/`AVG` in the examples with `SUM`, `MIN`, `MAX` and verify the generated SQL and results.
