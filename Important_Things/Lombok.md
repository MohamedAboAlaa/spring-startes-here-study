# Lombok Guide (Simple English)

## 1. What is Lombok?

Lombok is a Java library that **writes boring code for you**.

In Java, you often write the same things again and again:

- getters and setters
- constructors
- `toString()`, `equals()`, and `hashCode()`

This code is long and it makes your class hard to read. With Lombok, you add a small **annotation** (like `@Getter`), and Lombok creates the code for you when you compile.

**Important:** Lombok does not change how your program works. It only saves you from typing. The generated code is added to the `.class` file, not to your `.java` file.

---

## 2. A quick example (Before and After)

### Without Lombok

```java
public class User {
    private String name;
    private int age;

    public User() {}

    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    @Override
    public String toString() {
        return "User(name=" + name + ", age=" + age + ")";
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        User user = (User) o;
        return age == user.age && java.util.Objects.equals(name, user.name);
    }

    @Override
    public int hashCode() {
        return java.util.Objects.hash(name, age);
    }
}
```

That is about 35 lines for just two fields.

### With Lombok

```java
import lombok.Data;

@Data
public class User {
    private String name;
    private int age;
}
```

That is it. Same result, 6 lines.

---

## 3. How to add Lombok to your project

### Maven

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.34</version>
    <scope>provided</scope>
</dependency>
```

### Gradle

```groovy
compileOnly 'org.projectlombok:lombok:1.18.34'
annotationProcessor 'org.projectlombok:lombok:1.18.34'
```

> Tip: Use the latest version you can find. The version above is just an example.

### IDE setup

- **IntelliJ IDEA:** Install the Lombok plugin (new versions already have it) and turn on **Enable annotation processing** in Settings.
- **Eclipse / VS Code:** Install Lombok support for your IDE. If your IDE shows red errors on generated methods, this is usually the reason.

---

## 4. The most important annotations

### 4.1 `@Getter` and `@Setter`

Creates getter and setter methods.

```java
import lombok.Getter;
import lombok.Setter;

public class Person {
    @Getter @Setter
    private String name;

    @Getter
    private int age;   // only getter, no setter
}
```

Now you can write:

```java
Person p = new Person();
p.setName("Ahmed");
System.out.println(p.getName());   // Ahmed
System.out.println(p.getAge());    // 0
// p.setAge(20);  // ERROR: no setter was created
```

You can also put it **on the class** to apply to all fields:

```java
@Getter @Setter
public class Person {
    private String name;
    private int age;
}
```

**Boolean fields:** For `private boolean active;` Lombok creates `isActive()` (not `getActive()`).

**Change the access level:**

```java
@Setter(AccessLevel.PROTECTED)
private String name;
```

---

### 4.2 `@ToString`

Creates a nice `toString()` method.

```java
import lombok.ToString;

@ToString
public class Car {
    private String brand = "Toyota";
    private int year = 2022;
}
```

```java
System.out.println(new Car());
// Car(brand=Toyota, year=2022)
```

**Hide a field** (for example, a password):

```java
@ToString(exclude = "password")
public class Account {
    private String username = "ali";
    private String password = "secret123";
}
// Account(username=ali)
```

Or use `@ToString.Exclude` on the field:

```java
@ToString
public class Account {
    private String username = "ali";

    @ToString.Exclude
    private String password = "secret123";
}
```

---

### 4.3 `@EqualsAndHashCode`

Creates `equals()` and `hashCode()`. Two objects are equal if their fields are equal.

```java
import lombok.EqualsAndHashCode;

@EqualsAndHashCode
public class Point {
    private int x;
    private int y;

    public Point(int x, int y) { this.x = x; this.y = y; }
}
```

```java
Point a = new Point(1, 2);
Point b = new Point(1, 2);
System.out.println(a.equals(b));   // true
```

Without the annotation, the result would be `false`, because Java compares the memory address by default.

**Compare only some fields:**

```java
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class Product {
    @EqualsAndHashCode.Include
    private Long id;

    private String description;  // not used for comparing
}
```

---

### 4.4 `@NoArgsConstructor`

Creates a constructor with **no parameters**.

```java
import lombok.NoArgsConstructor;

@NoArgsConstructor
public class Student {
    private String name;
    private int grade;
}
```

```java
Student s = new Student();   // works
```

> Many frameworks (like JPA/Hibernate and Jackson) need an empty constructor. This annotation is very common in those projects.

---

### 4.5 `@AllArgsConstructor`

Creates a constructor with **all fields** as parameters (in the same order as the fields).

```java
import lombok.AllArgsConstructor;

