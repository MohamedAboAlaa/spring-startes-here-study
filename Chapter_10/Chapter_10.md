# Chapter 10 — Implementing REST Services
### Revision Notes

---

## 1. The Big Picture: What Is a REST Service?

REST (representational state transfer) is one of the most common ways to implement **communication between two apps**. One app (the server) exposes functionality through **endpoints** that another app (the client) can call over HTTP.

**Where REST shows up:**
- Web app ↔ backend (e.g., a JavaScript frontend built with Angular, React, or Vue.js calling a backend)
- Mobile app ↔ backend
- Backend service ↔ backend service (common in apps composed of multiple services)

![](1.png)

*(REST services are a communication method between two apps — client/mobile/web all calling backend services via REST, and backend services calling each other via REST too)*

**Key idea:** In Spring, a REST endpoint is still just a **controller action** mapped to an HTTP method and path — the same Spring MVC mechanism from web apps. The only difference: there's no view resolver. The server sends back **directly** what the controller's action returns.

![](2.png)

*(Spring MVC flow for REST: dispatcher servlet → handler mapping → controller → response returned directly, no view resolver step)*

**Comparison with the standard MVC flow:**

| Step | Web app (view-based) | REST endpoint |
|---|---|---|
| Controller returns | View name | Data (object/string) |
| View resolver used? | ✅ Yes | ❌ No |
| Response body | Rendered HTML page | Raw data (usually JSON) |

---

### ⚠️ Communication Issues to Keep in Mind

Before diving into REST, be aware of the problems it can bring:

- **Timeouts** — if the controller's action takes too long, the HTTP call may time out.
- **Large payloads** — sending more than a few megabytes in one call usually isn't the right choice; it can break the communication.
- **Concurrency pressure** — too many simultaneous calls on an endpoint can overload the app.
- **Unreliable networks** — the network is never 100% reliable; a REST call can always fail because of it.

> When designing REST communication, always think about what happens if a call fails: Could data become inconsistent? How does the client know something went wrong? These are architecture-level concerns beyond this chapter's scope (see J. J. Geewax's *API Design Patterns*, Manning, 2021, for a deep dive).

- خلي بالك انه نفس المشاكل دي و اكتر بتحصل برضه في طريقة ال No Separation بس اتكلم اكتر عن طريقة ال REST عشان الناس بتنخدع فيها و فاكراها هي الحل للمشاكل بس لا.
المشاكل دي هي مشاكل Architecture وشبكات (Network) وبتصيب أي سيستم في الدنيا مهما كانت طريقته. لكن الكاتب بيحذرك منها هنا لأنك في الـ REST بتعتمد على الشبكة بشكل مرعب (بين الـ Client والـ Server، أو بين السيرفرات وبعضها)، ولازم تتعلم إزاي تصمم الـ API بتاعك بحيث يكون "مقاوم للصدمات" (Resilient).
---

## 2. Implementing a REST Endpoint

### 2.1 `@ResponseBody` — the Building Block

Starting from a normal `@Controller`, add `@ResponseBody` to tell the dispatcher servlet: *this method doesn't return a view name — it returns the response body directly.*

```java
@Controller
public class HelloController {

  @GetMapping("/hello")
  @ResponseBody               // ← response is sent directly, no view lookup
  public String hello() {
    return "Hello!";
  }
}
```

**The problem:** once a controller has multiple actions, repeating `@ResponseBody` on every method is annoying and duplicative.

```java
@Controller
public class HelloController {

  @GetMapping("/hello")
  @ResponseBody
  public String hello() {
    return "Hello!";
  }

  @GetMapping("/ciao")
  @ResponseBody              // ← duplicated
  public String ciao() {
    return "Ciao!";
  }
}
```

### 2.2 `@RestController` — the Clean Solution

`@RestController` = `@Controller` + `@ResponseBody` applied to **every** action in the class. No more repetition.

```java
@RestController              // ← replaces @Controller, applies to all methods
public class HelloController {

  @GetMapping("/hello")
  public String hello() {
    return "Hello!";
  }

  @GetMapping("/ciao")
  public String ciao() {
    return "Ciao!";
  }
}
```

