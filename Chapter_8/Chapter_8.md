# Chapter 8 — Implementing Web Apps with Spring Boot and Spring MVC
### Revision Notes

---

## 1. The Big Picture: Why Dynamic Views?

In Chapter 7, we built a first web app — but its content was **static**: the same HTML for every request.

Real apps rarely work that way. Think of an online shop's cart page: the same URL (`manning.com/cart`) shows *different* data depending on what the user has added. That's a **dynamic view**.

![](1.png)

*(Manning cart example: same page, different content before/after adding a product)*

**This chapter covers:**
- Using a **template engine** to build dynamic views.
- Sending data from **client → server** through HTTP requests (request parameters, path variables).
- Using **GET** and **POST** HTTP methods, including an HTML form example.

---

## 2. Recap: The Spring MVC Flow

![](2.png)

*(Client ↔ server: HTTP request in, HTTP response out; backend may talk to a database)*

1. The client sends an HTTP request to the web server.
2. The dispatcher servlet uses the **handler mapping** to find out what controller action to call.
3. The dispatcher servlet calls the controller's action.
4. The controller returns the **view name** the dispatcher servlet needs to render into the HTTP response.
5. The response is sent back to the client.

![](3.png)

*(Spring MVC flow diagram: Dispatcher Servlet → Handler Mapping → Controller → View Resolver → "Product list" data flowing into the view)*

**The missing piece:** step 4 needs to change. The controller must not only return a view name — it must also **send data** to that view, so the same view can render different content per request.

---

## 3. Implementing a Dynamic View with Thymeleaf

**Template engine** = a dependency that lets you easily send data from the controller to the view and display it there. This chapter uses **Thymeleaf** (simpler than most alternatives; templates are plain HTML files).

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

### 3.1 The Controller Sends Data via `Model`

The controller's action method takes a `Model` parameter. You store values in it using `addAttribute(key, value)`.

```java
@Controller
public class MainController {

  @RequestMapping("/home")
  public String home(Model page) {
    page.addAttribute("username", "Katy");
    page.addAttribute("color", "red");
    return "home.html";
  }
}
```

**Key points:**
- `@Controller` marks the class as a Spring MVC controller and adds a bean of this type to the context.
- `@RequestMapping` maps the action to a request path.
- `addAttribute(key, value)` — first param is the key, second is the value sent to the view.

> ⚠️ **Where do templates live?** Dynamic views go in `resources/templates` (not `resources/static`, which is for the static views from Chapter 7).

### 3.2 The View Uses the Data

```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8">
    <title>Home Page</title>
  </head>
  <body>
    <h1>Welcome
      <span th:style="'color:' + ${color}"
            th:text="${username}"></span>!</h1>
  </body>
</html>
```

- `xmlns:th="http://www.thymeleaf.org"` — like an "import," enables the `th` prefix.
- `${attribute_key}` — refers to any attribute sent from the controller via `Model`.

**Result:**

![](4.png)

*("Welcome Katy!" rendered with "Katy" in red)*

> Now, whatever the controller sends, the view uses.

---

## 4. Getting Data from Client to Server

The controller can also **receive** data from the client on the HTTP request. Common use cases:
- Sending order details in an online shop.
- Submitting a forum post.
- Sending login credentials.
- Submitting a contact form.

**Four main ways to send data through an HTTP request:**

| Way | Description | Data volume |
|---|---|---|
| Request parameter (query param) | Key-value pairs appended to the URI | Small |
| Request header | Sent through the HTTP header, not the URI | Small |
| Path variable | Value embedded directly in the request path | Small, mandatory only |
| Request body | Larger data (string or binary); covered in Ch. 10 (REST) | Large |

---

## 5. Request Parameters

Use request parameters when:
- The data quantity is **small** (query strings are limited to ~2,000 characters).
- The data is **optional** — the server may not receive a value for every parameter.

**Typical use case:** optional search/filter criteria.

![](5.png)

*(Search example: `/products?brand=honda` then `/products?brand=honda&price=7000` — optional filters)*

### 5.1 Reading a Request Parameter with `@RequestParam`

```java
@Controller
public class MainController {

  @RequestMapping("/home")
  public String home(
      @RequestParam String color,
      Model page) {
    page.addAttribute("username", "Katy");
    page.addAttribute("color", color);
    return "home.html";
  }
}
```

![](6.png)

*(Client sends `color=blue` → dispatcher servlet → controller reads it → sets on Model → view renders it)*

**URL syntax:**
```
http://localhost:8080/home?color=blue
http://localhost:8080/home?color=blue&name=Jane
```
- `?` starts the query expression.
- `key=value` pairs, separated by `&`.

### 5.2 Multiple / Optional Parameters

