# شرح Bean Validation في Spring Boot من الصفر إلى الاحتراف

خلينا نشرح موضوع Bean Validation من البداية خالص، وهنفهم مش بس الـ Annotations بتعمل إيه، لكن كمان إمتى نستخدم كل واحدة، وليه بنستخدمها، وإزاي نطبقها في مشروع Spring Boot حقيقي.

هنمشي بالترتيب ده:

1. يعني إيه Validation وليه محتاجينه؟
2. يعني إيه Bean Validation؟
3. إزاي Spring Boot بيعمل Validation؟
4. أهم الـ Annotations مع أمثلة عملية.
5. الفرق بين Field Validation و Object Validation.
6. Custom Validation: إزاي تعمل Annotation بنفسك؟
7. Validation مع DTO و Controller.
8. إزاي نتعامل مع أخطاء الـ Validation ونرجع Response منظم؟
9. Best Practices وأخطاء شائعة.
10. مشروع عملي يجمع كل حاجة.

---

## 1. يعني إيه Validation أصلاً؟

تخيل إنك بتعمل مشروع E-commerce، وعندك User بيعمل Register.

الـ User مطلوب منه يدخل البيانات دي:

- Name
- Email
- Password
- Age
- Phone Number

السؤال: هل ينفع المستخدم يدخل أي بيانات وخلاص؟

طبعاً لأ!

ممكن يدخل:

```json
{
  "name": "",
  "email": "hello",
  "password": "123",
  "age": -5
}
```

كل البيانات دي فيها مشاكل:

| Field | المشكلة |
|---|---|
| name | فاضي |
| email | مش Email صحيح |
| password | ضعيف وقصير |
| age | قيمة سالبة |

إحنا محتاجين نتأكد إن البيانات اللي داخلة للتطبيق صحيحة قبل ما نستخدمها أو نخزنها في Database.

العملية دي اسمها **Validation**.

### طيب ليه مش نعمل Validation بإيدينا؟

ممكن نكتب كود زي ده:

```java
if (user.getName() == null || user.getName().isBlank()) {
    throw new RuntimeException("Name is required");
}

if (!user.getEmail().contains("@")) {
    throw new RuntimeException("Invalid email");
}

if (user.getAge() < 18) {
    throw new RuntimeException("Age must be at least 18");
}
```

الكود ده شغال، لكن تخيل إن عندك 30 Field وكل واحد له شروط مختلفة!

هتلاقي نفسك بتكرر نفس الكود في أماكن كتير، والـ Controllers والـ Services هيبقوا مليانين Validation Logic.

عشان كده ظهر مفهوم Bean Validation.

---

## 2. يعني إيه Bean Validation؟

Bean Validation هو Standard في Java بيسمحلك تحدد قواعد وشروط على البيانات باستخدام Annotations.

بدل ما تكتب:

```java
if (user.getEmail() == null) {
    throw new RuntimeException("Email is required");
}
```

تقدر تكتب:

```java
@NotNull
private String email;
```

وبدل ما تكتب كود تتأكد إن السن أكبر من 18:

```java
@Min(18)
private Integer age;
```

ببساطة:

> **Bean Validation = مجموعة من القواعد اللي بتحدد إيه البيانات المقبولة وإيه البيانات المرفوضة.**

من أشهر الـ Annotations اللي هنستخدمها:

- `@NotNull`
- `@NotEmpty`
- `@NotBlank`
- `@Size`
- `@Min`
- `@Max`
- `@Email`
- `@Pattern`
- `@Positive`
- `@PositiveOrZero`
- `@Past`
- `@Future`
- `@AssertTrue`
- `@Valid`
- `@NotNull` مع الـ Objects والـ Collections.

### مين المسؤول عن تنفيذ الـ Validation؟

هنا فيه 3 أطراف مهمين:

**Bean Validation API**
- بتحدد الـ Standard والـ Annotations والقواعد.

**Hibernate Validator**
- Implementation بتنّفذ قواعد الـ Validation فعلياً.

**Spring Boot**
- بيربط الـ Validator بالـ Controllers وبيشغل الـ Validation في المكان المناسب.

يعني:

- Bean Validation: بيحدد القواعد.
- Hibernate Validator: بينفذ القواعد.
- Spring: بيسهّل استخدام الـ Validation داخل التطبيق.

---

## 3. إزاي نجهز Bean Validation في Spring Boot؟

لو بتستخدم Maven، أضف Dependency دي:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

الـ Starter ده بيوفر التكامل مع Bean Validation والـ Hibernate Validator.

بعد كده تقدر تستخدم الـ Annotations مباشرة.

> **ملحوظة:** لو بتستخدم Spring Boot 3 أو أحدث، الـ Imports بتكون من `jakarta.validation` مش `javax.validation`.

مثلاً:

```java
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.Size;
```

---

## 4. أهم Bean Validation Annotations

هنقسم الـ Annotations حسب وظيفتها عشان الموضوع يبقى منظم وسهل.

### أول مجموعة: Annotations خاصة بالـ Null والحقول الفاضية

دي من أهم الحاجات اللي لازم تفهم الفرق بينها كويس جداً.

#### 4.1 `@NotNull`

معناها إن القيمة مينفعش تكون `null`.

مثال:

```java
public class UserRequest {

    @NotNull
    private String name;

}
```

القيم دي:

| Value | Valid? |
|---|---|
| `null` | Invalid |
| `""` | Valid |
| `"Ahmed"` | Valid |
| `"   "` | Valid |

خد بالك: `@NotNull` مش بتمنع الـ Empty String ولا الـ Spaces.

يعني لو المستخدم بعت:

```json
{
  "name": ""
}
```

الـ Validation هتعدي عادي!

**إمتى أستخدمها؟**

لما يكون المطلوب إن القيمة نفسها لازم تكون موجودة، بغض النظر عن محتواها.

مثلاً:

```java
@NotNull
private Integer age;
```

هنا السن لازم يكون له قيمة، لكن لسه معندناش شرط إنه موجب.

#### 4.2 `@NotEmpty`

معناها إن القيمة:

- مش `null`.
- ومش فاضية.

بتشتغل مع:

- String
- Collections
- Maps
- Arrays

مثال:

```java
public class UserRequest {

    @NotEmpty
    private String username;

}
```

النتائج:

| Value | Valid? |
|---|---|
| `null` | Invalid |
| `""` | Invalid |
| `"Ahmed"` | Valid |
| `"   "` | Valid |

لاحظ إن الـ Spaces لسه مقبولة.

مثال مع List:

```java
@NotEmpty
private List<String> roles;
```

- `null` → Invalid.
- `[ ]` → Invalid.
- `["USER"]` → Valid.

لكن خد بالك: `@NotEmpty` مش بتفحص العناصر اللي جوه الـ List نفسها.

يعني ده ممكن يعدي:

```json
{
  "roles": ["", "USER"]
}
```

لو عايز تفحص العناصر، هنشوف إزاي بعد شوية.

