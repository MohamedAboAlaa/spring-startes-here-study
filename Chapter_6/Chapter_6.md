# Chapter 6 — Using Aspects with Spring AOP
### Revision Notes

---

## 1. The Core Problem: Cluttered Business Logic

When cross-cutting logic (logging, security, transactions, error handling, cleanup) is written **directly inside** a business method, it becomes hard to read and maintain. The reader has to mentally filter out the "noise" to find the actual business logic.

**Bad design (logic mixed together):**
```java
public void finalizePayment() {
  try {
    log.info("Finalizing payment process");
    log.info("Building payment event...");
    PaymentEvent event = eventBuilder.withCurrentDetails().build();
    log.info("Storing the event in the database");
    paymentRepo.storePaymentEvent(event);
    log.info("Sending payment notification");
    notificationProxy.sendPaymentNotification();
    log.info("Payment process ended.");
  } catch (UnexpectedWearwolfException e) {
    log.error("Whatever that means!");
  }
}
```

**Good design (decoupled via an aspect):**
```java
public void finalizePayment() {
  PaymentEvent event = eventBuilder.withCurrentDetails().build();
  paymentRepo.storePaymentEvent(event);
  notificationProxy.sendPaymentNotification();
}
```

The logging lines are moved into a separate **aspect** — the business method stays clean and focused only on what it does, not on how it's logged, secured, or audited.

**Key principle:**
- Aspect-Oriented Programming (AOP) = a technique to **extract cross-cutting concerns** (logging, security, transactions, error handling) away from business logic.
- Spring itself uses AOP internally to implement major features like **transactions** (chapter 13) and **security**.
- ⚠️ With great power comes great responsibility — overusing aspects hides relevant logic and makes apps **harder** to maintain, not easier.

---

## 2. Aspect Terminology

| Term | Meaning |
|---|---|
| **Aspect** | The piece of logic Spring executes when a chosen method is called |
| **Advice** | *When* the aspect logic runs relative to the method (before, after, around, etc.) |
| **Pointcut** | *Which* methods get intercepted (an expression that selects methods) |
| **Join point** | The event that triggers the aspect — in Spring, this is always a **method call** |
| **Target object** | The bean whose method is being intercepted |
| **Weaving** | The process by which Spring plugs the aspect logic into the method call (via a proxy) |

![](p1.png)

**Example sentence that ties it together:**
> We want **some logic** (the **aspect**) to be executed **before** (the **advice**) each **execution** (the **join point**) of method `publishComment()`, which belongs to **the CommentService bean** (the **target object**) — and the expression selecting that method is the **pointcut**.

---

## 3. Proxies and Weaving

**Rule:** To apply an aspect, the target object **must be a bean** in the Spring context — Spring needs to know about any object it manages.

Once a bean becomes an aspect target, Spring does **not** give you a direct reference to the real object. Instead, it gives you a **proxy** object.

- The proxy wraps the real bean.
- Any call to the bean (via `getBean()` or via DI) actually goes through the **proxy**.
- The proxy executes the aspect logic and then **delegates** to the real method.

![](p2.png)

**Proof it's a proxy:**
```java
var service = context.getBean(CommentService.class);
System.out.println(service.getClass());
// Output: class services.CommentService$$EnhancerBySpringCGLIB$$12491022
```
The `$$EnhancerBySpringCGLIB$$` suffix shows Spring "enhanced" the bean with proxy behavior.

![](p3.png)

**Without vs. with aspect — call flow:**
- **Without aspect:** caller → `CommentService.publishComment()` directly.
- **With aspect:** caller → **Proxy** (runs aspect logic) → delegates → `CommentService.publishComment()`.

![](p4.png)

---

## 4. Implementing a Simple Aspect (Step by Step)

**Scenario:** Log when a use-case method starts and ends (e.g., for auditing requirements).

**Dependencies needed (pom.xml):**
```xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-context</artifactId>
  <version>5.2.8.RELEASE</version>
</dependency>
<dependency> <!-- needed to implement aspects -->
  <groupId>org.springframework</groupId>
  <artifactId>spring-aspects</artifactId>
  <version>5.2.8.RELEASE</version>
</dependency>
```

### The 4 Steps to Create an Aspect

![](p4.png)

