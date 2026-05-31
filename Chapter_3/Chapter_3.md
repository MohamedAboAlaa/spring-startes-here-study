# Chapter 3 — The Spring Context: Wiring Beans
### Revision Notes

---

## 1. The Big Picture: What Is Wiring?

In Chapter 2 you learned to add beans to the Spring context. Now the question is: how do beans **talk to each other**?

In real apps, objects delegate work to other objects. To do this, Spring must know about the relationships between beans — one bean must hold a **reference** to another. Establishing these references is called **wiring**.

**The scenario used throughout this chapter:**
- A `Person` bean and a `Parrot` bean both exist in the context.
- Goal: make the person **own** the parrot (a "has-A" relationship).

![](p1.png)

![](p2.png)

**Starting state (no link yet):**
```java
// Output before wiring:
Person's name: Ella
Parrot's name: Koko
Person's parrot: null   // ← no relationship yet
```

![](p3.png)

---

## 2. Approach 1 — Wiring via Direct Method Call

The simplest way: inside the `person()` method, **directly call** the `parrot()` method to get the parrot instance and assign it.

```java
@Configuration
public class ProjectConfig {

  @Bean
  public Parrot parrot() {
    Parrot p = new Parrot();
    p.setName("Koko");
    return p;
  }

  @Bean
  public Person person() {
    Person p = new Person();
    p.setName("Ella");
    p.setParrot(parrot());  // ← direct call to the other @Bean method
    return p;
  }
}
```

![](p4.png)

**Output after wiring:**
```
Person's name: Ella
Person's parrot: Parrot : Koko
```

### ⚠️ Important: Does this create two Parrot instances?

**No!** Spring intercepts the call to `parrot()` and checks the context first.

![](p5.png)

![](p6.png)

**Spring's logic when a `@Bean` method calls another `@Bean` method:**
- If the bean **already exists** in the context → Spring returns the existing instance directly (skips the method body).
- If the bean **doesn't exist yet** → Spring calls the method and creates it.

**Quick proof:** Add a print statement to the `Parrot` constructor. It will only print **once**, confirming only one instance is ever created.

```
Parrot created          ← appears only once
Person's name: Ella
Person's parrot: Parrot : Koko
```

---

## 3. Approach 2 — Wiring via `@Bean` Method Parameters (Auto-wiring)

Instead of calling the other method directly, **add a parameter** to your `@Bean` method. Spring sees the parameter and automatically injects the matching bean from the context.

```java
@Bean
public Person person(Parrot parrot) {  // ← Spring injects the Parrot bean here
  Person p = new Person();
  p.setName("Ella");
  p.setParrot(parrot);
  return p;
}
```

![](p7.png)

**Key advantage over direct call:** works whether the dependency was defined with `@Bean` *or* a stereotype annotation like `@Component`.

---

## 4. Dependency Injection (DI) — The Core Concept

When Spring **sets a value into a field or parameter** on your behalf, that is called **Dependency Injection (DI)**.

DI is an application of the **IoC principle**:
- Without IoC → your app controls its dependencies.
- With IoC / DI → the framework (Spring) controls your app by injecting values.

![](p8.png)

---

## 5. Approach 3 — `@Autowired` Annotation

