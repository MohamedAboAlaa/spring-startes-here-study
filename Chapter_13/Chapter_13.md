
# Chapter 13 — Using Transactions in Spring Apps
### Revision Notes

---

## 1. The Big Picture: Why Do We Need Transactions?

When managing data, we must keep it **accurate and consistent**. Some use cases involve **multiple steps that change data**, and if one step fails after another already succeeded, the data becomes inconsistent.

**The scenario used throughout this chapter:** an electronic wallet app that transfers money from one account to another. A simplistic transfer implementation has two steps:

1. Withdraw money from the source account.
2. Deposit money into the destination account.

> *(John wants to transfer $100 to Jane. Step 1: withdraw $100 from John's account — John: $900, Jane: $500. Step 2: deposit $100 into Jane's account — John: $900, Jane: $600.)*

![](1.png)

### The Problem: What if Step 2 Fails?

Both steps are **mutable data operations**, and both need to succeed for the transfer to be correct. If step 1 finishes but step 2 fails, the data becomes inconsistent — money disappears.

**Example:** John had $1,000, Jane had $500. After withdrawing $100 from John (step 1 succeeds → John has $900), the deposit into Jane's account (step 2) fails. Result: John has $900, Jane still has $500 — **$100 is lost**.

> *(Step 2 fails with a red X over the deposit; John ends up with $900, Jane still has $500 — the $100 is lost)*

![](2.png)

To avoid this, we need to guarantee that **either both steps execute correctly, or neither does**. This is what transactions give us.

---

## 2. Transactions

A **transaction** is a defined set of mutable operations that either **all execute correctly together, or none execute at all**. This property is called **atomicity**.

**How it works:** start a transaction before step 1, close it after step 2.

- If both steps succeed → the transaction **commits** → the app persists all changes.
- If any step fails → the transaction **rolls back** → the app restores the data to how it was when the transaction started.

> *(Transaction wraps step 1 and step 2 in a dashed box: "The transaction starts here" → Step 1 → Step 2 fails → "The transaction rolls back here" → John still owns $1,000, Jane still owns $500)*

![](3.png)

> **COMMIT** — The successful end of a transaction, when the app stores all the changes made by the transaction's mutable operations.

> **ROLLBACK** — The transaction ends with rollback when the app restores the data to how it looked at the beginning of the transaction, to avoid data inconsistencies.

---

## 3. How Transactions Work in Spring

Behind the scenes, a **Spring AOP aspect** implements transaction behavior. An aspect is a piece of code that intercepts specific methods' execution.

To mark a method that Spring should wrap in a transaction, use the **`@Transactional`** annotation. Spring configures the aspect for you — you never write it yourself.

> *(Controller calls a `@Transactional` service method → Spring transaction aspect intercepts: try { start transaction; call intercepted method; commit transaction } catch (RuntimeException e) { rollback transaction })*

![](4.png)

**Default aspect logic:**
- If the intercepted method throws **any runtime exception** → the aspect **rolls back** the transaction.
- If the method completes **without** throwing a runtime exception → the transaction **commits**.

### ⚠️ Important: The Exception Must Be *Thrown*, Not Just Occur

It's not enough for an exception to occur somewhere inside the method — the method must **propagate (throw) it out** so the aspect can see it. If the method **catches** the exception internally and doesn't rethrow it, the aspect never learns about the failure and **commits** the transaction anyway.

> *(Service method wraps its logic in a try-catch that swallows the RuntimeException; the aspect never sees it, so it still commits the transaction)*

![](5.png)

### 📦 Sidebar: What About Checked Exceptions?