---

## 3. Calling and Testing an Endpoint

Two must-know tools for calling REST endpoints:

| Tool | Type | Best for |
|---|---|---|
| **Postman** | GUI | Everyday manual testing, friendly interface |
| **cURL** | Command-line | Scripts, SSH sessions, no-GUI environments |

*(A third approach — integration tests — is covered in chapter 15.)*

### 3.1 Using Postman

![](3.png)

*(Postman interface: select HTTP method, enter the URI in the address bar, configure params/headers/body in the tabs, click Send)*

![](4.png)

*(Postman response view: status code, execution time, transferred bytes, response body, and headers)*

### 3.2 Using cURL

```bash
curl http://localhost:8080/hello
```

```
Hello!
```

- GET is the default method, so it doesn't need to be specified.
- To be explicit (or for non-GET methods), use `-X`:

```bash
curl -X GET http://localhost:8080/hello
```

- For verbose details (status, headers, timing), add `-v`:

```bash
curl -v http://localhost:8080/hello
```

```
Trying ::1:8080...
* Connected to localhost (::1) port 8080 (#0)
> GET /hello HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.73.0
> Accept: */*
>
< HTTP/1.1 200                              ← response status
< Content-Type: text/plain;charset=UTF-8
< Content-Length: 6
< Date: Fri, 25 Dec 2020 23:11:02 GMT
<
Hello!                                      ← response body
* Connection #0 to host localhost left intact
```

---

## 4. Managing the HTTP Response

The HTTP response is made of three parts:

| Part | Description |
|---|---|
| **Headers** | Short pieces of data (usually a few words) |
| **Body** | The larger amount of data the backend sends back |
| **Status** | Short code representing the request's result |

### 4.1 Returning Objects (DTOs) as the Response Body

An object used to model transferred data is called a **DTO (data transfer object)**.

```java
public class Country {
  private String name;
  private int population;

  public static Country of(String name, int population) {
    Country country = new Country();
    country.setName(name);
    country.setPopulation(population);
    return country;
  }
  // Omitted getters and setters
}
```

```java
@RestController
public class CountryController {

  @GetMapping("/france")
  public Country france() {
    Country c = Country.of("France", 67);
    return c;               // ← Spring serializes this to JSON automatically
  }
}
```

By default, Spring converts the returned object into a **JSON**-formatted string:

```json
{
  "name": "France",
  "population": 67
}
```

![](5.png)

*(Postman showing the /france endpoint response body as JSON)*

### 4.2 Returning Collections

```java
@GetMapping("/all")
public List<Country> countries() {
  Country c1 = Country.of("France", 67);
  Country c2 = Country.of("Spain", 47);
  return List.of(c1, c2);
}
```

```json
[
  { "name": "France", "population": 67 },
  { "name": "Spain",  "population": 47 }
]
```

- JSON lists use square brackets `[ ]`.
- Objects use curly braces `{ }` and are separated by commas.

> JSON is by far the most common format for REST responses. Spring supports other formats (XML, YAML) via custom converters, but you'll rarely need them in practice.

### 4.3 Setting Response Status and Headers

Spring's default statuses:

| Status | Meaning |
|---|---|
| **200 OK** | No exception thrown while processing the request |
| **404 Not Found** | Requested resource doesn't exist |
| **400 Bad Request** | Request data didn't match server expectations |
| **500 Error** | Exception thrown on the server side |

To customize the status/headers, return a **`ResponseEntity`** instead of the raw object.

- خلي بالك ال 200 يعني OK و ال 202 معناها ACCEPTED.

```java
@RestController
public class CountryController {

  @GetMapping("/france")
  public ResponseEntity<Country> france() {
    Country c = Country.of("France", 67);
    return ResponseEntity
             .status(HttpStatus.ACCEPTED)         // ← 202 Accepted
             .header("continent", "Europe")       // ← custom header
             .header("capital", "Paris")           // ← custom header
             .header("favorite_food", "cheese and wine")
             .body(c);                             // ← response body
  }
}
```

![](6.png)

*(Postman showing the response status changed to 202 Accepted, body still JSON)*