#### 4.3 `@NotBlank`

دي مهمة جداً مع الـ Strings.

معناها:

- القيمة مش `null`.
- ولازم تحتوي على حرف واحد على الأقل مش Whitespace.

مثال:

```java
public class UserRequest {

    @NotBlank
    private String name;

}
```

النتائج:

| Value | Valid? |
|---|---|
| `null` | Invalid |
| `""` | Invalid |
| `"   "` | Invalid |
| `"Ahmed"` | Valid |
| `" Ahmed "` | Valid |

#### الفرق بين الثلاثة

خلي الجدول ده في دماغك:

| Annotation | Null | Empty | Spaces |
|---|---|---|---|
| `@NotNull` | رفض | قبول | قبول |
| `@NotEmpty` | رفض | رفض | قبول |
| `@NotBlank` | رفض | رفض | رفض |

**أستخدم إيه في المشاريع؟**

في الغالب:

```java
@NotBlank
private String name;

@NotBlank
private String username;

@NotNull
private Integer age;

@NotEmpty
private List<String> roles;
```

### المجموعة الثانية: Annotations الخاصة بالطول والحجم

#### 4.4 `@Size`

بتحدد أقل وأكبر حجم مسموح للقيمة.

مثال:

```java
@Size(min = 3, max = 20)
private String username;
```

معناها إن الـ Username لازم يكون طوله من 3 إلى 20 حرف.

| Value | Valid? |
|---|---|
| `"Al"` | Invalid |
| `"Ali"` | Valid |
| `"Ahmed123"` | Valid |
| String أطول من 20 حرف | Invalid |

ممكن تستخدمها مع List:

```java
@Size(min = 1, max = 5)
private List<String> roles;
```

يعني عدد الـ Roles لازم يكون من 1 إلى 5.

**مهم جداً:** `@Size` لوحدها بتسمح بـ `null`.

مثلاً:

```java
@Size(min = 3, max = 20)
private String username;
```

لو المستخدم بعت `null`، الـ Validation مش هترفضه بسبب `@Size`.

لو عايز تمنع `null` كمان:

```java
@NotBlank
@Size(min = 3, max = 20)
private String username;
```

#### 4.5 `@Length`

دي Hibernate Validator Annotation مش من Jakarta Bean Validation Standard.

```java
@Length(min = 3, max = 20)
private String username;
```

بتحدد طول الـ String.

الفرق بينها وبين `@Size`:

- `@Size`: Standard، وتشتغل مع Strings وCollections وMaps وArrays.
- `@Length`: خاصة بـ Hibernate Validator، ومخصصة للـ CharSequence.

في المشاريع، غالباً استخدم `@Size` عشان تفضل ملتزم بالـ Standard.

### المجموعة الثالثة: Annotations الخاصة بالأرقام

#### 4.6 `@Min`

بتحدد أقل قيمة رقمية مسموح بيها.

```java
@Min(18)
private Integer age;
```

معناها إن السن لازم يكون 18 أو أكتر.

| Age | Valid? |
|---|---|
| 15 | Invalid |
| 17 | Invalid |
| 18 | Valid |
| 25 | Valid |

`@Min` بتسمح بـ `null`، فلو عايز تمنعه:

```java
@NotNull
@Min(18)
private Integer age;
```

#### 4.7 `@Max`

عكس `@Min`، بتحدد أكبر قيمة.

```java
@Max(100)
private Integer age;
```

معناها إن السن مينفعش يزيد عن 100.

ممكن تجمع الاتنين:

```java
@NotNull
@Min(18)
@Max(100)
private Integer age;
```

كده السن لازم يكون بين 18 و100.

#### 4.8 `@DecimalMin`

دي زي `@Min`، لكن بتدعم القيم العشرية.

```java
@DecimalMin("100.50")
private BigDecimal salary;
```

معناها إن المرتب لازم يكون أكبر من أو يساوي 100.50.

لو كتبت:

```java
@DecimalMin(
    value = "100.50",
    inclusive = false
)
private BigDecimal salary;
```

كده لازم يكون أكبر من 100.50، مش مساوي ليها.

| Salary | Valid? |
|---|---|
| 100.00 | Invalid |
| 100.50 | Invalid |
| 100.51 | Valid |

#### 4.9 `@DecimalMax`

بتحدد الحد الأقصى للقيمة العشرية.

```java
@DecimalMax("10000.00")
private BigDecimal salary;
```

ولو عايز القيمة تكون أقل من الحد فقط:

```java
@DecimalMax(
    value = "10000.00",
    inclusive = false
)
private BigDecimal salary;
```

#### 4.10 `@Positive`

بتتأكد إن الرقم موجب، يعني أكبر من صفر.

```java
@Positive
private BigDecimal price;
```

| Value | Valid? |
|---|---|
| -10 | Invalid |
| 0 | Invalid |
| 10 | Valid |

بتسمح بـ `null`.

#### 4.11 `@PositiveOrZero`

بتسمح بالصفر والأرقام الموجبة.

```java
@PositiveOrZero
private Integer quantity;
```

| Value | Valid? |
|---|---|
| -1 | Invalid |
| 0 | Valid |
| 1 | Valid |

#### 4.12 `@Negative`

بتتأكد إن الرقم أقل من صفر.

```java
@Negative
private Integer temperature;
```

- `-5` → Valid.
- `0` → Invalid.
- `5` → Invalid.

#### 4.13 `@NegativeOrZero`

بتسمح بالأرقام السالبة والصفر.

```java
@NegativeOrZero
private Integer balanceAdjustment;
```

#### 4.14 `@Digits`

دي بتتحكم في عدد الأرقام قبل وبعد العلامة العشرية.

```java
@Digits(
    integer = 5,
    fraction = 2
)
private BigDecimal price;
```

معناها:

- أقصى عدد أرقام قبل العلامة العشرية = 5.
- أقصى عدد أرقام بعد العلامة العشرية = 2.

أمثلة:

| Value | Valid? |
|---|---|
| 123.45 | Valid |
| 12345.99 | Valid |
| 123456.78 | Invalid |
| 123.456 | Invalid |

مفيدة جداً مع أسعار المنتجات والمبالغ المالية.

### المجموعة الرابعة: Annotations الخاصة بالـ Email والـ Strings

#### 4.15 `@Email`

بتتحقق إن القيمة شكلها Email صحيح.

```java
@Email
private String email;
```

أمثلة:

| Email | Valid? |
|---|---|
| ahmed@gmail.com | Valid |
| user@example.com | Valid |
| hello | Invalid |
| user@ | Invalid |

**مهم:** `@Email` مش بتتأكد إن الإيميل موجود فعلاً أو إن المستخدم يملكه. هي بتتحقق من الشكل فقط.

كمان `@Email` بتسمح بـ `null`، فالأفضل:

```java
@NotBlank
@Email
private String email;
```

#### 4.16 `@Pattern`

دي من أقوى الـ Annotations لأنها بتسمحلك تكتب Regular Expression وتتحكم في شكل البيانات.