```java
@RequestMapping("/home")
public String home(
    @RequestParam(required = false) String name,
    @RequestParam(required = false) String color,
    Model page) {
  page.addAttribute("username", name);
  page.addAttribute("color", color);
  return "home.html";
}
```

![](7.png)

*(Anatomy of `http://localhost:8080/home?color=blue&name=Jane`: query start, key, value, `&` separator)*

> ⚠️ **Default behavior:** a request parameter is **mandatory** by default. Missing it → HTTP `400 Bad Request`. Make it optional with `@RequestParam(required = false)`.

---

## 6. Path Variables

Instead of a key-value query, the value is embedded directly in the path.

```
Request parameter:  http://localhost:8080/home?color=blue
Path variable:       http://localhost:8080/home/blue
```

### 6.1 Reading a Path Variable with `@PathVariable`

```java
@Controller
public class MainController {

  @RequestMapping("/home/{color}")
  public String home(
      @PathVariable String color,
      Model page) {
    page.addAttribute("username", "Katy");
    page.addAttribute("color", color);
    return "home.html";
  }
}
```

- Define the variable in the path with curly braces: `{color}`.
- The parameter name annotated with `@PathVariable` **must match** the path variable name.

![](8.png)

*(`{color}` in the path maps to the `@PathVariable String color` parameter)*

**Test URLs:**
```
http://localhost:8080/home/blue
http://localhost:8080/home/red
http://localhost:8080/home/green
```

### 6.2 Request Parameters vs. Path Variables

| Request Parameters | Path Variables |
|---|---|
| Can be used with optional values | Should **not** be used for optional values |
| Avoid more than ~3 parameters (use request body instead — Ch. 10) | Avoid more than 3; ideally max 2 |
| Some consider the query expression harder to read | Easier to read than a query expression; better for search-engine indexing |

**Rule of thumb:** if the page depends on just one or two core values, put them in the path (more readable, bookmarkable, SEO-friendly). Use request parameters for optional or numerous values.

---

## 7. HTTP Methods (Verbs)

A path **alone** doesn't fully identify an HTTP request — you also need the **HTTP method (verb)**, which expresses the client's *intention*.

So far, every example used **GET** (implicitly — it's `@RequestMapping`'s default).

| HTTP Method | Description |
|---|---|
| GET | Retrieve data only |
| POST | Send new data to be added |
| PUT | Change (fully replace) a data record |
| PATCH | Partially change a data record |
| DELETE | Delete data |

![](9.png)

*(GET = "Give me this book", POST = "Add this book", PUT = "Change the details", PATCH = "Change only the stock", DELETE = "Remove the book")*

> ⚠️ **Never use an HTTP method against its designed purpose** — e.g., don't use GET to change data. It's technically possible but a bad practice.

---

## 8. Full Example: Product List (GET + POST)

**Scenario:** an app stores a list of products (name + price). The page displays all products (GET) and lets the user add a new one via a form (POST).

**Dependencies:** same as before — `spring-boot-starter-thymeleaf` + `spring-boot-starter-web`.

### 8.1 The Model Class

```java
public class Product {
  private String name;
  private double price;
  // Omitted getters and setters
}
```

### 8.2 The Service Class

```java
@Service
public class ProductService {
  private List<Product> products = new ArrayList<>();

  public void addProduct(Product p) {
    products.add(p);
  }

  public List<Product> findAll() {
    return products;
  }
}
```

> ⚠️ **Design caveat:** a singleton bean holding a mutable `List` is **not thread-safe** — fine for this simplified example, but this is exactly the kind of design to avoid in production (as discussed in Chapter 5). This gets replaced with a real database starting in Chapter 12.

### 8.3 The Controller — Viewing Products (GET)

```java
@Controller
public class ProductsController {

  private final ProductService productService;

  public ProductsController(ProductService productService) {
    this.productService = productService;
  }

  @RequestMapping("/products")   // defaults to GET
  public String viewProducts(Model model) {
    var products = productService.findAll();
    model.addAttribute("products", products);
    return "products.html";
  }
}
```

- Constructor injection (from Chapter 3!) supplies the `ProductService` bean.
- `@RequestMapping` with no `method` attribute defaults to GET.

### 8.4 The View — Displaying the Table

```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8">
    <title>Home Page</title>
  </head>
  <body>
    <h1>Products</h1>
    <h2>View products</h2>
    <table>
      <tr>
        <th>PRODUCT NAME</th>
        <th>PRODUCT PRICE</th>
      </tr>
      <tr th:each="p: ${products}">
        <td th:text="${p.name}"></td>
        <td th:text="${p.price}"></td>
      </tr>
    </table>
  </body>
</html>
```

- `th:each` iterates over the collection, rendering one `<tr>` per product.

![](10.png)

*(GET /products flow: Dispatcher Servlet → ProductController → ProductService → product list → View Resolver → HTTP response)*

