# Chapter 11 — Consuming REST Endpoints
### Revision Notes

---

## 1. The Big Picture: Why Do We Need to Call REST Endpoints?

In Chapter 10 you learned to **implement** (expose) REST endpoints. Now the question flips: how does your app act as a **client** and call REST endpoints exposed by *other* apps?

In a real backend made of multiple services, components must "speak" to each other. So besides knowing how to expose an endpoint, you also need to know how to **call** one.

> ![](1.png)

> *(Backend components calling each other's REST endpoints — a frontend calls the backend, and backend services call other backend services)*

- المفروض انه هنتكلم عن طرق بيتكلم بيها السيرفرات مع بعض. طب ليه انا ك سيرفر مقدرش اكلم سيرفرات تانية زي ما اليوزر بيكلمني؟ الفكرة انه لما السيرفرات بتتلكم مع بعض بيتعمل تظبيط لكذا حاجة زي ال connection و ال Serialization و اضافة ال Headers و ال Body فكل ده انا مضطر اعمله في كل مرة ابعت Request و احتمالية خطئي كبيرة ده غير انه duplicate code فعشان كدا بنستخدم الطرق دي لانها مجهزة و شايلة عني العبئ ده و خلتني اركز في ال Business Logic بس و الطرق دي فيه منها اللي جاهز كليا زي OpenFeign و فيه اللي بحتاج اكتب جزء يدوي زي RestTemplate و WebClient.

- **ملحوظة**: ال OpenFeign و ال RestTemplate دول اسمهم Blocking يعني ال Thread بيخش لازم يخلص كل المطلوب في التاسك من أولها لأخرها فبالتالي لو فيه جزء من التاسك انك مستني قراية من I/O و ده بياخجد وقت فهتستني علي الفاضي و استهلاك ملوش لازمة للموارد في حين انه ممكن تروح تعمل تاسك تانية. ف ساعتها ال WebClient كان حل للحاجات دي و اللي اسمها Reactive Programming و اللي فيهاال Threads كلها بتتعامل مع ال Task كأنه صندوق مهام بحيث لو فيه تاسك فيروح Thread ينفذها و لو لاقي مفسه هيقعد مستني علي الفاضي فبيروح سايبها و يشوفله شغلانة و لما الرد يجي فأي Thread فاضي (مش شرط اللي كان موجود قبل كدا) يروح يكمل.
لتفاصيل اكتر عن ال Reactive Programming بص هنا مهم [Reactive_Programming.md](Reactive_Programming.md).

**Three ways to call REST endpoints in Spring, covered in this chapter:**

| Tool | Status | Recommended for |
|---|---|---|
| OpenFeign | ✅ Modern, part of Spring Cloud | New apps (non-reactive) — **recommended default** |
| RestTemplate | ⚠️ Maintenance mode since Spring 5, eventual deprecation | Legacy/existing apps only |
| WebClient | Reactive alternative | Reactive apps only |

> 💡 **Good lesson:** "Deprecated" or "legacy" doesn't mean *don't learn it*. Many production apps still use `RestTemplate` years after it was flagged for eventual deprecation, so it's still a must-know tool.

---

## 2. The Demo Scenario Used Throughout the Chapter

**The setup:**
- A **payment service** app (`sq-ch11-payments`) exposes a `POST /payment` endpoint.
- A **client app** (rewritten 3 times — once per tool) calls that endpoint to make a payment.

> ![](2.png)

> *(Two projects per example: one exposes the endpoint, the other consumes it via OpenFeign / RestTemplate / WebClient)*

> ![](3.png)

> *(Request/response shape: client sends `{"amount":1000}` with a `requestId` header → payment service returns `{"id":"...", "amount":1000.0}`)*

**The `Payment` model:**
```java
public class Payment {
  private String id;
  private double amount;
  // getters and setters omitted
}
```

**The payment service's endpoint (`PaymentsController`):**
```java
@RestController
public class PaymentsController {
  private static Logger logger =
      Logger.getLogger(PaymentsController.class.getName());

  @PostMapping("/payment")
  public ResponseEntity<Payment> createPayment(
      @RequestHeader String requestId,
      @RequestBody Payment payment
  ) {
    logger.info("Received request with ID " + requestId +
        " ;Payment Amount: " + payment.getAmount());
    payment.setId(UUID.randomUUID().toString());
    return ResponseEntity
        .status(HttpStatus.OK)
        .header("requestId", requestId)
        .body(payment);
  }
}
```

This runs on port **8080** (Spring Boot default) and is the target for all three approaches below.


- حط في الاعتبار انه ال 3 طرق لازم نعمل proxy لكل سيرفر هنتعامل معاه جوا السيرفر الوسيط و طبعا بعمل proxy عشان مبدأ ال Separation of concerns اللي spring واجع دماغنا به.
- خلي بالك تاني بيكون proxy file لكل سيرفر هتعامل معاه.
- طب سؤال هو انا بعمل حوار ال proxy و هندلة المواضيع دي في كل السيرفرات؟ لا يبويا انت بتعمل حوار ال proxy و الكلام الجامد ده في السيرفر اللي هيبعت يعني اللي هيعمل Request انما السيرفرات اللي مجرد هتستقبل بس دي زي ما هي مش بعمل فيها اي طريقة من ال 3 طرق بس لو هي هتعمل Request ليا يبقي هعمل لها.
- في ال controller لو ال endpoint دي بيني و بين اليوزر يبقي ال parameters بتاعت الميثود دي اللي هتجيلي من اليوزر و ال return type دي الداتا اللي هترجعله و لو ال endpoint بيني و بين سيرفر يبقي ال parameters دي اللي هبعتها للسيرفر التاني و بستقبل منه return type بحيث انا جوا ميثود ال controller بستخدم ال proxy بحيث بنادي ب ميثود بتاعته للتعامل مع ال endpoint دي بنفس الفكرة ال parameters ده اللي هبعته للسيرفر التاني و ال return type ده اللي هيتقبله.
- ال OpenFeign هو الوحيد اللي بكتب annotations بتاعت ال sttaus اللي زي اللي في ال controller و كذلك ال parameters (يعني هتكتب RestHeader@ و RestBody@ و هكذا)
- فيه حاجة اسمها DTO يعني Data Transfer Object و ده حاجة مهمة جدا جدا في التعامل بين السيرفرات و ال objects اللي بتتنقل بينهم ف اقرأ من هنا للتفصيل  [DTOs.md](DTOs.md)

---

## 3. Approach 1 — OpenFeign (Recommended)

### 3.1 The Idea

With OpenFeign, you **only write an interface**. You annotate its methods, and OpenFeign generates the implementation for you — no boilerplate HTTP code.

> ![](4.png)

> *(The client app now uses OpenFeign to call the /payment endpoint of the payment service)*

> ![](5.png)

> *(Class design: PaymentsController → uses → PaymentsProxy interface ← implements ← OpenFeign client implementation → calls → Payment service)*

### 3.2 Setup

**Dependency (`pom.xml`):**
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

### 3.3 Declaring the OpenFeign Client Interface

```java
@FeignClient(name = "payments",
             url = "${name.service.url}")
public interface PaymentsProxy {

  @PostMapping("/payment")
  Payment createPayment(
      @RequestHeader String requestId,
      @RequestBody Payment payment);
}
```

**Key points:**
- `@FeignClient` marks the interface as an OpenFeign client contract.
  - `name` — a unique identifier for the client within the app.
  - `url` — the base URI, read from `application.properties` via `${...}` (never hardcode URIs!).
- The **same annotations used for exposing endpoints** (Chapter 10) are reused here: `@GetMapping`/`@PostMapping`/etc., `@RequestHeader`, `@RequestBody`. Nothing new to learn.
- You never implement the method body — OpenFeign does it.

### 3.4 Enabling OpenFeign

```java
@Configuration
@EnableFeignClients(basePackages = "com.example.proxy")
public class ProjectConfig {
}
```

`@EnableFeignClients` tells Spring where to search for `@FeignClient`-annotated interfaces so it can generate and register their implementations as beans.

### 3.5 Using the Proxy in a Controller

```java
@RestController
public class PaymentsController {
  private final PaymentsProxy paymentsProxy;

  public PaymentsController(PaymentsProxy paymentsProxy) {
    this.paymentsProxy = paymentsProxy;
  }

  @PostMapping("/payment")
  public Payment createPayment(@RequestBody Payment payment) {
    String requestId = UUID.randomUUID().toString();
    return paymentsProxy.createPayment(requestId, payment);
  }
}
```

The `PaymentsProxy` bean is injected **just like any other Spring bean** — Spring provides the OpenFeign-generated implementation automatically.

### 3.6 Testing It

```bash
curl -X POST -H 'content-type:application/json' -d '{"amount":1000}' \
  http://localhost:9090/payment
```

**Response:**
```json
{"id":"1c518ead-2477-410f-82f3-54533b4058ff","amount":1000.0}
```

**Payment service log (proves the call arrived correctly):**
```
Received request with ID 1c518ead-2477-410f-82f3-54533b4058ff ;Payment Amount: 1000.0
```

- يعني باختصار كدا الخطوات كالتالي:
  - بتعمل interface و بيكون ده ال proxy بتاعك و بتعمل annotation فوق و هي @FeignClient و بتباصي ال name و دي اسم ال Bean (ملهاش لازمة ليك حاليا) و ال url و ده بتباصي فيه placeholder بحيث ده اسم بين {}$ و جوا ال application.properities بتحط مكان الاسم ده ال url بتاع السيرفر التاني.
  - بعدين بروح ال Configuration file و جواه بعمل Enable لل OpenFeign و اديله ال path لل proxy file.
  - جوا ال interface بجهز ال methods بتاعت كل ال endpoints اللي هتعامل بيها مع السيرفر التانيو احط النوع هل @PostMapping و لا @GetMapping زي ما بنعمل و بحط الميثود و ال parameters و ال return type و خلاص. و دي حلاوة و سهولة ال OpenFeign انه ال OpenFeign Client هو اللي بيعمل ال implementation لل interface بتاعك ف مش هتشيل هم.
  بعدها تروح لل Controller و ده ثابت في ال 3 طرق يدوب هتعمل inject لل proxy و تنادي به جوا الميثود بتاعتك زي اي controller عادي.
  
---

## 4. Approach 2 — RestTemplate

### 4.1 Why Learn a "Maintenance Mode" Tool?

`RestTemplate` has been in maintenance mode since Spring 5 and will eventually be deprecated — **not** because it's broken, but because newer needs emerged:
- Calling endpoints synchronously **and** asynchronously
- Less boilerplate / fewer exceptions to handle manually
- Built-in retries and fallback logic

Many existing projects still use it and work fine, so it remains a must-know.

> ⚠️ **Common confusion:** RestTemplate's own docs recommend `WebClient` as its replacement — but that's only valid advice for **reactive** apps (see Section 5).

### 4.2 The 3-Step Recipe

> ![](6.png)

> *(Step 1: build HttpHeaders → Step 2: wrap into HttpEntity → Step 3: call exchange() to send the request)*

1. **Define HTTP headers** using an `HttpHeaders` instance.
2. **Create an `HttpEntity`** representing the full request (headers + body).
3. **Send the call** with `exchange()` and read the response.

### 4.3 The Proxy Implementation

```java
@Component
public class PaymentsProxy {

  private final RestTemplate rest;

  @Value("${name.service.url}")
  private String paymentsServiceUrl;

  public PaymentsProxy(RestTemplate rest) {
    this.rest = rest;
  }

  public Payment createPayment(Payment payment) {
    String uri = paymentsServiceUrl + "/payment";

    HttpHeaders headers = new HttpHeaders();
    headers.add("requestId", UUID.randomUUID().toString());

    HttpEntity<Payment> httpEntity = new HttpEntity<>(payment, headers);

    ResponseEntity<Payment> response = rest.exchange(
        uri,
        HttpMethod.POST,
        httpEntity,
        Payment.class);

    return response.getBody();
  }
}
```

**Notes:**
- `RestTemplate` is injected via constructor DI, same as any other bean.
- `exchange()` parameters: URI → HTTP method → `HttpEntity` (request data) → expected response type.

### 4.4 The Controller

```java
@RestController
public class PaymentsController {
  private final PaymentsProxy paymentsProxy;

  public PaymentsController(PaymentsProxy paymentsProxy) {
    this.paymentsProxy = paymentsProxy;
  }

  @PostMapping("/payment")
  public Payment createPayment(@RequestBody Payment payment) {
    return paymentsProxy.createPayment(payment);
  }
}
```

### 4.5 Testing It

```bash
curl -X POST -H 'content-type:application/json' -d '{"amount":1000}' \
  http://localhost:9090/payment
```

**Response:**
```json
{
  "id":"21149959-d93d-41a4-a0a3-426c6fd8f9e9",
  "amount":1000.0
}
```

- يعني باختصار دي الخطوات:
  - بنعمل ال proxy بس في شكل class و بديله @Component او اعمل له inject بطريقة ال Bean@ في ملف ال configuration و بعدين جوا الكلاس بعمل inject لل RestTemplate Bean و بجهز ال url عن طريق بعمل متغير String و فوقه @Value(${}) و ده من ملف application.properities زي منتا عارف و بعدين نيجي للميثود بتاعت ال endpoint.
  - بعدها جوا الميثود بجهز ال Header عن طريق اكريت object منه و اضيف ال header ليه و بعدين بجهز ال httpEntity و دي اللي ببعت فيها ال body و ال headre object بعدين بكريت ResponseEntity من نوع ال body return type و بنادي ال exchange() باستخدام bean ال rest و اللي بباصيلها 4 حاجات: ال uri (و ده عبارة عن ال url و معاه ال path و اللي هي ال endpoint يعني زي payment/) و نوع ال status و ال httpEntity و نوع ال body عن طريق bodyName.class.

---

## 5. Approach 3 — WebClient (Reactive)

### 5.1 When to Use It

> 📌 **Rule of thumb:** If your app is **not reactive**, use OpenFeign. If your app **is reactive**, use `WebClient`. Choosing `WebClient` only makes sense if you're committing to the reactive approach as a whole.

### 5.2 Why Reactive? The Blocking-Thread Problem

**Motivating scenario:** a banking app calculates a user's total debt by:
1. Receiving a user ID.
2. Calling a service to check external credit existence.
3. Calling a service to get internal debt.
4. Calling an external service for external debt (if applicable).
5. Summing and returning the total.

> ![](7.png)

> *(The app calls 3 other services in sequence — user details, credit account system, external debt system — to compute total debt)*

**In a traditional (non-reactive) app:** one thread executes every step **in order**, and is **blocked** (idle) each time it waits for an I/O call (a network request) to finish.

> ![](8.png)

> *(Timeline of one thread: repeatedly blocked at steps 2, 3, 4 waiting on I/O, before finally summing results at step 5)*

**Two problems with this:**
1. **Wasted resources** — a blocked thread just sits idle occupying memory instead of doing other useful work; with many concurrent requests, many threads can be idle at once.
2. **Missed parallelism** — some steps (e.g., step 2 and step 3) don't depend on each other but are still executed sequentially.

### 5.3 The Reactive Mental Model

Reactive programming reframes work as **independent tasks with declared dependencies**, not one atomic thread-bound flow. Any available thread can pick up any unblocked task.

> ![](9.png)

> *(Analogy: a team of developers (threads) picking up tasks from a shared backlog across multiple requests; nobody sits idle waiting)*

**Core reactive building blocks:**
- **Producer** — a task exposes a producer so others can depend on ("subscribe to") its result.
- **Subscriber** — a task attaches to another task's producer to consume its result once ready.

> ![](10.png)

> *(Task A "calculates total debt" subscribes to Task B "external debt" and Task C "internal debt"; Task B subscribes to Task D "user details". Tasks C and D can now run in parallel.)*

With this model, independent tasks (like the old steps 2 and 3) can run **simultaneously**, and threads are freed up instead of blocking — you can serve more requests with fewer threads.

### 5.4 Setup

Because `WebClient` requires a reactive stack, use the **WebFlux** dependency instead of the standard web starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

### 5.5 Registering the WebClient Bean

```java
@Configuration
public class ProjectConfig {

  @Bean
  public WebClient webClient() {
    return WebClient
        .builder()
        .build();
  }
}
```

### 5.6 The Proxy Implementation

```java
@Component
public class PaymentsProxy {

  private final WebClient webClient;

  @Value("${name.service.url}")
  private String url;

  public PaymentsProxy(WebClient webClient) {
    this.webClient = webClient;
  }

  public Mono<Payment> createPayment(
      String requestId,
      Payment payment) {
    return webClient.post()
        .uri(url + "/payment")
        .header("requestId", requestId)
        .body(Mono.just(payment), Payment.class)
        .retrieve()
        .bodyToMono(Payment.class);
  }
}
```

**Key points:**
- `Mono<T>` is a **producer** — a wrapper representing a value that will become available asynchronously.
- The request **body** is itself wrapped in a `Mono` (`Mono.just(payment)`), so it becomes an independent task the call subscribes to.
- The method **returns** a `Mono<Payment>` rather than a `Payment` directly — this lets the caller (the controller, and ultimately Spring/WebFlux) subscribe to the result instead of blocking for it.

> ![](11.png)

> *(Chain of subscriptions: HTTP request subscribes to the Mono returned by the controller → which subscribes to the Mono produced by WebClient's call → which itself subscribed to the Mono providing the request body)*

### 5.7 The Controller

```java
@RestController
public class PaymentsController {
  private final PaymentsProxy paymentsProxy;

  public PaymentsController(PaymentsProxy paymentsProxy) {
    this.paymentsProxy = paymentsProxy;
  }

  @PostMapping("/payment")
  public Mono<Payment> createPayment(@RequestBody Payment payment) {
    String requestId = UUID.randomUUID().toString();
    return paymentsProxy.createPayment(requestId, payment);
  }
}
```

Notice the controller method also returns `Mono<Payment>` — reactive flows compose end-to-end, from controller through proxy through the HTTP client.

### 5.8 Testing It

```bash
curl -X POST -H 'content-type:application/json' -d '{"amount":1000}' \
  http://localhost:9090/payment
```

**Response:**
```json
{
  "id":"e1e63bc1-ce9c-448e-b7b6-268940ea0fcc",
  "amount":1000.0
}
```

---

## 6. Choosing the Right Tool

**Decision logic:**

```
1. Is your app reactive?
      → YES: use WebClient.
      → NO: continue...

2. Are you starting a new (non-reactive) implementation?
      → YES: use OpenFeign (recommended default).
      → NO (existing app already using RestTemplate): 
        keep RestTemplate if it works fine; 
        no need to force a migration.
```

**⚠️ Common trap:** Spring's own `RestTemplate` docs point to `WebClient` as "the" replacement. That's only correct advice if you're also going reactive — otherwise, prefer OpenFeign.

---

## 7. Summary of All Approaches

| Approach | Style | Returns | When to use |
|---|---|---|---|
| OpenFeign | Declare an interface; annotate; no implementation code | Plain object (`Payment`) | **New, non-reactive apps — recommended** |
| RestTemplate | Manually build `HttpHeaders` + `HttpEntity`, call `exchange()` | Plain object (`Payment`) | Existing/legacy apps; maintenance mode, avoid in new code |
| WebClient | Fluent reactive chain (`.post().uri().header().body().retrieve().bodyToMono()`) | `Mono<Payment>` (producer) | **Reactive apps only** |

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| REST client | Code that calls a REST endpoint exposed by another app |
| OpenFeign | Spring Cloud tool; define an interface + annotations, it generates the implementation |
| `@FeignClient` | Marks an interface as an OpenFeign client contract; sets name + base URL |
| `@EnableFeignClients` | Enables OpenFeign and tells it where to scan for client interfaces |
| RestTemplate | Traditional, synchronous, blocking HTTP client; maintenance mode since Spring 5 |
| `HttpHeaders` / `HttpEntity` | Building blocks for a RestTemplate request: headers, then full request data |
| `exchange()` | RestTemplate method that sends the HTTP request and returns the response |
| WebClient | Reactive HTTP client; built on producers/subscribers instead of blocking calls |
| Reactive programming | Tasks are independent units with declared dependencies; threads never sit idle waiting on I/O |
| `Mono` | A producer representing a single asynchronous value; others subscribe to consume its result |
| Producer / Subscriber | A task exposes a producer; another task's subscriber attaches to it to consume the result |
| Blocking thread problem | In non-reactive apps, one thread executes all steps in order and idles during every I/O wait |