**Step 1 — Enable the aspects mechanism:**
```java
@Configuration
@ComponentScan(basePackages = "services")
@EnableAspectJAutoProxy   // ← enables AOP capabilities
public class ProjectConfiguration {
}
```

**Step 2 — Create the aspect class and add it as a bean:**
```java
@Aspect
public class LoggingAspect {
  public void log() {
    // to implement
  }
}
```
Add it to the context (e.g., via `@Bean`):
```java
@Configuration
@ComponentScan(basePackages = "services")
@EnableAspectJAutoProxy
public class ProjectConfiguration {
  @Bean
  public LoggingAspect aspect() {
    return new LoggingAspect();
  }
}
```

> 💡 `@Aspect` is **not** a stereotype annotation. It only marks the class as an aspect — Spring won't automatically create a bean for it. You must explicitly register it as a bean (via `@Bean` or a stereotype annotation like `@Component`). Forgetting this is a very common mistake.

**Step 3 — Use an advice annotation + pointcut expression:**
```java
@Aspect
public class LoggingAspect {
  @Around("execution(* services.*.*(..))")
  public void log(ProceedingJoinPoint joinPoint) throws Throwable {
    joinPoint.proceed(); // delegates to the real method
  }
}
```

**Step 4 — Implement the aspect logic:**
```java
@Aspect
public class LoggingAspect {
  private Logger logger = Logger.getLogger(LoggingAspect.class.getName());

  @Around("execution(* services.*.*(..))")
  public void log(ProceedingJoinPoint joinPoint) throws Throwable {
    logger.info("Method will execute");
    joinPoint.proceed();
    logger.info("Method executed");
  }
}
```

![](p6.png)

**Output:**
```
INFO: Method will execute
INFO: Publishing comment:Demo comment
INFO: Method executed
```

> ⚠️ If `proceed()` is **not called**, the aspect never delegates to the real method — the caller has no idea the real method never ran. This can be intentional (e.g., authorization aspects blocking the call).

![](p7.png)

![](p8.png)

---

## 5. The AspectJ Pointcut Language

### Basic `execution()` Syntax

```
execution(modifiers-pattern? return-type-pattern declaring-type-pattern? method-name-pattern(param-pattern) throws-pattern?)
```

Simplified, commonly used form:
```
execution(Return_Type Package.Class.Method(Parameters))
```

### Reading the Example Expression

```
execution(* services.*.*(..))
```

| Part | Meaning |
|---|---|
| `execution(...)` | "When the method is called..." |
| First `*` | Any return type |
| `services` | Must be in the `services` package |
| Second `*` | Any class |
| Third `*` | Any method name |
| `(..)` | Any parameters (any number, any type) |

![](p5.png)

> 💡 Don't be intimidated — in practice, complex expressions are rarely needed. When in doubt, check the AspectJ documentation. **Simpler is better.**

### Practical AspectJ Pointcut Examples

The basic structure is always:

```
execution(Return_Type Package.Class.Method(Parameters))
```

**1. Targeting a specific return type**

- Methods that return `void` only:
  `"execution(void services.*.*(..))"`
- Methods that return the `Comment` class only:
  `"execution(models.Comment services.*.*(..))"`
- Any return type (primitive or object): use `*`.

**2. Targeting a specific class or multiple classes**

- A single specific class named `CommentService`:
  `"execution(* services.CommentService.*(..))"`
- Any class whose name starts with `Service` (e.g., `CommentService`, `UserService`):
  `"execution(* services.*Service.*(..))"`
- Multiple specific classes (using the logical operators `||` or `or`):
  `"execution(* services.CommentService.*(..)) || execution(* services.UserService.*(..))"`

**3. Targeting a specific method or multiple methods**

- One specific method named `publishComment` in any class:
  `"execution(* services.*.publishComment(..))"`
- Any method whose name starts with `get` (e.g., to monitor all getters):
  `"execution(* services.*.get*(..))"`
- Multiple specific methods inside the same class:
  `"execution(* services.CommentService.publishComment(..)) || execution(* services.CommentService.deleteComment(..))"`

**4. Targeting specific parameters (or any parameters)**

- A method that takes no parameters at all `()`:
  `"execution(* services.*.*())"`
- A method that takes exactly one parameter, which must be of type `Comment`:
  `"execution(* services.*.*(models.Comment))"`