### 8.5 Adding the POST Action

Explicitly setting the HTTP method on `@RequestMapping`:

```java
@RequestMapping(path = "/products", method = RequestMethod.POST)
public String addProduct(
    @RequestParam String name,
    @RequestParam double price,
    Model model
) {
  Product p = new Product();
  p.setName(name);
  p.setPrice(price);
  productService.addProduct(p);

  var products = productService.findAll();
  model.addAttribute("products", products);
  return "products.html";
}
```

### 8.6 Preferred Style: `@GetMapping` / `@PostMapping`

Because both path *and* method matter, it's clearer to use the dedicated shortcut annotations instead of `@RequestMapping(method = ...)`.

```java
@Controller
public class ProductsController {

  private final ProductService productService;

  public ProductsController(ProductService productService) {
    this.productService = productService;
  }

  @GetMapping("/products")
  public String viewProducts(Model model) {
    var products = productService.findAll();
    model.addAttribute("products", products);
    return "products.html";
  }

  @PostMapping("/products")
  public String addProduct(
      @RequestParam String name,
      @RequestParam double price,
      Model model
  ) {
    Product p = new Product();
    p.setName(name);
    p.setPrice(price);
    productService.addProduct(p);

    var products = productService.findAll();
    model.addAttribute("products", products);
    return "products.html";
  }
}
```

### 8.7 The View — Adding an HTML Form

```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8">
    <title>Home Page</title>
  </head>
  <body>
    <!-- product table omitted -->

    <h2>Add a product</h2>
    <form action="/products" method="post">
      Name: <input type="text" name="name"><br />
      Price: <input type="number" step="any" name="price"><br />
      <button type="submit">Add product</button>
    </form>
  </body>
</html>
```

- `<form action="/products" method="post">` → submitting makes a POST to `/products`.
- Each `<input name="...">` maps to a `@RequestParam` on the controller.

**Result:**

![](11.png)

*(Products table with "beer" and "chocolate"; form below with Name/Price inputs and "Add product" button)*

### 8.8 Shortcut: Binding the Model Directly as a Parameter

Since the form's field names (`name`, `price`) match the `Product` class's attribute names, Spring can skip individual `@RequestParam`s and bind the object directly:

```java
@PostMapping("/products")
public String addProduct(
    Product p,     // ← Spring auto-builds this from matching request parameters
    Model model
) {
  productService.addProduct(p);

  var products = productService.findAll();
  model.addAttribute("products", products);
  return "products.html";
}
```

> ⚠️ **Caution for beginners:** this convenience can obscure *where* the object came from if you're reading someone else's code. The class needs a default constructor for Spring to instantiate it this way. When you see unfamiliar "magic" syntax like this in an example, look it up in the framework docs rather than guessing.

---

## 9. Summary of Client → Server Data Options

| Approach | Annotation | Best for |
|---|---|---|
| Request parameter | `@RequestParam` | Small, optional data; search/filter criteria |
| Path variable | `@PathVariable` | Small, **mandatory** data; readable/bookmarkable URLs |
| Request body | (Chapter 10) | Larger payloads, REST endpoints |
| Direct object binding | plain method parameter (matching field names) | Forms whose field names match a model class |

## 10. Summary of HTTP Methods

| Method | Intention |
|---|---|
| GET | Retrieve data (no change) |
| POST | Add new data |
| PUT | Fully replace a record |
| PATCH | Partially update a record |
| DELETE | Remove data |

> Through a plain HTML `<form>`, browsers only support **GET** and **POST** directly. To issue PUT, PATCH, or DELETE, you need a client-side language like JavaScript.

---

## Quick-Reference Summary

| Concept | One-liner |
|---|---|
| Dynamic view | A view whose rendered content differs per request |
| Template engine | Dependency (e.g., Thymeleaf) that lets the view display controller-sent data |
| `Model` | Object used to pass key-value attributes from controller to view |
| `addAttribute(key, value)` | Adds a value to the `Model` for the view to use |
| `${key}` (Thymeleaf) | Reads an attribute sent from the controller |
| `resources/templates` | Folder for dynamic (template-engine-rendered) views |
| Request parameter | Optional/small client → server data sent as `?key=value` in the URI |
| `@RequestParam` | Binds a request parameter to a controller method parameter |
| Path variable | Mandatory client → server data embedded in the path itself |
| `@PathVariable` | Binds a path variable to a controller method parameter |
| HTTP method (verb) | Expresses client intent: GET, POST, PUT, PATCH, DELETE |
| `@RequestMapping(method=...)` | Explicitly sets the HTTP method for a mapping |
| `@GetMapping` / `@PostMapping` | Shortcut annotations for GET / POST mappings |
| HTML form + method="post" | Standard way to submit POST data from a browser (GET also supported; PUT/PATCH/DELETE need JS) |
