# Chapter 2 — The Spring Context: Defining Beans
### Revision Notes

---

## 1. What Is the Spring Context?

The **Spring context** (also called the *application context*) is a place in your app's memory where you add all the object instances you want Spring to manage. Spring can only see and manage objects that are inside the context.

> Think of it as a bucket — only what's inside the bucket is visible to Spring.

**Why does it matter?**
- Plugging in Spring features (transactions, security, testing, etc.) is done *through* the context.
- You add objects → Spring manages them → Spring connects them to its features.
- Objects in the context are called **beans**.

---

## 2. Maven Project Basics (Quick Reference)

Maven is the build tool used to manage dependencies and build Spring projects. You don't need to memorize this, but you need to understand it to follow the examples.

### Maven Project Structure

> 📷 **[Insert Figure 2.3 — Page 5]** *(Maven project folder structure: src/main/java, src/main/resources, src/test/java, pom.xml)*

| Folder / File | Purpose |
|---|---|
| `src/main/java` | Your application's Java source code |
| `src/main/resources` | Config files, properties files |
| `src/test/java` | Unit test source code |
| `pom.xml` | Maven project configuration (dependencies, build settings) |

### The pom.xml File

This is where you declare external dependencies. Maven downloads them automatically from the **Maven Central** repository.

**Default pom.xml (no dependencies):**
```xml
<project ...>
  <modelVersion>4.0.0</modelVersion>
  <groupId>org.example</groupId>
  <artifactId>sq-ch2-ex1</artifactId>
  <version>1.0-SNAPSHOT</version>
</project>
```

**Adding a dependency (e.g., Spring Context):**
```xml
<dependencies>
  <dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>5.2.6.RELEASE</version>
  </dependency>
</dependencies>
```

> 📷 **[Insert Figure 2.6 — Page 8]** *(External Libraries folder after adding Spring context dependency — showing spring-beans, spring-core, spring-jcl, spring-jdbc, spring-tx jar files)*

> 💡 Spring is **modular** — you only add the parts you actually use. Adding `spring-context` pulls only what's needed for the context.

---

## 3. Creating the Spring Context in Code

Once the dependency is added, you create the context using `AnnotationConfigApplicationContext`:

```java
var context = new AnnotationConfigApplicationContext();
```

> 📷 **[Insert Figure 2.7 — Page 9]** *(Diagram: Parrot instance and empty Spring context exist separately — goal is to move Parrot into the context)*

> 📷 **[Insert Figure 2.8 — Page 11]** *(Side-by-side: "What you did" = Parrot outside context, "What you want to achieve" = Parrot inside context)*

---

## 4. Three Ways to Add Beans to the Spring Context

```
1. @Bean annotation
2. Stereotype annotations (@Component, etc.)
3. Programmatically (registerBean())
```

---

## 4.1 Using `@Bean` Annotation

**Three steps:**

> 📷 **[Insert Figure 2.9 — Page 12]** *(Step diagram: Step 1 = @Configuration class, Step 2 = @Bean method, Step 3 = pass config class to AnnotationConfigApplicationContext)*

**Step 1 — Create a configuration class:**
```java
@Configuration
public class ProjectConfig {
}
```

**Step 2 — Add a `@Bean` method:**
```java
@Configuration
public class ProjectConfig {

  @Bean
  Parrot parrot() {
    var p = new Parrot();
    p.setName("Koko");
    return p;
  }
}
```
- The **method name** becomes the **bean's name** in the context (here: `"parrot"`).
- Methods are named as **nouns** (not verbs), because they represent the object, not an action.

**Step 3 — Pass the config class to the context:**
```java
var context = new AnnotationConfigApplicationContext(ProjectConfig.class);
```

**Retrieve a bean from the context:**
```java
Parrot p = context.getBean(Parrot.class);
System.out.println(p.getName()); // prints: Koko
```

---

### Adding Multiple Beans of Different Types

You can add any type of object — including `String`, `Integer`, etc.:

```java
@Bean
String hello() { return "Hello"; }

@Bean
Integer ten() { return 10; }
```

> 📷 **[Insert Figure 2.10 — Page 15]** *(Spring context containing Parrot, "Hello" String, and 10 Integer)*

---

### Adding Multiple Beans of the Same Type

You can define multiple `@Bean` methods of the same type:

```java
@Bean
Parrot parrot1() { ... } // name = "Koko"

@Bean
Parrot parrot2() { ... } // name = "Miki"

@Bean
Parrot parrot3() { ... } // name = "Riki"
```

> 📷 **[Insert Figure 2.11 — Page 16]** *(Spring context with parrot1, parrot2, parrot3 — each with a unique identifier)*

**⚠️ Problem:** If you try to get a bean just by type when multiple exist, Spring throws `NoUniqueBeanDefinitionException`.

**✅ Solution:** Refer to the bean by its **name**:
```java
Parrot p = context.getBean("parrot2", Parrot.class);
// prints: Miki
```

