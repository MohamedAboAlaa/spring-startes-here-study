# Spring Data JPA — Complete Guide from A to Z

هنشرح **Spring Data JPA من الصفر لحد مستوى متقدم**، وكأنك أول مرة تسمع عن Spring أو Databases، مع أمثلة Java Code حقيقية، وهنبني Project كامل خطوة بخطوة.

الشرح هيكون بالعامية المصرية، لكن هنسيب المصطلحات التقنية بالإنجليزي عشان تتعود عليها وتعرف تستخدمها في الكود والامتحانات والـ Projects.

**الهدف في النهاية:** تكون فاهم إزاي تعمل Java Application متصل بقاعدة بيانات، وتقدر تضيف وتعرض وتعدل وتمسح البيانات، وتكتب Queries، وتتعامل مع العلاقات بين الجداول باستخدام Spring Data JPA.

---

## المحتويات

**[Part 1 — The Fundamentals](#part-1--the-fundamentals)**

1. [What is Spring Data JPA?](#1-what-is-spring-data-jpa)
2. [SQL vs JDBC vs ORM vs JPA vs Hibernate vs Spring Data JPA](#2-الفرق-بين-sql-و-jdbc-و-orm-و-jpa-و-hibernate-و-spring-data-jpa)
3. [How Spring Data JPA Works](#3-how-spring-data-jpa-works)
4. [Create Your First Project (Setup)](#4-create-your-first-spring-data-jpa-project)

**[Part 2 — Entities and Repositories](#part-2--entities-and-repositories)**

5. [What is an Entity?](#5-what-is-an-entity)
6. [Primary Key and @Id](#6-primary-key-and-id)
7. [@Column Annotation](#7-column-annotation)
8. [Other Important Entity Annotations](#8-other-important-entity-annotations)
9. [Complete Student Entity](#9-complete-student-entity)
10. [What is Repository?](#10-what-is-repository)
11. [JpaRepository vs CrudRepository vs PagingAndSortingRepository](#11-jparepository-vs-crudrepository-vs-pagingandsortingrepository)
12. [CRUD Operations](#12-crud-operations)
13. [Query Methods](#13-query-methods--كتابة-queries-من-غير-sql)

**[Part 3 — Relationships Between Tables](#part-3--relationships-between-tables)**

14. [One-to-One](#14-one-to-one-relationship)
15. [One-to-Many](#15-one-to-many-relationship)
16. [Many-to-One](#16-many-to-one-relationship)
17. [Many-to-Many](#17-many-to-many-relationship)
18. [Cascade Types](#18-cascade-types)
19. [Fetch Types — Lazy vs Eager](#19-fetch-types--lazy-vs-eager)

**[Part 4 — Advanced Queries](#part-4--advanced-queries)**

20. [@Query Annotation (JPQL)](#20-query-annotation)
21. [More JPQL Examples](#21-more-jpql-examples)
22. [Native SQL Queries](#22-native-sql-queries)
23. [Update and Delete Queries](#23-update-and-delete-queries)
24. [Sorting](#24-sorting)
25. [Pagination](#25-pagination)
26. [DTO — Data Transfer Object](#26-dto--data-transfer-object)
27. [Projections](#27-projections)
28. [Specifications](#28-specifications)

**[Part 5 — Advanced Concepts](#part-5--advanced-concepts)**

29. [Transactions](#29-what-is-a-transaction)
30. [Dirty Checking & Entity States](#30-dirty-checking)
31. [Persistence Context](#31-persistence-context)
32. [N+1 Problem](#32-n1-problem)
33. [Auditing](#33-auditing)
34. [Optimistic Locking](#34-optimistic-locking)
35. [Entity Lifecycle Callbacks](#35-entity-lifecycle-callbacks)

**[Part 6 — Build a Complete Project](#part-6--build-a-complete-project)**

36. [Understanding the Layers](#36-understanding-the-layers)
37. [Step 1 — Student Entity](#37-step-1--create-student-entity)
38. [Step 2 — StudentRepository](#38-step-2--create-studentrepository)
39. [Step 3 — StudentService](#39-step-3--create-studentservice)
40. [Step 4 — StudentController](#40-step-4--create-studentcontroller)
41. [Step 5 — Test with Postman](#41-step-5--test-the-project-with-postman)

**[Part 7 — Best Practices & Common Mistakes](#part-7--important-best-practices)**

42. [Best Practices](#42-best-practices-in-spring-data-jpa)
43. [Common Mistakes](#43-common-mistakes)

**[Part 8 — Interview Questions](#part-8--interview-questions)**

44. [Basic Questions](#44-basic-questions)
45. [Intermediate Questions](#45-intermediate-questions)
46. [Advanced Questions](#46-advanced-questions)

**[Part 9 — Final Revision](#part-9--final-revision)**

47. [Annotations Cheat Sheet](#47-most-important-annotations-cheat-sheet)
48. [Repository Methods Cheat Sheet](#48-most-important-repository-methods)
49. [The Complete Picture](#49-the-complete-picture)

**[Part 10 — Test Your Understanding](#part-10--test-your-understanding)**

- [Quiz (10 MCQ)](#quiz--10-mcq)
- [50. Written Questions](#50-written-questions)
- [What should you learn next?](#what-should-you-learn-next)

---

# PART 1 — THE FUNDAMENTALS

## 1. What is Spring Data JPA?

خلينا الأول نفهم المشكلة اللي Spring Data JPA بتحلها.

تخيل إنك بتعمل University Management System.

عندك Students، وكل Student عنده:

- ID
- Name
- Email
- Age

وعايز تخزن الطلاب دول في Database.

مثلاً عندك جدول بالشكل ده:

**Students Table**

| id | name  | email           | age |
| -- | ----- | --------------- | --- |
| 1  | Ahmed | ahmed@gmail.com | 20  |
| 2  | Sara  | sara@gmail.com  | 21  |
| 3  | Ali   | ali@gmail.com   | 22  |

لو عايز تضيف طالب جديد باستخدام SQL، هتكتب:

```sql
INSERT INTO students (name, email, age)
VALUES ('Omar', 'omar@gmail.com', 20);
```

ولو عايز تعرض كل الطلاب:

```sql
SELECT * FROM students;
```

ولو عايز تعدل بيانات طالب:

```sql
UPDATE students
SET age = 23
WHERE id = 1;
```

ولو عايز تمسح طالب:

```sql
DELETE FROM students
WHERE id = 1;
```

المشكلة إنك لو بتستخدم Java، هتحتاج تكتب كود Java للتعامل مع Database، وتكتب SQL، وتفتح Connection، وتتعامل مع Results، وتقفل Connections.

وده ممكن يعمل كود كتير ومتكرر.

**هنا بيظهر دور Spring Data JPA.**

Spring Data JPA بتوفرلك طريقة سهلة للتعامل مع Database باستخدام Java Objects وInterfaces، وبتختصر عليك كتابة كمية كبيرة من SQL وJDBC code.

مثلاً بدل ما تكتب كل تفاصيل عملية عرض الطلاب، ممكن تكتب:

```java
studentRepository.findAll();
```

وبدل ما تكتب SQL لإضافة طالب:

```java
studentRepository.save(student);
```

وبدل ما تكتب SQL لحذف طالب:

```java
studentRepository.deleteById(1L);
```

Spring Data JPA بتوفرلك الطرق دي جاهزة.

---

## 2. الفرق بين SQL و JDBC و ORM و JPA و Hibernate و Spring Data JPA

دي من أهم النقاط اللي لازم تفهمها قبل ما تبدأ.

خلينا نفصلهم واحدة واحدة.

### A. SQL

SQL اختصار لـ Structured Query Language.

دي اللغة اللي بنستخدمها عشان نتعامل مع قواعد البيانات.

مثال:

```sql
SELECT * FROM students;
```

يعني هات كل البيانات الموجودة في جدول students.

### B. JDBC

JDBC اختصار لـ Java Database Connectivity.

دي Technology في Java بتسمح للـ Java Application إنه يتصل بالـ Database وينفذ SQL Queries.

مثال مبسط:

```java
Connection connection =
    DriverManager.getConnection(
        "jdbc:mysql://localhost:3306/university",
        "root",
        "password"
    );

Statement statement = connection.createStatement();

ResultSet resultSet =
    statement.executeQuery("SELECT * FROM students");
```

هنا Java بتتصل بالـ Database وتنفذ SQL.

لكن لاحظ كمية التفاصيل اللي محتاج تكتبها!

### C. ORM

ORM اختصار لـ Object Relational Mapping.

خلينا نفهم الاسم:

- **Object:** يعني Java Object.
- **Relational:** يعني Relational Database زي MySQL.
- **Mapping:** يعني ربط أو تحويل.

الفكرة إن ORM بتربط بين Java Classes وDatabase Tables.

مثلاً عندك Java Class:

```java
public class Student {

    private Long id;

    private String name;

    private String email;

}
```

وعندك Database Table:

| id | name  | email           |
| -- | ----- | --------------- |
| 1  | Ahmed | ahmed@gmail.com |

الـ ORM بتساعد في الربط بين الـ Class والـ Table، وبين الـ Object والـ Row.

يعني بدل ما تتعامل مع كل تفاصيل SQL بنفسك، تقدر تتعامل مع Objects.

### D. JPA

JPA اختصار لـ Java Persistence API، والاسم المستخدم حاليًا في Java ecosystem هو Jakarta Persistence.

JPA هي **Specification**.

يعني إيه Specification؟

يعني مجموعة قواعد وتعليمات بتحدد إزاي Java Application يتعامل مع Database عن طريق Objects.

لكن JPA نفسها مش Implementation بتنّفذ كل حاجة.

### E. Hibernate

Hibernate هو ORM Framework بيطبق قواعد JPA.

يعني Hibernate هو اللي بينفذ العمليات فعليًا في أغلب تطبيقات Spring Data JPA.

مثلاً لما تكتب:

```java
studentRepository.save(student);
```

Spring Data JPA بتدير العملية، وHibernate غالبًا بيتولى تحويلها لعمليات SQL مناسبة.

### F. Spring Data JPA

دي Library من Spring Ecosystem بتسهّل استخدام JPA.

بدل ما تكتب Implementation لكل Repository بنفسك، Spring Data JPA بتقدر تنشئ Implementation تلقائيًا.

مثلاً:

```java
public interface StudentRepository
        extends JpaRepository<Student, Long> {

}
```

لاحظ إننا عملنا Interface فقط!

ومع ذلك نقدر نستخدم:

```java
studentRepository.save(student);

studentRepository.findAll();

studentRepository.findById(1L);

studentRepository.deleteById(1L);
```

Spring Data JPA بتوفر Implementation للـ Repository وقت التشغيل.

### العلاقة بينهم

```text
┌────────────────────────────────────────────┐
│ Your Java Application                      │
│ (Business Logic)                           │
└──────────────────────┬─────────────────────┘
                       ▼
┌────────────────────────────────────────────┐
│ Spring Data JPA                            │
│ (Repositories and CRUD methods)            │
└──────────────────────┬─────────────────────┘
                       ▼
┌────────────────────────────────────────────┐
│ JPA / Jakarta Persistence                  │
│ (Standard specification)                   │
└──────────────────────┬─────────────────────┘
                       ▼
┌────────────────────────────────────────────┐
│ Hibernate                                  │
│ (JPA Implementation / ORM)                 │
└──────────────────────┬─────────────────────┘
                       ▼
┌────────────────────────────────────────────┐
│ JDBC                                       │
│ (Database connectivity)                    │
└──────────────────────┬─────────────────────┘
                       ▼
┌────────────────────────────────────────────┐
│ Database (MySQL / PostgreSQL)              │
└────────────────────────────────────────────┘
```

**احفظ الفرق ده:**

| Technology      | وظيفتها                               |
| --------------- | ------------------------------------- |
| SQL             | لغة التعامل مع Database               |
| JDBC            | توصيل Java بالـ Database              |
| ORM             | ربط Objects بالـ Tables               |
| JPA             | Standard / Specification              |
| Hibernate       | JPA Implementation                    |
| Spring Data JPA | تسهيل استخدام JPA وتوفير Repositories |

---

## 3. How Spring Data JPA Works

تعالى نفهم إيه اللي بيحصل لما تستخدم:

```java
studentRepository.findAll();
```

العملية بتمشي بشكل مبسط كالتالي:

1. Java Application بيطلب كل الطلاب.
2. Spring Data JPA بتستقبل الطلب من Repository.
3. Hibernate بيجهز عملية الاستعلام.
4. Hibernate بيتعامل مع JDBC.
5. JDBC بيبعت SQL للـ Database.
6. Database بترجع البيانات.
7. Hibernate بيحوّل البيانات إلى Java Objects.
8. Spring Data JPA بترجعلك List من الطلاب.

يعني إنت بتتعامل مع Java Objects، والـ Framework بيتولى تفاصيل التعامل مع Database.

---

## 4. Create Your First Spring Data JPA Project

دلوقتي نبدأ عملي.

هنعمل Project اسمه: `UniversityManagementSystem`

وهنستخدم:

- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven

### Step 1: Create Spring Boot Project

افتح [Spring Initializr](https://start.spring.io/).

اختار الإعدادات دي:

| Setting   | Value                   |
| --------- | ----------------------- |
| Project   | Maven                   |
| Language  | Java                    |
| Packaging | Jar                     |
| Java      | 17 أو أحدث إصدار متوافق |
| Group     | com.example             |
| Artifact  | university              |

### Step 2: Add Dependencies

اختار Dependencies دي:

| Dependency          | الغرض                                                  |
| ------------------- | ------------------------------------------------------ |
| **Spring Web**      | لعمل REST APIs والـ HTTP requests                      |
| **Spring Data JPA** | للتعامل مع Database عن طريق JPA                        |
| **MySQL Driver**    | للاتصال بقاعدة بيانات MySQL                            |
| **Lombok** (Optional) | لتقليل الكود المتكرر زي Getters وSetters             |

بعد كده اضغط **Generate**، وافتح المشروع في IntelliJ IDEA.

### Step 3: Understand the Project Structure

غالبًا هيكون عندك Structure بالشكل ده:

```text
university
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.example.university
│   │   │       │
│   │   │       ├── UniversityApplication.java
│   │   │       │
│   │   │       ├── entity
│   │   │       │   └── Student.java
│   │   │       │
│   │   │       ├── repository
│   │   │       │   └── StudentRepository.java
│   │   │       │
│   │   │       ├── service
│   │   │       │   └── StudentService.java
│   │   │       │
│   │   │       └── controller
│   │   │           └── StudentController.java
│   │   │
│   │   └── resources
│   │       └── application.properties
│   │
│   └── test
│
└── pom.xml
```

هنفهم كل Folder بالتفصيل بعد شوية.

### Step 4: Create Database

افتح MySQL ونفذ:

```sql
CREATE DATABASE university_db;
```

كده أنشأنا Database فاضية اسمها `university_db`.

### Step 5: Configure application.properties

افتح الملف: `src/main/resources/application.properties`

واكتب:

```properties
# Database connection URL
spring.datasource.url=jdbc:mysql://localhost:3306/university_db

# Database username
spring.datasource.username=root

# Database password
spring.datasource.password=your_password

# MySQL JDBC driver
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# Automatically update database tables
spring.jpa.hibernate.ddl-auto=update

# Show SQL queries in console
spring.jpa.show-sql=true

# Format SQL queries
spring.jpa.properties.hibernate.format_sql=true
```

**نفهم كل Property:**

| Property            | معناها               |
| ------------------- | -------------------- |
| datasource.url      | عنوان الـ Database   |
| datasource.username | اسم المستخدم         |
| datasource.password | كلمة المرور          |
| driver-class-name   | الـ Database Driver  |
| ddl-auto            | طريقة إدارة الجداول  |
| show-sql            | عرض SQL في Console   |
| format_sql          | تنسيق SQL بشكل مقروء |

#### Important: ddl-auto

دي من أهم الإعدادات في Spring Data JPA.

```properties
spring.jpa.hibernate.ddl-auto=update
```

معناها إن Hibernate يحاول يحدّث Structure الجداول بناءً على الـ Entities.

القيم المشهورة:

| Value       | Meaning                                |
| ----------- | -------------------------------------- |
| none        | لا تدير Schema تلقائيًا                |
| validate    | افحص توافق Entities مع الجداول         |
| update      | حاول تحديث الجداول                     |
| create      | أنشئ الجداول من جديد عند التشغيل       |
| create-drop | أنشئ الجداول واحذفها عند إغلاق التطبيق |

> ⚠️ **Important**
>
> متستخدمش `create` أو `create-drop` على Production Database فيها بيانات مهمة، لأنها ممكن تؤدي لفقدان البيانات. وفي المشاريع الحقيقية غالبًا بنستخدم Database Migration Tools زي **Flyway** أو **Liquibase**.

---

# PART 2 — ENTITIES AND REPOSITORIES

## 5. What is an Entity?

دي أول خطوة أساسية في JPA.

الـ Entity عبارة عن Java Class بتمثل Database Table.

تخيل عندك جدول اسمه `students`.

بدل ما تفضل تتعامل مع الجدول مباشرة، هتعمل Java Class اسمها `Student`.

```java
public class Student {

    private Long id;

    private String name;

    private String email;

    private Integer age;

}
```

لكن إزاي JPA تعرف إن الـ Class دي بتمثل Database Table؟

عن طريق Annotation اسمها: `@Entity`

### Creating Student Entity

اعمل Package اسمه `entity`، وجواه اعمل Class اسمها `Student`.

```java
package com.example.university.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;

@Entity
public class Student {

    @Id
    private Long id;

    private String name;

    private String email;

    private Integer age;

}
```

خلينا نفهم الـ Annotations.

### @Entity

```java
@Entity
public class Student {
}
```

دي بتقول لـ JPA:

> "اعتبر الـ Class دي Entity، واربطها بجدول في Database."

كل Object من Student بيمثل Record أو Row في الجدول.

مثلاً:

```java
Student student = new Student();
```

ده Java Object ممكن يمثل طالب واحد في Database.

### @Table

ممكن نحدد اسم الجدول بنفسنا:

```java
@Entity
@Table(name = "students")
public class Student {
}
```

كده الـ Entity اسمها Student، لكن Database Table اسمها students.

لو مش حددت `@Table`، JPA بتستخدم اسم افتراضي للجدول حسب الـ Naming Strategy.

---

## 6. Primary Key and @Id

كل Database Table غالبًا بيكون عنده Primary Key.

إيه هو Primary Key؟

ده عمود بيميز كل Row عن التاني، ومينفعش يكون فيه قيم مكررة.

مثلاً:

| id | name  | email           |
| -- | ----- | --------------- |
| 1  | Ahmed | ahmed@gmail.com |
| 2  | Sara  | sara@gmail.com  |
| 3  | Ali   | ali@gmail.com   |

هنا `id` هو Primary Key.

في JPA بنستخدم:

```java
@Id
private Long id;
```

لكن إنت ممكن تسأل: هل لازم أحدد الـ ID بنفسي كل مرة؟

لأ، نقدر نستخدم `@GeneratedValue`.

### @GeneratedValue

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

معناها إن Database هي اللي هتولد الـ ID تلقائيًا عند إضافة Record جديد، باستخدام Identity mechanism.

في MySQL ممكن يكون العمود:

```sql
id BIGINT AUTO_INCREMENT PRIMARY KEY
```

### GenerationType Options

فيه أربع Strategies مشهورة:

**1. IDENTITY**

```java
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

الـ Database بتولد ID تلقائيًا، زي MySQL AUTO_INCREMENT.

**2. SEQUENCE**

```java
@GeneratedValue(strategy = GenerationType.SEQUENCE)
```

بتستخدم Database Sequence لتوليد IDs، ودي شائعة في PostgreSQL وOracle.

**3. TABLE**

```java
@GeneratedValue(strategy = GenerationType.TABLE)
```

بتستخدم جدول مخصوص لتوليد IDs.

**4. AUTO**

```java
@GeneratedValue(strategy = GenerationType.AUTO)
```

بتسيب JPA تختار الاستراتيجية المناسبة للـ Database والـ Provider.

في مشاريع MySQL كتير هنستخدم `IDENTITY`.

---

## 7. @Column Annotation

إحنا ممكن نتحكم في خصائص كل Column باستخدام `@Column`.

مثلاً:

```java
@Column(
    name = "student_name",
    nullable = false,
    unique = true,
    length = 100
)
private String name;
```

نفهم كل Property:

| Property   | Meaning                     |
| ---------- | --------------------------- |
| name       | اسم العمود في Database      |
| nullable   | هل يسمح بـ NULL؟            |
| unique     | هل القيمة لازم تكون Unique؟ |
| length     | أقصى طول للـ String Column  |
| insertable | هل يدخل العمود في INSERT؟   |
| updatable  | هل يدخل العمود في UPDATE؟   |

مثال:

```java
@Column(nullable = false)
private String email;
```

معناها إن العمود مش المفروض يقبل NULL.

ومثال:

```java
@Column(unique = true)
private String email;
```

معناها إن الإيميل لازم يكون Unique.

> **ملحوظة:** `nullable = false` مش معناها إن Java هتمنعك تلقائيًا من تمرير null في كل الحالات؛ هي كمان بتحدد Constraint على مستوى الـ Schema، ولازم تعمل Validation في التطبيق.

---

## 8. Other Important Entity Annotations

### @Transient

لو عندك Variable مش عايزه يتخزن في Database:

```java
@Transient
private String temporaryMessage;
```

يعني الـ Variable ده مش هيكون Database Column.

مثلاً عندك Student وعايز تعمل Message مؤقتة للعرض بس.

### @Enumerated

لو عندك Enum:

```java
public enum StudentStatus {
    ACTIVE,
    INACTIVE,
    GRADUATED
}
```

داخل Student:

```java
@Enumerated(EnumType.STRING)
private StudentStatus status;
```

ليه استخدمنا `STRING`؟

عشان Database تخزن:

```text
ACTIVE
```

بدل رقم زي:

```text
0
```

ودي طريقة أفضل غالبًا، لأن تغيير ترتيب عناصر Enum مش هيغير معنى البيانات القديمة.

### @Temporal

دي Annotation قديمة للتعامل مع `java.util.Date` و`Calendar`.

في Java الحديثة بنفضل استخدام:

```java
private LocalDate birthDate;

private LocalDateTime createdAt;
```

مع JPA الحديثة مش محتاجين `@Temporal` مع أنواع Java Time دي.

---

## 9. Complete Student Entity

دلوقتي نجمع كل اللي اتعلمناه:

```java
package com.example.university.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    // Primary key generated automatically
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Student name cannot be null
    @Column(nullable = false, length = 100)
    private String name;

    // Email must be unique
    @Column(nullable = false, unique = true)
    private String email;

    // Student age
    private Integer age;

    // Default constructor required by JPA
    public Student() {
    }

    // Constructor
    public Student(String name, String email, Integer age) {
        this.name = name;
        this.email = email;
        this.age = age;
    }

    // Getters and Setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }
}
```

**ليه محتاجين No-Args Constructor؟**

JPA محتاجة تقدر تنشئ Objects من الـ Entity عن طريق Reflection، وعشان كده لازم يكون فيه No-Args Constructor مناسب، وغالبًا بنخليه `public` أو `protected`.

---

## 10. What is Repository?

وصلنا لواحدة من أهم أجزاء Spring Data JPA.

الـ Repository هي الطبقة المسؤولة عن التعامل مع البيانات في Database.

يعني بدل ما تكتب SQL لكل عملية، بتعمل Repository Interface.

اعمل Package اسمه `repository`، وبعدين اعمل `StudentRepository.java`:

```java
package com.example.university.repository;

import com.example.university.entity.Student;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository
        extends JpaRepository<Student, Long> {

}
```

خلينا نفهم السطر ده:

```java
extends JpaRepository<Student, Long>
```

عندنا نوعين Generic Parameters:

- `Student`: الـ Entity اللي الـ Repository هتتعامل معاها.
- `Long`: نوع الـ Primary Key بتاع الـ Entity.

يعني:

```java
JpaRepository<EntityType, IDType>
```

بمجرد ما تعمل Interface دي، Spring Data JPA بتوفرلك مجموعة كبيرة من Methods جاهزة.

والأهم: **مش محتاج تكتب Implementation بنفسك!**

---

## 11. JpaRepository vs CrudRepository vs PagingAndSortingRepository

فيه أكتر من Repository Interface:

| Interface                  | Main purpose                   |
| -------------------------- | ------------------------------ |
| Repository                 | Base marker interface          |
| CrudRepository             | CRUD operations                |
| PagingAndSortingRepository | Pagination and Sorting         |
| JpaRepository              | JPA-specific operations + CRUD |

في إصدارات Spring Data الحديثة، `JpaRepository` بيوفرلك العمليات دي مباشرة، وبيجمع إمكانيات مهمة للـ CRUD والـ Pagination والـ Sorting.

عشان كده في معظم مشاريع Spring Data JPA بنستخدم:

```java
public interface StudentRepository
        extends JpaRepository<Student, Long> {
}
```

---

## 12. CRUD Operations

CRUD اختصار لأربع عمليات أساسية:

- **C**reate
- **R**ead
- **U**pdate
- **D**elete

ودي أهم عمليات التعامل مع أي Database.

### A. Create — Save

لو عايز تضيف طالب جديد:

```java
Student student = new Student(
    "Ahmed",
    "ahmed@gmail.com",
    20
);

studentRepository.save(student);
```

الـ `save()` بتاخد Object من نوع Student وتخزنه في Database.

ممكن تتخيل إنها هتنفذ SQL شبه ده:

```sql
INSERT INTO students (name, email, age)
VALUES ('Ahmed', 'ahmed@gmail.com', 20);
```

### B. Read — Find All

لو عايز تعرض كل الطلاب:

```java
List<Student> students =
        studentRepository.findAll();
```

هترجعلك List فيها كل الطلاب.

مثلاً:

```java
for (Student student : students) {

    System.out.println(student.getName());

}
```

### C. Read — Find By ID

لو عايز طالب معين باستخدام الـ ID:

```java
Optional<Student> student =
        studentRepository.findById(1L);
```

ليه رجعت `Optional<Student>` مش `Student` مباشرة؟

لأن الطالب ممكن يكون موجود، وممكن ميكونش موجود.

`Optional` بيساعدنا نتعامل مع احتمال عدم وجود القيمة بدل ما نفترض إنها موجودة.

مثال:

```java
Optional<Student> student =
        studentRepository.findById(1L);

if (student.isPresent()) {

    System.out.println(student.get().getName());

} else {

    System.out.println("Student not found");

}
```

وفي طريقة مختصرة:

```java
Student student = studentRepository.findById(1L)
        .orElseThrow(() ->
            new RuntimeException("Student not found")
        );
```

هنا لو الطالب مش موجود، هيحصل Exception.

### D. Update — Save

دي نقطة مهمة جدًا.

في Spring Data JPA، الـ `save()` ممكن تستخدمها للإضافة والتعديل.

مثال:

```java
Student student = studentRepository.findById(1L)
        .orElseThrow();

student.setName("Mohamed");

student.setAge(23);

studentRepository.save(student);
```

النتيجة إن بيانات الطالب هتتعدل.

لكن في حالة الـ Entity اللي موجودة بالفعل وبتكون Managed داخل Transaction، Hibernate ممكن ينفذ UPDATE تلقائيًا من غير ما تحتاج تنادي `save()` تاني.

هنفهم النقطة دي في جزء [Transactions وDirty Checking](#30-dirty-checking).

### E. Delete — Delete By ID

لو عايز تمسح طالب:

```java
studentRepository.deleteById(1L);
```

ولو عايز تمسح Object معين:

```java
studentRepository.delete(student);
```

### F. Other Useful Methods

دي مجموعة Methods مهمة جدًا:

| Method               | What it does                            |
| -------------------- | --------------------------------------- |
| save(entity)         | Add or update an entity                 |
| saveAll(entities)    | Save multiple entities                  |
| findAll()            | Get all records                         |
| findById(id)         | Find by primary key                     |
| existsById(id)       | Check if ID exists                      |
| count()              | Count all records                       |
| delete(entity)       | Delete an entity                        |
| deleteById(id)       | Delete by ID                            |
| deleteAll()          | Delete all entities                     |
| flush()              | Synchronize persistence context with DB |
| saveAndFlush(entity) | Save and flush                          |

مثال:

```java
long totalStudents = studentRepository.count();

boolean exists = studentRepository.existsById(1L);
```

---

## 13. Query Methods — كتابة Queries من غير SQL

دي واحدة من أقوى مميزات Spring Data JPA.

تخيل عندك 1000 Student وعايز تجيب طالب اسمه Ahmed فقط.

بدل ما تجيب كل الطلاب وتعمل Filtering في Java، تقدر تخلي Repository تعمل Query مباشرة.

مثلاً:

```java
List<Student> findByName(String name);
```

لاحظ إننا كتبنا Method داخل Interface فقط.

Spring Data JPA بتفهم اسم الـ Method وبتنشئ Query مناسبة تلقائيًا.

مثلاً:

```java
studentRepository.findByName("Ahmed");
```

ممكن تتحول لاستعلام SQL مشابه:

```sql
SELECT *
FROM students
WHERE name = 'Ahmed';
```

### Query Method Naming Rules

فيه كلمات معينة بتستخدمها Spring Data عشان تفهم نوع الـ Query.

| Keyword      | Meaning                | Example                 |
| ------------ | ---------------------- | ----------------------- |
| findBy       | Search                 | findByName              |
| existsBy     | Check existence        | existsByEmail           |
| countBy      | Count                  | countByAge              |
| deleteBy     | Delete                 | deleteByAge             |
| And          | AND condition          | findByNameAndAge        |
| Or           | OR condition           | findByNameOrAge         |
| Between      | Range                  | findByAgeBetween        |
| GreaterThan  | Greater than           | findByAgeGreaterThan    |
| LessThan     | Less than              | findByAgeLessThan       |
| Like         | Pattern matching       | findByNameLike          |
| Containing   | Contains               | findByNameContaining    |
| StartingWith | Starts with            | findByNameStartingWith  |
| EndingWith   | Ends with              | findByNameEndingWith    |
| In           | Match values in a list | findByAgeIn             |
| OrderBy      | Sorting                | findByAgeOrderByNameAsc |
| IgnoreCase   | Case insensitive       | findByNameIgnoreCase    |
| IsNull       | Null values            | findByEmailIsNull       |
| IsNotNull    | Not null values        | findByEmailIsNotNull    |
| Distinct     | Unique results         | findDistinctByAge       |

### Examples

اعمل Repository بالشكل ده:

```java
public interface StudentRepository
        extends JpaRepository<Student, Long> {

    // Find students by exact name
    List<Student> findByName(String name);

    // Find students by email
    Optional<Student> findByEmail(String email);

    // Find students older than a given age
    List<Student> findByAgeGreaterThan(Integer age);

    // Find students between two ages
    List<Student> findByAgeBetween(Integer min, Integer max);

    // Find students whose names contain a word
    List<Student> findByNameContaining(String word);

    // Find students by name AND age
    List<Student> findByNameAndAge(String name, Integer age);

    // Find students by name OR age
    List<Student> findByNameOrAge(String name, Integer age);

    // Check whether an email exists
    boolean existsByEmail(String email);

    // Count students with a specific age
    long countByAge(Integer age);

    // Find students ordered by age ascending
    List<Student> findAllByOrderByAgeAsc();

    // Find students ordered by age descending
    List<Student> findAllByOrderByAgeDesc();

}
```

#### Let's understand some examples

**Example 1: findByAgeGreaterThan**

```java
studentRepository.findByAgeGreaterThan(20);
```

يعني هات كل الطلاب اللي عمرهم أكبر من 20.

```sql
SELECT *
FROM students
WHERE age > 20;
```

**Example 2: findByNameContaining**

```java
studentRepository.findByNameContaining("ah");
```

ممكن يرجع: Ahmed, Mahmoud, Shahd — حسب البيانات الموجودة.

```sql
SELECT *
FROM students
WHERE name LIKE '%ah%';
```

**Example 3: findByAgeBetween**

```java
studentRepository.findByAgeBetween(18, 25);
```

يعني هات الطلاب اللي عمرهم من 18 إلى 25، والحدين داخلين في النطاق.

```sql
SELECT *
FROM students
WHERE age BETWEEN 18 AND 25;
```

**Example 4: findByNameAndAge**

```java
studentRepository.findByNameAndAge("Ahmed", 20);
```

يعني:

```sql
SELECT *
FROM students
WHERE name = 'Ahmed'
AND age = 20;
```

#### Important Note

اسم الـ Property لازم يطابق اسم الـ Field الموجود في Java Entity، مش بالضرورة اسم العمود في Database.

مثلاً لو عندك:

```java
@Column(name = "student_name")
private String name;
```

تكتب:

```java
findByName(String name);
```

مش:

```java
findByStudentName(String name);
```

لأن Spring Data JPA بتفهم أسماء الـ Java Properties.

---

# PART 3 — RELATIONSHIPS BETWEEN TABLES

دي من أهم وأصعب أجزاء JPA، فهنمشي فيها واحدة واحدة.

في أي Database، الجداول ممكن تكون مرتبطة ببعض.

مثلاً عندنا University System. عندنا:

- Students
- Courses
- Departments

الطالب ممكن يكون تابع لقسم، وممكن يسجل في أكتر من Course.

لازم نفهم أربع علاقات أساسية:

1. One-to-One
2. One-to-Many
3. Many-to-One
4. Many-to-Many

---

## 14. One-to-One Relationship

يعني إيه One-to-One؟

يعني كل Record في الجدول الأول مرتبط بـ Record واحد فقط في الجدول التاني.

مثال: كل Student عنده Passport واحد، وكل Passport تابع لطالب واحد.

عندنا جدولين:

**Student**

| id | name  |
| -- | ----- |
| 1  | Ahmed |
| 2  | Sara  |

**Passport**

| id | passport_number | student_id |
| -- | --------------- | ---------- |
| 1  | A12345          | 1          |
| 2  | B67890          | 2          |

لاحظ إن `student_id` في Passport هو Foreign Key.

> **Foreign Key:** هو عمود في جدول بيشير إلى Primary Key في جدول تاني. بنستخدمه عشان نربط الجداول ببعض.

### Java Implementation

**Student Entity:**

```java
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToOne
    @JoinColumn(name = "passport_id")
    private Passport passport;

    public Student() {
    }

    // Getters and Setters
}
```

**Passport Entity:**

```java
@Entity
public class Passport {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String passportNumber;

    public Passport() {
    }

    // Getters and Setters
}
```

هنا الـ Foreign Key موجود في جدول Student وبيشير إلى Passport.

`@JoinColumn` بتحدد العمود المسؤول عن العلاقة.

```java
@JoinColumn(name = "passport_id")
```

ولو عايز تمنع ربط أكتر من Student بنفس Passport، الـ One-to-One mapping بتدعم ده، والـ Database schema المفروض يكون فيه UNIQUE constraint على الـ Foreign Key.

---

## 15. One-to-Many Relationship

دي معناها إن Record واحد في Table ممكن يكون مرتبط بأكتر من Record في Table تاني.

مثال: Department واحد فيه Students كتير.

**Department**

| id | name                |
| -- | ------------------- |
| 1  | Computer Science    |
| 2  | Information Systems |

**Students**

| id | name  | department_id |
| -- | ----- | ------------- |
| 1  | Ahmed | 1             |
| 2  | Sara  | 1             |
| 3  | Ali   | 2             |

القسم الأول فيه طالبين. القسم الثاني فيه طالب واحد.

### Java Implementation

**Department Entity:**

```java
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany
    private List<Student> students;

    public Department() {
    }

}
```

لكن في الحالة دي JPA ممكن تعمل Join Table منفصلة.

في التطبيق الحقيقي غالبًا الأفضل نستخدم `mappedBy` مع علاقة Many-to-One في Student.

هنشرحها مع بعض دلوقتي.

---

## 16. Many-to-One Relationship

يعني Records كتير من Table ممكن يرتبطوا بـ Record واحد في Table تاني.

مثلاً:

- Ahmed تابع لقسم Computer Science.
- Sara تابعة لقسم Computer Science.
- Ali تابع لقسم Information Systems.

يعني Students كتير تابعين لنفس Department.

### Java Implementation

**في Student:**

```java
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;

    public Student() {
    }

}
```

**في Department:**

```java
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(mappedBy = "department")
    private List<Student> students;

    public Department() {
    }

}
```

### نفهم mappedBy

دي مهمة جدًا.

```java
@OneToMany(mappedBy = "department")
```

معناها إن الـ Relationship متعرفة من الناحية التانية في Field اسمه `department` داخل Student.

يعني مين المسؤول عن الـ Foreign Key؟ الـ Student.

لأن الـ Student فيه:

```java
@JoinColumn(name = "department_id")
private Department department;
```

بالتالي Student هو الـ **Owning Side**. أما Department فهو الـ **Inverse Side**.

> **قاعدة مهمة:** في علاقة One-to-Many وMany-to-One بالشكل ده:
> - Many-to-One غالبًا هو Owning Side.
> - One-to-Many مع `mappedBy` هو Inverse Side.

### How to Add Student to Department

```java
Department department = new Department();

department.setName("Computer Science");

// Save department first
departmentRepository.save(department);

// Create a student
Student student = new Student();

student.setName("Ahmed");

// Connect student to department
student.setDepartment(department);

// Save student
studentRepository.save(student);
```

في الحالة دي الـ Foreign Key في Student هيكون ID بتاع Department.

### Important: Keep Both Sides in Sync

الأفضل تعمل Helper Method في Department:

```java
public void addStudent(Student student) {

    students.add(student);

    student.setDepartment(this);

}
```

كده بتحدث الطرفين مع بعض.

---

## 17. Many-to-Many Relationship

يعني كل Record في Table ممكن يرتبط بأكتر من Record في Table تاني، والعكس صحيح.

مثال:

- Student ممكن يسجل في Courses كتير.
- Course ممكن يكون فيه Students كتير.

في الحالة دي بنحتاج جدول ثالث اسمه **Junction Table** أو **Join Table**.

**Students**

| id | name  |
| -- | ----- |
| 1  | Ahmed |
| 2  | Sara  |

**Courses**

| id | course_name |
| -- | ----------- |
| 1  | Java        |
| 2  | Database    |

**Student_Courses**

| student_id | course_id |
| ---------- | --------- |
| 1          | 1         |
| 1          | 2         |
| 2          | 1         |

Ahmed مسجل في Java وDatabase. Sara مسجلة في Java.

### Java Implementation

**Student:**

```java
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @ManyToMany
    @JoinTable(
        name = "student_courses",

        joinColumns = @JoinColumn(
            name = "student_id"
        ),

        inverseJoinColumns = @JoinColumn(
            name = "course_id"
        )
    )
    private Set<Course> courses = new HashSet<>();

    public Student() {
    }

}
```

**Course:**

```java
@Entity
public class Course {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String courseName;

    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();

    public Course() {
    }

}
```

### Understand @JoinTable

```java
@JoinTable(
    name = "student_courses",
    joinColumns = @JoinColumn(name = "student_id"),
    inverseJoinColumns = @JoinColumn(name = "course_id")
)
```

- `name`: اسم الجدول الوسيط.
- `joinColumns`: الـ Foreign Key الخاص بالـ Entity الحالية، وهي Student.
- `inverseJoinColumns`: الـ Foreign Key الخاص بالـ Entity التانية، وهي Course.

### Why Set Instead of List?

استخدمنا:

```java
Set<Course>
```

لأن Set بتمنع تكرار نفس الـ Element داخل Collection.

لكن مهم تعرف إن ده مش بديل عن Database Constraints، ولازم تصميم الـ Join Table يمنع تكرار نفس Student-Course pair لو ده مطلوب.

### Adding a Course to a Student

```java
Student student = studentRepository.findById(1L)
        .orElseThrow();

Course course = courseRepository.findById(1L)
        .orElseThrow();

student.getCourses().add(course);

studentRepository.save(student);
```

كده الطالب اتسجل في الكورس.

> **ملاحظة مهمة:** لو العلاقة Many-to-Many فيها بيانات إضافية زي Enrollment Date أو Grade أو Status، الأفضل تعمل Entity مستقلة اسمها `Enrollment` بدل Many-to-Many مباشرة.

---

## 18. Cascade Types

خلينا نفترض إن عندك Department جواه Students.

وعايز تحفظ Department ومعاه الطلاب في نفس الوقت.

بدل ما تعمل Save لكل Student لوحده، تقدر تستخدم Cascade.

مثلاً:

```java
@OneToMany(
    mappedBy = "department",
    cascade = CascadeType.ALL
)
private List<Student> students = new ArrayList<>();
```

يعني إيه Cascade؟

يعني بعض العمليات اللي بتعملها على Parent Entity ممكن تنتقل تلقائيًا للـ Child Entities.

### CascadeType Values

| Type    | Meaning                |
| ------- | ---------------------- |
| PERSIST | Propagate persist      |
| MERGE   | Propagate merge        |
| REMOVE  | Propagate remove       |
| REFRESH | Propagate refresh      |
| DETACH  | Propagate detach       |
| ALL     | All cascade operations |

مثال:

```java
Department department = new Department();

department.setName("CS");

Student student = new Student();

student.setName("Ahmed");

department.addStudent(student);

departmentRepository.save(department);
```

مع `CascadeType.PERSIST` أو `ALL`، حفظ Department ممكن يحفظ Student المرتبط بيه تلقائيًا، بشرط إن العلاقة متضبطة من الطرفين.

> ⚠️ **Be careful**
>
> متستخدمش `CascadeType.REMOVE` أو `ALL` بشكل عشوائي، خصوصًا في Many-to-Many. حذف Parent ممكن يؤدي لحذف بيانات مش المفروض تتمسح.

---

## 19. Fetch Types — Lazy vs Eager

دي من أهم الحاجات اللي لازم تفهمها في العلاقات.

تخيل إنك جبت Department:

```java
Department department =
        departmentRepository.findById(1L).orElseThrow();
```

وعايز تعرف الطلاب اللي فيه.

السؤال: هل JPA هتجيب الطلاب تلقائيًا مع القسم؟ ولا لما تطلبهم فقط؟

هنا عندنا نوعين.

### LAZY

```java
@OneToMany(fetch = FetchType.LAZY)
private List<Student> students;
```

معناها إن JPA مش لازم تجيب Students وقت تحميل Department.

لما تطلب:

```java
department.getStudents();
```

ممكن تعمل Query إضافية عشان تجيب الطلاب، بشرط إن الـ Persistence Context لسه مفتوح.

### EAGER

```java
@ManyToOne(fetch = FetchType.EAGER)
private Department department;
```

معناها إن العلاقة مطلوبة تكون محمّلة بشكل Eager، لكن مش شرط تكون بعملية SQL واحدة؛ الـ Provider ممكن يستخدم JOIN أو Queries إضافية.

### Comparison

| LAZY                                               | EAGER                       |
| -------------------------------------------------- | --------------------------- |
| تحميل عند الحاجة                                   | تحميل مطلوب عند جلب Entity  |
| ممكن يقلل البيانات غير الضرورية                    | ممكن يحمل بيانات مش محتاجها |
| مفيد للعلاقات الكبيرة                              | محتاج استخدام بحذر          |
| ممكن يسبب LazyInitializationException خارج Session | ممكن يسبب مشاكل أداء        |

الـ Default Fetch Types في JPA:

| Relationship | Default |
| ------------ | ------- |
| @OneToOne    | EAGER   |
| @ManyToOne   | EAGER   |
| @OneToMany   | LAZY    |
| @ManyToMany  | LAZY    |

غالبًا بنفضل استخدام LAZY للعلاقات، ونحدد البيانات اللي محتاجينها بشكل واضح باستخدام Fetch Joins أو Entity Graphs أو DTO Queries.

---

# PART 4 — ADVANCED QUERIES

## 20. @Query Annotation

أحيانًا أسماء الـ Query Methods بتكون طويلة جدًا، أو محتاج تكتب Query معقدة.

هنا بنستخدم `@Query`.

مثلاً:

```java
@Query("SELECT s FROM Student s WHERE s.age > :age")
List<Student> findStudentsOlderThan(
    @Param("age") Integer age
);
```

خلينا نفهم الكود.

### JPQL

الـ Query اللي كتبناها اسمها **JPQL**.

JPQL اختصار لـ Java Persistence Query Language.

هي شبه SQL، لكن بتتعامل مع Entity Classes وJava Properties بدل Database Tables وColumns.

لاحظ:

```text
SELECT s FROM Student s
```

هنا `Student` اسم الـ Entity، مش اسم الجدول.

وكمان:

```text
s.age
```

ده اسم الـ Field في Java، مش اسم العمود في Database بالضرورة.

### Parameters

```text
:age
```

ده Named Parameter. وبنربطه بـ:

```java
@Param("age")
```

مثال:

```java
studentRepository.findStudentsOlderThan(20);
```

هترجع الطلاب اللي عمرهم أكبر من 20.

---

## 21. More JPQL Examples

### Find by Name

```java
@Query("SELECT s FROM Student s WHERE s.name = :name")
List<Student> searchByName(@Param("name") String name);
```

### Find Students by Age Range

```java
@Query("""
    SELECT s FROM Student s
    WHERE s.age BETWEEN :min AND :max
""")
List<Student> findByAgeRange(
    @Param("min") Integer min,
    @Param("max") Integer max
);
```

### Count Students

```java
@Query("SELECT COUNT(s) FROM Student s")
long countAllStudents();
```

### Sort Students

```java
@Query("SELECT s FROM Student s ORDER BY s.age DESC")
List<Student> findStudentsSortedByAge();
```

### Find Students with Specific Conditions

```java
@Query("""
    SELECT s FROM Student s
    WHERE s.age >= :age
    AND s.name LIKE %:keyword%
""")
List<Student> searchStudents(
    @Param("age") Integer age,
    @Param("keyword") String keyword
);
```

---

## 22. Native SQL Queries

إيه الفرق بين JPQL و Native SQL؟

- JPQL بتتعامل مع Entities.
- Native SQL بتتعامل مع Database Tables بشكل مباشر.

مثال:

```java
@Query(
    value = "SELECT * FROM students WHERE age > :age",
    nativeQuery = true
)
List<Student> findStudentsUsingNativeSQL(
    @Param("age") Integer age
);
```

لاحظ:

```java
nativeQuery = true
```

دي بتقول لـ Spring Data JPA إن الاستعلام مكتوب SQL عادي.

### Comparison

| JPQL                           | Native SQL                          |
| ------------------------------ | ----------------------------------- |
| Uses Entity names              | Uses table names                    |
| Uses Java properties           | Uses column names                   |
| Database-independent بشكل أكبر | ممكن يكون مرتبط بنوع Database       |
| مناسب لمعظم الاستعلامات        | مناسب للاستعلامات الخاصة أو المعقدة |

> **نصيحة:** ابدأ بـ Query Methods وJPQL، واستخدم Native SQL لما تحتاج إمكانيات SQL خاصة أو تحسين معين.

---

## 23. Update and Delete Queries

ممكن تستخدم `@Modifying` مع `@Query` لتنفيذ UPDATE أو DELETE.

### Update Query

```java
@Modifying
@Transactional
@Query("""
    UPDATE Student s
    SET s.age = :age
    WHERE s.id = :id
""")
int updateStudentAge(
    @Param("id") Long id,
    @Param("age") Integer age
);
```

- الـ `@Modifying` بتوضح إن الاستعلام بيغير البيانات، مش مجرد SELECT.
- الـ `@Transactional` بتضمن تنفيذ العملية داخل Transaction.
- الـ Method بترجع عدد الـ Rows المتأثرة.

### Delete Query

```java
@Modifying
@Transactional
@Query("DELETE FROM Student s WHERE s.age < :age")
int deleteStudentsYoungerThan(
    @Param("age") Integer age
);
```

> **مهم:** عمليات Bulk Update وBulk Delete بتشتغل مباشرة على Database، وممكن متحدثش الـ Entities اللي موجودة بالفعل في Persistence Context. لو عندك Entities محمّلة قبل العملية، خد بالك من احتمال وجود بيانات قديمة في الذاكرة.

---

## 24. Sorting

تخيل إنك عندك طلاب كتير وعايز تعرضهم حسب العمر.

بدل ما تعمل Sorting في Java، ممكن تعملها من Database.

Spring Data JPA بتوفر `Sort`.

```java
Sort sort = Sort.by("age").ascending();

List<Student> students =
        studentRepository.findAll(sort);
```

ده معناه ترتيب تصاعدي.

### Descending

```java
Sort sort = Sort.by("age").descending();
```

### Multiple Fields

```java
Sort sort = Sort.by(
    Sort.Order.asc("name"),
    Sort.Order.desc("age")
);
```

يعني:

1. رتب حسب الاسم تصاعديًا.
2. لو فيه نفس الاسم، رتب حسب العمر تنازليًا.

لاحظ إننا بنستخدم أسماء Java Properties، مش أسماء أعمدة Database.

---

## 25. Pagination

تخيل عندك 100,000 Student.

هل منطقي تعرضهم كلهم في صفحة واحدة؟ أكيد لأ.

هنا بنستخدم **Pagination**، يعني نقسم البيانات إلى Pages.

مثلاً:

- Page 0: أول 10 طلاب.
- Page 1: الطلاب من 11 إلى 20.
- Page 2: الطلاب من 21 إلى 30.

Spring Data JPA بتوفر `Pageable`.

### Example

```java
Pageable pageable = PageRequest.of(0, 10);

Page<Student> students =
        studentRepository.findAll(pageable);
```

نفهم:

```java
PageRequest.of(0, 10)
```

- أول Parameter: Page Number.
- تاني Parameter: Page Size.

> **مهم:** رقم أول Page هو `0` مش `1`.

### Get Page Content

```java
List<Student> content = students.getContent();
```

### Get Total Pages

```java
int totalPages = students.getTotalPages();
```

### Get Total Elements

```java
long totalElements = students.getTotalElements();
```

### Check Next Page

```java
boolean hasNext = students.hasNext();
```

### Check Previous Page

```java
boolean hasPrevious = students.hasPrevious();
```

### Pagination with Sorting

```java
Pageable pageable = PageRequest.of(
    0,
    10,
    Sort.by("name").ascending()
);

Page<Student> students =
        studentRepository.findAll(pageable);
```

كده هات أول 10 طلاب بعد ترتيبهم حسب الاسم.

### Page vs Slice vs List

| Return type | Meaning                               |
| ----------- | ------------------------------------- |
| Page        | Content + total count + page metadata |
| Slice       | Content + هل فيه صفحة بعدها           |
| List        | البيانات فقط                          |

لو مش محتاج تعرف العدد الكلي للبيانات أو عدد الصفحات، `Slice` ممكن تكون أكثر كفاءة في بعض الحالات؛ لأنها مش محتاجة تعمل Count Query إضافية.

---

## 26. DTO — Data Transfer Object

دي نقطة مهمة جدًا في المشاريع الحقيقية.

تخيل إن عندك Student Entity:

```java
@Entity
public class Student {

    private Long id;

    private String name;

    private String email;

    private Integer age;

    private String password;

}
```

لما تعرض بيانات الطالب للـ Frontend، هل المفروض تبعت الـ Password؟ طبعًا لأ.

هنا بنستخدم **DTO**.

DTO اختصار لـ Data Transfer Object. هو Object مخصوص لنقل البيانات بين أجزاء التطبيق.

### Create StudentDTO

```java
public class StudentDTO {

    private Long id;

    private String name;

    private String email;

    public StudentDTO() {
    }

    public StudentDTO(Long id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }

    // Getters and Setters
}
```

لاحظ إننا مش حطينا age أو password.

### Using DTO with JPQL

```java
@Query("""
    SELECT new com.example.university.dto.StudentDTO(
        s.id,
        s.name,
        s.email
    )
    FROM Student s
""")
List<StudentDTO> findAllStudentDTOs();
```

هنا JPA بتنشئ StudentDTO Objects مباشرة من نتائج الاستعلام.

لازم الـ Constructor يكون مطابق لترتيب وأنواع البيانات الموجودة في Query.

### Why DTO?

- منع إرسال بيانات غير مطلوبة.
- تقليل حجم البيانات.
- فصل شكل البيانات اللي بنعرضها عن شكل الـ Entity.
- تسهيل التعامل مع REST APIs.

---

## 27. Projections

الـ Projection شبه DTO، لكن ليها طرق مختلفة لاختيار Fields معينة.

مثلاً بدل ما تجيب كل بيانات Student، إنت محتاج الاسم والإيميل فقط.

### Interface Projection

اعمل Interface:

```java
public interface StudentProjection {

    String getName();

    String getEmail();

}
```

وفي Repository:

```java
List<StudentProjection> findAllProjectedBy();
```

Spring Data JPA تقدر تستخدم الـ Getters الموجودة في الـ Interface عشان ترجع الحقول المطلوبة.

### DTO vs Projection

| DTO                                 | Projection                        |
| ----------------------------------- | --------------------------------- |
| Class أو Record                     | غالبًا Interface                  |
| ممكن تستخدم Constructor Expressions | Spring Data بتربط Getters بالحقول |
| مناسب لنقل البيانات وتشكيلها        | مناسب لاختيار Fields معينة بسهولة |

---

## 28. Specifications

تخيل إن عندك Search Form فيه:

- Name
- Minimum Age
- Maximum Age
- Email

والمستخدم ممكن يكتب شرط واحد أو أكتر.

مش منطقي تعمل Method لكل احتمال. مثلاً:

```java
findByNameAndAgeAndEmail(...)
findByNameAndAge(...)
findByNameAndEmail(...)
```

وهكذا.

هنا ممكن تستخدم **Specifications**. دي بتسمحلك تبني Query Conditions بشكل Dynamic.

### Step 1: Add JpaSpecificationExecutor

```java
public interface StudentRepository
        extends JpaRepository<Student, Long>,
                JpaSpecificationExecutor<Student> {

}
```

### Step 2: Create Specification

```java
public class StudentSpecifications {

    public static Specification<Student> hasName(String name) {

        return (root, query, builder) ->
                builder.equal(root.get("name"), name);
    }

    public static Specification<Student> ageGreaterThan(Integer age) {

        return (root, query, builder) ->
                builder.greaterThan(root.get("age"), age);
    }

}
```

### Step 3: Combine Specifications

```java
Specification<Student> spec =
        Specification.where(
            StudentSpecifications.hasName("Ahmed")
        ).and(
            StudentSpecifications.ageGreaterThan(20)
        );

List<Student> students =
        studentRepository.findAll(spec);
```

النتيجة: الطلاب اللي اسمهم Ahmed وعمرهم أكبر من 20.

دي ميزة مفيدة جدًا لما تعمل Advanced Search في مشاريع كبيرة.

---

# PART 5 — ADVANCED CONCEPTS

## 29. What is a Transaction?

دي من أهم المفاهيم في التعامل مع Databases.

Transaction معناها مجموعة عمليات بتتنفذ كوحدة واحدة.

تخيل إنك بتعمل عملية تحويل فلوس بين حسابين.

عندك:

- Account A فيه 1000 جنيه.
- Account B فيه 500 جنيه.

عايز تحول 200 جنيه من A إلى B.

المفروض يحصل:

1. نخصم 200 من A.
2. نضيف 200 إلى B.

لو العملية الأولى نجحت والتانية فشلت، هتكون الفلوس اختفت!

عشان كده لازم العمليتين يكونوا داخل Transaction واحدة.

### ACID Properties

الـ Transactions بتعتمد على أربع خصائص أساسية:

| Property    | Meaning                                      |
| ----------- | -------------------------------------------- |
| Atomicity   | كل العمليات تنجح مع بعض أو تفشل مع بعض       |
| Consistency | البيانات تفضل ملتزمة بقيود وقواعد Database   |
| Isolation   | العمليات المتزامنة متأثرش ببعض بشكل غير صحيح |
| Durability  | التغييرات اللي تم اعتمادها تفضل محفوظة       |

### @Transactional

في Spring بنستخدم `@Transactional`.

مثال:

```java
@Service
public class StudentService {

    private final StudentRepository studentRepository;

    public StudentService(StudentRepository studentRepository) {
        this.studentRepository = studentRepository;
    }

    @Transactional
    public void updateStudent() {

        Student student = studentRepository
                .findById(1L)
                .orElseThrow();

        student.setName("Ahmed Mohamed");

        student.setAge(22);

    }
}
```

لما الـ Method تخلص بنجاح، Spring بتعمل Commit للـ Transaction.

ولو حصل Runtime Exception مناسب، غالبًا Spring بتعمل Rollback.

### Commit vs Rollback

- **Commit:** تثبيت التغييرات في Database.
- **Rollback:** إلغاء التغييرات اللي حصلت داخل Transaction.

> **ملحوظة مهمة:** Spring's default rollback behavior بيعمل Rollback مع Runtime Exceptions وErrors، لكن Checked Exceptions مش بتعمل Rollback افتراضيًا إلا لو حددت `rollbackFor` أو غيرت الإعدادات.

مثال:

```java
@Transactional(rollbackFor = Exception.class)
public void performOperation() throws Exception {
    // Database operations
}
```

---

## 30. Dirty Checking

دي واحدة من أقوى مميزات Hibernate وJPA.

خلينا نفترض إنك كتبت:

```java
@Transactional
public void updateStudent(Long id) {

    Student student = studentRepository.findById(id)
            .orElseThrow();

    student.setName("New Name");

}
```

لاحظ إننا معملناش:

```java
studentRepository.save(student);
```

ومع ذلك التعديل ممكن يتحفظ!

ليه؟

لأن Hibernate بتتابع التغييرات اللي بتحصل للـ Managed Entities داخل Persistence Context.

لما الـ Transaction تنتهي، Hibernate بتقارن الحالة الحالية بالحالة الأصلية، ولو لقت تغييرات، بتعمل UPDATE.

العملية دي اسمها: **Dirty Checking**

مثال SQL مشابه:

```sql
UPDATE students
SET name = 'New Name'
WHERE id = 1;
```

### Entity States

في JPA فيه أربع حالات مهمة للـ Entity:

**1. Transient**

Object جديد، لسه مش Managed ومش مرتبط بالـ Persistence Context.

**2. Managed / Persistent**

الـ Entity تحت إدارة Persistence Context، والتغييرات عليها ممكن تتحفظ تلقائيًا.

**3. Detached**

الـ Entity كانت Managed، لكن مبقتش تحت إدارة Persistence Context.

**4. Removed**

الـ Entity تم تحديدها للحذف من Database عند تنفيذ العملية المناسبة.

مثال على Transient:

```java
Student student = new Student();
student.setName("Ahmed");
```

مثال على Managed:

```java
Student student = studentRepository.findById(1L)
        .orElseThrow();
```

لو العملية حصلت داخل Transaction، فالـ Entity عادةً بتكون Managed.

مثال على Removed:

```java
studentRepository.delete(student);
```

---

## 31. Persistence Context

إيه هو Persistence Context؟

ده المكان اللي JPA بتدير فيه الـ Entities اللي بتتعامل معاها خلال Unit of Work.

يعني لما تجيب Entity من Database، JPA بتتابع حالتها.

مثلاً:

```java
Student student1 = studentRepository.findById(1L)
        .orElseThrow();

Student student2 = studentRepository.findById(1L)
        .orElseThrow();
```

داخل نفس Persistence Context، JPA بتضمن إن الـ Entity لنفس الـ ID بتمثل نفس الـ Managed Object.

يعني غالبًا:

```java
student1 == student2
```

هتكون `true` داخل نفس Persistence Context.

وده جزء من First-Level Cache.

### First-Level Cache

الـ First-Level Cache موجودة داخل Persistence Context.

لو جبت نفس Entity تاني بنفس الـ ID، ممكن JPA ترجع نفس الـ Object من غير ما تعمل SELECT جديد.

### Second-Level Cache

دي Cache اختيارية ممكن تتشارك بين Persistence Contexts، وبتحتاج Cache Provider وإعدادات مناسبة.

مش لازم تستخدمها في أول مشروع ليك.

---

## 32. N+1 Problem

دي من أهم مشاكل Performance في Spring Data JPA.

تخيل عندك:

- 1 Department.
- 100 Student تابعين ليه.

وجبت كل Departments:

```java
List<Department> departments =
        departmentRepository.findAll();
```

وبعدين عملت:

```java
for (Department department : departments) {

    System.out.println(department.getStudents().size());

}
```

لو عندك 100 Department والعلاقة Lazy، ممكن يحصل:

- Query واحدة تجيب Departments.
- Query إضافية لكل Department عشان تجيب Students.

يعني 101 Queries!

وده اسمه **N+1 Problem**.

### Solution 1: JOIN FETCH

```java
@Query("""
    SELECT DISTINCT d
    FROM Department d
    LEFT JOIN FETCH d.students
""")
List<Department> findAllWithStudents();
```

ده بيحمّل Departments والطلاب المرتبطين بيها عن طريق Fetch Join.

### Solution 2: EntityGraph

```java
@EntityGraph(attributePaths = {"students"})
List<Department> findAll();
```

ده بيقول لـ Spring Data JPA إنك عايز تحمل العلاقة مع الاستعلام ده.

### Solution 3: DTO Projection

لو محتاج بيانات معينة فقط، استخدم DTO Query بدل تحميل كل الـ Entities والعلاقات.

> **مهم:** مش كل مشكلة N+1 تتحل بإضافة JOIN FETCH بشكل عشوائي؛ لازم تختار طريقة التحميل المناسبة، خصوصًا لو عندك Collections كبيرة أو Pagination.

---

## 33. Auditing

تخيل إنك عايز تعرف:

- إمتى الطالب اتعمل؟
- إمتى آخر مرة اتعدل؟
- مين المستخدم اللي أنشأه؟
- مين آخر مستخدم عدله؟

Spring Data JPA بتوفر Auditing.

### Step 1: Enable Auditing

في Main Application:

```java
@SpringBootApplication
@EnableJpaAuditing
public class UniversityApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            UniversityApplication.class,
            args
        );

    }
}
```

### Step 2: Create Auditable Fields

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

}
```

### Step 3: Extend BaseEntity

```java
@Entity
public class Student extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

}
```

دلوقتي Spring Data JPA ممكن تدير `createdAt` و`updatedAt` تلقائيًا.

ولو عايز تعرف مين أنشأ الـ Entity، ممكن تستخدم `@CreatedBy` و`@LastModifiedBy` مع إعداد `AuditorAware`.

---

## 34. Optimistic Locking

تخيل إن موظفين فتحوا نفس Student Record في نفس الوقت.

الموظف الأول غير الاسم.

الموظف التاني غير العمر، لكن عنده نسخة قديمة من البيانات.

ممكن يحصل إن تعديل واحد يمسح تعديل التاني.

دي اسمها **Lost Update Problem**.

واحد من الحلول هو **Optimistic Locking**.

بنستخدم:

```java
@Version
private Long version;
```

مثال:

```java
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Version
    private Long version;

}
```

Hibernate بتستخدم عمود `version` لمتابعة التعديلات.

لو مستخدم حاول يعدل نسخة قديمة، ممكن يحصل `OptimisticLockException` بدل ما يتم الكتابة فوق تعديل المستخدم الآخر.

---

## 35. Entity Lifecycle Callbacks

JPA بتسمحلك تنفذ كود في مراحل معينة من حياة Entity.

| Annotation   | When it runs     |
| ------------ | ---------------- |
| @PrePersist  | Before inserting |
| @PostPersist | After inserting  |
| @PreUpdate   | Before updating  |
| @PostUpdate  | After updating   |
| @PreRemove   | Before deleting  |
| @PostRemove  | After deleting   |
| @PostLoad    | After loading    |

مثال:

```java
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @PrePersist
    public void beforeInsert() {

        System.out.println("Student is being inserted");

    }

    @PreUpdate
    public void beforeUpdate() {

        System.out.println("Student is being updated");

    }

}
```

ممكن تستخدم الـ Callbacks في حاجات معينة زي تجهيز بيانات قبل الحفظ.

لكن الأفضل تخلي Business Logic المهمة داخل Service Layer.

---

# PART 6 — BUILD A COMPLETE PROJECT

دلوقتي هنطبق اللي اتعلمناه في Project حقيقي صغير.

هنعمل **Student Management System** فيه العمليات دي:

1. Add Student.
2. Get All Students.
3. Get Student by ID.
4. Update Student.
5. Delete Student.
6. Search Students by Name.
7. Get Students with Pagination.

وهنستخدم Architecture منظمة فيها:

- Entity
- Repository
- Service
- Controller

---

## 36. Understanding the Layers

قبل ما نكتب الكود، لازم نفهم وظيفة كل Layer.

```text
Client / Postman / Frontend
        │  Sends HTTP Request
        ▼
Controller Layer   → Receives HTTP requests and returns responses
        ▼
Service Layer      → Contains business logic
        ▼
Repository Layer   → Communicates with Database
        ▼
Database           → Stores Students
```

### Controller

مسؤولة عن استقبال HTTP Requests.

مثلاً لما المستخدم يطلب:

```text
GET /students
```

الـ Controller تستقبل الطلب.

### Service

مسؤولة عن Business Logic.

مثلاً:

- التأكد إن الإيميل مش مستخدم قبل كده.
- التأكد إن الطالب موجود.
- تنفيذ قواعد التعديل.

### Repository

مسؤولة عن التعامل مع Database.

مثلاً:

```java
studentRepository.findAll();
```

### Entity

بتمثل Database Table.

---

## 37. Step 1 — Create Student Entity

هنستخدم الـ Student Entity اللي عملناها قبل كده، لكن هنا هنضيف Validation.

```java
package com.example.university.entity;

import jakarta.persistence.*;
import jakarta.validation.constraints.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank(message = "Name is required")
    @Column(nullable = false)
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    @Column(nullable = false, unique = true)
    private String email;

    @NotNull(message = "Age is required")
    @Min(value = 16, message = "Minimum age is 16")
    private Integer age;

    public Student() {
    }

    public Student(String name, String email, Integer age) {
        this.name = name;
        this.email = email;
        this.age = age;
    }

    // Getters and Setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }
}
```

> **ملحوظة:** لازم تضيف Spring Boot Validation Dependency للمشروع عشان تستخدم `@NotBlank` و`@Email` و`@Min`.

مثال في Maven:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

الـ Validation هنا بتفحص البيانات قبل تنفيذ العمليات، لكن Database Constraints لسه مهمة لحماية البيانات.

---

## 38. Step 2 — Create StudentRepository

```java
package com.example.university.repository;

import com.example.university.entity.Student;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;

public interface StudentRepository
        extends JpaRepository<Student, Long> {

    // Find students by name
    List<Student> findByName(String name);

    // Find student by email
    Optional<Student> findByEmail(String email);

    // Check if email already exists
    boolean existsByEmail(String email);

    // Search by part of the name
    List<Student> findByNameContainingIgnoreCase(String name);

}
```

لاحظ إننا مش عملنا Implementation للـ Methods. Spring Data JPA هتعمل ده تلقائيًا.

---

## 39. Step 3 — Create StudentService

اعمل Package اسمه `service`.

```java
package com.example.university.service;

import com.example.university.entity.Student;
import com.example.university.repository.StudentRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class StudentService {

    private final StudentRepository studentRepository;

    // Constructor Injection
    public StudentService(StudentRepository studentRepository) {
        this.studentRepository = studentRepository;
    }

    // Create a new student
    public Student addStudent(Student student) {

        // Check if email already exists
        if (studentRepository.existsByEmail(student.getEmail())) {

            throw new RuntimeException("Email already exists");

        }

        // Save student in database
        return studentRepository.save(student);
    }

    // Get all students
    public List<Student> getAllStudents() {

        return studentRepository.findAll();

    }

    // Get student by ID
    public Student getStudentById(Long id) {

        return studentRepository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Student not found")
                );
    }

    // Update student
    @Transactional
    public Student updateStudent(Long id, Student newStudent) {

        // Find existing student
        Student student = getStudentById(id);

        // Update student information
        student.setName(newStudent.getName());

        student.setEmail(newStudent.getEmail());

        student.setAge(newStudent.getAge());

        // Dirty checking will detect changes
        return student;
    }

    // Delete student
    public void deleteStudent(Long id) {

        // Check if student exists
        Student student = getStudentById(id);

        // Delete student
        studentRepository.delete(student);

    }

    // Search by name
    public List<Student> searchStudents(String name) {

        return studentRepository
                .findByNameContainingIgnoreCase(name);

    }
}
```

### نفهم @Service

```java
@Service
public class StudentService {
}
```

دي Annotation بتقول لـ Spring إن الـ Class دي Service Component.

Spring هتدير الـ Object بتاعها وتقدر تحقنه في Classes تانية باستخدام Dependency Injection.

### نفهم Constructor Injection

```java
public StudentService(StudentRepository studentRepository) {
    this.studentRepository = studentRepository;
}
```

إحنا محتاجين StudentRepository داخل StudentService.

بدل ما ننشئ Repository بإيدنا باستخدام `new`، بنسيب Spring توفرها وتحطها في Constructor.

دي اسمها **Dependency Injection**.

**ليه أفضل من Field Injection؟**

- أسهل في Unit Testing.
- بتوضح Dependencies بتاعة Class.
- بتسمح باستخدام `final`.
- بتخلي الـ Dependency المطلوبة واضحة من البداية.

---

## 40. Step 4 — Create StudentController

اعمل Package اسمه `controller`.

```java
package com.example.university.controller;

import com.example.university.entity.Student;
import com.example.university.service.StudentService;

import jakarta.validation.Valid;

import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/students")
public class StudentController {

    private final StudentService studentService;

    public StudentController(StudentService studentService) {
        this.studentService = studentService;
    }

    // Add student
    @PostMapping
    public Student addStudent(@Valid @RequestBody Student student) {

        return studentService.addStudent(student);

    }

    // Get all students
    @GetMapping
    public List<Student> getAllStudents() {

        return studentService.getAllStudents();

    }

    // Get student by ID
    @GetMapping("/{id}")
    public Student getStudentById(@PathVariable Long id) {

        return studentService.getStudentById(id);

    }

    // Update student
    @PutMapping("/{id}")
    public Student updateStudent(
            @PathVariable Long id,
            @Valid @RequestBody Student student) {

        return studentService.updateStudent(id, student);

    }

    // Delete student
    @DeleteMapping("/{id}")
    public String deleteStudent(@PathVariable Long id) {

        studentService.deleteStudent(id);

        return "Student deleted successfully";

    }

    // Search students
    @GetMapping("/search")
    public List<Student> searchStudents(
            @RequestParam String name) {

        return studentService.searchStudents(name);

    }
}
```

### نفهم أهم Controller Annotations

| Annotation      | Meaning                            |
| --------------- | ---------------------------------- |
| @RestController | Controller بترجع Response Data     |
| @RequestMapping | تحديد Base URL                     |
| @GetMapping     | استقبال GET Request                |
| @PostMapping    | استقبال POST Request               |
| @PutMapping     | استقبال PUT Request                |
| @DeleteMapping  | استقبال DELETE Request             |
| @RequestBody    | تحويل Request JSON إلى Java Object |
| @PathVariable   | قراءة قيمة من URL                  |
| @RequestParam   | قراءة Query Parameter              |
| @Valid          | تشغيل Validation                   |

---

## 41. Step 5 — Test the Project with Postman

دلوقتي شغل Spring Boot Application.

هنفترض إن التطبيق شغال على: `http://localhost:8080`

### A. Add Student

**POST** `http://localhost:8080/students`

اختار Body → raw → JSON:

```json
{
    "name": "Ahmed",
    "email": "ahmed@gmail.com",
    "age": 20
}
```

الـ Response المتوقع:

```json
{
    "id": 1,
    "name": "Ahmed",
    "email": "ahmed@gmail.com",
    "age": 20
}
```

### B. Get All Students

**GET** `http://localhost:8080/students`

Response:

```json
[
    {
        "id": 1,
        "name": "Ahmed",
        "email": "ahmed@gmail.com",
        "age": 20
    }
]
```

### C. Get Student by ID

**GET** `http://localhost:8080/students/1`

### D. Update Student

**PUT** `http://localhost:8080/students/1`

Body:

```json
{
    "name": "Ahmed Mohamed",
    "email": "ahmed@gmail.com",
    "age": 22
}
```

### E. Delete Student

**DELETE** `http://localhost:8080/students/1`

### F. Search Student

**GET** `http://localhost:8080/students/search?name=ahmed`

هيجيب الطلاب اللي أسماؤهم بتحتوي على Ahmed، بدون حساسية لحالة الأحرف.

### ملحوظة مهمة عن المشروع

الكود السابق مناسب للتعلم وفهم الطبقات الأساسية، لكن في Production Project الأفضل نضيف:

- Request DTO وResponse DTO بدل استقبال Entity مباشرة.
- Global Exception Handler باستخدام `@RestControllerAdvice`.
- HTTP Status Codes مناسبة باستخدام `ResponseEntity`.
- Validation للإيميل المكرر، مع الاعتماد على Unique Constraint في Database أيضًا.
- Pagination بدل إرجاع كل الطلاب.
- Security عند الحاجة.

مثلاً، لو الطالب مش موجود، الأفضل نرجع HTTP `404 Not Found` بدل Runtime Exception عامة، ولو البيانات غير صحيحة نرجع `400 Bad Request`.

---

# PART 7 — IMPORTANT BEST PRACTICES

## 42. Best Practices in Spring Data JPA

دي قواعد مهمة تخليك تكتب كود منظم واحترافي.

**1. استخدم Service Layer**

متخليش Controller تتعامل مباشرة مع Repository في المشاريع المتوسطة والكبيرة.

**2. استخدم DTOs**

متعرضش Entities مباشرة في كل الحالات، خصوصًا مع العلاقات؛ لأن ده ممكن يسبب Serialization Problems وتسريب بيانات غير مطلوبة.

**3. استخدم LAZY Fetching بحكمة**

متستخدمش EAGER على كل العلاقات.

**4. تجنب N+1 Problem**

استخدم Fetch Join أو Entity Graph أو DTO Projections حسب الحالة.

**5. استخدم Pagination**

متجيبش ملايين Records مرة واحدة.

**6. استخدم Transactions**

خصوصًا في العمليات اللي فيها أكتر من Database Operation.

**7. استخدم Database Constraints**

زي:

- Primary Key
- Foreign Key
- Unique
- Not Null

الـ Validation في Java لوحدها مش كفاية.

**8. تجنب deleteAll() بدون داعٍ**

دي بتمسح كل البيانات الموجودة في الـ Repository.

**9. استخدم Constructor Injection**

بدل Field Injection.

**10. استخدم Migrations في Production**

متعتمدش على `ddl-auto=update` كوسيلة لإدارة Schema في Production.

---

## 43. Common Mistakes

| Mistake                     | Why it's wrong                                             |
| --------------------------- | ---------------------------------------------------------- |
| Forgetting @Entity          | JPA won't recognize the class as an Entity                 |
| Forgetting @Id              | Entity must have an identifier                             |
| Wrong ID type in Repository | Can cause type errors                                      |
| Wrong property in findBy    | Spring can't resolve the property                          |
| Forgetting @Modifying       | Update/Delete @Query won't be treated as modifying queries |
| Missing Transaction         | Some operations may fail or behave unexpectedly            |
| Using EAGER everywhere      | Can cause performance issues                               |
| Infinite JSON recursion     | Common with bidirectional relationships                    |
| Using create in production  | May destroy existing tables/data                           |
| Ignoring N+1                | Can produce too many SQL queries                           |

### مشكلة Infinite Recursion

مثلاً عندك:

```text
Student -> Department -> Students -> Department
```

لو رجعت Entity مباشرة كـ JSON، ممكن يحصل Infinite Recursion.

حلول ممكنة:

- DTOs (غالبًا أفضل حل).
- `@JsonManagedReference` و`@JsonBackReference`.
- `@JsonIgnore` في الحالات المناسبة.

---

# PART 8 — INTERVIEW QUESTIONS

دي أسئلة مهمة جدًا ممكن تقابلك في Interview أو امتحان Spring Data JPA.

## 44. Basic Questions

**Q1. What is Spring Data JPA?**

هي جزء من Spring Framework بتسهّل التعامل مع Database باستخدام JPA، وبتوفر Repository Interfaces وMethods جاهزة للـ CRUD والـ Queries.

**Q2. What is JPA?**

JPA is a specification that defines how Java objects are mapped to relational databases.

**Q3. What is Hibernate?**

Hibernate is an ORM framework and a popular implementation of the JPA specification.

**Q4. What is an Entity?**

An Entity is a Java class mapped to a database table using `@Entity`.

**Q5. What is @Id?**

It identifies the Primary Key of an Entity.

**Q6. What is @GeneratedValue?**

It defines how the Primary Key is generated.

**Q7. What is JpaRepository?**

An interface that provides ready-to-use database operations such as save, findAll, findById, and deleteById.

**Q8. What is the difference between save() and saveAll()?**

- `save()`: Saves one Entity.
- `saveAll()`: Saves multiple Entities.

**Q9. Why does findById() return Optional?**

Because the requested Entity might not exist in the Database.

**Q10. What is a Foreign Key?**

A column that references a Primary Key in another table.

## 45. Intermediate Questions

**Q11. What is the difference between @OneToMany and @ManyToOne?**

- OneToMany: One record is associated with multiple records.
- ManyToOne: Multiple records are associated with one record.

**Q12. What is mappedBy?**

It identifies the inverse side of a bidirectional relationship and specifies the owning field.

**Q13. What is CascadeType.ALL?**

It propagates all supported cascade operations from one Entity to related Entities.

**Q14. What is the difference between LAZY and EAGER?**

- LAZY: Association loading can be delayed until accessed.
- EAGER: Association is required to be loaded as part of fetching the Entity.

**Q15. What is JPQL?**

A query language that operates on JPA Entities and their properties instead of database tables and columns.

**Q16. What is Native Query?**

A query written directly in the SQL language of the underlying Database.

**Q17. What is @Transactional?**

It defines a transaction boundary for a method or class.

**Q18. What is Dirty Checking?**

Hibernate automatically detects changes to managed Entities and synchronizes them with the Database.

**Q19. What is Pagination?**

Dividing a large result set into smaller pages.

**Q20. What is DTO?**

An object designed to transfer selected data between application layers or between an API and its clients.

## 46. Advanced Questions

**Q21. What is the N+1 Problem?**

It occurs when one query loads a collection of parent Entities and additional queries are executed for each parent to load related data.

**Q22. How can you solve the N+1 Problem?**

- JOIN FETCH.
- EntityGraph.
- DTO Projections.
- Appropriate batch fetching.

**Q23. What is Persistence Context?**

It's the JPA-managed environment that tracks Entity states and changes during a unit of work.

**Q24. What is the First-Level Cache?**

It's the cache associated with a Persistence Context. It is enabled by default.

**Q25. What is Optimistic Locking?**

A concurrency control technique that detects conflicting updates, commonly using `@Version`.

**Q26. What is the difference between Page and Slice?**

- Page provides total elements and total pages.
- Slice provides information about whether another slice exists, without requiring the total count.

**Q27. What is the difference between JPQL and SQL?**

JPQL works with Entities and Java properties, while SQL works with database tables and columns.

**Q28. What is @Modifying?**

It tells Spring Data JPA that a declared query performs a modifying operation such as UPDATE or DELETE.

**Q29. What is @Version?**

It defines a version field used for optimistic locking.

**Q30. Why should we use DTO instead of returning Entities directly?**

For controlling exposed data, reducing unnecessary fields, and avoiding problems caused by Entity relationships and serialization.

---

# PART 9 — FINAL REVISION

## 47. Most Important Annotations Cheat Sheet

احتفظ بالجدول ده لأنه هيساعدك تراجع بسرعة.

| Annotation          | Purpose                           |
| ------------------- | --------------------------------- |
| `@Entity`           | Defines an Entity                 |
| `@Table`            | Defines table name                |
| `@Id`               | Defines Primary Key               |
| `@GeneratedValue`   | Generates Primary Key             |
| `@Column`           | Configures a column               |
| `@Transient`        | Excludes a field from persistence |
| `@Enumerated`       | Maps Enum values                  |
| `@OneToOne`         | One-to-One relationship           |
| `@OneToMany`        | One-to-Many relationship          |
| `@ManyToOne`        | Many-to-One relationship          |
| `@ManyToMany`       | Many-to-Many relationship         |
| `@JoinColumn`       | Defines Foreign Key column        |
| `@JoinTable`        | Defines Join Table                |
| `@Query`            | Defines custom query              |
| `@Param`            | Binds query parameters            |
| `@Modifying`        | Marks modifying query             |
| `@Transactional`    | Defines transaction boundary      |
| `@Version`          | Optimistic locking                |
| `@CreatedDate`      | Creation timestamp                |
| `@LastModifiedDate` | Last modification timestamp       |
| `@PrePersist`       | Callback before insert            |
| `@PreUpdate`        | Callback before update            |

## 48. Most Important Repository Methods

| Method              | Purpose                     |
| ------------------- | --------------------------- |
| `save()`            | Insert or update            |
| `saveAll()`         | Save multiple records       |
| `findAll()`         | Get all records             |
| `findById()`        | Find by ID                  |
| `existsById()`      | Check ID                    |
| `count()`           | Count records               |
| `delete()`          | Delete Entity               |
| `deleteById()`      | Delete by ID                |
| `findAll(Pageable)` | Get paginated results       |
| `findAll(Sort)`     | Get sorted results          |
| `flush()`           | Synchronize changes with DB |

## 49. The Complete Picture

خلينا نربط كل اللي اتعلمناه في Flow واحد:

1. User sends an HTTP Request.
2. Controller receives the request.
3. Controller calls Service.
4. Service applies business logic.
5. Service calls Repository.
6. Repository uses Spring Data JPA.
7. Hibernate generates database operations.
8. Database executes the operations.
9. Results return to the application.
10. Controller sends an HTTP Response.

**وده بالضبط الـ Flow اللي هتلاقيه في أغلب Spring Boot Applications اللي بتستخدم Spring Data JPA.**

---

# PART 10 — TEST YOUR UNDERSTANDING

عايزك تتأكد إنك فهمت مش مجرد قرأت الشرح.

دي 10 أسئلة MCQ من متوسط لصعب، وبعدها 5 Written Questions.

## Quiz — 10 MCQ

**1. What does `JpaRepository<Student, Long>` mean?**

- A. Student is the ID type and Long is the Entity
- B. Student is the Entity and Long is the ID type
- C. Both are Entity types
- D. It creates two database tables

**2. Which annotation defines the Primary Key?**

- A. `@Column`
- B. `@Entity`
- C. `@Id`
- D. `@GeneratedValue`

**3. What does `findByAgeGreaterThan(20)` return?**

- A. Students aged 20 or older
- B. Students aged exactly 20
- C. Students older than 20
- D. All students

**4. Which side usually owns a bidirectional OneToMany/ManyToOne relationship?**

- A. OneToMany side
- B. ManyToOne side
- C. Both sides equally
- D. Neither side

**5. What is the purpose of `mappedBy`?**

- A. Creates a new table
- B. Defines the inverse side of a relationship
- C. Generates a Primary Key
- D. Deletes a relationship

**6. Which query language uses Entity names instead of table names?**

- A. SQL
- B. JPQL
- C. JDBC
- D. HTML

**7. What does `FetchType.LAZY` mean?**

- A. Always load all relationships immediately
- B. Never load the relationship
- C. Load the association when needed
- D. Delete the association

**8. What does `@Transactional` provide?**

- A. Automatic table creation
- B. Transaction management
- C. Automatic JSON conversion
- D. Pagination

**9. What causes the N+1 problem?**

- A. Using too many Entities
- B. One initial query followed by additional queries for related records
- C. Using a Primary Key
- D. Using DTOs

**10. What is the purpose of `@Version`?**

- A. Generate IDs
- B. Enable pagination
- C. Support optimistic locking
- D. Define table names

<details>
<summary><b>Answer Key (جرب تجاوب الأول وبعدين اضغط هنا)</b></summary>

| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| - | - | - | - | - | - | - | - | - | - | -- |
| Answer | B | C | C | B | B | B | C | B | B | C |

</details>

---

## 50. Written Questions

حاول تجاوب بنفسك الأول، وبعدها قارن بإجابة النموذج.

**Question 1: Explain the difference between JPA, Hibernate, and Spring Data JPA.**

**Answer:**

- JPA is a specification that defines ORM rules.
- Hibernate is an implementation of JPA.
- Spring Data JPA simplifies database operations by providing Repository abstractions and ready-made methods.

**Question 2: Explain the difference between OneToMany and ManyToOne with an example.**

**Answer:**

A Department can have many Students, which represents OneToMany.

Many Students can belong to one Department, which represents ManyToOne.

**Question 3: What is the difference between LAZY and EAGER fetching?**

**Answer:**

LAZY delays loading an association until it is accessed, while EAGER requires the association to be loaded as part of fetching the Entity.

**Question 4: Explain the N+1 Problem and how to solve it.**

**Answer:**

The N+1 problem happens when an initial query loads parent records and additional queries are executed for each parent's related records.

It can be addressed using:

- JOIN FETCH.
- EntityGraph.
- DTO Projections.
- Batch fetching.

**Question 5: Explain the purpose of @Transactional and Dirty Checking.**

**Answer:**

`@Transactional` defines a transaction boundary and manages commit and rollback.

Dirty Checking automatically detects changes to managed Entities and synchronizes those changes with the Database.

---

# What should you learn next?

بعد ما تخلص Spring Data JPA، الترتيب المنطقي لتكملة Backend Development باستخدام Java هو:

1. **Spring Core** — Dependency Injection, IoC Container, Beans.
2. **Spring Boot** — Auto Configuration, REST APIs, Application Structure.
3. **Spring Data JPA** — Entities, Repositories, Relationships, Queries. ✅ *(Covered in this guide)*
4. **Spring Security** — Authentication, Authorization, JWT.
5. **Spring Boot Testing** — JUnit, Mockito, Integration Testing.
6. **Advanced Backend Development** — DTO Mapping, Exception Handling, Pagination, Caching, Docker.

> **نصيحتي:** متحاولش تحفظ كل الـ Annotations مرة واحدة. افهم الأول العلاقة بين Entity وRepository وService وDatabase، وبعدها طبق CRUD، وبعدها Relationships، وبعدها Queries وTransactions. أهم حاجة تعمل Project بإيدك وتكتب الكود بنفسك.

الخطوة العملية اللي أنصحك بيها بعد الشرح هي بناء **University Management System كامل** فيه Students وDepartments وCourses وEnrollments، مع كل العلاقات والـ CRUD والـ Search والـ Pagination، عشان تطبق كل المفاهيم اللي اتعلمتها في مشروع واحد.
