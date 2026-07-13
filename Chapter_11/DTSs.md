# الـ DTO (Data Transfer Object)

**الـ DTO** هو اختصار لـ **Data Transfer Object** (كائن نقل البيانات). وهو واحد من أشهر وأنقى الأنماط التصميمية (Design Patterns) المستخدمة في معمارية البرمجيات الحديثة، وتحديداً في بناء الـ Web APIs والـ Microservices.

> ببساطة شديدة: **الـ DTO هو عبارة عن حاوية (Container) أو شنطة سفر مصممة خصيصاً لنقل البيانات بين العمليات والطبقات المختلفة (خارج وداخل السيرفر)، بدون أن تحمل أي منطق برمي أو بيزنس لوجيك (No Business Logic).**

تعال نفصص كل ما يخص الـ DTO بالتفصيل الممل عشان تقفل اللعبة بتاعته تماماً:

---

## 1️⃣ المشكلة: ليه أصلاً بنحتاج الـ DTO؟ (الدافع الهندسي)

تخيل إنك عامل سيستم وفيه جدول في قاعدة البيانات اسمه `User` (وده بنسميه **Entity**). الـ Entity ده فيه بيانات زي:

- `id`
- `username`
- `passwordHash` (كلمة السر المشفرة)
- `email`
- `creditCardNumber` (رقم الفيزا)
- `createdAt` (تاريخ إنشاء الحساب)

لو يوزر بعت ريكويست عاوز يشوف "البروفايل بتاعه" (يعني الاسم والإيميل بس)، وأنت رحت رجعت الـ `User Entity` كامل زي ما هو من الداتابيز لليوزر.. هنا هتحصل **كوارث**:

1. **ثغرة أمنية (Security Vulnerability):** الـ JSON اللي راجع لليوزر هيبقى مكشوف فيه الـ `passwordHash` ورقم الفيزا والبيانات الحساسة! حتى لو مش معروضة على الشاشة، أي حد يفتح الـ Network tab هيشوفها.
2. **استهلاك باقة الشبكة (Over-fetching):** أنت بتبعت بيانات اليوزر مش محتاجها في الشاشة دي (زي تاريخ الإنشاء)، وده بيكبّر حجم الـ JSON الفاضي عبر الشبكة.
3. **الارتباط القوي (Tight Coupling):** لو غيرت اسم عمود في الداتابيز، الـ JSON اللي رايح لليوزر هيتغير فوراً، وده ممكن يكسر تطبيق الموبايل (الـ Front-end) اللي شغال معتمد على الأسماء القديمة.

---

## 2️⃣ الحل: كيف يحل الـ DTO هذه المشاكل؟

هنا بيتدخل الـ DTO كـ "طبقة عازلة" أو "فلتر". بدل ما تبعت الـ Entity، بتعمل كلاس جافا جديد خالص اسمه `UserResponseDto` وتضع فيه الحقول دي بس:

```java
public class UserResponseDto {
    private String username;
    private String email;
    // وبس كدا! لا فيه باسوورد ولا فيزا
}
```

لما يجي الريكويست، السيرفر بيجيب الـ Entity من الداتابيز، وياخد منه الاسم والإيميل فقط ينسخهم جوه الـ DTO، ويبعت الـ DTO ده في الريسبونس.

---

## 3️⃣ أنواع الـ DTOs الشهيرة

في أي مشروع حقيقي، الـ DTOs بتتقسم حسب اتجاه حركة البيانات (📥 دخول أو 📤 خروج):

- **الـ Request DTO (بيانات داخلة للسيرفر 📥):**
زي الـ `OrderRequest` أو `PaymentReq` اللي استخدمناهم في مشروعك السابق. اليوزر بيبعت بيانات عشان يعمل حركة معينة، والـ DTO ده بيمثل بالظبط الحاجات اللي السيرفر محتاجها من اليوزر فقط لتنفيذ العملية.

- **الـ Response DTO (بيانات خارجة من السيرفر 📤):**
زي الـ `ResponseDTO` اللي أنت عملته في كودك لتجميع رد الـ Payment مع الـ Delivery. ده بيصيغ البيانات بشكل شيك ومناسب للشاشة اللي هتعرضها لليوزر بدون تزويد أو نقص.

---

## 4️⃣ الخصائص والشروط الأساسية للـ DTO السليم (Clean Code)

عشان تكتب DTO صح، لازم يتوفر فيه الشروط دي:

1. **لا يحتوي على بيزنس لوجيك (Anemic):** ميبقاش فيه دوال بتعمل حسابات أو تفتيش (أقصى حاجة بتبقى Getters/Setters أو Constructors).
2. **قابل للتحويل لنصوص (Serializable):** عشان يقدر يتحول لـ JSON ويرجع في الشبكة.
3. **يحتوي على الحقول المطلوبة فقط:** لا تضع فيه حقل مش هيستخدم في الـ Request أو الـ Response.

---

## 5️⃣ إزاي بننقل البيانات من الـ Entity للـ DTO؟ (The Mapping)

عملية نقل البيانات من كائن الـ Entity لكائن الـ DTO تسمى هندسياً **Mapping**، وليها طرق كتير:

### أ) الطريقة اليدوية (Manual Mapping)

ودي اللي بنعملها بـ ايدينا (زي ما عملنا في مشروعك):

```java
User userEntity = userRepository.findById(id);
UserResponseDto dto = new UserResponseDto();
dto.setUsername(userEntity.getUsername());
dto.setEmail(userEntity.getEmail());
```

- **مميزاتها:** سريعة جداً في الأداء ومفهامش أي لف ودوران.
- **عيوبها:** لو عندك 50 حقل، هتكتب 50 سطر كود مملين جداً (Boilerplate code).

### ب) الطريقة الذكية بمكتبات الـ Mapping

في المشاريع الكبيرة بنستخدم مكتبات مخصصة زي **MapStruct** أو **ModelMapper**. المكتبات دي بتاخد الـ Entity والـ DTO وهي بتعمل الـ المابنج أوتوماتيك ورا الكواليس ب سطر كود واحد!

---

## 6️⃣ الـ DTO في سبرنج بوت الحديث (Java Records)

بدءاً من إصدارات جافا الحديثة (Java 14 وما فوقها)، وبما إنك شغال بـ **Java 21** المستقرة والقوية، بقا فيه ميزة ثورية لعمل الـ DTOs اسمها **Records**.

بدل ما تعمل كلاس وتكتب Getters و Setters و Constructors وتزحم الملف، الـ Record بيعمل كل ده في سطر واحد ويصلح يكون أقوى وأخف DTO:

```java
// سطر واحد فقط أنشأ لك DTO كامل غير قابل للتعديل (Immutable) وجاهز للـ JSON!
public record UserResponseDto(String username, String email) {}
```

---

## 🎯 ملخص الزيتونة

الـ DTO هو **أمان ونظافة وتوفير** لسيستم الباكند بتاعك؛ بيحمي بياناتك الحساسة من الظهور بره السيرفر، بيخلي الـ Payload (حجم البيانات في الشبكة) خفيف، وبيفصل شكل قاعدة البيانات الداخلية عن الشكل الخارجي اللي بيشوفه العميل تماماً.

---

# فين مكان الـ Mapping في معمارية سبرنج بوت؟

سؤال هندسي ممتاز يا محمد! تحديد مكان الـ Mapping (تحويل الـ Entity لـ DTO والعكس) هو موضوع نقاش شهير بين مهندسي البرمجيات.

في معمارية سبرنج بوت (Spring Boot Architecture)، عندك **مكانين رئيسيين** بنعمل فيهم الكلام ده، ومكان ثالث مخصص كـ Best Practice للمشاريع الكبيرة. تعال نفهمهم بالتفصيل عشان تختار الأنسب لمشروعك:

---

## 1️⃣ المكان الأول والأشهر: جوه الـ Service (طبقة الـ Service Layer) 🌟

**وهذا هو الحل القياسي والأكثر شيوعاً (Standard Approach).**

- **الفكرة:** الـ Controller يكلم الـ Service ويطلب منها البيانات. الـ Service تروح تجيب الـ Entity من قاعدة البيانات (عبر الـ Repository)، وقبل ما ترجع الرد للـ Controller، تقوم بتحويل الـ Entity لـ DTO.
- **السبب:** طبقة الـ Service هي المسؤولة عن الـ Business Logic. خروج الـ Entity بره الـ Service يعتبر "تسريب بيانات" (Data Leakage) غير مرغوب فيه. الـ Controller مش مفروض يشوف الـ Entity أصلاً، هو فقط بيتعامل مع DTOs.

### 📝 مثال كود لشكل الـ Service:

تخيل عندك `PaymentService`:

```java
@Service
public class PaymentService {
    private final PaymentRepository paymentRepository;

    public PaymentService(PaymentRepository paymentRepository) {
        this.paymentRepository = paymentRepository;
    }

    public PaymentResponseDto processPayment(PaymentRequestDto requestDto) {
        // 1. تحويل الـ Request DTO لـ Entity عشان نسيفه في الداتابيز
        PaymentEntity payment = new PaymentEntity();
        payment.setAmount(requestDto.getAmount());
        payment.setUserId(requestDto.getUserId());
        
        PaymentEntity savedPayment = paymentRepository.save(payment);

        // 2. تحويل الـ Saved Entity لـ Response DTO عشان نرجعه للـ Controller
        PaymentResponseDto responseDto = new PaymentResponseDto();
        responseDto.setTransactionId(savedPayment.getId());
        responseDto.setStatus("SUCCESS");
        
        return responseDto;
    }
}
```

---

## 2️⃣ المكان الثاني للمشاريع النظيفة والكبيرة: ملف مخصص للـ Mapper (Dedicated Mapper Class) 🎯

لو سبت تحويل الحقول جوه الـ Service، وملف الـ Service بقى فيه ميثودز كتير، الكود هيتزحم بـ `set` و `get` كتير جداً وتفقد الـ Clean Code.

- **الحل:** بنعمل كلاس (أو Interface) مستقل خالص وظيفته الوحيدة في الحياة هي تحويل البيانات. بنسميه مثلاً `PaymentMapper`.
- **كيفية الاستخدام:** الـ Service بتعمل Inject للـ Mapper ده وتستخدمه ب سطر واحد.

### 📝 مثال كود الـ Mapper المستقل:

```java
@Component
public class PaymentMapper {

    // تحويل من Request DTO لـ Entity
    public PaymentEntity toEntity(PaymentRequestDto dto) {
        PaymentEntity entity = new PaymentEntity();
        entity.setAmount(dto.getAmount());
        entity.setUserId(dto.getUserId());
        return entity;
    }

    // تحويل من Entity لـ Response DTO
    public PaymentResponseDto toResponseDto(PaymentEntity entity) {
        PaymentResponseDto dto = new PaymentResponseDto();
        dto.setTransactionId(entity.getId());
        dto.setStatus("SUCCESS");
        return dto;
    }
}
```

**ثم جوه الـ Service، الكود بيبقى في غاية الأناقة والنظافة:**

```java
@Service
public class PaymentService {
    private final PaymentRepository paymentRepository;
    private final PaymentMapper paymentMapper; // حقن الـ Mapper

    public PaymentService(PaymentRepository paymentRepository, PaymentMapper paymentMapper) {
        this.paymentRepository = paymentRepository;
        this.paymentMapper = paymentMapper;
    }

    public PaymentResponseDto processPayment(PaymentRequestDto requestDto) {
        PaymentEntity entity = paymentMapper.toEntity(requestDto); // سطر واحد!
        PaymentEntity savedEntity = paymentRepository.save(entity);
        return paymentMapper.toResponseDto(savedEntity); // سطر واحد!
    }
}
```

---

## 3️⃣ المكان الثالث: جوه الـ Controller (غير مفضل هندسياً ❌)

بعض المطورين بيخلوا الـ Service ترجع الـ Entity عادي، ويجوا جوه الـ Controller يحولوها لـ DTO قبل ما يرجعوها لليوزر.

- **ليه غير مفضل؟** لأن الكنترولر وظيفته الأساسية هي التحكم في مسار الطلبات (Routing) والـ HTTP Validation وتوجيه الردود، ومش من وظيفته إنه يقعد يعمل Loop أو يفك أوبجكتس الداتابيز. ده بيخالف مبدأ الـ Single Responsibility Principle (SRP).

---

## 🎯 الخلاصة يا هندسة:

1. لو مشروعك **صغير أو متوسط** 👈 اعمل الـ Mapping بإيدك جوه **ملف الـ Service** مباشرة لتوفير الوقت.
2. لو مشروعك **كبير أو عاوز تبنيه على نضافة (Best Practice)** 👈 اعمل ملف مخصص اسمه **`UserMapper.java`** أو استخدم مكتبة زي **MapStruct**، واعمل له Inject جوه الـ Service واستخدمه هناك.

كده وضحت الخريطة في دماغك وعرفت الكود ده بيتكتب فين بالظبط؟ 😉🚀