**Giving a custom name to a bean:**
```java
@Bean(name = "miki")   // or:
@Bean(value = "miki")  // or:
@Bean("miki")
Parrot parrot2() { ... }
```

---

### Making a Bean Primary

When multiple beans of the same type exist, mark one as the **default choice** with `@Primary`:

```java
@Bean
@Primary
Parrot parrot2() {
  var p = new Parrot();
  p.setName("Miki");
  return p;
}
```
Now if you call `context.getBean(Parrot.class)` without a name, Spring picks `Miki` automatically.

---

## 4.2 Using Stereotype Annotations (`@Component`)

Instead of writing a `@Bean` method, you annotate the **class itself**, and Spring automatically creates an instance and adds it to the context.

**Two steps:**

> 📷 **[Insert Figure 2.12 — Page 19]** *(Step 1: @Component on the Parrot class; Step 2: @ComponentScan on the config class pointing to the package)*

**Step 1 — Annotate the class:**
```java
@Component
public class Parrot {
  private String name;
  // getters and setters
}
```

**Step 2 — Tell Spring where to look (in config class):**
```java
@Configuration
@ComponentScan(basePackages = "main")
public class ProjectConfig {
}
```

**Retrieve the bean:**
```java
Parrot p = context.getBean(Parrot.class);
System.out.println(p.getName()); // prints: null (Spring created it but didn't set a name)
```

> 💡 Spring creates the instance but you control what happens *after* creation using `@PostConstruct`.

---

### `@PostConstruct` — Run Logic After Bean Creation

Add `@PostConstruct` to a method inside the component class. Spring calls it right after the constructor:

```java
@Component
public class Parrot {
  private String name;

  @PostConstruct
  public void init() {
    this.name = "Kiki";
  }
}
```

> Requires this dependency for Java 11+:
> ```xml
> <dependency>
>   <groupId>javax.annotation</groupId>
>   <artifactId>javax.annotation-api</artifactId>
>   <version>1.3.2</version>
> </dependency>
> ```

---

## 4.3 Programmatic Registration (`registerBean()`)

Available since **Spring 5**. Useful when you need conditional logic to decide *which* beans to add:

```java
if (condition) {
  registerBean(b1);
} else {
  registerBean(b2);
}
```

> 📷 **[Insert Figure 2.13 — Page 23]** *(From a collection of parrots, only green ones are added to the Spring context using a loop + registerBean)*

**Method signature:**
```java
<T> void registerBean(
  String beanName,          // name for the bean (or null)
  Class<T> beanClass,       // the class type (e.g., Parrot.class)
  Supplier<T> supplier,     // lambda that returns the instance
  BeanDefinitionCustomizer... customizers  // optional, e.g., set primary
);
```

> 📷 **[Insert Figure 2.14 — Page 25]** *(Annotated diagram of the registerBean() method call showing each parameter's role)*

**Example:**
```java
Parrot x = new Parrot();
x.setName("Kiki");

Supplier<Parrot> parrotSupplier = () -> x;

context.registerBean("parrot1", Parrot.class, parrotSupplier);

// To also make it primary:
context.registerBean("parrot1", Parrot.class, parrotSupplier,
  bc -> bc.setPrimary(true));
```

---

## 5. Comparison: Which Approach to Use?

| | `@Bean` | Stereotype (`@Component`) | Programmatic |
|---|---|---|---|
| **Full control over instance** | ✅ Yes | ❌ No (Spring creates it) | ✅ Yes |
| **Multiple instances of same type** | ✅ Yes | ❌ No (one per class) | ✅ Yes |
| **Works on classes you don't own** | ✅ Yes (e.g., `String`, `Integer`) | ❌ No | ✅ Yes |
| **Less boilerplate code** | ❌ More code | ✅ Less code | ❌ Most code |
| **Conditional/custom logic** | ❌ No | ❌ No | ✅ Yes |
| **When to use** | 2nd choice; when @Component isn't possible | 1st choice for your own classes | When conditions determine what gets added |

> 💡 **Rule of thumb:** Use `@Component` (stereotype) as much as possible. Use `@Bean` when you can't modify the class (e.g., it's from a library). Use `registerBean()` only when you need runtime conditional logic.

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Spring Context | In-memory bucket where Spring manages your object instances |
| Bean | An object instance managed by Spring (lives in the context) |
| `@Configuration` | Marks a class as a Spring configuration class |
| `@Bean` | Marks a method whose return value becomes a bean in the context |
| `@Component` | Marks a class so Spring auto-creates and registers an instance |
| `@ComponentScan` | Tells Spring which packages to scan for `@Component` classes |
| `@Primary` | Marks a bean as Spring's default choice when multiple of same type exist |
| `@PostConstruct` | Method runs right after Spring creates the bean (for initialization logic) |
| `registerBean()` | Programmatically adds a bean — useful for conditional registration |
| `AnnotationConfigApplicationContext` | The class used to create and manage the Spring context |
| Bean name | By default, the `@Bean` method name; can be overridden with `@Bean("name")` |
