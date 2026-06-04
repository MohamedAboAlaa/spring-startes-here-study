# Chapter 5 — The Spring Context: Bean Scopes & Life Cycle
> **Revision Notes** | Spring in Action

---

## Overview

This chapter covers **how and when Spring creates beans** and manages their life cycle. Spring calls these approaches **scopes**. Two main scopes are covered here:

- **Singleton** (default)
- **Prototype**

> 📌 *Three more scopes — `request`, `session`, and `application` — apply only to web apps and are covered in Chapter 9.*

---

## 5.1 Singleton Bean Scope

### 5.1.1 How Singleton Beans Work

- Spring creates a **singleton bean when it loads the context** and assigns it a **name (bean ID)**.
- Every time you refer to that name, you get **the same instance**.
- You **can** have multiple instances of the same type in the context — as long as they have **different names**.

> ⚠️ **Don't confuse Spring's singleton with the Singleton Design Pattern!**
> - **Singleton Pattern** → one instance per type in the whole app.
> - **Spring Singleton** → one instance per *name* in the context. Multiple beans of the same type are allowed if they have different names.

---

![](p1.png)

*Singleton Pattern vs Spring's Singleton Scope — shows how Spring allows multiple instances of the same type with different names.*

---

#### Declaring Singleton Beans with `@Bean`

```java
@Configuration
public class ProjectConfig {

    @Bean
    public CommentService commentService() {
        return new CommentService();
    }
}
```

- The **method name** becomes the **bean name**.
- Getting the same bean twice returns the **same reference**:

```java
var cs1 = c.getBean("commentService", CommentService.class);
var cs2 = c.getBean("commentService", CommentService.class);

System.out.println(cs1 == cs2); // true ✅
```

---

![](p2.png)

*Shows how a singleton bean is stored in the Spring context with one instance under one name, and both getBean() calls return the same reference.*

---

#### Declaring Singleton Beans with Stereotype Annotations

Same behavior applies when using `@Component`, `@Service`, `@Repository`, etc.

**Example scenario:** `CommentService` and `UserService` both depend on `CommentRepository`.

```java
@Repository
public class CommentRepository { }

@Service
public class CommentService {
    @Autowired
    private CommentRepository commentRepository;
    // getter...
}

@Service
public class UserService {
    @Autowired
    private CommentRepository commentRepository;
    // getter...
}
```

Spring **injects the same `CommentRepository` instance** into both services because it's singleton.

```java
System.out.println(
    s1.getCommentRepository() == s2.getCommentRepository()
); // true ✅
```

---

![](p3.png)

*Class diagram showing CommentService and UserService both depending on CommentRepository.*

![](p4.png)

*Spring context diagram showing how @Autowired injects the same singleton CommentRepository reference into both service beans.*

---

### 5.1.2 Singleton Beans in Real-World Scenarios

#### ⚠️ Key Rule: Singleton Beans Should Be **Immutable**

- Real-world apps run on **multiple threads** — all sharing the same singleton instance.
- If threads try to **modify** the shared instance simultaneously → **race condition** 💥

---

![](p5.png)

*Diagram of T1 and T2 threads both accessing the same singleton commentRepository — illustrating the race condition risk.*

---

**Solutions:**
- Keep singleton beans **immutable** (no state that changes after creation).
- Use **constructor injection** with `final` fields to enforce immutability:

```java
@Service
public class CommentService {

    private final CommentRepository commentRepository; // ✅ final

    public CommentService(CommentRepository commentRepository) {
        this.commentRepository = commentRepository;
    }
}
```

#### 📝 Decision Rules for Beans

| Rule | Detail |
|------|--------|
| Make it a bean only if needed | Only if Spring needs to manage or augment it |
| Singleton → only if immutable | Avoid mutable singleton beans |
| Need mutable bean? | Consider **prototype** scope (see 5.2) |

---

### 5.1.3 Eager vs Lazy Instantiation

#### Eager (Default)
- Spring creates **all singleton beans when the context loads**, even if nothing uses them yet.
- You'll see the bean constructor run at startup.

#### Lazy
- Bean is created **only when first requested**.
- Use `@Lazy` annotation to enable:

```java
@Service
@Lazy
public class CommentService {
    public CommentService() {
        System.out.println("CommentService instance created!");
    }
}
```

**Output comparison:**

| Scenario | Console Output |
|----------|---------------|
| Eager (default), bean never used | `CommentService instance created!` |
| Lazy, bean never used | *(nothing printed)* |
| Lazy, bean is used | `Before retrieving...` → `CommentService instance created!` → `After retrieving...` |

#### When to Use Each?

| | Eager | Lazy |
|--|-------|------|
| **Default?** | ✅ Yes | ❌ No |
| **Error visibility** | At startup | Only when bean is first used |
| **Performance** | Slightly faster at runtime | Slightly slower (checks on first use) |
| **Memory** | All beans loaded upfront | Only loads what's needed |
| **Best for** | Most apps | Large monoliths where many beans aren't always used |

> 💡 **Recommendation:** Stick with **eager** (default). Needing lazy often signals a design problem — consider modular design or microservices instead.

---

## 5.2 Prototype Bean Scope

### 5.2.1 How Prototype Beans Work