مثلاً عايز الـ Username يحتوي على حروف إنجليزية وأرقام فقط:

```java
@Pattern(regexp = "^[a-zA-Z0-9]+$")
private String username;
```

أمثلة:

- `Ahmed123` → Valid.
- `ahmed` → Valid.
- `ahmed_123` → Invalid.
- `ahmed@123` → Invalid.

مثال تاني: عايز Password يحتوي على حروف وأرقام على الأقل:

```java
@Pattern(
    regexp = "^(?=.*[A-Za-z])(?=.*\\d).+$"
)
private String password;
```

مثال على رقم مصري بالشكل الشائع:

```java
@Pattern(regexp = "^01[0125][0-9]{8}$")
private String phone;
```

الـ Regex هنا بيتأكد من إن الرقم 11 رقم، وبيبدأ بصيغة من الصيغ الشائعة لأرقام الموبايل المصرية.

لكن خليك عارف إن `@Pattern` بتسمح بـ `null`، ومش بتعمل Trim للمسافات.

### المجموعة الخامسة: Annotations الخاصة بالتواريخ

مهمة جداً لما تعمل Booking System أو E-commerce أو أي مشروع فيه مواعيد.

#### 4.17 `@Past`

بتتأكد إن التاريخ في الماضي.

```java
@Past
private LocalDate birthDate;
```

مثلاً:

- 2000-01-01 → Valid.
- تاريخ امبارح → Valid.
- تاريخ بكرة → Invalid.

#### 4.18 `@PastOrPresent`

بتسمح بتاريخ في الماضي أو النهارده.

```java
@PastOrPresent
private LocalDate createdDate;
```

مفيدة لما يكون التاريخ مينفعش يكون في المستقبل.

#### 4.19 `@Future`

بتتأكد إن التاريخ في المستقبل.

```java
@Future
private LocalDate appointmentDate;
```

مثلاً:

- تاريخ امبارح → Invalid.
- النهارده → Invalid.
- تاريخ بكرة → Valid.

#### 4.20 `@FutureOrPresent`

بتسمح بتاريخ في المستقبل أو النهارده.

```java
@FutureOrPresent
private LocalDate bookingDate;
```

كل الـ Annotations الخاصة بالتواريخ دي بتسمح بـ `null`.

لو التاريخ مطلوب:

```java
@NotNull
@Future
private LocalDate appointmentDate;
```

### المجموعة السادسة: Boolean Validation

#### 4.21 `@AssertTrue`

بتتأكد إن القيمة `true`.

```java
@AssertTrue
private boolean acceptedTerms;
```

لو المستخدم مش وافق على الشروط، الطلب هيترفض.

مثال JSON:

```json
{
  "acceptedTerms": false
}
```

هيفشل الـ Validation.

#### 4.22 `@AssertFalse`

عكس `@AssertTrue`.

```java
@AssertFalse
private boolean blocked;
```

معناها إن القيمة لازم تكون `false`.

ممكن تستخدمها لو عندك شرط معين المفروض يكون غير مفعّل في الطلب.

---

## 5. ملخص كل الـ Annotations المهمة

الجدول ده تقدر ترجعله بعدين كمرجع سريع.

| Annotation | وظيفتها |
|---|---|
| `@NotNull` | تمنع null |
| `@NotEmpty` | تمنع null والـ Empty |
| `@NotBlank` | تمنع null والـ Empty والـ Spaces |
| `@Size` | تحدد الطول أو الحجم |
| `@Min` | أقل قيمة صحيحة |
| `@Max` | أكبر قيمة صحيحة |
| `@DecimalMin` | أقل قيمة عشرية |
| `@DecimalMax` | أكبر قيمة عشرية |
| `@Positive` | أكبر من صفر |
| `@PositiveOrZero` | أكبر من أو يساوي صفر |
| `@Negative` | أقل من صفر |
| `@NegativeOrZero` | أقل من أو يساوي صفر |
| `@Digits` | عدد الأرقام الصحيحة والعشرية |
| `@Email` | شكل Email صحيح |
| `@Pattern` | مطابقة Regex |
| `@Past` | تاريخ في الماضي |
| `@PastOrPresent` | تاريخ ماضي أو حالي |
| `@Future` | تاريخ في المستقبل |
| `@FutureOrPresent` | تاريخ حالي أو مستقبل |
| `@AssertTrue` | القيمة لازم true |
| `@AssertFalse` | القيمة لازم false |

كل الـ Built-in Constraints دي جزء من Jakarta Validation، باستثناء `@Length` اللي ذكرناها كإضافة خاصة بـ Hibernate Validator.

---

## 6. أهم Annotation في Spring: `@Valid`

لحد دلوقتي إحنا عرفنا إزاي نحط Validation Rules على Fields.

لكن السؤال المهم:

> إمتى الـ Validation دي بتتنفذ؟

خلينا نعمل مثال.

عندنا DTO:

```java
public class RegisterRequest {

    @NotBlank
    private String name;

    @NotBlank
    @Email
    private String email;

    @NotBlank
    @Size(min = 8)
    private String password;

}
```

وعندنا Controller:

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @PostMapping("/register")
    public String register(
            @RequestBody RegisterRequest request
    ) {

        return "User Registered Successfully";
    }
}
```

هل مجرد إننا كتبنا `@NotBlank` و`@Email` معناه إنهم هيتنفذوا؟

لأ، محتاجين نشغل الـ Validation على الـ Request Body.

هنعمل كده:

```java
@PostMapping("/register")
public String register(
        @Valid @RequestBody RegisterRequest request
) {

    return "User Registered Successfully";
}
```

لاحظ:

```java
@Valid
```

دي بتقول لـ Spring إنه يعمل Validation للـ Object اللي داخل.

### الـ Flow بيحصل إزاي؟

```text
Client
  ↓
بيبعت POST Request
  ↓
Spring Controller
  ↓
يستقبل Request Body
  ↓
@Valid
  ↓
يطلب تنفيذ الـ Validation
  ↓
  ├── Valid   → يكمل للـ Controller Method
  └── Invalid → يرمي Exception قبل تنفيذ الـ Method
```

يعني لو البيانات صحيحة، الـ Method هتشتغل.

لو البيانات غلط، Spring مش هيدخل ينفذ الـ Method، وهيطلع Exception اسمه غالباً:

```text
MethodArgumentNotValidException
```

وده هنمسكه بعد شوية في Global Exception Handler.

---

## 7. الفرق بين `@Valid` و `@Validated`

الاتنين بيستخدموا في تشغيل الـ Validation، لكن بينهم اختلاف مهم.

### `@Valid`

دي من Jakarta Validation.

```java
public ResponseEntity<?> register(
        @Valid @RequestBody RegisterRequest request
) {
    // ...
}
```

بتعمل Validation للـ Object، وكمان بتسمح بالـ Cascaded Validation للـ Objects اللي جواه.

### `@Validated`

دي من Spring Framework.

```java
import org.springframework.validation.annotation.Validated;
```

بتدعم حاجات إضافية زي Validation Groups، وكمان ممكن تستخدمها على مستوى Class لتفعيل Method Validation مع إعداد Spring المناسب.

مثال:

```java
@Validated
@Service
public class UserService {

