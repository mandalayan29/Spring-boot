# Spring Microservices: Complete Tutorial (Basic to Advanced)

> Simple English. Syntax first, then examples. Every annotation is explained.
> Stack used: **Java 17+**, **Spring Boot 3.x**, **Spring Cloud**, **Maven**.

---

## Table of Contents

1. [What Are Microservices?](#1-what-are-microservices)
2. [Project Setup and Versions](#2-project-setup-and-versions)
3. [Build Your First Microservice](#3-build-your-first-microservice)
4. [Layers, DTOs, Validation and Error Handling](#4-layers-dtos-validation-and-error-handling)
5. [Database per Service](#5-database-per-service)
6. [Configuration and Profiles](#6-configuration-and-profiles)
7. [Service Discovery with Eureka](#7-service-discovery-with-eureka)
8. [Service-to-Service Communication](#8-service-to-service-communication)
9. [API Gateway](#9-api-gateway)
10. [Centralized Config Server](#10-centralized-config-server)
11. [Resilience: Circuit Breaker, Retry, Rate Limiter](#11-resilience-circuit-breaker-retry-rate-limiter)
12. [Messaging and Event-Driven Design](#12-messaging-and-event-driven-design)
13. [Distributed Transactions: Saga Pattern](#13-distributed-transactions-saga-pattern)
14. [Security: JWT and OAuth2](#14-security-jwt-and-oauth2)
15. [Observability: Logs, Metrics, Tracing](#15-observability-logs-metrics-tracing)
16. [Testing Microservices](#16-testing-microservices)
17. [Docker and Docker Compose](#17-docker-and-docker-compose)
18. [Kubernetes Basics](#18-kubernetes-basics)
19. [Important Design Patterns](#19-important-design-patterns)
20. [Anti-Patterns to Avoid](#20-anti-patterns-to-avoid)
21. [Quick Reference Tables](#21-quick-reference-tables)
22. [Practice Q&A](#22-practice-qa)

---

## 1. What Are Microservices?

A **microservice** is a small program that does **one business job**. It runs on its own, has its own database, and talks to other services over the network.

A **monolith** is one big program that has all jobs inside it.

```mermaid
flowchart LR
    subgraph Monolith
        A[UI] --> B[User Module]
        A --> C[Order Module]
        A --> D[Payment Module]
        B --> E[(One Database)]
        C --> E
        D --> E
    end
```

```mermaid
flowchart LR
    Client --> GW[API Gateway]
    GW --> U[User Service]
    GW --> O[Order Service]
    GW --> P[Payment Service]
    U --> UD[(User DB)]
    O --> OD[(Order DB)]
    P --> PD[(Payment DB)]
```

### Monolith vs Microservices

| Topic | Monolith | Microservices |
|---|---|---|
| Deploy | One big deploy | Deploy each service alone |
| Scale | Scale everything | Scale only the busy service |
| Technology | One stack | Each service can use its own stack |
| Database | One shared DB | One DB per service |
| Failure | One bug can stop all | Failure is limited to one service |
| Complexity | Simple at start | Complex (network, data, testing) |
| Team size | Good for small teams | Good for many teams |

### When to Use Microservices

- Many teams work on the same product.
- Parts of the system need different scaling.
- You need fast and separate releases.

### When NOT to Use Microservices

- Small team and small product.
- You do not know the business domain well yet.
- You have no DevOps skills (Docker, CI/CD, monitoring).

> **Tip:** Start with a *well-structured monolith*. Split into microservices when you feel real pain.

### Main Building Blocks

| Block | Job | Spring Tool |
|---|---|---|
| Service | Does one business job | Spring Boot |
| Service Discovery | Finds where services run | Eureka / Kubernetes DNS |
| API Gateway | Single entry door | Spring Cloud Gateway |
| Config Server | Stores config in one place | Spring Cloud Config |
| Load Balancer | Shares traffic | Spring Cloud LoadBalancer |
| Circuit Breaker | Stops cascading failure | Resilience4j |
| Messaging | Async communication | Kafka / RabbitMQ |
| Tracing | Follow a request across services | Micrometer Tracing + Zipkin |
| Security | Who are you? What can you do? | Spring Security + OAuth2 / JWT |

---

## 2. Project Setup and Versions

### 2.1 Version rule (very important)

Spring Cloud has **release trains** (named by year, like `2023.0.x`, `2024.0.x`, `2025.0.x`). Each train works with **only specific Spring Boot versions**.

> Always check the official compatibility table at <https://spring.io/projects/spring-cloud> before you pick versions.

### 2.2 Create a project

Go to <https://start.spring.io> or use your IDE. Common starters:

| Starter | Why |
|---|---|
| `spring-boot-starter-web` | REST APIs |
| `spring-boot-starter-data-jpa` | Database with JPA |
| `spring-boot-starter-validation` | Input validation |
| `spring-boot-starter-actuator` | Health and metrics |
| `spring-cloud-starter-netflix-eureka-client` | Register in Eureka |
| `spring-cloud-starter-openfeign` | Declarative REST client |
| `spring-cloud-starter-circuitbreaker-resilience4j` | Circuit breaker |
| `spring-cloud-starter-config` | Read from Config Server |

### 2.3 Maven: Spring Cloud BOM

A **BOM** (Bill of Materials) controls versions of all Spring Cloud libraries. You do not write versions for each library.

```xml
<properties>
    <java.version>17</java.version>
    <!-- Pick the train that matches your Boot version -->
    <spring-cloud.version>2023.0.3</spring-cloud.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 2.4 Example system we will build

```mermaid
flowchart LR
    C[Client] --> GW[API Gateway :8080]
    GW --> PS[Product Service :8081]
    GW --> OS[Order Service :8082]
    OS -- Feign --> PS
    OS -- event --> K[(Kafka)]
    K --> NS[Notification Service :8083]
    PS & OS & NS & GW --> EU[Eureka Server :8761]
    PS & OS & NS --> CS[Config Server :8888]
```

Folder layout:

```
shop-microservices/
├── eureka-server/
├── config-server/
├── api-gateway/
├── product-service/
├── order-service/
├── notification-service/
└── docker-compose.yml
```

---

## 3. Build Your First Microservice

We start with **product-service**.

### 3.1 Main class

```java
@SpringBootApplication
public class ProductServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProductServiceApplication.class, args);
    }
}
```

**`@SpringBootApplication`** is 3 annotations in one:

| Inside annotation | Meaning |
|---|---|
| `@SpringBootConfiguration` | This class holds bean configuration |
| `@EnableAutoConfiguration` | Spring Boot sets up things for you based on your jars |
| `@ComponentScan` | Find `@Component`, `@Service`, etc. in this package and below |

### 3.2 Entity

```java
import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity                       // This class maps to a DB table
@Table(name = "products")     // Table name
public class Product {

    @Id                                                // Primary key
    @GeneratedValue(strategy = GenerationType.IDENTITY) // DB creates the id
    private Long id;

    @Column(nullable = false, length = 100)            // Column rules
    private String name;

    @Column(nullable = false)
    private BigDecimal price;

    private int stock;

    // getters and setters (or use Lombok @Getter @Setter)
}
```

### 3.3 Repository

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository   // Marks a data access class (also gives exception translation)
public interface ProductRepository extends JpaRepository<Product, Long> {
    // Spring creates the code for you
    List<Product> findByNameContainingIgnoreCase(String name);
}
```

### 3.4 Service

```java
@Service   // Business logic class (a Spring bean)
public class ProductService {

    private final ProductRepository repo;

    // Constructor injection (best practice, no @Autowired needed with one constructor)
    public ProductService(ProductRepository repo) {
        this.repo = repo;
    }

    public List<Product> findAll() { return repo.findAll(); }

    public Product findById(Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ProductNotFoundException(id));
    }

    public Product save(Product p) { return repo.save(p); }

    public void delete(Long id) { repo.deleteById(id); }
}
```

### 3.4.1 Controller

```java
@RestController                    // @Controller + @ResponseBody. Returns JSON.
@RequestMapping("/api/products")   // Base URL for all methods
public class ProductController {

    private final ProductService service;

    public ProductController(ProductService service) {
        this.service = service;
    }

    @GetMapping                    // GET /api/products
    public List<Product> all() {
        return service.findAll();
    }

    @GetMapping("/{id}")           // GET /api/products/5
    public Product one(@PathVariable Long id) {
        return service.findById(id);
    }

    @GetMapping("/search")         // GET /api/products/search?name=phone
    public List<Product> search(@RequestParam String name) {
        return service.search(name);
    }

    @PostMapping                   // POST /api/products
    @ResponseStatus(HttpStatus.CREATED)
    public Product create(@RequestBody Product p) {
        return service.save(p);
    }

    @PutMapping("/{id}")           // PUT /api/products/5
    public Product update(@PathVariable Long id, @RequestBody Product p) {
        return service.update(id, p);
    }

    @DeleteMapping("/{id}")        // DELETE /api/products/5
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}
```

### 3.5 Web annotations explained

| Annotation | Meaning |
|---|---|
| `@RestController` | Class returns data (JSON), not HTML views |
| `@Controller` | Class returns view names (Thymeleaf, JSP) |
| `@RequestMapping` | Map URL (and method) to class or method |
| `@GetMapping` `@PostMapping` `@PutMapping` `@PatchMapping` `@DeleteMapping` | Short forms for each HTTP method |
| `@PathVariable` | Read value from the URL path `/products/{id}` |
| `@RequestParam` | Read value from query string `?name=x` |
| `@RequestBody` | Convert request JSON to a Java object |
| `@RequestHeader` | Read an HTTP header |
| `@ResponseStatus` | Set the HTTP status code |
| `@ResponseBody` | Write return value directly to response body |
| `ResponseEntity<T>` | Full control: status, headers, body |

### 3.6 Dependency injection annotations

| Annotation | Meaning |
|---|---|
| `@Component` | Generic Spring bean |
| `@Service` | Bean for business logic |
| `@Repository` | Bean for data access |
| `@Configuration` | Class that defines beans |
| `@Bean` | A method that creates a bean |
| `@Autowired` | Inject a bean (use constructor injection instead) |
| `@Qualifier("name")` | Pick one bean when there are many of the same type |
| `@Primary` | Default bean when there are many of the same type |
| `@Lazy` | Create the bean only when first used |
| `@Scope("prototype")` | New object each time (default is singleton) |

---

## 4. Layers, DTOs, Validation and Error Handling

### 4.1 Layers

```mermaid
flowchart LR
    Client --> Controller --> Service --> Repository --> DB[(Database)]
```

- **Controller**: HTTP only. No business rules.
- **Service**: Business rules.
- **Repository**: Database only.

### 4.2 DTO (Data Transfer Object)

Do **not** send entities to the client. Use DTOs. This hides DB details and keeps your API stable.

```java
// Java record = short immutable class
public record ProductRequest(
        @NotBlank(message = "Name is required")
        @Size(max = 100)
        String name,

        @NotNull
        @Positive(message = "Price must be greater than 0")
        BigDecimal price,

        @Min(0)
        int stock
) {}

public record ProductResponse(Long id, String name, BigDecimal price, int stock) {}
```

### 4.3 Validation

Use `@Valid` in the controller to turn validation on.

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED)
public ProductResponse create(@Valid @RequestBody ProductRequest req) {
    return service.create(req);
}
```

| Validation annotation | Meaning |
|---|---|
| `@NotNull` | Not null |
| `@NotBlank` | Not null and not only spaces (Strings) |
| `@NotEmpty` | Not null and not empty (Strings, collections) |
| `@Size(min, max)` | Length or size limit |
| `@Min` `@Max` | Number limits |
| `@Positive` `@PositiveOrZero` | Number sign |
| `@Email` | Valid email |
| `@Pattern(regexp=...)` | Regex match |
| `@Past` `@Future` | Date rules |
| `@Valid` | Validate nested objects too |
| `@Validated` | Class-level validation (used for `@PathVariable`, `@RequestParam`, and groups) |

### 4.4 Global Exception Handling

One class handles errors for all controllers.

```java
public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(Long id) {
        super("Product not found with id " + id);
    }
}
```

```java
@RestControllerAdvice   // Applies to all controllers, returns JSON
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ProblemDetail handleNotFound(ProductNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return errors;
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ProblemDetail handleOthers(Exception ex) {
        return ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR, "Something went wrong");
    }
}
```

`ProblemDetail` follows the standard **RFC 7807/9457** error format. It is built into Spring 6+.

### 4.5 Mapping Entity <-> DTO

Use a small mapper or **MapStruct**.

```java
@Component
public class ProductMapper {
    public Product toEntity(ProductRequest r) {
        Product p = new Product();
        p.setName(r.name());
        p.setPrice(r.price());
        p.setStock(r.stock());
        return p;
    }
    public ProductResponse toResponse(Product p) {
        return new ProductResponse(p.getId(), p.getName(), p.getPrice(), p.getStock());
    }
}
```

---

## 5. Database per Service

**Rule:** Each microservice owns its data. No other service touches its tables directly.

```mermaid
flowchart LR
    OS[Order Service] --> OD[(orders_db)]
    PS[Product Service] --> PD[(products_db)]
    OS -. "REST call, never direct SQL" .-> PS
```

Why?

- Services stay loosely coupled.
- You can change a schema without breaking others.
- Each service can use the best database type (SQL, MongoDB, Redis).

### Example `application.yml`

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/products_db
    username: ayan
    password: secret
  jpa:
    hibernate:
      ddl-auto: validate      # none | validate | update | create | create-drop
    show-sql: true
    open-in-view: false       # Good practice: avoid lazy loading in controllers
```

| `ddl-auto` value | Meaning | Use in |
|---|---|---|
| `none` | Do nothing | Production |
| `validate` | Check schema matches entities | Production |
| `update` | Change schema automatically | Local dev only |
| `create` | Drop and create at start | Tests |
| `create-drop` | Create at start, drop at end | Tests |

### Use Flyway or Liquibase for migrations

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

Put SQL files in `src/main/resources/db/migration/V1__create_products.sql`.

### Transactions

```java
@Service
public class OrderService {

    @Transactional   // All DB steps succeed together, or all roll back
    public Order placeOrder(OrderRequest req) {
        // save order, save order items ...
    }

    @Transactional(readOnly = true)   // Faster for read-only methods
    public List<Order> findAll() { ... }
}
```

> A `@Transactional` works **only inside one service and one database**. For many services, see [Saga](#13-distributed-transactions-saga-pattern).

---

## 6. Configuration and Profiles

### 6.1 Basic properties

`application.yml`:

```yaml
server:
  port: 8081

spring:
  application:
    name: product-service   # IMPORTANT: this name is used by Eureka and Config Server

app:
  max-items-per-page: 50
  feature:
    discount-enabled: true
```

### 6.2 `@Value`

```java
@Component
public class PageSettings {
    @Value("${app.max-items-per-page:20}")   // 20 is the default value
    private int maxItems;
}
```

### 6.3 `@ConfigurationProperties` (better for groups)

```java
@ConfigurationProperties(prefix = "app")
public record AppProperties(int maxItemsPerPage, Feature feature) {
    public record Feature(boolean discountEnabled) {}
}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan   // Finds @ConfigurationProperties classes
public class ProductServiceApplication { ... }
```

| | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| Best for | One or two values | A group of values |
| Type safe | Little | Yes |
| Validation | Hard | Easy (`@Validated`) |
| Relaxed names | No | Yes (`max-items` = `maxItems`) |

### 6.4 Profiles

Profiles let you have different config for dev, test, and prod.

Files:

```
application.yml
application-dev.yml
application-prod.yml
```

Run with a profile:

```bash
java -jar app.jar --spring.profiles.active=prod
# or
export SPRING_PROFILES_ACTIVE=prod
```

Use `@Profile` on beans:

```java
@Configuration
public class MailConfig {

    @Bean
    @Profile("dev")
    public MailSender fakeMailSender() { return new FakeMailSender(); }

    @Bean
    @Profile("prod")
    public MailSender realMailSender() { return new SmtpMailSender(); }
}
```

### 6.5 The 12-Factor rule

> Config that changes between environments (passwords, URLs) must be **outside the code**: environment variables, Config Server, or Kubernetes Secrets.

---

## 7. Service Discovery with Eureka

**Problem:** In the cloud, service IPs change all the time. We cannot hard-code `http://192.168.1.5:8081`.

**Solution:** A **registry**. Every service registers its name and address. Others ask the registry.

```mermaid
sequenceDiagram
    participant PS as Product Service
    participant ES as Eureka Server
    participant OS as Order Service
    PS->>ES: 1. Register (name: PRODUCT-SERVICE, ip:port)
    PS->>ES: 2. Heartbeat every 30s
    OS->>ES: 3. Where is PRODUCT-SERVICE?
    ES-->>OS: 4. ip:port list
    OS->>PS: 5. Call service
```

### 7.1 Eureka Server

Dependency: `spring-cloud-starter-netflix-eureka-server`

```java
@SpringBootApplication
@EnableEurekaServer     // Turns this app into a registry
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```yaml
server:
  port: 8761
spring:
  application:
    name: eureka-server
eureka:
  client:
    register-with-eureka: false   # Server does not register itself
    fetch-registry: false
```

Open <http://localhost:8761> to see the dashboard.

### 7.2 Eureka Client (product-service)

Dependency: `spring-cloud-starter-netflix-eureka-client`

```yaml
spring:
  application:
    name: product-service
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka
  instance:
    prefer-ip-address: true
```

In modern Spring Cloud, `@EnableDiscoveryClient` is **optional**. The starter turns it on automatically. You can still write it:

```java
@SpringBootApplication
@EnableDiscoveryClient   // Works with Eureka, Consul, Zookeeper, Kubernetes
public class ProductServiceApplication { ... }
```

### 7.3 Eureka vs Others

| Tool | Notes |
|---|---|
| Eureka | Simple, popular with Spring |
| Consul | Discovery + config + health checks |
| Zookeeper | Older, less used |
| Kubernetes DNS | No extra tool, built into K8s |

---

## 8. Service-to-Service Communication

```mermaid
flowchart TB
    A[Communication] --> B[Synchronous: wait for reply]
    A --> C[Asynchronous: send and move on]
    B --> B1[RestClient / RestTemplate]
    B --> B2[WebClient]
    B --> B3[OpenFeign]
    B --> B4[gRPC]
    C --> C1[Kafka]
    C --> C2[RabbitMQ]
```

### 8.1 `RestTemplate` with load balancing

```java
@Configuration
public class AppConfig {

    @Bean
    @LoadBalanced     // Lets you use service NAME instead of host:port
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

```java
@Service
public class ProductClient {
    private final RestTemplate rest;
    public ProductClient(RestTemplate rest) { this.rest = rest; }

    public ProductResponse getProduct(Long id) {
        // "product-service" is the name in Eureka
        return rest.getForObject(
            "http://product-service/api/products/" + id,
            ProductResponse.class);
    }
}
```

`RestTemplate` is in maintenance mode. For new code, prefer **`RestClient`** (Spring 6.1+) or **`WebClient`** or **OpenFeign**.

### 8.2 `RestClient` (new, simple, blocking)

```java
@Configuration
public class RestClientConfig {
    @Bean
    @LoadBalanced
    public RestClient.Builder restClientBuilder() {
        return RestClient.builder();
    }
}

@Service
public class ProductClient {
    private final RestClient client;

    public ProductClient(RestClient.Builder builder) {
        this.client = builder.baseUrl("http://product-service").build();
    }

    public ProductResponse getProduct(Long id) {
        return client.get()
                .uri("/api/products/{id}", id)
                .retrieve()
                .body(ProductResponse.class);
    }
}
```

### 8.3 `WebClient` (reactive, non-blocking)

Dependency: `spring-boot-starter-webflux`

```java
@Bean
@LoadBalanced
public WebClient.Builder webClientBuilder() {
    return WebClient.builder();
}

Mono<ProductResponse> p = webClientBuilder.build()
        .get()
        .uri("http://product-service/api/products/{id}", id)
        .retrieve()
        .bodyToMono(ProductResponse.class);
```

### 8.4 OpenFeign (declarative client, very popular)

You write an **interface**. Spring writes the code.

Dependency: `spring-cloud-starter-openfeign`

```java
@SpringBootApplication
@EnableFeignClients     // Turn on Feign scanning
public class OrderServiceApplication { ... }
```

```java
@FeignClient(name = "product-service")   // Name from Eureka
public interface ProductClient {

    @GetMapping("/api/products/{id}")
    ProductResponse getProduct(@PathVariable("id") Long id);

    @PutMapping("/api/products/{id}/reduce-stock")
    void reduceStock(@PathVariable("id") Long id, @RequestParam("qty") int qty);
}
```

Use it like any bean:

```java
@Service
public class OrderService {
    private final ProductClient productClient;
    public OrderService(ProductClient productClient) { this.productClient = productClient; }

    public void place(Long productId, int qty) {
        ProductResponse p = productClient.getProduct(productId);
        if (p.stock() < qty) throw new OutOfStockException();
        productClient.reduceStock(productId, qty);
    }
}
```

Feign settings:

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          default:
            connect-timeout: 2000
            read-timeout: 5000
            logger-level: basic
```

Also available: Spring's `@HttpExchange` interfaces (a built-in alternative to Feign).

```java
@HttpExchange("/api/products")
public interface ProductApi {
    @GetExchange("/{id}")
    ProductResponse get(@PathVariable Long id);
}
```

### 8.5 Client-side load balancing

When Eureka returns 3 instances of `product-service`, **Spring Cloud LoadBalancer** picks one for each call (round-robin by default). `@LoadBalanced` and Feign use it automatically.

### 8.6 Sync vs Async

| | Synchronous (REST) | Asynchronous (Messaging) |
|---|---|---|
| Caller waits | Yes | No |
| Coupling | Tighter | Looser |
| If other service is down | Call fails | Message waits in the broker |
| Good for | Queries ("give me product 5") | Events ("order was placed") |
| Debug | Easy | Harder |

---

## 9. API Gateway

A **gateway** is the **single front door** for all clients.

```mermaid
flowchart LR
    Mobile --> GW
    Web --> GW
    GW[API Gateway<br/>routing, auth, rate limit, logging]
    GW --> P[Product Service]
    GW --> O[Order Service]
    GW --> N[Notification Service]
```

It does:

- **Routing** (URL to service)
- **Authentication** (check token once)
- **Rate limiting**
- **CORS**
- **Logging and tracing**
- **Retry and circuit breaker**

Dependency: `spring-cloud-starter-gateway`
(In newer Spring Cloud releases the artifact is named `spring-cloud-starter-gateway-server-webflux`. Check the docs for your version.)

> Gateway runs on **WebFlux (Netty)**. Do **not** add `spring-boot-starter-web` in the gateway.

### 9.1 Routes in YAML

```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      discovery:
        locator:
          enabled: false        # We define routes by hand
      routes:
        - id: product-route
          uri: lb://product-service     # lb = load balanced, name from Eureka
          predicates:
            - Path=/api/products/**
          filters:
            - StripPrefix=0
            - AddRequestHeader=X-Gateway, shop

        - id: order-route
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
            - Method=GET,POST
          filters:
            - name: CircuitBreaker
              args:
                name: orderCB
                fallbackUri: forward:/fallback/orders
```

### 9.2 Key terms

| Term | Meaning |
|---|---|
| **Route** | One rule: id + destination + predicates + filters |
| **Predicate** | A condition to match a request (`Path`, `Method`, `Header`, `Query`, `Host`, `After`) |
| **Filter** | Changes the request or response (`AddRequestHeader`, `StripPrefix`, `RewritePath`, `Retry`, `RequestRateLimiter`) |

### 9.3 Routes in Java

```java
@Configuration
public class GatewayConfig {

    @Bean
    public RouteLocator routes(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("product-route", r -> r
                .path("/api/products/**")
                .filters(f -> f.addRequestHeader("X-Gateway", "shop"))
                .uri("lb://product-service"))
            .build();
    }
}
```

### 9.4 Custom global filter (log every request)

```java
@Component
public class LoggingFilter implements GlobalFilter, Ordered {

    private static final Logger log = LoggerFactory.getLogger(LoggingFilter.class);

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        log.info("Request: {} {}",
                exchange.getRequest().getMethod(),
                exchange.getRequest().getURI());
        return chain.filter(exchange);   // go to the next filter
    }

    @Override
    public int getOrder() { return -1; }   // lower number runs first
}
```

### 9.5 Rate limiting (needs Redis)

```yaml
filters:
  - name: RequestRateLimiter
    args:
      redis-rate-limiter.replenishRate: 10   # 10 requests per second
      redis-rate-limiter.burstCapacity: 20
      key-resolver: "#{@userKeyResolver}"
```

```java
@Bean
public KeyResolver userKeyResolver() {
    return exchange -> Mono.just(
        exchange.getRequest().getRemoteAddress().getAddress().getHostAddress());
}
```

### 9.6 CORS

```yaml
spring:
  cloud:
    gateway:
      globalcors:
        cors-configurations:
          '[/**]':
            allowedOrigins: "https://myapp.com"
            allowedMethods: [GET, POST, PUT, DELETE]
            allowedHeaders: "*"
```

---

## 10. Centralized Config Server

**Problem:** 20 services, each with its own `application.yml`. Changing one setting means 20 deploys.

**Solution:** Keep all config in a **Git repository**. A **Config Server** serves it to all services.

```mermaid
flowchart LR
    G[(Git Repo<br/>config files)] --> CS[Config Server :8888]
    CS --> P[Product Service]
    CS --> O[Order Service]
    CS --> N[Notification Service]
```

### 10.1 Config Server

Dependency: `spring-cloud-config-server`

```java
@SpringBootApplication
@EnableConfigServer     // Makes this app a config server
public class ConfigServerApplication { ... }
```

```yaml
server:
  port: 8888
spring:
  application:
    name: config-server
  cloud:
    config:
      server:
        git:
          uri: https://github.com/your-name/shop-config
          default-label: main
          clone-on-start: true
```

Git repo files (file name = service name + profile):

```
product-service.yml
product-service-dev.yml
product-service-prod.yml
application.yml            # shared by all services
```

Test it: `http://localhost:8888/product-service/dev`

### 10.2 Config Client

Dependency: `spring-cloud-starter-config`

```yaml
spring:
  application:
    name: product-service
  profiles:
    active: dev
  config:
    import: "optional:configserver:http://localhost:8888"
```

> In old Spring Cloud versions you used `bootstrap.yml`. Now we use `spring.config.import`.

### 10.3 Refresh config without restart

Add Actuator, then:

```java
@RestController
@RefreshScope        // Bean is rebuilt when config is refreshed
public class MessageController {

    @Value("${app.welcome-message}")
    private String message;

    @GetMapping("/message")
    public String msg() { return message; }
}
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, info
```

After you change the Git file, call:

```bash
curl -X POST http://localhost:8081/actuator/refresh
```

For many instances at once use **Spring Cloud Bus** (Kafka or RabbitMQ) with `/actuator/busrefresh`.

### 10.4 Secrets

Do **not** store plain passwords in Git. Options:

- Config Server **encryption** (`{cipher}...` values)
- **HashiCorp Vault**
- **Kubernetes Secrets**
- Cloud secret managers (AWS, Azure, GCP)

---

## 11. Resilience: Circuit Breaker, Retry, Rate Limiter

**Problem:** Service A calls Service B. B is slow. A's threads wait. A runs out of threads. A dies. Then everyone who calls A dies. This is a **cascading failure**.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: failures > threshold
    OPEN --> HALF_OPEN: after wait time
    HALF_OPEN --> CLOSED: test calls succeed
    HALF_OPEN --> OPEN: test calls fail
```

| State | Meaning |
|---|---|
| **CLOSED** | Normal. Calls go through. Failures are counted. |
| **OPEN** | Too many failures. Calls are blocked at once, fallback is used. |
| **HALF_OPEN** | After a wait, a few test calls are allowed to check recovery. |

### 11.1 Setup (Resilience4j)

Dependencies:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
<!-- For annotations, also add: -->
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### 11.2 `@CircuitBreaker` with fallback

```java
@Service
public class ProductGateway {

    private final ProductClient client;
    public ProductGateway(ProductClient client) { this.client = client; }

    @CircuitBreaker(name = "productService", fallbackMethod = "fallback")
    public ProductResponse getProduct(Long id) {
        return client.getProduct(id);
    }

    // Same parameters + an exception parameter at the end
    private ProductResponse fallback(Long id, Throwable ex) {
        return new ProductResponse(id, "Unavailable", BigDecimal.ZERO, 0);
    }
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      productService:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10                  # look at last 10 calls
        failure-rate-threshold: 50               # open if 50% fail
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
        minimum-number-of-calls: 5
        automatic-transition-from-open-to-half-open-enabled: true
```

### 11.3 `@Retry`

```java
@Retry(name = "productService", fallbackMethod = "fallback")
public ProductResponse getProduct(Long id) { ... }
```

```yaml
resilience4j:
  retry:
    instances:
      productService:
        max-attempts: 3
        wait-duration: 500ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
```

> Only retry calls that are **idempotent** (safe to repeat), like GET. Be careful with POST payments.

### 11.4 `@RateLimiter`

```java
@RateLimiter(name = "searchLimiter")
public List<Product> search(String q) { ... }
```

```yaml
resilience4j:
  ratelimiter:
    instances:
      searchLimiter:
        limit-for-period: 10
        limit-refresh-period: 1s
        timeout-duration: 0
```

### 11.5 `@Bulkhead`

Limits how many calls run at the same time (like ship compartments).

```java
@Bulkhead(name = "productService", type = Bulkhead.Type.SEMAPHORE)
public ProductResponse getProduct(Long id) { ... }
```

```yaml
resilience4j:
  bulkhead:
    instances:
      productService:
        max-concurrent-calls: 20
        max-wait-duration: 0
```

### 11.6 `@TimeLimiter`

Works with async return types (`CompletableFuture`).

```java
@TimeLimiter(name = "productService")
@CircuitBreaker(name = "productService", fallbackMethod = "fallbackAsync")
public CompletableFuture<ProductResponse> getAsync(Long id) {
    return CompletableFuture.supplyAsync(() -> client.getProduct(id));
}
```

### 11.7 Order of annotations

Resilience4j applies them in this order (outer to inner):

`Retry` -> `CircuitBreaker` -> `RateLimiter` -> `TimeLimiter` -> `Bulkhead` -> your method

### 11.8 Summary table

| Pattern | Question it answers |
|---|---|
| Circuit Breaker | Should I even try, or is the other side dead? |
| Retry | Should I try again? |
| Timeout / TimeLimiter | How long should I wait? |
| Rate Limiter | How many calls per second are allowed? |
| Bulkhead | How many calls at the same time? |
| Fallback | What do I return if all of the above fails? |

---

## 12. Messaging and Event-Driven Design

With messaging, services talk through a **broker**. The sender does not wait.

```mermaid
flowchart LR
    OS[Order Service<br/>Producer] -->|OrderPlaced event| K[(Kafka Topic<br/>order-events)]
    K --> NS[Notification Service<br/>Consumer]
    K --> IS[Inventory Service<br/>Consumer]
```

### 12.1 Key terms

| Term | Meaning |
|---|---|
| Broker | Server that stores and delivers messages (Kafka, RabbitMQ) |
| Producer | Sends messages |
| Consumer | Reads messages |
| Topic (Kafka) | Named stream of messages |
| Partition | A topic is split in partitions for speed. Order is kept inside one partition. |
| Consumer group | Consumers that share the work. Each message goes to one consumer in the group. |
| Offset | Position of a message in a partition |
| Queue (RabbitMQ) | Holds messages until a consumer takes them |
| Exchange (RabbitMQ) | Receives messages and routes them to queues |
| DLQ / DLT | Dead Letter Queue/Topic. Failed messages go here. |

### 12.2 Kafka with Spring Kafka

Dependency: `spring-kafka`

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
    consumer:
      group-id: notification-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.shop.events"
```

**Event class** (shared contract):

```java
public record OrderPlacedEvent(Long orderId, String email, BigDecimal total) {}
```

**Producer:**

```java
@Service
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderPlacedEvent> kafka;

    public OrderEventPublisher(KafkaTemplate<String, OrderPlacedEvent> kafka) {
        this.kafka = kafka;
    }

    public void publish(OrderPlacedEvent event) {
        // key = orderId so events of the same order stay in order
        kafka.send("order-events", String.valueOf(event.orderId()), event);
    }
}
```

**Topic creation:**

```java
@Configuration
public class KafkaTopicConfig {
    @Bean
    public NewTopic orderTopic() {
        return TopicBuilder.name("order-events").partitions(3).replicas(1).build();
    }
}
```

**Consumer:**

```java
@Service
public class NotificationListener {

    @KafkaListener(topics = "order-events", groupId = "notification-group")
    public void onOrderPlaced(OrderPlacedEvent event) {
        System.out.println("Send email to " + event.email());
    }
}
```

### 12.3 RabbitMQ (short example)

Dependency: `spring-boot-starter-amqp`

```java
@Configuration
public class RabbitConfig {
    @Bean public Queue orderQueue()         { return new Queue("order.queue", true); }
    @Bean public TopicExchange exchange()   { return new TopicExchange("order.exchange"); }
    @Bean public Binding binding(Queue q, TopicExchange e) {
        return BindingBuilder.bind(q).to(e).with("order.created");
    }
    @Bean public Jackson2JsonMessageConverter converter() {
        return new Jackson2JsonMessageConverter();
    }
}

// Producer
rabbitTemplate.convertAndSend("order.exchange", "order.created", event);

// Consumer
@RabbitListener(queues = "order.queue")
public void handle(OrderPlacedEvent event) { ... }
```

### 12.4 Spring Cloud Stream (broker-neutral style)

You write simple `Function`, `Consumer`, `Supplier` beans. Spring binds them to topics.

```java
@Configuration
public class StreamConfig {
    @Bean
    public Consumer<OrderPlacedEvent> orderEvents() {
        return event -> System.out.println("Got " + event);
    }
}
```

```yaml
spring:
  cloud:
    function:
      definition: orderEvents
    stream:
      bindings:
        orderEvents-in-0:
          destination: order-events
          group: notification-group
```

### 12.5 Error handling and DLT

```java
@RetryableTopic(attempts = "4", backoff = @Backoff(delay = 1000, multiplier = 2))
@KafkaListener(topics = "order-events", groupId = "notification-group")
public void listen(OrderPlacedEvent e) { ... }

@DltHandler
public void dlt(OrderPlacedEvent e) {
    // Save to DB or alert the team
}
```

### 12.6 Idempotent consumer

Messages can be delivered **more than once**. Your consumer must handle duplicates. Example: save the `eventId` in a table and skip if already seen.

```java
@Transactional
public void handle(OrderPlacedEvent e) {
    if (processedRepo.existsById(e.eventId())) return;   // already done
    // do the work
    processedRepo.save(new ProcessedEvent(e.eventId()));
}
```

### 12.7 Kafka vs RabbitMQ

| | Kafka | RabbitMQ |
|---|---|---|
| Model | Distributed log | Smart broker with queues |
| Message kept after read | Yes (by retention time) | No (removed after ack) |
| Throughput | Very high | High |
| Replay old messages | Yes | No (not by default) |
| Routing rules | Basic | Rich (exchanges) |
| Good for | Event streaming, big data | Task queues, complex routing |

---

## 13. Distributed Transactions: Saga Pattern

**Problem:** "Place order" touches Order, Payment, and Inventory services. Each has its own DB. You cannot use one `@Transactional`.

**Solution:** A **Saga** = a chain of local transactions. If one step fails, run **compensating actions** (undo steps) for earlier steps.

### 13.1 Choreography (events, no boss)

```mermaid
sequenceDiagram
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    O->>I: OrderCreated
    I->>P: StockReserved
    P-->>I: PaymentFailed
    I->>O: StockReleased (compensate)
    O->>O: Mark order CANCELLED
```

### 13.2 Orchestration (one boss)

```mermaid
flowchart TB
    SO[Saga Orchestrator] -->|1. reserve stock| I[Inventory]
    SO -->|2. take payment| P[Payment]
    SO -->|3. confirm order| O[Order]
    SO -.->|on failure: undo| I
```

| | Choreography | Orchestration |
|---|---|---|
| Control | Distributed (events) | Central (orchestrator) |
| Easy to start | Yes | A bit harder |
| Easy to follow flow | Hard when big | Easy |
| Risk | Hidden spaghetti of events | Orchestrator becomes a big service |

### 13.3 Compensation example

```java
@KafkaListener(topics = "payment-failed")
@Transactional
public void onPaymentFailed(PaymentFailedEvent e) {
    Order order = orderRepo.findById(e.orderId()).orElseThrow();
    order.setStatus(OrderStatus.CANCELLED);   // undo
    publisher.publish(new OrderCancelledEvent(order.getId()));
}
```

### 13.4 Transactional Outbox Pattern

**Problem:** You save to DB and then send to Kafka. If the app crashes between the two steps, data and event do not match.

**Solution:** In the **same DB transaction**, save the business data **and** an "outbox" row. A separate job (or Debezium CDC) reads the outbox and sends to Kafka.

```java
@Transactional
public void placeOrder(OrderRequest req) {
    Order order = orderRepo.save(new Order(req));
    outboxRepo.save(new OutboxEvent("OrderPlaced", toJson(order)));  // same transaction
}

@Scheduled(fixedDelay = 2000)
public void relay() {
    outboxRepo.findUnsent().forEach(e -> {
        kafka.send("order-events", e.payload());
        e.markSent();
    });
}
```

---

## 14. Security: JWT and OAuth2

### 14.1 Big picture

```mermaid
sequenceDiagram
    participant U as Client
    participant A as Auth Server (Keycloak)
    participant G as API Gateway
    participant S as Product Service
    U->>A: 1. Login (username, password)
    A-->>U: 2. JWT access token
    U->>G: 3. Request + Authorization: Bearer <token>
    G->>G: 4. Validate token
    G->>S: 5. Forward request with token
    S->>S: 6. Validate token + check roles
    S-->>U: 7. Response
```

| Term | Meaning |
|---|---|
| Authentication | Who are you? |
| Authorization | What are you allowed to do? |
| JWT | JSON Web Token. A signed string with 3 parts: header.payload.signature |
| OAuth2 | A standard for giving access with tokens |
| OIDC | OpenID Connect. Adds login/identity on top of OAuth2 |
| Resource Server | Your API that accepts tokens |
| Authorization Server | Issues tokens (Keycloak, Auth0, Okta, Spring Authorization Server) |
| Scope / Role | Permission names inside the token |

### 14.2 Make a service a Resource Server

Dependency: `spring-boot-starter-oauth2-resource-server`

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8180/realms/shop
```

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity     // Turns on @PreAuthorize
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())    // OK for stateless token APIs
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/products/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers("/api/products/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth -> oauth
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter())));
        return http.build();
    }

    // Read roles from the token claim and add ROLE_ prefix
    private JwtAuthenticationConverter jwtConverter() {
        JwtGrantedAuthoritiesConverter conv = new JwtGrantedAuthoritiesConverter();
        conv.setAuthoritiesClaimName("roles");
        conv.setAuthorityPrefix("ROLE_");
        JwtAuthenticationConverter jc = new JwtAuthenticationConverter();
        jc.setJwtGrantedAuthoritiesConverter(conv);
        return jc;
    }
}
```

### 14.3 Method security

```java
@Service
public class ProductService {

    @PreAuthorize("hasRole('ADMIN')")             // Check before the method runs
    public void delete(Long id) { ... }

    @PreAuthorize("hasAuthority('SCOPE_product.read')")
    public List<Product> findAll() { ... }

    @PostAuthorize("returnObject.owner == authentication.name")  // Check after
    public Order getOrder(Long id) { ... }
}
```

| Annotation | Meaning |
|---|---|
| `@EnableWebSecurity` | Turns on web security setup |
| `@EnableMethodSecurity` | Turns on method-level annotations |
| `@PreAuthorize` | Check before method call |
| `@PostAuthorize` | Check after method call (can use return value) |
| `@Secured("ROLE_X")` | Simple role check |
| `@RolesAllowed` | Standard Java role check |

### 14.4 Read the current user

```java
@GetMapping("/me")
public Map<String, Object> me(@AuthenticationPrincipal Jwt jwt) {
    return Map.of("user", jwt.getSubject(), "email", jwt.getClaim("email"));
}
```

### 14.5 Pass the token between services (Feign)

```java
@Bean
public RequestInterceptor bearerForwarder() {
    return template -> {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth instanceof JwtAuthenticationToken jwt) {
            template.header("Authorization", "Bearer " + jwt.getToken().getTokenValue());
        }
    };
}
```

### 14.6 Security checklist

- Always use **HTTPS** (TLS).
- Validate the JWT in **every** service, not only in the gateway ("zero trust").
- Keep tokens **short-lived** (5 to 15 minutes) and use refresh tokens.
- Never put secrets in Git or in logs.
- Use **service accounts / client credentials flow** for service-to-service calls with no user.

---

## 15. Observability: Logs, Metrics, Tracing

Three pillars:

| Pillar | Question | Tools |
|---|---|---|
| **Logs** | What happened? | Logback, ELK (Elasticsearch, Logstash, Kibana), Loki |
| **Metrics** | How is it doing? (numbers) | Micrometer, Prometheus, Grafana |
| **Traces** | Where did the request go and how long did each step take? | Micrometer Tracing, OpenTelemetry, Zipkin, Jaeger |

### 15.1 Actuator

Dependency: `spring-boot-starter-actuator`

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true      # adds /actuator/health/liveness and /readiness for Kubernetes
```

| Endpoint | Shows |
|---|---|
| `/actuator/health` | Is the app healthy? |
| `/actuator/info` | App info |
| `/actuator/metrics` | Metric names and values |
| `/actuator/prometheus` | Metrics in Prometheus format |
| `/actuator/env` | Config values (protect it!) |
| `/actuator/loggers` | Change log level at runtime |

### 15.2 Custom health check

```java
@Component
public class InventoryHealth implements HealthIndicator {
    @Override
    public Health health() {
        boolean ok = checkInventoryDb();
        return ok ? Health.up().build()
                  : Health.down().withDetail("reason", "DB unreachable").build();
    }
}
```

### 15.3 Custom metric

```java
@Service
public class OrderService {
    private final Counter orderCounter;

    public OrderService(MeterRegistry registry) {
        this.orderCounter = Counter.builder("orders.placed")
                .description("Number of orders placed")
                .register(registry);
    }

    public void place() {
        // ...
        orderCounter.increment();
    }
}
```

### 15.4 Distributed tracing

Each request gets a **trace id**. Each service step gets a **span id**. The trace id is passed in HTTP headers (and message headers).

```mermaid
flowchart LR
    A["Gateway<br/>trace=abc, span=1"] --> B["Order Service<br/>trace=abc, span=2"]
    B --> C["Product Service<br/>trace=abc, span=3"]
```

Dependencies:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0      # 100% in dev. Use 0.1 or lower in prod.
  zipkin:
    tracing:
      endpoint: http://localhost:9411/api/v2/spans

logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

Now every log line shows the trace id. Search the same id across all services.

> Spring Boot 3 replaced **Spring Cloud Sleuth** with **Micrometer Tracing**. Do not use Sleuth in new projects.

### 15.5 Good logging rules

- Use SLF4J: `private static final Logger log = LoggerFactory.getLogger(X.class);`
- Use placeholders: `log.info("Order {} placed", id)`, not string concatenation.
- Log in **JSON** in production so tools can parse it.
- Never log passwords, tokens, or card numbers.

---

## 16. Testing Microservices

```mermaid
flowchart TB
    E2E["End-to-End Tests (few)"] --> C["Contract / Component Tests"]
    C --> I["Integration Tests"]
    I --> U["Unit Tests (many)"]
```

| Test type | Annotation / Tool | Scope |
|---|---|---|
| Unit | JUnit 5 + Mockito | One class |
| Web layer | `@WebMvcTest` | Controller only |
| Data layer | `@DataJpaTest` | Repository + DB |
| Full app | `@SpringBootTest` | Everything |
| Real DB/Kafka | Testcontainers | Docker in tests |
| Fake other service | WireMock | HTTP stubs |
| Contract | Spring Cloud Contract / Pact | API agreement between services |

### 16.1 Unit test

```java
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock ProductRepository repo;
    @InjectMocks ProductService service;

    @Test
    void findById_whenMissing_throws() {
        when(repo.findById(1L)).thenReturn(Optional.empty());
        assertThrows(ProductNotFoundException.class, () -> service.findById(1L));
    }
}
```

### 16.2 Controller test

```java
@WebMvcTest(ProductController.class)   // Loads only web layer
class ProductControllerTest {

    @Autowired MockMvc mvc;

    @MockitoBean ProductService service;   // Spring Boot 3.4+. Older: @MockBean

    @Test
    void getProduct_returns200() throws Exception {
        when(service.findById(1L)).thenReturn(new ProductResponse(1L, "Phone", BigDecimal.TEN, 5));

        mvc.perform(get("/api/products/1"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.name").value("Phone"));
    }
}
```

### 16.3 Repository test with Testcontainers

```java
@DataJpaTest
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class ProductRepositoryTest {

    @Container
    @ServiceConnection      // Spring Boot 3.1+: auto-wires the datasource
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16");

    @Autowired ProductRepository repo;

    @Test
    void saveAndFind() {
        repo.save(new Product(...));
        assertFalse(repo.findByNameContainingIgnoreCase("pho").isEmpty());
    }
}
```

### 16.4 Fake another service with WireMock

```java
@SpringBootTest
@AutoConfigureWireMock(port = 0)
class OrderServiceIT {

    @Test
    void placeOrder_callsProductService() {
        stubFor(get(urlEqualTo("/api/products/1"))
            .willReturn(okJson("{\"id\":1,\"name\":\"Phone\",\"price\":100,\"stock\":5}")));
        // call your order logic and check the result
    }
}
```

### 16.5 Contract testing (idea)

The **consumer** (Order Service) says: "I expect `GET /api/products/1` to return `id` and `price`." The **provider** (Product Service) has a test that checks it really does. If Product Service changes the API and breaks the contract, its build **fails** before release.

---

## 17. Docker and Docker Compose

### 17.1 Dockerfile (multi-stage)

```dockerfile
# Stage 1: build
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: run (small image)
FROM eclipse-temurin:17-jre
WORKDIR /app
RUN useradd -ms /bin/bash ayan
USER ayan
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Or use Spring Boot's own builder (no Dockerfile needed):

```bash
mvn spring-boot:build-image -Dspring-boot.build-image.imageName=shop/product-service
```

### 17.2 docker-compose.yml

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: ayan
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: products_db
    ports: ["5432:5432"]
    volumes:
      - pgdata:/var/lib/postgresql/data

  kafka:
    image: apache/kafka:3.8.0
    ports: ["9092:9092"]

  eureka-server:
    build: ./eureka-server
    ports: ["8761:8761"]

  product-service:
    build: ./product-service
    depends_on: [postgres, eureka-server]
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/products_db
      SPRING_DATASOURCE_USERNAME: ayan
      SPRING_DATASOURCE_PASSWORD: secret
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka
    ports: ["8081:8081"]

  api-gateway:
    build: ./api-gateway
    depends_on: [eureka-server]
    environment:
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka
    ports: ["8080:8080"]

volumes:
  pgdata:
```

Run: `docker compose up --build`

> Inside Docker, use the **service name** (like `postgres`) as host, not `localhost`.

---

## 18. Kubernetes Basics

Kubernetes (K8s) runs and manages your containers.

| K8s object | Meaning |
|---|---|
| **Pod** | Smallest unit. One or more containers. |
| **Deployment** | Keeps N copies of a pod running, handles rolling updates |
| **Service** | Stable name and IP for a group of pods (this is service discovery) |
| **Ingress** | HTTP entry from outside to services |
| **ConfigMap** | Non-secret config |
| **Secret** | Secret config (passwords) |
| **HPA** | Auto-scale pods by CPU or custom metrics |
| **Namespace** | Group and separate resources |

### 18.1 Deployment + Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 3
  selector:
    matchLabels: { app: product-service }
  template:
    metadata:
      labels: { app: product-service }
    spec:
      containers:
        - name: product-service
          image: shop/product-service:1.0.0
          ports:
            - containerPort: 8081
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: prod
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef: { name: db-secret, key: password }
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8081 }
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8081 }
          resources:
            requests: { cpu: "250m", memory: "384Mi" }
            limits:   { cpu: "500m", memory: "512Mi" }
---
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector: { app: product-service }
  ports:
    - port: 80
      targetPort: 8081
```

Now other pods call `http://product-service` and K8s load balances. In K8s you often do **not** need Eureka or Config Server. Use K8s Service, ConfigMap, and Secret instead.

### 18.2 Eureka vs Kubernetes-native

| Need | Spring Cloud way | Kubernetes way |
|---|---|---|
| Service discovery | Eureka | Service + DNS |
| Config | Config Server | ConfigMap / Secret |
| Load balancing | Spring Cloud LoadBalancer | Service (kube-proxy) |
| Gateway | Spring Cloud Gateway | Ingress / Gateway API (or keep Spring Cloud Gateway) |

---

## 19. Important Design Patterns

| Pattern | Idea | Tool in Spring |
|---|---|---|
| **Database per Service** | Each service owns its data | Separate schema or DB |
| **API Gateway** | One entry point | Spring Cloud Gateway |
| **Service Discovery** | Find services by name | Eureka, K8s DNS |
| **Externalized Config** | Config outside code | Config Server, env vars |
| **Circuit Breaker** | Stop calling a failing service | Resilience4j |
| **Retry / Timeout / Bulkhead** | Handle slow or failing calls | Resilience4j |
| **Saga** | Distributed transaction by steps + undo | Events, orchestrator |
| **Transactional Outbox** | Reliable DB write + event send | Outbox table, Debezium |
| **Event-Driven** | Services react to events | Kafka, RabbitMQ |
| **CQRS** | Separate models for write and read | Two services / two models |
| **Event Sourcing** | Store events, not just current state | Axon Framework |
| **API Composition** | Gateway/service joins data from many services | Aggregator service |
| **BFF** (Backend for Frontend) | One gateway per client type | Separate gateway apps |
| **Strangler Fig** | Move from monolith to microservices step by step | Route by URL in gateway |
| **Sidecar** | Helper container beside your app | Service mesh (Istio) |
| **Idempotency** | Same request twice = same result | Idempotency-Key header |
| **Anti-Corruption Layer** | Protect your model from a legacy model | Adapter class |

### 19.1 CQRS in one picture

```mermaid
flowchart LR
    C[Client] -->|Commands: create, update| W[Write Service] --> WD[(Write DB)]
    W -->|events| R[Read Service] --> RD[(Read DB)]
    C -->|Queries| R
```

### 19.2 Strangler Fig in one picture

```mermaid
flowchart LR
    C[Client] --> GW[Gateway]
    GW -->|/api/orders/**| NEW[New Order Microservice]
    GW -->|everything else| OLD[Old Monolith]
```

### 19.3 API Composition example

```java
@Service
public class OrderDetailsService {
    private final OrderRepository orders;
    private final ProductClient products;
    private final UserClient users;

    public OrderDetails get(Long orderId) {
        Order o = orders.findById(orderId).orElseThrow();
        ProductResponse p = products.getProduct(o.getProductId());
        UserResponse u = users.getUser(o.getUserId());
        return new OrderDetails(o, p, u);   // joined in code, not in SQL
    }
}
```

---

## 20. Anti-Patterns to Avoid

> **Anti-pattern 1: Shared database.**
> Two services read the same tables. A schema change breaks both. Use APIs or events.

> **Anti-pattern 2: Distributed monolith.**
> Services are separate, but they must be deployed together and call each other in long chains. You get all the pain and none of the gain.

> **Anti-pattern 3: Too small services ("nano-services").**
> One service per table. Too many network calls. Split by **business capability** (Domain-Driven Design bounded context), not by table.

> **Anti-pattern 4: Chatty calls.**
> Calling 10 services to build one page. Use API composition, caching, or events with local copies of needed data.

> **Anti-pattern 5: No timeouts.**
> Default timeouts can be very long or infinite. Always set connect and read timeouts.

> **Anti-pattern 6: Retry everything blindly.**
> Retrying a POST "pay" can charge the customer twice. Retry only idempotent calls or use idempotency keys.

> **Anti-pattern 7: Sharing a "common" library with business logic.**
> It couples all services. Share only tiny things (event DTOs) and version them.

> **Anti-pattern 8: Hard-coded URLs and secrets.**
> Use discovery, config, and secret stores.

> **Anti-pattern 9: No observability.**
> You cannot fix what you cannot see. Add logs, metrics, traces from day one.

> **Anti-pattern 10: Using `ddl-auto=update` in production.**
> Use Flyway or Liquibase.

> **Anti-pattern 11: Exposing entities in the API.**
> Use DTOs.

> **Anti-pattern 12: Starting with microservices for a tiny app.**
> Start with a modular monolith.

---

## 21. Quick Reference Tables

### 21.1 Spring Boot and Web annotations

| Annotation | Use |
|---|---|
| `@SpringBootApplication` | Main class (config + auto-config + scan) |
| `@RestController` | REST controller |
| `@RequestMapping` / `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` / `@PatchMapping` | URL mapping |
| `@PathVariable` / `@RequestParam` / `@RequestBody` / `@RequestHeader` | Read request data |
| `@ResponseStatus` | Set status code |
| `@RestControllerAdvice` + `@ExceptionHandler` | Global error handling |
| `@Valid` / `@Validated` | Turn on validation |
| `@Service` / `@Repository` / `@Component` / `@Configuration` / `@Bean` | Bean creation |
| `@Value` / `@ConfigurationProperties` | Read config |
| `@Profile` | Bean for a profile only |
| `@Transactional` | Database transaction |
| `@Scheduled` + `@EnableScheduling` | Run a method on a timer |
| `@Async` + `@EnableAsync` | Run a method in another thread |
| `@Cacheable` / `@CacheEvict` / `@CachePut` + `@EnableCaching` | Caching |

### 21.2 Spring Cloud annotations

| Annotation | Use |
|---|---|
| `@EnableEurekaServer` | Eureka registry |
| `@EnableDiscoveryClient` | Register/discover (optional in new versions) |
| `@LoadBalanced` | Use service names in RestTemplate/WebClient/RestClient |
| `@EnableFeignClients` | Turn on Feign |
| `@FeignClient(name=...)` | Declare a Feign client interface |
| `@EnableConfigServer` | Config Server |
| `@RefreshScope` | Reload bean on config refresh |
| `@CircuitBreaker` | Circuit breaker |
| `@Retry` | Retry |
| `@RateLimiter` | Rate limit |
| `@Bulkhead` | Limit parallel calls |
| `@TimeLimiter` | Time limit for async calls |

### 21.3 Messaging annotations

| Annotation | Use |
|---|---|
| `@KafkaListener` | Consume from Kafka |
| `@EnableKafka` | Turn on Kafka (auto in Boot) |
| `@RetryableTopic` | Retry topics + DLT |
| `@DltHandler` | Handle dead-letter messages |
| `@RabbitListener` | Consume from RabbitMQ |
| `@EnableRabbit` | Turn on Rabbit (auto in Boot) |

### 21.4 Security annotations

| Annotation | Use |
|---|---|
| `@EnableWebSecurity` | Web security config |
| `@EnableMethodSecurity` | Turn on method security |
| `@PreAuthorize` / `@PostAuthorize` | Check access |
| `@Secured` / `@RolesAllowed` | Role check |
| `@AuthenticationPrincipal` | Inject current user/JWT |

### 21.5 Testing annotations

| Annotation | Use |
|---|---|
| `@SpringBootTest` | Full context |
| `@WebMvcTest` | Controller slice |
| `@DataJpaTest` | JPA slice |
| `@MockitoBean` (Boot 3.4+) / `@MockBean` (older) | Mock bean in context |
| `@Mock` / `@InjectMocks` | Plain Mockito |
| `@Testcontainers` / `@Container` / `@ServiceConnection` | Docker containers in tests |
| `@AutoConfigureWireMock` | Fake HTTP server |
| `@ActiveProfiles("test")` | Use the test profile |

### 21.6 Common ports (our example)

| Service | Port |
|---|---|
| API Gateway | 8080 |
| Product Service | 8081 |
| Order Service | 8082 |
| Notification Service | 8083 |
| Config Server | 8888 |
| Eureka Server | 8761 |
| Zipkin | 9411 |
| Kafka | 9092 |
| Keycloak | 8180 |

### 21.7 Learning path

1. Spring Boot REST + JPA
2. Validation, DTOs, exceptions
3. Eureka + Feign + Gateway
4. Config Server
5. Resilience4j
6. Kafka + events + Saga
7. Security (JWT/OAuth2)
8. Observability
9. Testing (Testcontainers, contracts)
10. Docker, then Kubernetes

---

## 22. Practice Q&A

**Q1. What is the difference between a monolith and microservices?**
A monolith is one deployable app with one database. Microservices are many small apps, each with its own database, that you deploy and scale separately.

**Q2. Why do we use service discovery?**
Service addresses change in the cloud (scaling, restarts). A registry like Eureka lets services find each other by **name** instead of fixed IP and port.

**Q3. What does `@LoadBalanced` do?**
It adds client-side load balancing to `RestTemplate`, `RestClient.Builder`, or `WebClient.Builder`. You can then use `http://service-name/...` and the call is spread across instances.

**Q4. What does `@FeignClient` do?**
It turns a Java interface into an HTTP client. You describe the endpoints with Spring MVC annotations, and Spring creates the implementation.

**Q5. What is an API Gateway and why use it?**
A single entry point. It handles routing, security, rate limiting, CORS, and logging, so clients do not need to know about the internal services.

**Q6. Explain the three states of a circuit breaker.**
CLOSED: calls pass and failures are counted. OPEN: calls are blocked and a fallback is used. HALF_OPEN: a few test calls check if the service has recovered.

**Q7. Why must a Feign/REST fallback method have the same parameters?**
Resilience4j finds the fallback by name and matches its parameters to the original method, plus an optional exception parameter at the end.

**Q8. Can we use `@Transactional` across two microservices?**
No. It works only for one database. Use the Saga pattern with compensating actions.

**Q9. What is the Outbox pattern?**
Save the business data and an event row in the **same local transaction**. A relay then publishes the event. This avoids lost or phantom events.

**Q10. Why must message consumers be idempotent?**
Brokers can deliver the same message twice. The consumer must give the same result when it sees a duplicate.

**Q11. Kafka or RabbitMQ?**
Kafka: high volume, event streaming, replay. RabbitMQ: task queues and flexible routing.

**Q12. What replaced Spring Cloud Sleuth?**
Micrometer Tracing (with Brave or OpenTelemetry) in Spring Boot 3+.

**Q13. What is the difference between `@Value` and `@ConfigurationProperties`?**
`@Value` reads one property. `@ConfigurationProperties` binds a whole group to a typed class with validation support.

**Q14. What does `@RefreshScope` do?**
Beans in this scope are re-created when `/actuator/refresh` is called, so they pick up new config without a restart.

**Q15. How do we secure microservices?**
Use OAuth2/OIDC with an authorization server (like Keycloak). Clients send a JWT. Each service is a resource server that validates the token. Use `@PreAuthorize` for role checks. Use HTTPS everywhere.

**Q16. What is a "distributed monolith"?**
A system split into services that are still tightly coupled (shared DB, long call chains, joint deployment). It is the worst of both worlds.

**Q17. Choreography vs orchestration in Saga?**
Choreography: services react to each other's events, no central control. Orchestration: a central orchestrator tells each service what to do and handles undo.

**Q18. What are liveness and readiness probes?**
Liveness: "Is the app alive? If not, restart it." Readiness: "Is the app ready for traffic? If not, do not send requests."

**Q19. Why one database per service?**
Loose coupling and independent change. No service can break another by changing a table.

**Q20. How do you find the cause of a slow request across 5 services?**
Use distributed tracing. Take the trace id from the logs, open it in Zipkin or Jaeger, and see the time spent in each span.

---

### Mini Project Ideas

1. Build **product-service** + **order-service** with Feign and Eureka.
2. Add an **API Gateway** with JWT check using Keycloak.
3. Add **Kafka**: order-service publishes `OrderPlaced`, **notification-service** consumes it.
4. Add **Resilience4j** to the Feign call and test by stopping product-service.
5. Add **Zipkin** and follow one request across all services.
6. Run everything with **Docker Compose**, then move to **Kubernetes**.

---

*End of tutorial.*