# Chapter 7 — Understanding Spring Boot and Spring MVC
### Revision Notes

---

## 1. The Big Picture: What Is a Web App?

Up to chapter 6, everything we built lived inside the Spring context — beans talking to beans. Now we take those same Spring skills and use them to build something a user can actually open in a browser: a **web app**.

**A web app has two parts:**
- **The client side (frontend)** — what the user directly interacts with. A web browser sends requests to a server, receives responses, and lets the user interact with the app.
- **The server side (backend)** — receives requests from the client, processes/stores data, and sends back a response.

![](2.png)

Keep in mind: a backend doesn't just talk to one client. It serves **multiple clients concurrently** — different users, on different devices, making requests at the same time. This matters because operations on the backend can run concurrently, and shared resources can suffer from race conditions.

![](3.png)

---

## 2. Two Fashions of Building a Web App with Spring

There are two main designs for implementing a web app:

1. **No frontend-backend separation** — the backend sends back the *fully prepared view* (HTML/CSS/JS). The browser just displays exactly what it receives. Covered in this chapter, and in more depth in chapters 8–9.
2. **Frontend-backend separation** — the backend only sends *raw data* (usually JSON/XML). A separate frontend app processes that data and decides what to display. Covered in chapter 9.

![](4.png)

![](5.png)

**Comparing the two:**

| Approach | What backend sends | Best for |
|---|---|---|
| No separation | Ready-to-display HTML/CSS/JS | Small apps |
| Frontend-backend separation | Raw data (JSON/XML) | Larger apps — independent teams, independent deployments |

---

## 3. The Servlet Container: Translating HTTP for Java

### 3.1 Why Do We Need It?

Browsers and servers communicate using **HTTP** (HyperText Transfer Protocol) — a request/response protocol. But a Java app doesn't natively understand HTTP messages. Something needs to translate HTTP into something a Java app can work with.

That "something" is a **servlet container** (a.k.a. web server) — e.g., **Tomcat**, the one used throughout this book. Alternatives include Jetty, JBoss, and Payara.

![](6.png)

### 3.2 What Is a Servlet?

A **servlet** is a Java object that directly interacts with the servlet container. When the container receives an HTTP request, it calls a servlet's method, passing the request (and a response object to fill in) as parameters.

**Historically:** for every new page/path (e.g. `/home/profile/edit`), a developer had to create a new servlet instance and register it in the container at that path.

![](7.png)

Because the container manages a set of servlet instances (its own "context" of them — similar to how Spring manages beans), we call it a **servlet container**.

**In a Spring app:** you don't write servlets yourself. Spring registers one servlet into the container that becomes the single entry point for all requests.

![](8.png)

---

## 4. The Magic of Spring Boot

Configuring a servlet container, creating a servlet, and wiring it up by hand used to be a real headache. **Spring Boot** removes almost all of that.

**Spring Boot's most important features:**
- **Simplified project creation** — a project initialization service gives you a ready-to-go skeleton app.
- **Dependency starters** — groups of compatible dependencies for a specific capability (e.g., "web"), so you don't hunt down individual libraries and versions.
- **Autoconfiguration based on dependencies** — Spring Boot looks at what you added and configures sensible defaults, following **convention-over-configuration**.

### 4.1 Using a Project Initialization Service

Some IDEs (IntelliJ Ultimate, STS) integrate directly with a project initializer ("Spring Initializr") when creating a new project.

![](9.png)

If your IDE doesn't integrate directly, use **[start.spring.io](http://start.spring.io)** in a browser instead.

**Steps to generate a project:**
1. Access start.spring.io.
2. Select project properties (language, version, build tool, etc.).
3. Select the dependencies you need.
4. Click **Generate** to download the archived project.
5. Unarchive and open it in your IDE.

![](10.png)

![](11.png)

For a basic web app, you only need one dependency: **Spring Web**.

![](12.png)

### 4.2 What Spring Initializr Configures for You

![](13.png)

**1. The main class**

```java
@SpringBootApplication
public class Main {
  public static void main(String[] args) {
    SpringApplication.run(Main.class, args);
  }
}
```

`@SpringBootApplication` marks the entry point of a Spring Boot app.

**2. The Spring Boot POM parent** (in `pom.xml`)

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>2.3.4.RELEASE</version>
  <relativePath/>
</parent>
```

This parent supplies compatible versions for your dependencies — that's why you usually don't specify a version yourself.

**3. The Spring Boot Maven plugin**

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin>
  </plugins>
</build>
```

**4. The dependency**

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

**5. The properties file** — `application.properties` (empty by default), found in `resources/`.

---

### 4.3 Dependency Starters

A **dependency starter** is a group of dependencies bundled together for one capability. Instead of requesting individual dependencies, you request a *capability* (e.g., "web," "security," "database"), and Spring Boot pulls in the right compatible set for you.

**Naming convention:** starter names begin with `spring-boot-starter-` followed by the capability name.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

![](14.png)

Adding just `spring-boot-starter-web` silently pulls in Tomcat, Spring context, Spring AOP, and more — all with compatible versions — visible in your project's "External Libraries."

---

### 4.4 Autoconfiguration by Convention

Spring Boot applies **convention-over-configuration**: based on the dependencies you added, it configures sensible defaults so you only need to change what doesn't fit your needs.

**Example:** add the web starter, and Spring Boot assumes you want a servlet container — so it configures and boots **Tomcat on port 8080** by default, with zero configuration written by you.

