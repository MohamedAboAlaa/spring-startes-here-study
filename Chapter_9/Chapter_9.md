# Chapter 9 — Using the Spring Web Scopes
### Revision Notes

---

## 1. The Big Picture: What Are Web Scopes?

In earlier chapters, you learned about the two "universal" bean scopes:
- **Singleton** — one shared instance per bean name (the default).
- **Prototype** — a new instance every time the bean is requested.

In **web apps**, Spring adds **three more scopes**, relevant only when there's an HTTP request/response cycle to anchor the bean's lifetime to. We call these the **web scopes**:

- **Request scope** — Spring creates a new instance for **every HTTP request**. The instance lives only as long as that request.
- **Session scope** — Spring creates **one instance per HTTP session**. Multiple requests from the same client share it.
- **Application scope** — There's **only one instance for the whole app**. Every request from every client shares it.

**The scenario used throughout this chapter:** building a login feature for a web app.
- Step 1 — Implement the login logic → use a **request-scoped** bean (don't keep credentials around longer than needed).
- Step 2 — Keep the logged-in user's details → use a **session-scoped** bean.
- Step 3 — Count all login requests, across all users → use an **application-scoped** bean.

![](1.png)

*(Figure 9.1 — The three implementation steps: request scope for login logic, session scope for logged-in user details, application scope for the login counter)*

---

## 2. Approach 1 — Request Scope

### 2.1 What Is a Request-Scoped Bean?

A **request-scoped bean** is an object Spring creates **fresh for every HTTP request**. The app can only use that instance for the request that created it — any other request (same client or different) gets its own new instance.

![](2.png)

*(Figure 9.2 — For every HTTP request, Spring provides a new instance of the request-scoped bean; different requests get different object hashes)*

### Key aspects of request-scoped beans

| Fact | Consequence | To consider | To avoid |
|---|---|---|---|
| Spring creates a new instance for every HTTP request from any client. | Spring creates many instances in the app's memory during execution. | Not usually a problem — instances are short-lived and garbage-collected once the request ends. | Don't implement time-consuming logic (e.g., DB calls, network calls) in the constructor or a `@PostConstruct` method. |
| Only one request can use an instance of a request-scoped bean. | Not prone to multithreading issues — only one thread ever touches the instance. | You can freely use the instance's attributes to store per-request data. | Don't add synchronization for these attributes — it's redundant and only hurts performance. |

> **Note:** A hand-rolled login example is great for learning, but in a real production app you should use **Spring Security** rather than writing your own authentication/authorization logic — it avoids accidentally introducing vulnerabilities.

### 2.2 Building the Login Page (View + Controller)

**Dependencies needed (`pom.xml`):**
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

**Goal:** a login form asking for username/password. Correct credentials (`natalie` / `password`) → "You are now logged in." Incorrect → "Login failed!"

![](3.png)

*(Figure 9.3 — Controller finds out if credentials are valid and sends a message to the view)*

**`login.html`** (in `resources/templates`):
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="UTF-8">
  <title>Login</title>
</head>
<body>
  <form action="/" method="post">
    Username: <input type="text" name="username" /><br />
    Password: <input type="password" name="password" /><br />
    <button type="submit">Log in</button>
  </form>

  <p th:text="${message}"></p>
</body>
</html>
```

**`LoginController` — GET action (returns the view):**
```java
@Controller
public class LoginController {

  @GetMapping("/")
  public String loginGet() {
    return "login.html";
  }
}
```

![](4.png)

*(Figure 9.4 — Login form: valid credentials show "You are now logged in"; invalid credentials show "Login failed!")*

**`LoginController` — POST action (handles the form submit, logic not yet wired):**
```java
@Controller
public class LoginController {

  @GetMapping("/")
  public String loginGet() {
    return "login.html";
  }

  @PostMapping("/")
  public String loginPost(
      @RequestParam String username,
      @RequestParam String password,
      Model model
  ) {
    boolean loggedIn = false;   // ← placeholder; real logic comes next

    if (loggedIn) {
      model.addAttribute("message", "You are now logged in.");
    } else {
      model.addAttribute("message", "Login failed!");
    }

    return "login.html";
  }
}
```

![](5.png)

*(Figure 9.5 — The dispatcher servlet calls the controller's action on submit; the controller sends a message to the view, which displays it under the form)*

### 2.3 Wiring in the Request-Scoped Bean

`LoginController` itself stays a **singleton** — it never stores request-specific details in its own fields, so it doesn't need to be request-scoped.

The credentials, however, are a different story:
1. They're **sensitive** — don't keep them in memory longer than the login request needs.
2. **Multiple users** might log in **simultaneously** — each needs an isolated instance.

→ This is exactly what a **request-scoped bean** is for. Introduce `LoginProcessor`.

![](6.png)

*(Figure 9.6 — `LoginProcessor` is request-scoped; Spring creates a new instance per HTTP request; the controller calls it to validate credentials)*

**`LoginProcessor`** — annotate with `@RequestScope` (and a stereotype like `@Component` so Spring manages it as a bean):
```java
@Component
@RequestScope
public class LoginProcessor {

  private String username;
  private String password;

  public boolean login() {
    String username = this.getUsername();
    String password = this.getPassword();

    if ("natalie".equals(username) && "password".equals(password)) {
      return true;
    } else {
      return false;
    }
  }

  // omitted getters and setters
}
```

Run the app at `localhost:8080`:

![](7.png)

*(Figure 9.7 — Empty login form; valid credentials → "You are now logged in."; invalid credentials → "Login failed!")*

---

## 3. Approach 2 — Session Scope

### 3.1 What Is a Session-Scoped Bean?

A **session-scoped bean** is an object Spring creates **once per HTTP session** and links to that client's session. The same instance is reused across all of that client's requests for as long as the session stays active. This lets you carry state (e.g., "is this user logged in?") across multiple requests.

![](8.png)

*(Figure 9.8 — Richard's session-scoped bean instance is reused across his requests; Daniella gets her own separate instance for her session)*

![](9.png)

*(Figure 9.9 — Side-by-side comparison: request scope creates a new instance per request; session scope creates one instance per session, shared across that client's requests)*

**Typical uses:** keeping login state as a user browses; an online shopping cart that remembers items added across pages.

### Key aspects of session-scoped beans

| Fact | Consequence | To consider | To avoid |
|---|---|---|---|
| The instance is kept for the entire HTTP session. | Longer lifetime, less frequent garbage collection than request-scoped beans. | The app can hold onto data for longer periods. | Don't store too much data — can hurt performance. **Never** store sensitive details (passwords, private keys, secrets) in session-bean attributes. |
| Multiple requests from the same client can share the instance. | Concurrent requests changing shared data can cause race conditions. | Use synchronization only if truly necessary. | Avoid synchronization as a first resort — try to avoid the scenario instead. |
| Session-scoped beans share data server-side across requests. | Requests become dependent on each other and on that specific server instance. | Consider storing shared data in a database instead, to keep requests independent (stateless). | Making the app unnecessarily *stateful* when it doesn't need to be. |

### 3.2 Keeping the Logged-In User's Details

**Steps to implement (see Figure 9.10):**
1. Create a session-scoped bean to keep the logged-in user's details.
2. Create a page only a logged-in user can access.
3. Make sure that page can't be accessed without logging in first.
4. Redirect the user from login to the main page after successful authentication.

![](10.png)

*(Figure 9.10 — Four-step plan: session bean for logged-in user → main page → guard the main page → redirect after login)*

**`LoggedUserManagementService`** — session-scoped bean:
```java
@Service
@SessionScope
public class LoggedUserManagementService {

  private String username;
  // Omitted getters and setters
}
```

**Auto-wire it into `LoginProcessor`** (which stays **request-scoped** — it only needs the username/password for the duration of the request):
```java
@Component
@RequestScope
public class LoginProcessor {

  private final LoggedUserManagementService loggedUserManagementService;

  private String username;
  private String password;

  public LoginProcessor(
      LoggedUserManagementService loggedUserManagementService) {
    this.loggedUserManagementService = loggedUserManagementService;
  }

  public boolean login() {
    String username = this.getUsername();
    String password = this.getPassword();
    boolean loginResult = false;

    if ("natalie".equals(username) && "password".equals(password)) {
      loginResult = true;
      loggedUserManagementService.setUsername(username);
    }

    return loginResult;
  }

  // Omitted getters and setters
}
```

Because `LoggedUserManagementService` is session-scoped, the username set here stays available for **every request in that HTTP session** — Spring automatically routes each request to the correct session, even with multiple users logged in concurrently.

![](11.png)

*(Figure 9.11 — Login flow: valid credentials → store username in session bean → redirect to main page; invalid → redirect back to login with failure message)*

### 3.3 Guarding the Main Page

`MainController`, mapped to `/main`, checks whether `LoggedUserManagementService` already holds a username. If not, redirect to `/`.

![](12.png)

*(Figure 9.12 — "Is the username already in the session-scoped bean?" is equivalent to "did the user already log in?"; No → redirect to login; Yes → show main page)*

```java
@Controller
public class MainController {

  private final LoggedUserManagementService loggedUserManagementService;

  public MainController(
      LoggedUserManagementService loggedUserManagementService) {
    this.loggedUserManagementService = loggedUserManagementService;
  }

  @GetMapping("/main")
  public String home() {
    String username =
        loggedUserManagementService.getUsername();

    if (username == null) {
      return "redirect:/";
    }

    return "main.html";
  }
}
```

**`main.html`:**
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="UTF-8">
  <title>Welcome</title>
</head>
<body>
  <h1>Welcome</h1>
</body>
</html>
```

### 3.4 Adding a Logout Link + Displaying the Username

To log out: just set the session bean's `username` back to `null`.

**`main.html`** with logout link and username display:
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="UTF-8">
  <title>Login</title>
</head>
<body>
  <h1>Welcome, <span th:text="${username}"></span></h1>
  <a href="/main?logout">Log out</a>
</body>
</html>
```

**`MainController`** — handling the `logout` request parameter:
```java
@Controller
public class MainController {
  // Omitted code

  @GetMapping("/main")
  public String home(
      @RequestParam(required = false) String logout,
      Model model
  ) {
    if (logout != null) {
      loggedUserManagementService.setUsername(null);
    }

    String username = loggedUserManagementService.getUsername();

    if (username == null) {
      return "redirect:/";
    }

    model.addAttribute("username", username);
    return "main.html";
  }
}
```

**`LoginController`** — redirect to `/main` on success:
```java
@Controller
public class LoginController {
  // Omitted code

  @PostMapping("/")
  public String loginPost(
      @RequestParam String username,
      @RequestParam String password,
      Model model
  ) {
    loginProcessor.setUsername(username);
    loginProcessor.setPassword(password);
    boolean loggedIn = loginProcessor.login();

    if (loggedIn) {
      return "redirect:/main";
    }

    model.addAttribute("message", "Login failed!");
    return "login.html";
  }
}
```

![](13.png)

*(Figure 9.13 — Full flow: login → redirected to main page ("Welcome, natalie") → click Log out → redirected back to the login form)*



### **Why redirect?**

If we remove `redirect:/main` and replace it with `return "main.html";`, the code will run and display the page, but the problem will be in the user experience (UX), RAM, and behind the scenes.

Let's look at the two scenarios to understand the fundamental difference:

#### **❌ Scenario 1: If we write `return "main.html";` (without redirection)**

What happens here is called Internal Forwarding (internal forwarding within the server only), and the browser is unaware of it:

- You entered your username and password and pressed the login button (a POST request to the / directory).
- The server checked and found the data to be correct, and returned the main.html file.
- The browser received the HTML file and displayed it, but look up at the address bar (URL) in the browser! You'll find it still says: http://localhost:8080/ (the main directory, not the /main directory).

**The resulting disaster**: 
- The Double Submit Problem: If the user enters the homepage and tries to refresh (F5), the browser will display a terrifying message: "Do you want to resubmit the data?" If they press Yes, the browser will send another POST request with the username and password to the server! (Imagine if this was a Visa payment page; it would charge twice!)
- Bookmark Confusion: If a user wants to save this page to their Favorites for later, the browser will save the / (login page) link, not the /main page.


#### **Second Scenario: When we write `redirect:/main`;**

Here, we're applying a global web architecture pattern called the PRG Pattern (POST - Redirect - Get):

- POST: The user sends a POST request with the data to the / path.
- REDIRECT: The server verifies the data is correct and sends the browser a quick response with a code (HTTP 302 Redirect) saying, "I closed this request successfully. Now open this new path: /main."
- GET: The browser automatically changes the address bar to http://localhost:8080/main and sends a completely new GET request to the new path.

**Architectural Advantages of Redirects:**
- Security with Refresh: If the user refreshes (F5) while on the page, they will refresh the GET request for /main. This allows the page to perform a normal session check and open smoothly, without resending passwords or causing any issues.
- URL Cleanliness: The address bar at the top is always consistent with the content displayed to the user.

**So:**
- The return "view.html" ⬅️ tells the server: "Get this file and show it to this user while they're standing still." (Used with a regular GET request or if the login fails and you want it to remain on the login page).
- The return "redirect:/route" ⬅️ tells the browser: "We've canceled this request. Now go to this new address and start a new page with a fresh GET request." (Used compulsorily after any successful POST operation to protect data).

---

## 4. Approach 3 — Application Scope

### 4.1 What Is an Application-Scoped Bean?

An **application-scoped bean** has exactly **one instance for the whole application** — shared by **every** HTTP request from **every** client.

![](14.png)

*(Figure 9.14 — All requests from Richard and Daniella share the same `LoginCountService` instance in the Spring context)*

### ⚠️ Important: Application Scope vs. Singleton

Application scope is **very close to singleton**. The differences:
- You can't have more than one instance of the type in the context (same as singleton, really).
- The web scopes always use the **HTTP request** as their reference point for lifecycle discussion, even though application scope behaves like a singleton in practice.

The same **concurrency concerns** from Chapter 5 (singleton beans) apply here: prefer **immutable attributes**. But — if your attributes are immutable, you could just use a **plain singleton** instead.

> **Recommendation:** Generally **avoid application-scoped beans** in production. Any write operation typically needs synchronization, creating bottlenecks and hurting performance. These beans also live in memory for as long as the app runs, so they're never garbage-collected. A **persistence layer (database)** is usually the better choice (see Chapter 11).

### 4.2 Counting Login Attempts

**`LoginCountService`** — application-scoped bean:
```java
@Service
@ApplicationScope
public class LoginCountService {

  private int count;

  public void increment() {
    count++;
  }

  public int getCount() {
    return count;
  }
}
```

**Auto-wire into `LoginProcessor`, increment on every login attempt:**
```java
@Component
@RequestScope
public class LoginProcessor {

  private final LoggedUserManagementService loggedUserManagementService;
  private final LoginCountService loginCountService;

  private String username;
  private String password;

  public LoginProcessor(
      LoggedUserManagementService loggedUserManagementService,
      LoginCountService loginCountService) {
    this.loggedUserManagementService = loggedUserManagementService;
    this.loginCountService = loginCountService;
  }

  public boolean login() {
    loginCountService.increment();

    String username = this.getUsername();
    String password = this.getPassword();
    boolean loginResult = false;

    if ("natalie".equals(username) && "password".equals(password)) {
      loginResult = true;
      loggedUserManagementService.setUsername(username);
    }

    return loginResult;
  }

  // Omitted code
}
```

**Send the count to the view (`MainController`):**
```java
@Controller
public class MainController {
  // Omitted code

  @GetMapping("/main")
  public String home(
      @RequestParam(required = false) String logout,
      Model model
  ) {
    if (logout != null) {
      loggedUserManagementService.setUsername(null);
    }

    String username = loggedUserManagementService.getUsername();
    int count = loginCountService.getCount();

    if (username == null) {
      return "redirect:/";
    }

    model.addAttribute("username", username);
    model.addAttribute("loginCount", count);
    return "main.html";
  }
}
```

**Display it in `main.html`:**
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="UTF-8">
  <title>Login</title>
</head>
<body>
  <h1>Welcome, <span th:text="${username}"></span>!</h1>
  <h2>
    Your login number is
    <span th:text="${loginCount}"></span>
  </h2>
  <a href="/main?logout">Log out</a>
</body>
</html>
```

![](15.png)

*(Figure 9.15 — Main page showing "Welcome, natalie!" and "Your login number is 5")*

---

## 5. Summary of All Web Scopes

| Scope | Instance created... | Shared by... | Typical use |
|---|---|---|---|
| Request scope | Once per HTTP request | Only the request that created it | Short-lived, sensitive per-request data (e.g., login credentials) |
| Session scope | Once per HTTP session | All requests from the same client during that session | Logged-in user state, shopping cart |
| Application scope | Once for the whole app | Every request from every client | Global counters (generally **avoid** in production) |

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Web scopes | Bean scopes (request, session, application) that only make sense in web apps, anchored to the HTTP request/session/app lifecycle |
| Request scope | Spring creates a new bean instance for every HTTP request; instance is used only by that request |
| Session scope | Spring creates one bean instance per HTTP session; shared across that client's requests |
| Application scope | One bean instance for the whole app; shared by every client's requests — close to a singleton |
| `@RequestScope` | Annotation that marks a bean as request-scoped |
| `@SessionScope` | Annotation that marks a bean as session-scoped |
| `@ApplicationScope` | Annotation that marks a bean as application-scoped |
| Request-scoped bean risk | Avoid slow logic in constructor/`@PostConstruct` — instances are created very often |
| Session-scoped bean risk | Concurrent requests from the same client can race on shared data; never store secrets in session attributes |
| Application-scoped bean risk | Write operations need synchronization → bottlenecks; prefer a database over app-scope state |
| Stateful app | An app where requests depend on server-held state (via session/application scope) — best avoided when possible |
| `redirect:` prefix | Returned from a controller action to redirect the client to another path instead of rendering a view |
