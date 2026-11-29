# Chapter 14 — Implementing Data Persistence with Spring Data
### Revision Notes

---

## 1. The Big Picture: What Is Spring Data?

Spring Data is a Spring ecosystem project that lets you build an app's persistence layer with minimum effort. It follows the framework's essential role: out-of-the-box capabilities you plug into your app, saving time and making the design easier to understand. Previous chapters (12 and 13) used JDBC directly; here you declare repository **interfaces** and let the framework supply the implementations.

**This chapter covers:**
- How Spring Data works
- Defining Spring Data repositories
- Using Spring Data JDBC to implement a Spring app's persistence layer

**Chapter roadmap:**
- Section 2 — what Spring Data is and why it's useful
- Section 3 — how Spring Data integrates into Spring apps
- Section 4 — a practical example with Spring Data JDBC (including custom repository operations)

**Key definition:**
> Spring Data is a Spring ecosystem project that simplifies persistence-layer development by providing implementations according to the persistence technology you use.

---

## 2. What Spring Data Is

With Spring Data you only write a few lines of code to define your app's repositories.

![](1.png)
*(Spring Data as a common abstraction layer between the app logic and the many persistence technologies)*

### 2.1 The Problem: Too Many Persistence Options

- **JDBC** — connects directly to a relational DBMS through a driver manager (used in chapters 12 and 13).
- **ORM frameworks** (e.g., Hibernate) — another common way to persist data in relational databases.
- **NoSQL technologies** — relational databases aren't the only option.
- Even for one technology there can be several approaches. For JDBC: `JdbcTemplate` (chapter 12) or the raw JDK interfaces (`Statement`, `PreparedStatement`, `ResultSet`, etc.).
- Each option has its own library, APIs, abstractions, and class design → **a lot of complexity**.

![](2.png)
*(Alternatives for persisting data: JDBC, MongoDB, Neo4J, other technologies)*

![](3.png)
*(Hibernate as a framework built on top of JDBC, adding to the variety of choices)*

> **NOTE** — Don't worry: you don't need to learn all of these at once. The JDBC knowledge from chapters 12 and 13 is enough as a foundation. They're mentioned only to show why Spring Data is valuable.

The question Spring Data answers: *"Can we implement persistence for all these technologies without learning a different approach for each?"* → **Yes.**

### 2.2 What Spring Data Does

- Provides a **common set of abstractions (interfaces)** for various persistence technologies → a similar approach for each technology.
- Lets you implement persistence operations **using only the abstractions**; Spring Data provides the implementations.
  - Less code → faster development.
  - Less code → easier to understand and maintain.

![](4.png)
*(Spring Data as a high-level layer over JDBC, Hibernate, MongoDB, Neo4J, etc.)*

Whichever technology you choose, with Spring Data you write persistence operations **in a similar way**.

---

## 3. How Spring Data Works

"Spring Data" generally refers to all capabilities the project gives your app to connect to one persistence technology or another (JDBC, Hibernate, MongoDB, etc.).

### 3.1 Modules and Dependencies

- Spring Data offers **separate, independent modules** per technology.
- You add them through different Maven dependencies.
- ⚠️ **There is no single "Spring Data" dependency** — one dependency per supported persistence fashion.

| Module | Used to connect to |
|---|---|
| Spring Data JDBC | A DBMS directly through JDBC |
| Spring Data Mongo | A MongoDB database |
| Spring Data JPA | JPA implementations such as Hibernate |

![](5.png)
*(An app using JDBC only needs the Spring Data JDBC module, added via its own dependency)*

Full list of modules: <https://spring.io/projects/spring-data>

### 3.2 The Core Contracts (Interfaces)

Whichever technology you use, Spring Data provides common interfaces you **extend** to define your app's persistence capabilities.

| Interface | What it gives you |
|---|---|
| `Repository` | Most abstract contract. A **marker interface** (declares no methods). Extending it makes Spring Data recognize your interface as a repository, but you inherit **no predefined operations** (no add, retrieve all, get by primary key). |
| `CrudRepository` | Simplest contract with persistence capabilities: **create, retrieve, update, delete** records. |
| `PagingAndSortingRepository` | Extends `CrudRepository`; adds **sorting** and retrieving records in **pages** (chunks of a specific number). |

![](6.png)
*(Contract hierarchy: Repository ← CrudRepository ← PagingAndSortingRepository)*