@AllArgsConstructor
public class Student {
    private String name;
    private int grade;
}
```

```java
Student s = new Student("Sara", 90);
```

---

### 4.6 `@RequiredArgsConstructor`

Creates a constructor only for fields that are:

- `final`, or
- marked with `@NonNull`

```java
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository repository;   // included
    private final EmailService emailService;    // included
    private int retryCount;                     // NOT included
}
```

Lombok creates:

```java
public OrderService(OrderRepository repository, EmailService emailService) {
    this.repository = repository;
    this.emailService = emailService;
}
```

> This is **very popular in Spring Boot** for dependency injection. You do not need to write `@Autowired` on a single constructor.

---

### 4.7 `@Data`

A shortcut that gives you **all of these in one**:

- `@Getter`
- `@Setter`
- `@ToString`
- `@EqualsAndHashCode`
- `@RequiredArgsConstructor`

```java
import lombok.Data;

@Data
public class Employee {
    private final String id;    // final: getter only, in constructor
    private String name;        // getter + setter
    private double salary;      // getter + setter
}
```

```java
Employee e = new Employee("E1");
e.setName("Omar");
e.setSalary(5000);
System.out.println(e);
// Employee(id=E1, name=Omar, salary=5000.0)
```

> **Careful:** `@Data` is not always good for database entities (JPA). It can cause problems with `equals`, `hashCode`, and lazy loading. For entities, many developers use `@Getter`, `@Setter` instead.

---

### 4.8 `@Value`

Like `@Data`, but makes the class **immutable** (it cannot be changed after you create it).

It makes:

- the class `final`
- all fields `private final`
- getters only (no setters)
- an all-args constructor

```java
import lombok.Value;

@Value
public class Money {
    int amount;
    String currency;
}
```

```java
Money m = new Money(100, "EGP");
System.out.println(m.getAmount());   // 100
// m.setAmount(200);  // ERROR: no setter
```

---

### 4.9 `@Builder`

Lets you create objects step by step, in a clean and readable way. This is called the **Builder pattern**.

```java
import lombok.Builder;

@Builder
public class Pizza {
    private String size;
    private String cheese;
    private boolean pepperoni;
}
```

```java
Pizza pizza = Pizza.builder()
        .size("Large")
        .cheese("Mozzarella")
        .pepperoni(true)
        .build();
```

Why is it good?

- You can see the name of each value (easy to read).
- You do not need many different constructors.
- You can skip fields you do not need.

**Default values with `@Builder.Default`:**

```java
@Builder
public class Settings {
    @Builder.Default
    private String language = "en";

    private boolean darkMode;
}
```

```java
Settings s = Settings.builder().darkMode(true).build();
System.out.println(s.getLanguage());   // en
```

> Without `@Builder.Default`, the default value would be ignored and become `null`.

**Make a copy with changes (`toBuilder`):**

```java
@Builder(toBuilder = true)
public class Pizza { ... }

Pizza bigger = pizza.toBuilder().size("XL").build();
```

---

### 4.10 `@NonNull`

Adds an automatic null check. If someone passes `null`, Lombok throws a `NullPointerException` with a clear message.

```java
import lombok.NonNull;

public class Greeter {
    public void greet(@NonNull String name) {
        System.out.println("Hello, " + name);
    }
}
```

```java
new Greeter().greet(null);
// NullPointerException: name is marked non-null but is null
```

It also works on fields with `@Setter` and constructors:

```java
@Setter
public class User {
    @NonNull
    private String email;
}
```

---

### 4.11 `@Slf4j` (and other logging annotations)

Creates a `log` variable for you, so you do not need to write the logger line yourself.

```java
import lombok.extern.slf4j.Slf4j;

@Slf4j
public class PaymentService {
    public void pay() {
        log.info("Payment started");
        log.error("Something went wrong");
    }
}
```

Without Lombok you would write:

```java
private static final Logger log = LoggerFactory.getLogger(PaymentService.class);
```

Other logging annotations: `@Log`, `@Log4j2`, `@CommonsLog`, `@JBossLog`. `@Slf4j` is the most used.

---

### 4.12 `@Cleanup`

Closes a resource (like a file or a stream) automatically when the code block ends.

```java
import lombok.Cleanup;
import java.io.*;

public void copy() throws IOException {
    @Cleanup InputStream in = new FileInputStream("a.txt");
    @Cleanup OutputStream out = new FileOutputStream("b.txt");
    // work with in and out
}   // both are closed automatically here
```

> Today, most developers use Java's **try-with-resources** instead. It is part of Java itself.

---

### 4.13 `@SneakyThrows`

Lets you throw a checked exception **without** writing `throws` or `try/catch`.

```java
import lombok.SneakyThrows;

