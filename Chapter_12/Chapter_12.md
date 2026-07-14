# Chapter 12 — Using Data Sources in Spring Apps
### Revision Notes

---

## 1. The Big Picture: What Is a Data Source?

Almost every real app needs to store and retrieve data, and relational databases are the most common way to do this. Spring apps need a **data source** to talk to a database.

**This chapter covers:**
- What a data source is
- Configuring a data source in a Spring app
- Using `JdbcTemplate` to work with a database

![](1.png)

*(Progress map: Chapters 1–6 = fundamentals; Chapters 7–11 = web apps & REST endpoints; Chapter 12 = data persistence — "you are here")*

**Key definition:**
> A **data source** is a component that manages connections to the server handling the database (the **DBMS** — database management system).

![](2.png)

*(App's logic → uses → Data source → uses → JDBC driver → connects → DBMS)*

> **NOTE** — DBMS is software responsible for managing persisted data (add, change, retrieve) while keeping it secure. A DBMS manages the data in databases. A database is a persistent collection of data.

---

## 2. Why Not Just Use JDBC Directly?

**JDBC (Java Database Connectivity)** is the JDK's abstraction for talking to a relational database — interfaces like `Connection`, `Statement`, and `ResultSet` (package `java.sql`).

**The catch:** the JDK only provides the *abstractions*, not an *implementation* for a specific DBMS (MySQL, Postgres, Oracle, etc.). To connect to an actual database, you need a **JDBC driver** — a runtime dependency provided by the technology vendor.

![](3.png)

*(App → uses → JDBC abstractions from the JDK (Connection, ResultSet, Statement); JDBC driver implements these abstractions and connects to the DBMS)*

**The naive approach — `DriverManager`:**

```java
Connection con = DriverManager.getConnection(url, username, password);
```

This requests (and authenticates) a **new connection every time** the app needs one.

![](4.png)

*(App's logic → uses → JDBC DriverManager → connects → Database; caption: getting connections this way causes unnecessary network traffic and repeated authentication)*

**Analogy:** it's like a bartender checking your ID for every single beer you order, instead of once when you sit down.

---

## 3. Approach: Using a Data Source

A **data source** object manages connections efficiently:
- Provides a connection when the app needs one
- Creates a **new connection only when necessary** (reuses existing ones)
- Closes connections properly when releasing them

![](5.png)

*(App's logic → uses → Data source → uses → JDBC DriverManager → connects → Database; caption: the data source spares the app unnecessary connection/authentication overhead)*

> **NOTE** — A data source is an object whose responsibility is to manage the connections to a database server for the app. It makes sure your app efficiently requests connections, improving persistence layer performance.

**Default implementation:** For Java apps today, the most common data source implementation is **HikariCP** (Hikari connection pool). Spring Boot's convention configuration uses HikariCP as the default. More info: https://github.com/brettwooldridge/HikariCP

---

## 4. Approach: Using `JdbcTemplate` to Work with Persisted Data

Even with a data source, plain JDBC code is verbose:

```java
String sql = "INSERT INTO purchase (name, price) VALUES (?,?)";
try (PreparedStatement stmt = con.prepareStatement(sql)) {
  stmt.setString(1, name);
  stmt.setDouble(2, price);
  stmt.executeUpdate();
} catch (SQLException e) {
  // do something when an exception occurs
}
```

That's a lot of boilerplate just to insert one row. Spring's `JdbcTemplate` simplifies this dramatically.

**Why `JdbcTemplate`:**
- The **simplest** of Spring's relational-database tools
- Doesn't force you into any other persistence framework
- Best choice when you don't want extra dependencies
- A great starting point for learning Spring's persistence layer

**Steps to build an app with `JdbcTemplate`:**
1. Create a connection to the DBMS
2. Code the repository logic
3. Call the repository methods from the REST endpoint methods

---

### 4.1 Example Scenario: The `purchase` Table

The example app (project **"sq-ch12-ex1"**) stores purchase records from an online shop.

| Column | Description |
|---|---|
| `id` | Auto-incrementing primary key |
| `product` | Name of the purchased product |
| `price` | Purchase price |

![](6.png)

*(The purchase table: id / product / price columns, with sample rows — Spring Security in Action / Spring Quiddy / Debugging Java Apps)*

**Databases used in the book:** H2 (in-memory, great for examples & integration tests) and MySQL (free, easy to install locally). Any relational DB works, but SQL syntax may vary slightly between technologies.

> **NOTE** — The JDBC driver for H2 doesn't need to be added separately; it comes bundled with the H2 dependency.

**Class design:**

![](7.png)

*(PurchaseController — GET/POST /purchase — uses → PurchaseRepository — connects → Database; PurchaseRepository uses the JdbcTemplate tool, which uses a data source and connects via JDBC)*

> **NOTE** — A repository is a class responsible for working with a database.

---

### 4.2 Setting Up the Project

**Maven dependencies (`pom.xml`):**

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <scope>runtime</scope>
</dependency>
```

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-web` | REST endpoint capabilities |
| `spring-boot-starter-jdbc` | Capabilities to work with databases using JDBC |
| `h2` (scope `runtime`) | In-memory DB **and** its JDBC driver; not needed at compile time |

**Defining the schema (`schema.sql`):** Place this file in the Maven project's `resources` folder — Spring runs it automatically at startup.

![](8.png)

*(Project tree: src/main/resources contains application.properties and schema.sql, next to static/ and templates/ folders)*

```sql
CREATE TABLE IF NOT EXISTS purchase (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product varchar(50) NOT NULL,
    price double NOT NULL
);
```

> **NOTE** — Using `schema.sql` is fine for tutorials, but real-world apps need versioned database scripts. Look into **Flyway** (https://flywaydb.org/) or **Liquibase** (https://www.liquibase.org/) — beyond fundamentals, but worth learning next.

---

### 4.3 The Model Class

```java
public class Purchase {
  private int id;
  private String product;
  private BigDecimal price;
  // Omitted getters and setters
}
```

**⚠️ Why `BigDecimal` and not `double`?**
- `double`/`float` can **lose precision** during arithmetic (addition, subtraction) because of how Java stores them in memory.
- For sensitive data like prices, always use `BigDecimal`.
- Spring's tooling already knows how to work with `BigDecimal` — no extra conversion needed.

> **NOTE** — Use `BigDecimal`, not `double` or `float`, whenever you need accurate decimal precision.

---

### 4.4 Defining the Repository Bean

Just like `@Component` or `@Service`, Spring offers a focused stereotype annotation for repositories: **`@Repository`**.

```java
@Repository
public class PurchaseRepository {
}
```

**Where does the `JdbcTemplate` instance come from?**
When Spring Boot detects the H2 dependency in `pom.xml`, it **automatically configures** a `DataSource` and a `JdbcTemplate` bean — no manual setup needed (this is "Spring Boot magic," seen already in earlier chapters).

> If you use plain Spring (no Spring Boot), you must define the `DataSource` and `JdbcTemplate` beans yourself using `@Bean` methods (see section 6 below).

**Injecting `JdbcTemplate` via constructor injection:**

```java
@Repository
public class PurchaseRepository {

  private final JdbcTemplate jdbc;

  public PurchaseRepository(JdbcTemplate jdbc) {  // ← constructor injection
    this.jdbc = jdbc;
  }
}
```

---

### 4.5 Writing Data with `JdbcTemplate.update()`

Use `update()` for any data-mutating query: `INSERT`, `UPDATE`, or `DELETE`.

```java
@Repository
public class PurchaseRepository {

  private final JdbcTemplate jdbc;

  public PurchaseRepository(JdbcTemplate jdbc) {
    this.jdbc = jdbc;
  }

  public void storePurchase(Purchase purchase) {
    String sql = "INSERT INTO purchase VALUES (NULL, ?, ?)";
    jdbc.update(sql,
        purchase.getProduct(),
        purchase.getPrice());
  }
}
```

- `NULL` for the `id` column → the DBMS auto-generates it.
- `?` placeholders → replaced, in order, by the extra arguments passed to `update()`.
- `JdbcTemplate` handles the connection, statement creation, and exception handling for you.

---

### 4.6 Reading Data with `JdbcTemplate.query()` and `RowMapper`

To retrieve data, you write a `SELECT` query and provide a **`RowMapper`** — an object that tells `JdbcTemplate` how to convert each row of the `ResultSet` into your model object.

![](9.png)

*(Sequence diagram: JdbcTemplate → DataSource: requests connection (only new if needed) → sends SELECT query → gets ResultSet → calls RowMapper per row → gets a Purchase instance for each row)*

**Three steps `JdbcTemplate` follows for a `SELECT`:**
1. Get a DBMS connection (from the data source)
2. Send the query and retrieve the `ResultSet`
3. Map each row to a model instance via the `RowMapper`

```java
@Repository
public class PurchaseRepository {

  // ... constructor and storePurchase() omitted

  public List<Purchase> findAllPurchases() {
    String sql = "SELECT * FROM purchase";

    RowMapper<Purchase> purchaseRowMapper = (r, i) -> {
      Purchase rowObject = new Purchase();
      rowObject.setId(r.getInt("id"));
      rowObject.setProduct(r.getString("product"));
      rowObject.setPrice(r.getBigDecimal("price"));
      return rowObject;
    };

    return jdbc.query(sql, purchaseRowMapper);
  }
}
```

- Lambda parameter `r` → the `ResultSet` (current row's data)
- Lambda parameter `i` → the row number (`int`)
- `jdbc.query(sql, rowMapper)` → sends the query and returns a `List<Purchase>`

---

### 4.7 Exposing the Repository Through REST Endpoints

```java
@RestController
@RequestMapping("/purchase")
public class PurchaseController {

  private final PurchaseRepository purchaseRepository;

  public PurchaseController(PurchaseRepository purchaseRepository) {  // ← constructor injection
    this.purchaseRepository = purchaseRepository;
  }

  @PostMapping
  public void storePurchase(@RequestBody Purchase purchase) {
    purchaseRepository.storePurchase(purchase);
  }

  @GetMapping
  public List<Purchase> findPurchases() {
    return purchaseRepository.findAllPurchases();
  }
}
```

**Testing the endpoints:**

```bash
# Add a new purchase
curl -XPOST 'http://localhost:8080/purchase' \
  -H 'Content-Type: application/json' \
  -d '{
    "product" : "Spring Security in Action",
    "price" : 25.2
  }'

# Get all purchases
curl 'http://localhost:8080/purchase'
```

**Response:**
```json
[
  {
    "id": 1,
    "product": "Spring Security in Action",
    "price": 25.2
  }
]
```

---

## 5. Customizing the Data Source Configuration

The in-memory H2 database is great for tutorials, but production apps need a real DBMS (e.g., MySQL) — and often custom data source configuration.

### 5.1 Pointing to a Real Database via `application.properties`

**Project:** "sq-ch12-ex2" — switching from H2 to MySQL.

**Step 1 — Swap dependencies:** remove H2, add the MySQL JDBC driver.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>mysql</groupId>
  <artifactId>mysql-connector-java</artifactId>  <!-- ← MySQL JDBC driver -->
  <scope>runtime</scope>
</dependency>
```

**Step 2 — Configure the connection in `application.properties`:**

```properties
spring.datasource.url=jdbc:mysql://localhost/spring_quickly?useLegacyDatetimeCode=false&serverTimezone=UTC
spring.datasource.username=<dbms username>
spring.datasource.password=<dbms password>
spring.datasource.initialization-mode=always
```

| Property | Purpose |
|---|---|
| `spring.datasource.url` | Location of the database |
| `spring.datasource.username` / `.password` | Credentials to authenticate and obtain connections |
| `spring.datasource.initialization-mode=always` | Tells Spring Boot to run `schema.sql` (not needed for H2, which does this by default) |

> **⚠️ NOTE** — Storing passwords directly in `application.properties` is fine for tutorials only. In production, use a **secret vault** (beyond the scope of this book).

With just these changes, Spring Boot builds the `DataSource` bean automatically from the properties — the rest of the app's logic (repository, controller) doesn't change at all. Same `curl` tests as before apply.

---

### 5.2 Defining a Custom `DataSource` Bean

**Project:** "sq-ch12-ex3."

Sometimes Spring Boot's automatic `DataSource` isn't enough. Define your own `@Bean` when:
- You need a **specific `DataSource` implementation** chosen at runtime
- Your app connects to **more than one database** (need `@Qualifier` to distinguish them)
- You need to configure specific parameters (e.g., connection pool size) based on the runtime environment
- You use **plain Spring, not Spring Boot**

> If you declare your own `DataSource` bean, Spring Boot **won't** configure one for you — it detects the existing bean and steps aside.

```java
@Configuration
public class ProjectConfig {

  @Value("${custom.datasource.url}")
  private String datasourceUrl;

  @Value("${custom.datasource.username}")
  private String datasourceUsername;

  @Value("${custom.datasource.password}")
  private String datasourcePassword;

  @Bean
  public DataSource dataSource() {
    HikariDataSource dataSource = new HikariDataSource();  // ← HikariCP implementation
    dataSource.setJdbcUrl(datasourceUrl);
    dataSource.setUsername(datasourceUsername);
    dataSource.setPassword(datasourcePassword);
    dataSource.setConnectionTimeout(1000);  // ← e.g., how long to wait for a connection
    return dataSource;
  }
}
```

**Matching `application.properties` entries** (custom property names — any name works):

```properties
custom.datasource.url=jdbc:mysql://localhost/spring_quickly?useLegacyDatetimeCode=false&serverTimezone=UTC
custom.datasource.username=root
custom.datasource.password=
```

Running "sq-ch12-ex3" produces the same results as the previous two projects — the repository and controller code are untouched; only the way the `DataSource` bean is created has changed.

> **NOTE** — If reusing the same database as "sq-ch12-ex2" without cleaning the `purchase` table, previously inserted records will still show up.

---

## 6. Summary of Approaches

| Approach | When to use |
|---|---|
| Plain JDBC + `DriverManager` | Never in production — new connection per operation, poor performance |
| Data source (e.g., HikariCP) | Always — manages/reuses connections efficiently |
| `JdbcTemplate` | Simplest Spring persistence tool; great when you don't want extra framework dependencies |
| Spring Boot auto-configured `DataSource` | Default — Spring Boot builds it from detected dependencies + `application.properties` |
| Custom `DataSource` `@Bean` | Multiple databases, runtime-specific config, or plain Spring (no Boot) |


- يعني لما نحب نشتغل علي داتابيز حقيقة زي MySQL او ايا كان بنملي ال application.properities علي حسب هل اعتمد اعتماد كلي علي spring ولا هبني DataSource بنفسي.
فلو هعتمد علي سبرنج هبدأ ب كلمة spring قبل ال datasource.url or username or password 
و لو هعملها بنفسي بكريت Strings ب @Value بالاسامي اللي هتتجاب من ال application.properities و اعمل bean اللي هي ال DataSource هكريتها من HikariDataSource و اعمل set لل url, username, password و اي اعدادات تانية زي timeout مثلا و كدا.

- خلي بالك لو مثلا هتتصل بكذا داتابيز فلازم تعمل لكل واحدة الاتي:
  - ال Strings بتاعت ال connection جوا ال configuration و كذلك Bean لكل DataSource و بعدين Bean لكل JdbcTemplate بحيث بتاخد ال Datasource و هو متحدد ب Qualifier@ (عشان عندي كذا مصدر للداتا) و ارجع ال JdbcTemplate عشان لما استخدمها في ال Repository و خلي بالك اي Bean سواء Datasource او JdbcTemplate لازم اديلها name و انت بتكتب ال Bean عشان لما احددها بال Qualifier@
  - هتعمل ملف Repository لكل Datasource و بتحدد في كل واحدة هتستخدم انهي JdbcTemplate و خلاص (لانه اصلا في ال JdbcTemplate اثناء عملها في ال Bean زي ما كتبناها بتظبط ال Datasource جواها)  
---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Data source | Object that manages connections to a DBMS efficiently, reusing them instead of opening new ones per operation |
| DBMS | Software that manages persisted data (add, change, retrieve) securely |
| JDBC | Java's abstraction (via the JDK) for connecting to a relational database |
| JDBC driver | Runtime dependency, provided by the DB vendor, that implements the JDBC abstractions for a specific technology |
| `DriverManager` | The manual, non-pooled way to get a JDBC `Connection` — inefficient for production |
| HikariCP | The default connection-pool data source implementation used by Spring Boot |
| `JdbcTemplate` | Spring tool that simplifies JDBC code for querying/updating a database |
| `@Repository` | Stereotype annotation marking a class responsible for database access |
| `RowMapper` | Object that maps one row of a `ResultSet` to a model instance |
| `jdbc.update()` | Executes `INSERT`/`UPDATE`/`DELETE` queries |
| `jdbc.query()` | Executes `SELECT` queries, using a `RowMapper` to build the result list |
| `schema.sql` | Resource file Spring runs at startup to create the database structure (tutorials only — use Flyway/Liquibase in real projects) |
| `BigDecimal` | Correct type for precise decimal values (e.g., prices) — avoid `double`/`float` |
| `spring.datasource.*` properties | Let Spring Boot auto-configure a `DataSource` from `application.properties` |
| Custom `DataSource` `@Bean` | Needed for multiple databases, runtime-specific tuning, or non-Boot Spring apps |