    public void createUser(
            @NotBlank String username
    ) {
        // ...
    }
}
```

هنا Spring ممكن يتحقق من الـ Method Parameter قبل تنفيذ الميثود، بشرط توافر Method Validation infrastructure والـ Method تكون داخلة من خلال Spring Proxy.

الفرق باختصار:

| `@Valid` | `@Validated` |
|---|---|
| Jakarta Standard | Spring Annotation |
| تعمل Cascaded Validation | تعمل Cascaded Validation |
| لا تحدد Groups بنفسها | تدعم تحديد Validation Groups |
| شائعة جداً مع DTOs | مفيدة مع Spring Services وGroups |

في الـ Controller غالباً هتستخدم `@Valid`، وفي الحالات اللي محتاجة Groups أو Method Validation هتستفيد من `@Validated`.

---

## 8. Nested Validation و Collections

دي من أهم الحاجات اللي بتفرق بين شخص فاهم Bean Validation وشخص حافظ الـ Annotations بس.

تخيل عندك Order، والـ Order جواه Customer، والـ Customer جواه Address.

```java
public class OrderRequest {

    private CustomerRequest customer;

}
```

```java
public class CustomerRequest {

    private AddressRequest address;

}
```

```java
public class AddressRequest {

    @NotBlank
    private String city;

    @NotBlank
    private String street;

}
```

السؤال: لو عملت `@Valid` على الـ Order، هل الـ Validation هتوصل تلقائياً للـ Address؟

لازم تحدد الـ Cascaded Validation باستخدام `@Valid` على الـ Object اللي عايز تدخل تفحصه.

```java
public class OrderRequest {

    @Valid
    @NotNull
    private CustomerRequest customer;

}
```

```java
public class CustomerRequest {

    @Valid
    @NotNull
    private AddressRequest address;

}
```

كده لما تعمل:

```java
@Valid @RequestBody OrderRequest request
```

الـ Validation هتمشي بالشكل ده:

```text
OrderRequest
  ↓
@Valid customer
  ↓
CustomerRequest
  ↓
@Valid address
  ↓
AddressRequest
  ↓
يفحص city و street
```

الفكرة إن `@Valid` مش بتفرض إن الـ Object يكون موجود. عشان كده جمعناها مع `@NotNull`.

### 8.1 Validation على List من Strings

افترض إن عندك Request فيه مجموعة Emails:

```java
public class UserRequest {

    private List<String> emails;

}
```

وعايز:

1. الـ List نفسها تكون موجودة.
2. متكونش فاضية.
3. كل Email جواها يكون صحيح.

تكتب:

```java
public class UserRequest {

    @NotEmpty
    private List<@NotBlank @Email String> emails;

}
```

لاحظ مكان الـ Annotations:

```java
List<@NotBlank @Email String>
```

إحنا هنا بنعمل Validation لكل عنصر داخل الـ List، مش على الـ List نفسها.

مثال صحيح:

```json
{
  "emails": [
    "ahmed@gmail.com",
    "mohamed@yahoo.com"
  ]
}
```

مثال غلط:

```json
{
  "emails": [
    "ahmed@gmail.com",
    "",
    "hello"
  ]
}
```

الـ Validation هترفض العنصر الفاضي والإيميل غير الصحيح.

### 8.2 Validation على List من Objects

مثلاً عندك Order بيحتوي على Products.

```java
public class OrderRequest {

    @NotEmpty
    private List<@Valid ProductRequest> products;

}
```

والـ ProductRequest:

```java
public class ProductRequest {

    @NotNull
    @Positive
    private Long productId;

    @NotNull
    @Positive
    private Integer quantity;

}
```

كده:

- الـ List لازم تكون موجودة ومش فاضية.
- كل Product داخلها هيتعمله Validation.
- الـ Product ID لازم يكون موجب.
- الـ Quantity لازم تكون موجبة.

مثال:

```json
{
  "products": [
    {
      "productId": 1,
      "quantity": 2
    },
    {
      "productId": -5,
      "quantity": 0
    }
  ]
}
```

الـ Request هتفشل بسبب بيانات المنتج التاني.

### 8.3 Validation على Map

تقدر تعمل Validation على الـ Keys والـ Values:

```java
private Map<
    @NotBlank String,
    @NotBlank String
> attributes;
```

مثلاً:

- Key مينفعش يكون فاضي.
- Value مينفعش تكون فاضية.

ولو الـ Value عبارة عن Object:

```java
private Map<String, @Valid AddressRequest> addresses;
```

دي ميزة مهمة في Jakarta Validation: إنك تقدر تحط Constraints على عناصر الـ Generic Types نفسها.

---

## 9. Custom Validation

لحد دلوقتي إحنا استخدمنا Annotations جاهزة.

لكن تخيل عندك Requirement في المشروع:

الـ Password لازم يحتوي على حرف Capital، وحرف Small، ورقم، وSpecial Character.

ممكن نعملها بـ `@Pattern`، لكن لو الـ Business Rule معقدة أو محتاجة إعادة استخدام في أماكن كتير، الأفضل تعمل Custom Annotation.

خلينا نعمل مثال عملي اسمه:

```java
@StrongPassword
```

هنحتاج 3 خطوات.

### الخطوة الأولى: إنشاء Annotation

أنشئ Package:

```text
validation/
    StrongPassword.java
```

الكود:

```java
package com.example.demo.validation;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.*;

@Documented
@Constraint(
    validatedBy = StrongPasswordValidator.class
)
@Target({
    ElementType.FIELD,
    ElementType.PARAMETER
})
@Retention(RetentionPolicy.RUNTIME)
public @interface StrongPassword {

