https://github.com/mohammadjahidulislam/https-github.com-mohammadjahidulislam-spring-boot-cognitive-skills-assessment

<div align="center">

# 🍃 Spring Boot Cognitive Skills Assessment

### *Spot the bug. Explain the why. Ship the fix.*

![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![REST](https://img.shields.io/badge/REST-API-0A66C2?style=for-the-badge)
![Questions](https://img.shields.io/badge/Questions-10%2F10-success?style=for-the-badge)

**Md Jahidul Islam** · `IT24018`
Mawlana Bhashani Science and Technology University
[![GitHub](https://img.shields.io/badge/GitHub-mohammadjahidulislam-181717?style=flat-square&logo=github)](https://github.com/mohammadjahidulislam)

</div>

---

## 🗺️ Overview

| # | Topic | Core bug | Core fix |
|:-:|:------|:---------|:---------|
| 1 | 🚀 Framework | No `@SpringBootApplication` | Add annotation + imports + `args` |
| 2 | 🏷️ Stereotypes | `@Repository` on a service; repository not a bean | `@Service` + `@Repository` |
| 3 | 💉 Dependency Injection | Field is `null` inside constructor | Constructor injection / `@PostConstruct` |
| 4 | ⚖️ DI Ambiguity | Two `Notifier` beans | `@Primary` / `@Qualifier` |
| 5 | 🔄 IoC | `new AppConfig()` bypasses container | Inject the `DataSource` bean |
| 6 | 🗃️ JPA Entity | No `@Id`, missing `;` | `@Id` + `@GeneratedValue` + `;` |
| 7 | 📦 JPA Repository | Class instead of interface | `interface … JpaRepository<Student, Long>` |
| 8 | 🔌 JDBC | SQL injection + leaked resources | `PreparedStatement` + try-with-resources |
| 9 | 🌐 REST Controller | `@Controller`, no `@PathVariable`/`@RequestBody` | `@RestController` + bindings |
| 10 | 📡 HTTP Semantics | `.get()`, `POST /delete`, plain `200` | `orElseThrow`, `DELETE`, `204` |

> **How to read each answer:** 🐞 *What is wrong* → 🔍 *Why it fails* → ✅ *The fix*

---

## 1️⃣ Framework Basics — Main Class

### 🐞 What is wrong
1. `@SpringBootApplication` is missing.
2. The imports for `SpringApplication` and the annotation are missing, so the code does not compile.
3. `args` is not passed to `run`.

### 🔍 Why it fails
Without `@SpringBootApplication` there is no `@EnableAutoConfiguration`, no `@ComponentScan` and no `@Configuration`. No beans are scanned and no embedded server starts, so it is not a working Spring Boot application. Without `args`, command-line properties such as `--server.port=9090` are ignored.

```mermaid
flowchart LR
    A["@SpringBootApplication"] --> B["@SpringBootConfiguration"]
    A --> C["@EnableAutoConfiguration"]
    A --> D["@ComponentScan"]
```

### ✅ The fix
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## 2️⃣ Annotation — Stereotypes

### 🐞 What is wrong
1. `OrderService` uses `@Repository`. It is business logic, so it must be `@Service`.
2. `OrderRepository` has **no stereotype**, so it is not a bean.
3. Field injection makes testing harder.

### 🔍 Why it fails
Component scanning only registers classes that carry a stereotype. `OrderRepository` is ignored, so injection fails with
`UnsatisfiedDependencyException` / `NoSuchBeanDefinitionException: No qualifying bean of type 'OrderRepository'`.

| Annotation | Layer |
|---|---|
| `@Controller` / `@RestController` | Web |
| `@Service` | Business logic |
| `@Repository` | Data access (adds exception translation) |
| `@Component` | Generic bean |

### ✅ The fix
```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## 3️⃣ Dependency Injection

### 🐞 What is wrong
`gateway.init()` is called inside the constructor, but `gateway` is injected **after** the constructor finishes.

### 🔍 Runtime error
`NullPointerException`, wrapped in `BeanCreationException`.

```mermaid
flowchart LR
    A["1. Constructor runs"] --> B["2. Field / setter injection"] --> C["3. @PostConstruct"] --> D["4. Bean ready"]
    A -. "gateway is still null here" .-> X["💥 NullPointerException"]
```

### ✅ Fix 1 — Constructor injection
```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

### ✅ Fix 2 — Lifecycle callback
```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct            // jakarta.annotation.PostConstruct
    public void init() {
        gateway.init();
    }
}
```

---

## 4️⃣ Dependency Injection — Ambiguity

### 🐞 What is wrong
`EmailNotifier` and `SmsNotifier` are both `Notifier` beans, and `AlertService` asks for just one.

### 🔍 Exception at startup
`UnsatisfiedDependencyException` caused by
`NoUniqueBeanDefinitionException: expected single matching bean but found 2: emailNotifier, smsNotifier`.

### ✅ Fix 1 — `@Primary`
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

### ✅ Fix 2 — `@Qualifier`
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
*(Bonus: inject `List<Notifier>` to use every implementation.)*

---

## 5️⃣ IoC — Bean Configuration

### 🐞 What is wrong
`new AppConfig().dataSource()` creates the configuration object by hand.

### 🔍 Why it breaks IoC
- The class takes control of object creation instead of letting the **container** do it.
- `new AppConfig()` is a plain object, not the Spring CGLIB proxy, so the `@Bean` method is a normal method call.
- **Every call creates a new `HikariDataSource`** (a new connection pool each time), which gives no singleton.
- There are no lifecycle callbacks, so the pool is never closed on shutdown.
- `new HikariDataSource()` has no URL, user or password, so it cannot connect.

### ✅ The fix
```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        ds.setUsername("root");
        ds.setPassword("password");
        return ds;
    }
}

@Service
public class ReportService {

    private final DataSource ds;          // the single, shared bean

    public ReportService(DataSource ds) {
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

---

## 6️⃣ JPA — Entity Mapping

### 🐞 Errors found (5)
| # | Error | Why it matters |
|:-:|---|---|
| 1 | Missing `;` after `private String email` | Syntax error, does not compile |
| 2 | No `@Id` on `id` | Entity has no primary key, so Hibernate rejects it |
| 3 | No `@GeneratedValue` | The id would have to be assigned manually |
| 4 | No getters and setters | The data cannot be used by the application |
| 5 | Missing imports (`jakarta.persistence.*`) | Does not compile |

### ✅ The fix
```java
import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## 7️⃣ JPA — Repository

### 🐞 Errors found
| # | Error | Correct form |
|:-:|---|---|
| 1 | Declared as a `class` | Must be an `interface` |
| 2 | `class … extends JpaRepository` | `interface … extends JpaRepository` |
| 3 | `JpaRepository<Student>` | `JpaRepository<Student, Long>` (entity + id type) |
| 4 | `findByNameAndAge(String name)` | One parameter per property: `(String name, Integer age)` |
| 5 | `Student` has no `age` | Add an `age` field, otherwise `No property 'age' found` |

### ✅ The fix
```java
@Repository   // optional on Spring Data interfaces
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```
Also add `private Integer age;` (with getter and setter) to `Student`.

---

## 8️⃣ JDBC

### 🐞 The two major problems
| | Problem | Danger |
|---|---|---|
| 🔓 | **Security:** `city` is concatenated into the SQL | SQL injection, e.g. `' OR '1'='1` |
| 💧 | **Resources:** `Connection`, `Statement`, `ResultSet` are never closed | Connection leaks, pool exhaustion |

### ✅ Fix 1 — `PreparedStatement` + try-with-resources
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);                     // bound parameter
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

### ✅ Fix 2 — Spring `JdbcTemplate`
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## 9️⃣ REST API — Controller

### 🐞 Errors found
| # | Error | Effect |
|:-:|---|---|
| 1 | `@Controller` instead of `@RestController` | The returned `User` is treated as a **view name**, not JSON |
| 2 | `getUser(Long id)` has no `@PathVariable` | `id` is `null`, so `GET /api/users/5` does not pass `5` |
| 3 | `create(User user)` has no `@RequestBody` | The JSON body is not deserialised, fields stay empty |
| 4 | Field injection, `POST` returns `200` | Use constructor injection and `201 Created` |

TurnItin:
<img width="1668" height="287" alt="Screenshot 2026-12-06 120918" src="https://github.com/user-attachments/assets/deff8d91-dc88-4547-a5ae-213a1498be61" />


### ✅ The fix
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## 🔟 REST API — HTTP Semantics and Error Handling

### 🐞 Problems found
| # | Problem | Result |
|:-:|---|---|
| 1 | `findById(id).get()` | `NoSuchElementException`, so the client gets `500` instead of `404` |
| 2 | `POST /delete/{id}` | Verb in the URI and the wrong method. Use `DELETE /{id}` |
| 3 | Returns `"deleted"` with `200` | A successful delete should return `204 No Content`; a missing item `404` |
| 4 | Field injection | Prefer constructor injection |

### 🧭 Status code cheat-sheet
| Action | Method | Success | Not found |
|---|---|---|---|
| Read | `GET /api/products/{id}` | `200 OK` | `404` |
| Create | `POST /api/products` | `201 Created` | n/a |
| Delete | `DELETE /api/products/{id}` | `204 No Content` | `404` |

### ✅ The fix
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Product not found: " + id));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            throw new ResponseStatusException(
                    HttpStatus.NOT_FOUND, "Product not found: " + id);
        }
        repo.deleteById(id);
    }
}


**Md Jahidul Islam** · `IT24018` · Mawlana Bhashani Science and Technology University

</div>




