# JPA / Hibernate – Lesson 15: Entity Graphs

> **Scope:** Solving the **N+1 query problem** by controlling fetching per query with **Entity Graphs** (dynamic/programmatic and named approaches, subgraphs, design trade-offs).
> Items marked **[Editor's note]** are my additions for correctness/completeness and were not stated in the lecture.

---

## Table of Contents
1. [Context & Recap of the Domain Model](#1-context--recap-of-the-domain-model)
2. [The Problem: Lazy Loading and N+1 Queries](#2-the-problem-lazy-loading-and-n1-queries)
3. [Why "Entity Graph"? The Mental Model](#3-why-entity-graph-the-mental-model)
4. [Why Not Just Use `FetchType.EAGER`?](#4-why-not-just-use-fetchtypeeager)
5. [Dynamic (Programmatic) Entity Graphs](#5-dynamic-programmatic-entity-graphs)
6. [Going Deeper: Subgraphs](#6-going-deeper-subgraphs)
7. [Named Entity Graphs](#7-named-entity-graphs)
8. [Dynamic vs Named: Which to Choose?](#8-dynamic-vs-named-which-to-choose)
9. [Q&A & Key Clarifications](#9-qa--key-clarifications)
10. [Lecture Summary & Key Takeaways](#10-lecture-summary--key-takeaways)

---

## 1. Context & Recap of the Domain Model

The lesson reuses the application from the previous lesson (all unneeded code removed). Only **SELECT** queries are run, so the database is pre-populated.

### Entities and relationships

```
Author  ──many-to-many──  Book  ──many-to-many──  Bookshop
```

- An **author** may have multiple **books**; a **book** may have multiple authors.
- A **book** may be sold by multiple **bookshops**.

```java
@Entity
public class Author {
    @Id
    private Integer id;
    private String name;

    @ManyToMany(mappedBy = "authorList")   // relationship mapping as in the previous lesson
    private List<Book> bookList;           // NOTE: attribute name matters (see below)
}

@Entity
public class Book {
    @Id
    private Integer id;
    private String title;

    @ManyToMany
    private List<Author> authorList;

    @ManyToMany
    private List<Bookshop> bookshopList;   // attribute linking Book -> Bookshop
}

@Entity
public class Bookshop {
    @Id
    private Integer id;
    private String name;
}
```

> The exact mapping annotations were carried over from the previous lesson; what matters here is the **attribute names** (`bookList`, `bookshopList`), because entity graphs refer to attributes.

### Test data
- **Authors (3):** the instructor, Mark Heckler, and Thomas Vitale.
- **Bookshops:** Manning, O'Reilly, Elephant (fictional).
- **Books:** *Spring Security in Action*, *Spring Start Here*, Mark's Spring Boot Up & Running, and *Cloud Native Spring in Action* (Thomas) – each associated with its authors.

> **Naming tip:** In real apps the collection would often just be called `books`. In this lesson it is deliberately `bookList` so you don't confuse the **attribute name** with the **entity/table name** (`Book`/`books`).

---

## 2. The Problem: Lazy Loading and N+1 Queries

By default, **collection relationships are lazily loaded** in JPA: selecting an entity does **not** select its collection. When you later touch the collection, the JPA provider (Hibernate or any other) fires an extra query **per parent entity**.

### Reproducing it

```java
List<Author> authors = entityManager
        .createQuery("SELECT a FROM Author a", Author.class)
        .getResultList();

// Touching the lazy collection of every author
authors.forEach(a -> System.out.println(a.getBookList()));
```

With `show-sql` enabled, the log shows:

| # | Query | Purpose |
|---|-------|---------|
| 1 | `select ... from author` | The JPQL query itself |
| 2–4 | `select ... from book ...` (×3) | One per author (3 authors) to load `bookList` |

**Total = 4 queries = N + 1**, where **N = 3** (authors) and **1** = the initial query.

> **Definition – N+1 problem:** 1 query to fetch N parent entities + N additional queries (one per parent) to lazily fetch each parent's collection. With thousands of rows this becomes a serious performance problem.

> **Best practice (from the instructor, repeated since lesson 1):** After finishing any JPA implementation, either **profile** the SQL with a profiler or at least **print the SQL in the logs** (e.g. `spring.jpa.show-sql=true`) and analyze it for N+1 and other surprises.

There are several ways to solve N+1; **entity graphs** are one of them.

---

## 3. Why "Entity Graph"? The Mental Model

Entities and their relationships form a **graph**:

- **Nodes** = entities (more precisely, entity instances/attributes in the graph)
- **Edges** = relationships between them

```
Author ──(bookList)──► Book ──(bookshopList)──► Bookshop
```

In this lesson's model the graph is a simple **linear chain**, but in a real application an author could relate to other entities, a book to others, etc., forming a true graph structure.

**What an entity graph does:** it lets you **customize fetching across that graph** – e.g.

- "Load the author **together with** books."
- "Load the author together with books **and** bookshops."

You effectively annotate the **edges** with "fetch this eagerly".

---

## 4. Why Not Just Use `FetchType.EAGER`?

You *could* write `@ManyToMany(fetch = FetchType.EAGER)` on the relationship. But:

| Aspect | `FetchType.EAGER` on the mapping | Entity Graph |
|--------|----------------------------------|--------------|
| Where defined | On the entity relationship (static) | Outside the mapping, per query/usage |
| Scope | **Fixed** – applies everywhere that entity is loaded | **Per query** – applied only where you attach it |
| Flexibility | Cannot say "books here, but not there" | Query A can fetch books, query B can skip them |
| Default collection behavior | Overrides lazy default globally | Keeps lazy default; opt in to eagerness when needed |

> **Rule of Thumb:** Leave collections **lazy** (the default) in the mapping, and use entity graphs to **opt in** to eager loading exactly where a specific use case needs it.

Entity graphs can technically be used with non-collection relationships too, but in practice you use them mainly with **collections**, because that's where N+1 appears.

---

## 5. Dynamic (Programmatic) Entity Graphs

### Step-by-step

1. Create the graph from the `EntityManager` for a root entity.
2. Add **attribute nodes** – the relationships you want fetched eagerly.
3. Apply it to the query via a **query hint**.

```java
// 1. Create a graph rooted at Author
EntityGraph<Author> graph = entityManager.createEntityGraph(Author.class);

// 2. Add the relationship to be fetched eagerly.
//    Use the ATTRIBUTE NAME ("bookList"), NOT the entity/table name ("Book"/"books").
graph.addAttributeNodes("bookList");

// 3. Apply the graph through a query hint
List<Author> authors = entityManager
        .createQuery("SELECT a FROM Author a", Author.class)
        .setHint("jakarta.persistence.loadgraph", graph)
        .getResultList();

authors.forEach(a -> System.out.println(a.getBookList()));   // no extra queries now
```

### Result
- **Before:** 4 queries (1 + 3).
- **After:** **1 query** – the data is fetched together, so Hibernate doesn't need to issue a query per author when `getBookList()` is accessed.
- Comment the hint out and you get the 4 queries back – an easy way to verify the effect.

### `javax` vs `jakarta` hint name

| JPA version | Hint name |
|-------------|-----------|
| Older (Java EE / `javax.persistence`) | `javax.persistence.loadgraph` |
| Newer (Jakarta EE / `jakarta.persistence`) | `jakarta.persistence.loadgraph` |

The `javax` name still ran in the demo but logged a **warning** that the name is deprecated and Jakarta should be used. When the specification moved from Java EE to Jakarta EE, all property names changed too.

> **Warning:** Use the **`jakarta.persistence.*`** hint names with modern JPA.

> **[Editor's note]** JPA defines two hints: `loadgraph` (attributes in the graph are eager; others keep their mapped fetch type) and `fetchgraph` (attributes in the graph are eager; all others are treated as lazy). The lecture used `loadgraph` only.

### The graph's role
You specify the whole graph to load, **regardless of how the relationships are declared** in the mapping.

### `addAttributeNodes` works only for direct attributes

`addAttributeNodes(...)` accepts only attributes **directly on the root entity of the graph** ("leaves" at that level).

```java
// ❌ FAILS: Author has NO attribute called "bookshopList"
// (Author -> Book -> Bookshop; the bookshop relationship belongs to Book)
graph.addAttributeNodes("bookshopList");
```

To reach deeper nodes you need a **subgraph**.

---

## 6. Going Deeper: Subgraphs

### Demonstration of the problem
Code that goes **Author → Books → Bookshops**:

```java
authors.stream()
       .flatMap(a -> a.getBookList().stream())     // authors -> books
       .map(Book::getBookshopList)                 // books -> bookshops
       .collect(Collectors.toList())
       .forEach(System.out::println);
```

With only `addAttributeNodes("bookList")`, you again get **many queries** – books are fetched, but each book's bookshops are lazily loaded one by one.

### The solution: a subgraph

```java
EntityGraph<Author> graph = entityManager.createEntityGraph(Author.class);

graph.addAttributeNodes("bookList");

// A subgraph for the Book node reached through Author.bookList
Subgraph<Book> bookSubgraph = graph.addSubgraph("bookList");

// Leaf: Book.bookshopList
bookSubgraph.addAttributeNodes("bookshopList");

List<Author> authors = entityManager
        .createQuery("SELECT a FROM Author a", Author.class)
        .setHint("jakarta.persistence.loadgraph", graph)
        .getResultList();
```

**Structure:** the `Author` graph contains a subgraph (via `bookList`), whose leaf is `bookshopList`.

```
Author (root graph)
  └── bookList  ──► Book (subgraph)
                      └── bookshopList  (leaf)
```

**Result:** **only one query** for the whole Author → Book → Bookshop traversal.

### Key properties of entity graphs

- You can build **as many graphs as you need** and use a different one for a different query/use case on the same entities.
- You **don't have to define the entire entity model graph** – only the part you need to fetch eagerly. (Imagine 100 entities in a real app: a mandatory full graph would be a burden.)
- The graph may **start anywhere** – you don't need to start at `Author`; if you only query books, root it at `Book` (e.g. `Book → bookshopList`).
- It gives you a **programmatic way to control eager vs. lazy fetching of relationships**, leaving the relationship itself **plain (lazy by default for collections)**.

> **Key insight – let usage drive the graph:** Whether Hibernate issues N+1 queries depends on **whether you actually access** the lazy relationship. So the correct graph depends on **what you do with the data after loading it**. If you only use `bookList` and never touch bookshops, the subgraph is pointless and the simple one-node graph is enough. Don't eager-load what you won't use.

---

## 7. Named Entity Graphs

The lecture so far showed the **dynamic** approach (the one the instructor generally uses). The second approach is **named entity graphs**, analogous to **named queries**:

| Queries | Entity Graphs |
|---------|---------------|
| `createQuery(...)` – defined in code | `createEntityGraph(...)` – defined in code |
| `createNamedQuery(...)` + `@NamedQuery` on entity | `getEntityGraph("name")` + `@NamedEntityGraph` on entity |

### Defining a named entity graph

```java
@Entity
@NamedEntityGraph(
    name = "Author.eagerlyFetchBooks",               // convention: <Entity>.<meaningful name>
    attributeNodes = @NamedAttributeNode("bookList") // attribute name again, not entity name
)
public class Author {
    // ...
}
```

> **Naming convention (same as named queries):** `EntityName.meaningfulName`. The name should make it obvious from the call site what the graph does (e.g. `Author.eagerlyFetchBooks`); a longer name is fine.

### Multiple named graphs

Wrap them in `@NamedEntityGraphs`, which takes an **array** (`value = { ... }`, with curly braces – the instructor first mistakenly used brackets):

```java
@Entity
@NamedEntityGraphs({
    @NamedEntityGraph(
        name = "Author.eagerlyFetchBooks",
        attributeNodes = @NamedAttributeNode("bookList")
    ),
    @NamedEntityGraph(
        name = "Author.eagerlyFetchBooksAndBookshops",
        attributeNodes = @NamedAttributeNode(value = "bookList", subgraph = "books"),
        subgraphs = @NamedSubgraph(
            name = "books",
            attributeNodes = @NamedAttributeNode("bookshopList")
        )
    )
})
public class Author { /* ... */ }
```

> **Warning:** Named graphs **must have unique names**. Two identically named graphs make the application **crash at startup**.

### Using a named graph

```java
// Instead of createEntityGraph(...) + addAttributeNodes(...):
EntityGraph<?> graph = entityManager.getEntityGraph("Author.eagerlyFetchBooks");

List<Author> authors = entityManager
        .createQuery("SELECT a FROM Author a", Author.class)
        .setHint("jakarta.persistence.loadgraph", graph)
        .getResultList();
```

Same behavior as the dynamic graph: **a single query**.

### Named subgraphs (unfinished in the lecture)

The instructor stated that **subgraphs are supported with named entity graphs** via `@NamedSubgraph` (a *named* subgraph with a name and attribute nodes), but his live attempt still produced many queries, and he said he'd investigate and follow up. IntelliJ was also flagging his configuration.

> **[Editor's note – probable cause]** In the live demo the subgraph was declared, but the **root `@NamedAttributeNode("bookList")` was not linked to it**. A named subgraph only takes effect when the attribute node that leads to it references it via **`subgraph = "<name>"`**, as in the example above. Without that link, the subgraph is defined but never applied, so bookshops stay lazy and N+1 persists. (The optional `type` on `@NamedSubgraph` is only needed if the target type can't be inferred.)

---

## 8. Dynamic vs Named: Which to Choose?

| Criterion | Named entity graph (`@NamedEntityGraph`) | Dynamic / programmatic graph |
|-----------|------------------------------------------|------------------------------|
| Definition | Static, on the entity | In code, at the call site |
| Reuse | Define **once**, use anywhere in the app | Must be rebuilt wherever needed |
| **DRY principle** | ✅ Good fit when the same graph is reused | ❌ Duplication if reused often |
| Readability | One line to obtain; cleaner calling code | More lines at the call site (but definition is "in front of your eyes") |
| Logic | ❌ None – fixed structure | ✅ **Conditions, loops, try/catch** – build the graph depending on runtime logic |
| Power | Sufficient in many cases | **More powerful** |

> **Rule of Thumb (instructor's opinion):** If your app uses **fixed, repeated** graphs, prefer **named entity graphs** (DRY, clean code). If you need **logic-driven** graph construction (if/else, repetition, try/catch), use the **programmatic** approach. Ultimately it's partly taste: whether you prefer seeing the definition at the call site or naming it and reusing it.

---

## 9. Q&A & Key Clarifications

**Q: Is it a separate query for the database per author?**
**A:** Yes. What appears in the console are the **exact native SQL statements Hibernate sends to the database** (shown because SQL logging is enabled). That's why you see four queries in the N+1 case.

**Q: Can we make it lazy, but fetch eagerly when we actually need the list?**
**A:** Exactly what entity graphs do. The relationship stays lazy by default; the graph makes it eager **only for the query it's attached to**.

**Q: Is this a nicer way to do inner joins / fix N+1 than join-based queries?**
**A:** It's **not related to inner joins**, but a join (e.g. `JOIN FETCH`) in the query *would* solve the same N+1 problem – the instructor agreed. Whether entity graphs are "nicer" is subjective. The difference is **where** you control fetching:

- **Join in the query:** fetching is baked into the JPQL.
- **Entity graph:** the **same query** can be fetched in different ways, decided **outside the query**, without needing joins in it.
- **Mapping-level `EAGER`:** fixed everywhere.

> It's the same solution through a different approach: same query, same relationship, but you choose what to fetch via a separate fetching-graph definition.

**Q: Do I have to define the whole tree/graph for complex models?**
**A:** No. Define **only what you need to fetch**, and you may start the graph from **any entity**. Go as deep as needed; define more only if you need more.

**Q: Is this basically `fetch = EAGER`?**
**A:** Yes in effect – you're defining where eager fetching applies, but **per query** instead of globally on the mapping.

**Q: How do I structure code cleanly – should graphs be on the entity?**
**A:** See [Section 8](#8-dynamic-vs-named-which-to-choose): fixed/repeated graphs → named graphs on the entity; conditional logic → programmatic graphs.

**Q: How do I do the Bookshop (deeper level) with a named entity graph?**
**A:** Use **named subgraphs** (`@NamedSubgraph`). The instructor's live attempt didn't work (see the editor's note in [Section 7](#named-subgraphs-unfinished-in-the-lecture)), but he confirmed it is supported.

---

## 10. Lecture Summary & Key Takeaways

- [ ] **Collections are lazy by default**; touching them per parent entity triggers **N+1 queries** (1 + N).
- [ ] **Detect N+1** by profiling or logging SQL after every JPA implementation.
- [ ] An **entity graph** models entities as **nodes** and relationships as **edges**, letting you define **which relationships to fetch eagerly**.
- [ ] Unlike `FetchType.EAGER` on the mapping, a graph is **per query** – the mapping stays lazy.
- [ ] **Dynamic graph:** `em.createEntityGraph(Entity.class)` → `addAttributeNodes("attributeName")` → `query.setHint("jakarta.persistence.loadgraph", graph)`.
- [ ] Always use the **attribute name** (e.g. `bookList`), **not** the entity/table name.
- [ ] Use **`jakarta.persistence.loadgraph`**, not the deprecated `javax.persistence.loadgraph` (warning in newer versions).
- [ ] `addAttributeNodes` covers only **direct attributes** of the graph's root; for deeper levels use **`addSubgraph(...)`** and add nodes on the subgraph.
- [ ] Define **only the part of the graph you need**; it may start at any entity.
- [ ] **Match the graph to what you do with the data** – don't eagerly load what you won't access.
- [ ] **Named entity graphs:** `@NamedEntityGraph(name = "Entity.meaningfulName", attributeNodes = ...)`, obtained with `em.getEntityGraph("name")`; use `@NamedEntityGraphs({...})` for several; **names must be unique**.
- [ ] Named graphs: great for **reuse / DRY** and clean code; **programmatic** graphs: best when you need **conditional logic**.
- [ ] Named subgraphs use `@NamedSubgraph`, linked from the attribute node via `subgraph = "name"` (editor's note; unresolved in the live demo).
- [ ] `JOIN FETCH` also solves N+1; entity graphs offer the same result with fetching decided **outside** the query.