    String message() default
            "Password must be strong";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

خلينا نفهم الأجزاء المهمة.

**`@Constraint`**

بتقول إن الـ Annotation دي عبارة عن Validation Constraint، وإن المسؤول عن تنفيذها هو:

```text
StrongPasswordValidator.class
```

**`message()`**

رسالة الخطأ اللي هتظهر لو الـ Validation فشلت.

**`groups()` و `payload()`**

جزء من الـ Bean Validation Constraint Contract، وهنسيبهم بالقيم الافتراضية في أغلب الحالات.

**`@Target`**

بتحدد الأماكن اللي ينفع تحط فيها الـ Annotation.

**`@Retention(RUNTIME)`**

بتخلي الـ Annotation موجودة وقت التشغيل، عشان الـ Validator يقدر يقرأها.

### الخطوة الثانية: إنشاء Validator Class

أنشئ:

```text
StrongPasswordValidator.java
```

```java
package com.example.demo.validation;

import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class StrongPasswordValidator
        implements ConstraintValidator<
            StrongPassword,
            String
        > {

    @Override
    public boolean isValid(
            String password,
            ConstraintValidatorContext context
    ) {

        // Null is handled by @NotBlank separately.
        if (password == null) {
            return true;
        }

        // Check for at least one uppercase letter.
        boolean hasUppercase =
                password.matches(".*[A-Z].*");

        // Check for at least one lowercase letter.
        boolean hasLowercase =
                password.matches(".*[a-z].*");

        // Check for at least one digit.
        boolean hasDigit =
                password.matches(".*\\d.*");

        // Check for at least one special character.
        boolean hasSpecialCharacter =
                password.matches(".*[^a-zA-Z0-9].*");

        // Check for minimum length.
        boolean hasMinimumLength =
                password.length() >= 8;

        // Password is valid only if all conditions are true.
        return hasUppercase
                && hasLowercase
                && hasDigit
                && hasSpecialCharacter
                && hasMinimumLength;
    }
}
```

الجزء الأهم هنا:

```java
implements ConstraintValidator<StrongPassword, String>
```

معناه:

- الـ Annotation اللي بننفذها هي `StrongPassword`.
- نوع البيانات اللي هنتحقق منه هو `String`.

والميثود دي:

```java
public boolean isValid(...)
```

هي اللي فيها منطق الـ Validation:

- `true` معناها Valid.
- `false` معناها Invalid.

لاحظ إننا رجعنا `true` لو القيمة `null`، لأن مسؤولية منع الـ Null موجودة في `@NotBlank`. دي ممارسة مهمة عشان تفضل كل Constraint مسؤولة عن قاعدة واحدة.

### الخطوة الثالثة: استخدام الـ Custom Annotation

```java
public class RegisterRequest {

    @NotBlank
    @StrongPassword
    private String password;

}
```

كده تقدر تستخدم نفس الـ Annotation في أي DTO تاني.

مثال:

```java
public class ChangePasswordRequest {

    @NotBlank
    @StrongPassword
    private String newPassword;

}
```

### النتيجة

| Password | Result |
|---|---|
| `hello123` | Invalid |
| `HELLO123!` | Invalid |
| `Hello123!` | Valid |
| `Hi1!` | Invalid |

> **معلومة مهمة:** في تطبيقات حقيقية، متخزنش الـ Password كنص عادي. لازم تعمل Hash باستخدام Password Encoder زي BCrypt قبل تخزينه.

---

## 10. Class-Level Validation

لحد دلوقتي كل الـ Annotations كانت على Field معين.

لكن فيه Business Rules محتاجة تقارن بين أكتر من Field.

مثال:

عندك Registration Request فيه:

- password
- confirmPassword

والشرط:

لازم الـ Password يساوي Confirm Password.

هل فيه Annotation جاهزة بتعمل المقارنة دي؟

لأ، هنا نحتاج Class-Level Custom Validation.

### الخطوة الأولى: Annotation

```java
@Documented
@Constraint(validatedBy = PasswordMatchValidator.class)
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface PasswordMatch {

    String message() default "Passwords do not match";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

لاحظ:

```java
@Target(ElementType.TYPE)
```

معناها إن الـ Annotation هتتحط على Class كاملة، مش Field.

### الخطوة الثانية: Validator

```java
public class PasswordMatchValidator
        implements ConstraintValidator<
            PasswordMatch,
            RegisterRequest
        > {

    @Override
    public boolean isValid(
            RegisterRequest request,
            ConstraintValidatorContext context
    ) {

        if (request == null) {
            return true;
        }

        return Objects.equals(
                request.getPassword(),
                request.getConfirmPassword()
        );
    }
}
```

لاحظ إننا استبدلنا `String` بـ `RegisterRequest` لأننا بنفحص الـ Object كله.

### الخطوة الثالثة: استخدام Annotation

```java
@PasswordMatch
public class RegisterRequest {

    @NotBlank
    @StrongPassword
    private String password;

    @NotBlank
    private String confirmPassword;

    // Getters and setters
}
```

كده الـ Validation هتقارن بين الاتنين.

**إمتى تستخدم Class-Level Validation؟**

لما يكون عندك شرط بيحتاج أكتر من Field، زي:

- Password و Confirm Password.
- Start Date لازم تكون قبل End Date.
- Discount Price لازم تكون أقل من Original Price.
- Minimum Age يعتمد على نوع الحساب.

---

## 11. Validation Groups

دي Feature مهمة لما نفس الـ DTO بيتستخدم في أكتر من عملية.

تخيل عندك User:

في عملية Create:

- Email مطلوب.
- Password مطلوب.

في عملية Update:

- Email مطلوب.
- Password اختياري.

لو استخدمت نفس الـ Constraints بشكل عادي، هتواجه مشكلة إن الـ Password هيبقى مطلوب في الحالتين.

الحل: Validation Groups.

### الخطوة الأولى: إنشاء Groups

```java
public interface OnCreate {
}

public interface OnUpdate {
}
```

دي Interfaces فاضية، بنستخدمها كعلامات لتصنيف الـ Validation Rules.

### الخطوة الثانية: تحديد الـ Group لكل Constraint

```java
public class UserRequest {

    @NotBlank(groups = {
        OnCreate.class,
        OnUpdate.class
    })
    private String email;

    @NotBlank(groups = OnCreate.class)
    @Size(min = 8, groups = OnCreate.class)
    private String password;

}
```

لاحظ:

- Email مطلوب في Create و Update.
- Password مطلوب في Create فقط.
- Password مش عليه Validation في Update، إلا لو شغلت Constraints تانية عليه.

### الخطوة الثالثة: تشغيل Group معينة

في Controller:

```java
@PostMapping
public String create(
        @Validated(OnCreate.class)
        @RequestBody UserRequest request
) {
    return "Created";
}
```

```java
@PutMapping
public String update(
        @Validated(OnUpdate.class)
        @RequestBody UserRequest request
) {
    return "Updated";
}
```

كده كل عملية بتشغل مجموعة القواعد المناسبة ليها.

> **مهم:** لما تحدد Group صراحةً، الـ Default Group مش بتشتغل تلقائياً معاها. لو محتاج تشغل الاتنين، ضيف `Default.class` للمجموعات المطلوبة.

---

## 12. التعامل مع Validation Errors

دي من أهم خطوات تطبيق Bean Validation في أي REST API.

لما المستخدم يبعت بيانات غلط، Spring بيرمي Exception.

إحنا مش عايزين نرجع Error بشكل عشوائي، عايزين نرجع Response منظم يوضح:

- إيه الحقل اللي فيه مشكلة؟
- إيه رسالة الخطأ؟
- إيه الـ Status Code؟

خلينا نشوف مثال.

المستخدم بعت:

```json
{
  "name": "",
  "email": "hello",
  "password": "123"
}
```

ممكن نرجعله Response بالشكل ده:

```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": {
    "name": "Name is required",
    "email": "Invalid email address",
    "password": "Password must be at least 8 characters"
  }
}
```

### 12.1 إنشاء Error Response DTO

```java
public class ValidationErrorResponse {