- A method whose first parameter is of type `Long` (e.g., an ID), followed by any number and type of other parameters:
  `"execution(* services.*.*(Long, ..))"`
- A method that takes any parameters of any type and any count `(..)`: (this is the most commonly used form in real-world projects, since it's the simplest):
  `"execution(* services.*.*(..))"`

---

## 6. Accessing & Altering Method Parameters and Return Values

The `ProceedingJoinPoint` parameter represents the intercepted method and gives access to its metadata:

```java
String methodName = joinPoint.getSignature().getName();
Object[] arguments = joinPoint.getArgs();
```

### Logging Parameters and Return Value

```java
@Aspect
public class LoggingAspect {
  private Logger logger = Logger.getLogger(LoggingAspect.class.getName());

  @Around("execution(* services.*.*(..))")
  public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
    String methodName = joinPoint.getSignature().getName();
    Object[] arguments = joinPoint.getArgs();

    logger.info("Method " + methodName + " with parameters " + Arrays.asList(arguments) + " will execute");

    Object returnedByMethod = joinPoint.proceed();

    logger.info("Method executed and returned " + returnedByMethod);
    return returnedByMethod;
  }
}
```

![](p8.png)

### Aspects Can Alter Behavior Entirely

An aspect can:
- Change the **parameter values** sent to the intercepted method (pass a custom array to `proceed(newArguments)`).
- Change the **return value** the caller receives (return something different from what `proceed()` returned).
- **Throw** or **catch/handle** exceptions from the intercepted method.

```java
@Around("execution(* services.*.*(..))")
public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
  String methodName = joinPoint.getSignature().getName();
  Object[] arguments = joinPoint.getArgs();

  logger.info("Method " + methodName + " with parameters " + Arrays.asList(arguments) + " will execute");

  Comment comment = new Comment();
  comment.setText("Some other text!");
  Object[] newArguments = {comment};

  Object returnedByMethod = joinPoint.proceed(newArguments); // ← different params sent

  logger.info("Method executed and returned " + returnedByMethod);
  return "FAILED"; // ← different value returned to caller
}
```

![](p9.png)

> ⚠️ Caution: The caller and the real method become "unaware" of each other's true values. This is powerful but dangerous — use it only when it genuinely simplifies understanding, never to hide critical business logic.

---

## 7. Intercepting Annotated Methods (Custom Annotations)

Instead of complex `execution()` expressions, you can mark specific methods with a **custom annotation** and tell the aspect to intercept only those.

### Step 1 — Define the Custom Annotation

```java
@Retention(RetentionPolicy.RUNTIME) // ← required: makes annotation readable at runtime
@Target(ElementType.METHOD)          // ← restricts usage to methods
public @interface ToLog {
}
```

### Step 2 — Annotate the Target Methods

```java
@Service
public class CommentService {
  private Logger logger = Logger.getLogger(CommentService.class.getName());

  public void publishComment(Comment comment) {
    logger.info("Publishing comment:" + comment.getText());
  }

  @ToLog // ← only this method gets intercepted
  public void deleteComment(Comment comment) {
    logger.info("Deleting comment:" + comment.getText());
  }

  public void editComment(Comment comment) {
    logger.info("Editing comment:" + comment.getText());
  }
}
```

### Step 3 — Use `@annotation()` Pointcut Expression

```java
@Aspect
public class LoggingAspect {
  private Logger logger = Logger.getLogger(LoggingAspect.class.getName());

  @Around("@annotation(ToLog)") // ← intercept any method annotated with @ToLog
  public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
    // same logic as before
  }
}
```

![](p10.png)

![](p11.png)

Only `deleteComment()` is intercepted; `publishComment()` and `editComment()` run normally.

### Applying `@ToLog` to a Whole Class

Spring offers two smart ways to apply an annotation to an **entire class at once**, instead of repeating it on every method or writing a clunky `execution()` expression.

**Option 1 — Move the annotation onto the class itself 🚀 (most commonly used)**

Instead of letting the annotation work only at the method level, we modify it so it can also be placed above the class. Spring then automatically understands that **every** method inside that class is now intercepted.

1. Modify the custom annotation (add `TYPE` to `@Target`):
```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD}) // 💡 valid on a class (TYPE) and on a method
public @interface ToLog {
}
```

2. Place the annotation above the class, in one shot:
```java
@Service
@ToLog // 🎯 done! this single line covers all 20 methods inside the class automatically
public class CommentService {
    public void method1() { ... }
    public void method2() { ... }
    // ... all 20 methods are now intercepted
}
```

3. Update the pointcut expression in the aspect — instead of `@annotation`, use `@within`:
```java
@Aspect
@Component
public class LoggingAspect {

    // 💡 @within means: intercept any method inside a class annotated with @ToLog
    @Around("@within(ToLog)")
    public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
        // your logic
        return joinPoint.proceed();
    }
}
```

**Option 2 — Combination (smartly mixing both approaches)**

Sometimes you need something richer: "intercept all the methods inside the `services` package (write the bulky `execution()` expression only once for the whole package), but only if the classes are also marked with a specific annotation." Spring lets you combine pointcut conditions using logical operators like `&&`.

Example:
```java
@Around("execution(* services.*.*(..)) && @within(ToLog)")
```

This line means: intercept only methods that are inside the `services` package — not all of them — and whose class is also annotated with `@ToLog`.

### Why Isn't `@Aspect` a Stereotype Annotation? And How Can It Sometimes NOT Be a Bean?

A very fair question: "Since this is interception code that needs Spring, why doesn't Spring just turn it into a bean automatically?"

**The reason is architectural/design philosophy:** the Spring Framework developers wanted to fully separate "an object's role as an Aspect" from "how that object is created and managed."

The `@Aspect` annotation originally comes from a well-known external project called **AspectJ** (not from Spring itself). Spring just borrows this syntax. To keep flexibility, Spring effectively says: "tell me this class is an Aspect, and leave the creation strategy up to you."

**Are there cases where an Aspect is NOT a Spring bean?**

Yes — in advanced AOP scenarios (also known as compile-time / AspectJ weaving):

1. **Interception without the Spring context:** In very large projects, sometimes you need to intercept methods on objects created with plain `new` outside Spring (e.g., domain objects or entities). In this case, you use the original AspectJ compiler, which weaves the aspect code directly into the `.class` files at compile time. Here, the aspect doesn't need to be a Spring bean at all, and doesn't need `@Component`, because Java handles it as a normal object at runtime, completely outside the Spring context.

2. **Multiple configurations from one class:** Sometimes you want a single Aspect class, but you need to create 3 different beans from it in the context, each configured with different parameters (passed through the constructor). If you put `@Component` on the class, Spring forces a single automatic instance (singleton). But if you leave it without a stereotype annotation, you can go to your configuration class and do this:

```java
@Bean
public LoggingAspect securityAspect() { return new LoggingAspect("SECURITY"); }

@Bean
public LoggingAspect performanceAspect() { return new LoggingAspect("PERFORMANCE"); }
```

---

## 8. Other Advice Annotations

`@Around` is the most powerful (covers before/after/instead-of and can alter parameters/return value), but Spring offers 4 simpler alternatives. Use the simplest one that satisfies the requirement.

| Annotation | When it runs | Receives |
|---|---|---|
| `@Around` | Wraps the entire method call — before AND after, can skip/alter the call | `ProceedingJoinPoint` (must call `proceed()`) |
| `@Before` | Before the intercepted method executes | `JoinPoint` |
| `@AfterReturning` | After the method **successfully returns** (not called if exception thrown) | `JoinPoint` + the returned value (via `returning` attribute) |
| `@AfterThrowing` | Only if the method **throws an exception** | `JoinPoint` + the exception (via `throwing` attribute) |
| `@After` | Always — after success OR exception (like `finally`) | `JoinPoint` |

> 💡 With `@Before`, `@AfterReturning`, `@AfterThrowing`, and `@After`, the aspect method does **not** receive `ProceedingJoinPoint` and cannot decide whether to delegate — Spring handles delegation automatically based on the annotation's meaning.

### `@AfterReturning` Example

```java
@Aspect
public class LoggingAspect {
  private Logger logger = Logger.getLogger(LoggingAspect.class.getName());

  @AfterReturning(value = "@annotation(ToLog)", returning = "returnedValue")
  public void log(Object returnedValue) {
    logger.info("Method executed and returned " + returnedValue);
  }
}
```
- `returning = "returnedValue"` tells Spring which parameter receives the method's return value. The parameter name must match.

### Full `@Before` Example (the automatic gatekeeper)

```java
@Aspect
@Component
public class SecurityCheckAspect {
    private Logger logger = Logger.getLogger(SecurityCheckAspect.class.getName());

    // 💡 Intercept methods annotated with @ToLog before they start
    @Before("@annotation(ToLog)")
    public void validateBeforeExecution(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        Object[] args = joinPoint.getArgs();

        // Quick logic before execution
        logger.info("🛡️ [Before Advice]: Checking system health and logs before calling: " + methodName);
        logger.info("🛡️ Parameters passed to the method: " + Arrays.asList(args));

        // 💡 Note: there is no joinPoint.proceed() here!
        // As soon as this method finishes, Spring automatically lets the business method run.
    }
}
```

**Execution flow in RAM:**

Let's trace this step by step the moment the app starts and calls `deleteComment`:

1. `Main` calls `deleteComment`.
2. The proxy intercepts the call.
3. The proxy first runs our `@Before` code ⬅️ prints: `🛡️ [Before Advice]: Checking system health...`
4. The `@Before` code finishes successfully ⬅️ the proxy automatically passes control to the real service.
5. The real service executes ⬅️ and prints: `Deleting comment...`

**When to use `@Before` in real-world projects?**

- **Simple logging:** for example, recording in a file or database that "user X accessed method Y at time Z" (auditing purposes).
- **Input validation:** imagine the method takes an ID parameter, and you want to make sure it's not `null` or negative before wasting time hitting the database. If the data is invalid, you can throw an `IllegalArgumentException` from inside `@Before`, blocking the call so the business logic never runs.

### Full `@AfterThrowing` Example (the crash catcher)

This annotation only runs if the method throws an error. If the method succeeds, this aspect behaves as if it doesn't exist.

```java
@Aspect
@Component
public class ErrorHandlingAspect {
    private Logger logger = Logger.getLogger(ErrorHandlingAspect.class.getName());

    // 💡 The magic here: we define the pointcut and tell Spring the name of the exception variable we'll receive
    @AfterThrowing(
        value = "@annotation(ToLog)",          // 1. intercept methods annotated with @ToLog
        throwing = "exceptionInstance"          // 2. capture the exception object and name it this
    )
    public void logCrash(JoinPoint joinPoint, RuntimeException exceptionInstance) { // 3. the exception is passed in here

        String methodName = joinPoint.getSignature().getName();

        // 4. handling logic: print the method name and the exception message
        logger.severe("💥 ALERT! Method [" + methodName + "] crashed!");
        logger.severe("Reason of failure: " + exceptionInstance.getMessage());

        // In reality, you could send an Email or SMS to the admin here if the system goes down!
    }
}
```

**Engineering notes on the code:**

- `throwing = "exceptionInstance"`: this tells Spring: "whatever exception happens inside the original method, catch it and pass it to me as a parameter named `exceptionInstance`."
- **Exception type:** here I wrote `RuntimeException` to catch only that type, but if you want a broader catch-all for any Java error, you can write `Throwable` or `Exception`.
- **JoinPoint:** notice we used a plain `JoinPoint`, not `ProceedingJoinPoint` — because here we're not proceeding with the method (there's no `proceed()`), we're just reading metadata such as the current method's name via `joinPoint.getSignature().getName()`.