- **Checked exceptions** (must be declared with `throws` or handled, or the code won't compile) do **NOT** trigger a rollback by default.
- Spring's default: only **runtime exceptions** cause a rollback.
- Reasoning: a checked exception is a *controlled* scenario the developer already knows about (because of the `throws` clause), not an unexpected inconsistency risk.
- You **can** change this default: `@Transactional` has attributes to specify which exceptions (including checked ones) should trigger a rollback.
- **Recommendation:** keep it simple — rely on the framework's default behavior unless you have a specific need.

- الـ Checked Exceptions (زي IOException) كان مفهومها إنها "ظروف خارجية متوقعة وممكن السيستم يتعافى منها من غير ما نهد المعبد".
مثال: أنت بتبعت إيميل للزبون تأكيد على عملية الشراء، السيرفر بتاع الإيميل وقع فرما IOException. هل عشان الإيمير متبعتش، نقوم لغيين عملية الشراء والفلوس اللي اتسحبت في الداتابيز؟ البزنس يقولك: "لا طبعاً! سيب البيعة تمت في الداتابيز بنجاح، واعمل ميكانيزم تاني يعيد إرسال الإيميل لاحقاً". عشان كده سبرنج قال: أنا مش هعمل رول باك تلقائي مع ال Checked Exceptions، وهسيب المهندس يقرر بالبيزنس لوجيك بتاعه هيتصرف إزاي.
- المفاجأة الكبرى: ماذا عن الـ SQLException؟ أنت سألت عن الـ SQLException (وهي Checked Exception فعلاً). المفروض على كلام سبرنج إنه ما يعملش رول باك لو حصلت! لكن في الحقيقة هي بتعمل رول باك فوراً! ليه؟
لأن سبرنج جواه ميزة عبقرية اسمها Exception Translation. سبرنج في طبقة الـ Data (زي Spring Data JPA أو Hibernate) بيلقط الـ SQLException المعقدة والـ Checked دي من الـ DB Driver، ويقوم مترجمها لـ Runtime Exception تابعة لسبرنج نفسه (زي DataAccessException أو ConstraintViolationException). وبما إنها اتقلبت الـ Runtime Exception، فالـ Proxy بيلقطها ويعمل Rollback تلقائي! يعني أنت محمي تماماً من مشاكل الداتابيز.

- طب لو عايز القط ال Checked Exceptions؟ بستخدم rollbackFor مثلا زي كدا: @Transactional(rollbackFor = IOException.class) يعني بحط اسم الكلاس بتاع ال Exception بحيث هعامله معاملة ال Unchecked و اوقف الدنيا لما يحصل مشكلة جوا يعني و انا بعمل اي ميثود هحط عليها @Transactional لازم احط في الاعتبار ال checked exceptions و احدد هل ههندلها ب ميكانيزم تاني لو حصلت (تهندلها ب ميكانيزم تاني يعني باستخدام try-catch لل Exception ده) ولا اوقف الدنيا كلها و اعاملها زي ال unchecked عن طريق ال rollbackFor.

- يعني يسطا عشان التسهيل عليك اي Custom Exception Class من صنع ايديك خليه يورث من RuntimeException عشان لما تحصل مشكلة تعمل throw لل Exception بتاعك ده و بما انه RuntimeException فهيتمسك و يتعمل rollback
---

## 4. Using Transactions in a Spring App

### 4.1 The Example App: Electronic Wallet Backend

We build the backend for a money-transfer use case using:
- A database table `account` (id, name, amount).
- A **repository** layer to access/change the data.
- A **service** layer implementing the business logic (`transferMoney()`), wrapped in a transaction.
- A **controller** layer exposing the use case via a REST endpoint.

> *(Class design: AccountController --POST /transfer--> TransferService.transferMoney() --> AccountRepository --> DATABASE (account table))*

![](6.png)

### 4.2 Project Setup

Project uses Spring Boot + Spring JDBC + H2 in-memory database.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jdbc</artifactId>
</dependency>
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <scope>runtime</scope>
</dependency>
```

**`schema.sql`** — creates the `account` table:

```sql
create table account (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  amount DOUBLE NOT NULL
);
```

**`data.sql`** — seeds two test accounts:

```sql
INSERT INTO account VALUES (NULL, 'Helen Down', 1000);
INSERT INTO account VALUES (NULL, 'Peter Read', 1000);
```

### 4.3 The Model Class

```java
public class Account {
  private long id;
  private String name;
  private BigDecimal amount;
  // Omitted getters and setters
}
```

### 4.4 The Repository Layer (`JdbcTemplate`)

Needed capabilities:
1. Find an account by ID.
2. Update an account's amount.
3. (For testing) Get all accounts.

```java
@Repository
public class AccountRepository {

  private final JdbcTemplate jdbc;

  public AccountRepository(JdbcTemplate jdbc) {   // ← constructor DI
    this.jdbc = jdbc;
  }

  public Account findAccountById(long id) {
    String sql = "SELECT * FROM account WHERE id = ?";
    return jdbc.queryForObject(sql, new AccountRowMapper(), id);
  }

  public void changeAmount(long id, BigDecimal amount) {
    String sql = "UPDATE account SET amount = ? WHERE id = ?";
    jdbc.update(sql, amount, id);
  }

  public List<Account> findAllAccounts() {
    String sql = "SELECT * FROM account";
    return jdbc.query(sql, new AccountRowMapper());
  }
}
```

**The `RowMapper`** tells `JdbcTemplate` how to map a result-set row to an `Account` object:

```java
public class AccountRowMapper implements RowMapper<Account> {
  @Override
  public Account mapRow(ResultSet resultSet, int i) throws SQLException {
    Account a = new Account();
    a.setId(resultSet.getInt("id"));
    a.setName(resultSet.getString("name"));
    a.setAmount(resultSet.getBigDecimal("amount"));
    return a;
  }
}
```

### 4.5 The Service Layer — Where `@Transactional` Lives

Logic of `transferMoney()`:
1. Get the sender's and receiver's account details.
2. Compute the sender's new amount (current − transferred amount).
3. Compute the receiver's new amount (current + transferred amount).
4. Persist both new amounts (two mutable operations → must be wrapped in a transaction).

```java
@Service
public class TransferService {

  private final AccountRepository accountRepository;

  public TransferService(AccountRepository accountRepository) {
    this.accountRepository = accountRepository;
  }

  @Transactional   // ← wraps this method's execution in a transaction
  public void transferMoney(long idSender,
                             long idReceiver,
                             BigDecimal amount) {

    Account sender = accountRepository.findAccountById(idSender);
    Account receiver = accountRepository.findAccountById(idReceiver);

    BigDecimal senderNewAmount = sender.getAmount().subtract(amount);
    BigDecimal receiverNewAmount = receiver.getAmount().add(amount);

    accountRepository.changeAmount(idSender, senderNewAmount);
    accountRepository.changeAmount(idReceiver, receiverNewAmount);
  }
}
```

> *(Sequence diagram: transaction scope box wraps SELECT sender, SELECT receiver, calculate new amounts, UPDATE source, UPDATE destination — commit happens right after the method ends successfully)*

![](7.png)

### 📦 Sidebar: Using `@Transactional` on the Class

`@Transactional` can be placed on the **class** instead of each method — it then applies to **all** methods of that class. This is common in real apps, since most service-class methods represent use cases that should all be transactional.

```java
@Service
@Transactional          // ← applies to every method in the class
public class TransferService {
  // Omitted code
  public void transferMoney(long idSender, long idReceiver, BigDecimal amount) {
    // Omitted code
  }
}
```

**Rule:** if `@Transactional` is used on both the class and a specific method, the **method-level** configuration overrides the class-level one.

![](t1.webp)

### 4.6 Adding a Read-Only Use Case

For testing purposes, add a method to retrieve all accounts:

```java
@Service
public class TransferService {
  // Omitted code
  public List<Account> getAllAccounts() {
    return accountRepository.findAllAccounts();
  }
}
```

### 4.7 The Controller Layer

```java
@RestController
public class AccountController {

  private final TransferService transferService;

  public AccountController(TransferService transferService) {
    this.transferService = transferService;
  }

  @PostMapping("/transfer")                       // ← POST, since it changes data
  public void transferMoney(@RequestBody TransferRequest request) {
    transferService.transferMoney(
        request.getSenderAccountId(),
        request.getReceiverAccountId(),
        request.getAmount());
  }

  @GetMapping("/accounts")
  public List<Account> getAllAccounts() {
    return transferService.getAllAccounts();
  }
}
```

**DTO** modeling the request body:

```java
public class TransferRequest {
  private long senderAccountId;
  private long receiverAccountId;
  private BigDecimal amount;
  // Omitted code
}
```

> `TransferRequest` is a **DTO (Data Transfer Object)** — its only job is to model data exchanged between two apps over HTTP.

---

## 5. Testing the Happy Path (Successful Transaction)

**Step 1 — check initial state:**

```
curl http://localhost:8080/accounts
```
```json
[
  {"id":1,"name":"Helen Down","amount":1000.0},
  {"id":2,"name":"Peter Read","amount":1000.0}
]
```

**Step 2 — transfer $100 from Helen (id 1) to Peter (id 2):**

```
curl -XPOST -H "content-type:application/json" \
  -d '{"senderAccountId":1,"receiverAccountId":2,"amount":100}' \
  http://localhost:8080/transfer
```

**Step 3 — check the result:**

```
curl http://localhost:8080/accounts
```
```json
[
  {"id":1,"name":"Helen Down","amount":900.0},
  {"id":2,"name":"Peter Read","amount":1100.0}
]
```

Works as expected — Helen: $900, Peter: $1,100.

> **NOTE** — Never trust that something works until you've tested it properly. Until tested, a feature is in a "Schrödinger state": it both works and doesn't work at the same time.

---

## 6. Testing the Rollback Path (Simulated Failure)

To *prove* the rollback actually works, add one line that throws a `RuntimeException` at the **end** of `transferMoney()` — **after** both `changeAmount()` calls have already executed:

```java
@Service
public class TransferService {
  // Omitted code

  @Transactional
  public void transferMoney(long idSender, long idReceiver, BigDecimal amount) {
    Account sender = accountRepository.findAccountById(idSender);
    Account receiver = accountRepository.findAccountById(idReceiver);

    BigDecimal senderNewAmount = sender.getAmount().subtract(amount);
    BigDecimal receiverNewAmount = receiver.getAmount().add(amount);

    accountRepository.changeAmount(idSender, senderNewAmount);
    accountRepository.changeAmount(idReceiver, receiverNewAmount);

    throw new RuntimeException("Oh no! Something went wrong!");   // ← simulated failure
  }
}
```

> *(Same sequence diagram as 13.7, but after both UPDATE calls, the method throws a runtime exception; the transaction rolls back, restoring the data to its pre-transaction state)*

![](8.png)

### Test Run

**Before:**
```json
[
  {"id":1,"name":"Helen Down","amount":1000.0},
  {"id":2,"name":"Peter Read","amount":1000.0}
]
```

**Call the transfer endpoint** (same as before) → the service throws the `RuntimeException`, the client receives an HTTP **500** error, and the console shows:

```
java.lang.RuntimeException: Oh no! Something went wrong!
  at com.example.services.TransferService.transferMoney(TransferService.java:30)
  at com.example.services.TransferService$$FastClassBySpringCGLIB$$338bad6b.invoke(<generated>)
  at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:218)