- `Repository` represents the top of the hierarchy; most likely you won't extend it directly.
- `CrudRepository` is one of the interfaces you'll extend most often.
- Extend `PagingAndSortingRepository` when you need pagination and sorting on reads.

### ⚠️ Important: Don't confuse `@Repository` with `Repository`

> **NOTE** — The `@Repository` annotation (chapter 4) is a **stereotype annotation** that tells Spring to add an instance of the annotated class to the application context. The `Repository` **interface** in this chapter is specific to Spring Data: you extend it (or an interface extending it) to define a Spring Data repository.

### 3.3 Why Multiple Interfaces? Interface Segregation

- Instead of one "fat" contract with every operation, Spring Data provides **several contracts that extend each other**.
- Your app implements **only the operations it needs**.
- This is a known principle called **interface segregation**.
- Example: if the app only needs CRUD, extend `CrudRepository` — you don't get sorting/paging operations, so the app stays simpler.

![](7.png)
*(`AccountRepository` extends `CrudRepository`; the framework provides a bean that `TransferService` injects via DI)*

- Spring Data adds a **bean implementing your interface** to the Spring context; other components simply inject it.
- Need paging and sorting on top of CRUD? Extend the more particular `PagingAndSortingRepository`.

![](8.png)
*(`AccountRepository` extending `PagingAndSortingRepository`, with the bean injected into `TransferService`)*

### 3.4 Technology-Specific Contracts

Some modules add contracts particular to their technology:

| Contract | Module | Notes |
|---|---|---|
| `JpaRepository` | Spring Data JPA | More particular than `PagingAndSortingRepository`; adds operations applicable only with technologies implementing the Jakarta Persistence API (JPA), such as Hibernate. |
| `MongoRepository` | Spring Data Mongo | Adds operations specific to MongoDB. |

![](9.png)
*(`JpaRepository` and `MongoRepository` extending `PagingAndSortingRepository` in the contract chain)*

- The app could still extend `CrudRepository` if it only needs CRUD.
- But technology-specific contracts are usually **more comfortable** to use with the technology they were made for.
- Example: `AccountRepository` extending `JpaRepository` (Spring Data JPA).

![](10.png)
*(`AccountRepository` extending `JpaRepository`, which sits below `PagingAndSortingRepository` in the hierarchy)*

---

## 4. Using Spring Data JDBC (Worked Example)

Goal: implement a Spring app's persistence layer with Spring Data JDBC — a plain repository **plus custom repository operations**.

### 4.1 The Scenario

Similar to chapter 13: an **electronic wallet** app managing users' accounts. We implement the **money transfer** use case, which has two steps:

1. **Withdraw** an amount from the sender's account.
2. **Deposit** the amount into the destination account.

![](11.png)
*(Money transfer in two steps: withdraw from the sender, then deposit to the receiver)*

> **NOTE** — The figure shows John sending $100 to Jane (John $1,000 → $900; Jane $500 → $600), while the app's demo at the end transfers $100 from **Jane to John**.

### 4.2 Project Setup

- Project: **"sq-ch14-ex1"**
- Database: **H2 in-memory** (as in chapter 12), to keep the example short.
- `account` table fields:

| Field | Description |
|---|---|
| `id` | Primary key; `INT` that self-increments |
| `name` | Name of the account's owner |
| `amount` | Amount of money the owner has in the account |

**Dependencies (`pom.xml`):**

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jdbc</artifactId> <!-- ← Spring Data JDBC module for the persistence layer -->
</dependency>
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <scope>runtime</scope>
</dependency>
```

**`schema.sql`** (in the Maven project's `resources` folder) — DDL to create the table:

```sql
create table account (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  amount DOUBLE NOT NULL
);
```

**`data.sql`** (in `resources`) — test records added at startup:

```sql
INSERT INTO account VALUES (NULL, 'Jane Down', 1000);
INSERT INTO account VALUES (NULL, 'John Read', 1000);
```

| File | Purpose |
|---|---|
| `schema.sql` | Creates the `account` table in the in-memory H2 database |
| `data.sql` | Inserts two test records used to verify the app |

### 4.3 The Model Class

`Account` models the table records: one field per column, with the proper type.

- ✅ For decimals, use `BigDecimal` instead of `double` or `float` to avoid precision issues in arithmetic.
- Spring Data needs to know **which field maps the primary key** (for operations such as retrieving by key) → mark it with `@Id`.

```java
public class Account {