![](7.png)

*(Postman Headers tab showing the three custom headers: continent, capital, favorite_food)*

---

## 5. Managing Exceptions at the Endpoint Level

Exceptions are often used to signal business-logic situations (e.g., insufficient funds for a payment). You need a way to send the client a meaningful response when that happens.

- خلي بالك كلمة **Happy Flow** معناها لو الامور مشيت تمام.

![](8.png)

*(PaymentService throws the exception; PaymentController catches it and sends the appropriate HTTP response)*

### 5.1 Approach 1 — Catching the Exception in the Controller

```java
public class NotEnoughMoneyException extends RuntimeException { }

@Service
public class PaymentService {
  public PaymentDetails processPayment() {
    throw new NotEnoughMoneyException();
  }
}

public class PaymentDetails {
  private double amount;
  // Omitted getters and setters
}

public class ErrorDetails {
  private String message;
  // Omitted getters and setters
}
```

```java
@RestController
public class PaymentController {

  private final PaymentService paymentService;

  public PaymentController(PaymentService paymentService) {
    this.paymentService = paymentService;
  }

  @PostMapping("/payment")
  public ResponseEntity<?> makePayment() {
    try {
      PaymentDetails paymentDetails =
          paymentService.processPayment();
      return ResponseEntity
               .status(HttpStatus.ACCEPTED)
               .body(paymentDetails);
    } catch (NotEnoughMoneyException e) {
      ErrorDetails errorDetails = new ErrorDetails();
      errorDetails.setMessage("Not enough money to make the payment.");
      return ResponseEntity
               .badRequest()
               .body(errorDetails);
    }
  }
}
```

![](9.png)

*(Postman: calling /payment returns "400 Bad Request" with the error message in the response body)*

**Downside of this approach:**
- The same exception often needs handling across multiple endpoints → risk of **duplicated code**.
- Exception-handling logic is scattered across controllers instead of living in one place.

### 5.2 Approach 2 — REST Controller Advice ✅ (Preferred)

A **REST controller advice** is an aspect that intercepts exceptions thrown by controller actions and applies custom logic per exception type — in one central place.

![](10.png)

*(New design: controller only handles the happy flow; a separate ExceptionControllerAdvice handles the exception case)*

**Controller — simplified, only the happy flow:**

```java
@RestController
public class PaymentController {

  private final PaymentService paymentService;

  public PaymentController(PaymentService paymentService) {
    this.paymentService = paymentService;
  }

  @PostMapping("/payment")
  public ResponseEntity<PaymentDetails> makePayment() {
    PaymentDetails paymentDetails = paymentService.processPayment();
    return ResponseEntity
             .status(HttpStatus.ACCEPTED)
             .body(paymentDetails);
  }
}
```

**Controller advice — handles the exception:**

```java
@RestControllerAdvice                              // ← marks this as a REST controller advice
public class ExceptionControllerAdvice {

  @ExceptionHandler(NotEnoughMoneyException.class)  // ← maps this exception to the method below
  public ResponseEntity<ErrorDetails> exceptionNotEnoughMoneyHandler() {
    ErrorDetails errorDetails = new ErrorDetails();
    errorDetails.setMessage("Not enough money to make the payment.");
    return ResponseEntity
             .badRequest()
             .body(errorDetails);
  }
}
```

> **Note:** In production apps you sometimes need details from the actual exception instance. Just add a parameter of the exception's type to the handler method — Spring passes the exception reference automatically.

**Why prefer controller advice:**
- Centralizes exception-handling logic in one place.
- Avoids duplicating the same catch logic across multiple controllers.
- Keeps controller actions focused only on the happy flow.

- و خلي بالك هو بيكون كلاس واحد فيه Handling لأي Exception في ال Application كله ايا كانت طبقته اي (مشر شرط ال Controllers او ال API) و كمان فيه **@ControllerAdvice** و دي زي ال **@RestControllerAdvice** بالظبط بس في حالة ال No Separation.
- الـ @RestControllerAdvice هو شبكة الأمان الشاملة للسيرفر كله. أي كراش أو خطأ بزنس يحصل في أي مكان (Controller, Service, Repository, Security) وميتعملوش Catch يدوي، هو المسؤول إنه يلمّه ويصيغه في شكل JSON شيك ومحترم يخرج للعالم الخارجي.