    private int status;

    private String message;

    private Map<String, String> errors;

    public ValidationErrorResponse(
            int status,
            String message,
            Map<String, String> errors
    ) {
        this.status = status;
        this.message = message;
        this.errors = errors;
    }

    // Getters
}
```

### 12.2 إنشاء Global Exception Handler

هنستخدم:

```java
@RestControllerAdvice
```

دي Annotation بتخلي الكلاس مسؤول عن التعامل مع Exceptions اللي بتحصل في الـ Controllers.

الكود:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidationErrors(
            MethodArgumentNotValidException ex
    ) {

        // Create a map to store field errors.
        Map<String, String> errors = new HashMap<>();

        // Get all validation errors.
        ex.getBindingResult()
                .getFieldErrors()
                .forEach(error -> {

                    // Get the field name.
                    String fieldName = error.getField();

                    // Get the validation error message.
                    String errorMessage = error.getDefaultMessage();

                    // Store the error.
                    errors.put(fieldName, errorMessage);
                });

        // Create the error response.
        ValidationErrorResponse response =
                new ValidationErrorResponse(
                        400,
                        "Validation failed",
                        errors
                );

        // Return HTTP 400 Bad Request.
        return ResponseEntity
                .badRequest()
                .body(response);
    }
}
```

خلينا نفهم الـ Flow:

1. المستخدم يبعت Request.
2. Spring يعمل Validation.
3. يلاقي إن فيه Field غلط.
4. يرمي `MethodArgumentNotValidException`.
5. `GlobalExceptionHandler` يمسك الـ Exception.
6. نستخرج الـ Field Errors.
7. نرجع Response منظم.

### 12.3 الفرق بين `getFieldErrors()` و `getAllErrors()`

فيه نوعين مهمين:

**`getFieldErrors()`**

بترجع الأخطاء المرتبطة بحقول معينة.

مثلاً:

```text
name
email
password
```

**`getAllErrors()`**

بترجع كل الأخطاء، بما فيها Class-Level Validation Errors.

مثلاً لو عندك `@PasswordMatch`، ده خطأ متعلق بالـ Object كله مش Field واحد.

ممكن تتعامل معاه بالشكل ده:

```java
ex.getBindingResult()
        .getAllErrors()
        .forEach(error -> {

            String message = error.getDefaultMessage();

            System.out.println(message);
        });
```

ولو عايز تعمل Error Response احترافي، الأفضل تخلي عندك قائمة أخطاء فيها `field` و`message`، وتدي أخطاء الـ Class-Level اسم مناسب زي `request`.

### 12.4 هل كل Validation Exceptions هي نفس الـ Exception؟

لأ، ودي نقطة مهمة.

| الحالة | Exception |
|---|---|
| `@Valid @RequestBody` وفشل Field Validation | `MethodArgumentNotValidException` |
| فشل Validation على Method Parameters في Spring MVC في بعض الحالات | `HandlerMethodValidationException` |
| فشل Method Validation عبر Service Proxy | `ConstraintViolationException` |
| فشل تحويل JSON لنوع Java غير مناسب | غالباً `HttpMessageNotReadableException` |

مثلاً لو المستخدم بعت:

```json
{
  "age": "hello"
}
```

والـ age عندك Integer، دي مش مشكلة Bean Validation أصلاً؛ دي مشكلة JSON Deserialization لأن Spring مش قادر يحول النص لرقم.

عشان كده في مشروع حقيقي، لازم تتعامل مع أنواع الأخطاء المختلفة، مش بس `MethodArgumentNotValidException`.

---

## 13. هل ينفع أعمل Validation بإيدي من غير Controller؟

آه!

ممكن تحقن `Validator` في أي Spring Bean وتستخدمه بنفسك.

مثلاً:

```java
@Service
public class UserService {

    private final Validator validator;

    public UserService(Validator validator) {
        this.validator = validator;
    }

    public void createUser(UserRequest request) {

        // Validate the object manually.
        Set<ConstraintViolation<UserRequest>> violations =
                validator.validate(request);

        // Check if validation failed.
        if (!violations.isEmpty()) {

            // Read validation errors.
            violations.forEach(violation ->
                    System.out.println(
                            violation.getPropertyPath()
                                    + ": "
                                    + violation.getMessage()
                    )
            );

            throw new IllegalArgumentException(
                    "Invalid user data"
            );
        }

        // Continue business logic.
    }
}
```

إيه اللي حصل هنا؟

بدل ما Spring يشغل الـ Validation تلقائياً عن طريق `@Valid`، إحنا طلبنا من `Validator` يعملها بإيدنا.

الجزء ده:

```java
validator.validate(request);
```

بيرجع:

```java
Set<ConstraintViolation<UserRequest>>
```

كل `ConstraintViolation` بتمثل مشكلة حصلت أثناء الـ Validation، وتقدر تستخرج منها:

```java
violation.getPropertyPath();
```

اسم الـ Field اللي فيه المشكلة.

```java
violation.getMessage();
```

رسالة الخطأ.

```java
violation.getInvalidValue();
```

القيمة اللي فشلت في الـ Validation.

**إمتى أستخدم Manual Validation؟**

- لما تحتاج تعمل Validation داخل Service.
- لما تحتاج تتحكم في توقيت تنفيذ الـ Validation.
- لما تعمل Validation لعملية داخلية مش جاية من HTTP Request.
- لما تحتاج تجمع أخطاء أو تتعامل معاها بطريقة خاصة.

لكن في الاستخدام العادي للـ REST API، `@Valid` أسهل وأنظف.

---

## 14. التطبيق العملي: Registration Feature كاملة

دلوقتي هنطبق معظم اللي اتعلمناه في Feature واحدة.

تخيل إننا بنعمل User Registration في مشروع Spring Boot.

### شكل المشروع

```text
src/main/java/com/example/demo/

    controller/
        UserController.java

    dto/
        RegisterRequest.java

    service/
        UserService.java

    exception/
        GlobalExceptionHandler.java
        ValidationErrorResponse.java

    validation/
        StrongPassword.java
        StrongPasswordValidator.java
```

هنركز على الـ Validation Flow، مش على تفاصيل الـ Database.

### الخطوة الأولى: RegisterRequest

```java
public class RegisterRequest {

    @NotBlank(message = "Name is required")
    @Size(
        min = 3,
        max = 50,
        message = "Name must be between 3 and 50 characters"
    )
    private String name;


    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email address")
    private String email;


    @NotBlank(message = "Password is required")
    @StrongPassword
    private String password;


    @NotNull(message = "Age is required")
    @Min(value = 18, message = "Age must be at least 18")
    @Max(value = 100, message = "Age cannot exceed 100")
    private Integer age;


    @NotBlank(message = "Phone is required")
    @Pattern(
        regexp = "^01[0125][0-9]{8}$",
        message = "Invalid Egyptian phone number"
    )
    private String phone;


    @AssertTrue(message = "You must accept the terms")
    private boolean acceptedTerms;

    // Getters and setters
}
```

