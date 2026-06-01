# Chapter 4 — The Spring Context: Using Abstractions
### Revision Notes

---

## 1. The Core Problem: Tight Coupling

When one object directly depends on another **concrete class**, changing that class forces you to also change the object using it. This is called **tight coupling**, and it makes apps hard to maintain.

**Bad design (tight coupling):**
```java
public class DeliveryDetailsPrinter {
  private SorterByAddress sorter;  // ← depends on a specific class

  public DeliveryDetailsPrinter(SorterByAddress sorter) {
    this.sorter = sorter;
  }

  public void printDetails() {
    sorter.sortDetails();
  }
}
```

![](p1.png)

If you want to sort by name instead of address, you must change **both** `SorterByAddress` **and** `DeliveryDetailsPrinter`.

![](p2.png)

---

## 2. The Solution: Interfaces as Contracts (Decoupling)

An **interface** defines **what** is needed, without specifying **how** it's done. Objects depend on the interface, not on the concrete implementation.

**Good design (decoupled via interface):**
```java
public interface Sorter {
  void sortDetails();
}

public class DeliveryDetailsPrinter {
  private Sorter sorter;  // ← depends on the interface, not the class

  public DeliveryDetailsPrinter(Sorter sorter) {
    this.sorter = sorter;
  }

  public void printDetails() {
    sorter.sortDetails();
  }
}
```

Now you can swap `SorterByAddress` for `SorterByName` without touching `DeliveryDetailsPrinter`.

![](p3.png)

![](p4.png)

**Key principle:**
- Interface = **what** is needed (the contract)
- Implementing class = **how** it is done (the implementation)
- The consumer only knows about the contract, never the concrete class

---

## 3. Real-World Scenario: The Comment App

**Use case:** A task management app where users can publish comments. When a comment is published:
1. It is **stored** (e.g., in a database).
2. A **notification email** is sent.

### Identifying Responsibilities & Naming Conventions

| Object Type | Name Suffix | Responsibility |
|---|---|---|
| **Service** | `CommentService` | Implements the use case (orchestrator) |
| **Repository** | `CommentRepository` | Stores data (database access) |
| **Proxy** | `CommentNotificationProxy` | Communicates with external systems |

![](p5.png)

### Decoupling with Interfaces

Instead of depending on concrete classes, `CommentService` depends on **interfaces**:

![](p6.png)

---

## 4. Implementation Without Spring (Plain Java)

### Project Structure

![](p7.png)

### The Classes

**Model — `Comment` (POJO):**
```java
public class Comment {
  private String author;
  private String text;
  // getters and setters
}
```

**Repository Interface:**
```java
public interface CommentRepository {
  void storeComment(Comment comment);
}
```

**Repository Implementation:**
```java
public class DBCommentRepository implements CommentRepository {
  @Override
  public void storeComment(Comment comment) {
    System.out.println("Storing comment: " + comment.getText());
  }
}
```

**Proxy Interface:**
```java
public interface CommentNotificationProxy {
  void sendComment(Comment comment);
}
```

**Proxy Implementation:**
```java
public class EmailCommentNotificationProxy implements CommentNotificationProxy {
  @Override
  public void sendComment(Comment comment) {
    System.out.println("Sending notification for comment: " + comment.getText());
  }
}
```

**Service (orchestrator):**
```java
public class CommentService {
  private final CommentRepository commentRepository;
  private final CommentNotificationProxy commentNotificationProxy;

  public CommentService(
      CommentRepository commentRepository,
      CommentNotificationProxy commentNotificationProxy) {
    this.commentRepository = commentRepository;
    this.commentNotificationProxy = commentNotificationProxy;
  }

  public void publishComment(Comment comment) {
    commentRepository.storeComment(comment);
    commentNotificationProxy.sendComment(comment);
  }
}
```

**Main (manual wiring without Spring):**
```java
var commentRepository = new DBCommentRepository();
var commentNotificationProxy = new EmailCommentNotificationProxy();
var commentService = new CommentService(commentRepository, commentNotificationProxy);

var comment = new Comment();
comment.setAuthor("Laurentiu");
comment.setText("Demo comment");

commentService.publishComment(comment);
```

**Output:**
```
Storing comment: Demo comment
Sending notification for comment: Demo comment
```

---

## 5. Adding Spring: Which Objects Go in the Context?

**Rule:** Only add an object to the Spring context if:
- It **has a dependency** that needs to be injected, OR
- It **is a dependency** itself used by another bean.

| Object | Add to context? | Reason |
|---|---|---|
| `CommentService` | ✅ Yes | Has two dependencies to inject |
| `DBCommentRepository` | ✅ Yes | Is a dependency of `CommentService` |
| `EmailCommentNotificationProxy` | ✅ Yes | Is a dependency of `CommentService` |
| `Comment` | ❌ No | Neither depends on others nor is a dependency — just data |