- **Every time you request a prototype bean**, Spring creates a **new instance**.
- Spring manages the *type*, not a specific instance (يعني بالبلدي كدا بيعمل الاوبجكت و ميخزنش الريفرنس بتاعه و ده هيعمل مشكلة لما نستخدمه مع السنجلتون).
- Use `@Scope(BeanDefinition.SCOPE_PROTOTYPE)` (recommended) or `@Scope("prototype")` to declare.

```java
@Bean
@Scope(BeanDefinition.SCOPE_PROTOTYPE)
public CommentService commentService() {
    return new CommentService();
}
```

```java
var cs1 = c.getBean("commentService", CommentService.class);
var cs2 = c.getBean("commentService", CommentService.class);

System.out.println(cs1 == cs2); // false ✅ — different instances
```

---

![](p6.png)

*Shows the Spring context with a coffee plant icon (not a coffee bean) to represent prototype beans — a new instance is grown each time you ask for one. cs1 ≠ cs2, so output is "false".*

---

#### With Stereotype Annotations

```java
@Repository
@Scope(BeanDefinition.SCOPE_PROTOTYPE)
public class CommentRepository { }
```

Each service that `@Autowired`s this bean gets its **own instance**:

```java
s1.getCommentRepository() == s2.getCommentRepository(); // false ✅
```

---

![](p7.png)

*Threads T1 and T2 each get a different prototype bean instance — no race condition possible.*

![](p8.png)

*CommentService and UserService each get their own separate CommentRepository instance because it's prototype-scoped.*

---

### 5.2.2 Prototype Beans in Real-World Scenarios

#### When to Use Prototype

Use prototype when you have a **mutable object that needs to be used per-request**, especially when it also needs Spring-managed dependencies (like DI).

**Example:** `CommentProcessor` — stores a comment as an attribute and mutates it.

```java
@Component
@Scope(BeanDefinition.SCOPE_PROTOTYPE)
public class CommentProcessor {

    @Autowired
    private CommentRepository commentRepository;

    private Comment comment;

    public void setComment(Comment comment) { this.comment = comment; }
    public Comment getComment() { return this.comment; }
    public void processComment() { /* mutates comment */ }
    public void validateComment() { /* mutates comment */ }
}
```

---

![](p9.png)

*CommentService uses CommentProcessor (a mutable object) to implement its use case logic.*

![](p10.png)

*CommentProcessor also depends on CommentRepository — so it needs to be a Spring bean to benefit from DI. This is why it becomes a prototype bean.*

---

#### ⚠️ Critical: How to Correctly Use Prototype Inside a Singleton

**Wrong approach** — injecting prototype directly into singleton:

```java
@Service
public class CommentService {
    @Autowired
    private CommentProcessor p; // ❌ Injected once! Acts like singleton.
    // ...
}
```

**Correct approach** — request a new instance per method call via `ApplicationContext`:

```java
@Service
public class CommentService {

    @Autowired
    private ApplicationContext context;

    public void sendComment(Comment c) {
        CommentProcessor p = context.getBean(CommentProcessor.class); // ✅ New instance each call
        p.setComment(c);
        p.processComment(c);
        p.validateComment(c);
        c = p.getComment();
    }
}
```
هنا يبويا بقي انت عملته و خزنت الريفرنس عشان ميتوهش منك و استخدمته كمان عادي و لما الفانكشن تخلص هيبقي اوبجكت محدش بيستخدمه فال Garbage Collector هيرزعله و يمسحه.

> 🔑 **The key insight:** A singleton is created once, so its dependencies (even prototype ones) are only injected *once*. To get a new prototype instance per use, you must retrieve it from the context manually inside the method.

---

## Summary Comparison Table

| | Singleton | Prototype |
|--|-----------|-----------|
| Name maps to | A specific **instance** | A **type** |
| Getting bean by name | Always same instance | Always new instance |
| When created | Eagerly (default) or lazily | Each time it's requested |
| Default scope? | ✅ Yes | ❌ No — must use `@Scope` |
| Mutable attributes? | ⚠️ Not recommended | ✅ Fine |
| Thread safety concern? | Yes — race conditions | No — each thread gets its own |
| How common in production? | Very common | Less common |

---

## Quick Annotations Cheat Sheet

| Annotation | Purpose |
|------------|---------|
| `@Bean` | Declares a bean via config class method |
| `@Component` / `@Service` / `@Repository` | Stereotype annotations for auto-detected beans |
| `@Autowired` | Injects a dependency |
| `@Scope(BeanDefinition.SCOPE_PROTOTYPE)` | Makes a bean prototype-scoped |
| `@Lazy` | Makes a singleton bean lazily instantiated |
| `@ComponentScan` | Tells Spring where to find stereotype-annotated classes |

---

## Key Takeaways

1. **Singleton is the default** — Spring creates one named instance per bean definition.
2. **Singleton ≠ Singleton Pattern** — multiple beans of the same type are allowed with different names.
3. **Singleton beans should be immutable** — shared across threads; mutable ones risk race conditions.
4. **Prefer eager instantiation** — errors surface at startup, not at runtime.
5. **Use prototype for mutable beans** — each request gets a fresh instance.
6. **Never inject prototype into singleton directly** — use `ApplicationContext.getBean()` inside the method instead.