لاحظ إننا استخدمنا أكتر من Annotation على نفس الـ Field.

وده طبيعي جداً.

مثلاً:

```java
@NotBlank
@Email
private String email;
```

كل واحدة مسؤولة عن Rule مختلفة:

- `@NotBlank`: الإيميل مطلوب.
- `@Email`: الإيميل لازم يكون بصيغة صحيحة.

### الخطوة الثانية: Controller

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping("/register")
    public ResponseEntity<String> register(
            @Valid @RequestBody RegisterRequest request
    ) {

        userService.register(request);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body("User registered successfully");
    }
}
```

### الخطوة الثالثة: Service

```java
@Service
public class UserService {

    public void register(RegisterRequest request) {

        // Execute business logic here.

        // Example:
        // 1. Check if email already exists.
        // 2. Encode password using BCrypt.
        // 3. Convert DTO to User Entity.
        // 4. Save user in database.

    }
}
```

خد بالك من الفرق المهم:

Bean Validation مش مسؤولة عن كل أنواع التحقق.

مثلاً:

```java
@Email
private String email;
```

دي بتتأكد إن شكل الإيميل صحيح.

لكن مش بتتأكد إن الإيميل مش مستخدم قبل كده.

التحقق من وجود الإيميل في Database ده Business Logic، ومكانه الطبيعي غالباً في Service.

---

## 15. فين أحط Validation؟ DTO ولا Entity؟

سؤال مهم جداً في تصميم المشاريع.

خلينا نفترض إن عندنا:

```java
@Entity
public class User {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    private String email;

    private String password;
}
```

وعندنا:

```java
public class RegisterRequest {

    @NotBlank
    private String name;

    @NotBlank
    @Email
    private String email;

    @NotBlank
    @Size(min = 8)
    private String password;
}
```

أنا أنصحك في الـ REST API إنك تخلي Validation الخاصة بالـ Incoming Requests على DTOs.

ليه؟

لأن الـ Entity بتمثل بيانات الـ Database، لكن الـ DTO بتمثل البيانات اللي المستخدم مسموح له يبعتها.

مثلاً:

- المستخدم مش المفروض يبعت `id`.
- المستخدم مش المفروض يحدد `createdAt`.
- ممكن الـ Password يكون مطلوب في Create، لكنه اختياري في Update.
- ممكن يكون عندك قواعد مختلفة للـ Admin عن المستخدم العادي.

فلو حطيت كل الـ Validation على Entity، هتبدأ تواجه تعقيدات بسبب اختلاف قواعد كل Use Case.

### التقسيم المقترح

**DTO**
- Request Validation: هل البيانات اللي المستخدم بعتها مقبولة؟

**Service**
- Business Validation: هل العملية مسموح بيها وفقاً لقواعد النظام؟

**Entity / Database**
- Persistence Constraints: حماية سلامة البيانات عند التخزين.

مثال على الفرق:

| Rule | المكان الأنسب غالباً |
|---|---|
| Email لازم يكون بصيغة صحيحة | DTO |
| Name مينفعش يكون فاضي في Request | DTO |
| Email لازم يكون Unique | Service + Database |
| User مينفعش يسحب مبلغ أكبر من رصيده | Service |
| Database ID لازم يكون Unique | Database |
| Password لازم يطابق Confirm Password | DTO Custom Validation |

> **ملحوظة:** ممكن تستخدم Bean Validation على Entities كمان، وممكن تستخدم JPA Constraints، لكن متعتمدش على إنهم بديل لبعض. الـ Database هي الضمان النهائي للـ Constraints الخاصة بسلامة البيانات.

---

## 16. أخطاء شائعة لازم تاخد بالك منها

دي مجموعة أخطاء بتقابل ناس كتير أثناء استخدام Bean Validation.

### الخطأ الأول: استخدام `@NotNull` بدل `@NotBlank`

```java
@NotNull
private String name;
```

ده يسمح بالمستخدم إنه يبعت:

```json
{
  "name": "   "
}
```

الحل:

```java
@NotBlank
private String name;
```

### الخطأ الثاني: الاعتقاد إن `@Size` بتمنع Null

```java
@Size(min = 3, max = 20)
private String username;
```

ده يسمح بـ `null`.

الحل:

```java
@NotBlank
@Size(min = 3, max = 20)
private String username;
```

### الخطأ الثالث: نسيان `@Valid` على Nested Objects

```java
public class OrderRequest {

    private CustomerRequest customer;

}
```

حتى لو الـ Customer جواه Annotations، مش هتعمل Cascaded Validation من خلال الـ Order بالشكل المطلوب من غير `@Valid`.

الحل:

```java
public class OrderRequest {