  @Id // ← marks the primary key attribute
  private long id;
  private String name;
  private BigDecimal amount;

  // Omitted getters and setters
}
```
*(Listing 14.1 — The `Account` class that models the `account` table records)*

### 4.4 The Repository Interface

Only CRUD is needed → extend `CrudRepository`. All Spring Data interfaces take **two generic types**:

1. The **model class** (sometimes called *entity*) the repository is for.
2. The **primary key field type**.

```java
public interface AccountRepository
  extends CrudRepository<Account, Long> { // ← <model class, primary key type>
}
```
*(Listing 14.2 — Defining the Spring Data repository)*

Extending `CrudRepository` gives simple operations: get by primary key, get all records, delete records, etc. It **can't** provide every operation you could write in SQL → real apps need **custom operations**.

### 4.5 Custom Operations — Query from the Method Name

Often you don't even need to write SQL: Spring Data **interprets method names** by naming rules and builds the query behind the scenes.

Example: get all accounts for a given name → `findAccountsByName`.

```java
public interface AccountRepository
  extends CrudRepository<Account, Long> {

  List<Account> findAccountsByName(String name);
}
```
*(Listing 14.3 — Adding a repository operation to get all accounts with a specified name)*

![](12.png)
*(How the method name `findAccountsByName` maps to `SELECT * FROM account WHERE name = ?`)*

| Part of the method name | Translates to |
|---|---|
| `List<Account>` return type | Zero or more fetched records mapped to a list |
| `find` | `SELECT` |
| `Accounts` | what to select / `FROM account` |
| `ByName` | retrieve condition → `WHERE name = ?` |
| Method parameter (`String name`) | The query parameter's value |

- `findByName` would also work — Spring Data knows what to select because the method is in `AccountRepository`. The author used `findAccountsByName` to be more specific and make the operation name clear.

### ⚠️ Important: Method-Name Translation Is Not a Silver Bullet — Prefer `@Query`

It looks like magic, but the author **always recommends explicitly specifying the query**. Disadvantages of relying on the method name:

- ❌ Complex queries → very long, hard-to-read method names.
- ❌ A mistaken refactor of the method name can change app behavior unnoticed (not all apps are thoroughly tested).
- ❌ Unless the IDE gives hints, you must learn Spring Data's naming rules — and since you already know SQL, learning rules that only apply to Spring Data isn't advantageous.
- ❌ Performance: Spring Data translates names into queries **at app boot**, so startup is slower.

### 4.6 Custom Operations — `@Query`

Annotate the method with `@Query` to give the SQL that runs when the method is called.

- ✅ The method name becomes irrelevant — Spring Data uses your query instead of translating the name.
- ✅ More performant.

```java
public interface AccountRepository
  extends CrudRepository<Account, Long> {

  @Query("SELECT * FROM account WHERE name = :name") // ← named parameter
  List<Account> findAccountsByName(String name);
}
```
*(Listing 14.4 — Using `@Query` to specify the SQL for an operation)*

> **NOTE** — The parameter name in the query must match the method parameter's name, with **no space** between the colon (`:`) and the parameter name.

### 4.7 Operations That Change Data — `@Modifying`

`@Query` is used the same way for any query, but if the query **changes data** (`UPDATE`, `INSERT`, or `DELETE`), the method must **also** be annotated with `@Modifying`.

```java
public interface AccountRepository
  extends CrudRepository<Account, Long> {

  @Query("SELECT * FROM account WHERE name = :name")
  List<Account> findAccountsByName(String name);

  @Modifying // ← required for methods that change data
  @Query("UPDATE account SET amount = :amount WHERE id = :id")
  void changeAmount(long id, BigDecimal amount);
}
```
*(Listing 14.5 — Defining a modifying operation in the repository)*

### 4.8 Using the Repository in the Service

Use DI to get a bean implementing `AccountRepository` wherever needed. You only wrote the interface — **Spring Data creates a dynamic implementation and adds it as a bean** in the context. Spring (chapter 5) finds a bean implementing the requested interface type.

```java
@Service
public class TransferService {

  private final AccountRepository accountRepository;

  public TransferService(AccountRepository accountRepository) { // ← constructor injection
    this.accountRepository = accountRepository;
  }
}
```
*(Listing 14.6 — Injecting the repository in the service class)*

**The transfer use case:** uses `AccountRepository` to read account details and change amounts. `@Transactional` (chapter 13) wraps the logic in a transaction so data isn't corrupted if an operation fails.

```java
@Service
public class TransferService {