### Full `@After` Example (the mandatory finally block)

This annotation runs in all cases — whether the method succeeds or throws, it will execute. Exactly like writing a `finally {}` block in Java. Excellent for cleaning up memory or closing connections.

```java
@Aspect
@Component
public class CleanUpAspect {
    private Logger logger = Logger.getLogger(CleanUpAspect.class.getName());

    @After("@annotation(ToLog)") // 💡 very simple, takes no extra parameters
    public void releaseResources(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();

        // Code that runs mandatorily at the end of the journey
        logger.info("🧹 [CleanUp]: Method [" + methodName + "] finished execution. Releasing connections...");
    }
}
```

**The complete scenario in RAM (if the method throws an error!)**

Let's trace this step by step if the `deleteComment` method throws an error while running:

1. `Main` calls `deleteComment`.
2. The proxy receives the request and forwards it to the real service.
3. While the real service is running, an error occurs and it throws `RuntimeException("Database connection timeout!")`.
4. The proxy catches the error mid-flight, and before throwing it back to `Main`, it runs our aspects in this order:
   - **First:** it runs the `@AfterThrowing` code ⬅️ prints to the console: `💥 ALERT! Method [deleteComment] crashed! Reason: Database connection...`
   - **Second:** it runs the `@After` code (since it executes in all cases) ⬅️ prints to the console: `🧹 [CleanUp]: Method [deleteComment] finished...`
