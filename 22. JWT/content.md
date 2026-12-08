# Cryptography, JWT and OAuth2 in Spring Boot

## Table of Contents

1. [Why We Need Cryptography](#1-why-we-need-cryptography)
2. [Encryption and Decryption](#2-encryption-and-decryption)
3. [Symmetric vs Asymmetric Keys](#3-symmetric-vs-asymmetric-keys)
4. [Digital Signature](#4-digital-signature)
5. [Why JWT?](#5-why-jwt)
6. [What is JWT?](#6-what-is-jwt)
7. [JWT Project Setup](#7-jwt-project-setup)
8. [Custom Login Endpoint](#8-custom-login-endpoint)
9. [Generating the Token](#9-generating-the-token)
10. [Creating the JWT Filter](#10-creating-the-jwt-filter)
11. [Setting Authentication in SecurityContext](#11-setting-authentication-in-securitycontext)
12. [Validating the Token](#12-validating-the-token)
13. [Complete JWT Flow (Summary)](#13-complete-jwt-flow-summary)
14. [OAuth2 Login](#14-oauth2-login)
15. [Google Login](#15-google-login)
16. [GitHub Login](#16-github-login)
17. [Quick Reference](#17-quick-reference)
18. [Practice Questions](#18-practice-questions)

---

## 1. Why We Need Cryptography

When data travels on the internet (client to server, or server to client), **anyone in the middle can see it**. This is called a **Man-in-the-Middle (MITM) attack**.

There are two types of attack:

| Attack Type | What the attacker does |
|---|---|
| **Passive attack** | Only **reads** your data |
| **Active attack** | **Reads and changes** your data |

**Example:**
- Person A sends to Person B: "Let's meet at the cafe at 5:00 PM".
- Person C catches the message, changes it to "6:00 PM", and sends it to B.
- B now goes at the wrong time.

```mermaid
flowchart LR
    A[Person A] -->|"Meet at 5 PM"| C[Person C - Attacker]
    C -->|"Meet at 6 PM (changed)"| B[Person B]
```

### What do we need?

1. Even if someone sees the data, **they must not be able to read it**.
2. Even if someone changes the data, **B must be able to find out** that it was changed.

We solve both with **cryptography**.

---

## 2. Encryption and Decryption

| Term | Meaning |
|---|---|
| **Plain text** | Normal readable data |
| **Cipher text** | Unreadable (scrambled) data |
| **Encryption** | Plain text → Cipher text (using a **key**) |
| **Decryption** | Cipher text → Plain text (using a **key**) |

```mermaid
flowchart LR
    A["A writes: Plain text"] -->|Encrypt with key| CT["Cipher text"]
    CT -->|Travels on internet| B["B receives"]
    B -->|Decrypt with key| PT["Plain text"]
```

- If attacker C gets the cipher text, C **cannot read it** because C does not have the key.
- B can read it because B has the correct key.

The **key** is the most important part. Keys are of two types: **symmetric** and **asymmetric**.

---

## 3. Symmetric vs Asymmetric Keys

### 3.1 Symmetric Key Cryptography

- A and B use the **same key**.
- The key can be any normal text or string.
- If A encrypts with this key, B must use the **same key** to decrypt.

**Advantages**
- Fast.
- Can use a large key size (bigger key = more secure).

**Problems**
1. The key must be shared **before** the communication. You cannot send it over the internet, because attacker C can also see it.
2. **Too many keys** in a big network:
   - A and B use key `K1`.
   - A and D need a different key `K2`.
   - D and E need another key `K3`.
   - If A wants to talk to everyone, A must manage many keys.

### 3.2 Asymmetric Key Cryptography

Here we do **not** use one shared key. Every person has **two keys**:

| Key | Who knows it? |
|---|---|
| **Private key** | Only the **owner** |
| **Public key** | **Everyone** in the network |

**Golden rule:** Whatever you encrypt with one key, you can only decrypt with the **opposite** key.

- Encrypt with **public key** → Decrypt with **private key**
- Encrypt with **private key** → Decrypt with **public key**

**Example: A wants to send a secret message to B**

1. A takes **B's public key** (anyone can get it from a central place).
2. A encrypts the message with B's public key.
3. B decrypts it with **B's private key**.
4. Attacker C cannot decrypt it, because C does not have B's private key.

```mermaid
flowchart LR
    A["A"] -->|"Encrypt with B's PUBLIC key"| M["Cipher text"]
    M --> B["B"]
    B -->|"Decrypt with B's PRIVATE key"| R["Plain text"]
```

### 3.3 Common Algorithms

| Type | Algorithms |
|---|---|
| Symmetric | AES, DES |
| Asymmetric | RSA, ECC |

Each algorithm has its own strengths and weaknesses. Some are faster, some are more secure. Choose based on your need.

### 3.4 Comparison

| Point | Symmetric | Asymmetric |
|---|---|---|
| Number of keys | 1 shared key | 2 keys (public + private) |
| Speed | Faster | Slower |
| Key sharing | Hard (must share before) | Easy (public key is open) |
| Managing many users | Difficult | Easy |

### 3.5 The Remaining Problem

Encryption alone does **not prove who sent the message**.

- Anyone can get B's public key.
- Attacker C can write "Meet at 6 PM", encrypt it with B's public key, and send it.
- B decrypts it successfully and thinks A sent it.

We need a way to **prove identity**. That is the **digital signature**.

---

## 4. Digital Signature

A digital signature proves **who** sent the message.

**Idea:** The sender encrypts the message with **their own private key**.

1. A encrypts the message with **A's private key**.
2. B tries to decrypt it with **A's public key**.
3. If decryption works → it is **proven** that only A sent it (only A has A's private key).

**If attacker C sends a fake message:**
- C must use **C's private key** (C does not have A's private key).
- B tries A's public key → **fails**.
- B knows the message did not come from A.

Also, A **cannot deny** later that he sent it. This is called **non-repudiation**.

### The new problem: No secrecy

A signature gives identity but **no secrecy**. Attacker C can also decrypt the message using A's public key (it is public). So C can read it.

### The solution: Double encryption

```mermaid
flowchart LR
    A["A: Plain text"] -->|"1. Encrypt with B's PUBLIC key"| L1["Layer 1"]
    L1 -->|"2. Encrypt with A's PRIVATE key"| L2["Layer 2"]
    L2 --> B["B receives"]
    B -->|"3. Decrypt with A's PUBLIC key (proves A sent it)"| L1b["Layer 1"]
    L1b -->|"4. Decrypt with B's PRIVATE key (only B can)"| P["Plain text"]
```

| Layer | Key used by A | Gives us |
|---|---|---|
| First | B's public key | **Security** (only B can read) |
| Second | A's private key | **Identity** (proof A sent it) |

Even if C removes the outer layer using A's public key, the inner layer is still locked with B's public key. C cannot open it.

> **Why this matters for JWT:** JWT uses the same ideas — **signing** a token to prove it is genuine and not changed.

---

## 5. Why JWT?

### 5.1 A Coffee Shop Story

Imagine you buy coffee daily for **$1**. You decide to take a **monthly membership for $20**.

**Approach 1: Shop remembers your face**
- Works only if the same person is always there. Not reliable.

**Approach 2: Shop writes your entry in a book (with an ID)**
- You say "My ID is 102". The shop checks the book.
- **Problem:** The shop opens a branch in another city. That branch does **not have your book**. You cannot get coffee there. This is a **scaling problem**.

**Approach 3: Shop gives you a pass (card)**
- The pass says: *name, amount paid, start date, end date, what you can get (only coffee)*.
- Any branch can read the pass and give you coffee. No book needed.
- **Problem:** A friend can **make a fake pass**.
- **Fix:** The shop **signs** the pass (a stamp or digital signature). Fake passes will not have a valid signature.

### 5.2 Same Story in the IT World

| Coffee Shop | Web Application |
|---|---|
| Book with ID | **Session ID** (stored on server) |
| Pass with all details + signature | **JWT token** (signed) |
| Many branches | Many servers (horizontal scaling) |

**How session-based login works:**
- User logs in. Server creates a **session ID** (like `JSESSIONID`) and stores it.
- Browser sends this ID in a cookie with every request.

**Problem with multiple servers:**
- The session ID exists only on **one server**.
- Possible fixes: share a database/cache for sessions, or make the load balancer always send a user to the same server ("sticky session").

**The token way (JWT):**
- After login, the server gives the client a **signed token** that has all the user information.
- Client sends this token with every request.
- **Any server** can verify the signature. **No session storage** is needed.

### 5.3 Session vs JWT

| Point | Session ID | JWT |
|---|---|---|
| Where is user data stored? | On the server | Inside the token (client holds it) |
| Server is | Stateful | **Stateless** |
| Scaling to many servers | Needs shared session store | Easy |
| Proof of validity | Lookup on server | **Signature check** |

---

## 6. What is JWT?

**JWT** = **J**SON **W**eb **T**oken.

- It is an open industry standard (**RFC 7519**).
- It is a safe way to transfer data between two parties.
- Plain JSON or XML can be too long. JWT is a **compact, encoded** format.

You can test and decode tokens on the website **jwt.io**.

### 6.1 Structure of a JWT

A JWT has **3 parts**, separated by dots:

```
HEADER.PAYLOAD.SIGNATURE
```

| Part | What it contains |
|---|---|
| **Header** | Algorithm used (like `HS256`) and token type (`JWT`) |
| **Payload** | The data (called **claims**): subject (user), issued time, expiry time, etc. |
| **Signature** | Used to check the token was **not changed** |

**Example decoded payload:**

```json
{
  "sub": "navin",
  "iat": 1516239022,
  "exp": 1516240822
}
```

| Claim | Meaning |
|---|---|
| `sub` | Subject — the user |
| `iat` | Issued At — when the token was created |
| `exp` | Expiration time — when the token stops working |

You can add more claims, but **keep the payload small**. The token is sent in the HTTP header and some servers reject big headers.

### 6.2 Algorithms

| Algorithm | Type | Meaning |
|---|---|---|
| `HS256` | Symmetric | HMAC + SHA-256, one secret key shared by both sides |
| `RS256` | Asymmetric | RSA, public/private keys |
| `ES256`, `PS256` | Asymmetric | Other options |

A bigger number (256, 384, 512) means a bigger key and more strength.

### 6.3 Signed is NOT the same as Encrypted

By default, JWT is **only signed**:
- Nobody can **change** it without breaking the signature.
- But **anyone can read** it (it is only Base64 encoded).

> ⚠️ **Anti-pattern:** Never put secret data (password, phone number, SSN, bank details) in the JWT payload.

(JWT can also be encrypted, but that is not the default.)

### 6.4 How JWT Works

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. Send username + password
    S->>S: 2. Verify credentials
    S-->>C: 3. Send JWT token
    Note over C: Client saves the token
    C->>S: 4. Request + token (Authorization header)
    S->>S: 5. Verify token
    S-->>C: 6. Send response
```

So the server has **two jobs**:
1. **Create** the token (after login).
2. **Verify** the token (on every next request).

We use a library for both jobs.

---

## 7. JWT Project Setup

We continue with a **Student Management** application that already has Spring Security with database users, `BCrypt`, and a `DaoAuthenticationProvider`.

### 7.1 Project Parts

| Package | Classes |
|---|---|
| `controller` | `HelloController`, `StudentController`, `UserController` |
| `model` | `Student`, `User`, `UserPrincipal` |
| `dao` | Repository interfaces |
| `service` | `MyUserDetailsService`, `UserService` |
| `config` | `SecurityConfig` |

### 7.2 Make `HelloController` a REST Controller

```java
@RestController
public class HelloController {

    @GetMapping("hello")
    public String greet() {
        return "Hello World";
    }
}
```

### 7.3 `application.properties`

```properties
# Create table if it is not there
spring.jpa.hibernate.ddl-auto=update
# Show SQL in the console
spring.jpa.show-sql=true
```

(Change the port or database name as per your machine.)

### 7.4 Auto-generate the User ID

We do not want to send the `id` from the client. Let the database create it.

```java
@Entity
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String username;
    private String password;

    // getters and setters
}
```

### 7.5 Allow `register` Without Login

All URLs are secured. But a new user has no account yet, so `register` must be open.

```java
.authorizeHttpRequests(request -> request
        .requestMatchers("register").permitAll()   // open to everyone
        .anyRequest().authenticated())             // everything else needs login
```

### 7.6 Current `SecurityConfig`

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Autowired
    private UserDetailsService userDetailsService;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(customizer -> customizer.disable())           // disable CSRF
                .authorizeHttpRequests(request -> request
                        .requestMatchers("register").permitAll()
                        .anyRequest().authenticated())
                .httpBasic(Customizer.withDefaults())
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)) // no session
                .build();
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(new BCryptPasswordEncoder(12));
        return provider;
    }
}
```

**Important points:**
- **`STATELESS`** is a must for JWT. The server must not keep any session.
- `DaoAuthenticationProvider` checks username and password against the **database**.
- `BCrypt` is used to hash passwords.

### 7.6 Test the Register API

Use Postman (or any API tool):

- Method: **POST** (not GET!)
- URL: `/register`
- Authorization: **No Auth**
- Body (JSON):

```json
{
  "username": "navin",
  "password": "n@123"
}
```

The response returns the saved user. Check your database table — the new row should be there.

---

## 8. Custom Login Endpoint

After registration, the user must **log in**. On a successful login, we should return a **JWT token**.

### 8.1 Open the `login` URL Too

```java
.requestMatchers("register", "login").permitAll()
```

### 8.2 Create an `AuthenticationManager` Bean

To check the username and password ourselves, we need the **`AuthenticationManager`**.

> **How it works:** Request → `AuthenticationManager` → `AuthenticationProvider` (our `DaoAuthenticationProvider`) → database check.

Spring does not give us this object as a bean by default, so we create it in `SecurityConfig`:

```java
@Bean
public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
        throws Exception {
    return config.getAuthenticationManager();
}
```

- `AuthenticationConfiguration` already knows about the manager.
- `getAuthenticationManager()` returns it, and `@Bean` lets us inject it anywhere.

### 8.3 Login Method in `UserController`

```java
@RestController
public class UserController {

    @Autowired
    private UserService service;

    @Autowired
    private AuthenticationManager authenticationManager;

    @PostMapping("register")
    public User register(@RequestBody User user) {
        return service.saveUser(user);
    }

    @PostMapping("login")
    public String login(@RequestBody User user) {

        Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        user.getUsername(),      // principal  (first)
                        user.getPassword()));    // credentials (second)

        if (authentication.isAuthenticated()) {
            return "Success";                    // we will replace this with a token
        } else {
            return "Login Failed";
        }
    }
}
```

**Line by line:**

| Code | Meaning |
|---|---|
| `UsernamePasswordAuthenticationToken(username, password)` | An object that holds the login details |
| `authenticationManager.authenticate(...)` | Checks the details with the database (through the provider) |
| `authentication.isAuthenticated()` | `true` if username and password are correct |

> **Note:** If the password is wrong, Spring throws an exception and the client gets **403 Forbidden**. The `else` part is not usually reached.

> ⚠️ Pass **username first, then password**. Mixing the order is a common mistake.

---

## 9. Generating the Token

Now we replace `"Success"` with a real **JWT token**.

### 9.1 Add Dependencies

We need a JWT library. We use **jjwt**. It comes in three parts:

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.11.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
```

| Dependency | Why |
|---|---|
| `jjwt-api` | The API (interfaces we use in code) |
| `jjwt-impl` | The actual implementation |
| `jjwt-jackson` | JSON conversion (if you get JSON errors, this is needed) |

After adding, **reload Maven**.

### 9.2 Change the Controller to Return a Token

```java
@Autowired
private JwtService jwtService;

@PostMapping("login")
public String login(@RequestBody User user) {
    Authentication authentication = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(user.getUsername(), user.getPassword()));

    if (authentication.isAuthenticated()) {
        return jwtService.generateToken(user.getUsername());   // return token
    } else {
        return "Login Failed";
    }
}
```

The token logic is business logic, so we keep it in a separate **service class**, not in the controller.

### 9.3 Create `JwtService`

```java
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;

import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import java.security.Key;
import java.security.NoSuchAlgorithmException;
import java.util.*;

@Service
public class JwtService {

    private String secretKey = "";

    // Generate a secret key when the service is created
    public JwtService() {
        try {
            KeyGenerator keyGen = KeyGenerator.getInstance("HmacSHA256");
            SecretKey sk = keyGen.generateKey();
            secretKey = Base64.getEncoder().encodeToString(sk.getEncoded());
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException(e);
        }
    }

    public String generateToken(String username) {

        Map<String, Object> claims = new HashMap<>();   // extra data (empty for now)

        return Jwts.builder()
                .setClaims(claims)
                .setSubject(username)                                          // who
                .setIssuedAt(new Date(System.currentTimeMillis()))             // when created
                .setExpiration(new Date(System.currentTimeMillis()
                        + 1000 * 60 * 3))                                      // 3 minutes
                .signWith(getKey(), SignatureAlgorithm.HS256)                  // sign it
                .compact();                                                    // build string
    }

    private Key getKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secretKey);
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

### 9.4 Understanding `generateToken`

| Method | What it does |
|---|---|
| `Jwts.builder()` | Starts building a token |
| `setClaims(claims)` | Sets the payload data (a `Map`) |
| `setSubject(username)` | Sets the **user** in the token |
| `setIssuedAt(...)` | Sets the creation time |
| `setExpiration(...)` | Sets when the token expires |
| `signWith(key, algorithm)` | Signs the token with the key using `HS256` |
| `compact()` | Gives the final token as a `String` |

**Expiry time:** `1000 * 60 * 3`
- `1000` ms = 1 second
- `* 60` = 1 minute
- `* 3` = 3 minutes
(Use `1000 * 60 * 30` for 30 minutes.)

### 9.5 Understanding the Secret Key

The key is used to **sign** the token and to **verify** it later.

| Way to get the key | Note |
|---|---|
| Hard-code a Base64 string | Simple, but **not safe** (anyone with the code sees it) |
| Generate with `KeyGenerator` (as above) | Safer than hard-coding |

- `Keys.hmacShaKeyFor(bytes)` builds a proper HMAC key from the bytes.
- `Decoders.BASE64.decode(...)` converts the Base64 text back to bytes.

> ⚠️ **Anti-pattern:** Hard-coding the secret key in source code.
>
> ℹ️ **Note:** In our example the key is generated every time the application starts. So **old tokens stop working after a restart** (you will see a *"JWT signature does not match"* error). In real projects, keep the key in a secure place (environment variable or secret manager) so all servers share the same key.

### 9.6 Test the Login

1. Register a new user (e.g., `harsh` / `h@123`) using **POST** `/register`.
2. Call **POST** `/login` with the same details.
3. The response is now a **token** (a long string with 2 dots).
4. Paste it into **jwt.io** to see the header, payload (`sub`, `iat`, `exp`) and signature.

The token is created, but if we send it to `/hello`, we still get **403 Forbidden**. The server has no code yet to **verify** the token. That is next.

---

## 10. Creating the JWT Filter

### 10.1 What is a Filter?

Spring Boot runs on **Tomcat (a servlet container)**. Every request goes through servlets behind the scenes.

A **filter** sits **between the client and the servlet**. It can check or change the request before it reaches the servlet. You can have many filters in a **chain**.

```mermaid
flowchart LR
    C[Client] --> F1[Filter 1] --> F2[Filter 2] --> F3[Filter 3] --> S[Servlet / Controller]
```

Spring Security already has many built-in filters. One of them is the **`UsernamePasswordAuthenticationFilter`**, which checks username and password.

We want to use a token instead. So we add **our own filter before it**.

```mermaid
flowchart LR
    R[Request] --> J["JwtFilter (our filter)"] --> U[UsernamePasswordAuthenticationFilter] --> C[Controller]
```

### 10.2 Add the Filter in `SecurityConfig`

```java
@Autowired
private JwtFilter jwtFilter;

@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
            .csrf(customizer -> customizer.disable())
            .authorizeHttpRequests(request -> request
                    .requestMatchers("register", "login").permitAll()
                    .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .sessionManagement(session ->
                    session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)  // our filter
            .build();
}
```

`addFilterBefore(ourFilter, existingFilterClass)` means: *run `ourFilter` before the existing filter*. (There is also `addFilterAfter`.)

### 10.3 Create `JwtFilter`

```java
@Component
public class JwtFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {
        // token checking logic comes here
    }
}
```

| Part | Meaning |
|---|---|
| `@Component` | Makes it a Spring bean so we can `@Autowired` it |
| `OncePerRequestFilter` | Runs this filter **only once for every request** |
| `request` | Has data from the client (including the token) |
| `response` | Used to send data back |
| `filterChain` | Used to call the **next filter** |

---

## 11. Setting Authentication in SecurityContext

Spring Security only understands an **`Authentication` object**. It does not know about JWT. So our filter must:

1. Read the token from the request.
2. Validate it.
3. Create an `Authentication` object.
4. Put it in the `SecurityContext`.

### 11.1 The Token Comes in the Header

The client sends:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOi....
```

`"Bearer "` has 6 letters + 1 space = **7 characters**. The real token starts at **index 7**.

### 11.2 Full `JwtFilter` Code

```java
@Component
public class JwtFilter extends OncePerRequestFilter {

    @Autowired
    private JwtService jwtService;

    @Autowired
    private ApplicationContext context;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");
        String token = null;
        String username = null;

        // 1. Get token and username from the header
        if (authHeader != null && authHeader.startsWith("Bearer ")) {
            token = authHeader.substring(7);
            username = jwtService.extractUserName(token);
        }

        // 2. Validate only if we have a username and user is not already authenticated
        if (username != null
                && SecurityContextHolder.getContext().getAuthentication() == null) {

            UserDetails userDetails = context.getBean(MyUserDetailsService.class)
                    .loadUserByUsername(username);

            if (jwtService.validateToken(token, userDetails)) {

                // 3. Create the Authentication object
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                                userDetails, null, userDetails.getAuthorities());

                // 4. Attach request details
                authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request));

                // 5. Put it in the security context
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        // 6. Continue with the next filter
        filterChain.doFilter(request, response);
    }
}
```

### 11.3 Step-by-Step Explanation

| Step | Code | Why |
|---|---|---|
| 1 | `request.getHeader("Authorization")` | Read the header that carries the token |
| 1 | `startsWith("Bearer ")` | Check the client really sent a bearer token |
| 1 | `substring(7)` | Remove `"Bearer "` and keep only the token |
| 1 | `jwtService.extractUserName(token)` | Read the username from the token (code in next section) |
| 2 | `getAuthentication() == null` | If user is already authenticated, no need to check again |
| 2 | `loadUserByUsername(username)` | Get user details from the database |
| 2 | `jwtService.validateToken(token, userDetails)` | Check the token is correct and not expired |
| 3 | `new UsernamePasswordAuthenticationToken(userDetails, null, authorities)` | Create the object Spring Security understands. Credentials are `null` because the token already proved the user |
| 4 | `setDetails(...buildDetails(request))` | Tell the auth object about the current request (IP, session etc.) |
| 5 | `SecurityContextHolder.getContext().setAuthentication(authToken)` | Tell Spring Security: "This user is authenticated" |
| 6 | `filterChain.doFilter(request, response)` | Pass the request to the next filter. **Without this, the request stops here.** |

### 11.4 Why `ApplicationContext`?

If we `@Autowired` `MyUserDetailsService` directly in the filter, it can create a **circular dependency** (the security config needs the filter, and the service is also linked to security). To avoid this, we ask the Spring container for the bean **at runtime**:

```java
context.getBean(MyUserDetailsService.class)
```

> ⚠️ **Anti-pattern:** Forgetting `filterChain.doFilter(...)`. The request will never reach the controller.

---

## 12. Validating the Token

We now write the missing methods in `JwtService`: `extractUserName`, `validateToken`, and helper methods.

### 12.1 Code (add to `JwtService`)

```java
import io.jsonwebtoken.Claims;
import org.springframework.security.core.userdetails.UserDetails;
import java.util.function.Function;

public String extractUserName(String token) {
    return extractClaim(token, Claims::getSubject);
}

private <T> T extractClaim(String token, Function<Claims, T> claimResolver) {
    final Claims claims = extractAllClaims(token);
    return claimResolver.apply(claims);
}

private Claims extractAllClaims(String token) {
    return Jwts.parserBuilder()
            .setSigningKey(getKey())     // same key used to sign
            .build()
            .parseClaimsJws(token)       // checks the signature
            .getBody();                  // the payload (claims)
}

public boolean validateToken(String token, UserDetails userDetails) {
    final String userName = extractUserName(token);
    return userName.equals(userDetails.getUsername()) && !isTokenExpired(token);
}

private boolean isTokenExpired(String token) {
    return extractExpiration(token).before(new Date());
}

private Date extractExpiration(String token) {
    return extractClaim(token, Claims::getExpiration);
}
```

### 12.2 Explanation

| Method | What it does |
|---|---|
| `extractAllClaims` | Opens the token using the secret key and returns the **whole payload**. If the signature is wrong, it throws an exception |
| `extractClaim` | A **generic helper**. We pass a function to pick **one** claim from all claims |
| `extractUserName` | Picks the **subject** (`Claims::getSubject`) |
| `extractExpiration` | Picks the **expiry date** (`Claims::getExpiration`) |
| `isTokenExpired` | `true` if expiry date is **before** the current time |
| `validateToken` | Token is valid when **username matches the database user** AND **token is not expired** |

**Why use a function (`Function<Claims, T>`)?**
One method (`extractClaim`) can read any claim — subject, expiry, or custom claims — so we do not repeat code.

### 12.3 Final Test

1. Restart the application (old tokens will not work).
2. **POST** `/login` with a valid user → copy the token.
3. **GET** `/hello` → Authorization tab → type **Bearer Token** → paste the token → Send.
4. You get **`Hello World`**.
5. Wait more than **3 minutes** → the same token now fails (it is expired).

You can also see in the console that the server hits the **database** to check the user.

---

## 13. Complete JWT Flow (Summary)

```mermaid
sequenceDiagram
    participant C as Client
    participant F as JwtFilter
    participant U as UserController
    participant J as JwtService
    participant H as HelloController

    Note over C,U: STEP 1 - LOGIN
    C->>U: POST /login (username, password)
    U->>U: AuthenticationManager checks DB
    U->>J: generateToken(username)
    J-->>U: JWT
    U-->>C: JWT

    Note over C,H: STEP 2 - ACCESS PROTECTED URL
    C->>F: GET /hello + Authorization: Bearer JWT
    F->>J: extractUserName + validateToken
    J-->>F: valid
    F->>F: set Authentication in SecurityContext
    F->>H: continue filter chain
    H-->>C: Hello World
```

### Step-by-step in simple words

**Login**
1. Client sends username and password to `/login`.
2. `AuthenticationManager` checks them with the database.
3. If correct, `JwtService` creates a token with **subject, issued time, expiry**, and **signs** it with `HS256`.
4. Token is returned to the client.

**Every next request**
1. Client sends `Authorization: Bearer <token>`.
2. `JwtFilter` (placed before `UsernamePasswordAuthenticationFilter`) reads the header.
3. It skips `"Bearer "` (7 characters) and gets the token.
4. It extracts the username from the token.
5. If username exists and no authentication is set yet, it loads the user from the database.
6. `validateToken` checks (a) username matches, (b) token is not expired.
7. If valid, it creates a `UsernamePasswordAuthenticationToken` and puts it in the `SecurityContext`.
8. It calls `filterChain.doFilter(...)` to continue.

### Files involved

| File | Job |
|---|---|
| `SecurityConfig` | Open `register`/`login`, set stateless, add `JwtFilter`, create `AuthenticationManager` bean |
| `UserController` | `register` and `login` APIs |
| `JwtService` | Create token, extract claims, validate token |
| `JwtFilter` | Check the token on every request |

> ✅ The setup is a one-time work. After that, you only use it.

---

## 14. OAuth2 Login

### 14.1 What is OAuth?

**OAuth** = **Open Authorization**. The current version is **OAuth2**.

You have seen buttons like **"Login with Google"**, **"Login with GitHub"**, **"Login with Facebook"**. This is OAuth2.

**Why it is useful:**
- No need to create a new username and password for every site.
- The application owner does **not need to manage a user database**.
- You do **not** give your Google password to the third-party app.

### 14.2 Who is Who?

| Role | Example |
|---|---|
| **Resource Owner** | You (the user) |
| **Client (Third-party application)** | The web app where you want to log in |
| **Authorization Server / Provider** | Google, GitHub |

**Flow in simple words:**
1. You click "Login with Google" on the application.
2. The application sends you to **Google**.
3. You log in on Google (the app never sees your password).
4. Google tells the application: "Yes, this is the real user" and shares **only the allowed details** (for example, name, email).
5. The application lets you in.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Our Application
    participant G as Google / GitHub
    U->>A: Open /hello
    A-->>U: Redirect to login page
    U->>G: Click Google, log in there
    G-->>A: Send authorization (callback URL)
    A-->>U: User is logged in, show page
```

You can control **what data** you allow the application to access (like email or contacts). Google does not give everything.

### 14.3 Create a Simple Project

From **Spring Initializr**:

- Project: **Maven**
- Java: 21
- Dependencies: **Spring Web** and **OAuth2 Client**

Key dependencies in `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

A simple controller:

```java
@RestController
public class HelloController {

    @GetMapping("hello")
    public String greet() {
        return "Welcome to Telusko";
    }
}
```

`application.properties`:

```properties
server.port=8000
```

Test with the OAuth2 dependency **commented out** first: `/hello` shows `Welcome to Telusko`.

When you **enable the OAuth2 client dependency**, Spring Security is added automatically and `/hello` becomes secured. You get the default login form (username/password) — but we want Google and GitHub buttons instead.

### 14.4 Security Configuration for OAuth2

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
                .oauth2Login(Customizer.withDefaults())
                .build();
    }
}
```

| Code | Meaning |
|---|---|
| `anyRequest().authenticated()` | Every request needs login |
| `oauth2Login(Customizer.withDefaults())` | Use OAuth2 login with default settings (no form login) |

If you run now, the app fails to start because the **client id and secret** properties are missing. We add them in the next sections.

---

## 15. Google Login

### 15.1 Get Credentials from Google Cloud Console

1. Open **Google Cloud Console** and go to **APIs & Services → Credentials**.
2. If you are new, first complete the **OAuth consent screen** (app name and basic details; the rest can stay default).
3. Click **Create Credentials → OAuth client ID**.
4. Application type: **Web application**.
5. Name: anything (for example, `sample app`).
6. **Authorized redirect URI** (where Google sends the user after login):

```
http://localhost:8000/login/oauth2/code/google
```

   (Use your own port. If your app is deployed, use your public URL.)
7. Click **Create**. Google gives you:
   - **Client ID**
   - **Client Secret**

### 15.2 Add to `application.properties`

```properties
spring.security.oauth2.client.registration.google.client-id=YOUR_GOOGLE_CLIENT_ID
spring.security.oauth2.client.registration.google.client-secret=YOUR_GOOGLE_CLIENT_SECRET
```

- `google` in the property name is the **registration id**. Spring already knows Google's URLs, so we only give id and secret.

> ⚠️ **Anti-pattern:** Pushing the client secret to GitHub or showing it publicly. Keep it in environment variables or a secret manager, and regenerate it if it is leaked.

### 15.3 Test

1. Restart the application.
2. Open `http://localhost:8000/hello`.
3. You are redirected to a login page with **Google**.
4. Select your Google account.
5. You see `Welcome to Telusko`.

The login stays valid for other URLs too, until the session ends.

---

## 16. GitHub Login

### 16.1 Add Properties

Copy the same two properties and change `google` to `github`:

```properties
spring.security.oauth2.client.registration.github.client-id=YOUR_GITHUB_CLIENT_ID
spring.security.oauth2.client.registration.github.client-secret=YOUR_GITHUB_CLIENT_SECRET
```

> ⚠️ If you keep the **Google values** under `github`, the login fails with a **404 error**. Each provider needs **its own** id and secret.

### 16.2 Create an OAuth App on GitHub

1. Login to GitHub → **Settings → Developer settings → OAuth Apps**.
2. Click **New OAuth App** (Register a new application).
3. Fill in:

| Field | Value |
|---|---|
| Application name | `sample app` |
| Homepage URL | `http://localhost:8000` |
| Authorization callback URL | `http://localhost:8000/login/oauth2/code/github` |

4. Click **Register application**. You get the **Client ID**.
5. Click **Generate a new client secret** (GitHub may ask for two-factor authentication). Copy the **secret**.
6. Put both values in `application.properties`.

### 16.3 Test

1. Restart the application and open `/hello`.
2. Now the login page shows **two options**: **Google** and **GitHub**.
3. Click **GitHub** → authorize the app → you see the welcome message.

Using the same pattern, you can add other social logins as well.

---

## 17. Quick Reference

### 17.1 Cryptography

| Term | Meaning |
|---|---|
| Encryption | Plain text → cipher text |
| Decryption | Cipher text → plain text |
| Symmetric | Same key for both (AES, DES) |
| Asymmetric | Public + private key (RSA, ECC) |
| Encrypt with public key | Only the private key owner can read → **secrecy** |
| Encrypt with private key | Anyone with public key can read → **identity (signature)** |

### 17.2 JWT

| Item | Detail |
|---|---|
| Full form | JSON Web Token (RFC 7519) |
| Parts | Header . Payload . Signature |
| Default state | Signed, **not encrypted** |
| Common claims | `sub`, `iat`, `exp` |
| Header to send | `Authorization: Bearer <token>` |
| Session policy | `STATELESS` |

### 17.3 Important Classes and Methods

| Class / Method | Purpose |
|---|---|
| `AuthenticationManager.authenticate()` | Check username and password |
| `UsernamePasswordAuthenticationToken` | Holds login details / authenticated user |
| `Jwts.builder()` | Create a token |
| `Jwts.parserBuilder()` | Read and verify a token |
| `Keys.hmacShaKeyFor()` | Create an HMAC key |
| `OncePerRequestFilter` | Base class for a custom filter (runs once per request) |
| `addFilterBefore()` | Place our filter before another filter |
| `SecurityContextHolder` | Stores the current authenticated user |
| `oauth2Login()` | Enable social login |

### 17.4 Common Mistakes

| Mistake | Correct way |
|---|---|
| Using **GET** for `register` / `login` | Use **POST** |
| Putting passwords or personal data in JWT payload | Keep payload small and non-secret |
| Hard-coding the secret key | Generate it or load it from a secure place |
| Forgetting `filterChain.doFilter()` | Always call it at the end |
| Forgetting `requestMatchers("register","login").permitAll()` | Open these URLs, or nobody can log in |
| Not using `STATELESS` | Set stateless session policy for JWT |
| Using the old token after restart | Generate a new token |
| Using Google credentials for GitHub | Use separate credentials per provider |

---

## 18. Practice Questions

**Q1. What is a Man-in-the-Middle attack?**
An attacker sits between two parties and can read (passive) or change (active) the data being sent.

**Q2. Why is symmetric key sharing a problem?**
The key must be shared before communication, and it cannot be safely sent over the internet. Also, many users need many keys.

**Q3. In asymmetric cryptography, how do you get secrecy and how do you get identity?**
Secrecy: encrypt with the receiver's **public** key. Identity: encrypt (sign) with the sender's **private** key.

**Q4. Name the 3 parts of a JWT.**
Header, Payload, Signature.

**Q5. Is a JWT encrypted by default?**
No. It is only signed. Anyone can read the payload, so never store secrets in it.

**Q6. Why is JWT better than session IDs when we have many servers?**
The token carries all needed data and is signed, so **any** server can verify it. No shared session storage is needed.

**Q7. Why do we create an `AuthenticationManager` bean?**
To manually check the username and password in our own `login` API.

**Q8. Which class do we extend to create a filter that runs once per request?**
`OncePerRequestFilter`.

**Q9. Why do we use `substring(7)`?**
`"Bearer "` is 7 characters long. We remove it to get the real token.

**Q10. Why is the `Authentication` object set in `SecurityContextHolder`?**
Spring Security only trusts the `Authentication` object in the context. Without it, the request is treated as not logged in.

**Q11. What does `validateToken` check?**
(1) The username in the token matches the database user. (2) The token is not expired.

**Q12. What is the benefit of OAuth2 login?**
Users log in with an existing account (Google, GitHub). Our application does not store or manage passwords, and never sees the user's provider password.

**Q13. What is the redirect URI for Google login on port 8000?**
`http://localhost:8000/login/oauth2/code/google`