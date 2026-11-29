# Lecture 3 — JPA & Hibernate: Debugging SQL, Schema Generation, `find` vs `getReference`, `refresh`, and ID Generation

> **Where this lecture sits:** Lessons 2 and 3 together cover **all** the operations on the persistence context (`persist`, `find`, `remove`, `merge`, detach, `getReference`, `refresh`). Lesson 3 finishes that list and then starts on **identifier generation**.
> **Next lesson (preview):** more on ID generation (custom *generators*), then `@Embedded` / `@Embeddable` / `@AttributeOverride`, then **relationships**.

---

## Table of Contents

1. [Recap: Minimal JPA Bootstrap & the Persistence Context](#1-recap-minimal-jpa-bootstrap--the-persistence-context)
2. [Provider-Specific Properties (Hibernate)](#2-provider-specific-properties-hibernate)
3. [`hibernate.show_sql` — See What Happens Behind the Scenes](#3-hibernateshow_sql--see-what-happens-behind-the-scenes)
4. [`hibernate.hbm2ddl.auto` — Schema Generation (Tutorials Only!)](#4-hibernatehbm2ddlauto--schema-generation-tutorials-only)
5. [`find` — and Why the Insert Comes *After* the Print](#5-find--and-why-the-insert-comes-after-the-print)
6. [`find` vs `getReference`](#6-find-vs-getreference)
7. [Automatic Dirty Checking (There Is No `update`)](#7-automatic-dirty-checking-there-is-no-update)
8. [`refresh` — Undo Changes in the Context](#8-refresh--undo-changes-in-the-context)
9. [Complete List of Context Operations](#9-complete-list-of-context-operations-covered-in-lessons-23)
10. [Identifier Generation with `@GeneratedValue`](#10-identifier-generation-with-generatedvalue)
11. [Q&A & Key Clarifications](#11-qa--key-clarifications)
12. [Lecture Summary & Key Takeaways](#12-lecture-summary--key-takeaways)

---

## 1. Recap: Minimal JPA Bootstrap & the Persistence Context

Everything done so far (Lesson 1) is the **minimum** needed to talk to a database through JPA:

1. Create an **`EntityManagerFactory`** (this is where the DB connection is configured).
2. From the factory, obtain **`EntityManager`** instances — as many as you need.
3. Open a **transaction**, do work, **commit** (or **rollback**, typically in a `catch` block).

```java
EntityManagerFactory emf = new PersistenceUnitInfoImpl()...; // or created from persistence.xml
// Map<String, String> props = new HashMap<>();   // <-- until now: EMPTY. Today we use it.
EntityManager em = emf.createEntityManager();

try {
    em.getTransaction().begin();

    // ... work with the context (persist / find / remove / merge ...) ...

    em.getTransaction().commit();   // context is mirrored to the DB here (by default)
} catch (Exception e) {
    em.getTransaction().rollback(); // roll back on failure
} finally {
    em.close();
}
```

### Mental model: the Entity Manager is the *manager of the context*

| Concept | Meaning |
|---|---|
| **`EntityManagerFactory`** | Heavyweight, created once. Produces entity managers. |
| **`EntityManager`** | Lightweight. **Creating one creates a persistence context.** Usually **one per use case**. |
| **Persistence context** | The set of entity instances the JPA implementation **knows about and tracks**. Only instances *in the context* are managed. |
| **Mirroring** | At the end of the transaction (on **commit**, not on rollback) the context's state is synchronized to the database. |

> **Note:** In these lessons there are no real "use cases" — the lecture only studies *technically* how JPA works. In a real app you would typically have multiple entity managers, roughly one per use case.

---

## 2. Provider-Specific Properties (Hibernate)

When creating the `EntityManagerFactory`, you can pass a **properties map**. Until now it was empty.

> **Critical caveat — properties are NOT implementation-agnostic.**
> **JPA is a specification; Hibernate is just one implementation** (chosen in this course because it is the most widely used — but not the only one). The properties used below are **Hibernate-specific**. A different JPA provider may use different properties or have no equivalent at all. Always match properties to the provider you use.

The two most important Hibernate properties introduced today:

| Property | Purpose | Safe for production? |
|---|---|---|
| `hibernate.show_sql` | Print every SQL statement Hibernate sends | ✅ Great for debugging (use deliberately / via logging in real apps) |
| `hibernate.hbm2ddl.auto` | Let Hibernate create/drop/update tables from your entity model | ❌ **Tutorials and examples only** |

```java
Map<String, String> props = new HashMap<>();
props.put("hibernate.show_sql", "true");
props.put("hibernate.hbm2ddl.auto", "create"); // none | create | update (tutorial use only)

// Passed when creating the factory (programmatic configuration):
//   ... new PersistenceUnitInfoImpl() ...
//   emf = new HibernatePersistenceProvider().createContainerEntityManagerFactory(puInfo, props);
```

**Where can properties be set?** (as explained in the Q&A)

| Approach | Where properties go |
|---|---|
| **`persistence.xml`** | `<properties>` section of the persistence unit |
| **Programmatic (`PersistenceUnitInfo`)** | The properties map passed when creating the factory |

---

## 3. `hibernate.show_sql` — See What Happens Behind the Scenes

### Why it matters
- It lets you **see the SQL** that Hibernate generates and sends to the DBMS.
- It is **extremely useful in debugging sessions**.
- In previous lessons the SQL was deliberately de-emphasized so you would learn to think in terms of the **context**. Now we re-connect the two worlds.

### First-principles mental model

> **The context is mirrored to the database *through SQL queries*.** You work with objects and the context, but ultimately SQL is what runs. SQL statements are **not necessarily sent at the moment you call the operation** — they may be sent:
> - when the **transaction commits**, or
> - when a **flush** happens (explicit flush of the context), or
> - **during** the transaction (e.g., when a `find` needs data not in the context).

Example: `em.remove(entity)` only **marks** the entity in the context for removal. The `DELETE` is issued **later** (on commit or flush), **not** at the call to `remove`.

### Two mindset shifts

1. **Think in an ORM way, not a JDBC way.** An operation call ≠ a SQL statement being sent right now. Decouple the two in your head.
2. **Still learn SQL — very well.**

> **Common misconception:** *"We use Hibernate so we don't have to learn SQL anymore."* — **Totally wrong.**
> To work well with *any* ORM / persistence-context framework over a relational database, you must know SQL well. The better you know SQL, the better you can tell **when the framework is doing something wrong behind the scenes**.

### Reading the generated SQL
Hibernate auto-generates **strange-looking aliases**, e.g. `e1_0` (older versions: `employee0_`). That's normal — it's how you can recognize a **framework-generated query**. You can copy such a query and run it manually in a SQL client (it works; it only complained in the demo because no database/schema was selected in the client).

---

## 4. `hibernate.hbm2ddl.auto` — Schema Generation (Tutorials Only!)

`hbm2ddl` → **DDL = Data Definition Language** (statements that define structure: `CREATE TABLE`, `DROP TABLE`, `ALTER`, …).

This property lets Hibernate **manipulate the database structure** automatically, based on changes to the **model** (the entity classes).

### Setup in the demo
An empty database and a single entity (`Employee`) — **no table exists yet**:

```java
@Entity
@Table(name = "employees")
public class Employee {

    @Id                         // primary key — mandatory on every entity
    private Integer id;

    @Column(name = "name")      // optional unless the column name differs from the field name
    private String name;

    @Column(name = "address")
    private String address;

    // getters and setters
}
```

### Values of the property

| Value | Behavior |
|---|---|
| **`none`** (default) | Hibernate does nothing to the schema. **This is what production should use.** |
| **`create`** | On startup: **drops** the table if it exists, then **creates** it again → you always start from a clean slate. |
| **`update`** | **Creates** the table only if it doesn't exist; **never drops**; updates the structure if needed. Existing data is preserved. |

(Other values exist, but these are the ones demonstrated.)

### What was demonstrated

1. **`create` on an empty DB** → console shows a `drop table if exists employees` followed by `create table employees (...)`; the table appears in the DB.
2. **Proof that `create` wipes data:** a row was added manually in the SQL client; after re-running the app (still `create`), the table was dropped and recreated → **the row disappeared**.
3. **Switch to `update`** → re-running prints **no** `drop` and **no** `create table` since the table already exists. Data is preserved.

> **Rule of thumb:** `create` = "start from scratch every run" (ideal for examples). `update` = "keep my data between runs".

### Why this is **never** for production

> ⚠️ **Never use `hbm2ddl.auto` in real-world applications.**
> - It is **risky**: you don't control exactly what Hibernate does — you could, for example, **drop a column by mistake**.
> - Real applications need **versioned database migration scripts**, using tools such as **Flyway** or **Liquibase**.
> - With versioned scripts you know **exactly which scripts have been run**, can write **reverse scripts**, and can therefore **roll back a deployment** — which is essential in real systems. Hibernate's auto-DDL gives you none of this.
> - In a real app, write the SQL script **by hand** (don't just generate it from a UI tool such as Workbench).

**Why use it in the course?** To **save time**: with several entities coming up, writing every `CREATE TABLE` manually would waste lecture time. The instructor assumes you already know how to create tables yourself.

---

## 5. `find` — and Why the Insert Comes *After* the Print

### `find` basics
`em.find(Employee.class, 1)` fetches an entity **by primary key** and **adds the instance to the context**. If nothing exists in the DB for that key, it returns **`null`**.

```java
Employee e = em.find(Employee.class, 1);
System.out.println(e);   // null on an empty table — but the SELECT is still issued
```

With `show_sql` enabled you see the `SELECT ... WHERE id = ?` even though the result is `null`.

### Experiment: `persist` followed by `find`

```java
em.getTransaction().begin();

Employee e1 = new Employee();
e1.setId(1);
e1.setName("John");

em.persist(e1);                                   // ① adds e1 to the context (NO insert yet)

Employee found = em.find(Employee.class, 1);      // ② found IN THE CONTEXT → NO select sent
System.out.println(found);                        // ③ prints the employee (not null)

em.getTransaction().commit();                     // ④ INSERT is sent here
```

**Observed console order:** the printed employee appears **before** the `INSERT` statement, and there is **no `SELECT`** at all.

### Why? (the "ORM mindset")

| Step | What really happens |
|---|---|
| `persist` | Only **adds the entity to the context**. It does **not** issue `INSERT`. |
| `find` | **First searches the context.** If the entity is already there, it **doesn't touch the database**. |
| `commit` | The context is mirrored → **now** the `INSERT` is sent. |

> **Key insight:** A JDBC-minded developer expects *"persist → INSERT, then find → SELECT"*. With a context-based framework, you **accept that you don't control exactly which queries are sent or in what order** (depending on the implementation, `persist`-related SQL may be sent earlier or later). You only rely on the **result being the expected one**.

---

## 6. `find` vs `getReference`

> In the transcript the method is spoken as "get reference" — in code it is **`em.getReference(Class<T>, Object primaryKey)`**.

### The experiment

**With `find`** — run it as many times as you like; you **always** see a `SELECT`:

```java
Employee e = em.find(Employee.class, 1);   // SELECT is issued immediately
```

**With `getReference`** — run it: **no query is sent**.

```java
Employee e = em.getReference(Employee.class, 1);   // NO query yet
```

**Now *use* the entity:**

```java
Employee e = em.getReference(Employee.class, 1);
System.out.println(e);       // <-- query "magically" appears NOW
```

### How it works: the Decorator pattern

> `getReference` returns a **"shell"** — a **decorator (proxy)** around the entity. The shell is *ready* to issue the query, but it does so **lazily**: only when the instance is **actually used** (any real access — "whatever you do with that entity"). If it's never used, **the query is never sent**.

### Comparison

| Aspect | `find` | `getReference` |
|---|---|---|
| **When is the DB queried?** | **Immediately** (unless already in context) | **Only when the instance is used** |
| **What you get** | The real entity (or `null` if not found) | A **proxy/shell** (decorator) over the entity |
| **If never used** | Query already wasted | **Query never happens** |
| **Context lookup** | Context first, then DB | Context first; otherwise returns the lazy shell |
| **Typical use** | Default choice when you need the data | Performance optimization when you may *not* need the data |

### When is `getReference` worth it?

> **Rule of thumb:** Use `getReference` only when you **know** (for your specific algorithm) that many references are obtained but only **some will really be used**.
> *Example:* you obtain 100 entity references, but only 1 is ever used → `getReference` saves **99 queries**.

> The instructor stresses this is hard to illustrate with theoretical examples, and deliberately doesn't judge whether such a scenario might indicate a design smell — the point is just *how the two operations behave*.

> **Added note (not stated in the lecture):** Because `getReference` returns a lazy proxy, if the context is closed before you touch it, you may get a lazy-initialization error instead of data (e.g., `LazyInitializationException` in Hibernate). Also, if the row doesn't exist, the failure (`EntityNotFoundException`) shows up at first use rather than at the `getReference` call, whereas `find` simply returns `null`. Verify these behaviors in your own version.

---

## 7. Automatic Dirty Checking (There Is No `update`)

> **There is no `update` operation on the context.**

Any entity **in the context** — whether it got there through `find`, `getReference`, `persist`, or `merge` — is **tracked**. If you change its state (e.g., call a setter), the change is **mirrored to the database automatically when the transaction commits**. Hibernate looks at the context, detects what changed, and issues the needed `UPDATE`.

```java
Employee e1 = em.find(Employee.class, 1);   // name = "John" in DB
e1.setName("Ann");                          // just a setter call — no em.update(...) exists

em.getTransaction().commit();               // UPDATE employees SET name='Ann' ... WHERE id=1
// DB now has "Ann" instead of "John"
```

> **Danger:** this implies that an **accidental modification** of a managed entity (by some complex algorithm, a stray setter) **will be persisted at commit**. That motivates `refresh`.

---

## 8. `refresh` — Undo Changes in the Context

### The problem
Suppose you have a complex algorithm and you're **not sure** whether something has modified a managed entity before a certain line. If it was modified, the change would be written to the DB on commit — which you may **not** want. How do you ensure the entity is back to its DB state *at that line*?

### The solution: `em.refresh(entity)`

```java
Employee e1 = em.find(Employee.class, 1);   // SELECT → name = "Ann"
e1.setName("Daniel");                       // modified in the context
System.out.println(e1.getName());           // "Daniel"

em.refresh(e1);                             // SECOND SELECT: reloads state from the DB
System.out.println(e1.getName());           // "Ann" again

em.getTransaction().commit();               // nothing changed → no UPDATE → DB still "Ann"
```

**Observed behavior:**
1. First `SELECT` brings the employee ("Ann").
2. Name changed to "Daniel" (printed before refresh).
3. `refresh` → **another `SELECT`** is sent and the entity's data is **replaced** with what's in the DB.
4. After refresh the name is "Ann" again; on commit there's **no change to mirror**, so the DB is untouched.

### Mental model

> **`refresh` = "undo" of any changes made in the context since the data was loaded.** It *takes the data as it currently is in the database* and **overwrites** the in-memory entity with it.
> It is somewhat the *opposite* of persisting (the instructor notes "not really" an exact opposite, nor an "update"): data flows **DB → entity**, instead of entity → DB.

> After `refresh`, if **nothing else** changes the entity before the commit, **no change** will reach the database.

---

## 9. Complete List of Context Operations (covered in Lessons 2–3)

| Operation | Lesson | Purpose |
|---|---|---|
| **`persist`** | 2 | Add a new entity instance to the context (INSERT on commit/flush) |
| **`find`** | 2 → 3 | Get by primary key; checks context first, then DB; `null` if absent |
| **`remove`** | 2 | Mark an entity in the context for removal (DELETE later) |
| **`merge`** | 2 | Bring a (detached) instance's state into the context |
| **detach** | 2 | Remove an entity from management (stops being tracked) |
| **`getReference`** | 3 | Lazy proxy / "shell" — query only when used |
| **`refresh`** | 3 | Reload state from DB, discarding in-memory changes |

> The instructor: *"Throughout lesson two and three we managed to go through all of this."*

---

## 10. Identifier Generation with `@GeneratedValue`

### The problem
So far, with just `@Id`, **you must assign the ID yourself** before persisting. JPA can generate it for you via **`@GeneratedValue`**.

There are **two ways** to configure generation:

| Way | Description | Covered |
|---|---|---|
| **Strategy** (`@GeneratedValue(strategy = ...)`) | Use one of the built-in strategies — simplest and very commonly used | **Today** |
| **Generator** | A customizable generator (custom/named sequence, etc.) | **Next lesson** |

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Integer id;
```

### The `GenerationType` options

| Strategy | Mechanism | Works with | Performance |
|---|---|---|---|
| **`AUTO`** | Relies on the **implementation's default** | — | ⚠️ **Not recommended** — be explicit |
| **`IDENTITY`** | DB auto-increments (MySQL `AUTO_INCREMENT`) | DBs with auto-increment columns | Good |
| **`TABLE`** | A helper table stores the last ID | **Literally any** relational DB | **Worst** — avoid |
| **`SEQUENCE`** | A database **sequence** object | DBs that support sequences (e.g., Oracle) | Very good where supported |
| **`UUID`** | Universally unique identifier (newest) | Any (type mapping varies) | Depends — see trade-offs |

> **Best practice:** **Never rely on `AUTO`.** Always choose the generation type **explicitly**, according to the database technology you use — *"not all generation strategies work with all databases."*

> **Note:** The lecture refers to "four" strategies in the *classic* sense (identity, table, sequence, auto) and then adds `UUID` as the new fifth option in the latest Jakarta Persistence version. The lecture treats AUTO as "the default" and discusses `IDENTITY`, `TABLE`, `SEQUENCE`, `UUID` in detail.

---

### 10.1 `GenerationType.IDENTITY`

**Idea:** let the **DBMS generate IDs incrementally**. In MySQL this is **`AUTO_INCREMENT`**.

Demo (with `hbm2ddl.auto=create`, so the table is rebuilt) — the generated DDL now contains `auto_increment` on the ID column:

```sql
create table employees (
    id integer not null auto_increment,   -- <-- added because of IDENTITY
    address varchar(255),
    name varchar(255),
    primary key (id)
) engine=InnoDB;
```

Application code — **no ID is set anymore**:

```java
em.getTransaction().begin();

Employee e = new Employee();
e.setName("John");          // NOTE: no setId(...)
e.setAddress("...");
em.persist(e);              // (instructor first forgot this line in the demo!)

em.getTransaction().commit();
```

**Observed:**
- The `INSERT` **does not include the `id` column** — the DB generates it.
- Run 1 → id = 1; switch property back to `update` (so the table isn't dropped) → run 2 → id = 2; run 3 → id = 3, etc.
- Note: when `create` is used, the old row (previous `id=1`) vanishes because the table is dropped — hence the temporary `null`/exception when `find`-ing `id=1` after re-creating.
- (A momentary "missing row" in the demo was just **stale/cached results in the SQL client**, not a Hibernate problem — a refresh fixed it.)

> **Takeaway:** `IDENTITY` = "allow the DBMS to give you incremental IDs." Very often used (e.g., MySQL), **but not supported by every DBMS**. Check that your DB technology supports it.

---

### 10.2 `GenerationType.TABLE`

**Idea:** Hibernate keeps the "last ID" in a **dedicated table** — by default named **`hibernate_sequences`**.

With `create`, the console shows **two** drop/create pairs: one for `employees`, one for `hibernate_sequences`. Hibernate also **inserts an initial record** (default sequence name, value `0`).

**What happens on persist:**

1. `SELECT next_val FROM hibernate_sequences WHERE sequence_name = 'default' **FOR UPDATE**` → this takes a **pessimistic lock** on the row/table so concurrent transactions are **blocked** from changing it at the same time.
2. `UPDATE hibernate_sequences SET next_val = ...` → stores the next value.
3. `INSERT INTO employees ...` with the ID chosen.

**Observed:** after one insert, the table contains the sequence name `default` with next value **50** — i.e., Hibernate **reserves a block of IDs** (a step / allocation of 50), not one at a time.

> The step can be configured (even to 1), but it's usually **better to use larger steps**: multiple transactions can then pick their next IDs from the already-reserved block, which **improves performance**.

| Pros | Cons |
|---|---|
| Works with **absolutely any relational database** (all RDBMS have tables) | **Probably the worst-performing** strategy |
| | Pessimistic locking on the shared sequence table |

> **Rule of thumb:** *Know* the `TABLE` strategy exists — "it's essential to know everything about the framework" — but also **know when NOT to use something**. The instructor would **probably never use `TABLE`** and suggests you don't either.

---

### 10.3 `GenerationType.SEQUENCE`

**Idea:** use a **database sequence** — a database-level object that generates values according to a specific logic (usually an incrementing number series). Supported by many engines (e.g., **Oracle**).

> **Caveat from the demo:** with MySQL (as recalled by the instructor, who isn't sure — "I might be wrong"), there are no native sequences, so Hibernate **silently falls back to a table** (created under a different name). With a DB that really supports sequences, Hibernate will **truly use a sequence** — "try that with Oracle and you will see."
>
> *Added note:* MySQL itself has no sequence objects (MariaDB does, from 10.3). Behavior in recent Hibernate versions may differ; always check the generated DDL.

**Rule of thumb (choose per technology):**

| Database | Sensible choice |
|---|---|
| **MySQL** | `IDENTITY` |
| **Oracle** (and other sequence-capable DBs) | `SEQUENCE` |
| Any DB, last resort | `TABLE` (avoid) |

> With a **generator** (next lesson) you'll be able to specify **which sequence** to use and how to work with it — part of "customizations."

---

### 10.4 `GenerationType.UUID`

- **New** — arrived with the **latest Jakarta EE / JPA version**. Older tutorials won't show it; previously you needed a **custom generator** (shown next lesson).
- Use the Java type **`java.util.UUID`** for the field (regenerate getter/setter after changing the type).

```java
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;                    // java.util.UUID

// Alternative: store as String to make values readable in a SQL client
// private String id;
```

**Observation in the demo:** with the `UUID` type, MySQL stored the ID as a **binary (BLOB-like)** column, which is unreadable in the client. Switching to `String` makes it visible. A UUID looks like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`.

#### Trade-offs of UUIDs

| Aspect | Details |
|---|---|
| **Performance** | Binary/string data → **indexing on string values is poor** on most DBs. Still **better than strings**, but **worse than numbers**. |
| **Use proper DB types** | Some DBs have a **native UUID type** — use it instead of storing a string, to improve performance. |
| **Huge value space** | Numbers have a **limited range**; UUIDs practically don't overflow — useful for very large data sets (e.g., **banking transactions**). |
| **Security (front-end exposure)** | Sequential IDs are **guessable**: `/employee/1` → someone tries `/employee/2`. If authorization isn't implemented correctly at the app level, you **leak information**. UUIDs are **very hard to guess**, adding a layer of obscurity. |

> **Security caveat:** UUIDs are a *bonus layer*, **not** a replacement for proper authorization.

#### Instructor's practical pattern: **internal ID + external ID**

| Column | Type | Used for |
|---|---|---|
| **Internal ID** | Numeric (e.g., `IDENTITY`) | **Indexing, joins, searching** → keeps the app performant |
| **External ID** | UUID (separate column) | **Front-end / API exposure** → not guessable |

> **Best practice:** Don't expose guessable values (sequential numbers) to the front end. Use a numeric internal ID for performance **and** a separate UUID for external use.

---

### 10.5 Strategy Comparison at a Glance

| Strategy | Generated by | DB support | Performance | Guessable? | Verdict |
|---|---|---|---|---|---|
| `AUTO` | Provider default | Varies | Varies | Varies | ❌ Don't rely on it |
| `IDENTITY` | DBMS auto-increment | Not universal (e.g., MySQL ✅) | Good | Yes | ✅ Good for MySQL |
| `SEQUENCE` | DB sequence | Only DBs with sequences (e.g., Oracle) | Very good | Yes | ✅ Best where available |
| `TABLE` | Helper table + pessimistic lock | **All** relational DBs | **Worst** | Yes | ❌ Avoid; know it exists |
| `UUID` | UUID value | All (type mapping matters) | Slower than numbers | **No** | ✅ For large spaces / front-end exposure |

---

## 11. Q&A & Key Clarifications

**Q1. Can these properties also be added through something like `getProperties()` of a custom persistence class?**
- The instructor hasn't used that approach and **doesn't know every detail** of the framework.
- What he has used: either (a) putting properties in the **map** when creating the factory, or (b) putting them in **`persistence.xml`**. (Lesson 1 showed two ways to create the factory: via `persistence.xml` or via **`PersistenceUnitInfo`**.)
- If you use `persistence.xml`, the properties go there. For a custom persistence-class approach he promised to **review it** — not something he has used.

**Q2. Can I refresh *only* certain fields (e.g., only `name`, not `address`)?**
- The instructor was **not sure**. With plain `refresh`, he's **not aware of a partial refresh**. A viewer pointed at an overload that accepts a **map**; he said he had **never used** it and would **check the specification** and report in the next lesson.
- He also commented that **partially refreshing** is a bit unusual: `refresh` is normally used to refresh **a whole entity**.
- ⇒ **Status: unresolved in the lecture.** (Follow-up for revision: look up the `refresh(entity, properties)` / `refresh(entity, lockMode)` overloads — the properties map there carries **hints**, e.g., timeouts/cache modes, not field selection, as far as I know — verify in the spec.)

**Q3. Why do the `INSERT` and the printed result appear "in the wrong order"?**
- Because `persist` does not issue an insert; it adds to the context. The insert happens on commit. See [Section 5](#5-find--and-why-the-insert-comes-after-the-print).

**Q4. Why was there no row with id=1 after changing to `IDENTITY` and re-running?**
- `hbm2ddl.auto=create` **drops and recreates** the table on each run, wiping existing data.

**Q5. Why did only one employee show after the second insert?**
- A **SQL client (Workbench) caching** issue — refreshing showed both rows (`id=1`, `id=2`). Not a Hibernate problem.

---

## 12. Lecture Summary & Key Takeaways

### ✅ Revision Checklist

**Configuration & debugging**
- [ ] Properties passed to the `EntityManagerFactory` (or set in `persistence.xml`) are **provider-specific** — JPA = spec, Hibernate = one implementation.
- [ ] **`hibernate.show_sql=true`** shows the SQL — use it to understand what happens behind the scenes.
- [ ] SQL is **not** sent when you call an operation; it's sent at **commit / flush / when data is needed**.
- [ ] **Learn SQL well** — an ORM does not replace SQL knowledge.
- [ ] Hibernate-generated queries have **strange aliases** (`e1_0`) — that's normal.

**Schema generation**
- [ ] **`hibernate.hbm2ddl.auto`**: `none` (default / production), `create` (drop + create every run), `update` (create if missing, keep data).
- [ ] **Never use it in production** — use **versioned scripts** (Flyway / Liquibase) so you can track and **roll back** deployments.
- [ ] Use it in tutorials purely to **save time**.

**Context operations**
- [ ] **`find`**: context first, DB second; returns `null` if not found; a just-`persist`ed entity is found **without a SELECT**.
- [ ] **`persist`** doesn't insert immediately → **INSERT happens at commit/flush**.
- [ ] **`getReference`**: returns a **lazy shell (decorator/proxy)**; **no query until the entity is used**.
- [ ] Use `getReference` only when you know many references are fetched but few are used.
- [ ] **No `update` operation** — changes to managed entities are **auto-detected and flushed at commit**.
- [ ] **`refresh`**: reload from DB and overwrite in-memory changes — an **"undo"** since load; no change reaches the DB afterward.
- [ ] All context operations covered: `persist`, `find`, `remove`, `merge`, detach, `getReference`, `refresh`.

**ID generation (`@GeneratedValue`)**
- [ ] Prefer **explicit** strategies — **never rely on `AUTO`**.
- [ ] **`IDENTITY`**: DB auto-increment (MySQL); INSERT omits the ID column; not supported by all DBs.
- [ ] **`TABLE`**: helper table (`hibernate_sequences`), `SELECT ... FOR UPDATE` pessimistic lock, allocation step (e.g., 50) → works on every RDBMS but is the **worst for performance** — avoid.
- [ ] **`SEQUENCE`**: best on DBs that have sequences (e.g., Oracle); may **fall back to a table** when the DB has none (e.g., MySQL).
- [ ] **`UUID`** (new in latest Jakarta Persistence): huge value space, not guessable (good for front-end exposure), but **slower indexing**; use the DB's native UUID type if available.
- [ ] Pattern: **internal numeric ID** (indexing/search) + **external UUID** (front-end).
- [ ] **Choose the generation strategy according to your database technology.**

### 🔜 Coming Next
1. More on ID generation: **custom generators** (e.g., naming a specific sequence).
2. Essential annotations: **`@Embedded`, `@Embeddable`, `@AttributeOverride`**.
3. **Relationships** between entities.

> **One-line summary:** *You work with the context; JPA/Hibernate mirrors it to the database with SQL at commit/flush time. Show the SQL to understand it, never auto-generate schemas in production, and choose ID strategies deliberately per database.*