---

## 6. Using the Request Body to Get Data From the Client

Chapter 8 covered request parameters and path variables — REST endpoints support those the same way. This section adds the **request body**, commonly used in REST for sending larger amounts of data.

> **Rule of thumb:** if the data you need to send is more than ~50–100 characters, use the request body instead of parameters or path variables.

Annotate a controller parameter with **`@RequestBody`**. Spring assumes the payload is JSON and decodes it into your parameter's type. If it can't be decoded, Spring returns **400 Bad Request** automatically.

```java
@RestController
public class PaymentController {

  private static Logger logger =
      Logger.getLogger(PaymentController.class.getName());

  @PostMapping("/payment")
  public ResponseEntity<PaymentDetails> makePayment(
      @RequestBody PaymentDetails paymentDetails) {   // ← decoded from JSON request body
    logger.info("Received payment " +
        paymentDetails.getAmount());
    return ResponseEntity
             .status(HttpStatus.ACCEPTED)
             .body(paymentDetails);
  }
}
```

![](11.png)

*(Postman: Body tab set to "raw" + JSON, request body `{"amount": 1000}`, response shows 202 Accepted with the same data echoed back)*

**cURL equivalent:**

```bash
curl -v -X POST http://127.0.0.1:8080/payment -d '{"amount": 1000}' -H "Content-Type: application/json"
```

### ⚠️ Can HTTP GET Use a Request Body?

A common point of confusion:

- Before **2014**, the HTTP spec didn't allow a request body on GET calls — no client or server implementation supported it.
- Since the spec update in 2014, **GET with a request body is allowed**.
- Old articles/book editions can still cause confusion on this point.
- Reference: [RFC 7231, section 4.3.1](https://tools.ietf.org/html/rfc7231#page-24)

---

## 7. Summary of All Approaches

| Task | Syntax / Tool | Notes |
|---|---|---|
| Mark a single action as REST | `@ResponseBody` | Repeats per method — avoid duplication |
| Mark a whole controller as REST | `@RestController` | `@Controller` + `@ResponseBody` combined |
| Test an endpoint (GUI) | Postman | Friendly interface, good for everyday testing |
| Test an endpoint (CLI) | cURL | Useful with no GUI (SSH, scripts) |
| Return raw data | Return the object/DTO directly | Spring serializes to JSON by default |
| Return a collection | Return `List<T>` | JSON array of objects |
| Customize status/headers | Return `ResponseEntity<T>` | `.status()`, `.header()`, `.body()` |
| Handle exceptions (local) | try/catch + `ResponseEntity` in the action | Simple but can duplicate across controllers |
| Handle exceptions (centralized) ✅ | `@RestControllerAdvice` + `@ExceptionHandler` | Preferred: one place, no duplication |
| Read data from the request body | `@RequestBody` | Decoded from JSON automatically; 400 on failure |

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| REST | A way for two apps to communicate over HTTP through exposed endpoints |
| REST endpoint | A controller action mapped to an HTTP method + path, same as Spring MVC |
| `@ResponseBody` | Tells the dispatcher servlet the method returns the response body directly, not a view name |
| `@RestController` | `@Controller` + `@ResponseBody` for every action in the class |
| DTO | An object used to model data transferred between two apps |
| JSON | Default format Spring uses to serialize response/request bodies |
| `ResponseEntity` | Lets you set the response body, status, and headers explicitly |
| Default statuses | 200 OK, 404 Not Found, 400 Bad Request, 500 Error |
| Exception handling (local) | try/catch in the controller's action — simple, but can duplicate logic |
| `@RestControllerAdvice` | A class that centrally intercepts exceptions thrown by any controller |
| `@ExceptionHandler` | Maps a specific exception type to a handler method inside the advice class |
| `@RequestBody` | Decodes the HTTP request body (JSON) into a method parameter |
| GET with a request body | Allowed since the 2014 HTTP spec update, despite older articles suggesting otherwise |