> 💡 Adding objects to the context unnecessarily adds complexity and hurts performance. Don't over-engineer.

### Where to Put `@Component`

**Never put stereotype annotations on interfaces or abstract classes** — they cannot be instantiated. Only annotate concrete classes.

![](p8.png)

---

## 6. Annotating the Classes for Spring

```java
@Component
public class DBCommentRepository implements CommentRepository {
  @Override
  public void storeComment(Comment comment) {
    System.out.println("Storing comment: " + comment.getText());
  }
}

@Component
public class EmailCommentNotificationProxy implements CommentNotificationProxy {
  @Override
  public void sendComment(Comment comment) {
    System.out.println("Sending notification for comment: " + comment.getText());
  }
}

@Component
public class CommentService {
  private final CommentRepository commentRepository;
  private final CommentNotificationProxy commentNotificationProxy;

  // @Autowired optional here — only one constructor
  public CommentService(
      CommentRepository commentRepository,
      CommentNotificationProxy commentNotificationProxy) {
    this.commentRepository = commentRepository;
    this.commentNotificationProxy = commentNotificationProxy;
  }

  public void publishComment(Comment comment) {
    commentRepository.storeComment(comment);
    commentNotificationProxy.sendComment(comment);
  }
}
```

> 💡 Spring sees the constructor parameters declared as **interface types** and is smart enough to find a bean in its context that implements those interfaces and inject it automatically.

**Configuration class:**
```java
@Configuration
@ComponentScan(basePackages = {"proxies", "services", "repositories"})
public class ProjectConfiguration {
}
// Note: "model" package not included — no @Component classes there
```

**Main class with Spring:**
```java
var context = new AnnotationConfigApplicationContext(ProjectConfiguration.class);
var comment = new Comment();
comment.setAuthor("Laurentiu");
comment.setText("Demo comment");

var commentService = context.getBean(CommentService.class);
commentService.publishComment(comment);
```

---

## 7. Multiple Implementations of the Same Interface

When Spring finds **more than one bean** matching a requested interface, it throws:
```
NoUniqueBeanDefinitionException: expected single matching bean but found 2:
commentPushNotificationProxy, emailCommentNotificationProxy
```

![](p9.png)

### Solution 1: `@Primary` — Mark One as Default

Use when one implementation should be the go-to default (e.g., overriding a library's implementation with your own):

```java
@Component
@Primary
public class CommentPushNotificationProxy implements CommentNotificationProxy {
  // This one gets injected by default
}
```

![](p10.png)

### Solution 2: `@Qualifier` — Name and Target Specific Implementations

Use when **different consumers need different implementations** of the same interface:

![](p11.png)

**Step 1 — Name the implementations:**
```java
@Component
@Qualifier("PUSH")
public class CommentPushNotificationProxy implements CommentNotificationProxy { ... }

@Component
@Qualifier("EMAIL")
public class EmailCommentNotificationProxy implements CommentNotificationProxy { ... }
```

**Step 2 — Request by name at injection point:**
```java
@Component
public class CommentService {
  public CommentService(
      CommentRepository commentRepository,
      @Qualifier("PUSH") CommentNotificationProxy commentNotificationProxy) {
    ...
  }
}
```

---

## 8. Stereotype Annotations: Beyond `@Component`

Spring provides more specific stereotype annotations to explicitly mark a class's **role**. All three behave the same way technically (Spring creates a bean and adds it to the context), but they communicate **intent** to developers reading the code.

| Annotation | Role | Use for |
|---|---|---|
| `@Component` | Generic component | Anything not covered below (e.g., proxies) |
| `@Service` | Service layer | Objects implementing use cases |
| `@Repository` | Persistence layer | Objects managing database access |

![](p12.png)

**Example:**
```java
@Service
public class CommentService { ... }

@Repository
public class DBCommentRepository implements CommentRepository { ... }

@Component
public class EmailCommentNotificationProxy implements CommentNotificationProxy { ... }
```

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Interface | Defines the *what* — the contract between objects |
| Implementation | Defines the *how* — fulfills the contract |
| Tight coupling | Depending on a concrete class — hard to change |
| Decoupling | Depending on an interface — easy to swap implementations |
| Service | Object implementing a use case; use `@Service` |
| Repository | Object managing data persistence; use `@Repository` |
| Proxy | Object communicating with external systems; use `@Component` |
| Model / POJO | Plain data object — no stereotype annotation needed |
| When to add to context | Only if it needs DI or is itself a dependency |
| Never annotate interfaces | Interfaces can't be instantiated — stereotype goes on the class |
| `@Primary` | Default bean when multiple implementations exist |
| `@Qualifier("name")` | Targets a specific named implementation for injection |