5. Finally, the proxy passes the error back to `Main`, where the program either stops or handles it.

### Putting It All Together: A Full Aspect with All the Weapons!

To visualize this whole chapter in one class, your Aspect class can contain all of these annotations together, all watching the same thing! Look at this engineering blueprint:

```java
@Aspect
@Component
public class MasterAspect {

    @Before("@annotation(ToLog)")
    public void doBefore() { /* runs first, before anything else */ }

    @AfterReturning(value = "@annotation(ToLog)", returning = "result")
    public void doAfterReturning(Object result) { /* runs only if the method succeeds */ }

    @AfterThrowing(value = "@annotation(ToLog)", throwing = "ex")
    public void doAfterThrowing(RuntimeException ex) { /* runs only if the method throws */ }

    @After("@annotation(ToLog)")
    public void doAfter() { /* runs last, no matter what, like finally */ }
}
```

---

## 9. The Aspect Execution Chain (Multiple Aspects on One Method)

A single method can be intercepted by **multiple aspects** (e.g., `LoggingAspect` + `SecurityAspect`). Each aspect's `proceed()` call delegates to the **next** aspect in the chain — or to the real method if it's the last one.

![](p12.png)

### Why Order Matters

If `SecurityAspect` runs **first** and decides not to call `proceed()` (e.g., access denied), then `LoggingAspect` never runs — so failed/blocked calls won't be logged.

