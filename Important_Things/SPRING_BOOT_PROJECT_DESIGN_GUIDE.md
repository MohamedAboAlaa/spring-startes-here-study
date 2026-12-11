# Spring Boot Software Design & Project Planning Guide

> **ملخص سريع:** دليل عملي لطريقة التفكير وتصميم وبناء أي مشروع Spring Boot من الصفر وحتى الإطلاق.

<details>
<summary><strong>فهرس المحتويات (Table of Contents)</strong></summary>

- [المقدمة](#المقدمة)
- [1. لما تستلم مشروع Spring Boot، تبدأ بإيه؟](#1-لما-تستلم-مشروع-spring-boot-تبدأ-بإيه)
- [2. إزاي أطلع الـ Features من المشروع؟](#2-إزاي-أطلع-الـ-features-من-المشروع)
- [3. إزاي أحدد الـ Architecture بتاع المشروع؟](#3-إزاي-أحدد-الـ-architecture-بتاع-المشروع)
- [4. إزاي أحدد الـ Layers بتاعت المشروع مسبقاً؟](#4-إزاي-أحدد-الـ-layers-بتاعت-المشروع-مسبقاً)
- [5. الـ Project Structure المناسب لأي مشروع](#5-الـ-project-structure-المناسب-لأي-مشروع)
- [6. لما أبدأ Feature جديدة، أفكر إزاي وأعمل ملفاتها بالترتيب؟](#6-لما-أبدأ-feature-جديدة-أفكر-إزاي-وأعمل-ملفاتها-بالترتيب)
- [7. بالتفصيل: إزاي أفكر في كل ملف؟](#7-بالتفصيل-إزاي-أفكر-في-كل-ملف)
- [8. إزاي أعمل Endpoints وAPIs بشكل Standard؟](#8-إزاي-أعمل-endpoints-وapis-بشكل-standard)
- [9. Security Layer — أفكر فيها إزاي وأغطي إيه؟](#9-security-layer--أفكر-فيها-إزاي-وأغطي-إيه)
- [10. Security Template عملية لمشروع Spring Boot](#10-security-template-عملية-لمشروع-spring-boot)
- [11. إزاي أمشي في أي Feature من البداية للنهاية؟](#11-إزاي-أمشي-في-أي-feature-من-البداية-للنهاية)
- [12. إيه اللي أعمله قبل ما أبدأ أي مشروع جديد؟](#12-إيه-اللي-أعمله-قبل-ما-أبدأ-أي-مشروع-جديد)
- [13. الخلاصة: الـ Mental Model اللي عايزك تتعود عليه](#13-الخلاصة-الـ-mental-model-اللي-عايزك-تتعود-عليه)
- [14. خطة تدريب عملية أنصحك تطبقها](#14-خطة-تدريب-عملية-أنصحك-تطبقها)

</details>

---

## المقدمة

بص، خليني أقولك على حاجة مهمة جداً:

**الفرق بين إنك تعرف Spring Boot وبين إنك تعرف تبني مشروع باستخدام Spring Boot هو إنك تعرف تفكر قبل ما تكتب الكود.**

ممكن تكون عارف:

- تعمل Entity.
- تعمل Repository.
- تكتب Service.
- تعمل Controller.
- تستخدم Spring Security.
- تعمل CRUD Operations.

لكن لما حد يديك مشروع حقيقي ويقولك: «ابنيلي نظام لإدارة مستشفى» أو «اعمل E-commerce System»، ممكن تقف ومتعرفش تبدأ منين.

وده طبيعي؛ لأن فيه مهارة مختلفة تماماً عن معرفة الـ Framework، وهي **Software Design & Project Planning**.

أنا عايزك بعد الشرح ده يكون عندك طريقة تفكير ثابتة تمشي بيها في أي مشروع Spring Boot، حتى لو أول مرة تشوف الـ Business Domain بتاعه.

هنفترض إننا بنبني مشروع اسمه **E-commerce System**، وهنستخدمه كـ Example طول الشرح، عشان كل حاجة تبقى مترابطة ومش مجرد معلومات منفصلة.

---

# 1. لما تستلم مشروع Spring Boot، تبدأ بإيه؟

أول غلطة ممكن تعملها إنك تفتح IntelliJ وتبدأ تعمل:

```text
User.java
UserRepository.java
UserService.java
UserController.java
```

وتقول يلا نبدأ!

لأ، متبدأش بالكود.

أنت محتاج الأول تفهم المشروع نفسه.

## المرحلة الأولى: Understand the Project

اسأل نفسك مجموعة أسئلة:

**1. What is the project about?**

- المشروع بيحل مشكلة إيه؟
- مين الأشخاص اللي هيستخدموه؟
- إيه الهدف الأساسي منه؟
- هل هو نظام لإدارة حاجة؟ ولا متجر إلكتروني؟ ولا نظام حجز؟

مثلاً:

E-commerce System هدفه إنه يسمح للعملاء بشراء المنتجات أونلاين، ويسمح للـ Admin بإدارة المنتجات والطلبات.

**2. Who are the users?**

مين الأشخاص اللي هيتعاملوا مع السيستم؟

مثلاً:

- Guest: شخص لسه مش عامل Account.
- Customer: عميل مسجل.
- Admin: مسؤول عن إدارة المتجر.

**3. What can each user do?**

مثلاً:

| User     | Actions                                    |
| -------- | ------------------------------------------ |
| Guest    | Browse products, register, login           |
| Customer | View products, manage cart, place orders   |
| Admin    | Manage products, categories, users, orders |

**4. What are the main business rules?**

ودي من أهم الحاجات.

مثلاً:

- مينفعش Customer يشتري Product مش موجود.
- مينفعش يطلب Quantity أكبر من الـ Stock.
- مينفعش يعمل Order من غير Products.
- مينفعش Customer يشوف Orders بتاعة Customer تاني.
- مينفعش Admin عادي يتعامل مع بيانات مش مسموحله بيها.

الـ Business Rules دي هي اللي هتحدد بعد كده الـ Services والـ Exceptions والـ Security.

## المرحلة الثانية: Identify the main resources

اسأل نفسك: إيه الحاجات الأساسية اللي المشروع بيتعامل معاها؟

في الـ E-commerce:

- User
- Product
- Category
- Cart
- CartItem
- Order
- OrderItem
- Payment
- Address

دول غالباً هيكونوا الـ Main Domain Objects عندك.

لكن خلي بالك: مش معنى إنك لقيت اسم في وصف المشروع إنه لازم يبقى Entity.

مثلاً `PaymentMethod` ممكن تكون Enum مش Entity، و`Address` ممكن تكون Entity مستقلة أو جزء من User حسب طبيعة النظام.

## المرحلة الثالثة: Identify the main operations

بعد ما عرفت الـ Resources، اسأل: إيه العمليات اللي بتحصل عليها؟

مثلاً:

| Resource | Operations                                   |
| -------- | -------------------------------------------- |
| User     | Register, Login, Get Profile, Update Profile |
| Product  | Create, Update, Delete, Get, Search          |
| Category | Create, Update, Delete, List                 |
| Cart     | Add Item, Remove Item, View Cart             |
| Order    | Place Order, Cancel Order, Get Orders        |
| Payment  | Pay, Refund, Get Payment Status              |

كده بدأت تحول وصف المشروع إلى Features قابلة للتنفيذ.

---

# 2. إزاي أطلع الـ Features من المشروع؟

دي من أهم المهارات اللي لازم تتعلمها.

الـ Feature مش مجرد Entity أو CRUD.

الـ Feature هي **وظيفة أو Capability السيستم بيقدمها للمستخدم عشان تحقق هدف معين.**

مثلاً:

- Authentication Feature.
- Product Management Feature.
- Shopping Cart Feature.
- Order Management Feature.
- Payment Feature.

## استخدم طريقة الأسئلة

لما تستلم أي Project، اقعد مع نفسك واسأل الأسئلة دي:

### A. User & Authentication Questions

- هل المستخدم يقدر يعمل Register؟
- هل يقدر يعمل Login؟
- هل فيه Logout؟
- هل فيه Forgot Password؟
- هل فيه Reset Password؟
- هل فيه Email Verification؟
- هل فيه أكثر من Role؟
- هل المستخدم يقدر يعدل بياناته؟
- هل يقدر يغير Password؟
- هل يقدر يقفل أو يحذف حسابه؟

كل إجابة بنعم ممكن تنتج Feature أو جزء من Feature.

### B. Main Business Questions

اسأل عن كل Resource:

- هل المستخدم يقدر يشوفه؟
- هل يقدر ينشئه؟
- هل يقدر يعدله؟
- هل يقدر يحذفه؟
- هل يقدر يبحث عنه؟
- هل يقدر يعمل Filter؟
- هل يقدر يعمل Sort؟
- هل فيه Pagination؟
- هل فيه عمليات خاصة بالـ Resource؟
- هل فيه Business Rules بتحكم التعامل معاه؟

مثلاً بالنسبة للـ Order:

- هل العميل يقدر ينشئ Order؟
- هل يقدر يشوف كل طلباته؟
- هل يقدر يشوف Order معين؟
- هل يقدر يلغيه؟
- هل الـ Admin يقدر يغير Status؟
- هل فيه حالات معينة ممنوع الانتقال ليها؟
- هل فيه Refund؟

### C. Relationship Questions

دي مهمة جداً في تصميم الـ Database والـ Domain.

- هل الـ User عنده أكثر من Order؟
- هل الـ Order بيحتوي على أكثر من Product؟
- هل الـ Product ينتمي إلى Category واحدة ولا أكثر؟
- هل الـ Cart مرتبط بمستخدم واحد؟
- هل الـ Order ممكن يحتوي على نفس Product أكثر من مرة؟

الأسئلة دي هتساعدك تحدد الـ Relationships.

### D. Security Questions

- مين يقدر يشوف الـ Resource؟
- مين يقدر ينشئه؟
- مين يقدر يعدله؟
- هل فيه عمليات للـ Admin فقط؟
- هل المستخدم يقدر يتعامل مع بيانات مستخدم تاني؟
- هل فيه Public Endpoints؟
- هل كل الـ Endpoints محتاجة Authentication؟

### E. Integration Questions

- هل المشروع بيتعامل مع Payment Gateway؟
- هل بيبعت Emails؟
- هل بيستخدم Cloud Storage؟
- هل بيتعامل مع External APIs؟
- هل فيه Notifications؟
- هل فيه Scheduled Jobs؟

## النتيجة: Feature Breakdown

بعد الأسئلة دي، اعمل ملف بسيط اسمه `PROJECT_FEATURES.md` مثلاً:

```text
E-COMMERCE SYSTEM

1. Authentication
   - Register
   - Login
   - Refresh Token
   - Forgot Password
   - Reset Password

2. User Management
   - Get Profile
   - Update Profile
   - Change Password
   - Get Users (Admin)

3. Product Management
   - Create Product
   - Update Product
   - Delete Product
   - Get Product
   - Get All Products
   - Search Products

4. Category Management
   - Create Category
   - Update Category
   - Delete Category
   - Get Categories

5. Shopping Cart
   - View Cart
   - Add Item
   - Update Quantity
   - Remove Item
   - Clear Cart

6. Order Management
   - Place Order
   - Get My Orders
   - Get Order Details
   - Cancel Order
   - Update Order Status (Admin)

7. Payment
   - Process Payment
   - Payment Callback
   - Refund
   - Get Payment Status
```

> **نصيحة:** متحاولش تنفذ كل الـ Features مرة واحدة. اعمل Planning، وبعد كده نفذ Feature وراء Feature.

---

# 3. إزاي أحدد الـ Architecture بتاع المشروع؟

الأول لازم نفرق بين 3 مصطلحات:

| المصطلح              | معناه                                               |
| -------------------- | --------------------------------------------------- |
| Architecture         | التصميم العام وتقسيم النظام ومكوناته وطريقة تواصلها |
| Layered Architecture | تقسيم الكود لطبقات حسب المسؤولية                    |
| Project Structure    | شكل الـ Packages والـ Folders والـ Files            |

يعني ممكن مشروعين يستخدموا Layered Architecture، لكن يكون لكل واحد Project Structure مختلف.

## أشهر Architectures في Spring Boot

### 1. Layered Architecture

> **Layered Architecture**
>
> - **Presentation Layer:** Controllers · Request/Response DTOs
> - **Business Layer:** Services · Business Rules
> - **Persistence Layer:** Repositories · Database Access
> - **Database:** MySQL · PostgreSQL · Oracle

دي أشهر طريقة هتقابلها في مشاريع Spring Boot.

الفكرة:

- Controller يستقبل HTTP Request.
- Service ينفذ الـ Business Logic.
- Repository يتعامل مع Database.
- Database تخزن البيانات.

مميزاتها:

- سهلة التعلم.
- سهلة التنظيم.
- مناسبة جداً للمشاريع الصغيرة والمتوسطة.
- مناسبة جداً كبداية في Spring Boot.

عيبها إن المشاريع الكبيرة ممكن يحصل فيها تشابك بين الـ Features لو التنظيم مش كويس.

### 2. Package by Feature

بدل ما تجمع كل الـ Controllers في Package واحدة، وكل الـ Services في Package تانية، بتجمع الملفات المتعلقة بنفس الـ Feature مع بعض.

مثلاً:

```text
product/
    ProductController.java
    ProductService.java
    ProductRepository.java
    Product.java
    ProductRequest.java
    ProductResponse.java

order/
    OrderController.java
    OrderService.java
    OrderRepository.java
    Order.java
    OrderRequest.java
    OrderResponse.java
```

ودي طريقة تنظيم للـ Code، وممكن تستخدمها مع Layered Architecture عادي جداً.

### 3. Hexagonal Architecture / Clean Architecture

دي Architectures بتركز على عزل الـ Business Logic عن التفاصيل الخارجية زي Database وWeb Frameworks وExternal Services.

مناسبة لما:

- المشروع كبير ومعقد.
- الـ Business Rules معقدة.
- محتاج قابلية عالية للاختبار.
- ممكن تغير Database أو External Integrations.
- عايز تحافظ على استقلالية الـ Domain.

لكن فيها Complexity أكتر، ومش لازم تستخدمها لمجرد إنها شكلها احترافي.

## أختار إيه؟

رأيي كبداية لمعظم مشاريع REST APIs باستخدام Spring Boot:

**Layered Architecture + Package by Feature.**

يعني تجمع سهولة الـ Layers مع تنظيم الملفات حسب الـ Features.

وبعد ما تتعامل مع مشاريع أكبر، ابدأ اتعلم Clean Architecture وHexagonal Architecture.

---

# 4. إزاي أحدد الـ Layers بتاعت المشروع مسبقاً؟

خلينا نفهم الأول كل Layer مسؤولة عن إيه، وإمتى بنحتاجها.

في الـ Layered Architecture اللي هنستخدمها، هنقسم المشروع كالتالي:

## 1. Presentation Layer

دي الطبقة اللي بتتعامل مع الـ Client.

يعني مسؤولة عن:

- استقبال HTTP Requests.
- تحديد الـ Endpoints.
- قراءة Request Parameters.
- استقبال Request DTOs.
- استدعاء الـ Services.
- إرجاع HTTP Responses.

الملفات الأساسية:

```text
ProductController.java
ProductRequest.java
ProductResponse.java
```

**مهم:** الـ Controller مش مكان الـ Business Logic.

يعني متكتبش فيه عمليات زي حساب إجمالي الطلب أو التحقق من توفر المخزون أو تنفيذ عمليات Database معقدة.

## 2. Service Layer

دي أهم طبقة من ناحية الـ Business Logic.

مسؤولة عن:

- تنفيذ قواعد المشروع.
- تنظيم خطوات الـ Use Cases.
- التعامل مع أكثر من Repository لو محتاج.
- التأكد من صحة العمليات من منظور الـ Business.
- التعامل مع Transactions.
- رمي Custom Exceptions لما يحصل Business Failure.

مثلاً لما Customer يعمل Order:

الـ Service هي اللي:

1. تتأكد إن المنتجات موجودة.
2. تتأكد إن الكميات متاحة.
3. تحسب الأسعار.
4. تنشئ Order.
5. تنشئ OrderItems.
6. تحدث المخزون.
7. تحفظ البيانات داخل Transaction مناسبة.

## 3. Repository Layer

دي الطبقة المسؤولة عن التعامل مع الـ Database.

باستخدام Spring Data JPA غالباً مش هتحتاج تكتب SQL بنفسك في كل عملية.

مثلاً:

```java
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    Optional<Product> findByName(String name);

    boolean existsBySku(String sku);

    Page<Product> findByCategoryId(
            Long categoryId,
            Pageable pageable
    );
}
```

Spring Data JPA بيولد التنفيذ المناسب للـ Methods دي.

الـ Repository مش المفروض يكون فيه Business Logic.

## 4. Domain Layer

دي الطبقة اللي بتمثل الـ Business Concepts نفسها.

بتحتوي على:

- Entities.
- Enums.
- Domain-specific classes.
- Value Objects أحياناً.

مثلاً:

```text
Product.java
Order.java
OrderItem.java
OrderStatus.java
PaymentStatus.java
```

الـ Entity مش مجرد مجموعة Variables بتتحفظ في Database.

هي بتمثل حاجة حقيقية في الـ Business، وممكن تحتوي على قواعد وسلوكيات مرتبطة بيها.

مثلاً:

```java
public class Order {

    private OrderStatus status;

    public void cancel() {

        if (status == OrderStatus.SHIPPED) {
            throw new IllegalStateException(
                    "Shipped orders cannot be cancelled"
            );
        }

        this.status = OrderStatus.CANCELLED;
    }
}
```

هنا الـ Order نفسه بيحمي قاعدة مهمة: مينفعش نلغي Order اتشحن.

طبعاً في مشروع بسيط ممكن تحط جزء كبير من الـ Business Logic في Service، لكن كل ما المشروع يكبر، مهم تتعلم تحافظ على قواعد الـ Domain في مكان مناسب.

## 5. Infrastructure / Configuration Layer

دي الطبقة اللي بتحط فيها الحاجات المتعلقة بتجهيز وتشغيل النظام.

زي:

- Spring Security Configuration.
- Database Configuration.
- CORS Configuration.
- OpenAPI Configuration.
- External API Clients.
- Email Configuration.
- Application Properties.

## مين بيكلم مين؟

خلي الرسم ده في دماغك:

> **Client** — Frontend / Mobile App / Postman
>
> `HTTP Request` ↓
>
> **Controller** — Receives request · Validates input · Returns response
>
> ↓
>
> **Service** — Business Logic · Use Cases · Transactions
>
> ↓
>
> **Repository** — Database Queries
>
> ↓
>
> **Database**

الـ Response بيرجع بالعكس من Repository لحد Controller ثم Client.

فيه كمان نقطة مهمة:

الـ Service ممكن تتعامل مع أكثر من Repository، وممكن تتعامل مع External Service، وممكن تستدعي Service تانية حسب التصميم.

مش لازم كل Service تتعامل مع Repository واحدة فقط.

## هل كل Layer لازم تكون موجودة في كل Feature؟

مش بالضرورة.

مثلاً Feature اسمها `HealthCheck` ممكن تكون عبارة عن Controller بيرجع حالة التطبيق، ومش محتاجة Entity أو Repository أصلاً.

وFeature زي `Order Management` غالباً هتحتاج كل الطبقات.

**اعمل الـ Layers حسب المسؤوليات المطلوبة، مش لمجرد إنك عايز كل Feature يبقى فيها نفس عدد الملفات.**

---

# 5. الـ Project Structure المناسب لأي مشروع

أنا أرشحلك تستخدم:

**Package by Feature + Layered Architecture.**

وده هيكون شكل المشروع:

```text
ecommerce/
│
├── src/
│   │
│   ├── main/
│   │   │
│   │   ├── java/com/example/ecommerce/
│   │   │   │
│   │   │   ├── EcommerceApplication.java
│   │   │   │
│   │   │   ├── common/
│   │   │   │   ├── api/
│   │   │   │   │   ├── ApiResponse.java
│   │   │   │   │   └── ApiError.java
│   │   │   │   │
│   │   │   │   ├── exception/
│   │   │   │   │   ├── GlobalExceptionHandler.java
│   │   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   │   └── ...
│   │   │   │   │
│   │   │   │   ├── config/
│   │   │   │   │   ├── SecurityConfig.java
│   │   │   │   │   ├── CorsConfig.java
│   │   │   │   │   └── OpenApiConfig.java
│   │   │   │   │
│   │   │   │   └── enums/
│   │   │   │
│   │   │   ├── auth/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── dto/
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── user/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   ├── dto/
│   │   │   │   ├── mapper/
│   │   │   │   └── exception/
│   │   │   │
│   │   │   ├── product/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   ├── dto/
│   │   │   │   ├── mapper/
│   │   │   │   └── exception/
│   │   │   │
│   │   │   ├── category/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── order/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   ├── dto/
│   │   │   │   └── exception/
│   │   │   │
│   │   │   └── payment/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── dto/
│   │   │       └── client/
│   │   │
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── db/migration/
│   │
│   └── test/
│       └── java/com/example/ecommerce/
│           ├── product/
│           ├── user/
│           └── order/
│
├── pom.xml
├── README.md
├── PROJECT_FEATURES.md
└── .gitignore
```

ده شكل مقترح، مش قانون لازم كل مشروع يمشي عليه حرفياً.

## وظيفة كل Folder

| Folder       | مسؤول عن إيه؟                            |
| ------------ | ---------------------------------------- |
| `common`     | حاجات مشتركة بين Features                |
| `auth`       | Authentication وToken-related operations |
| `user`       | User Management                          |
| `product`    | Product Management                       |
| `order`      | Order Management                         |
| `controller` | HTTP Endpoints                           |
| `service`    | Business Logic                           |
| `repository` | Database Access                          |
| `entity`     | JPA Entities                             |
| `dto`        | Request/Response DTOs                    |
| `mapper`     | تحويل Entity إلى DTO والعكس              |
| `exception`  | Exceptions خاصة بالـ Feature             |
| `client`     | التواصل مع External APIs                 |
| `config`     | Configuration Classes                    |

### كام قاعدة مهمة في الـ Structure

**أولاً: متعملش Package لكل Class.**

يعني متعملش:

```text
product/
    controller/
        ProductController/
```

ده تنظيم زيادة عن اللزوم.

**ثانياً: خلي الـ Main Application Class في Root Package.**

مثلاً:

```java
package com.example.ecommerce;

@SpringBootApplication
public class EcommerceApplication {
    public static void main(String[] args) {
        SpringApplication.run(EcommerceApplication.class, args);
    }
}
```

ده بيساعد Spring يكتشف الـ Components والـ Entities الموجودة في الـ Subpackages بشكل طبيعي. ودي من توصيات Spring Boot الرسمية.

**ثالثاً: متحطش كل الـ Exceptions في مكان واحد لمجرد إن ده أسهل.**

لو Exception خاصة بالـ Product، ممكن تكون داخل `product/exception`.

أما الـ `GlobalExceptionHandler` فيبقى في `common/exception`.

---

# 6. لما أبدأ Feature جديدة، أفكر إزاي وأعمل ملفاتها بالترتيب؟

دي أهم نقطة عملية في الشرح كله.

هنفترض إننا هننفذ Feature اسمها:

**Product Management**

والمطلوب:

- Admin يقدر يعمل Product.
- Admin يقدر يعدل Product.
- Admin يقدر يحذف Product.
- أي زائر يقدر يشوف Product.
- أي زائر يقدر يشوف المنتجات كلها مع Pagination.

قبل ما تكتب أي كود، اعمل Feature Analysis.

## Step 1: Define the Use Cases

اكتب العمليات المطلوبة:

```text
Product Feature

1. Create Product
2. Update Product
3. Delete Product
4. Get Product By ID
5. Get All Products
```

## Step 2: Define the Data

اسأل نفسك: إيه البيانات اللي الـ Product محتاجها؟

مثلاً:

| Field         | Type       | Required?      |
| ------------- | ---------- | -------------- |
| id            | Long       | Auto-generated |
| name          | String     | Yes            |
| description   | String     | No             |
| price         | BigDecimal | Yes            |
| stockQuantity | Integer    | Yes            |
| sku           | String     | Yes            |
| category      | Category   | Yes            |
| createdAt     | Instant    | Automatic      |
| updatedAt     | Instant    | Automatic      |

هنا بدأت تحدد شكل الـ Entity.

## Step 3: Define Relationships

اسأل نفسك:

- هل Product لازم ينتمي إلى Category؟
- هل Category ممكن يكون فيها أكثر من Product؟

لو الإجابة نعم:

```text
Category 1 -------- * Product
```

يعني One-to-Many من Category إلى Product.

وفي الـ Product:

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "category_id", nullable = false)
private Category category;
```

## Step 4: Define Validation Rules

اسأل:

- هل Name مطلوب؟
- هل Price لازم يكون أكبر من صفر؟
- هل Stock ممكن يكون بالسالب؟
- هل SKU لازم يكون Unique؟
- هل Description ليه Maximum Length؟

مثلاً:

```java
@NotBlank(message = "Product name is required")
@Size(max = 150)
private String name;

@NotNull(message = "Price is required")
@DecimalMin(value = "0.01", message = "Price must be greater than zero")
private BigDecimal price;

@NotNull
@PositiveOrZero
private Integer stockQuantity;

@NotBlank
private String sku;
```

## Step 5: Define Business Rules

دي مختلفة عن الـ Validation.

مثلاً:

- مينفعش تعمل Product بكود SKU مستخدم بالفعل.
- مينفعش تحذف Category مرتبطة بمنتجات، حسب سياسة المشروع.
- مينفعش تعمل Update لمنتج مش موجود.
- مينفعش تقلل الـ Stock لقيمة سالبة.

حدد كل Rule وهتتعامل معاه إزاي.

## Step 6: Define Exceptions

مثلاً:

```text
ProductNotFoundException
DuplicateProductSkuException
InvalidProductPriceException
CategoryNotFoundException
InsufficientStockException
```

مش لازم تعمل كلهم من البداية، اعملهم حسب احتياج الـ Feature.

## Step 7: Define API Endpoints

قبل الكود، اكتب الـ API Contract:

| Method | Endpoint                | Purpose          |
| ------ | ----------------------- | ---------------- |
| POST   | `/api/v1/products`      | Create Product   |
| GET    | `/api/v1/products/{id}` | Get Product      |
| GET    | `/api/v1/products`      | Get All Products |
| PUT    | `/api/v1/products/{id}` | Update Product   |
| DELETE | `/api/v1/products/{id}` | Delete Product   |

## Step 8: Implement the Files

الترتيب اللي أنصحك بيه:

1. Entity.
2. Repository.
3. DTOs.
4. Mapper.
5. Custom Exceptions (لو محتاج).
6. Service.
7. Controller.
8. Security Rules.
9. Tests.

ليه الترتيب ده؟

لأن كل طبقة بتبني على اللي قبلها:

- الـ Repository محتاج يعرف الـ Entity.
- الـ Service محتاج الـ Repository.
- الـ Controller محتاج الـ Service.
- الـ Tests بتختبر النتيجة النهائية لكل طبقة.

مش معنى كده إنك لازم تكتب كل الملفات بالكامل قبل الانتقال للملف اللي بعده؛ ممكن تراجع وتعدل التصميم أثناء التنفيذ.

---

# 7. بالتفصيل: إزاي أفكر في كل ملف؟

هنشتغل على Product Feature ونشوف كل ملف مسؤول عن إيه.

## A. Domain / Entity

أول حاجة: اسأل نفسك:

- إيه الـ Attributes اللي بتمثل الـ Product؟
- كل Attribute نوعه إيه؟
- إيه الـ Required Fields؟
- إيه الـ Default Values؟
- إيه الـ Relationships؟
- إيه الـ Database Constraints؟
- إيه القواعد اللي لازم الـ Product يحافظ عليها؟

مثال:

```java
@Entity
@Table(
    name = "products",
    uniqueConstraints = {
        @UniqueConstraint(
            name = "uk_product_sku",
            columnNames = "sku"
        )
    }
)
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 150)
    private String name;

    @Column(length = 1000)
    private String description;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    @Column(nullable = false)
    private Integer stockQuantity;

    @Column(nullable = false, unique = true, length = 50)
    private String sku;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "category_id", nullable = false)
    private Category category;

    public Product(
            String name,
            String description,
            BigDecimal price,
            Integer stockQuantity,
            String sku,
            Category category
    ) {
        this.name = name;
        this.description = description;
        this.price = price;
        this.stockQuantity = stockQuantity;
        this.sku = sku;
        this.category = category;
    }

    public void updateDetails(
            String name,
            String description,
            BigDecimal price,
            Category category
    ) {
        this.name = name;
        this.description = description;
        this.price = price;
        this.category = category;
    }

    public void decreaseStock(int quantity) {
        if (quantity <= 0 || quantity > stockQuantity) {
            throw new IllegalArgumentException("Invalid stock quantity");
        }

        this.stockQuantity -= quantity;
    }
}
```

لاحظ إننا استخدمنا `BigDecimal` للسعر بدل `double`؛ لأن التعامل مع الأموال محتاج دقة عشرية، ومش عايزين مشاكل الـ Floating Point.

وملحوظة كمان: متستخدمش `@Data` بشكل عشوائي مع JPA Entities؛ لأن `equals`, `hashCode`, و`toString` ممكن يعملوا مشاكل مع Lazy Relationships والـ Bidirectional Relationships.

## B. Repository

اسأل نفسك:

- إيه العمليات اللي الـ Service محتاج يعملها على الـ Database؟
- هل محتاج Find By ID؟
- هل محتاج Search؟
- هل محتاج Check Existence؟
- هل محتاج Pagination؟
- هل محتاج Custom Queries؟

مثال:

```java
@Repository
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    boolean existsBySku(String sku);

    Optional<Product> findBySku(String sku);

    Page<Product> findByCategoryId(
            Long categoryId,
            Pageable pageable
    );
}
```

معلومة مهمة:

`JpaRepository` بيديك Methods جاهزة زي:

```text
save()
findById()
findAll()
delete()
deleteById()
existsById()
count()
```

فمتكتبش Methods موجودة بالفعل من غير داعي.

## C. DTO

اسأل نفسك:

- إيه البيانات اللي العميل مسموح يبعتها؟
- إيه البيانات اللي العميل مسموح يشوفها؟
- هل الـ Create Request مختلف عن Update Request؟
- هل الـ Response محتاج بيانات من Relationships؟
- هل فيه بيانات داخلية ممنوع تظهر؟

مثلاً:

**CreateProductRequest.java**

```java
public record CreateProductRequest(

    @NotBlank(message = "Name is required")
    @Size(max = 150)
    String name,

    @Size(max = 1000)
    String description,

    @NotNull
    @DecimalMin("0.01")
    BigDecimal price,

    @NotNull
    @PositiveOrZero
    Integer stockQuantity,

    @NotBlank
    String sku,

    @NotNull
    Long categoryId

) {}
```

**ProductResponse.java**

```java
public record ProductResponse(
    Long id,
    String name,
    String description,
    BigDecimal price,
    Integer stockQuantity,
    String sku,
    Long categoryId,
    String categoryName
) {}
```

ليه منفصلين؟

لأن الـ Client مش المفروض يبعت `id` أو `createdAt` أو أي Fields المفروض السيستم هو اللي يتحكم فيها.

وكمان مش المفروض ترجع الـ Entity مباشرة للـ Client.

## D. Mapper

الـ Mapper مسؤول عن التحويل بين:

- Request DTO → Entity.
- Entity → Response DTO.

مثلاً:

```java
@Component
public class ProductMapper {

    public ProductResponse toResponse(Product product) {

        return new ProductResponse(
            product.getId(),
            product.getName(),
            product.getDescription(),
            product.getPrice(),
            product.getStockQuantity(),
            product.getSku(),
            product.getCategory().getId(),
            product.getCategory().getName()
        );
    }
}
```

ممكن تستخدم MapStruct لما المشروع يكبر وتزيد الـ DTOs.

بس في البداية افهم الـ Mapping اليدوي الأول.

## E. Service

قبل ما تكتب أي Method في الـ Service، اسأل:

- إيه الـ Use Case؟
- إيه الـ Steps المطلوبة؟
- هل محتاج أتحقق من وجود Resource؟
- هل محتاج أتحقق من Business Rules؟
- هل هتعامل مع أكتر من Repository؟
- هل العملية محتاجة Transaction؟
- إيه الـ Exceptions الممكن تحصل؟
- إيه النتيجة اللي المفروض ترجع؟

مثال:

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProductService {

    private final ProductRepository productRepository;
    private final CategoryRepository categoryRepository;
    private final ProductMapper productMapper;

    @Transactional
    public ProductResponse createProduct(
            CreateProductRequest request
    ) {

        // Check if SKU already exists.
        if (productRepository.existsBySku(request.sku())) {
            throw new DuplicateProductSkuException(
                "Product SKU already exists"
            );
        }

        // Find the category or throw an exception.
        Category category = categoryRepository
                .findById(request.categoryId())
                .orElseThrow(() ->
                    new CategoryNotFoundException(
                        "Category not found"
                    )
                );

        // Create the new product.
        Product product = new Product(
            request.name(),
            request.description(),
            request.price(),
            request.stockQuantity(),
            request.sku(),
            category
        );

        // Save the product.
        Product savedProduct = productRepository.save(product);

        // Convert the saved entity to a response DTO.
        return productMapper.toResponse(savedProduct);
    }

    public ProductResponse getProductById(Long id) {

        Product product = productRepository.findById(id)
                .orElseThrow(() ->
                    new ProductNotFoundException(
                        "Product not found with id: " + id
                    )
                );

        return productMapper.toResponse(product);
    }
}
```

خد بالك من `@Transactional`:

- `readOnly = true` مناسب للـ Service Methods اللي بتقرأ فقط.
- `@Transactional` مناسب للعمليات اللي بتعدل البيانات.
- لو عملية فيها أكثر من Database Operation لازم تفكر هل محتاج تخليها Atomic ولا لأ.

يعني لو بتعمل Order وبتخصم Stock، مينفعش يحصل Save للـ Order ويفشل تحديث المخزون وتسيب البيانات في حالة غير متسقة.

كمان خلي بالك إن فحص `existsBySku` وحده مش كفاية لمنع الـ Duplicate في حالة طلبين متزامنين؛ الـ Database Unique Constraint هو خط الدفاع النهائي.

## F. Controller

الـ Controller دوره بسيط:

- يستقبل الـ Request.
- يعمل Validation على DTO.
- ينادي Service.
- يرجع Response مناسب.

مثال:

```java
@RestController
@RequestMapping("/api/v1/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService productService;

    @PostMapping
    public ResponseEntity<ApiResponse<ProductResponse>> createProduct(
            @Valid @RequestBody CreateProductRequest request
    ) {

        ProductResponse response =
                productService.createProduct(request);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(
                    ApiResponse.success(
                        "Product created successfully",
                        response
                    )
                );
    }

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<ProductResponse>> getProduct(
            @PathVariable Long id
    ) {

        ProductResponse response =
                productService.getProductById(id);

        return ResponseEntity.ok(
                ApiResponse.success(
                    "Product retrieved successfully",
                    response
                )
        );
    }
}
```

---

# 8. إزاي أعمل Endpoints وAPIs بشكل Standard؟

فيه قواعد مهمة جداً.

## A. استخدم Nouns مش Verbs

الأفضل:

```http
GET    /api/v1/products
GET    /api/v1/products/10
POST   /api/v1/products
PUT    /api/v1/products/10
DELETE /api/v1/products/10
```

مش الأفضل:

```http
GET  /api/getAllProducts
POST /api/createProduct
POST /api/deleteProduct/10
```

ليه؟

لأن الـ HTTP Method هو اللي بيعبر عن العملية، والـ URL بيمثل الـ Resource.

## B. افهم HTTP Methods

| Method | الاستخدام                          | Idempotent? |
| ------ | ---------------------------------- | ----------- |
| GET    | قراءة بيانات                       | Yes         |
| POST   | إنشاء Resource أو تنفيذ عملية      | Usually No  |
| PUT    | استبدال Resource أو تحديثه بالكامل | Yes         |
| PATCH  | تحديث جزء من Resource              | Usually Yes |
| DELETE | حذف Resource                       | Yes         |

Idempotent معناها إن تكرار نفس الطلب المفروض يحقق نفس الحالة النهائية، حتى لو الردود اختلفت.

مثلاً:

```http
DELETE /api/v1/products/10
```

لو بعت الطلب مرتين، المنتج المفروض يفضل محذوف.

## C. استخدم API Versioning

مثلاً:

```text
/api/v1/products
/api/v2/products
```

ده بيساعدك لما تغير API Contract وتحتاج تحافظ على Clients القديمة.

## D. استخدم Pagination

متعملش Endpoint يرجع 100,000 Product مرة واحدة.

مثلاً:

```http
GET /api/v1/products?page=0&size=10&sort=price,asc
```

وفي Spring:

```java
@GetMapping
public ResponseEntity<ApiResponse<Page<ProductResponse>>> getProducts(
        @PageableDefault(size = 10)
        Pageable pageable
) {
    Page<ProductResponse> products =
            productService.getAllProducts(pageable);

    return ResponseEntity.ok(
            ApiResponse.success(
                "Products retrieved successfully",
                products
            )
    );
}
```

وفي Service:

```java
public Page<ProductResponse> getAllProducts(Pageable pageable) {

    return productRepository.findAll(pageable)
            .map(productMapper::toResponse);
}
```

## E. استخدم Filtering وSearching

مثلاً:

```http
GET /api/v1/products?keyword=phone
GET /api/v1/products?categoryId=5
GET /api/v1/products?minPrice=100&maxPrice=500
```

لو الـ Filtering كبر، استخدم Specifications أو Criteria API بدل ما تعمل Method لكل Combination.

## F. افصل Create وUpdate Requests

ممكن تستخدم:

```text
CreateProductRequest
UpdateProductRequest
ProductResponse
ProductSummaryResponse
```

مش لازم كل الـ Operations تستخدم نفس DTO.

## G. استخدم Status Codes صح

| Operation       | Status     |
| --------------- | ---------- |
| Create          | 201        |
| Get             | 200        |
| Update          | 200 أو 204 |
| Delete          | 204        |
| Invalid Request | 400        |
| Not Found       | 404        |
| Conflict        | 409        |

## H. فكر في Endpoint Names للعمليات الخاصة

مش كل حاجة CRUD.

مثلاً:

```http
POST /api/v1/orders/15/cancel
POST /api/v1/orders/15/confirm
POST /api/v1/payments/15/refund
```

دي عمليات Business واضحة، وممكن تكون مناسبة كـ Action Endpoints لما تكون العملية مش مجرد تعديل عادي على Resource.

## I. متنساش توثيق الـ API

استخدم OpenAPI / Swagger عشان توضح:

- Endpoint.
- Request Body.
- Response.
- Status Codes.
- Required Parameters.
- Authentication Requirements.

ده بيسهل جداً على أي Frontend Developer يتعامل مع الـ Backend.

---

# 9. Security Layer — أفكر فيها إزاي وأغطي إيه؟

دي من أهم أجزاء أي Backend Project.

خلينا الأول نفهم إن الـ Security مش مجرد إنك تعمل Login وRegister.

فيه فرق بين حاجتين:

**Authentication:** أنت مين؟

مثلاً: هل الشخص اللي بيبعت Request هو فعلاً Mohamed؟

**Authorization:** مسموحلك تعمل إيه؟

مثلاً: Mohamed مسموحله يشوف بياناته، لكن مش مسموحله يحذف Product؛ لأن دي صلاحية Admin.

## A. إيه الحاجات اللي لازم أفكر فيها؟

لما تبدأ أي مشروع، اسأل نفسك الأسئلة دي:

### 1. Authentication

- هل المشروع محتاج Login؟
- هل فيه Register؟
- هل هنستخدم Username/Password ولا Google Login ولا حاجة تانية؟
- هل هنستخدم JWT ولا Session-Based Authentication؟
- هل فيه Access Token؟
- هل فيه Refresh Token؟
- هل فيه Token Expiration؟
- إزاي نتحقق إن الـ Token صالح؟
- إزاي نتصرف لو Token انتهى أو اتبعت بشكل غلط؟

### 2. Password Security

- هل الـ Password بيتخزن مشفر؟
- هل بنستخدم Password Hashing؟
- هل فيه Password Strength Requirements؟
- هل فيه Change Password؟
- هل فيه Forgot Password؟
- هل فيه Reset Password؟
- هل فيه Account Lockout بعد محاولات Login فاشلة؟

أهم قاعدة: متخزنش Password في Database كنص عادي أبداً.

استخدم Password Hashing زي BCrypt أو Argon2.

### 3. Authorization

- هل عندنا Roles؟
- هل عندنا Permissions؟
- هل فيه Admin؟
- هل فيه Customer؟
- هل فيه User يقدر يشوف بيانات User تاني؟
- هل فيه Endpoints عامة؟
- هل فيه Endpoints محتاجة Login فقط؟
- هل فيه Endpoints محتاجة Role معينة؟

### 4. Resource Ownership

ودي نقطة مهمة جداً ناس كتير بتغفل عنها.

افترض إن عندك:

```http
GET /api/v1/orders/15
```

Customer A عامل Login وبعت الطلب ده.

هل يكفي إنك تتأكد إنه Customer؟

لأ!

لازم كمان تتأكد إن Order رقم 15 ملك Customer A، أو إن المستخدم عنده صلاحية إدارية تسمحله يشوفه.

يعني الـ Security مش بس Roles.

فيه كمان **Object-Level Authorization**.

مثال:

```java
public OrderResponse getOrder(Long orderId, Long currentUserId) {

    Order order = orderRepository.findById(orderId)
            .orElseThrow(() ->
                new OrderNotFoundException("Order not found")
            );

    if (!order.getCustomer().getId().equals(currentUserId)) {
        throw new AccessDeniedException(
                "You cannot access this order"
        );
    }

    return orderMapper.toResponse(order);
}
```

وفي المشاريع الحقيقية الأفضل تحدد طريقة موحدة للتحقق من الـ Ownership بدل ما تنسى تعملها في كل Use Case.

### 5. Other Security Concerns

- هل محتاج CORS Configuration؟
- هل محتاج CSRF Protection؟
- هل هتستخدم HTTPS؟
- هل فيه Rate Limiting؟
- هل فيه Sensitive Data في Logs؟
- هل فيه SQL Injection Protection؟
- هل فيه File Uploads؟
- هل فيه API Keys؟
- هل فيه Secrets محتاج تخزنها بأمان؟
- هل محتاج Audit Logging؟

## B. أفهم Security Flow الأول

هنفترض إننا بنستخدم JWT.

> **JWT Authentication Flow**
>
> **1. User Login** — Sends username and password
>
> **2. Authentication System** — Verifies credentials
>
> **3. Access Token Issued** — A signed JWT is returned to the client
>
> **4. Client Sends API Request** — `Authorization: Bearer eyJhbGci...`
>
> **5. Spring Security Filters** — Extracts and validates the token
>
> **6. Authorization** — Checks authentication and authorities
>
> **7. Controller → Service → Repository** — Request is allowed to continue

خلي بالك من نقطة مهمة:

الـ JWT مش هو اللي بيعمل Authentication لوحده.

فيه جهة مسؤولة عن إصدار الـ Token، وجهة مسؤولة عن التحقق منه.

ممكن يكونوا نفس التطبيق، وممكن يكون عندك Authentication Server منفصل.

## C. Security Dependencies

لو بتستخدم Spring Boot Maven Project، هتحتاج غالباً:

```xml
<!-- Spring Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- JWT Resource Server -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

Spring Boot هيتولى إدارة نسخ الـ Dependencies من خلال الـ Dependency Management.

الـ Resource Server Starter بيوفر دعم Bearer Tokens، ودعم JWT بيعتمد كمان على مكونات JOSE للتحقق من التوقيع وفك الـ Token.

**هنستخدم في الـ Template الجاي Stateless REST API بتستقبل JWT صادر من Authorization Server.**

يعني الـ Template هتكون مسؤولة عن حماية الـ APIs والتحقق من الـ JWT وتطبيق الـ Roles، لكن مش هتكون مسؤولة عن إنشاء Login System وإصدار Tokens بنفسها.

وده اختيار مقصود؛ لأن إصدار الـ Tokens محتاج قرارات إضافية عن طريقة التوقيع، وتخزين الـ Refresh Tokens، وإبطالها، وإدارة مفاتيح التشفير.

---

# 10. Security Template عملية لمشروع Spring Boot

هنقسمها لملفات صغيرة، وكل ملف ليه مسؤولية.

## Step 1: Security Folder Structure

```text
common/
    config/
        SecurityConfig.java
        CorsConfig.java

    security/
        CustomAuthenticationEntryPoint.java
        CustomAccessDeniedHandler.java
```

## Step 2: Configure the JWT Issuer

في `application.yml`:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${JWT_ISSUER_URI}
```

مثلاً الـ Environment Variable ده بيشير إلى الـ Identity Provider أو Authorization Server اللي بيصدر الـ JWTs.

لازم الـ `iss` Claim الموجودة داخل الـ Token تطابق الـ Issuer اللي أنت محدده.

لو أنت بتستخدم Authorization Server خارجي، هو اللي هيدير إصدار الـ Tokens والتحقق من هوية المستخدم.

## Step 3: SecurityConfig.java

ده أهم ملف.

```java
package com.example.ecommerce.common.config;

import com.example.ecommerce.common.security.CustomAccessDeniedHandler;
import com.example.ecommerce.common.security.CustomAuthenticationEntryPoint;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.http.HttpMethod;

import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.config.http.SessionCreationPolicy;

import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.oauth2.server.resource.authentication.JwtGrantedAuthoritiesConverter;

import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    private final CustomAuthenticationEntryPoint authenticationEntryPoint;
    private final CustomAccessDeniedHandler accessDeniedHandler;

    public SecurityConfig(
            CustomAuthenticationEntryPoint authenticationEntryPoint,
            CustomAccessDeniedHandler accessDeniedHandler
    ) {
        this.authenticationEntryPoint = authenticationEntryPoint;
        this.accessDeniedHandler = accessDeniedHandler;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http
    ) throws Exception {

        http

            // This configuration is for a stateless Bearer-token API.
            .csrf(csrf -> csrf.disable())

            // Enable CORS configuration.
            .cors(Customizer.withDefaults())

            // Do not create HTTP sessions for authentication.
            .sessionManagement(session ->
                session.sessionCreationPolicy(
                    SessionCreationPolicy.STATELESS
                )
            )

            // Define public and protected endpoints.
            .authorizeHttpRequests(auth -> auth

                // Public endpoints.
                .requestMatchers(
                    "/api/v1/auth/**",
                    "/swagger-ui/**",
                    "/v3/api-docs/**"
                ).permitAll()

                // Anyone can view products.
                .requestMatchers(
                    HttpMethod.GET,
                    "/api/v1/products/**"
                ).permitAll()

                // Only ADMIN can manage products.
                .requestMatchers(
                    HttpMethod.POST,
                    "/api/v1/products/**"
                ).hasRole("ADMIN")

                .requestMatchers(
                    HttpMethod.PUT,
                    "/api/v1/products/**"
                ).hasRole("ADMIN")

                .requestMatchers(
                    HttpMethod.PATCH,
                    "/api/v1/products/**"
                ).hasRole("ADMIN")

                .requestMatchers(
                    HttpMethod.DELETE,
                    "/api/v1/products/**"
                ).hasRole("ADMIN")

                // All remaining endpoints require authentication.
                .anyRequest().authenticated()
            )

            // Handle authentication and authorization failures.
            .exceptionHandling(exceptions -> exceptions

                .authenticationEntryPoint(
                    authenticationEntryPoint
                )

                .accessDeniedHandler(
                    accessDeniedHandler
                )
            )

            // Enable JWT Bearer Token authentication.
            .oauth2ResourceServer(oauth2 -> oauth2

                .jwt(jwt -> jwt

                    .jwtAuthenticationConverter(
                        jwtAuthenticationConverter()
                    )
                )

                .authenticationEntryPoint(
                    authenticationEntryPoint
                )

                .accessDeniedHandler(
                    accessDeniedHandler
                )
            );

        return http.build();
    }

    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {

        // Read roles from the "roles" claim inside the JWT.
        JwtGrantedAuthoritiesConverter authoritiesConverter =
                new JwtGrantedAuthoritiesConverter();

        authoritiesConverter.setAuthoritiesClaimName("roles");

        // Convert ADMIN into ROLE_ADMIN.
        authoritiesConverter.setAuthorityPrefix("ROLE_");

        JwtAuthenticationConverter converter =
                new JwtAuthenticationConverter();

        converter.setJwtGrantedAuthoritiesConverter(
                authoritiesConverter
        );

        return converter;
    }
}
```

### افهم اللي حصل هنا

**1. csrf().disable()**

عطلنا CSRF لأننا بنفترض إن الـ API بتستخدم Bearer Tokens في الـ Authorization Header ومش بتعتمد على Authentication Cookies يتم إرسالها تلقائياً.

متعملش Disable للـ CSRF بشكل عشوائي لو بتستخدم Cookie-Based Authentication أو Session-Based Authentication.

**2. STATELESS**

معناها إن السيرفر مش هيعتمد على HTTP Session عشان يحتفظ بحالة تسجيل الدخول.

كل Request محمي لازم ييجي معاه الـ Bearer Token.

**3. permitAll()**

معناها إن الـ Endpoint عام ومش محتاج Authentication.

**4. authenticated()**

معناها إن المستخدم لازم يكون عامل Authentication.

**5. hasRole("ADMIN")**

معناها إن المستخدم لازم يكون عنده Authority اسمها:

```text
ROLE_ADMIN
```

Spring بيضيف `ROLE_` تلقائياً لما تستخدم `hasRole("ADMIN")`.

**6. JwtAuthenticationConverter**

إحنا افترضنا إن الـ JWT بيحتوي على:

```json
{
  "sub": "user@example.com",
  "roles": [
    "ADMIN"
  ]
}
```

والـ Converter بيحول الـ Roles دي إلى Authorities يقدر Spring Security يستخدمها.

لو الـ Authorization Server عندك بيصدر الـ Roles باسم مختلف، لازم تعدل الـ Converter.

## Step 4: CustomAuthenticationEntryPoint.java

المسؤول عن التعامل مع حالة:

401 Unauthorized

مثلاً:

- مفيش Token.
- Token غير صالح.
- Token انتهت صلاحيته.

```java
package com.example.ecommerce.common.security;

import com.example.ecommerce.common.api.ApiResponse;
import com.fasterxml.jackson.databind.ObjectMapper;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;

import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;

import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class CustomAuthenticationEntryPoint
        implements AuthenticationEntryPoint {

    private final ObjectMapper objectMapper;

    public CustomAuthenticationEntryPoint(
            ObjectMapper objectMapper
    ) {
        this.objectMapper = objectMapper;
    }

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException authException
    ) throws IOException {

        response.setStatus(HttpStatus.UNAUTHORIZED.value());

        response.setContentType(MediaType.APPLICATION_JSON_VALUE);

        ApiResponse<Void> body = ApiResponse.error(
                "Authentication is required or the access token is invalid",
                request.getRequestURI()
        );

        objectMapper.writeValue(
                response.getOutputStream(),
                body
        );
    }
}
```

## Step 5: CustomAccessDeniedHandler.java

المسؤول عن حالة:

403 Forbidden

يعني المستخدم عامل Authentication، لكن مش عنده الصلاحية المطلوبة.

```java
package com.example.ecommerce.common.security;

import com.example.ecommerce.common.api.ApiResponse;
import com.fasterxml.jackson.databind.ObjectMapper;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;

import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;

import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class CustomAccessDeniedHandler
        implements AccessDeniedHandler {

    private final ObjectMapper objectMapper;

    public CustomAccessDeniedHandler(
            ObjectMapper objectMapper
    ) {
        this.objectMapper = objectMapper;
    }

    @Override
    public void handle(
            HttpServletRequest request,
            HttpServletResponse response,
            AccessDeniedException accessDeniedException
    ) throws IOException {

        response.setStatus(HttpStatus.FORBIDDEN.value());

        response.setContentType(MediaType.APPLICATION_JSON_VALUE);

        ApiResponse<Void> body = ApiResponse.error(
                "You do not have permission to access this resource",
                request.getRequestURI()
        );

        objectMapper.writeValue(
                response.getOutputStream(),
                body
        );
    }
}
```

ملحوظة: الـ Authentication وAuthorization Errors اللي بتحصل داخل Spring Security Filter Chain مش بالضرورة توصل للـ `GlobalExceptionHandler`، وعشان كده عملنا الملفين دول.

## Step 6: PasswordEncoder

لو تطبيقك نفسه مسؤول عن تسجيل المستخدمين والتحقق من كلمات المرور، محتاج Password Encoder.

اعمل ملف مثلاً `PasswordConfig.java`:

```java
package com.example.ecommerce.common.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
public class PasswordConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

استخدامه في Registration Service:

```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public void register(RegisterRequest request) {

        User user = new User();

        user.setEmail(request.email());

        // Never store the raw password.
        user.setPassword(
            passwordEncoder.encode(request.password())
        );

        userRepository.save(user);
    }
}
```

ولما تيجي تعمل Login في نظام بيعتمد على Username/Password:

```java
passwordEncoder.matches(
    rawPassword,
    storedPasswordHash
);
```

ده مثال على التحقق من الـ Password Hash، مش Login Flow كامل. في نظام JWT متكامل، بعد التحقق من بيانات الدخول لازم يكون فيه Token Issuer مسؤول عن إصدار Access Token، وإدارة Refresh Tokens لو موجودة.

## Step 7: Method-Level Security

ممكن تحط Security Rules على مستوى الـ Service أو Method نفسها.

مثلاً:

```java
@Service
public class ProductService {

    @PreAuthorize("hasRole('ADMIN')")
    public ProductResponse createProduct(
            CreateProductRequest request
    ) {
        // Business logic.
        return null;
    }

    @PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
    public void deleteProduct(Long id) {
        // Business logic.
    }
}
```

إحنا فعلنا:

```java
@EnableMethodSecurity
```

عشان نقدر نستخدم `@PreAuthorize`.

وده مفيد لما تكون عايز تحمي Business Operations نفسها، مش مجرد URLs.

لكن متعتمدش على Role Checks فقط في العمليات اللي محتاجة Ownership Checks.

## Step 8: CORS Configuration

CORS بتحدد الـ Origins اللي مسموح لها تعمل Requests للـ Backend من خلال Browser.

مثلاً لو الـ Frontend شغال على:

```text
http://localhost:3000
```

اعمل:

```java
package com.example.ecommerce.common.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.List;

@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {

        CorsConfiguration config = new CorsConfiguration();

        // Allow only your trusted frontend origins.
        config.setAllowedOrigins(
                List.of("http://localhost:3000")
        );

        config.setAllowedMethods(
                List.of(
                    "GET",
                    "POST",
                    "PUT",
                    "PATCH",
                    "DELETE",
                    "OPTIONS"
                )
        );

        config.setAllowedHeaders(
                List.of(
                    "Authorization",
                    "Content-Type"
                )
        );

        config.setAllowCredentials(false);

        UrlBasedCorsConfigurationSource source =
                new UrlBasedCorsConfigurationSource();

        source.registerCorsConfiguration("/**", config);

        return source;
    }
}
```

في Production حط الـ Frontend Origins الحقيقية، ومتستخدمش `*` مع Credentialed Requests.

## Step 9: Protect Individual Business Resources

خلينا نرجع لمثال Orders.

ممكن تعمل:

```java
@GetMapping("/{id}")
public ResponseEntity<ApiResponse<OrderResponse>> getOrder(
        @PathVariable Long id
) {
    // Get current authenticated user.
    // Verify that the order belongs to this user.
    // Return the order.
}
```

في Spring Security ممكن تستخدم `@AuthenticationPrincipal` لاستقبال الـ Principal من الـ Security Context.

مع JWT، ممكن تستخدم:

```java
@GetMapping("/me")
public ResponseEntity<?> getCurrentUser(
        @AuthenticationPrincipal Jwt jwt
) {

    String email = jwt.getSubject();

    // Load the current user using the subject.
    return ResponseEntity.ok(email);
}
```

لكن في المشاريع الحقيقية، متفترضش إن `sub` هو Email إلا لو ده متفق عليه في الـ Token Contract.

الأفضل يكون عندك Stable User ID كـ Subject.

## D. Security Checklist لأي مشروع

دي Checklist احتفظ بيها وراجعها مع كل مشروع:

### Security Review (`0/27`)

**1. Authentication**

- [ ] Registration and Login
- [ ] Token validation and expiration
- [ ] Refresh Token strategy, if required
- [ ] Logout / token revocation strategy
- [ ] Forgot and Reset Password
- [ ] Email verification, if required

**2. Password Security**

- [ ] Hash passwords using BCrypt or Argon2
- [ ] Never return password hashes in API responses
- [ ] Validate password strength
- [ ] Protect password reset tokens

**3. Authorization**

- [ ] Define roles and permissions
- [ ] Protect admin endpoints
- [ ] Protect customer endpoints
- [ ] Apply ownership checks
- [ ] Protect sensitive service methods

**4. API Protection**

- [ ] Configure CORS for trusted origins
- [ ] Choose CSRF policy based on authentication mechanism
- [ ] Use HTTPS in production
- [ ] Configure rate limiting where needed
- [ ] Validate request inputs
- [ ] Limit file upload size and allowed types

**5. Data and Operations**

- [ ] Do not expose secrets in logs
- [ ] Store secrets outside source code
- [ ] Protect sensitive personal data
- [ ] Configure audit logging for critical actions
- [ ] Test 401 and 403 responses
- [ ] Test access to another user's resources

> Reset checklist

---

# 11. إزاي أمشي في أي Feature من البداية للنهاية؟

عايزك تحفظ الـ Workflow ده؛ لأنه أهم حاجة تطبقها عملياً.

هنعتبر إنك هتعمل Feature اسمها `Create Order`.

## Feature Development Workflow

1. **Understand the Requirement**
   افهم الـ Feature والمشكلة اللي بتحلها.
2. **Define Use Cases**
   اكتب كل العمليات اللي المستخدم محتاج يعملها.
3. **Analyze Business Rules**
   حدد كل الشروط والقواعد اللي بتحكم العمليات.
4. **Design the Domain**
   حدد Entities وAttributes وRelationships وEnums.
5. **Design the API Contract**
   حدد Endpoints وHTTP Methods وRequest DTOs وResponse DTOs.
6. **Identify Exceptions**
   حدد حالات الفشل والـ HTTP Status المناسب لكل حالة.
7. **Define Security Rules**
   حدد مين يقدر ينفذ كل Operation وهل فيه Ownership Checks.
8. **Implement the Feature**
   Entity → Repository → DTO → Mapper → Service → Controller.
9. **Test the Feature**
   اختبر Success Cases وFailure Cases والـ Security.
10. **Document the Feature**
    وثّق الـ Endpoints والـ Business Rules والـ Expected Responses.

## مثال عملي: Create Order

تعالى نفكر فيها كأننا بنبنيها فعلاً.

**1. Requirement**

Customer يقدر يعمل Order من الـ Cart بتاعه.

**2. Questions**

- هل لازم يكون عامل Login؟
- هل لازم يكون عنده Cart؟
- هل الـ Cart لازم يكون فيه Products؟
- هل كل Products لازم تكون موجودة؟
- هل فيه Stock كافي؟
- هل السعر بيتحسب وقت إنشاء الطلب؟
- هل بنخصم الـ Stock فوراً؟
- هل بننشئ Payment تلقائياً؟
- هل يقدر يعمل Order من Cart تاني؟

**3. Domain**

```text
Order
OrderItem
Product
User
Address
Payment
```

**4. Business Rules**

```text
- User must be authenticated.
- Cart must not be empty.
- Every product must exist.
- Requested quantity must be available.
- Order total must be calculated by the backend.
- Order must belong to the current user.
```

**5. Endpoint**

```http
POST /api/v1/orders
```

ممكن الـ Request يكون:

```json
{
  "addressId": 5
}
```

ليه مش بنبعت Products والأسعار من الـ Frontend؟

لأن الـ Cart موجود بالفعل في السيستم، والـ Backend هو المسؤول عن تحديد المنتجات والكميات والأسعار الموثوقة.

**6. Service Flow**

```text
1. Get current authenticated user.
2. Load user's cart.
3. Check that cart is not empty.
4. Load products.
5. Validate product availability.
6. Calculate order total using server-side prices.
7. Create Order.
8. Create OrderItems.
9. Update stock.
10. Save Order.
11. Clear Cart.
12. Return OrderResponse.
```

كل الخطوات اللي بتغير بيانات لازم تتصمم داخل Transaction مناسبة، مع التفكير في مشاكل الـ Concurrency وحجز المخزون.

**7. Exceptions**

```text
CartNotFoundException
EmptyCartException
ProductNotFoundException
InsufficientStockException
AddressNotFoundException
```

**8. Response**

HTTP 201 Created.

```json
{
  "success": true,
  "message": "Order created successfully",
  "data": {
    "id": 100,
    "totalAmount": 1500.00,
    "status": "PENDING"
  }
}
```

كده أنت مش مجرد بتكتب Code، أنت بتصمم Feature كاملة.

---

# 12. إيه اللي أعمله قبل ما أبدأ أي مشروع جديد؟

أنا عايزك تعتمد على 4 ملفات Planning قبل كتابة الـ Features.

| File                  | محتواه                           |
| --------------------- | -------------------------------- |
| `PROJECT_OVERVIEW.md` | وصف المشروع والمستخدمين والأهداف |
| `PROJECT_FEATURES.md` | كل الـ Features والـ Use Cases   |
| `DATABASE_DESIGN.md`  | Entities وRelationships          |
| `API_DESIGN.md`       | Endpoints وMethods وDTOs         |

وممكن تضيف:

```text
ARCHITECTURE.md
SECURITY_DESIGN.md
EXCEPTION_MAPPING.md
```

مش لازم كل مشروع صغير يحتاج كل الملفات دي، لكن المشاريع الكبيرة هتستفيد منها جداً.

---

# 13. الخلاصة: الـ Mental Model اللي عايزك تتعود عليه

لما تستلم أي Project، متسألش نفسك:

«هعمل كام Entity؟»

اسأل نفسك بالترتيب:

1. **What problem am I solving?**
   المشروع بيحل مشكلة إيه؟
2. **Who are the actors?**
   مين المستخدمين اللي هيتعاملوا معاه؟
3. **What can they do?**
   إيه الـ Features والـ Use Cases؟
4. **What is the domain?**
   إيه الـ Entities والـ Relationships والـ Business Rules؟
5. **How should the system be structured?**
   إيه الـ Architecture والـ Layers والـ Packages؟
6. **How will clients communicate with the backend?**
   إيه الـ APIs والـ DTOs والـ HTTP Methods؟
7. **What can go wrong?**
   إيه الـ Exceptions وحالات الفشل؟
8. **Who is allowed to do what?**
   إيه الـ Authentication والـ Authorization Rules؟
9. **How will I verify the implementation?**
   إيه الـ Unit Tests والـ Integration Tests والـ Security Tests؟

---

# 14. خطة تدريب عملية أنصحك تطبقها

بدل ما تفضل تقرأ عن الموضوع نظرياً، اعمل مشروع E-commerce صغير وامشي بالمراحل دي:

## Your Spring Boot Project Roadmap

1. **Project Planning**
   اكتب الـ Overview والـ Actors والـ Features.
2. **Database Design**
   اعمل ERD وحدد Relationships والـ Constraints.
3. **Project Setup**
   جهز Dependencies والـ Packages والـ Common Classes.
4. **Authentication & Security**
   جهز Registration وLogin وJWT والتحقق من الصلاحيات.
5. **Product & Category**
   نفذ CRUD والبحث والـ Pagination.
6. **Shopping Cart**
   نفذ Add / Update / Remove / View Cart.
7. **Order Management**
   نفذ Create Order وCancel Order وOrder Status.
8. **Payment Integration**
   اربط Payment Provider وتعامل مع حالات الفشل.
9. **Testing & Documentation**
   اختبر المشروع ووثق الـ APIs.

## 3 مراجع رسمية مهمة

- [Spring Boot – Structuring Your Code](https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html?utm_source=chatgpt.com): عشان تفهم تنظيم الـ Packages.
- [Spring Security – OAuth2](https://docs.spring.io/spring-security/reference/servlet/oauth2/?utm_source=chatgpt.com): عشان تفهم Authentication وJWT وResource Server.
- [Spring Security – JWT Reference](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html?utm_source=chatgpt.com): عشان تفهم Token Validation والـ Authorities.

---

**آخر نصيحة عايز أسيبهالك:**

متخليش الـ AI يعملك المشروع كله وإنت بتتفرج.

لما تبدأ Feature جديدة، حاول بنفسك تجاوب على الأسئلة دي الأول، وبعدها استخدم الـ AI عشان تراجع التصميم بتاعك:

- هل الـ Entities صح؟
- هل الـ Relationships صح؟
- هل الـ Business Logic في مكانه؟
- هل الـ API Design مناسب؟
- هل نسيت Exceptions؟
- هل فيه Security Vulnerability؟
- هل فيه Edge Cases مش واخد بالك منها؟

كده هتستخدم الـ AI كـ Senior Developer بيراجع معاك تفكيرك، مش مجرد Code Generator.

**الهدف مش إنك تحفظ تعمل ProductController؛ الهدف إنك تعرف تصمم Product Feature كاملة من الصفر.**