public class FileReaderDemo {
    @SneakyThrows
    public String read() {
        return new String(java.nio.file.Files.readAllBytes(
                java.nio.file.Paths.get("data.txt")));
    }
}
```

> Use it carefully. It hides exceptions, so other developers may not know the method can fail.

---

### 4.14 `@Synchronized`

A safer version of the `synchronized` keyword. It uses a private lock object instead of locking on `this`.

```java
import lombok.Synchronized;

public class Counter {
    private int count = 0;

    @Synchronized
    public void increment() {
        count++;
    }
}
```

---

### 4.15 `@With`

Creates a method that returns a **new copy** of the object with one field changed. It is great for immutable classes.

```java
import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.With;

@AllArgsConstructor
@Getter
public class Person {
    @With private final String name;
    private final int age;
}
```

```java
Person p1 = new Person("Ali", 30);
Person p2 = p1.withName("Omar");

System.out.println(p1.getName());   // Ali  (not changed)
System.out.println(p2.getName());   // Omar (new object)
```

---

### 4.16 `val` and `var`

Lets you skip writing the type name. Lombok figures it out.

```java
import lombok.val;

val list = new ArrayList<String>();   // type is ArrayList<String>
val number = 10;                      // type is int (final)
```

`val` makes the variable `final`. Since Java 10 you can use the normal `var` keyword, so most people do not need Lombok's version anymore.

---

## 5. Summary table

| Annotation | What it does |
|---|---|
| `@Getter` | Creates getter methods |
| `@Setter` | Creates setter methods |
| `@ToString` | Creates `toString()` |
| `@EqualsAndHashCode` | Creates `equals()` and `hashCode()` |
| `@NoArgsConstructor` | Constructor with no parameters |
| `@AllArgsConstructor` | Constructor with all fields |
| `@RequiredArgsConstructor` | Constructor with `final` and `@NonNull` fields |
| `@Data` | Getter + Setter + ToString + Equals/HashCode + RequiredArgsConstructor |
| `@Value` | Immutable version of `@Data` |
| `@Builder` | Builder pattern for creating objects |
| `@NonNull` | Adds a null check |
| `@Slf4j` | Creates a `log` variable |
| `@Cleanup` | Closes resources automatically |
| `@SneakyThrows` | Hides checked exceptions |
| `@Synchronized` | Safer `synchronized` |
| `@With` | Returns a copy with one field changed |

---

## 6. A real-world example (Spring Boot)

Here is how a few annotations work together in a real project.

### Entity

```java
import jakarta.persistence.*;
import lombok.*;

@Entity
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private double price;
}
```

### Service

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

@Service
@Slf4j
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository productRepository;   // injected by Spring

    public Product create(String name, double price) {
        log.info("Creating product: {}", name);

        Product product = Product.builder()
                .name(name)
                .price(price)
                .build();

        return productRepository.save(product);
    }
}
```

Look how clean this is:

- `@RequiredArgsConstructor` injects the repository (no manual constructor).
- `@Slf4j` gives us `log`.
- `@Builder` makes object creation easy to read.

---

## 7. Good tips and common mistakes

1. **Do not use `@Data` on JPA entities.** Use `@Getter` and `@Setter`, and write `equals`/`hashCode` carefully.
2. **Watch out for circular `toString()`.** If class A has class B, and B has A, `@ToString` can loop forever. Use `@ToString.Exclude` on one side.
3. **`@Builder` needs `@NoArgsConstructor` + `@AllArgsConstructor`** if you also want frameworks (like Jackson or JPA) to create the object.
4. **Use `@Builder.Default`** if you want default values with the builder.
5. **Turn on annotation processing** in your IDE. If not, you will see fake errors.
6. **Do not hide too much.** Lombok is great, but if your team does not know it, the code can be confusing at first.
7. **Records in Java 16+:** For simple data classes, Java `record` can replace `@Value`. Lombok is still very useful for `@Builder`, `@Slf4j`, and `@RequiredArgsConstructor`.

---

## 8. Quick tip: see the generated code

If you want to see what Lombok creates, you can use **delombok**:

```bash
java -jar lombok.jar delombok src -d out
```

It takes your Lombok code and shows the normal Java code it makes. This is a good way to learn.

---

## Final words

Lombok helps you write **less code** and keep classes **clean and short**.
Start with these five, and you will already save a lot of time:

1. `@Getter` / `@Setter`
2. `@Data`
3. `@Builder`
4. `@RequiredArgsConstructor`
5. `@Slf4j`
