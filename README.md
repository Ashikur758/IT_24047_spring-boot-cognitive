Name : MD . Ashikur Rhaman Ashik 
ID : IT-24047

# Spring Boot Cognitive Skills Assessment: Answers

---

## Q1. Framework Basics (Main Class)

**Errors**
1. `@SpringBootApplication` is missing. Without it there is no component scanning, no auto-configuration and no `@Configuration` processing. No embedded Tomcat starts, no controllers or beans are found, and the JVM just exits.
2. `SpringApplication` is not imported (`org.springframework.boot.SpringApplication`), so the code does not compile.
3. Minor: `args` is not passed to `run(...)`, so command-line properties are ignored.

**Fix**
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

## Q2. Annotation: Stereotypes

**Problems**
- `OrderService` is annotated with `@Repository`, but it is a service-layer class. It should be `@Service`. `@Repository` is for the persistence layer and adds persistence exception translation.
- `OrderRepository` has **no stereotype annotation** (`@Repository`/`@Component`), so component scanning never registers it as a bean. Injecting it fails with `UnsatisfiedDependencyException` caused by `NoSuchBeanDefinitionException: No qualifying bean of type OrderRepository`.
- Minor: field injection is discouraged, so use constructor injection.

**Fix**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {   // constructor injection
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

## Q3. Dependency Injection

**Error:** `NullPointerException` (wrapped in `BeanInstantiationException` at startup) in the constructor.
**Why:** Spring first instantiates the bean by calling the constructor and only afterwards injects `@Autowired` fields. When `gateway.init()` runs inside the constructor, `gateway` is still `null`. (`PaymentGateway` must also be a Spring bean.)

**Fix 1: constructor injection** (dependency is available inside the constructor)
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

**Fix 2: lifecycle callback** (runs after injection is complete)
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

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (reported as `UnsatisfiedDependencyException`) at startup.
**Cause:** Two beans (`EmailNotifier`, `SmsNotifier`) implement `Notifier`. Spring cannot decide which one to inject into `AlertService`.

**Fix 1: `@Primary`** on the default implementation
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`** at the injection point
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
(Alternatives: inject `List<Notifier>` / `Map<String, Notifier>` to use all of them, or name the parameter `emailNotifier` so it matches the bean name.)

---

## Q5. IoC: Bean Configuration

**What violates IoC:** `ReportService` creates its own dependency with `new AppConfig().dataSource()`. The class, not the container, controls object creation, so Spring's inversion of control is bypassed.

**Why it creates multiple instances / bypasses the container**
- `new AppConfig()` is a plain object, not the CGLIB-proxied `@Configuration` bean. The `@Bean` method therefore runs as an ordinary method call and returns a **brand-new `HikariDataSource`** on each call.
- Singleton scope is not respected, so there is a separate connection pool for each call and the pool is leaked.
- The object is not managed. There are no lifecycle callbacks (`close()`/destroy), no post-processing, and no property binding, and it is hard to mock in tests.

**Fix:** let the container inject the bean.
```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:...");
        ds.setUsername("...");
        ds.setPassword("...");
        return ds;
    }
}

@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {   // injected singleton managed by Spring
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```
(In Spring Boot you can also drop the custom bean and configure `spring.datasource.*` properties.)

---

## Q6. JPA: Entity Mapping

**Errors**
1. **Syntax:** `private String email` is missing a semicolon (`;`).
2. **No primary key:** `id` has no `@Id` (the entity fails with `No identifier specified for entity`). Add `@GeneratedValue(strategy = GenerationType.IDENTITY)` for an auto-generated key.
3. **Missing imports:** `jakarta.persistence.*` (or `javax.persistence.*` on older versions).
4. **No getters/setters** are provided, so the data is inaccessible and cannot be used by Spring or JSON. (Optional but expected.)
5. Minor: `@Column(name = "email")` is redundant because it matches the default. It could add `nullable`/`unique` constraints instead.

**Fix**
```java
import jakarta.persistence.*;

@Entity
@Table(name = "student")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email", unique = true)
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

## Q7. JPA: Repository

**Errors**
1. It is declared as a **class that `extends`**. A Spring Data repository must be an **interface** (`interface ... extends ...`).
2. **Generics:** `JpaRepository<T, ID>` needs two type arguments (entity and ID type): `JpaRepository<Student, Long>`.
3. **Derived query:** `findByNameAndAge` references two properties but takes **one** parameter. It needs `(String name, int age)`, and `Student` must have an `age` property.
4. `@Repository` is unnecessary on a Spring Data interface, because Spring Data detects it automatically.

**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Problems**
1. **Security: SQL injection.** The query is built with string concatenation, so `city = "x' OR '1'='1"` returns all rows. Use a parameterized query.
2. **Resource management:** `Connection`, `Statement` and `ResultSet` are never closed, which leaks connections. Use try-with-resources.

**Fix (plain JDBC)**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Fix (Spring `JdbcTemplate`)**: connections are opened and closed automatically and the query is parameterized.
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` should be `@RestController` (or add `@ResponseBody`). With `@Controller`, the returned `User` is treated as a **view name** and is not written as JSON, so the request fails with a view resolution error or 404/500.
2. `getUser(Long id)` is missing **`@PathVariable`**. `id` is not bound from `/{id}` (it is treated as a request parameter and is `null`), so `GET /api/users/5` does not pass `5`.
3. `create(User user)` is missing **`@RequestBody`**. Without it, Spring binds form/query parameters and ignores the JSON body, so `user` is an empty object.
4. Best practice: `POST` should return **201 Created**, and field injection should be replaced with constructor injection.

**Fix**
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

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. **Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` when the product is missing, which gives a 500 instead of **404 Not Found**. Use `orElseThrow` or return a `ResponseEntity`.
2. **HTTP method/URI convention:** deleting with `@PostMapping("/delete/{id}")` puts a verb in the URI and uses the wrong method. Use **`DELETE /api/products/{id}`**.
3. **Status codes / response body:** returning the string `"deleted"` always gives 200 and no real semantics. Return **204 No Content** on success and **404** if the product does not exist.
4. Minor: replace field injection with constructor injection.

**Fix**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)                       // 200
                   .orElse(ResponseEntity.notFound().build());    // 404
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();             // 404
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();                // 204
    }
}
```
(Alternative for the 404: `orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"))`.)