    @Valid
    @NotNull
    private CustomerRequest customer;

}
```

### الخطأ الرابع: الاعتماد على `@Email` للتحقق من وجود الإيميل

`@Email` بتتحقق من الشكل، مش من وجود الإيميل أو ملكية المستخدم ليه.

لو عايز تتأكد إن الإيميل مش مستخدم:

```java
if (userRepository.existsByEmail(email)) {
    throw new EmailAlreadyExistsException();
}
```

وده مكانه Service.

### الخطأ الخامس: استخدام `@Pattern` لكل حاجة

مش لازم كل Validation تعملها باستخدام Regex.

مثلاً:

```java
@Pattern(regexp = "...")
private String email;
```

الأفضل:

```java
@Email
private String email;
```

استخدم الـ Annotation المناسبة للـ Rule، وخلي `@Pattern` للحالات اللي محتاجة Regex فعلاً.

### الخطأ السادس: استخدام Primitive Types بدون تفكير

مثلاً:

```java
@Min(18)
private int age;
```

الـ `int` مش ممكن يكون `null`، وبيكون قيمته الافتراضية صفر.

لو السن مطلوب في Request، الأفضل:

```java
@NotNull
@Min(18)
private Integer age;
```

عشان تقدر تفرق بين إن المستخدم مبعتش السن أصلاً وبين إنه بعت صفر.

### الخطأ السابع: الاعتقاد إن Validation بتحمي الـ API بالكامل

الـ Validation مش بديل عن:

- Authentication.
- Authorization.
- Business Rules.
- Database Constraints.
- Security Checks.

هي طبقة من طبقات حماية وصحة البيانات.

---

## 17. شوية Annotations إضافية هتقابلها

فيه Annotations مش بنفس شيوع اللي شرحناها، لكنها مفيدة تعرف إنها موجودة.

| Annotation | الاستخدام |
|---|---|
| `@Null` | القيمة لازم تكون null |
| `@CreditCardNumber` | التحقق من رقم بطاقة وفق خوارزمية Luhn، من Hibernate Validator |
| `@URL` | التحقق من URL، من Hibernate Validator |
| `@Length` | تحديد طول String، من Hibernate Validator |
| `@Range` | تحديد مدى رقمي، من Hibernate Validator |
| `@CodePointLength` | تحديد طول النص بعدد Unicode Code Points، من Hibernate Validator |
| `@NotEmpty` | منع null والـ Empty |
| `@Valid` | Cascaded Validation |

خد بالك إن `@CreditCardNumber` مش بتثبت إن البطاقة حقيقية أو صالحة للدفع، و`@URL` مش بتثبت إن الموقع موجود أو آمن.

الـ Annotations الإضافية دي بتختلف عن الـ Standard Constraints، فراجع توثيق Hibernate Validator لو احتجت تستخدمها.

---

## 18. Best Practices في المشاريع الحقيقية

دي أهم النصائح اللي أنصحك تمشي بيها في مشاريع Spring Boot.

**1. استخدم DTOs للـ Request Validation**

متربطش كل قواعد الـ API بالـ Entity.

**2. خلي كل Annotation مسؤولة عن Rule واضحة.**

مثلاً:

```java
@NotBlank
@Email
private String email;
```

بدل ما تحاول تعمل كل حاجة في Regex واحدة.

**3. اعمل Custom Annotation لما يكون عندك Rule متكررة أو معقدة.**

زي:

```java
@StrongPassword
```

أو:

```java
@PasswordMatch
```

**4. استخدم Global Exception Handler.**

متكررش Error Handling في كل Controller.

**5. خلي رسائل الخطأ مفهومة للمستخدم.**

مثلاً:

```java
@NotBlank(message = "Name is required")
```

أفضل من رسالة عامة زي:

```text
Invalid value
```

**6. متخلطش Validation مع Business Logic.**

مثلاً:

- هل السن رقم موجب؟ Bean Validation.
- هل المستخدم مسموح له يعمل العملية دي؟ Service.
- هل الإيميل مستخدم بالفعل؟ Service + Database.

**7. متنساش Database Constraints.**

لو عندك Unique Email، استخدم Unique Constraint في Database كمان، لأن التحقق في Service لوحده مش كفاية في حالات الـ Concurrent Requests.

**8. متخزنش Password قبل الـ Encoding.**

اعمل Hash باستخدام Password Encoder مناسب.

---

## 19. خريطة ذهنية: إزاي تختار الـ Annotation المناسبة؟

استخدم الخريطة دي لما تيجي تعمل DTO جديد:

**عايز تعمل Validation على Field؟**

**هل القيمة مطلوبة؟**

- ممنوع تكون null فقط → `@NotNull`
- ممنوع تكون null أو empty → `@NotEmpty`
- ممنوع تكون null أو spaces → `@NotBlank`

**هل عندك حدود للطول؟**

- String → `@Size`
- List → `@Size`
- عدد عناصر Collection → `@Size`

**هل القيمة رقم؟**

- الحد الأدنى → `@Min` / `@DecimalMin`
- الحد الأقصى → `@Max` / `@DecimalMax`
- موجب → `@Positive`
- موجب أو صفر → `@PositiveOrZero`
- عدد الأرقام العشرية → `@Digits`

**هل القيمة String لها شكل معين؟**

- Email → `@Email`
- Regex → `@Pattern`

**هل القيمة Date؟**

- في الماضي → `@Past`
- في المستقبل → `@Future`
- النهارده أو الماضي → `@PastOrPresent`
- النهارده أو المستقبل → `@FutureOrPresent`

**هل الشرط محتاج أكتر من Field؟**

- Custom Class-Level Validation.
- مثال: `@PasswordMatch`.

---

## 20. اختبر فهمك

دي 10 أسئلة متدرجة من الفهم الأساسي للتطبيق العملي.

### Bean Validation Quiz

**1. Which annotation rejects null, empty strings, and whitespace-only strings?**

- `@NotNull`
- `@NotEmpty`
- `@NotBlank`
- `@Size`

**2. What happens if a field has only `@Size(min = 3)`?**

- Null is rejected
- Null is accepted
- Only empty strings are rejected
- The application crashes

**3. Which annotation checks every String inside a List for a valid email?**

- `@Email` on the List
- `@Valid` on the List only
- `List<@Email String>`
- `@NotEmpty` only

**4. What does `@Valid` do on a nested object?**

- Makes it non-null
- Triggers cascaded validation
- Saves it to the database
- Converts it to a DTO

**5. Which annotation is suitable for a date that must be in the future?**

- `@Past`
- `@PastOrPresent`
- `@Future`
- `@Positive`

**6. Which annotation is part of Spring rather than Jakarta Validation?**

- `@Valid`
- `@NotBlank`
- `@Email`
- `@Validated`

**7. Where should you check whether an email already exists in your database?**

- `@Email`
- `@NotBlank`
- Service and database constraint
- `@Size`

**8. What should a class-level custom validator inspect?**

- Only one field
- The entire object
- Only the database
- Only HTTP headers

**9. Which exception commonly represents invalid `@Valid @RequestBody` data?**

- `NullPointerException`
- `MethodArgumentNotValidException`
- `IOException`
- `SQLException`

**10. What is the main purpose of validation groups?**

- Connect to database
- Choose which constraints run for a use case
- Encrypt passwords
- Create REST endpoints

---

## 21. أهم المصادر للتعمق

لو عايز ترجع للتوثيق الرسمي:

1. **Jakarta Bean Validation Official Website** — مقدمة ومعلومات عن الـ Standard.
2. **Jakarta Bean Validation 3.0 Specification** — التوثيق الكامل لكل الـ Constraints والـ Custom Validation.
3. **Spring Framework Bean Validation Documentation** — تكامل Spring مع Bean Validation.
4. **OWASP Bean Validation Cheat Sheet** — نصائح مهمة للأمان والتطبيق العملي.

---

## الخلاصة

لو هتلخص الموضوع كله في كام نقطة:

1. Bean Validation بتحدد قواعد صحة البيانات باستخدام Annotations.
2. Hibernate Validator هو الـ Provider الشائع اللي بينفذ القواعد.
3. استخدم `@NotBlank` للـ Strings المطلوبة غالباً.
4. استخدم `@NotNull` للـ Objects والأرقام والتواريخ المطلوبة.
5. استخدم `@Size`, `@Min`, `@Max`, `@Pattern`, `@Email` حسب نوع الـ Field.
6. استخدم `@Valid` لتشغيل Validation والانتقال للـ Nested Objects.
7. استخدم Custom Validation لما الـ Business Rule تحتاج منطق خاص.
8. استخدم `@RestControllerAdvice` للتعامل مع أخطاء الـ Validation.
9. افصل Request Validation عن Business Validation.
10. استخدم DTOs عشان كل Use Case يكون ليه قواعده المناسبة.

الخطوة اللي أنصحك تعملها بعد كده: طبّق Registration و Login و Update Profile Features في Spring Boot، واعمل لكل واحدة DTOs وValidation Rules وGlobal Exception Handling. ده هيثبت المفاهيم دي عملياً جداً.