Used when you **can modify the class** (i.e., it's your own class, not a library class). You annotate directly inside the class where the dependency is needed — making the relationship visible at a glance.

There are **3 ways** to use `@Autowired`:

| Method | Production use | Notes |
|---|---|---|
| Field injection | ❌ Avoid | Simple but can't use `final`; harder to test |
| Constructor injection | ✅ Recommended | Allows `final` fields; best for testing |
| Setter injection | ⚠️ Rare | Harder to read; not recommended |

---

### 5.1 Field Injection (Simple but Not Recommended for Production)

```java
@Component
public class Person {
  private String name = "Ella";

  @Autowired               // ← Spring injects the Parrot bean directly into this field
  private Parrot parrot;
}
```

![](p9.png)

**Why avoid in production?**
- Cannot declare the field `final` → nothing stops someone from changing it later.
- Harder to manage in unit tests (can't pass the value via constructor).

---

### 5.2 Constructor Injection ✅ (Recommended)

```java
@Component
public class Person {
  private String name = "Ella";
  private final Parrot parrot;   // ← can now be final

  @Autowired
  public Person(Parrot parrot) {
    this.parrot = parrot;
  }
}
```

![](p10.png)

**Why this is best:**
- Field can be `final` — value is locked after initialization.
- Easy to supply the dependency manually in unit tests (just call `new Person(mockParrot)`).
- Spring 4.3+: if there's **only one constructor**, you can omit `@Autowired` entirely.

---

### 5.3 Setter Injection (Rare)

```java
@Component
public class Person {
  private Parrot parrot;

  @Autowired
  public void setParrot(Parrot parrot) {
    this.parrot = parrot;
  }
}
```

Avoid in new code. You may encounter it in older projects.

---

## 6. Circular Dependencies — The Deadlock Trap

A **circular dependency** happens when:
- Bean A needs Bean B to be created.
- Bean B also needs Bean A to be created.
- Spring is stuck in a deadlock.

![](p11.png)

**Example of circular dependency:**
```java
// Person needs Parrot
@Autowired
public Person(Parrot parrot) { ... }

// Parrot needs Person
@Autowired
public Parrot(Person person) { ... }
```

**Spring's error message:**
```
BeanCurrentlyInCreationException: Error creating bean with name 'parrot':
Requested bean is currently in creation: Is there an unresolvable circular reference?
```

**Fix 1:** Redesign your classes. Objects mutually depending on each other is bad class design — restructure so the dependency only flows one way.

**Fix 2:** Change from Constructor Injection to Setter or Field Injection, as Spring in Constructor Injection is forced to get the dependency while making the object, but in Setter or Field, Spring can make new empty objects and then connect them.

**Fix 3:** Use `@Lazy` annotation, as you put this annotation on one of both constructors as this tells Spring to make a Proxy Object and doesn't read the real dependency untill we call it while working.


Person's class
```java
package org.example;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@Component
public class Person {
    private final Parrot parrot;

    @Autowired
  
    public Person(@Lazy Parrot parrot) { 
        this.parrot = parrot;
    }
    
    public Parrot getParrot() {
        return parrot;
    }
}
```

Parrot's class (not changed)
```java
package org.example;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class Parrot {
    private final Person person;

    @Autowired
    public Parrot(Person person) {
        this.person = person;
    }
}
```

---

## 7. Choosing Between Multiple Beans of the Same Type

When Spring has **more than one bean of the same type** and needs to inject one, how does it decide?

**Spring's decision logic:**

```
1. Does the parameter/field name match a bean name?
      → YES: inject that bean.
      → NO: continue...

2. Is one of the beans marked @Primary?
      → YES: inject the primary bean.
      → NO: continue...

3. Is @Qualifier used to specify a name?
      → YES: inject the named bean.
      → NO: throw exception (NoUniqueBeanDefinitionException)
```

![](p14.svg)

---

### 7.1 Matching by Parameter Name

```java
@Bean
public Person person(Parrot parrot2) {  // ← name "parrot2" matches bean named "parrot2"
  p.setParrot(parrot2);
  ...
}
```

![](p12.png)

**⚠️ Risk:** Someone could rename the parameter during refactoring and accidentally break the wiring. Prefer `@Qualifier` for clarity.

---

### 7.2 Using `@Qualifier` (Recommended Approach)

Explicitly name the bean you want injected, regardless of the parameter name:

```java
// In a @Bean method:
@Bean
public Person person(@Qualifier("parrot2") Parrot parrot) {
  p.setParrot(parrot);
  ...
}

// In a constructor with @Autowired:
@Component
public class Person {
  private final Parrot parrot;

  public Person(@Qualifier("parrot2") Parrot parrot) {
    this.parrot = parrot;
  }
}
```

![](p13.png)

**Output:**
```
Person's name: Ella
Person's parrot: Parrot : Miki
```

---

## 8. Summary of All Approaches

| Approach | Syntax | When to use |
|---|---|---|
| Direct `@Bean` method call | `p.setParrot(parrot())` | Simple; both beans defined with `@Bean` |
| `@Bean` method parameter | `person(Parrot parrot)` | Flexible; works with `@Bean` or `@Component` |
| `@Autowired` on field | `@Autowired private Parrot parrot` | Proofs of concept, tests only |
| `@Autowired` on constructor | `@Autowired public Person(Parrot p)` | **Production code — recommended** |
| `@Autowired` on setter | `@Autowired public void setParrot(...)` | Avoid; only in legacy code |

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Wiring | Establishing a reference between two beans in the Spring context |
| Auto-wiring | Spring automatically injects the right bean into a field/parameter |
| Dependency Injection (DI) | Spring sets a value into your field or parameter — an application of IoC |
| `@Autowired` | Annotation telling Spring to inject a bean value at that location |
| `@Qualifier("name")` | Specifies exactly which bean to inject when multiple of same type exist |
| `@Primary` | Marks the default bean to inject when no qualifier is specified |
| Circular Dependency | A → needs B, B → needs A; Spring deadlocks; fix by redesigning classes |
| Constructor injection | Preferred: allows `final` fields, easier testing |
| Field injection | Avoid in production: no `final`, harder to test |
| Parameter name matching | Spring uses parameter name as fallback bean selector — fragile, prefer `@Qualifier` |