  private final AccountRepository accountRepository;

  public TransferService(AccountRepository accountRepository) {
    this.accountRepository = accountRepository;
  }

  @Transactional // ← one transaction; avoids inconsistencies if any instruction fails
  public void transferMoney(
      long idSender,
      long idReceiver,
      BigDecimal amount) {

    Account sender =                                      // ← get sender and receiver details
        accountRepository.findById(idSender)
            .orElseThrow(() -> new AccountNotFoundException());

    Account receiver =
        accountRepository.findById(idReceiver)
            .orElseThrow(() -> new AccountNotFoundException());

    BigDecimal senderNewAmount =                          // ← subtract from sender
        sender.getAmount().subtract(amount);

    BigDecimal receiverNewAmount =                        // ← add to receiver
        receiver.getAmount().add(amount);

    accountRepository                                     // ← change amounts in the database
        .changeAmount(idSender, senderNewAmount);

    accountRepository
        .changeAmount(idReceiver, receiverNewAmount);
  }
}
```
*(Listing 14.7 — Implementing the transfer money use case)*

Steps in the method:
1. Get the sender's and receiver's account details.
2. Calculate new amounts (subtract from sender, add to receiver).
3. Change the amounts in the database.

`AccountNotFoundException` is a simple runtime exception:

```java
public class AccountNotFoundException extends RuntimeException {
}
```

**Service methods for retrieving data** (used when testing). `findAll()` isn't written by us — `AccountRepository` **inherits it from `CrudRepository`**.

```java
@Service
public class TransferService {

  // Omitted code

  public Iterable<Account> getAllAccounts() {
    return accountRepository.findAll(); // ← inherited from CrudRepository
  }

  public List<Account> findAccountsByName(String name) {
    return accountRepository.findAccountsByName(name);
  }
}
```
*(Listing 14.8 — Adding service methods to retrieve account details)*

### 4.9 Exposing the Use Cases via REST

**Transfer endpoint** — account IDs and amount come from the HTTP request body:

```java
@RestController
public class AccountController {

  private final TransferService transferService;

  public AccountController(TransferService transferService) {
    this.transferService = transferService;
  }

  @PostMapping("/transfer")
  public void transferMoney(
      @RequestBody TransferRequest request // ← sender/receiver IDs and amount in the body
  ) {
    transferService.transferMoney( // ← execute the money transfer use case
        request.getSenderAccountId(),
        request.getReceiverAccountId(),
        request.getAmount());
  }
}
```
*(Listing 14.9 — Exposing the transfer money use case with a REST endpoint)*

**`TransferRequest` DTO** mapping the request body:

```java
public class TransferRequest {

  private long senderAccountId;
  private long receiverAccountId;
  private BigDecimal amount;

  // Omitted getters and setters
}
```

**Fetch endpoint** — optional `name` request parameter:

```java
@RestController
public class AccountController {

  // Omitted code

  @GetMapping("/accounts")
  public Iterable<Account> getAllAccounts(
      @RequestParam(required = false) String name // ← optional parameter
  ) {
    if (name == null) {                              // ← no name: return all accounts
      return transferService.getAllAccounts();
    } else {                                         // ← name given: only that name's accounts
      return transferService.findAccountsByName(name);
    }
  }
}
```
*(Listing 14.10 — Implementing an endpoint to retrieve account details)*

### 4.10 Running the App

**Step 1 — check all accounts:**

```bash
curl http://localhost:8080/accounts
```

```json
[
  {"id":1,"name":"Jane Down","amount":1000.0},
  {"id":2,"name":"John Read","amount":1000.0}
]
```

**Step 2 — transfer $100 from Jane to John:**

```bash
curl -XPOST -H "content-type:application/json" -d '{"senderAccountId":1, "receiverAccountId":2, "amount":100}' http://localhost:8080/transfer
```

**Step 3 — check accounts again** (`curl http://localhost:8080/accounts`): Jane now has $900, John $1,100.

```json
[
  {"id":1,"name":"Jane Down","amount":900.0},
  {"id":2,"name":"John Read","amount":1100.0}
]
```

**Step 4 — filter by name:**

```bash
curl http://localhost:8080/accounts?name=Jane+Down
```

```json
[
  {
    "id": 1,
    "name": "Jane Down",
    "amount": 900.0
  }
]
```

---

## 5. Chapter Summary Points (From the Book)

