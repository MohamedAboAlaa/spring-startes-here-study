# JPA & Hibernate — Lesson 7: Many-to-Many Relationships

> **Scope of this lesson:** modeling `@ManyToMany` (unidirectional and bidirectional), the join table, `mappedBy`, cascading, fetching, plus two clarifications on (1) why `hbm2ddl.auto` is a tutorial-only convenience and (2) persistence unit vs. persistence context.
>
> **Note on conventions:** Sections marked **(Added note)** contain small clarifications beyond what was said in the lecture; everything else reflects the lecture.

---

## Table of Contents

1. [Preliminary Clarifications (from the previous week's questions)](#1-preliminary-clarifications)
2. [Why Many-to-Many Is Special](#2-why-many-to-many-is-special)
3. [The Join Table](#3-the-join-table)
4. [Many-to-Many vs. Two One-to-Many (Design Decision)](#4-many-to-many-vs-two-one-to-many-design-decision)
5. [Real-World Workflow: Tables First, Entities Second](#5-real-world-workflow-tables-first-entities-second)
6. [Schema Used in the Demo](#6-schema-used-in-the-demo)
7. [Unidirectional @ManyToMany](#7-unidirectional-manytomany)
8. [Bidirectional @ManyToMany and `mappedBy`](#8-bidirectional-manytomany-and-mappedby)
9. [Cascading](#9-cascading)
10. [Fetching](#10-fetching)
11. [Q&A and Key Clarifications](#11-qa--key-clarifications)
12. [What Comes Next](#12-what-comes-next-course-roadmap)
13. [Lecture Summary & Key Takeaways](#13-lecture-summary--key-takeaways)

---

## 1. Preliminary Clarifications

### 1.1 Schema generation by Hibernate (`hbm2ddl.auto`)

Throughout the series the instructor uses `hibernate.hbm2ddl.auto = create` so Hibernate generates tables from the entity classes.

**Why it is used in tutorials:** purely to **save time**, so the focus stays on JPA/Hibernate rather than on SQL scripts and table creation.

**Why it is NOT used in real applications:**

- Letting Hibernate alter/create your schema is **not recommended at all** in production.
- In the real world **the tables already exist** before the JPA layer is written. The JPA implementation only has to **match** those tables.
- Consequently you must align your entities with the existing schema:
  - use attribute names that match column names, **or**
  - use annotations (`@Table`, `@Column`, `@JoinColumn`, ...) to map differing names.
- Schema evolution is normally handled by **migration/version-management tools** for SQL scripts, such as **Flyway** or **Liquibase** (the instructor plans separate videos on them; they are not part of this lesson).

> **Rule of Thumb:** *Tutorial:* entities → tables (generated). *Real world:* tables (versioned SQL scripts) → entities written to match.

### 1.2 Persistence Unit vs. Persistence Context

| Concept | What it is | Notes |
|---|---|---|
| **Persistence Unit** | A bundle of **configuration** that lets you create a connection to the database. | Defined either in `META-INF/persistence.xml` (under `resources`) with all required properties, **or** programmatically in code (the approach used throughout this course). Both approaches were shown in lesson 1. |
| **EntityManagerFactory** | Created *from* the persistence unit. | Can be used to create **as many `EntityManager`s as you like**. |
| **EntityManager** | Created from the factory. | **Each `EntityManager` manages its own persistence context.** |
| **Persistence Context** | The **collection of entity instances** you work with during a transaction, which gets synchronized (mapped) to the database at the end. | Multiple entity managers ⇒ multiple, independent contexts. |

```
Persistence Unit (configuration)
        │
        ▼
EntityManagerFactory  ──creates──►  EntityManager #1 ──manages──► Persistence Context #1
                                    EntityManager #2 ──manages──► Persistence Context #2
                                    ...
```

> **Mental model:** the *unit* is **configuration** (how to connect/what to map); the *context* is **runtime state** (the entity instances currently managed within a transaction).

---

## 2. Why Many-to-Many Is Special

The instructor's framing: many-to-many is probably the **most difficult** relationship and the one **most to be avoided** — but you must know it because sooner or later you'll need it.

**Example domain:** `User` and `Group`.

- A user can belong to **multiple groups**.
- A group can contain **multiple users**.
- ⇒ This is a **many-to-many** relationship.

### Many-to-many is the only relationship that does not map directly to a physical (table-level) relationship

| Relationship | Physical implementation | Who is the owner? |
|---|---|---|
| **One-to-One** | Foreign key column in one table or the other. | The table holding the FK. **You choose** which side. |
| **One-to-Many / Many-to-One** | Foreign key column on the **"many"** side. | **Always the "many" side** (no choice). E.g. `Post` 1 — N `Comment`: `Comment` holds the FK ⇒ `Comment` is the owner. |
| **Many-to-Many** | **Cannot** be a direct FK between the two tables (there are "many" on both sides). Needs a **join table**. | Owner exists *at the object level only*; **no physical difference** whichever side owns it. |

> **Key insight:** many-to-many is an **entity (object-level) relationship** only. It never translates 1:1 into a physical relationship — it is *always* decomposed into a join table.

---

## 3. The Join Table

- A **join table** (a.k.a. association/link table) exists purely to relate rows of one table to rows of the other.
- It is **not an entity**: it has **no class** in the code and its rows are **not represented by object instances** in the ORM. It is only a **utility table** used "behind the scenes".
- It is expressed in code only through the **`@JoinTable` annotation** on the owning side.
- **Naming convention:** the two table names joined by an underscore (e.g. `users_groups`).
- **Minimum structure:** one column for the user's ID and one for the group's ID.
- Whether you add a composite primary key or indexes is **irrelevant for the ORM mapping**.
  - In real applications you *will* normally create indexes (important for performance tuning), but that's outside the scope of JPA here.

Physically, the join table forms **two one-to-many relationships**:

```
users (1) ──────< (N) users_groups (N) >────── (1) groups
```

---

## 4. Many-to-Many vs. Two One-to-Many (Design Decision)

A common question: *"Can I make `UserGroup` an entity and use two `@OneToMany`/`@ManyToOne` instead of `@ManyToMany`?"*

Yes — technically you can, because physically the join table *is* two one-to-many relationships. But:

| Approach | When it's appropriate |
|---|---|
| **`@ManyToMany` + `@JoinTable` (join table stays a pure table)** | The join table is **only** a link between the two tables (no extra attributes). Clear from the domain-model viewpoint, easier to understand, **more maintainable** than introducing workarounds. |
| **Two `@OneToMany`/`@ManyToOne` with an intermediate entity** | The in-between thing is a **real entity** (has its own data/meaning). Many-to-many relationships are often "naturally broken" by another entity — in that case prefer multiple one-to-many relationships. |

> **Best practice:** *Avoid* many-to-many complexity **if possible** — i.e., if you genuinely have an in-between entity, model it with two one-to-many relationships. **But** if the join table is just a link table, keep it as a join table and use `@ManyToMany` rather than "doing tricks and splitting here and there where it's not needed".

---

## 5. Real-World Workflow: Tables First, Entities Second

In the demo, the instructor **comments out** the `CREATE TABLE`/`hbm2ddl` generation and creates the tables by hand to emulate real life:

1. The DB schema already exists (normally delivered through Flyway/Liquibase scripts).
2. You write entity classes **according to the tables** — "it's never the other way around" except in tutorials.
3. If table names differ from class names → use **`@Table`**.
4. Verify the primary key is **auto-incrementing** in the DB, then use `@GeneratedValue(strategy = GenerationType.IDENTITY)`.

---

## 6. Schema Used in the Demo

Three tables, but **only two entities**:

```sql
-- Illustrative DDL (the instructor created these by hand; exact types may differ)
CREATE TABLE users (
    id   BIGINT AUTO_INCREMENT PRIMARY KEY,   -- must be self-incrementing for IDENTITY
    name VARCHAR(255)
);

CREATE TABLE `groups` (                        -- table is named "groups"
    id   BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255)
);

-- Join table: NOT an entity, no Java class
CREATE TABLE users_groups (
    user_id  BIGINT NOT NULL,                  -- FK -> users.id
    group_id BIGINT NOT NULL,                  -- FK -> groups.id
    FOREIGN KEY (user_id)  REFERENCES users(id),
    FOREIGN KEY (group_id) REFERENCES `groups`(id)
);
```

> **(Added note)** `GROUP` is a reserved word in SQL, which is why a table called `groups` (and quoting/escaping on some DBs) is used rather than `group`. The entity class is `Group`, mapped to table `groups` via `@Table`.

---

## 7. Unidirectional @ManyToMany

**Setup:** `Group` is the owner and knows its users; `User` knows nothing about groups.

### 7.1 Entities

```java
import jakarta.persistence.*;   // (javax.persistence.* on older versions)

@Entity
@Table(name = "users")          // table name differs from class name -> @Table needed
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String name;

    // getters & setters
}
```

```java
@Entity
@Table(name = "groups")
public class Group {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String name;

    // Owner side: @JoinTable describes the join table
    @ManyToMany
    @JoinTable(
        name = "users_groups",                                   // the join table
        joinColumns        = @JoinColumn(name = "group_id"),     // column referencing THIS entity (Group)
        inverseJoinColumns = @JoinColumn(name = "user_id")       // column referencing the OTHER entity (User)
    )
    private List<User> users;   // Collection, List or Set can be used

    // getters & setters (including for 'users')
}
```

### 7.2 Understanding `@ManyToMany` / `@JoinTable` / `@JoinColumn`

- **There is only one annotation to choose** (`@ManyToMany`) — unlike one-to-many/many-to-one where you must pick the correct side/annotation, so there is little room to make a mistake here.
- `@JoinTable` is the annotation that **provides the info about the join table**:
  - **`name`** — the join table's name.
  - **`joinColumns`** — column(s) in the join table that **reference the current (owning) entity** → it's the **foreign key in the join table that maps this entity**. Here: `group_id`.
  - **`inverseJoinColumns`** — column(s) in the join table that reference the **opposite side** of the relationship. Here: `user_id`. (The instructor notes "inverse" is not the best naming choice, but that's how the specification names it.)
- `@JoinColumn` is the **same annotation** used in one-to-one / many-to-one, **but** here it is used **inside `@JoinTable`**, because the join column does **not** live in the entity's own table. Instead of placing `@JoinColumn` directly on the field, you declare which join table holds it.
- **Collection type:** `Collection`, `List` or `Set` — same as for one-to-many.
- **Whichever side holds `@JoinTable` automatically becomes the owner** of the relationship.
- **Owner choice does not matter physically:** since neither entity table gets a foreign key (the join table holds them), picking `Group` or `User` as owner changes nothing in the database schema — only the Java-level notion of "owner".

> **Reminder (unidirectional vs. bidirectional):**
> - *Unidirectional* → only one side holds the relationship; queries can navigate it only from that side.
> - *Bidirectional* → both sides know each other.

### 7.3 Demo code (no cascading)

```java
EntityManager em = emf.createEntityManager();
em.getTransaction().begin();

User u1 = new User();
u1.setName("User 1");

User u2 = new User();
u2.setName("User 2");

Group g1 = new Group();
g1.setName("Group 1");
g1.setUsers(List.of(u1, u2));      // Group 1 has both users

Group g2 = new Group();
g2.setName("Group 2");
g2.setUsers(List.of(u2));          // Group 2 has only User 2

// No cascade configured -> every instance must be persisted manually (4 calls)
em.persist(u1);
em.persist(u2);
em.persist(g1);
em.persist(g2);

em.getTransaction().commit();      // transaction ends; everything is flushed to the DB
```

> **Gotcha seen live:** the example was started from the previous lesson's skeleton. The new entities (`User`, `Group`) **must be registered in the persistence unit configuration** (the class list), otherwise Hibernate throws an exception because the entity isn't known. (The instructor repeatedly forgets this step.)

### 7.4 Result verification

- `users` table → 2 rows; `groups` table → 2 rows.
- `users_groups` join table contains the links:

| group | users in it |
|---|---|
| Group 1 | User 1, User 2 |
| Group 2 | User 2 only |

This matches expectations ⇒ the **unidirectional** many-to-many works. Also note: **no `CREATE TABLE` statements** appear in the log because `hbm2ddl` generation was disabled.

---

## 8. Bidirectional @ManyToMany and `mappedBy`

Goal: make `User` aware of its groups too.

### 8.1 Add the inverse side to `User`

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String name;

    // INVERSE (non-owning) side: refers to the field name on the owner
    @ManyToMany(mappedBy = "users")      // "users" = attribute name in Group
    private List<Group> groups;          // Collection / List / Set

    // getters & setters
}
```

`Group` stays the owner (it has `@JoinTable`) and is unchanged.

### 8.2 The `mappedBy` rule

> **Rule of Thumb:** in a bidirectional relationship `mappedBy` is **mandatory** and:
> - **`@JoinTable` → on the owning side**
> - **`mappedBy` → on the opposite (inverse) side**, with the value being the **name of the attribute** on the owning entity (here `users`).

### 8.3 Keep both sides consistent in memory

> **Warning:** in a bidirectional relationship you must **correctly and consistently link all instances in the persistence context** — the two sides have to **match exactly**.

```java
// Both sides of the relationship set explicitly
g1.setUsers(List.of(u1, u2));
g2.setUsers(List.of(u2));

u1.setGroups(List.of(g1));         // U1 is in G1
u2.setGroups(List.of(g1, g2));     // U2 is in G1 and G2
```

- To re-run the demo the instructor **truncated all tables** (the join table first, because of foreign keys referencing the other two).
- Result: **identical database content** to the unidirectional version. The only difference is that the relationship is now navigable from **both** sides.

### 8.4 Why bidirectional matters

- It lets you write **queries from either side** — to be covered with **JPQL** in upcoming lessons.
- **Main takeaway:** `@JoinTable` on the owner (with correct mapping of FK columns), `mappedBy` on the inverse side.

### 8.5 Unidirectional vs. Bidirectional — comparison

| Aspect | Unidirectional | Bidirectional |
|---|---|---|
| Which entities know the relationship | Only the owner (`Group`) | Both (`Group` and `User`) |
| Annotations | `@ManyToMany` + `@JoinTable` on owner | `@ManyToMany` + `@JoinTable` on owner **and** `@ManyToMany(mappedBy=...)` on inverse |
| `mappedBy` | Not used | **Mandatory** on the non-owning side |
| Database schema | Same | Same (no physical difference) |
| Query navigation | Only from owner | From either side |
| In-memory maintenance | Set one side | **Must keep both sides in sync** |

---

## 9. Cascading

Cascading is available on **every relationship type** and behaves the same as seen in the previous lessons (one-to-one, many-to-one, one-to-many).

### 9.1 Guidelines

- **Cascading `ALL` is usually not recommended.** Select only the operations you need.
- Online examples often use `CascadeType.ALL` simply out of laziness; in real applications you rarely want all operations.
- Use the **array syntax** to list explicit operations, e.g. only `PERSIST`, or `PERSIST` + `REMOVE`.
- Being explicit is **always less risky**.
- In a **bidirectional** relationship, cascade settings are **independent per side**: cascading `PERSIST` from `Group` → `User` does **not** mean `User` → `Group` cascades too. Be careful, because the required operations can differ between the sides.

### 9.2 Example

```java
@ManyToMany(cascade = { CascadeType.PERSIST, CascadeType.REMOVE })
@JoinTable(
    name = "users_groups",
    joinColumns        = @JoinColumn(name = "group_id"),
    inverseJoinColumns = @JoinColumn(name = "user_id")
)
private List<User> users;
```

With this, **only `PERSIST` and `REMOVE`** are propagated from `Group` to its `users`.

### 9.3 Demo

Tables were truncated and the demo re-run, this time **persisting only the groups**:

```java
// Users are NOT persisted explicitly any more
em.persist(g1);
em.persist(g2);
em.getTransaction().commit();
```

**Observed:** the groups were inserted **and** the users were automatically persisted, along with all the join-table rows ⇒ cascading `PERSIST` works as expected.

> **(Added note)** `CascadeType.REMOVE` on a many-to-many deserves extra care: a `User` can belong to several groups, so removing one `Group` would also try to remove its users — even though they may still belong to other groups. In many-to-many mappings, cascading `PERSIST`/`MERGE` is usually the safer choice. This reinforces the lecture's advice to cascade only what you truly need.

---

## 10. Fetching

> **General rule:** **collections are fetched `LAZY` by default.**

### 10.1 Why LAZY is the sensible default for collections

- A relationship may point to **many** records. If you accidentally set fetching to **EAGER**, loading one entity drags in all related rows ⇒ **memory problems**.
- In practice you **rarely** need an entity together with **all** of its related rows; you usually **filter** them by some condition.

**Instructor's example:** a `Client` ↔ `Product` relationship (things a customer has bought over time in a shop).

- If `Client.products` were **EAGER**, and the DB holds thousands of purchases per client, loading multiple clients would load everything they ever bought ⇒ potential **`OutOfMemoryError`**.
- The application typically only needs a *subset* (e.g. purchases in the last couple of weeks, perhaps for recommendations), because preferences change over time.

> **Rule of Thumb:** **EAGER fetching on collections is very rarely useful.** Your use cases almost always select only a specific subset of related records. Filtering/conditional selection is done via queries (JPQL), which will be covered in the upcoming query lessons ("from simple to complex JPQL queries").

---

## 11. Q&A & Key Clarifications

| Question | Answer / Takeaway |
|---|---|
| *Will we use hbm2ddl table generation in real apps?* | **No.** It's only a tutorial convenience. In reality tables pre-exist (migration tools like Flyway/Liquibase) and entities are written to match them. See §1.1. |
| *What's the difference between persistence unit and persistence context?* | Unit = **configuration** for connecting to the DB (via `persistence.xml` or programmatic). From it you build an `EntityManagerFactory` → many `EntityManager`s → each manages its own **context** (the set of entity instances active during a transaction). See §1.2. |
| *Can I use an entity for the join table with two one-to-many relations instead of many-to-many?* | Yes, physically it's two one-to-many relations, but prefer it only when the join table is a **real entity**. Otherwise keep it a join table + `@ManyToMany`. See §4. |
| *Which side should own a many-to-many?* | Doesn't matter physically (no FK in either entity table). Whichever has `@JoinTable` is the owner. |
| *What definition of ORM was confirmed?* | **ORM** is a technique/methodology that lets you manipulate a relational database using an **object-oriented paradigm**: persistent entities are represented by objects, and the framework — based on how you define/model them — executes the database operations behind the scenes and tries to make them efficient. It can add complexity in places, but often saves a lot of time. |
| *Question about a `@OneToMany` issue in a previous Spring Security marathon video* | Not answered live; the instructor didn't remember the details and took it offline to review. No technical content to record. |

> **Common misconception to avoid:** "The join table is an entity." — **No.** It has no class and no instances; it only appears via `@JoinTable`.

---

## 12. What Comes Next (Course Roadmap)

Covered so far: **defining entities and relationships** (one-to-one, one-to-many/many-to-one, many-to-many).

Upcoming lessons (finishing "modeling your entities"):

1. **Enumerations** in entities (not yet covered).
2. **Embedded objects** in general (so far embedding was only used for composite primary keys).
3. **Inheritance** and **`@MappedSuperclass`**.
4. Possibly a **practical exercise** combining multiple relationship kinds.

Then the next major part: **Queries** — from simple to complex **JPQL**, including conditional selection and querying from either side of relationships.

---

## 13. Lecture Summary & Key Takeaways

- [ ] **Many-to-many never maps directly** to a physical relationship; it always needs a **join table**.
- [ ] The **join table is not an entity**: no class, no instances — it's declared only via **`@JoinTable`** on the owning side.
- [ ] Join table naming convention: the two table names with an underscore (e.g. `users_groups`).
- [ ] **Owner rules recap:** one-to-one → you choose; one-to-many → always the "many" side (holds the FK); many-to-many → owner choice has **no physical effect**.
- [ ] `@JoinTable(name, joinColumns, inverseJoinColumns)`:
  - `joinColumns` → FK column referencing **this** (owner) entity
  - `inverseJoinColumns` → FK column referencing the **other** entity
- [ ] `@JoinColumn` is reused **inside** `@JoinTable` because the column isn't in the entity's own table.
- [ ] Use `Collection` / `List` / `Set` for the many-valued attribute.
- [ ] **Bidirectional:** `@JoinTable` on the owner, **`mappedBy`** (mandatory) on the opposite side, pointing at the owner's attribute name.
- [ ] In bidirectional mappings, **keep both sides of the relationship in sync** in memory.
- [ ] Bidirectional doesn't change the DB; it allows **navigation/queries from both sides**.
- [ ] **Without cascading you must persist every instance manually**; with `cascade = PERSIST`, persisting the owner persists the related entities.
- [ ] **Avoid `CascadeType.ALL`**; list only needed operations; cascade settings are **per side**.
- [ ] **Collections are LAZY by default — keep them lazy**; EAGER on collections risks memory issues and is rarely needed.
- [ ] Prefer **two one-to-many** relationships only if the in-between table is a **real entity**; otherwise `@ManyToMany` is cleaner.
- [ ] **Real world:** tables exist first (Flyway/Liquibase); entities match them. `hbm2ddl.auto` is for tutorials only.
- [ ] **Persistence unit** = configuration; **EntityManagerFactory** → many **EntityManagers** → each has its own **persistence context**.
- [ ] Don't forget to **register new entity classes** in the persistence unit configuration.
- [ ] **Next:** enums, embedded objects, inheritance/`@MappedSuperclass`, then JPQL queries.