```

**After** — check accounts again:
```json
[
  {"id":1,"name":"Helen Down","amount":1000.0},
  {"id":2,"name":"Peter Read","amount":1000.0}
]
```

**The data is unchanged**, even though both `changeAmount()` UPDATE statements already executed inside the method. This proves the transaction **rolled back** correctly: when the Spring transaction aspect received the runtime exception, it restored the data to how it was before the transaction started.

---

## 7. Summary of Key Rules

| Rule | Detail |
|---|---|
| Atomicity | A transaction's operations either **all** succeed or **none** do |
| Commit | Transaction ends successfully → all changes persisted |
| Rollback | Any step fails → data restored to pre-transaction state |
| `@Transactional` | Marks a method (or class) for Spring to wrap in a transaction |
| Mechanism | A Spring AOP aspect intercepts the annotated method |
| Default rollback trigger | Any **unchecked (runtime) exception** thrown out of the method |
| Checked exceptions | Do **NOT** trigger rollback by default (can be configured via `@Transactional` attributes) |
| Critical gotcha | The exception must be **thrown out of the method**, not caught and swallowed internally |
| Class-level `@Transactional` | Applies to all methods in the class; method-level annotation overrides it |

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Transaction | A set of mutable operations that execute entirely or not at all (atomicity) |
| Commit | Successful transaction end — all changes are persisted |
| Rollback | Failed transaction — data is restored to its state before the transaction began |
| `@Transactional` | Annotation that tells Spring to wrap a method (or all methods of a class) in a transaction |
| Spring transaction aspect | AOP aspect, configured automatically by Spring, that starts/commits/rolls back the transaction |
| Rollback trigger (default) | A runtime exception thrown out of the transactional method |
| Checked exception behavior | No rollback by default; considered a controlled, developer-managed scenario |
| DTO | An object whose sole responsibility is modeling data transferred between two apps (e.g., an HTTP request body) |
| Testing rollback | Force a runtime exception after mutable operations run, then verify data wasn't persisted |