```
Tomcat started on port(s): 8080 (http) with context path ''
Started Main in 1.684 seconds (JVM running for 2.306)
```

---

## 5. Implementing a Web App with Spring MVC

Having a Spring Boot project only gets you a running Tomcat — it doesn't make your app serve any actual page yet. To add a web page, you follow **two steps**:

1. Write an HTML document with the content to display.
2. Write a **controller** with an action for that page.

![](15.png)

### 5.1 Step 1 — The HTML Page

Place the file in `resources/static/` — the default location Spring Boot looks for pages to render.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Home Page</title>
</head>
<body>
  <h1>Welcome!</h1>
</body>
</html>
```

### 5.2 Step 2 — The Controller

A **controller** links an HTTP request to the page (or logic) returned in response. Mark a class with `@Controller` — a stereotype annotation (like `@Component`, `@Service`), so Spring also adds it as a bean to the context.

Use `@RequestMapping("/path")` on a method (an **action**) to associate it with a specific request path. The method returns, as a `String`, the name of the view (HTML document) to render.

```java
@Controller
public class MainController {

  @RequestMapping("/home")
  public String home() {
    return "home.html";
  }
}
```

### 5.3 Testing It

Start the app — Tomcat boots on port 8080:

```
Tomcat started on port(s): 8080 (http) with context path ''
```

Open a browser and visit `http://localhost:8080/home`. Forgetting the `/home` path (or mistyping it) gives an HTTP **404 Not Found**.

![](16.png)

![](17.png)

---

## 6. The Spring MVC Architecture — What Happens Behind the Scenes

Spring MVC is the set of components that collaborate to handle an HTTP request. Here's the flow:

1. **The client** makes an HTTP request.
2. **Tomcat** receives the request and forwards it to a servlet Spring Boot configured, called the **dispatcher servlet**.
3. The **dispatcher servlet** is the entry point ("front controller") of the Spring app — Tomcat calls it for *every* request.
4. The dispatcher servlet asks the **handler mapping** to find which controller action matches the request (by path, and — as we'll see in chapter 8 — by HTTP method too).
5. The dispatcher servlet **calls that controller action**. If no matching action is found, the app responds with **404 Not Found**. Otherwise, the controller returns the view name (e.g., `"home.html"`) — this HTML page is also called **the view**.
6. The dispatcher servlet asks the **view resolver** to find and render that view's content.
7. The dispatcher servlet sends the rendered view back as the **HTTP response**, through Tomcat, to the client.

![](18.png)

> **Note:** The handler mapping actually matches by both the request path *and* the HTTP method — details left for chapter 8 so we could focus on the overall flow here.

**Key components at a glance:**

| Component | Role |
|---|---|
| Tomcat (servlet container) | Translates HTTP request/response ↔ Java objects |
| Dispatcher servlet | Entry point / "front controller"; orchestrates the whole flow |
| Handler mapping | Finds which controller action matches the request |
| Controller (the only part *you* write) | Contains the action(s); returns the view name |
| View resolver | Finds and renders the view's content |

Spring Boot autoconfigures **all of these components except the controller** — you only write the HTML page and the controller class.

---

## 7. Summary

- Web apps are used more than desktop apps today, so understanding and building them is essential.
- A web app has a **frontend** (client, sends requests) and a **backend** (server, processes and responds).
- **Spring Boot** removes the pain of manual configuration by applying convention-over-configuration, giving default setups for whatever capability you need.
- **Dependency starters** bundle compatible dependencies together for a capability (e.g., `spring-boot-starter-web`), so you don't manage them individually.
- A **servlet container** (e.g., Tomcat) translates HTTP requests/responses into Java objects — you don't have to implement network communication yourself.
- Creating a project via **Spring Initializr** autoconfigures a servlet container and the Spring MVC components for you.
- To implement a minimal web page, you only write: (1) the HTML document, and (2) a **controller** class with an action.
- `@Controller` marks a class as a Spring MVC controller (stereotype annotation → also a bean). `@RequestMapping("/path")` maps a controller action to a specific HTTP request path.

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Web app | An app the user accesses through a browser; has a frontend (client) and backend (server) |
| Frontend / backend | Client side that displays data / server side that processes and stores it |
| No frontend-backend separation | Backend sends ready-to-display HTML/CSS/JS; simple, good for small apps |
| Frontend-backend separation | Backend sends raw data (JSON/XML); frontend decides how to display it; good for larger apps |
| HTTP | Request-response protocol browsers use to talk to servers |
| Servlet container | Software (e.g., Tomcat) that translates HTTP messages into Java objects and back |
| Servlet | A Java object the servlet container calls directly to handle a request |
| Spring Boot | Spring ecosystem project that removes manual configuration via convention-over-configuration |
| Dependency starter | A bundle of compatible dependencies added for one capability (e.g., `spring-boot-starter-web`) |
| Autoconfiguration | Spring Boot configures sensible defaults based on the dependencies you added |
| `@SpringBootApplication` | Marks the main/entry class of a Spring Boot app |
| `@Controller` | Stereotype annotation marking a class as a Spring MVC controller (also registered as a bean) |
| `@RequestMapping("/path")` | Maps a controller action to a specific HTTP request path |
| Controller action | A method that handles a request and returns the view name to render |
| View | The HTML page returned/rendered in response to a request |
| Dispatcher servlet | The single entry-point servlet Spring Boot configures; the "front controller" |
| Handler mapping | Finds which controller action matches an incoming request |
| View resolver | Finds and renders the content of the view returned by the controller |
