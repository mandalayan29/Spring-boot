# Spring Security with JWT: A Complete Beginner Guide

This guide is about how to secure a REST API using **Spring Boot 3**, **Spring Security 6** and **JWT (JSON Web Token)**. It uses simple English. Every concept has an explanation and a code example.

---

## Table of Contents

1. [What You Will Build](#1-what-you-will-build)
2. [Basic Security Words](#2-basic-security-words)
3. [How Spring Security Works Inside](#3-how-spring-security-works-inside)
4. [What is JWT?](#4-what-is-jwt)
5. [Project Setup](#5-project-setup)
6. [Step 1: User Entity and Role](#6-step-1-user-entity-and-role)
7. [Step 2: User Repository](#7-step-2-user-repository)
8. [Step 3: UserDetailsService](#8-step-3-userdetailsservice)
9. [Step 4: JWT Service](#9-step-4-jwt-service)
10. [Step 5: JWT Authentication Filter](#10-step-5-jwt-authentication-filter)
11. [Step 6: Security Configuration](#11-step-6-security-configuration)
12. [Step 7: DTOs, Auth Service and Controller](#12-step-7-dtos-auth-service-and-controller)
13. [Step 8: Protected Endpoints](#13-step-8-protected-endpoints)
14. [Method Level Security](#14-method-level-security)
15. [Custom Error Handling (401 and 403)](#15-custom-error-handling-401-and-403)
16. [Refresh Tokens](#16-refresh-tokens)
17. [CORS and CSRF](#17-cors-and-csrf)
18. [Testing the API](#18-testing-the-api)
19. [Annotations Cheat Sheet](#19-annotations-cheat-sheet)
20. [Best Practices](#20-best-practices)
21. [Common Mistakes](#21-common-mistakes)
22. [Quick Summary](#22-quick-summary)

---

## 1. What You Will Build

A REST API with these features:

| Feature | Endpoint | Who can use it |
|---|---|---|
| Register a new user | `POST /api/auth/register` | Everyone |
| Login and get a token | `POST /api/auth/login` | Everyone |
| Refresh the token | `POST /api/auth/refresh` | Everyone with a refresh token |
| See own profile | `GET /api/user/me` | Logged in users |
| Admin dashboard | `GET /api/admin/dashboard` | Only `ADMIN` role |

**Simple flow:**

```
1. User sends username + password  -->  /api/auth/login
2. Server checks them, creates a JWT  -->  sends JWT back
3. User sends JWT in every next request (Authorization header)
4. Server checks the JWT  -->  allows or denies the request
```

---

## 2. Basic Security Words

Learn these words first. They are used everywhere in Spring Security.

| Word | Simple meaning |
|---|---|
| **Authentication** | "Who are you?" Proving your identity (for example with username and password). |
| **Authorization** | "What can you do?" Checking if you have permission to do something. |
| **Principal** | The logged in user. |
| **Credentials** | The proof of identity, like a password or a token. |
| **Authority** | One permission, like `READ_DATA` or `DELETE_USER`. |
| **Role** | A group of permissions, like `ADMIN` or `USER`. In Spring, a role is an authority that starts with `ROLE_`. |
| **Stateless** | The server does not remember you between requests. Every request must carry the proof (the JWT). |
| **Stateful** | The server remembers you using a session. |

**Authentication vs Authorization:**

```
Authentication  -->  "I am Ravi."        (login)
Authorization   -->  "Can Ravi delete?"   (permission check)
```

Authentication always happens first. Authorization happens after.

---

## 3. How Spring Security Works Inside

Spring Security is a chain of **filters**. Each request passes through these filters before it reaches your controller.

```
Client Request
     |
     v
+-----------------------------+
|   Security Filter Chain     |
|  +-----------------------+  |
|  | Filter 1 (CORS, etc.) |  |
|  | Filter 2 (JWT filter) |  |   <-- our custom filter
|  | Filter 3 ...          |  |
|  | AuthorizationFilter   |  |   <-- checks permissions
|  +-----------------------+  |
+-----------------------------+
     |
     v
  Controller
```

### Main Parts

**1. `SecurityFilterChain`**
A list of filters and rules for your app. You define it as a `@Bean`. It says which URLs are public, which are protected, and which filters to use.

**2. `SecurityContextHolder` and `SecurityContext`**
This is the place where Spring stores *who is logged in* for the current request.

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();
```

**3. `Authentication` (interface)**
Holds the user information: the principal, the credentials and the authorities. A common class is `UsernamePasswordAuthenticationToken`.

**4. `AuthenticationManager`**
The main "door" for login checks. You call `authenticate(...)` and it checks the username and password. It usually uses `ProviderManager`, which asks one or more `AuthenticationProvider`s.

**5. `AuthenticationProvider`**
Does the real check. The most common one is `DaoAuthenticationProvider`. It loads the user from the database and compares passwords.

**6. `UserDetails`**
An interface that describes a user for Spring Security. It has methods like `getUsername()`, `getPassword()` and `getAuthorities()`.

**7. `UserDetailsService`**
An interface with one method: `loadUserByUsername(String username)`. It finds the user in your database.

**8. `PasswordEncoder`**
Hashes passwords. Never save a plain password. `BCryptPasswordEncoder` is the usual choice.

**9. `GrantedAuthority`**
One permission or role. `SimpleGrantedAuthority("ROLE_ADMIN")` is a common class.

**10. `OncePerRequestFilter`**
A base class for custom filters. It makes sure your filter runs only one time per request. Our JWT filter extends it.

### Login Flow Inside Spring

```
AuthController
     |  authenticationManager.authenticate(token)
     v
AuthenticationManager (ProviderManager)
     |
     v
DaoAuthenticationProvider
     |-- UserDetailsService.loadUserByUsername()  --> database
     |-- PasswordEncoder.matches(raw, hashed)
     v
Authenticated! (or throws exception)
```

---

## 4. What is JWT?

**JWT** means **JSON Web Token**. It is a small text string that proves who you are. The server creates it after login. The client sends it back with every request.

A JWT has **3 parts** separated by dots:

```
xxxxx.yyyyy.zzzzz
Header.Payload.Signature
```

Real example:

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJyYXZpIiwiaWF0IjoxNzAwMDAwMDAwfQ.AbCdEf...
```

### Part 1: Header

Says which algorithm is used.

```json
{ "alg": "HS256" }
```

### Part 2: Payload (Claims)

Holds the data. Each piece of data is called a **claim**.

```json
{
  "sub": "ravi@example.com",
  "role": "ROLE_USER",
  "iat": 1700000000,
  "exp": 1700003600
}
```

Common standard claims:

| Claim | Name | Meaning |
|---|---|---|
| `sub` | Subject | Who the token is about (username) |
| `iat` | Issued At | When the token was created |
| `exp` | Expiration | When the token stops working |
| `iss` | Issuer | Who created the token |
| `aud` | Audience | Who the token is for |

### Part 3: Signature

The server creates it like this:

```
HMACSHA256( base64(header) + "." + base64(payload), SECRET_KEY )
```

If anyone changes the header or payload, the signature will not match. So the server knows the token was changed.

### Important Facts

- The payload is only **encoded** (Base64), **not encrypted**. Anyone can read it. **Never put passwords or secrets in a JWT.**
- The signature only **protects against change**. It does not hide data.
- A JWT is **stateless**. The server does not need to store it.

### JWT vs Session

| | Session | JWT |
|---|---|---|
| Stored on | Server memory / database | Client (browser, app) |
| Server state | Stateful | Stateless |
| Scaling many servers | Harder (share sessions) | Easy |
| Logout | Easy (delete session) | Harder (token lives until it expires) |
| Good for | Normal websites | REST APIs, mobile apps |

---

## 5. Project Setup

Create a project at [start.spring.io](https://start.spring.io) with:

- Java 17 or higher
- Spring Boot 3.x

Add these dependencies: **Spring Web, Spring Security, Spring Data JPA, Validation, Lombok, H2 Database** (H2 is a small test database).

### `pom.xml`

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- JWT library (JJWT) -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.12.6</version>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>0.12.6</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>0.12.6</version>
        <scope>runtime</scope>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.security</groupId>
        <artifactId>spring-security-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

> **Note:** Once you add `spring-boot-starter-security`, **all endpoints become protected** by default. Spring even creates a default login page and a random password. We will replace this with our own setup.

### `application.properties`

```properties
spring.datasource.url=jdbc:h2:mem:securitydb
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# JWT settings
# Secret must be Base64 text and at least 256 bits (32 bytes) for HS256.
application.security.jwt.secret-key=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
application.security.jwt.expiration=3600000
application.security.jwt.refresh-expiration=604800000
```

- `expiration = 3600000` ms = **1 hour** (access token)
- `refresh-expiration = 604800000` ms = **7 days** (refresh token)

> **Warning:** The secret above is only an example. In real projects, keep the secret in an **environment variable** or a secret manager. Never commit it to Git.

You can make a good secret with this command:

```bash
openssl rand -base64 32
```

### Project Structure

```
src/main/java/com/example/security
 |-- config
 |    |-- SecurityConfig.java
 |    |-- ApplicationConfig.java
 |    |-- JwtAuthenticationFilter.java
 |    |-- JwtAuthenticationEntryPoint.java
 |    |-- CustomAccessDeniedHandler.java
 |-- controller
 |    |-- AuthController.java
 |    |-- UserController.java
 |    |-- AdminController.java
 |-- dto
 |    |-- RegisterRequest.java
 |    |-- LoginRequest.java
 |    |-- AuthResponse.java
 |    |-- RefreshRequest.java
 |-- entity
 |    |-- User.java
 |    |-- Role.java
 |-- repository
 |    |-- UserRepository.java
 |-- service
      |-- JwtService.java
      |-- AuthService.java
```

---

## 6. Step 1: User Entity and Role

### `Role.java`

```java
package com.example.security.entity;

public enum Role {
    USER,
    ADMIN
}
```

### `User.java`

We make our `User` class **implement `UserDetails`**. This lets Spring Security use it directly.

```java
package com.example.security.entity;

import jakarta.persistence.*;
import lombok.*;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.List;

@Entity
@Table(name = "app_users")          // "user" is a reserved word in some databases
@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class User implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String fullName;

    @Column(unique = true, nullable = false)
    private String email;           // we use email as the username

    @Column(nullable = false)
    private String password;        // this will be a BCrypt hash

    @Enumerated(EnumType.STRING)
    private Role role;

    // ---------- UserDetails methods ----------

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        // Spring roles must start with "ROLE_"
        return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
    }

    @Override
    public String getUsername() {
        return email;
    }

    @Override
    public boolean isAccountNonExpired() { return true; }

    @Override
    public boolean isAccountNonLocked() { return true; }

    @Override
    public boolean isCredentialsNonExpired() { return true; }

    @Override
    public boolean isEnabled() { return true; }
}
```

### Explanation

| Annotation | What it does |
|---|---|
| `@Entity` | This class is a database table. |
| `@Table(name = ...)` | Sets the table name. |
| `@Id` | Marks the primary key. |
| `@GeneratedValue` | The database creates the id value. |
| `@Column` | Sets column rules (unique, not null, etc.). |
| `@Enumerated(EnumType.STRING)` | Saves the enum as text ("ADMIN") not a number. This is safer. |
| `@Getter`, `@Setter`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor` | Lombok. Creates code for you so you do not write it by hand. |

**About `UserDetails` methods:**

- `getAuthorities()` returns the user's roles/permissions.
- `getUsername()` returns the login name (we use email).
- `getPassword()` is created by Lombok `@Getter` from the `password` field.
- The four `is...` methods let you lock, expire or disable accounts. We return `true` to keep it simple.

> **Role vs Authority:**
> `hasRole("ADMIN")` checks for the authority `ROLE_ADMIN` (Spring adds `ROLE_` for you).
> `hasAuthority("ROLE_ADMIN")` checks the exact text.

---

## 7. Step 2: User Repository

```java
package com.example.security.repository;

import com.example.security.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    boolean existsByEmail(String email);
}
```

Spring Data JPA creates the SQL for these methods from their names.

---

## 8. Step 3: UserDetailsService

Spring Security needs to know **how to find a user**. We tell it with a `UserDetailsService` bean.

### `ApplicationConfig.java`

```java
package com.example.security.config;

import com.example.security.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
@RequiredArgsConstructor
public class ApplicationConfig {

    private final UserRepository userRepository;

    @Bean
    public UserDetailsService userDetailsService() {
        return username -> userRepository.findByEmail(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }
}
```

### Explanation

- `@Configuration` tells Spring this class creates beans.
- `@Bean` tells Spring to create an object and manage it.
- `@RequiredArgsConstructor` (Lombok) creates a constructor for `final` fields. Spring uses it for **dependency injection**.
- `UserDetailsService` is a functional interface. So we can write it as a lambda.
- `BCryptPasswordEncoder` hashes passwords. Each hash is different (it uses a random salt), but `matches()` can still compare them.
- `AuthenticationManager` is taken from `AuthenticationConfiguration`.

**How does Spring connect all this?** When Spring Boot finds one `UserDetailsService` bean and one `PasswordEncoder` bean, it builds a `DaoAuthenticationProvider` for you. You do not need to create it by hand.

---

## 9. Step 4: JWT Service

This class **creates** tokens and **checks** tokens.

### `JwtService.java`

```java
package com.example.security.service;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

@Service
public class JwtService {

    @Value("${application.security.jwt.secret-key}")
    private String secretKey;

    @Value("${application.security.jwt.expiration}")
    private long jwtExpiration;

    @Value("${application.security.jwt.refresh-expiration}")
    private long refreshExpiration;

    // ---------- CREATE TOKENS ----------

    public String generateToken(UserDetails userDetails) {
        return generateToken(new HashMap<>(), userDetails);
    }

    public String generateToken(Map<String, Object> extraClaims, UserDetails userDetails) {
        return buildToken(extraClaims, userDetails, jwtExpiration);
    }

    public String generateRefreshToken(UserDetails userDetails) {
        return buildToken(new HashMap<>(), userDetails, refreshExpiration);
    }

    private String buildToken(Map<String, Object> extraClaims,
                              UserDetails userDetails,
                              long expiration) {
        long now = System.currentTimeMillis();
        return Jwts.builder()
                .claims(extraClaims)                         // custom data
                .subject(userDetails.getUsername())          // "sub"
                .issuedAt(new Date(now))                     // "iat"
                .expiration(new Date(now + expiration))      // "exp"
                .signWith(getSigningKey())                   // sign with secret
                .compact();                                  // build the string
    }

    // ---------- READ TOKENS ----------

    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    public Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }

    private Claims extractAllClaims(String token) {
        return Jwts.parser()
                .verifyWith(getSigningKey())     // check the signature
                .build()
                .parseSignedClaims(token)        // throws an exception if bad or expired
                .getPayload();
    }

    // ---------- VALIDATE ----------

    public boolean isTokenValid(String token, UserDetails userDetails) {
        String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }

    private boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }

    // ---------- KEY ----------

    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secretKey);
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

### Explanation

| Part | Meaning |
|---|---|
| `@Service` | This class holds business logic. Spring creates it as a bean. |
| `@Value("${...}")` | Reads a value from `application.properties`. |
| `Jwts.builder()` | Starts building a token. |
| `.subject(...)` | Sets the `sub` claim. We use the email. |
| `.issuedAt(...)`, `.expiration(...)` | Set the time claims. |
| `.signWith(key)` | Signs the token. The algorithm is chosen from the key size (HS256 for a 256-bit key). |
| `.compact()` | Makes the final `xxxxx.yyyyy.zzzzz` string. |
| `Jwts.parser().verifyWith(key).build().parseSignedClaims(token)` | Checks the signature and expiration. If the token is bad, it **throws a `JwtException`**. |
| `Claims::getSubject` | A method reference. It reads the `sub` claim from the claims. |

**Adding extra claims** (for example the role):

```java
Map<String, Object> claims = new HashMap<>();
claims.put("role", user.getRole().name());
String token = jwtService.generateToken(claims, user);
```

> Keep claims small. Do not put sensitive data in them.

---

## 10. Step 5: JWT Authentication Filter

This is the **most important class**. It runs on every request. It reads the token from the header, checks it, and tells Spring who the user is.

### What the Client Sends

```
GET /api/user/me
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9....
```

### `JwtAuthenticationFilter.java`

```java
package com.example.security.config;

import com.example.security.service.JwtService;
import io.jsonwebtoken.JwtException;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(@NonNull HttpServletRequest request,
                                    @NonNull HttpServletResponse response,
                                    @NonNull FilterChain filterChain)
            throws ServletException, IOException {

        // 1. Read the header
        final String authHeader = request.getHeader("Authorization");

        // 2. No header or wrong format? Skip this filter.
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        // 3. Cut "Bearer " (7 characters) to get the token
        final String jwt = authHeader.substring(7);

        final String username;
        try {
            username = jwtService.extractUsername(jwt);
        } catch (JwtException | IllegalArgumentException e) {
            // Bad, expired or changed token: continue without authentication.
            // Later, Spring will return 401 for protected URLs.
            filterChain.doFilter(request, response);
            return;
        }

        // 4. If we have a username and nobody is logged in yet for this request
        if (username != null
                && SecurityContextHolder.getContext().getAuthentication() == null) {

            UserDetails userDetails = userDetailsService.loadUserByUsername(username);

            // 5. Check the token
            if (jwtService.isTokenValid(jwt, userDetails)) {

                // 6. Create an Authentication object
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                                userDetails,                    // principal
                                null,                           // credentials (not needed now)
                                userDetails.getAuthorities());  // roles

                authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request));

                // 7. Tell Spring: "this user is logged in"
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        // 8. Always continue the chain
        filterChain.doFilter(request, response);
    }
}
```

### Step by Step

1. Read the `Authorization` header.
2. If there is no `Bearer` token, do nothing and pass the request on.
3. Cut out the token text.
4. Read the username (the `sub` claim) from the token. This also checks the signature.
5. Load the user from the database.
6. Check the token is valid for this user and not expired.
7. Put an `Authentication` object into the `SecurityContext`. From now on Spring knows who the user is.
8. Pass the request to the next filter.

**Why `UsernamePasswordAuthenticationToken` with 3 arguments?**
The 3-argument constructor marks the token as **already authenticated**. The 2-argument constructor marks it as **not yet authenticated**.

**Why `@NonNull`?** It only gives hints to the compiler. It is optional.

---

## 11. Step 6: Security Configuration

Here we set the rules: which URLs are public, which need login, and which filters to use.

### `SecurityConfig.java`

```java
package com.example.security.config;

import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;
    private final JwtAuthenticationEntryPoint authenticationEntryPoint;
    private final CustomAccessDeniedHandler accessDeniedHandler;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        http
            // 1. Turn off CSRF (we do not use cookies or sessions)
            .csrf(AbstractHttpConfigurer::disable)

            // 2. URL rules
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/h2-console/**").permitAll()      // only for local testing
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )

            // 3. No sessions: every request must have a JWT
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )

            // 4. Custom 401 and 403 answers
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(authenticationEntryPoint)
                .accessDeniedHandler(accessDeniedHandler)
            )

            // 5. Add our JWT filter before the default login filter
            .addFilterBefore(jwtAuthenticationFilter,
                             UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

### Explanation of Each Part

**Annotations:**

| Annotation | Meaning |
|---|---|
| `@Configuration` | This class has bean definitions. |
| `@EnableWebSecurity` | Turns on Spring Security web support. |
| `@EnableMethodSecurity` | Turns on `@PreAuthorize`, `@PostAuthorize`, `@Secured` and `@RolesAllowed` on methods. |

**`csrf(AbstractHttpConfigurer::disable)`**
CSRF attacks need browser cookies. A pure JWT API with the token in the `Authorization` header does not use cookies, so CSRF protection is not needed. (See [section 17](#17-cors-and-csrf).)

**`authorizeHttpRequests(...)`** The rules are checked **from top to bottom**. The first matching rule wins. So put **specific** rules first and `anyRequest()` last.

| Rule | Meaning |
|---|---|
| `permitAll()` | Everyone can enter. No login needed. |
| `authenticated()` | Any logged in user can enter. |
| `hasRole("ADMIN")` | Only users with `ROLE_ADMIN`. |
| `hasAnyRole("ADMIN","USER")` | Any one of these roles. |
| `hasAuthority("READ")` | Needs this exact authority. |
| `denyAll()` | Nobody can enter. |

**`SessionCreationPolicy.STATELESS`**
Spring will not create or use `HttpSession`. This fits a JWT API.

**`addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)`**
Puts our filter in the chain **before** the standard login filter. So the JWT is read early.

**`exceptionHandling`**
Sets what happens when the user is not logged in (401) or has no permission (403).

---

## 12. Step 7: DTOs, Auth Service and Controller

DTO means **Data Transfer Object**. It is a simple class for request and response data.

### DTOs (using Java records)

```java
package com.example.security.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record RegisterRequest(
        @NotBlank String fullName,
        @Email @NotBlank String email,
        @NotBlank @Size(min = 8, message = "Password must have at least 8 characters") String password
) {}
```

```java
package com.example.security.dto;

import jakarta.validation.constraints.NotBlank;

public record LoginRequest(
        @NotBlank String email,
        @NotBlank String password
) {}
```

```java
package com.example.security.dto;

public record AuthResponse(
        String accessToken,
        String refreshToken
) {}
```

```java
package com.example.security.dto;

import jakarta.validation.constraints.NotBlank;

public record RefreshRequest(@NotBlank String refreshToken) {}
```

### `AuthService.java`

```java
package com.example.security.service;

import com.example.security.dto.*;
import com.example.security.entity.Role;
import com.example.security.entity.User;
import com.example.security.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;

    public AuthResponse register(RegisterRequest request) {
        if (userRepository.existsByEmail(request.email())) {
            throw new IllegalArgumentException("Email is already used");
        }

        User user = User.builder()
                .fullName(request.fullName())
                .email(request.email())
                .password(passwordEncoder.encode(request.password()))   // HASH the password
                .role(Role.USER)
                .build();

        userRepository.save(user);

        return new AuthResponse(
                jwtService.generateToken(user),
                jwtService.generateRefreshToken(user)
        );
    }

    public AuthResponse login(LoginRequest request) {
        // This checks the email and password.
        // If wrong, it throws BadCredentialsException.
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.email(), request.password())
        );

        User user = userRepository.findByEmail(request.email()).orElseThrow();

        return new AuthResponse(
                jwtService.generateToken(user),
                jwtService.generateRefreshToken(user)
        );
    }
}
```

**Important points:**

- `passwordEncoder.encode(...)` creates the BCrypt hash. We save the hash, never the plain password.
- `authenticationManager.authenticate(...)` does the real login check. It calls your `UserDetailsService` and `PasswordEncoder` for you.
- New users always get `Role.USER`. Never let a user choose their own role during public registration.

### `AuthController.java`

```java
package com.example.security.controller;

import com.example.security.dto.*;
import com.example.security.service.AuthService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService authService;

    @PostMapping("/register")
    public ResponseEntity<AuthResponse> register(@Valid @RequestBody RegisterRequest request) {
        return ResponseEntity.ok(authService.register(request));
    }

    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@Valid @RequestBody LoginRequest request) {
        return ResponseEntity.ok(authService.login(request));
    }

    @PostMapping("/refresh")
    public ResponseEntity<AuthResponse> refresh(@Valid @RequestBody RefreshRequest request) {
        return ResponseEntity.ok(authService.refresh(request));
    }
}
```

(We will add `authService.refresh` in [section 16](#16-refresh-tokens).)

| Annotation | Meaning |
|---|---|
| `@RestController` | A controller that returns JSON (same as `@Controller` + `@ResponseBody`). |
| `@RequestMapping("/api/auth")` | The base URL for all methods in this class. |
| `@PostMapping`, `@GetMapping` | Map HTTP POST and GET methods. |
| `@RequestBody` | Read the JSON body and turn it into a Java object. |
| `@Valid` | Run validation rules (`@NotBlank`, `@Email`, ...) on the object. |

---

## 13. Step 8: Protected Endpoints

### `UserController.java`

```java
package com.example.security.controller;

import com.example.security.entity.User;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/user")
public class UserController {

    @GetMapping("/me")
    public Map<String, Object> me(@AuthenticationPrincipal User user) {
        return Map.of(
                "id", user.getId(),
                "name", user.getFullName(),
                "email", user.getEmail(),
                "role", user.getRole()
        );
    }
}
```

**`@AuthenticationPrincipal`** gives you the logged in user directly. We stored the `User` object as the principal in our filter, so Spring can give it to us.

Other ways to get the current user:

```java
// 1. From SecurityContextHolder
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String email = auth.getName();

// 2. As a method parameter
public String test(Authentication authentication) { ... }
public String test(Principal principal) { ... }
```

### `AdminController.java`

```java
package com.example.security.controller;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/admin")
public class AdminController {

    @GetMapping("/dashboard")
    public String dashboard() {
        return "Welcome, admin!";
    }
}
```

This URL is already protected in `SecurityConfig` with `.requestMatchers("/api/admin/**").hasRole("ADMIN")`.

---

## 14. Method Level Security

Besides URL rules, you can protect **methods**. Turn it on with `@EnableMethodSecurity` (we did this in `SecurityConfig`).

### `@PreAuthorize`

Checks **before** the method runs. This is the one used most often.

```java
@RestController
@RequestMapping("/api/reports")
public class ReportController {

    @PreAuthorize("hasRole('ADMIN')")
    @GetMapping("/all")
    public String allReports() { return "All reports"; }

    @PreAuthorize("hasAnyRole('ADMIN','USER')")
    @GetMapping("/mine")
    public String myReports() { return "My reports"; }

    @PreAuthorize("hasAuthority('REPORT_DELETE')")
    @DeleteMapping("/{id}")
    public String delete(@PathVariable Long id) { return "Deleted " + id; }

    // Use the method parameter inside the rule
    @PreAuthorize("#email == authentication.name")
    @GetMapping("/by-email")
    public String byEmail(@RequestParam String email) { return "Reports of " + email; }

    // Many conditions
    @PreAuthorize("hasRole('ADMIN') or #email == authentication.name")
    @GetMapping("/special")
    public String special(@RequestParam String email) { return "OK"; }
}
```

The text inside is **SpEL** (Spring Expression Language).

Useful expressions:

| Expression | Meaning |
|---|---|
| `hasRole('ADMIN')` | Has `ROLE_ADMIN` |
| `hasAnyRole('A','B')` | Has any of these roles |
| `hasAuthority('X')` | Has the exact authority `X` |
| `isAuthenticated()` | Is logged in |
| `permitAll()` | Everyone |
| `authentication.name` | The username of the current user |
| `#param` | A method parameter |

### `@PostAuthorize`

Checks **after** the method runs. You can check the returned value with `returnObject`.

```java
@PostAuthorize("returnObject.email == authentication.name")
public User getUser(Long id) {
    return userRepository.findById(id).orElseThrow();
}
```

### `@Secured` and `@RolesAllowed`

Older and simpler. Only roles, no SpEL.

```java
@Secured("ROLE_ADMIN")                 // needs the ROLE_ prefix
public void a() { }

@RolesAllowed("ADMIN")                 // no ROLE_ prefix needed (Jakarta annotation)
public void b() { }
```

In Spring Security 6, `@EnableMethodSecurity` turns on `@PreAuthorize`/`@PostAuthorize` by default. For `@Secured` and `@RolesAllowed` you must write:

```java
@EnableMethodSecurity(securedEnabled = true, jsr250Enabled = true)
```

### `@PreFilter` and `@PostFilter`

Filter lists using a rule:

```java
@PostFilter("filterObject.owner == authentication.name")
public List<Document> getDocuments() { ... }
```

### Which One to Use?

| Choice | When |
|---|---|
| URL rules in `SecurityConfig` | Simple rules by URL path. |
| `@PreAuthorize` | Rules on specific methods, or complex rules. |
| `@Secured` / `@RolesAllowed` | Simple role checks only. |

> Method security works through Spring **proxies**. It does **not** work if you call a secured method from another method **inside the same class** (self-call).

---

## 15. Custom Error Handling (401 and 403)

By default, Spring may return an empty or HTML answer. For a REST API, we want JSON.

| Status | When | Handled by |
|---|---|---|
| **401 Unauthorized** | No token, a wrong token or an expired token. (It really means "not authenticated".) | `AuthenticationEntryPoint` |
| **403 Forbidden** | Logged in, but no permission. | `AccessDeniedHandler` |

### `JwtAuthenticationEntryPoint.java`

```java
package com.example.security.config;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {

    @Override
    public void commence(HttpServletRequest request,
                         HttpServletResponse response,
                         AuthenticationException authException) throws IOException {

        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);        // 401
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.getWriter().write(
            "{\"status\":401,\"error\":\"Unauthorized\",\"message\":\"Please login first\"}");
    }
}
```

### `CustomAccessDeniedHandler.java`

```java
package com.example.security.config;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.MediaType;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class CustomAccessDeniedHandler implements AccessDeniedHandler {

    @Override
    public void handle(HttpServletRequest request,
                       HttpServletResponse response,
                       AccessDeniedException accessDeniedException) throws IOException {

        response.setStatus(HttpServletResponse.SC_FORBIDDEN);           // 403
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.getWriter().write(
            "{\"status\":403,\"error\":\"Forbidden\",\"message\":\"You do not have permission\"}");
    }
}
```

We already connected both in `SecurityConfig` using `.exceptionHandling(...)`.

### Handling Login Errors with `@RestControllerAdvice`

Errors thrown inside controllers or services (like a wrong password) are **not** handled by the entry point. Use a global handler:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<Map<String, String>> badCredentials(BadCredentialsException ex) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body(Map.of("error", "Wrong email or password"));
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<Map<String, String>> badRequest(IllegalArgumentException ex) {
        return ResponseEntity.badRequest().body(Map.of("error", ex.getMessage()));
    }
}
```

> **Security tip:** For a wrong login, always say "Wrong email or password". Do not say which one was wrong. This stops attackers from finding valid emails.

---

## 16. Refresh Tokens

**Problem:** A JWT lives for some time. If it lives long, it is risky when stolen. If it lives short, users must log in again and again.

**Solution:** Use two tokens.

| Token | Life | Use |
|---|---|---|
| **Access token** | Short (for example 15 min to 1 hour) | Sent with every API request. |
| **Refresh token** | Long (for example 7 days) | Sent only to get a new access token. |

```
Access token expires (401)
        |
        v
Client sends refresh token to /api/auth/refresh
        |
        v
Server checks it --> sends a NEW access token
```

### Add `refresh` to `AuthService`

```java
public AuthResponse refresh(RefreshRequest request) {
    String refreshToken = request.refreshToken();

    String email;
    try {
        email = jwtService.extractUsername(refreshToken);   // also checks signature + expiry
    } catch (JwtException | IllegalArgumentException e) {
        throw new BadCredentialsException("Invalid refresh token");
    }

    User user = userRepository.findByEmail(email)
            .orElseThrow(() -> new BadCredentialsException("Invalid refresh token"));

    if (!jwtService.isTokenValid(refreshToken, user)) {
        throw new BadCredentialsException("Invalid refresh token");
    }

    return new AuthResponse(jwtService.generateToken(user), refreshToken);
}
```

(Add imports: `io.jsonwebtoken.JwtException` and `org.springframework.security.authentication.BadCredentialsException`.)

### Making It Stronger (Recommended for Real Projects)

The simple version above has a weakness: an **access token** could be used as a **refresh token**, because both look the same. Improve it by:

1. Adding a claim like `"type": "refresh"` to the refresh token and checking it in `refresh()`.
2. Saving refresh tokens in the database. Then you can **revoke** them (for logout).
3. **Rotating** refresh tokens: each time you use one, give a new one and delete the old one.

```java
// in buildToken for refresh tokens
Map<String, Object> claims = new HashMap<>();
claims.put("type", "refresh");
```

### Logout With JWT

A JWT cannot be "deleted" on the server, because the server stores nothing. Options:

1. **Client side:** Delete the token from the browser or app. Simple, but the token still works until it expires.
2. **Short access token life:** Use 15 minutes so a stolen token dies quickly.
3. **Blacklist:** Save the token id (`jti` claim) or the token in a database or Redis until it expires. Check it in the filter.
4. **Revoke refresh tokens:** Delete them in the database on logout.

---

## 17. CORS and CSRF

### CORS (Cross-Origin Resource Sharing)

If your frontend (for example `http://localhost:3000`) calls your API (`http://localhost:8080`), the browser blocks it unless the API allows it.

Add a CORS bean and enable it in the filter chain:

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("http://localhost:3000"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setMaxAge(3600L);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}
```

```java
http.cors(Customizer.withDefaults())   // add this line in securityFilterChain
```

Imports: `org.springframework.web.cors.*` and `org.springframework.security.config.Customizer`.

> Do not use `"*"` for allowed origins in production.

### CSRF (Cross-Site Request Forgery)

An attacker tricks the browser into sending a request **with the user's cookies**.

- If your API uses **cookies/sessions** for login: **keep CSRF on**.
- If your API uses the **`Authorization: Bearer` header** only: CSRF is not a risk, so it is normal to **disable** it.

> If you store the JWT in a cookie, CSRF becomes a risk again. Then keep CSRF protection on, and use `HttpOnly`, `Secure` and `SameSite` cookie settings.

### Where to Store the JWT on the Client?

| Place | Good | Bad |
|---|---|---|
| `localStorage` | Easy to use | JavaScript can read it, so **XSS** attacks can steal it. |
| `HttpOnly` cookie | JavaScript cannot read it | Needs CSRF protection. |
| Memory (variable) | Safer from storage theft | Lost on page refresh. |

---

## 18. Testing the API

Start the app, then use `curl` (or Postman).

### 1. Register

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Ravi Kumar","email":"ravi@example.com","password":"password123"}'
```

Answer:

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### 2. Login

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ravi@example.com","password":"password123"}'
```

### 3. Call a Protected Endpoint

```bash
curl http://localhost:8080/api/user/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 4. Without a Token (should give 401)

```bash
curl -i http://localhost:8080/api/user/me
```

### 5. Admin Endpoint With a Normal User (should give 403)

```bash
curl -i http://localhost:8080/api/admin/dashboard \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 6. Make an Admin

Register normally, then change the role in the database. With H2 console, run:

```sql
UPDATE app_users SET role = 'ADMIN' WHERE email = 'ravi@example.com';
```

Login again to get a new token, and the admin endpoint will work.

### Automated Tests

```java
@SpringBootTest
@AutoConfigureMockMvc
class SecurityTests {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void protectedUrl_withoutToken_returns401() throws Exception {
        mockMvc.perform(get("/api/user/me"))
                .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(roles = "USER")
    void adminUrl_withUserRole_returns403() throws Exception {
        mockMvc.perform(get("/api/admin/dashboard"))
                .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminUrl_withAdminRole_returns200() throws Exception {
        mockMvc.perform(get("/api/admin/dashboard"))
                .andExpect(status().isOk());
    }
}
```

`@WithMockUser` creates a fake logged in user for the test. It needs the `spring-security-test` dependency.

---

## 19. Annotations Cheat Sheet

### Spring Core and Web

| Annotation | Use |
|---|---|
| `@Configuration` | Class that defines beans. |
| `@Bean` | Method that creates a bean. |
| `@Component` | Generic Spring-managed class. |
| `@Service` | Business logic class. |
| `@Repository` | Data access class. |
| `@RestController` | Controller that returns JSON. |
| `@RequestMapping` / `@GetMapping` / `@PostMapping` | Map URLs to methods. |
| `@RequestBody` | Read the JSON body. |
| `@PathVariable` | Read a value from the URL path. |
| `@RequestParam` | Read a query parameter. |
| `@Valid` | Turn on validation. |
| `@Value("${key}")` | Read a property value. |
| `@RestControllerAdvice` | Global exception handler. |
| `@ExceptionHandler` | Handle one exception type. |

### Spring Security

| Annotation | Use |
|---|---|
| `@EnableWebSecurity` | Turn on web security. |
| `@EnableMethodSecurity` | Turn on method level security. |
| `@PreAuthorize("...")` | Check a rule **before** the method runs. |
| `@PostAuthorize("...")` | Check a rule **after** the method runs. |
| `@PreFilter` / `@PostFilter` | Filter input or output collections. |
| `@Secured("ROLE_X")` | Simple role check (needs `securedEnabled = true`). |
| `@RolesAllowed("X")` | Simple role check (needs `jsr250Enabled = true`). |
| `@AuthenticationPrincipal` | Inject the current user into a method parameter. |
| `@WithMockUser` | Fake user in tests. |

### JPA and Lombok

| Annotation | Use |
|---|---|
| `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Enumerated` | Map a class to a table. |
| `@Getter`, `@Setter`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@RequiredArgsConstructor` | Lombok code generators. |

### Key Interfaces and Classes

| Name | What it is |
|---|---|
| `SecurityFilterChain` | The set of filters and rules. |
| `HttpSecurity` | Builder for the filter chain. |
| `OncePerRequestFilter` | Base class for custom filters. |
| `UserDetails` | A user for Spring Security. |
| `UserDetailsService` | Loads users by username. |
| `PasswordEncoder` | Hashes and checks passwords. |
| `AuthenticationManager` | Starts the login check. |
| `AuthenticationProvider` | Does the real login check. |
| `Authentication` | The logged in user info. |
| `SecurityContextHolder` | Stores the current `Authentication`. |
| `GrantedAuthority` | One role or permission. |
| `AuthenticationEntryPoint` | Handles 401 errors. |
| `AccessDeniedHandler` | Handles 403 errors. |
| `SessionCreationPolicy` | Session rules (`STATELESS`, `IF_REQUIRED`, ...). |

---

## 20. Best Practices

1. **Use HTTPS always.** A JWT sent over plain HTTP can be stolen.
2. **Keep the secret key safe.** Use environment variables or a secret manager. Use at least 256 bits.
3. **Keep access tokens short.** 5 to 15 minutes is common. Use refresh tokens for long sessions.
4. **Never put secrets in the payload.** It can be read by anyone.
5. **Hash passwords with BCrypt** (or Argon2). Never store plain text.
6. **Do not let users choose their role** at registration.
7. **Always check expiration and signature.** The JJWT parser does this for you.
8. **Use a generic message for failed login.** "Wrong email or password".
9. **Validate all input** with `@Valid`.
10. **Limit login attempts** to stop brute force attacks (for example, rate limiting).
11. **Prefer the least privilege.** Give users only the permissions they need.
12. **Restrict CORS** to known origins.
13. **Log security events** (failed logins, access denied), but never log passwords or full tokens.
14. **Consider asymmetric keys (RS256)** if many services must verify tokens but only one service should create them.
15. **Keep libraries updated.** Security fixes come often.

---

## 21. Common Mistakes

| Mistake | Fix |
|---|---|
| Getting **401 on every request**, even `/api/auth/login` | Add `.requestMatchers("/api/auth/**").permitAll()` and put it **before** `anyRequest()`. |
| **403 on POST requests** when CSRF is on | Disable CSRF for a stateless JWT API. |
| `hasRole("ROLE_ADMIN")` does not work | Use `hasRole("ADMIN")`. Spring adds `ROLE_` itself. (Or use `hasAuthority("ROLE_ADMIN")`.) |
| `WeakKeyException` | The secret is too short. Use at least 32 bytes (256 bits). |
| `IllegalArgumentException` or Base64 error when reading the key | The secret in `application.properties` is not valid Base64. |
| Token works after the user is deleted or changed | The filter loads the user from the database each time, so this is handled. Do not skip that step. |
| Filter runs but user is still not logged in | Check that you call `SecurityContextHolder.getContext().setAuthentication(...)`. |
| `@PreAuthorize` does nothing | Add `@EnableMethodSecurity`. Also avoid calling the method from inside the same class. |
| Wrong filter order | Use `addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)`. |
| Rule order mistake: `anyRequest().authenticated()` first | `anyRequest()` must be the **last** rule. |
| Circular dependency errors | Do not inject `SecurityConfig` beans into each other in a loop. Keep `PasswordEncoder` and `UserDetailsService` in a separate `ApplicationConfig`. |
| Using old code with `WebSecurityConfigurerAdapter` | It was **removed** in Spring Security 6. Use a `SecurityFilterChain` bean. |
| Old JJWT code like `Jwts.parserBuilder()` or `.setSubject()` | In JJWT 0.12 use `Jwts.parser()` and `.subject()`. The old methods are deprecated. |

---

## 22. Quick Summary

**The big picture:**

```
REGISTER / LOGIN
   Client --(email + password)--> AuthController
   AuthController --> AuthenticationManager --> UserDetailsService + PasswordEncoder
   AuthController <-- JwtService creates access + refresh token
   Client <-- tokens

EVERY NEXT REQUEST
   Client --(Authorization: Bearer <token>)--> JwtAuthenticationFilter
        |-- read token
        |-- check signature and expiry (JwtService)
        |-- load user (UserDetailsService)
        |-- put Authentication in SecurityContext
        v
   Authorization rules (URL rules, @PreAuthorize)
        |-- allowed  --> Controller --> Response 200
        |-- not logged in --> 401
        |-- no permission --> 403
```

**Steps to remember:**

1. Add dependencies (Security, JPA, JJWT).
2. Create `User` (implements `UserDetails`) and `Role`.
3. Create `UserRepository`.
4. Create beans: `UserDetailsService`, `PasswordEncoder`, `AuthenticationManager`.
5. Create `JwtService` (generate, read and validate tokens).
6. Create `JwtAuthenticationFilter` (extends `OncePerRequestFilter`).
7. Create `SecurityConfig` (rules, stateless session, add the filter).
8. Create `AuthService` and `AuthController` (register, login, refresh).
9. Protect endpoints with URL rules and `@PreAuthorize`.
10. Add custom 401 and 403 handlers.
11. Test with `curl`, Postman, and `MockMvc`.

**Next things to learn:**

- OAuth2 and OpenID Connect (login with Google or GitHub)
- Spring Authorization Server
- Resource server support: `spring-boot-starter-oauth2-resource-server` (Spring's built-in JWT validation)
- Redis for token blacklists
- Rate limiting and account lockout
- Two factor authentication (2FA)

---
