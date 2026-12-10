# Lecture 06 — One-to-Many Relationships in JPA / Hibernate

> **Context:** Continuation of the JPA series. Lesson 5 covered `@OneToOne`. This lesson covers `@OneToMany` / `@ManyToOne` (unidirectional from both sides, and bidirectional), cascading, fetch types, and a long Q&A. **Next lesson:** `@ManyToMany`.

---

## Table of Contents

1. [Mental Model: Think in ORM, Not JDBC](#1-mental-model-think-in-orm-not-jdbc)
2. [The Example Domain: Post and Comment](#2-the-example-domain-post-and-comment)
3. [Three Ways to Model One-to-Many](#3-three-ways-to-model-one-to-many)
4. [Choosing the Right Annotation (the "start from your class" trick)](#4-choosing-the-right-annotation)
5. [Demo Setup: Main Class, `persistence.xml`, and `hbm2ddl`](#5-demo-setup)
6. [Way 1: Unidirectional from the Comment (Owner) Side](#6-way-1-unidirectional-from-the-comment-owner-side)
7. [Customizing the FK with `@JoinColumn` (and `@Column` vs `@JoinColumn`)](#7-customizing-the-fk-with-joincolumn)
8. [Way 2: Unidirectional from the Post (Non-Owner) Side](#8-way-2-unidirectional-from-the-post-non-owner-side)
9. [Way 3: Bidirectional Relationship and `mappedBy`](#9-way-3-bidirectional-relationship-and-mappedby)
10. [Ownership Rules Cheat-Sheet](#10-ownership-rules-cheat-sheet)
11. [Cascading](#11-cascading)
12. [Fetch Types (Eager vs Lazy)](#12-fetch-types)
13. [Other Attributes: `targetEntity`, `orphanRemoval`](#13-other-attributes)
14. [Q&A & Key Clarifications](#14-qa--key-clarifications)
15. [Lecture Summary & Key Takeaways](#15-lecture-summary--key-takeaways)

---

## 1. Mental Model: Think in ORM, Not JDBC

> **Rule of Thumb:** When working with JPA (or any ORM), **model objects, not tables and IDs**. Relationships are expressed **between objects**, never by manually holding a foreign-key ID value in a field.

Key points:

- Prerequisites for the course were basic SQL and some JDBC, but with JPA you must **shift your mindset** to object-relational thinking.
- Relationships in the database **do not always** appear as relationships between entities:
  - **One-to-one:** can be a relationship between two entities *or* can be modeled as a second table that is mapped into only **one** entity (no entity relationship at all).
  - **One-to-many / many-to-one:** usually **do** reflect as relationships between objects.
  - **Exception — many-to-many:** behind the scenes the DB has **two one-to-many relationships** (via a join table), but in JPA it is mapped as a **single `@ManyToMany`**, *not* as two `@OneToMany`. (Covered next lesson.)

---

## 2. The Example Domain: Post and Comment

A social-media scenario:

- A **Post** can have **many** Comments.
- A **Comment** belongs to **exactly one** Post.

→ This is a classic **one-to-many** (from Post's view) / **many-to-one** (from Comment's view) relationship. One side is characterized by *one* entity, the other by *multiple* entities.

### Entities (no relationship yet)

```java
@Entity
public class Post {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String title;
    private String content;

    // getters and setters
}
```

```java
@Entity
public class Comment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String content;

    // getters and setters
}
```

---

## 3. Three Ways to Model One-to-Many

Just like one-to-one, you can choose directionality — but with one-to-many there are **three** choices:

| # | Approach | Where the relationship is declared | Who "knows" the other side |
|---|----------|------------------------------------|-----------------------------|
| 1 | **Unidirectional from Comment** | `Comment` has a `Post` field (`@ManyToOne`) | Only `Comment` knows `Post` |
| 2 | **Unidirectional from Post** | `Post` has a `List<Comment>` (`@OneToMany`) | Only `Post` knows its `Comment`s |
| 3 | **Bidirectional** | Both sides | Each side knows the other |

> **Important difference vs. one-to-one:** In `@OneToOne` you could **choose** which side owns the foreign key. In one-to-many **you cannot choose** — the owner is **always the "many" side** (`Comment`).

### Why the owner must be the "many" side (first principles)

- A foreign key is a **single column storing a single value**.
- A `Comment` row can store **one** `post_id` ✅
- A `Post` row **cannot** store *multiple* comment IDs in one column ❌
- Therefore the FK lives in the **`comment`** table. The entity that holds the FK is the **owner** of the relationship.

---

## 4. Choosing the Right Annotation

With `@OneToOne` there was only one annotation to remember. With one-to-many you have **two**: `@OneToMany` and `@ManyToOne`.

> **Rule of Thumb (the trick):** **Always start from the class you are in** and read the relationship "from here to there".
>
> - In `Comment`: "**Many** comments → **one** post" → `@ManyToOne`
> - In `Post`: "**One** post → **many** comments" → `@OneToMany`

Additional rules:

- `@OneToMany` must be placed on a **collection** (`Collection`, `List`, or `Set`). The IDE will reject it on a single object.
- `@ManyToOne` is placed on a **single object** reference.
- A smart IDE will refuse the wrong annotation, but **don't rely on the IDE** — in a **technical interview or certification exam** you won't have one, so understand the logic.

---

## 5. Demo Setup

### Main class (demo only)

The instructor uses `hibernate.hbm2ddl.auto` so Hibernate creates the tables automatically:

```xml
<!-- persistence.xml (excerpt) -->
<property name="hibernate.hbm2ddl.auto" value="create"/>
```

> ⚠️ **Critical Warning — Never use `hbm2ddl.auto` in real applications.**
> It is used **only in examples to save time**. In real apps:
> - Never let Hibernate/JPA manage your DDL (create tables, drop columns, add indexes, set foreign keys, etc.).
> - Every schema change must be **versioned** and you must know **the exact order** in which scripts ran.
> - Use a migration tool such as **Flyway** or **Liquibase**.
> - Real-world workflow: **create tables first, then map your objects onto the existing tables** — never the other way around.

### Registering entities

Because this is a plain **Maven + Hibernate** project (not Spring), you must **explicitly list entity classes** in `persistence.xml`. (With Spring this comes out of the box.) Forgetting this produces a large exception on the first run.

```xml
<persistence-unit name="my-persistence-unit">
    <class>entities.Post</class>
    <class>entities.Comment</class>
    <!-- remove entities from previous lessons that are no longer used -->
    ...
</persistence-unit>
```

> Tip from the demo: after adding classes the first run may still fail due to stale compilation; running again works.

### Demo code skeleton

```java
EntityManagerFactory emf = Persistence.createEntityManagerFactory("my-persistence-unit");
EntityManager em = emf.createEntityManager();

em.getTransaction().begin();

Post p = new Post();
p.setTitle("Post 1");
p.setContent("Some description for the post");

Comment c1 = new Comment();
c1.setContent("Content for the comment");

c1.setPost(p);          // link the comment to its post

em.persist(p);          // no cascade configured -> persist BOTH manually
em.persist(c1);

em.getTransaction().commit();
```

> **Note:** Even though `Post` is related to `Comment`, **without a cascade setting** you must `persist()` **each entity explicitly**. Nothing cascades by default.

---

## 6. Way 1: Unidirectional from the Comment (Owner) Side

The **simplest** approach, and the one the instructor started with.

```java
@Entity
public class Comment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String content;

    @ManyToOne            // many comments -> one post
    private Post post;

    // getters and setters (including getPost / setPost)
}
```

### Resulting schema

- Two tables are created: `post` and `comment`.
- The `comment` table has a **foreign key column `post_id`** referencing `post.id`.
- Default FK column name = **`<entity/field name>_<primary key name>`** → `post_id` (defined by the JPA **specification**, so all implementations behave the same).

```text
post(id, title, content)
comment(id, content, post_id  -> FK to post.id)
```

Characteristics of unidirectional relationships:

- You can only **navigate / write queries from this side** (`Comment` → `Post`). `Post` has no idea it is related to comments.
- Being on the owner side, **there is nothing to worry about** — everything just works, and you can use `@JoinColumn` freely.

---

## 7. Customizing the FK with `@JoinColumn`

Override the default FK column name (`post_id`) on the **owner** side:

```java
@ManyToOne
@JoinColumn(name = "post")   // FK column is now named "post" instead of "post_id"
private Post post;
```

After dropping tables and re-running, the schema is identical **except** the FK column is now named `post`.

### `@Column` vs `@JoinColumn`

| Annotation | Used on | Purpose |
|-----------|---------|---------|
| `@Column` | A **regular attribute** (non-relationship), e.g. `content` | Customize an ordinary column |
| `@JoinColumn` | A **relationship** attribute on the **owner side** (where the FK lives) | Customize the FK column |

> **Rule of Thumb:** Never confuse them. `@Column` → plain data. `@JoinColumn` → relationship / foreign key.

---

## 8. Way 2: Unidirectional from the Post (Non-Owner) Side

"A little trickier." Here the relationship is declared only in `Post`, which is the **opposite side of ownership**.

### ❌ The naive (wrong) version

```java
@Entity
public class Post {
    // ...
    @OneToMany                  // one post -> many comments
    private List<Comment> comments;
}
```

Demo: set `p.setComments(List.of(c1))` and run.

**What happens — a surprise:** you get **three tables** — `post`, `comment`, **and a join table** (e.g. `post_comment`).

**Why?** Hibernate/JPA implementations:
- Know there is a relationship between `Post` and `Comment`.
- Know which instances relate (you put them in the list).
- But **don't know how to create the foreign key**, because you declared the relationship from the **opposite side of the ownership** and gave no hint where the FK should go.
- So as a fallback they create a **separate join table** to hold the relationship — the structure normally associated with a **many-to-many** (even though semantically it's one-to-many).

> ⚠️ **Warning:** In the real world, **never** write a unidirectional `@OneToMany` from the non-owner side **without** specifying `@JoinColumn`. You will end up with an unwanted join table.

### ✅ The correct version — add `@JoinColumn`

```java
@Entity
public class Post {
    // ...
    @OneToMany
    @JoinColumn(name = "post")   // tells JPA: put the FK in the COMMENT table, column "post"
    private List<Comment> comments;
}
```

Result: **no join table**; the FK column is created in `comment`. The anomaly is fixed.

> **Exception to remember:** This is (to the best of the instructor's knowledge) the **only place** where `@JoinColumn` is placed on the **non-owner** side. In all other cases, `@JoinColumn` belongs to the **owner** side. It only happens for **`@OneToMany`**.

---

## 9. Way 3: Bidirectional Relationship and `mappedBy`

A relationship is **bidirectional** when both sides know about each other.

```java
@Entity
public class Post {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String title;
    private String content;

    @OneToMany(mappedBy = "post")     // "post" = name of the attribute in Comment
    private List<Comment> comments;

    // getters and setters
}
```

```java
@Entity
public class Comment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String content;

    @ManyToOne
    @JoinColumn(name = "post")        // optional: rename FK column (owner side)
    private Post post;

    // getters and setters
}
```

### The `mappedBy` rule

> **Rule of Thumb (applies to one-to-one, one-to-many, many-to-many):**
> In a **bidirectional** relationship you **always** use `mappedBy` on the **opposite side of the ownership**, with the value being **the name of the attribute on the owning side**.
>
> - `mappedBy` → **always on the NON-owner side**
> - `@JoinColumn` → **always on the OWNER side** (the one holding the FK)

Here: `Post.comments` is `mappedBy = "post"`, which refers to `Comment.post`.

### Set both sides of the relationship in code

```java
Post p = new Post();
Comment c1 = new Comment();
Comment c2 = new Comment();

// Link BOTH directions
c1.setPost(p);
c2.setPost(p);
p.setComments(List.of(c1, c2));
```

> ⚠️ **Warning:** In a bidirectional relationship you must **set the relationship correctly on both sides** in the object graph. If you set only one side it *sometimes* works, but **the JPA implementation does not guarantee it**. Always keep both sides in sync in the persistence context.

The resulting tables are the same as in the unidirectional-from-Comment case.

---

## 10. Ownership Rules Cheat-Sheet

> **Owner of the relationship = the side that holds the foreign key.**

| Situation | Who owns the FK? | Annotations |
|-----------|------------------|-------------|
| `@OneToOne` | **Your choice** — either side | `@JoinColumn` on owner; `mappedBy` on other (if bidirectional) |
| `@OneToMany` / `@ManyToOne` | **Always the "many" side** (`Comment`) | `@ManyToOne` (+ optional `@JoinColumn`) on owner |
| Unidirectional, declared on owner | Owner | `@ManyToOne`, optionally `@JoinColumn` — no problem |
| Unidirectional, declared on **non-owner** | Still the many side | `@OneToMany` **+ mandatory `@JoinColumn`** (otherwise a join table appears) |
| Bidirectional | Many side | Owner: `@ManyToOne` (+ opt. `@JoinColumn`). Non-owner: `@OneToMany(mappedBy = "...")` |

**Memory aids from the lecture:**
- `mappedBy` is always on the **opposite** side of the owner; `@JoinColumn` is always on the **owner**.
- You cannot put the FK on the "one" side because one column can't hold multiple values.

---

## 11. Cascading

Cascading lets an operation on a parent automatically apply to its related children.

- Works from **either** side, for `@OneToMany`, `@ManyToOne`, and `@ManyToMany`.
- **Nothing cascades by default.** You must declare it explicitly.
- Cascade types correspond to the **`EntityManager` operations** from the first lessons: `PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, (and `DETACH`, `ALL`).

### Example: cascading `PERSIST` from Post to Comments

```java
@OneToMany(mappedBy = "post", cascade = CascadeType.PERSIST)
private List<Comment> comments;
```

```java
Post p = new Post();
Comment c1 = new Comment();
Comment c2 = new Comment();

c1.setPost(p);
c2.setPost(p);
p.setComments(List.of(c1, c2));   // both sides linked correctly

em.persist(p);                    // ONLY the post is persisted explicitly
// c1 and c2 are persisted automatically thanks to cascade PERSIST
```

Result: the post **and** both comments are inserted, because `PERSIST` cascaded to every element in the list and they were added to the persistence context; at commit they were flushed to the DB.

### Multiple cascade types

Use array syntax:

```java
@OneToMany(mappedBy = "post", cascade = { CascadeType.PERSIST, CascadeType.MERGE })
private List<Comment> comments;
```

### Best practices

> **Best Practice:** Cascade **only what you need**. **Avoid `CascadeType.ALL` in real applications.**
>
> - `ALL` means *every* `EntityManager` operation is cascaded.
> - Someone later may operate on an instance **without realizing** the operation propagates → **subtle bugs** (the instructor says he has seen this happen).
> - `ALL` is fine in tutorials/demos — **not** in the real world.

### Each side has its own, independent cascade logic

In a bidirectional relationship:

- Cascade on `Post.comments` affects **Post → Comments** operations only.
- Cascade on `Comment.post` (if declared) affects **Comment → Post** operations only.
- They can be **different** from one another.

Example danger: if `Comment.post` cascaded `REMOVE`, deleting a comment would **delete the post**, and then depending on config, possibly the **other comments** too — or **fail with an error** if orphans aren't permitted (the other comments couldn't be deleted).

> **Rule of Thumb:** Always know **which side** you operate from and **exactly which operations** will cascade from it.

---

## 12. Fetch Types

### Defaults

| Annotation | Points to | Default fetch |
|-----------|-----------|---------------|
| `@ManyToOne` | A single object (not a collection) | **EAGER** |
| `@OneToMany` | A collection (`Collection` / `List` / `Set`) | **LAZY** |

### `@ManyToOne` (single object) — EAGER by default

- Loading a `Comment` **automatically loads its `Post`** details.
- You *can* set `fetch = FetchType.LAZY`, but it's **rarely done**:
  - With LAZY, loading a `Comment` omits the `Post`; if you later need the post, the provider fires **another query**.
  - You now have **two queries** instead of one — often **less performant** than the default eager join.
  - Only consider LAZY if you really never need the post details.

```java
@ManyToOne(fetch = FetchType.LAZY)   // rarely beneficial
private Post post;
```

### `@OneToMany` (collection) — LAZY by default

- You can use `Collection`, `List`, or `Set` (use `Set` if you know values are unique). All work with `@OneToMany`.
- LAZY makes sense: a post may have **many** comments, and you often don't need all of them.
- **Recommendation:** write a **specific query** to fetch only the data you need. Eagerly loading large collections risks **high memory usage and `OutOfMemoryError`**.

> ⚠️ **Warning:** You *can* switch a collection to `EAGER`, but treat it as a **corner case**. Make sure you don't fetch too many instances.
>
> *Possible legitimate example:* **User ↔ Roles** in authentication — whenever you load a user you almost always need the roles, so eager may make sense there.

> **Rule of Thumb:** Collections → keep **LAZY**. Single-valued associations → keep the default **EAGER** unless you have a strong reason.

---

## 13. Other Attributes

| Attribute | Meaning / Note |
|-----------|----------------|
| `targetEntity` | Very old; used when the generic type isn't specified on a collection. Seen only in **very old code** today. Similar to the one-to-one discussion. |
| `orphanRemoval` | Controls whether one side of the relationship may be removed **without** the other. The leftover side is called an **orphan** (e.g., deleting a post while its comments remain). Covered in more depth at another time. |

---

## 14. Q&A & Key Clarifications

### Q: "I thought the owner is the side annotated with `@OneToMany` — a post has many comments, so isn't the post the owner?"

**A:** No. The **owner is the side with the foreign key**.
- `mappedBy` is always on the **opposite** side of the owner (which is why it appears on `@OneToMany`).
- `@JoinColumn` is always on the **owner**.
- In **one-to-one** you choose which side holds the FK; in **one-to-many** it is **always the "many" side**, since a "one" side can't store multiple values in a single column.

### Q: "How do I save an entity with such a relationship / FK?"

**A:** Use `persist()` as in the demo. Depending on whether the relationship is uni- or bidirectional, **set the relationship correctly first**, then persist. If you haven't configured **cascade**, you must manually perform `persist` (or any other operation) on each entity — nothing cascades by default.

### Q: "What's the difference between cascade types?"

**A:** Cascading means **applying an `EntityManager` operation to the children**. Each cascade type maps to an operation (`PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, …). You either call the operation manually on every entity or cascade it from the parent. **Don't use `ALL`** in real code — be specific.

### Q: "Is it good practice to cascade on both sides?"

**A:** No inherent problem. Sometimes you need different behavior from each side. Just be **very careful** about exactly what you cascade and from where, because each configuration creates specific behavior.

### Q: "Can I have multiple cascade types?"

**A:** Yes — use an array: `cascade = { CascadeType.PERSIST, CascadeType.MERGE }`.

### Q: "Does the generated join table have its own ID or a composite key?"

**A:** *(Instructor was not 100% sure)* — his belief is that the auto-generated join table has **no primary key at all**, which is perfectly legal in relational databases. This was not verified live.

### Q: "If the join table has no primary key, can I add one?"

**A:**
- Yes, you can add one (and indexes) by writing your own **migration script**; the ORM **won't care**.
- From an ORM perspective **the join table essentially doesn't exist** — it works behind the scenes. The only way to reference one in JPA is the **`@JoinTable`** annotation (next lesson, many-to-many).
- Having a PK or not doesn't change how the objects relate in the persistence context. An **index** may help the queries generated behind the scenes, but otherwise it's not essential.
- Join tables might have composite keys, or no key at all — it varies.
- Remember: in real apps you **never** let Hibernate generate tables; you write scripts (Flyway/Liquibase).

### Q: "Can I manually create a join table and map it with a composite-key class?"

**A:** Technically possible, but **don't model a join table as an entity**.

> **Anti-pattern:** Representing a join table as an `@Entity`. Think ORM: a **join table is not an entity**. It's a mechanism that realizes a relationship. Treating it as an entity is a common mistake from developers who don't think in ORM terms.

### Q: "When does JPA create a join table?"

**A:** Whenever it needs to relate two instances and has **no other way** to do so (e.g., a unidirectional `@OneToMany` without `@JoinColumn`, or `@ManyToMany`). Also: *when* Hibernate creates tables doesn't matter — it's irrelevant for real apps because **you create tables yourself and map objects onto them**.

### Q: "Is `@OneToMany` or `@ManyToMany` better practice?"

**A:** There's no universal "better" — **it depends on the business logic** of what you're building.

### Q: "When I have many-to-many, should I model it as two one-to-many relationships?"

**A:** Deferred to the next lesson, but the short answer: behind the scenes the DB has two one-to-many relationships, yet **in the ORM you should map it as `@ManyToMany`**. Mapping it as two one-to-manys (with the join table as an entity) means you're **no longer thinking in ORM terms** — not best practice.

### Deferred / out-of-scope questions

| Topic | Instructor's answer |
|------|---------------------|
| Entity inheritance and deletions | Will be covered in a **later lesson** on inheritance |
| Transactions | Covered in the Spring playlist on the channel |
| Spring Data R2DBC series | Not planned; less flexible than JPA; some content in his reactive series |
| Join table PK detail | Can be tried in a follow-up; belief is no PK |
| Code-review series idea | Maybe in a future playlist |
| Copilot | Instructor has it installed but rarely uses it — generated code isn't reliable |

---

## 15. Lecture Summary & Key Takeaways

### Concepts
- [ ] Think in **objects/ORM**, not JDBC/tables/IDs.
- [ ] One-to-many: **one** `Post` ↔ **many** `Comment`s; many-to-many reflects as `@ManyToMany`, **not** two `@OneToMany`s.
- [ ] **Owner = side holding the FK.** For one-to-many it is **always the "many" side** (the FK can't live on the "one" side).
- [ ] To pick the annotation, **start from your class**: "many comments → one post" = `@ManyToOne`; "one post → many comments" = `@OneToMany`.
- [ ] `@OneToMany` requires a **collection** (`Collection`, `List`, `Set`); `@ManyToOne` takes a single object.

### Three modeling options
- [ ] **Unidirectional from Comment:** `@ManyToOne` (+ optional `@JoinColumn`) — simplest, no surprises.
- [ ] **Unidirectional from Post:** `@OneToMany` **must** be paired with `@JoinColumn`, otherwise Hibernate creates an **unwanted join table**.
- [ ] **Bidirectional:** `@ManyToOne` (+ opt. `@JoinColumn`) on Comment, `@OneToMany(mappedBy = "post")` on Post.

### Annotation rules
- [ ] `@JoinColumn` → **owner side** (exception: unidirectional `@OneToMany` from the non-owner side).
- [ ] `mappedBy` → **non-owner side**, value = attribute name on the owner.
- [ ] `@Column` → ordinary attributes; `@JoinColumn` → relationship FK columns.
- [ ] Default FK name = `<attribute>_<pk>` (e.g., `post_id`); override with `@JoinColumn(name = "...")`.
- [ ] In bidirectional mappings, **set both sides** of the relationship in code.

### Cascading
- [ ] Nothing cascades by default; configure per side, per operation.
- [ ] **Avoid `CascadeType.ALL`** in real code; cascade only what you need.
- [ ] Combine types with array syntax.
- [ ] Each side of a bidirectional relationship has **independent** cascade logic — know which side you operate from.

### Fetching
- [ ] `@ManyToOne` default = **EAGER** (usually keep it; LAZY often causes extra queries).
- [ ] `@OneToMany` default = **LAZY** (keep it; fetch needed data with targeted queries to avoid memory issues).
- [ ] EAGER collections only in corner cases (e.g., User → Roles).

### Best practices & warnings
- [ ] **Never** use `hibernate.hbm2ddl.auto` in real apps → use **Flyway / Liquibase** with versioned scripts.
- [ ] Create tables first, then map objects onto them.
- [ ] **Never model a join table as an entity.**
- [ ] List entities explicitly in `persistence.xml` for plain Hibernate (Spring does it automatically).
- [ ] `targetEntity` is legacy; `orphanRemoval` controls deletion of orphaned related entities (more later).

### Coming next
- `@ManyToMany`, `@JoinTable`, and the "two one-to-many vs. many-to-many" mapping question.
- Later: entity inheritance, deeper `orphanRemoval`, and query retrieval details.
