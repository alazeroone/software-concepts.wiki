# 📚 A Comprehensive Guide to Spring Boot Annotations

This guide provides a detailed overview of the most frequently used annotations in a Spring Boot project. The annotations are grouped by their function, such as Core, Web, Data Access, and more. Each annotation is explained within a collapsible section for easy reading and reference.

---

## 🚀 Table of Contents

-   [Core Spring Annotations](#-core-spring-annotations)
    -   [@SpringBootApplication](#springbootapplication)
    -   [@Configuration](#configuration)
    -   [@ComponentScan](#componentscan)
    -   [@Bean](#bean)
    -   [@Autowired](#autowired)
    -   [@Qualifier](#qualifier)
    -   [@Component](#component)
    -   [@Service](#service)
    -   [@Repository](#repository)
    -   [@Value](#value)
    -   [@Profile](#profile)
    -   [@Lazy](#lazy)
-   [Web Annotations (MVC & WebFlux)](#-web-annotations-mvc--webflux)
    -   [@RestController](#restcontroller)
    -   [@Controller](#controller)
    -   [@RequestMapping](#requestmapping)
    -   [@GetMapping, @PostMapping, etc.](#getmapping-postmapping-etc)
    -   [@PathVariable](#pathvariable)
    -   [@RequestParam](#requestparam)
    -   [@RequestBody](#requestbody)
    -   [@ResponseBody](#responsebody)
    -   [@ControllerAdvice](#controlleradvice)
    -   [@ExceptionHandler](#exceptionhandler)
-   [Data Access Annotations](#-data-access-annotations)
    -   [@Entity](#entity)
    -   [@Table](#table)
    -   [@Id](#id)
    -   [@GeneratedValue](#generatedvalue)
    -   [@Column](#column)
    -   [@Transactional](#transactional)
    -   [@Query](#query)
-   [Configuration Properties](#-configuration-properties)
    -   [@ConfigurationProperties](#configurationproperties)
    -   [@EnableConfigurationProperties](#enableconfigurationproperties)
-   [Scheduling and Asynchronous Annotations](#-scheduling-and-asynchronous-annotations)
    -   [@EnableScheduling](#enablescheduling)
    -   [@Scheduled](#scheduled)
    -   [@EnableAsync](#enableasync)
    -   [@Async](#async)
-   [Spring Security Annotations](#-spring-security-annotations)
    -   [@EnableWebSecurity](#enablewebsecurity)
    -   [@Secured](#secured)
    -   [@PreAuthorize & @PostAuthorize](#preauthorize--postauthorize)
-   [Testing Annotations](#-testing-annotations)
    -   [@SpringBootTest](#springboottest)
    -   [@WebMvcTest](#webmvctest)
    -   [@DataJpaTest](#datajpatest)
    -   [@MockBean](#mockbean)
    -   [@ActiveProfiles](#activeprofiles)

---

## Core Spring Annotations

These are the fundamental annotations that form the backbone of a Spring Boot application.

<details>
<summary><h3>@SpringBootApplication</h3></summary>

-   **Purpose**: This is the primary annotation that marks the main class of a Spring Boot application. It's a convenience annotation that combines three others: `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.
-   **Key Attributes**:
    -   `scanBasePackages`: (Optional) Defines the base packages to scan for components. If not specified, it scans the package of the class where the annotation is applied.
-   **Sample Use**:
    ```java
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;

    @SpringBootApplication
    public class MyApplication {
        public static void main(String[] args) {
            SpringApplication.run(MyApplication.class, args);
        }
    }
    ```
</details>

<details>
<summary><h3>@Configuration</h3></summary>

-   **Purpose**: Marks a class as a source of bean definitions. Such classes can contain methods annotated with `@Bean` to define beans that will be managed by the Spring container.
-   **Sample Use**:
    ```java
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;

    @Configuration
    public class AppConfig {
        @Bean
        public MyService myService() {
            return new MyServiceImpl();
        }
    }
    ```
</details>

<details>
<summary><h3>@ComponentScan</h3></summary>

-   **Purpose**: Configures component scanning directives. It tells Spring where to look for Spring-managed components (classes annotated with `@Component`, `@Service`, `@Repository`, `@Controller`, etc.).
-   **Key Attributes**:
    -   `basePackages`: Type-safe way to specify the packages to scan.
-   **Sample Use**:
    ```java
    import org.springframework.context.annotation.ComponentScan;
    import org.springframework.context.annotation.Configuration;

    @Configuration
    @ComponentScan(basePackages = "com.example.myapp")
    public class AppConfig {
        // ...
    }
    ```
</details>

<details>
<summary><h3>@Bean</h3></summary>

-   **Purpose**: A method-level annotation that indicates a method produces a bean to be managed by the Spring container. It's a direct analog of the XML `<bean/>` element.
-   **Sample Use**:
    ```java
    @Configuration
    public class AppConfig {
        @Bean
        public RestTemplate restTemplate() {
            return new RestTemplate();
        }
    }
    ```
</details>

<details>
<summary><h3>@Autowired</h3></summary>

-   **Purpose**: Used for automatic dependency injection. Spring automatically finds a matching bean from the application context and injects it. It can be used on constructors, fields, or setter methods. **Constructor injection is the recommended approach.**
-   **Sample Use**:
    ```java
    @Service
    public class ProductService {

        private final ProductRepository productRepository;

        @Autowired // Optional on single constructors since Spring 4.3
        public ProductService(ProductRepository productRepository) {
            this.productRepository = productRepository;
        }

        // Business logic...
    }
    ```
</details>

<details>
<summary><h3>@Qualifier</h3></summary>

-   **Purpose**: Used alongside `@Autowired` to avoid ambiguity when multiple beans of the same type exist. It allows you to specify which bean you want to inject by its name.
-   **Sample Use**:
    ```java
    public interface MessageService {
        String getMessage();
    }

    @Component("emailService")
    public class EmailService implements MessageService { /*...*/ }

    @Component("smsService")
    public class SmsService implements MessageService { /*...*/ }

    @Component
    public class NotificationManager {
        private final MessageService messageService;

        @Autowired
        public NotificationManager(@Qualifier("emailService") MessageService messageService) {
            this.messageService = messageService;
        }
    }
    ```
</details>

<details>
<summary><h3>@Component</h3></summary>

-   **Purpose**: A generic stereotype annotation that marks a Java class as a Spring-managed component. It is the base annotation for other stereotypes like `@Service`, `@Repository`, and `@Controller`.
-   **Sample Use**:
    ```java
    import org.springframework.stereotype.Component;

    @Component
    public class MyUtilityComponent {
        public void performTask() {
            // ...
        }
    }
    ```
</details>

<details>
<summary><h3>@Service</h3></summary>

-   **Purpose**: A specialization of `@Component` used to mark a class in the service layer. It indicates that the class holds business logic.
-   **Sample Use**:
    ```java
    import org.springframework.stereotype.Service;

    @Service
    public class UserAccountService {
        // Business logic for user accounts
    }
    ```
</details>

<details>
<summary><h3>@Repository</h3></summary>

-   **Purpose**: A specialization of `@Component` used to mark a class in the persistence layer (Data Access Object or DAO). It enables exception translation, converting platform-specific exceptions (like `SQLException`) into Spring's unified `DataAccessException` hierarchy.
-   **Sample Use**:
    ```java
    import org.springframework.stereotype.Repository;

    @Repository
    public interface UserRepository extends JpaRepository<User, Long> {
        // Custom query methods
    }
    ```
</details>

<details>
<summary><h3>@Value</h3></summary>

-   **Purpose**: Used to inject values from property files (`application.properties` or `application.yml`), environment variables, or other sources into fields in Spring-managed beans.
-   **Sample Use**:
    ```java
    @Component
    public class AppInfo {
        @Value("${app.name}")
        private String appName;

        @Value("${app.version:1.0}") // Provides a default value
        private String appVersion;
    }
    ```
</details>

<details>
<summary><h3>@Profile</h3></summary>

-   **Purpose**: Indicates that a component is eligible for registration only when one or more specified profiles are active. This is useful for creating different bean configurations for different environments (e.g., `dev`, `qa`, `prod`).
-   **Sample Use**:
    ```java
    @Configuration
    @Profile("dev")
    public class DevDataSourceConfig {
        @Bean
        public DataSource dataSource() {
            // H2 in-memory database configuration
        }
    }

    @Configuration
    @Profile("prod")
    public class ProdDataSourceConfig {
        @Bean
        public DataSource dataSource() {
            // Production database configuration (e.g., PostgreSQL)
        }
    }
    ```
</details>

<details>
<summary><h3>@Lazy</h3></summary>

-   **Purpose**: Indicates that a bean should be initialized lazily. By default, Spring creates all singleton beans at application startup. A lazy-initialized bean is only created when it is first requested.
-   **Sample Use**:
    ```java
    import org.springframework.context.annotation.Lazy;
    import org.springframework.stereotype.Component;

    @Component
    @Lazy
    public class HeavyResourceBean {
        public HeavyResourceBean() {
            System.out.println("HeavyResourceBean initialized!");
        }
    }
    ```
</details>

---

## 🌐 Web Annotations (MVC & WebFlux)

These annotations are used for building web endpoints, handling HTTP requests, and managing web-related concerns.

<details>
<summary><h3>@RestController</h3></summary>

-   **Purpose**: A convenience annotation that combines `@Controller` and `@ResponseBody`. It marks a class as a controller where every method returns a domain object instead of a view. It's the core annotation for building RESTful APIs.
-   **Sample Use**:
    ```java
    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.RestController;

    @RestController
    public class HelloWorldController {
        @GetMapping("/hello")
        public String sayHello() {
            return "Hello, World!";
        }
    }
    ```
</details>

<details>
<summary><h3>@Controller</h3></summary>

-   **Purpose**: Marks a class as a Spring MVC controller. This is typically used in traditional web applications where handler methods return a view name. For REST APIs, `@RestController` is preferred.
-   **Sample Use**:
    ```java
    import org.springframework.stereotype.Controller;
    import org.springframework.web.bind.annotation.GetMapping;

    @Controller
    public class HomeController {
        @GetMapping("/")
        public String homePage() {
            return "index"; // Returns the view name "index.html"
        }
    }
    ```
</details>

<details>
<summary><h3>@RequestMapping</h3></summary>

-   **Purpose**: Maps HTTP requests to handler methods of MVC and REST controllers. It can be applied at the class level to define a base path and at the method level to define the endpoint for a specific handler.
-   **Key Attributes**:
    -   `value` or `path`: The URL path.
    -   `method`: The HTTP method (e.g., `RequestMethod.GET`, `RequestMethod.POST`).
-   **Sample Use**:
    ```java
    @RestController
    @RequestMapping("/api/users")
    public class UserController {
        @RequestMapping(method = RequestMethod.GET)
        public List<User> getAllUsers() { /* ... */ }
    }
    ```
</details>

<details>
<summary><h3>@GetMapping, @PostMapping, etc.</h3></summary>

-   **Purpose**: These are shortcut annotations for `@RequestMapping` for specific HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`). They make the code more concise and readable.
-   **Sample Use**:
    ```java
    @RestController
    @RequestMapping("/api/products")
    public class ProductController {
        @GetMapping("/{id}")
        public Product getProduct(@PathVariable Long id) { /* ... */ }

        @PostMapping
        public Product createProduct(@RequestBody Product product) { /* ... */ }
    }
    ```
</details>

<details>
<summary><h3>@PathVariable</h3></summary>

-   **Purpose**: Binds a method parameter to a URI template variable. This is used to extract values from the URL path.
-   **Sample Use**:
    ```java
    @GetMapping("/books/{bookId}")
    public Book getBook(@PathVariable Long bookId) {
        // 'bookId' will be populated from the URL
        return bookService.findById(bookId);
    }
    ```
</details>

<details>
<summary><h3>@RequestParam</h3></summary>

-   **Purpose**: Binds a method parameter to a web request parameter. This is used to extract query parameters from the URL (e.g., `?name=John`).
-   **Key Attributes**:
    -   `name` or `value`: The name of the request parameter.
    -   `required`: Whether the parameter is required (default is `true`).
    -   `defaultValue`: A default value to use if the parameter is not present.
-   **Sample Use**:
    ```java
    @GetMapping("/search")
    public List<Product> searchProducts(@RequestParam(name = "q") String query,
                                        @RequestParam(required = false, defaultValue = "1") int page) {
        // ...
    }
    ```
</details>

<details>
<summary><h3>@RequestBody</h3></summary>

-   **Purpose**: Binds the body of the HTTP request to a method parameter. Spring automatically deserializes the incoming JSON or XML into a Java object.
-   **Sample Use**:
    ```java
    @PostMapping("/users")
    public ResponseEntity<User> createUser(@RequestBody User newUser) {
        User savedUser = userService.save(newUser);
        return ResponseEntity.ok(savedUser);
    }
    ```
</details>

<details>
<summary><h3>@ResponseBody</h3></summary>

-   **Purpose**: Indicates that a method's return value should be bound to the web response body. Spring automatically serializes the Java object into JSON or XML. It's implicitly included in `@RestController`.
-   **Sample Use**:
    ```java
    @Controller
    public class LegacyApiController {
        @GetMapping("/api/status")
        @ResponseBody
        public Status getStatus() {
            return new Status("OK");
        }
    }
    ```
</details>

<details>
<summary><h3>@ControllerAdvice</h3></summary>

-   **Purpose**: Marks a class that provides centralized, cross-cutting concerns for controllers, such as exception handling (`@ExceptionHandler`), global data binding (`@ModelAttribute`), and more.
-   **Sample Use**:
    ```java
    @ControllerAdvice
    public class GlobalExceptionHandler {
        // ... Exception handler methods
    }
    ```
</details>

<details>
<summary><h3>@ExceptionHandler</h3></summary>

-   **Purpose**: A method-level annotation used within a `@ControllerAdvice` class (or a `@Controller`) to handle specific exceptions and return a custom response.
-   **Sample Use**:
    ```java
    @ControllerAdvice
    public class RestResponseEntityExceptionHandler {
        @ExceptionHandler(value = { ResourceNotFoundException.class })
        protected ResponseEntity<Object> handleNotFound(RuntimeException ex, WebRequest request) {
            String bodyOfResponse = "Resource not found";
            return handleExceptionInternal(ex, bodyOfResponse,
              new HttpHeaders(), HttpStatus.NOT_FOUND, request);
        }
    }
    ```
</details>

---

## 💾 Data Access Annotations

These annotations are crucial for working with databases using Spring Data JPA.

<details>
<summary><h3>@Entity</h3></summary>

-   **Purpose**: Specifies that a class is a JPA entity, meaning it is mapped to a table in the database.
-   **Sample Use**:
    ```java
    import javax.persistence.Entity;

    @Entity
    public class Customer {
        // ... fields and methods
    }
    ```
</details>

<details>
<summary><h3>@Table</h3></summary>

-   **Purpose**: Specifies the table in the database that an entity maps to. It's optional; if omitted, the table name is assumed to be the entity class name.
-   **Key Attributes**:
    -   `name`: The name of the table.
-   **Sample Use**:
    ```java
    @Entity
    @Table(name = "app_users")
    public class User {
        // ...
    }
    ```
</details>

<details>
<summary><h3>@Id</h3></summary>

-   **Purpose**: Specifies the primary key of an entity.
-   **Sample Use**:
    ```java
    @Entity
    public class Product {
        @Id
        private Long id;
        // ...
    }
    ```
</details>

<details>
<summary><h3>@GeneratedValue</h3></summary>

-   **Purpose**: Configures the way the primary key value is generated.
-   **Key Attributes**:
    -   `strategy`: The generation strategy (e.g., `GenerationType.IDENTITY`, `GenerationType.AUTO`).
-   **Sample Use**:
    ```java
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    ```
</details>

<details>
<summary><h3>@Column</h3></summary>

-   **Purpose**: Specifies the mapped column for a persistent property or field. It's optional; if omitted, the column name is assumed to be the field name.
-   **Key Attributes**:
    -   `name`: The name of the column.
    -   `nullable`: Whether the column can be null.
    -   `unique`: Whether the column value must be unique.
-   **Sample Use**:
    ```java
    @Column(name = "product_name", nullable = false, length = 100)
    private String name;
    ```
</details>

<details>
<summary><h3>@Transactional</h3></summary>

-   **Purpose**: Declares that a method or class should be executed within a database transaction. Spring will manage the transaction lifecycle (begin, commit, rollback). It is often used on service layer methods that modify data.
-   **Sample Use**:
    ```java
    @Service
    public class OrderService {
        @Transactional
        public Order placeOrder(OrderRequest request) {
            // Multiple database operations that must succeed or fail together
            // ...
        }
    }
    ```
</details>

<details>
<summary><h3>@Query</h3></summary>

-   **Purpose**: Allows you to define custom queries directly on a repository method using JPQL or native SQL.
-   **Sample Use**:
    ```java
    @Repository
    public interface UserRepository extends JpaRepository<User, Long> {
        @Query("SELECT u FROM User u WHERE u.status = ?1")
        List<User> findUsersByStatus(Integer status);

        @Query(value = "SELECT * FROM users WHERE email_address = ?1", nativeQuery = true)
        User findByEmailAddress(String emailAddress);
    }
    ```
</details>

---

## ⚙️ Configuration Properties

These annotations are used to bind external configuration from `application.properties` or `application.yml` to strongly-typed Java objects.

<details>
<summary><h3>@ConfigurationProperties</h3></summary>

-   **Purpose**: Binds external configuration properties to a bean. It's a powerful way to manage application configuration in a type-safe manner.
-   **Key Attributes**:
    -   `prefix`: The prefix of the properties to bind (e.g., `app.security`).
-   **Sample Use**:
    ```yaml
    # application.yml
    app:
      api:
        url: "[https://api.example.com](https://api.example.com)"
        timeout-ms: 5000
    ```
    ```java
    @ConfigurationProperties(prefix = "app.api")
    public class ApiProperties {
        private String url;
        private int timeoutMs;
        // getters and setters
    }
    ```
</details>

<details>
<summary><h3>@EnableConfigurationProperties</h3></summary>

-   **Purpose**: Enables support for `@ConfigurationProperties` annotated beans. You add this to a `@Configuration` class and specify the properties classes to enable.
-   **Sample Use**:
    ```java
    @Configuration
    @EnableConfigurationProperties(ApiProperties.class)
    public class AppConfig {
        // ...
    }
    ```
</details>

---

## 🕒 Scheduling and Asynchronous Annotations

These annotations are for running background tasks, scheduled jobs, and asynchronous methods.

<details>
<summary><h3>@EnableScheduling</h3></summary>

-   **Purpose**: Enables Spring's scheduled task execution capabilities. It should be added to a `@Configuration` class.
-   **Sample Use**:
    ```java
    @Configuration
    @EnableScheduling
    public class SchedulingConfig {
        // ...
    }
    ```
</details>

<details>
<summary><h3>@Scheduled</h3></summary>

-   **Purpose**: Marks a method to be executed at a scheduled time or interval.
-   **Key Attributes**:
    -   `cron`: A cron-like expression for advanced scheduling.
    -   `fixedRate`: Executes the task at a fixed interval in milliseconds.
    -   `fixedDelay`: Executes the task with a fixed delay between the end of the last execution and the start of the next.
-   **Sample Use**:
    ```java
    @Component
    public class ReportGenerator {
        // Runs at 2 AM every day
        @Scheduled(cron = "0 0 2 * * ?")
        public void generateDailyReport() {
            // ...
        }

        // Runs every 5 minutes
        @Scheduled(fixedRate = 300000)
        public void refreshCache() {
            // ...
        }
    }
    ```
</details>

<details>
<summary><h3>@EnableAsync</h3></summary>

-   **Purpose**: Enables Spring's asynchronous method execution capability. It should be added to a `@Configuration` class.
-   **Sample Use**:
    ```java
    @Configuration
    @EnableAsync
    public class AsyncConfig {
        // ...
    }
    ```
</details>

<details>
<summary><h3>@Async</h3></summary>

-   **Purpose**: Marks a method for asynchronous execution. Spring will run it in a separate thread from a thread pool, allowing the calling method to continue without waiting.
-   **Sample Use**:
    ```java
    @Service
    public class NotificationService {
        @Async
        public CompletableFuture<String> sendEmail(EmailDetails details) {
            // Time-consuming email sending logic...
            System.out.println("Sending email in a separate thread.");
            // ...
            return CompletableFuture.completedFuture("Email sent!");
        }
    }
    ```
</details>

---

## 🛡️ Spring Security Annotations

These are key annotations for securing your application at the method level.

<details>
<summary><h3>@EnableWebSecurity</h3></summary>

-   **Purpose**: Enables Spring Security's web security support and provides the Spring MVC integration. It is typically added to a `@Configuration` class.
-   **Sample Use**:
    ```java
    @Configuration
    @EnableWebSecurity
    public class WebSecurityConfig {
        // ... Security configuration beans
    }
    ```
</details>

<details>
<summary><h3>@Secured</h3></summary>

-   **Purpose**: Secures a method or class to be accessible only by users with the specified roles. This is a legacy annotation and requires JSR-250 annotations to be enabled.
-   **Sample Use**:
    ```java
    @Secured("ROLE_ADMIN")
    public void deleteUser(Long userId) {
        // ...
    }
    ```
</details>

<details>
<summary><h3>@PreAuthorize & @PostAuthorize</h3></summary>

-   **Purpose**: Provides expression-based access control. `@PreAuthorize` checks the expression *before* the method is executed, while `@PostAuthorize` checks it *after*. They support powerful Spring Expression Language (SpEL).
-   **Sample Use**:
    ```java
    // Only admins or the user themselves can access this method
    @PreAuthorize("hasRole('ADMIN') or #username == authentication.principal.username")
    public UserProfile getUserProfile(String username) {
        // ...
    }

    // Ensures the returned object's owner is the current user
    @PostAuthorize("returnObject.owner == authentication.principal.username")
    public Document getDocument(Long id) {
        // ...
    }
    ```
</details>

---

## 🧪 Testing Annotations

These annotations are essential for writing unit and integration tests for your Spring Boot application.

<details>
<summary><h3>@SpringBootTest</h3></summary>

-   **Purpose**: The primary annotation for Spring Boot integration tests. It loads the full application context, making it great for end-to-end testing.
-   **Sample Use**:
    ```java
    import org.springframework.boot.test.context.SpringBootTest;

    @SpringBootTest
    class MyApplicationTests {
        // ... tests
    }
    ```
</details>

<details>
<summary><h3>@WebMvcTest</h3></summary>

-   **Purpose**: Used for testing the web layer (controllers) in isolation. It auto-configures the Spring MVC infrastructure and limits the full auto-configuration to only what's needed for MVC tests (e.g., `@Controller`, `@ControllerAdvice` etc.). It does not load services or repositories.
-   **Sample Use**:
    ```java
    import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;

    @WebMvcTest(ProductController.class)
    class ProductControllerTests {
        // ... tests for the web controller
    }
    ```
</details>

<details>
<summary><h3>@DataJpaTest</h3></summary>

-   **Purpose**: Used for testing the persistence layer. It configures an in-memory database (like H2), scans for `@Entity` classes, and configures Spring Data JPA repositories. It does not load other parts of the application context.
-   **Sample Use**:
    ```java
    import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

    @DataJpaTest
    class UserRepositoryTests {
        // ... tests for the JPA repository
    }
    ```
</details>

<details>
<summary><h3>@MockBean</h3></summary>

-   **Purpose**: Creates a Mockito mock for a bean and adds it to the application context. This allows you to mock the behavior of dependencies (like services or repositories) during tests.
-   **Sample Use**:
    ```java
    @WebMvcTest(ProductController.class)
    class ProductControllerTests {
        @Autowired
        private MockMvc mockMvc;

        @MockBean
        private ProductService productService;

        // ... test methods that use the mocked service
    }
    ```
</details>

<details>
<summary><h3>@ActiveProfiles</h3></summary>

-   **Purpose**: A class-level annotation that is used to declare which active bean definition profiles should be used when loading an `ApplicationContext` for test classes.
-   **Sample Use**:
    ```java
    @SpringBootTest
    @ActiveProfiles("test")
    class MyServiceIntegrationTest {
        // ... tests that run with the 'test' profile active
    }
    ```
</details>