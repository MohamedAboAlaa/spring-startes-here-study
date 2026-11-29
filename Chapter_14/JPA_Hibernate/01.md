# JPA & Hibernate — Lecture 1: Foundations, the ORM Mindset, and Your First Connection

> **Scope of this lecture:** What JPA / ORM / Hibernate are, why ORM thinking differs from JDBC thinking, the persistence context, and two ways to bootstrap Hibernate (`persistence.xml` vs. programmatic `PersistenceUnitInfo`), ending with the first `persist` demo. No Spring or other framework is used in this playlist — pure Hibernate as a JPA implementation.

> **Note on editorial additions:** Items marked **(Editor's note)** are small corrections or clarifications I added for accuracy (e.g., deprecated class names). Everything else reflects what the instructor said or demonstrated.

---

## Table of Contents

1. [Course Context & Prerequisites](#1-course-context--prerequisites)
2. [Core Vocabulary: ORM, JPA, Hibernate](#2-core-vocabulary-orm-jpa-hibernate)
3. [The #1 Beginner Mistake: JDBC Thinking vs. ORM Thinking](#3-the-1-beginner-mistake-jdbc-thinking-vs-orm-thinking)
4. [The Persistence Context](#4-the-persistence-context)
5. [When (Not) to Use JPA — "Not a Silver Bullet"](#5-when-not-to-use-jpa--not-a-silver-bullet)
6. [Project Setup: Database, Maven, Dependencies](#6-project-setup-database-maven-dependencies)
7. [Why the JDBC Driver Is Still Needed](#7-why-the-jdbc-driver-is-still-needed)
8. [Approach 1: Configuring with `persistence.xml`](#8-approach-1-configuring-with-persistencexml)
9. [EntityManagerFactory → EntityManager](#9-entitymanagerfactory--entitymanager)
10. [Describing Entities (the `Product` class)](#10-describing-entities-the-product-class)
11. [First `persist` — and Why It Is *Not* an INSERT](#11-first-persist--and-why-it-is-not-an-insert)
12. [Approach 2: Programmatic Configuration with `PersistenceUnitInfo`](#12-approach-2-programmatic-configuration-with-persistenceunitinfo)
13. [Approach Comparison Table](#13-approach-comparison-table)
14. [Q&A & Key Clarifications](#14-qa--key-clarifications)
15. [Lecture Summary & Key Takeaways](#15-lecture-summary--key-takeaways)

---

## 1. Course Context & Prerequisites

- This is the **first lesson of a new JPA/Hibernate playlist (2023 edition)**, built up from scratch over many videos. It will replace an older playlist.
- JPA and Hibernate are **complex topics** and, in the instructor's words, something **every Java developer should learn**.
- **Prerequisites** (go to the Java Fundamentals playlist first if missing):
  - **SQL**
  - **Java fundamentals**
  - **JDBC** (Java Database Connectivity)
- Teaching style: every lesson is **hands-on**; the main skill is writing code.
- **Only relational databases** are in scope. **No NoSQL.**
- **No Spring / no framework** in the playlist. Rationale:

> **Why learn Hibernate without Spring?** Many developers use Spring Boot + Spring Data JPA without knowing that *JPA* is a specification, that *Hibernate* is the implementation running underneath, or how it works. A large share of **performance problems and even functional bugs** in real projects come from **too much abstraction and too little understanding** of what happens behind the scenes. Learn the framework in isolation first; then you can use it under any other framework. (Spring may be shown briefly near the end of the playlist for comparison.)

---

## 2. Core Vocabulary: ORM, JPA, Hibernate

### 2.1 ORM — Object-Relational Mapping

- A **methodology/philosophy**: a framework uses **objects and the relationships between them** to implement the persistence logic of an application.
- Objects in the app **represent the entities in the relational database**, and relationships between those objects mirror the relationships in the database.
- It builds on OOP thinking you already know: **"has-a"** (composition/association) and **"is-a"** (inheritance) relationships — now applied to database data.

### 2.2 Entity

- Anything in the database that **models data to be persisted** and has **attributes/characteristics**.
- Practically: **the tables of the database, excluding join tables**.

> **Careful — not every table is an entity.**
> Example: *Student* and *Professor* have a many-to-many relationship, so the database has a **join table** between them. *Student* and *Professor* are entities; the **join table is not**. Relationships between entities are described separately (covered in later lessons).

### 2.3 JPA — Jakarta Persistence API

- **A specification, NOT an implementation.**
- Formerly **Java Persistence API**; renamed **Jakarta Persistence API** after Java EE was open-sourced and moved to the **Eclipse Foundation**. For **legal (trademark) reasons** the "Java" name had to be dropped and the community chose **Jakarta**. You will still see "Java" used in many places.
- The spec is a (large PDF) **guideline for how an ORM framework should implement a persistence layer**.
- The **persistence layer** = the part of the app that deals with persisting data, treating **database entities as objects** in the Java app.
- The spec also ships **contracts (interfaces/classes/annotations)** — e.g., `EntityManager`, `EntityManagerFactory`, `@Entity`, `@Id`, `Persistence`, `PersistenceUnitInfo`.

> **Mental model:** "We use JPA" really means "we use **an implementation** of the JPA specification."

### 2.4 Hibernate

- **An implementation of the JPA specification.**
- A **framework/dependency** you add to your app, designed to satisfy all requirements imposed by the JPA spec.
- The instructor sometimes uses "JPA" and "Hibernate" interchangeably in speech — but they are **not the same thing**.
- Other implementations exist, e.g. **EclipseLink**.
- **Hibernate is the most-used JPA implementation** and the default behind **Spring Data JPA** / **Spring Boot**.

### 2.5 Comparison: Specification vs. Implementation

| Concept | What it is | Example |
|---|---|---|
| **ORM** | A methodology (objects ↔ relational tables) | "Entities as objects with relationships" |
| **JPA** | **Specification** (contracts + rules) | `jakarta.persistence.*` |
| **Hibernate** | **Implementation** of JPA | `org.hibernate.*` |
| **EclipseLink** | Another implementation of JPA | Alternative to Hibernate |
| **Spring Data JPA** | A Spring module built on JPA; uses **Hibernate** underneath by default | — |

> **Study tip from the lecture:** When learning JPA/Hibernate, **keep going back to the real specification document** and understand *why* things are specified the way they are. A future lesson walks through the spec itself.

---

## 3. The #1 Beginner Mistake: JDBC Thinking vs. ORM Thinking

Java developers usually learn **JDBC** first. JDBC = **Java Database Connectivity** — the "vanilla" way to connect to a DBMS and **send SQL queries directly**.

### JDBC mental model
```
App ── INSERT ──▶ DBMS (executed)
App ── UPDATE ──▶ DBMS (executed)
```
Two statements sent → **two statements executed** on the database.

### ORM / JPA mental model
```
App ── persist(entity) ──▶ [ PERSISTENCE CONTEXT ]  ──(at flush/commit)──▶ DBMS
App ── change entity   ──▶ [ PERSISTENCE CONTEXT ]
```
Operations are applied **to the context**, not to the database. At the **end of the transaction (commit)**, the context is **mirrored** to the database.

### Comparison table

| Aspect | JDBC | JPA / Hibernate (ORM) |
|---|---|---|
| You work with | **SQL statements** | **Entity objects** in a context |
| `INSERT` / `UPDATE` | Explicit statements you write | **No `update` operation exists** — you `persist`; changes to managed entities are detected automatically |
| Operation → DB | Each call = one query on the DBMS | Operations apply to the **context**; only the **resulting state** is synced to the DB |
| Number of queries | Exactly what you write | **May be fewer** (or even zero) than the operations you performed |
| Control over final SQL | Total | Framework decides; you must **inspect** what it sends |

> **Critical rule:** **Change your mind from the JDBC philosophy to the ORM philosophy.** `persist` is **not** an `INSERT`. It *might* end up as an INSERT; it might not.

### Example from the lecture
- You **add** an instance (persist) and then **change** the same instance.
- JDBC thinking → `INSERT` + `UPDATE` (2 queries).
- ORM reality → most likely **only one `INSERT`** that mirrors the final state of the context.
- Similarly: persist an entity and then **remove** it from the context before commit → you may end up with **no query at all**.

> **Warning:** You may not know exactly which queries will be sent. Developers should **inspect what their app sends to the DB**. If you don't, you can **misuse the framework** and get the *opposite* of its benefits (worse performance, harder code instead of better performance, easier code). Things also vary with configuration — this is only a simplified first-lesson example.

---

## 4. The Persistence Context

- Conceptually: a **collection of entity instances** that the framework **can see and control** (in Java, through **reflection**).
- The instances inside are the **entities** managed by the framework.
- Operations through the framework are executed **on the context**, **not directly on the DBMS**.
- At the **end of the transaction**, the framework **mirrors the context's state into the database** (this is what ends up as SQL).
- Therefore: *the number of operations you execute with the context ≠ the number of queries sent to the DBMS.*

```
 ┌────────────── Persistence Context ──────────────┐
 │   ( Product#1 )   ( Product#2 )   ( ... )       │   ← managed entity instances
 └──────────────────────────┬──────────────────────┘
                            │ on commit: context state is mirrored
                            ▼
                         Database (via JDBC)
```

> **Rule of thumb — keep contexts small.** Since all work is done on object instances in the context, a **large context hurts performance**. Prefer **small** contexts.

---

## 5. When (Not) to Use JPA — "Not a Silver Bullet"

- JPA/Hibernate is an **excellent framework when used for use cases where it fits**; used where it doesn't fit, you get the **opposite** of the benefits.
- It does **not** fully replace JDBC or other persistence solutions.
- As with nearly everything in software, you must **make the right compromises** and accept consequences consciously — that's the role of a software architect.
- Part of this playlist's goal is to teach **when to use Hibernate and when not to**.

> **Rule of thumb (from Q&A):** If you must **retrieve/process a large amount of data** (e.g., a scheduled batch process) or deal with **a very large number of instances**, a JPA implementation **may not be the right tool**. Everything is handled as objects inside the context, so a large context degrades performance.

### Is ORM slower than JDBC?

> **"It depends."** Used **correctly**, ORM can even be **faster** than naive JDBC (e.g., sending **one** query where JDBC code would send **two**). Used **incorrectly**, it will be slower. The key is learning to use the framework properly.

### Real-world usage

- JPA is **very commonly used** and one of the most used frameworks in the Java ecosystem, including with frameworks like **Spring**.
- **Spring Data JPA** uses **Hibernate** behind the scenes. Hibernate is also the **convention/default in Spring Boot**.

---

## 6. Project Setup: Database, Maven, Dependencies

### 6.1 Database (MySQL, but any RDBMS works)

The instructor runs **MySQL locally** (chosen because it is lightweight) with **MySQL Workbench** as the client. PostgreSQL, Oracle, SQL Server, etc. work equally well.

Create the simplest possible table, `product`:

```sql
-- Schema name used in the demo: "demo"
CREATE TABLE product (
    id   INT         NOT NULL,   -- primary key (not null)
    name VARCHAR(45),            -- Workbench default: variable-length string, 0–45 chars
    PRIMARY KEY (id)
);

SELECT * FROM product;   -- returns nothing initially
```

> **(Editor's note):** The table's `id` is an `INT`, while the entity below uses a `long`. It works in the demo, but in real projects keep Java types aligned with column types (`int`/`Integer` ↔ `INT`, `long`/`Long` ↔ `BIGINT`).

### 6.2 Maven project

- A **plain Maven project** (no Spring), **Java 17** (current LTS at the time).
- Load it as a Maven project; start with an empty `pom.xml`.
- Find dependencies by searching e.g. *"hibernate pom maven dependency"* and taking the **latest version**.

```xml
<!-- pom.xml (versions: use the latest at the time you follow along) -->
<dependencies>

    <!-- Hibernate core: the JPA implementation -->
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-core</artifactId>
        <version><!-- latest 6.x --></version>
    </dependency>

    <!-- MySQL JDBC driver (relocated to com.mysql group) -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version><!-- latest --></version>
    </dependency>

    <!-- Added later in the lecture (programmatic approach): HikariCP data source -->
    <dependency>
        <groupId>com.zaxxer</groupId>
        <artifactId>HikariCP</artifactId>
        <version>5.0.1</version> <!-- version for Java 11+ shown on its GitHub page -->
    </dependency>

</dependencies>
```

- After editing, **reload the Maven project** so dependencies are downloaded.
- Note: the old MySQL artifact (`mysql:mysql-connector-java`) was **relocated** to `com.mysql`.

> **Note on `jakarta.*`:** In **Hibernate 6**, the **Jakarta namespace** became the main one (`jakarta.persistence.*`). With Hibernate versions before 6 you'll see `javax.persistence.*` ("Java X"). Names differ; fundamentals are the same. This course uses the latest (Jakarta).

---

## 7. Why the JDBC Driver Is Still Needed

> **Hibernate does not replace JDBC.** At the very end — when the context must be mirrored to the database — **Hibernate uses JDBC to send the queries.** Therefore you still need the vendor's JDBC driver.

First-principles recap of JDBC drivers:

- The JDK (`java.sql` package) contains **only contracts (interfaces)**.
- Each **database vendor provides a driver** with implementations of those contracts.
- To use a given RDBMS, you must add **that vendor's driver** (MySQL driver in this demo).

```
Your code ─▶ JPA contracts ─▶ Hibernate (implementation) ─▶ JDBC contracts ─▶ MySQL driver ─▶ DBMS
```

---

## 8. Approach 1: Configuring with `persistence.xml`

The **oldest** (and still common) way to tell a JPA implementation how to connect.

### 8.1 File location

```
src/main/resources/META-INF/persistence.xml
```
(Create a `META-INF` directory under `resources`, then the file inside it.)

> **Rule of thumb:** You will **never memorize** this XML. **Copy it from the specification or documentation** and adapt it.

### 8.2 Reconstructed example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence xmlns="https://jakarta.ee/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="https://jakarta.ee/xml/ns/persistence
                                 https://jakarta.ee/xml/ns/persistence/persistence_3_0.xsd"
             version="3.0">

    <!-- Unique name identifying this persistence unit (matters if you have several) -->
    <persistence-unit name="my-persistence-unit" transaction-type="RESOURCE_LOCAL">

        <!-- Optional description -->
        <description>Hibernate demo persistence unit</description>

        <!-- "Main class" of the JPA implementation (Hibernate here) -->
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>

        <!-- Not listing entity classes explicitly in this demo:
             when classes are not listed, unlisted classes are not excluded
             (the instructor notes entities would normally be listed with <class>…</class>) -->
        <exclude-unlisted-classes>false</exclude-unlisted-classes>

        <properties>
            <!-- JDBC driver class -->
            <property name="jakarta.persistence.jdbc.driver"   value="com.mysql.cj.jdbc.Driver"/>
            <!-- URL: MySQL on localhost, database named "demo" -->
            <property name="jakarta.persistence.jdbc.url"      value="jdbc:mysql://localhost:3306/demo"/>
            <!-- Demo only: root, no password. NEVER do this in real life. -->
            <property name="jakarta.persistence.jdbc.user"     value="root"/>
            <property name="jakarta.persistence.jdbc.password" value=""/>
        </properties>
    </persistence-unit>
</persistence>
```

> **(Editor's note):** The instructor mentions the driver class as `com.mysql.jdbc.Driver`; that is the **legacy** class name. With modern `mysql-connector-j`, use **`com.mysql.cj.jdbc.Driver`**. Property names above are the standard JPA 3 (`jakarta.persistence.jdbc.*`) names.

### 8.3 Elements explained

| Element | Purpose |
|---|---|
| **`persistence-unit name`** | **Unique identifier** of the persistence unit. Required. You rarely have multiple units, but the name is how you reference this one. |
| **`transaction-type`** | `RESOURCE_LOCAL` for a standalone application. **`JTA`** (Java Transaction API) when running in an **application server** where something **external** controls/manipulates the transactions. |
| **`description`** | Optional. |
| **`provider`** | The **main class of the JPA implementation** — where the framework logic starts. Needed because **JPA is a spec with multiple implementations**; the app must know which one to use. Hibernate → `org.hibernate.jpa.HibernatePersistenceProvider`. EclipseLink would have a different class. |
| **properties** | Driver class, JDBC URL (host + DB name), username, password. |

> **Security warning:**
> - Never use the **root/super-user** in real apps.
> - Never put **credentials in clear text** in code or config.
> - Never use a user **without a password**.
> This is for **local demo purposes only**.

---

## 9. EntityManagerFactory → EntityManager

### 9.1 What is an `EntityManager`?

- It **represents / manages the persistence context** (the collection of managed objects).
- Through it you **operate on the context** and **control transactions** (begin / commit).
- *The real goal of bootstrapping is to obtain an `EntityManager`.*

### 9.2 What is an `EntityManagerFactory`?

- A **factory-pattern object** whose job is to **create `EntityManager`s** when needed.

### 9.3 Chain of creation

```
persistence.xml (or code)  ─▶  EntityManagerFactory  ─▶  EntityManager  ─▶  Persistence Context
```

### 9.4 Getting the factory with `persistence.xml`

Use the **`Persistence`** class and pass the **name of the persistence unit** (the exact name you gave in the XML).

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.EntityManagerFactory;
import jakarta.persistence.Persistence;

public class Main {
    public static void main(String[] args) {

        // Name must match <persistence-unit name="..."> in persistence.xml
        EntityManagerFactory emf =
                Persistence.createEntityManagerFactory("my-persistence-unit");

        EntityManager em = emf.createEntityManager();

        try {
            em.getTransaction().begin();

            // ... operations on the context go here ...

            em.getTransaction().commit();   // context is mirrored to the DB here
        } finally {
            em.close();    // instructor: "normally you should close; at least try/finally"
            emf.close();
        }
    }
}
```

- With an **empty** begin/commit block you get an **empty context** → nothing to mirror → **no DB operation**. You'll see Hibernate logs and **no exceptions**, which proves the connection/config works.

> **Best-practice reminder:** The instructor skipped clean resource handling for brevity. In real code **always close** the `EntityManager` (and factory), e.g., with `try/finally` (or try-with-resources).

---

## 10. Describing Entities (the `Product` class)

### Steps

1. Identify which tables are **entities** (not join tables).
2. For each entity, create a **class** (here in an `entities` package).
3. Mark with **`@Entity`** so Hibernate knows it's an entity.
4. Each **table column → class attribute**.
5. Mark the **primary key** with **`@Id`** — **mandatory**.
6. Add getters/setters.

```java
package example.entities;   // ← package name must match what you declare as managed class later

import jakarta.persistence.Entity;
import jakarta.persistence.Id;

@Entity            // tells Hibernate this class represents a table
public class Product {

    @Id            // mandatory: marks the primary key
    private long id;        // table: id INT (see editor's note in §6.1)

    private String name;    // table: name VARCHAR(45)

    public long getId() { return id; }
    public void setId(long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

> **Notes:**
> - Annotations come from the **`jakarta.persistence`** package (the **JPA spec**), *not* from `org.hibernate`. See the Q&A for why.
> - Cases with **no ID** or **composite IDs** will be covered in later lessons. This lecture uses the simplest case: **one primary-key field + one more field**.
> - Entities will be covered across **multiple lessons** (a large and essential part of Hibernate). Relationships between entities are described separately later.

---

## 11. First `persist` — and Why It Is *Not* an INSERT

```java
em.getTransaction().begin();

Product p = new Product();   // new instance (just a plain Java object so far)
p.setId(1);
p.setName("beer");

em.persist(p);               // adds the instance to the persistence context

em.getTransaction().commit(); // context mirrored → INSERT is sent to the DB
```

### What actually happens

1. `new Product()` — a plain object, unknown to Hibernate.
2. `em.persist(p)` — **adds the new instance to the context** (it becomes managed).
3. `commit()` — at the **end of the transaction**, the framework **mirrors the context to the database**; the new entity becomes an **`INSERT`**.
4. `SELECT * FROM product` now shows the row (in the demo, the "beer" row appears).

> **Key warning:** `persist` ≠ `INSERT`. A persist adds a new instance to the context. *If it is still a new entity in the context at commit,* it ends up as an INSERT. If you remove it from the context before that, there may be **no query at all**. In a tiny demo you can see this; in a real app with business logic you **can't be sure** — so understand the mechanism.

> **Duplicate primary keys:** Running the program again with the same `id` fails because a **primary key must be unique**. Change the id (and name) before re-running.

---

## 12. Approach 2: Programmatic Configuration with `PersistenceUnitInfo`

### 12.1 Motivation

> *"I have a Spring app and I've never seen a `persistence.xml`. How does it connect?"*
> Answer: There is a **programmatic alternative** to the XML — Spring Boot uses this kind of approach. The instructor covers both so you recognize either one.

### 12.2 Idea

Replace the whole XML file with **one class** that implements the JPA contract **`jakarta.persistence.spi.PersistenceUnitInfo`**.

- It is an interface **known by all JPA implementations**.
- Each of its (many) methods **replaces something that was in `persistence.xml`**. You only need to implement **a subset** — don't be scared by the number of methods.

### 12.3 Extra dependency: a `DataSource`

- The `PersistenceUnitInfo` needs a **data source** (a `javax.sql.DataSource`).
- In the XML approach, Hibernate built its own internal connection handling from the properties. In the programmatic approach you provide one.
- The instructor uses **HikariCP** ("probably the best data source you can use today"; also the **default in Spring Boot**). Dependency shown in §6.2 (**`5.0.1`**, suitable for Java 11+).

> **Rule of thumb:** Hikari provides a **connection pool** — a better data source than creating raw connections each time.

### 12.4 Reconstructed implementation

```java
package example.persistence;

import com.zaxxer.hikari.HikariDataSource;
import jakarta.persistence.SharedCacheMode;
import jakarta.persistence.ValidationMode;
import jakarta.persistence.spi.ClassTransformer;
import jakarta.persistence.spi.PersistenceUnitInfo;
import jakarta.persistence.spi.PersistenceUnitTransactionType;

import javax.sql.DataSource;
import java.net.URL;
import java.util.List;
import java.util.Properties;

public class CustomPersistenceUnitInfo implements PersistenceUnitInfo {

    @Override
    public String getPersistenceUnitName() {
        return "my-persistence-unit";                       // same name as in the XML
    }

    @Override
    public String getPersistenceProviderClassName() {
        return "org.hibernate.jpa.HibernatePersistenceProvider";  // same provider as in the XML
    }

    @Override
    public PersistenceUnitTransactionType getTransactionType() {
        // No application-server container → RESOURCE_LOCAL (JTA is for app servers)
        return PersistenceUnitTransactionType.RESOURCE_LOCAL;
    }

    @Override
    public DataSource getNonJtaDataSource() {
        // Same info as in persistence.xml: URL, user, password.
        // DEMO ONLY — never hardcode URL/credentials; read them from config/env/vault.
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://localhost:3306/demo");
        ds.setUsername("root");
        ds.setPassword("");
        return ds;
    }

    @Override
    public List<String> getManagedClassNames() {
        // Explicitly list entity classes so the framework can manipulate them (reflection).
        // Must be the fully qualified name: package + class.
        return List.of("example.entities.Product");
    }

    // ---- The remaining interface methods: minimal/default implementations ----
    @Override public DataSource getJtaDataSource() { return null; }
    @Override public List<String> getMappingFileNames() { return List.of(); }
    @Override public List<URL> getJarFileUrls() { return List.of(); }
    @Override public URL getPersistenceUnitRootUrl() { return null; }
    @Override public boolean excludeUnlistedClasses() { return false; }
    @Override public SharedCacheMode getSharedCacheMode() { return null; }
    @Override public ValidationMode getValidationMode() { return null; }
    @Override public Properties getProperties() { return new Properties(); }
    @Override public String getPersistenceXMLSchemaVersion() { return null; }
    @Override public ClassLoader getClassLoader() { return null; }
    @Override public void addTransformer(ClassTransformer transformer) { }
    @Override public ClassLoader getNewTempClassLoader() { return null; }
}
```

> **(Editor's note):** Newer JPA versions (3.2) add a few more default methods to this interface; the exact set you must implement depends on your `jakarta.persistence-api` version. The lecture only filled in name, provider, transaction type, data source and managed classes, which were the essentials; the rest were left as stubs.

### 12.5 Getting the EntityManagerFactory programmatically

Instead of `Persistence.createEntityManagerFactory("...")`, use the **Hibernate provider directly** with the info object:

```java
import org.hibernate.jpa.HibernatePersistenceProvider;
import java.util.HashMap;

EntityManagerFactory emf =
    new HibernatePersistenceProvider()
        .createContainerEntityManagerFactory(
            new CustomPersistenceUnitInfo(),   // the PersistenceUnitInfo we built
            new HashMap<>()                    // extra properties (empty for now)
        );

EntityManager em = emf.createEntityManager();
// ... same begin / persist / commit logic as before ...
```

- The **second parameter** is a `Map` of **additional properties** (empty here). Later you'll pass specific Hibernate parameters through it.
- **Same behavior** as the XML approach: change the product id/name, run, and the new row is inserted.

### 12.6 Gotcha from the live demo — managed class name typos

During the demo the app failed because **Hibernate couldn't find the entity class**. Cause: a **one-letter typo** in the managed class name (`example.entity…` vs. `example.entities.Product`). 

> **Lesson:** The managed class name must be the **exact fully qualified name** (package + class). If you see a "class not found" error here, check the spelling first.

### 12.7 Why list managed classes?

- To let the app **manipulate entities via reflection**, you generally **specify them explicitly** in the programmatic approach.
- The instructor wasn't 100% sure it would fail without it (he says he'd verify), but expects it to; assume you **should list all entities**.
- In the XML approach, the demo worked **without** `<class>` entries, which the instructor attributes to `exclude-unlisted-classes` behavior; normally you'd list classes as `<class>…</class>`.

### 12.8 Real-world note: never hardcode

> **Rule:** In real apps do **not** hardcode values in this class. It's a normal object — add attributes/setters and **populate them from a file, an environment variable, an endpoint, etc.**, then pass the configured instance to Hibernate.

---

## 13. Approach Comparison Table

| Aspect | **`persistence.xml`** (declarative) | **Programmatic `PersistenceUnitInfo`** |
|---|---|---|
| Age / style | Oldest, classic JPA way | Code-based; similar to what frameworks (e.g., Spring Boot) do internally |
| Location | `src/main/resources/META-INF/persistence.xml` | A Java class (e.g., `CustomPersistenceUnitInfo`) |
| Factory creation | `Persistence.createEntityManagerFactory("unit-name")` | `new HibernatePersistenceProvider().createContainerEntityManagerFactory(info, props)` |
| Connection config | `<properties>` (driver, url, user, password) | A `DataSource` (e.g., **HikariCP**) returned by `getNonJtaDataSource()` |
| Entity registration | `<class>` entries / exclude-unlisted setting | `getManagedClassNames()` |
| Unit name / provider | `<persistence-unit name>` / `<provider>` | `getPersistenceUnitName()` / `getPersistenceProviderClassName()` |
| Transaction type | `transaction-type` attribute | `getTransactionType()` |
| Extra properties | `<property>` entries | 2nd parameter `Map` (or `getProperties()`) |
| Flexibility | Static file | **Values can be computed/loaded dynamically** |
| Result | Same working `EntityManager` / context | **Identical** end result |

> **Takeaway:** It's your decision which to use. The **result is the same**. Know **both**, because you'll encounter both in real projects.

---

## 14. Q&A & Key Clarifications

### Q: How commonly is JPA used in the real world?
**Very common.** Even though it's not a silver bullet, it's one of the most-used frameworks in Java, frequently paired with **Spring** (e.g., **Spring Data JPA** → Hibernate underneath). A "must-know" for Java developers.

### Q: Is ORM slower than JDBC?
**It depends.** Used correctly it can be faster (e.g., one query instead of two). Used wrongly it will be slower. Learn the framework to get the best out of it (including performance).

### Q: Why is `@Entity` from `jakarta.persistence` and not from `org.hibernate`, if I only added the Hibernate dependency?
**Because JPA is a specification that ships its own contracts** — annotations (`@Entity`, `@Id`…), `EntityManager`, `EntityManagerFactory`, etc. **Hibernate implements** those contracts, so you code against the **standard JPA types** while Hibernate runs behind the scenes. (The JPA API comes in transitively with Hibernate.)

> **Rule of thumb:** Prefer the **standard JPA types** in your code; Hibernate's specific classes only when you need Hibernate-specific features.

### Q: Explain ORM and entity briefly.
- **ORM:** the philosophy in which a framework uses **objects and relationships among them** to build the persistence logic.
- **Entity:** anything in the DB that models data to be persisted with attributes — basically **tables, excluding join tables**.

### Q: Spring Data JDBC vs. Spring Data JPA — which to recommend?
Neither is "better". They are **different technologies with different pros and cons**. A good architect **chooses according to the application and business context**, **knowing the consequences** and making the right compromise.

### Q: What are cases to avoid using JPA?
When you must **retrieve/process lots of data** (e.g., scheduled batch processing) or handle **very many instances** — a large context degrades performance, since everything is managed as objects. (Details later in the playlist.)

### Q: Do `hashCode`/`equals` need to be overridden?
**Usually yes.** They were skipped in this lecture because they make **no difference for a single persist**. Once **select queries** are involved, a **properly implemented `equals` and `hashCode` is essential** — covered next lesson.

### Q: What is `SessionFactory` and how does it relate to the `EntityManagerFactory`?
- **`SessionFactory`** is **Hibernate-specific** (not part of JPA). 
- In Hibernate, **`EntityManagerFactory` acts as an adapter to JPA over `SessionFactory`**: instead of using the Hibernate-native way directly (`SessionFactory`), you use the **standard JPA contract** (`EntityManagerFactory`). 
- A deeper discussion comes in a later lesson.

### Q: Why pass a `HashMap` as the second parameter?
It's the way to pass **extra parameters/properties** to the implementation. Here it's **empty** because the example is minimal; later lessons will add real properties through it.

### Q: Is this the only way to create an `EntityManagerFactory` in Java code?
Different approaches exist/existed over time; the one shown is the **most used and recommended** that the instructor knows — treat it as **the** programmatic way for now.

### Q: Where should DB names/passwords be stored in real applications?
- **Non-secret, environment-dependent values** (e.g., DB URL/name): **application properties files or environment variables**.
- **Secrets (credentials):** always in a **vault** (or software specifically designed to protect secrets), and **injected as environment variables during deployment**.

> **Best practice:** Never hardcode — and never commit — credentials.

### Out-of-scope topics (deferred or not covered)

| Topic | Instructor's answer |
|---|---|
| Entity lifecycle, `merge`, `persist`, `remove`, entity manager details | **Later lessons** |
| Transaction isolation levels | Possibly not covered (treated in the Spring course) |
| Querydsl | **Not part of Hibernate** → not covered; **Criteria Query** *will* be covered |
| Envers | Not planned |
| Saga pattern / microservices | Architectural; **unrelated to persistence** → not covered |
| Spring Security | Not covered here |
| Negative consequences of choosing Hibernate | Will be addressed throughout the playlist |
| Spring Data / Hibernate integration | Possibly at the **end** of the playlist |

---

## 15. Lecture Summary & Key Takeaways

### ✅ Concepts
- [ ] **ORM** = mapping database entities to objects and their relationships (relational DBs only).
- [ ] **JPA (Jakarta Persistence API)** is a **specification**, formerly *Java* Persistence API (renamed after Java EE moved to the Eclipse Foundation).
- [ ] **Hibernate** is an **implementation** of JPA (others: EclipseLink); most widely used, default in Spring Data JPA / Spring Boot.
- [ ] JPA provides the **contracts** (`@Entity`, `@Id`, `EntityManager`, `EntityManagerFactory`, `PersistenceUnitInfo`) — that's why imports are `jakarta.persistence.*`.
- [ ] **Hibernate uses JDBC underneath** → you still need the **vendor JDBC driver**.
- [ ] **Entities = tables minus join tables.**

### ✅ ORM mindset
- [ ] Operations apply to the **persistence context**, **not directly to the DB**.
- [ ] The context is **mirrored to the DB at the end of the transaction (commit)**.
- [ ] **`persist` ≠ `INSERT`**; there is **no `update` operation** — changes to managed entities are synced automatically.
- [ ] Number of operations ≠ number of queries (could be fewer, even zero).
- [ ] **Keep contexts small**; large contexts hurt performance.
- [ ] **Inspect the queries** your app actually sends.
- [ ] JPA is **not a silver bullet**: avoid for **bulk/batch processing of huge data volumes**; ORM can be faster *or* slower than JDBC — "it depends".

### ✅ Setup & configuration
- [ ] Maven deps: **`hibernate-core`**, **JDBC driver** (MySQL here), and (for programmatic approach) **HikariCP**.
- [ ] **Approach 1:** `META-INF/persistence.xml` → unit **name**, **transaction type** (`RESOURCE_LOCAL` / `JTA`), **provider** (`HibernatePersistenceProvider`), driver/url/user/password; load with `Persistence.createEntityManagerFactory("name")`.
- [ ] **Approach 2:** implement **`PersistenceUnitInfo`** (name, provider, transaction type, `DataSource`, managed classes) and call `new HibernatePersistenceProvider().createContainerEntityManagerFactory(info, map)`.
- [ ] Both give the **same result**; learn both (Spring Boot-style apps use the programmatic idea).
- [ ] Chain: **config → `EntityManagerFactory` → `EntityManager` → persistence context**.
- [ ] `EntityManager` controls the **transaction** (`begin`/`commit`) and operates on the context.

### ✅ Entity basics
- [ ] Annotate class with **`@Entity`**; mark primary key with **`@Id`** (mandatory); columns → fields; add getters/setters.
- [ ] Managed class names must be **exact fully qualified names** (a one-letter typo caused the demo error).
- [ ] Duplicate primary keys fail on re-run → change the id.

### ⚠️ Warnings & best practices
> - **Never** use root/no-password users or hardcode credentials/URLs in real apps.
> - Keep config values in **properties/env variables**; keep **secrets in a vault**.
> - **Always close** `EntityManager`/factory (`try/finally`).
> - Learn the **framework itself** before relying on Spring Data JPA's abstraction.
> - Read the **JPA specification** to understand *why* things work the way they do.
> - Implement **`equals`/`hashCode`** properly once you start querying (next lesson).

### ▶️ Coming next
- More on **entities** and their **life cycles**, `persist`/`merge`/`remove`, proper **`equals`/`hashCode`**, `SessionFactory` vs. `EntityManagerFactory`, reading the **JPA specification**.