If `LoggingAspect` runs **first**, it always logs the attempt — regardless of whether `SecurityAspect` later blocks it.

![](p12.png)

> By default, **Spring does not guarantee** the execution order of multiple aspects on the same method.

### Controlling Order with `@Order`

```java
@Aspect
@Order(1) // executes first (lower number = earlier)
public class SecurityAspect { ... }

@Aspect
@Order(2) // executes second
public class LoggingAspect { ... }
```

**Execution flow with this order:**
```
Main → SecurityAspect → LoggingAspect → CommentService.publishComment()
                                       ← LoggingAspect ← SecurityAspect ← Main
```

![](p13.png)

![](p14.png)

**Rule of thumb:** The smaller the `@Order` value, the **earlier** the aspect executes (it's the outermost layer of the proxy chain). If two aspects have the same value, order is again undefined.

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Aspect | Logic Spring executes around a chosen method call |
| Advice | *When* the aspect logic runs (before/after/around/etc.) |
| Pointcut | *Which* methods get intercepted (an AspectJ expression) |
| Join point | The triggering event — always a method call in Spring |
| Target object | The bean whose method is intercepted (must be a Spring bean) |
| Weaving | Spring plugging aspect logic into the call via a proxy |
| Proxy | An "enhanced" object Spring gives instead of the real bean |
| `@Aspect` | Marks a class as an aspect — NOT a stereotype, still needs a bean declaration |
| `@EnableAspectJAutoProxy` | Enables AOP in the configuration class |
| `execution(...)` | Pointcut expression selecting methods by signature/package/class |
| `@annotation(X)` | Pointcut expression selecting methods annotated with `@X` |
| `@within(X)` | Pointcut expression selecting all methods inside a class annotated with `@X` |
| `proceed()` | Delegates to the next aspect / the real method; skipping it blocks execution |
| `@Around` | Most powerful — can run before/after/instead, alter params & return value |
| `@Before` | Runs before the method; cannot stop or alter the call itself |
| `@AfterReturning` | Runs after success only; can access the returned value |
| `@AfterThrowing` | Runs only if an exception is thrown; can access the exception |
| `@After` | Always runs (like `finally`), success or failure |
| Multiple aspects | Form an execution chain; order isn't guaranteed by default |
| `@Order(n)` | Controls execution order — smaller n = executes earlier |
| Use aspects for | Logging, security, transactions, error handling — cross-cutting concerns only |
| Avoid | Overusing aspects — it hides relevant logic and hurts maintainability |