- Spring Data is a Spring ecosystem project that eases implementing the persistence layer. It provides an **abstraction layer over multiple persistence technologies** and a **common set of contracts**.
- Repositories are interfaces extending standard contracts:
  - `Repository` — provides no persistence operation.
  - `CrudRepository` — simple CREATE, READ, UPDATE, DELETE operations.
  - `PagingAndSortingRepository` — extends `CrudRepository`; adds pagination and sorting of fetched records.
- Choose the **module according to the persistence technology**: JDBC → Spring Data JDBC; NoSQL such as MongoDB → Spring Data Mongo.
- Extending a contract **inherits its operations**; custom operations are defined as methods in the repository interface.
- `@Query` defines the SQL query run for a specific repository method.
- With no `@Query`, Spring Data **translates the method name** into SQL. The name must follow Spring Data's rules; if Spring Data can't resolve it, ⚠️ the **app fails to start and throws an exception**.
- ✅ Prefer `@Query` over name translation. Name translation:
  - creates long, hard-to-read names for complex operations (hurts maintainability);
  - slows app initialization (names are translated at boot);
  - requires learning Spring Data's naming convention;
  - risks changing behavior through an incorrect rename/refactor.
- Any operation that changes data (`INSERT`, `UPDATE`, `DELETE`) must be annotated with `@Modifying`.

---

## 6. Summary of All Approaches

| Approach | Syntax / Tool | When to use |
|---|---|---|
| Marker repository | `extends Repository<T, ID>` | Top of the hierarchy; no predefined operations; rarely extended directly |
| Basic CRUD repository | `extends CrudRepository<Account, Long>` | App only needs create/read/update/delete |
| Paging and sorting | `extends PagingAndSortingRepository<T, ID>` | Need sorting and/or paged reads on top of CRUD |
| Technology-specific contract | `JpaRepository`, `MongoRepository` | Using Spring Data JPA (e.g., Hibernate) or Spring Data Mongo and want technology-specific operations |
| Inherited operations | `findById(...)`, `findAll()` | Standard operations come free from the extended contract |
| Query from method name | `List<Account> findAccountsByName(String name);` | Simple queries only; ❌ not recommended (readability, refactor risk, naming rules, slower startup) |
| Explicit query | `@Query("SELECT * FROM account WHERE name = :name")` | ✅ Recommended way to define custom operations |
| Data-changing query | `@Modifying` + `@Query("UPDATE ...")` | Any `INSERT`, `UPDATE`, or `DELETE` operation |

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Spring Data | Spring ecosystem project that simplifies the persistence layer by providing implementations for repository interfaces per persistence technology. |
| Spring Data module | Independent per-technology library (JDBC, Mongo, JPA…) added through its own Maven dependency; there is no single "Spring Data" dependency. |
| Spring Data JDBC | Module for connecting to a DBMS directly through JDBC (`spring-boot-starter-data-jdbc`). |
| `Repository` | Marker interface at the top of the contract hierarchy; declares no methods. |
| `CrudRepository` | Contract providing simple create, retrieve, update, delete operations. |
| `PagingAndSortingRepository` | Extends `CrudRepository`; adds sorting and paged retrieval. |
| `JpaRepository` | Spring Data JPA contract with operations specific to JPA implementations such as Hibernate. |
| `MongoRepository` | Spring Data Mongo contract with MongoDB-specific operations. |
| Interface segregation | Principle behind multiple small contracts: extend only what your app needs. |
| `@Repository` vs `Repository` | `@Repository` is a stereotype annotation (chapter 4); `Repository` is the Spring Data interface — don't confuse them. |
| `@Id` | Marks the model attribute that maps the table's primary key. |
| Generic types of a Spring Data interface | First: the model class (entity); second: the primary key type. |
| Method-name query | `find…By…` method names are translated by Spring Data into SQL (`find` → SELECT, `By…` → WHERE); works but not recommended. |
| `@Query` | Specifies the SQL for a repository method; named parameters use `:name` matching the method parameter. |
| `@Modifying` | Required (with `@Query`) on methods that run `INSERT`, `UPDATE`, or `DELETE`. |
| `@Transactional` | Wraps the transfer use case in a transaction so failures don't leave inconsistent data. |
| Repository bean | Spring Data dynamically implements your repository interface and adds it to the context for DI. |
| `BigDecimal` | Recommended over `double`/`float` for decimal values to avoid precision issues. |

---
