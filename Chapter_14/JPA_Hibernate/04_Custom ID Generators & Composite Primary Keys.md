# Lecture 4 — Primary Keys: Custom ID Generators & Composite Primary Keys (JPA / Hibernate)

> **Series context:** Lesson 4 of the JPA & Hibernate playlist. Lesson 3 introduced `@Id` and `@GeneratedValue` with the strategies `IDENTITY`, `SEQUENCE`, `TABLE`, `UUID`. This lesson finishes the primary-key topic.
> Prerequisites from earlier lessons: what an entity is, `persistence.xml` vs. programmatic persistence-unit setup, `EntityManagerFactory` → many `EntityManager`s, `@Column` / `@Table`, schema generation, `show_sql`.

---

## Table of Contents

1. [Recap: Why an Entity *Must* Have a Primary Key](#1-recap-why-an-entity-must-have-a-primary-key)
2. [Lesson Roadmap](#2-lesson-roadmap)
3. [Part 1 — Custom ID Generator](#3-part-1--custom-id-generator)
4. [Part 2 — Composite (Composed) Primary Keys](#4-part-2--composite-composed-primary-keys)
5. [Approach A: `@IdClass`](#5-approach-a-idclass)
6. [Approach B: `@Embeddable` + `@EmbeddedId`](#6-approach-b-embeddable--embeddedid)
7. [`equals()` and `hashCode()` on Key Classes (Mandatory)](#7-equals-and-hashcode-on-key-classes-mandatory)
8. [Finding an Entity by Composite Key](#8-finding-an-entity-by-composite-key)
9. [Q&A & Key Clarifications](#9-qa--key-clarifications)
10. [Preview of the Next Lesson](#10-preview-of-the-next-lesson)
11. [Lecture Summary & Key Takeaways](#11-lecture-summary--key-takeaways)

---

## 1. Recap: Why an Entity *Must* Have a Primary Key

- **Every JPA entity requires an identifier** (marked with `@Id`), regardless of the underlying database management system (DBMS).
- Some DBMSs allow a **table without a primary key**. That is **not possible for an entity**: the persistence context needs an identity to track each entity instance.
- If your domain has no natural single unique column, you must find **one column or a combination of columns that is unique**.
- **Worst case:** *all* columns of the table together form the unique combination (two identical rows make no sense anyway).

| Term | Meaning |
|---|---|
| **Simple primary key** | A single column identifies the row. |
| **Composed / composite primary key** | Two or more columns (up to *all* columns) together identify the row. |

> **Rule of Thumb:** Even a legacy database whose tables have **no primary key** must have a *unique identifier defined at the entity level* if you want to map those tables with Hibernate/JPA. Identifiers are mandatory for entities.

---

## 2. Lesson Roadmap

1. **Custom ID generator** — build your own generation logic instead of using a standard `@GeneratedValue` strategy.
2. **Composite primary keys** — two ways:
   - `@IdClass`
   - `@EmbeddedId` with an `@Embeddable` class

The demo project is a copy of a previous project: a simple entity with three fields, using the **programmatic** way of creating the persistence unit (an XML `persistence.xml` approach was shown in lesson 1; the end result is the same: you get an `EntityManagerFactory`, from which you create as many `EntityManager`s as needed).

---

## 3. Part 1 — Custom ID Generator

### 3.1 Why would you need one?

The standard strategies (`IDENTITY`, `SEQUENCE`, `TABLE`, `UUID`) cover most cases. But sometimes **the logic that produces the primary-key value is special**, e.g.:

- Legacy requirements
- A key value that must be **cryptographically signed** with a specific algorithm
- Any custom format / business rule for IDs

Such logic **does not come out of the box** with JPA or its implementation, so you write it yourself.

> **⚠️ Warning — leaving the specification:**
> `IdentifierGenerator` is **not part of the JPA specification**. It is **Hibernate-specific**.
> Using it ties your code to Hibernate: if you ever switch the JPA *implementation*, you must rewrite this part. (The instructor notes the likelihood of switching is very small, "probably zero", but you must be aware that you are outside the spec.)

**Mental model — specification vs. implementation:**

| | JPA (Specification) | Hibernate (Implementation) |
|---|---|---|
| What it is | The API/contract (`@Entity`, `@Id`, `@GeneratedValue`, …) | The library that does the work, plus extras |
| Custom generators | Not defined | `IdentifierGenerator` interface |
| Portability | Portable across providers | Provider-specific |

### 3.2 Step 1 — Create the generator class

The instructor keeps code organized in packages (e.g. a `generators` package) and never mixes all types together, even in examples.

**Start simple: a generator that just returns a random UUID** (to prove the mechanism works before adding complexity):

```java
package generators;

import org.hibernate.engine.spi.SharedSessionContractImplementor;
import org.hibernate.id.IdentifierGenerator;

import java.util.UUID;

// Hibernate-specific (NOT part of the JPA spec)
public class UuidGenerator implements IdentifierGenerator {

    // The only abstract method that must be implemented
    @Override
    public Object generate(SharedSessionContractImplementor session, Object object) {
        // Put ANY logic here that produces the primary key value
        return UUID.randomUUID().toString();
    }
}
```

### 3.3 Step 2 — Wire the generator to the entity

You **still use `@GeneratedValue`**, but instead of specifying a `strategy`, you reference the generator **by name**. The name is declared with `@GenericGenerator`, which maps the name to the generator **class**.

```java
@Entity
public class Employee {

    @Id
    @GeneratedValue(generator = "uuid_generator")
    @GenericGenerator(name = "uuid_generator", type = UuidGenerator.class)
    // Older code used: strategy = "generators.UuidGenerator"  -> `strategy` is now DEPRECATED
    //                  Use `type = <Class>.class` instead.
    private String id;

    private String name;
    private String address;

    // getters and setters
}
```

Key points:
- `@GenericGenerator(name = ..., type = ...)` — **`type`** replaces the deprecated **`strategy`** attribute and takes the actual class (`UuidGenerator.class`).
- `@GeneratedValue(generator = "...")` — refers to the generator **by name** instead of choosing a `GenerationType`.

### 3.4 Step 3 — Test it

```java
EntityManager em = emf.createEntityManager();
em.getTransaction().begin();

Employee e1 = new Employee();
e1.setName("George");
e1.setAddress("...");
// NOTE: we do NOT set the ID — it is expected to be generated automatically

em.persist(e1);              // puts the instance in the persistence context and marks it for persistence
em.getTransaction().commit();// at commit -> flush -> INSERT is sent to the DB
```

**Mental model — what `persist` does:**
> `persist()` **adds the instance to the persistence context** and marks it to be persisted. The actual `INSERT` is typically issued **at the end of the transaction** (flush/commit), when the JPA implementation *mirrors the context to the database*.

> **⚠️ Warning — schema auto-generation is for examples only.**
> The demo uses Hibernate's automatic schema generation (to save time writing DDL) together with `show_sql` (to see the executed queries).
> **Never use automatic schema generation in real-world applications.** You must be fully in control of dropping/creating/altering columns. Disable it and use a **versioned SQL-script migration tool** such as **Flyway** or **Liquibase** (the two the instructor has used most).

**Result:** the table is created, the `INSERT` runs, and the `ID` column contains a generated UUID. (Yes, UUID generation already exists via `GenerationType.UUID` — this step only demonstrates that *you* control the logic.)

### 3.5 Step 4 — A more realistic "can't-do-otherwise" example: sign the ID

The instructor's illustration (self-described as perhaps unrealistic, and from memory): a legacy system requires the primary key to be **UUID + a cryptographic signature**.

```java
public class UuidGenerator implements IdentifierGenerator {

    @Override
    public Object generate(SharedSessionContractImplementor session, Object object) {
        String primaryKeyValue = UUID.randomUUID().toString();

        try {
            // Demo only: in reality the private key would be stored/loaded, not generated per call
            KeyPairGenerator keyGen = KeyPairGenerator.getInstance("RSA");
            KeyPair keyPair = keyGen.generateKeyPair();
            PrivateKey privateKey = keyPair.getPrivate();

            Signature signature = Signature.getInstance("SHA256withRSA"); // no handy constant available
            signature.initSign(privateKey);
            signature.update(primaryKeyValue.getBytes());
            byte[] signed = signature.sign();

            // Final ID = <uuid> . <base64(signature)>
            return primaryKeyValue + "." + Base64.getEncoder().encodeToString(signed);

        } catch (Exception e) {            // simplified for the demo
            throw new RuntimeException(e);
        }
    }
}
```

> **Instructor's honesty note:** he is "not even sure" it makes real-world sense; the purpose is purely to show that arbitrary logic (here: cryptographic signing) can be injected into ID generation — something **no JPA implementation provides out of the box**.

### 3.6 Gotcha encountered live: "Data too long" → widen the column

After adding the signature, the insert failed with **"data is too long"**: the default `VARCHAR` length is **255**, and the new ID exceeded it.

**Fix:** use `@Column` to customize the column (the instructor picked an arbitrary `500`):

```java
@Id
@GeneratedValue(generator = "uuid_generator")
@GenericGenerator(name = "uuid_generator", type = UuidGenerator.class)
@Column(length = 500)
private String id;
```

Related notes:
- `@Column` offers many options: `length`, `unique`, `nullable`, `insertable`, `precision`, … Not only for `name`; use it for **any column-level particularity**.
- Likewise, `@Table` is used for **any table-level particularity**.

After the fix, the insert worked and the stored ID looked like `uuid.<long-base64-signature>`.

> **Practical caveat:** IDs like this are very long. They are poor candidates for indexing — think about how queries/lookups on such keys would behave. This was for demonstration only.

### 3.7 Q&A — "Can we apply Base64 before persisting?"

**Yes.** That is exactly what was done inside the generator: the signature bytes are Base64-encoded to a `String` *before* the value is returned as the ID, so what gets persisted is the encoded string.

---

## 4. Part 2 — Composite (Composed) Primary Keys

### 4.1 When do you need one?

When **no single field uniquely identifies the entity**, but a **combination of two or more** does.

**Example (`Product`):** the business logic has a `code` and a `number`.
- `code` alone is **not** unique.
- `number` alone is **not** unique.
- The **combination** `(code, number)` **is** unique → it must be the primary key.

Other fields (e.g. name, color, etc.) are just ordinary attributes.

### 4.2 Two approaches

| | **`@IdClass`** | **`@Embeddable` + `@EmbeddedId`** |
|---|---|---|
| Key class annotation | None (plain class) | `@Embeddable` |
| Fields in the entity | Key fields are **declared directly in the entity**, each marked with `@Id` | Entity holds **one field of the key type**, marked `@EmbeddedId` |
| Entity-level annotation | `@IdClass(KeyClass.class)` | None |
| Field names | Entity key fields **must have the same names** as in the key class | N/A (the key object is a single field) |
| Creating an entity | Set the individual fields on the entity | **Create the key object first**, set its values, then set the key on the entity |
| Resulting SQL/DDL | Identical composite PK | Identical composite PK |

> **Instructor's preference:** he is a bit more used to `@EmbeddedId`, but says the two are not very different in outcome.

### 4.3 Common requirements for **both** approaches

- The key class must **implement `Serializable`**. (The instructor questions whether this still makes sense today — it did in the past — **but the specification requires it**, so follow it.)
- The key class needs **getters and setters**.
- The key class must implement **`equals()` and `hashCode()`** (see [§7](#7-equals-and-hashcode-on-key-classes-mandatory)).
- **Composite keys cannot be auto-generated.** You can *define* them, but `@GeneratedValue` is not applicable; **you** provide the values.

---

## 5. Approach A: `@IdClass`

### 5.1 The key class

A separate class (in its own package, e.g. `keys`) that only declares **which fields make up the key**:

```java
package keys;

import java.io.Serializable;

public class ProductKey implements Serializable {   // Serializable is required by the spec

    private String code;
    private long number;

    // getters / setters
    // equals() and hashCode()  -> see section 7
}
```

### 5.2 The entity

```java
@Entity
@IdClass(ProductKey.class)          // declares the "prototype" of the composite key
public class Product {

    @Id
    private String code;            // name MUST match the field in ProductKey

    @Id
    private long number;            // name MUST match the field in ProductKey

    private String name;            // ordinary attributes
    private String color;

    // getters / setters
}
```

> **Rule of Thumb:** With `@IdClass`, **every field marked `@Id` in the entity must have a counterpart with the *same name* in the ID class.** If the names don't match, the JPA implementation can't map them and you get an error. (The instructor says you can try renaming one to see the failure.)

You can mark **more than two** fields with `@Id` if the key has more columns.

### 5.3 Using it

```java
Product p = new Product();
p.setCode("ABC");
p.setNumber(1);
p.setName("...");     // any other field
em.persist(p);        // inside a transaction, then commit
```

### 5.4 Verified result

- `CREATE TABLE` generated by Hibernate declares the **primary key over both columns** (`code`, `number`).
- Inspecting the table's **indexes** in the DB tool shows the PK defined on those two columns, and it is **unique**.
- The `INSERT` works as expected.

---

## 6. Approach B: `@Embeddable` + `@EmbeddedId`

The instructor adds a **second, otherwise identical entity (`Student`)** so both approaches coexist in the same example project (it is pushed to GitHub after the lesson). A student is identified in the university registry by `code` + `number`.

### 6.1 The key class

```java
package keys;

import jakarta.persistence.Embeddable;
import java.io.Serializable;

@Embeddable                                    // allows this type to be plugged into entities
public class StudentKey implements Serializable {

    private long number;
    private String code;

    // getters / setters
    // equals() and hashCode()  -> see section 7
}
```

### 6.2 The entity

Instead of declaring the key fields separately, the entity holds **one instance of the key type**:

```java
@Entity
public class Student {

    @EmbeddedId                    // NOT @Id — this is the difference
    private StudentKey id;

    private String name;

    // getters / setters
    // toString() (added later in the demo to print the student)
}
```

> **Note:** You can no longer use `@Id` here — you must use **`@EmbeddedId`**. The IDE error disappears once you do, confirming the field is recognized as the ID.

### 6.3 Using it (key object first!)

```java
StudentKey key = new StudentKey();
key.setCode("ABC");
key.setNumber(1);

Student s = new Student();
s.setId(key);            // assign the key INSTANCE to the entity
s.setName("John");

em.persist(s);           // inside a transaction, then commit
```

Order of operations: **create key → create entity → set key on entity → persist.**

### 6.4 Gotcha encountered live: *"Unable to locate persister"*

On the first run the app failed with **"unable to locate persister"**.

**Meaning:** the entity class is **not registered as a managed entity** in the persistence unit.
**Cause:** the persistence-unit info (set up in the first lessons) lists managed classes; earlier examples had `Employee`, `Product`, etc., but **`Student` was not added**.
**Fix:** add `Student` to the managed classes list, then rerun.

> **Rule of Thumb:** *"Unable to locate persister"* ⇒ **check that the entity is registered** (managed classes list in `persistence.xml` or in the programmatic persistence-unit info).

### 6.5 Verified result

- `Product` (approach A) and `Student` (approach B) generate **identical queries**/DDL.
- The Student table shows a **composite primary key** in the DB tool's inspector, just like Product.

---

## 7. `equals()` and `hashCode()` on Key Classes (Mandatory)

The instructor initially skipped this to focus on persistence and then corrected it "so you don't keep a bad habit".

- A composite key class **must** implement `equals()` and `hashCode()` to **define the uniqueness** of its fields.
- They are not needed for the simple `persist()` demonstration to work — **but you will hit problems with `find()` and queries** if you omit them.
- The instructor generated them with IntelliJ's built-in generator (for both `ProductKey` and `StudentKey`). That is fine, **but you can write them yourself** if you need something beyond what the IDE generates.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    StudentKey that = (StudentKey) o;
    return number == that.number && Objects.equals(code, that.code);
}

@Override
public int hashCode() {
    return Objects.hash(code, number);
}
```

> **Best Practice:** **Always** define `equals()` and `hashCode()` for composite key classes.

---

## 8. Finding an Entity by Composite Key

After switching schema generation to `none` for this step (so the existing table/data is reused) and commenting out the persist code:

```java
StudentKey key = new StudentKey();
key.setCode("ABC");
key.setNumber(1);

Student s = em.find(Student.class, key);   // pass the KEY OBJECT as the identifier
System.out.println(s);                      // add toString() to see the result clearly
```

Observations:
- `find` is an operation of the **`EntityManager`** — which is named "manager" because it **manages the persistence context**.
- The generated `SELECT` **automatically applies both key columns** in the `WHERE` clause — exactly as expected.
- The result was the existing student ("John") from the database. Initially the console printed an unhelpful object representation because `toString()` wasn't overridden; adding `toString()` proved it was really the `Student`.

---

## 9. Q&A & Key Clarifications

### Q: Does a composite primary key affect database search performance?

**Answer (to the best of the instructor's knowledge): Yes, it can — but it depends on the DBMS, not on JPA/Hibernate.**

- Different DBMS vendors implement indexing differently; some are more efficient than others.
- The effect is a **database-level** concern: using Hibernate or any other tool doesn't change it.
- Two or more key columns generally mean **some performance impact**, although modern DBMSs create smart indexes.
- **Key type matters too:** a single **numeric** key is easier for a DBMS to index than a **string** key.

### Q: Can we apply Base64 before persisting? → See [§3.7](#37-qa--can-we-apply-base64-before-persisting).

### Q: "Unable to locate persister" → See [§6.4](#64-gotcha-encountered-live-unable-to-locate-persister).

### Q: Can you make a tutorial about using different data sources? *(viewer request)*

The instructor agreed to cover it in the future, with these framing remarks:
- It really makes sense to **avoid** having multiple data sources where possible.
- But such situations exist in practice, and the different data sources are usually **segregated**.
- A future lesson will cover **how, when, and when *not*** to work with multiple data sources.

### Q: Can you generate composite primary keys?

**No.** You can *define* composite primary keys, but you **cannot auto-generate** them (no `@GeneratedValue` for them).

### Misconceptions to avoid

| Misconception | Reality |
|---|---|
| "Legacy tables without a PK can be mapped without an ID." | **No.** Hibernate/JPA entities **require** an identifier — define a unique column or combination of columns (worst case: all columns). |
| "Custom generators are part of JPA." | **No.** `IdentifierGenerator` is **Hibernate-specific**. |
| "`equals`/`hashCode` on a key class are optional since persist works without them." | They're **mandatory in practice** — `find` and queries depend on them. |
| "Automatic schema creation is fine in production." | **Never** — use Flyway/Liquibase. |

---

## 10. Preview of the Next Lesson

- Next topic: **relationships between entities**.
- In ORM frameworks you establish relationships among **objects**, just as you do among **tables**; object relationships are reflected as database relationships.
- A refresher is planned: physically, tables can only be related as **one-to-one** and **one-to-many**; logically, **many-to-many** exists too.
- Objects can also have **many-to-many** relationships, which reflect in the database through a **join table**.
- Likely split: the three relationship kinds across **three separate lessons**.

---

## 11. Lecture Summary & Key Takeaways

### ✅ Checklist for Quick Revision

**Primary key fundamentals**
- [ ] Every JPA entity **must** have an identifier, even if the DBMS allows PK-less tables.
- [ ] Simple PK = one column; composite PK = two or more columns (worst case, all columns).
- [ ] Legacy tables without PKs still need an entity-level identifier to be used with Hibernate.

**Custom ID generator**
- [ ] Implement Hibernate's **`IdentifierGenerator`** and override **`generate(...)`**.
- [ ] It is **Hibernate-specific**, *not* part of the JPA spec → provider lock-in.
- [ ] Wire it with `@GeneratedValue(generator = "name")` + `@GenericGenerator(name = "name", type = MyGenerator.class)`.
- [ ] `strategy` on `@GenericGenerator` is **deprecated** → use **`type`**.
- [ ] Use it only when logic can't be achieved with standard strategies (e.g. signing the ID).
- [ ] If the generated value is long, widen the column with `@Column(length = …)` (default is 255).
- [ ] `@Column` / `@Table` can customize any column/table particularity.

**Composite keys**
- [ ] Two approaches: **`@IdClass`** and **`@Embeddable` + `@EmbeddedId`**.
- [ ] Key class: **`Serializable`**, getters/setters, **`equals()` + `hashCode()`**.
- [ ] `@IdClass`: key fields declared in the entity with `@Id`; **names must match** the key class.
- [ ] `@EmbeddedId`: entity holds one key-object field; **create the key first**, set it on the entity, then persist.
- [ ] Composite keys **can't be auto-generated**.
- [ ] Both approaches produce **identical SQL / DDL**.
- [ ] Load with `em.find(Entity.class, keyObject)`.

**Troubleshooting & good habits**
- [ ] *"Unable to locate persister"* → register the entity in the persistence unit's managed classes.
- [ ] *"Data too long"* → increase column length via `@Column`.
- [ ] Don't use automatic schema generation in real applications → **Flyway / Liquibase**.
- [ ] Composite / string keys may cost performance vs. a single numeric key (DBMS-dependent, not JPA-related).
- [ ] Organize code in packages (`generators`, `keys`, …).

> **Final Rule of Thumb:** Prefer the standard `@GeneratedValue` strategies; reach for a custom `IdentifierGenerator` only when you truly need logic they can't provide, and use a composite key only when the business model has no single unique column — and when you do, always implement `Serializable`, `equals()`, and `hashCode()`.
