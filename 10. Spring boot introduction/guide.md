# Spring Boot Annotations and Application Layers (Service & Repository)

## What You Will Learn

- Why Spring Boot needs almost no configuration compared to plain Spring
- How to use `@Autowired`, `@Value`, `@Primary` and `@Qualifier` in Spring Boot
- What the layers of an application are (Controller, Service, Repository)
- What stereotype annotations are: `@Component`, `@Service`, `@Repository`
- How to organize classes into packages (`model`, `service`, `repo`)

---

## 1. From Spring to Spring Boot

In plain Spring (Spring Core), to make beans work we must choose one way of configuration:

1. XML configuration
2. Java-based configuration (`@Configuration`, `@Bean`)
3. Annotations on classes (like `@Component`)

In a **Spring Boot** project, we do **none of these** by ourselves. Look at the project structure: there is no XML file and no Java configuration class. Still, everything works.

### Why does it work?

Because of one annotation on the main class: `@SpringBootApplication`.

- It tells Spring: "This is a Spring Boot application."
- Spring Boot works in an **opinionated way**. It has default rules, so you do not need to set them.
- One default rule: **search for components in the same package** (and its sub-packages) as the main class.
- The `SpringApplication.run(...)` method also does extra work: it **starts the container** and finds your main class.

So all the setup we did by hand in the Spring Core project happens **behind the scenes** in Spring Boot.

> **Key point:** Every annotation you learned in Spring Core (`@Component`, `@Autowired`, `@Primary`, `@Qualifier`, `@Value`) works the same in Spring Boot. The only big benefit of Spring Boot is **less configuration**.

If you need to change a default, you can:

- Use more annotations, or
- Use a property file or YAML file to give external values.

---

## 2. Using Annotations in Spring Boot

Now let us build the same example (Alien, Computer, Laptop, Desktop) in Spring Boot.

### 2.1 The `Computer` interface

First we create an interface. Both `Laptop` and `Desktop` will implement it.

```java
package com.telusko.app;

public interface Computer {
    void compile();
}
```

### 2.2 The `Laptop` class

```java
package com.telusko.app;

import org.springframework.stereotype.Component;

@Component   // Spring will create and manage this object
public class Laptop implements Computer {

    public void compile() {
        System.out.println("Compiling in Laptop");
    }
}
```

### 2.3 The `Desktop` class

```java
package com.telusko.app;

import org.springframework.stereotype.Component;

@Component
public class Desktop implements Computer {

    public void compile() {
        System.out.println("Compiling in Desktop");
    }
}
```

### 2.4 The `Alien` class

We make these changes in `Alien`:

- Add a `private int age` variable.
- Make the variables `private` and add **getters and setters** (the IDE can generate them).
- Depend on the `Computer` interface instead of `Laptop`.
- Put `@Autowired` on the **setter method** instead of on the field.
- Give `age` a default value using `@Value`.

```java
package com.telusko.app;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component
public class Alien {

    @Value("25")            // default value for age
    private int age;

    private Computer com;

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public Computer getCom() {
        return com;
    }

    @Autowired              // setter injection
    public void setCom(Computer com) {
        this.com = com;
    }

    public void code() {
        com.compile();      // works with any Computer
    }
}
```

**Explanation:**

- `@Value("25")` gives the value 25 to `age` when Spring creates the object.
- `@Autowired` on `setCom` tells Spring: "Call this setter and give me a `Computer` object."
- Since we now use the `Computer` interface, `Alien` is not tightly tied to `Laptop`. We can change the computer easily.

### 2.5 The main class

```java
package com.telusko.app;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;

@SpringBootApplication
public class App {

    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(App.class, args);

        Alien obj = context.getBean(Alien.class);
        obj.code();
        System.out.println(obj.getAge());
    }
}
```

---

## 3. The Same Problem: Two Beans of One Type

Now `Computer` has **two** implementations: `Laptop` and `Desktop`. If we run the app, we get an error:

```
Alien required a single bean, but 2 were found
```

**Reason:** Spring does not know which one to inject. This is the same problem we saw in Spring Core, and the **same solution** works here.

### Solution 1: `@Primary`

Mark one class as the default choice.

```java
@Component
@Primary
public class Desktop implements Computer {
    // ...
}
```

### Solution 2: `@Qualifier`

Tell Spring the exact bean you want at the injection point.

```java
@Autowired
@Qualifier("laptop")     // bean name = class name with small first letter
public void setCom(Computer com) {
    this.com = com;
}
```

### Which one wins?

Let us say `Desktop` is `@Primary`, but `Alien` uses `@Qualifier("laptop")`.

**Output:**

```
Compiling in Laptop
25
```

`@Qualifier` **wins** over `@Primary`. `@Primary` is only the default choice; `@Qualifier` is a direct, specific request.

| Annotation | Where we use it | Meaning |
|---|---|---|
| `@Primary` | On the bean class | "Use me by default when there are many choices." |
| `@Qualifier("name")` | At the injection point | "I want this exact bean." |

> **Tip:** If you use `System.out.printf` to print the age, you must add a format and a new line. For a simple print with a new line, use `System.out.println(obj.getAge())`.

---

## 4. Different Layers in an Application

A real application has many parts. A simple view:

```mermaid
flowchart LR
    A[Client] --> B[Server]
    B --> C[(Database)]
```

- **Client:** The one who asks for data (a web page, a mobile app, or anything that wants JSON data).
- **Server:** The one who accepts the request and returns the data.
- **Database:** The place where the data is stored.

The **Server** itself is also divided into layers. Each layer has **one job**.

### 4.1 The three server layers

| Layer | Job | Should NOT do |
|---|---|---|
| **Controller** | Accept the request from the client and send the response back. | Any processing. |
| **Service** | Do the processing (logic). Example: add two numbers, find a factorial, sort products by rating. | Talk to the client or the database. |
| **Repository** (also called **DAO**, Data Access Object) | Talk to the database: get, save, update and delete data. | Business logic. |

### 4.2 Example

A client says: "Give me the best products between $10 and $100."

- The data is in the database, not in the application.
- The **Service** knows the logic (what "best" means), but it has no data.
- So the **Service** asks the **Repository** to get the data from the database.
- The **Repository** gets the data and gives it to the **Service**.
- The **Service** processes it and gives it to the **Controller**.
- The **Controller** sends it back to the client.

### 4.3 The request flow

```mermaid
flowchart TD
    Client --> Controller
    Controller --> Service
    Service --> Repository
    Repository --> Database[(Database)]
    Database --> Repository
    Repository --> Service
    Service --> Controller
    Controller --> Client
```

> **Note:** In this lesson we only create the **Service** and **Repository** layers. The Controller is part of Spring Web, which is a different topic. For now, our `main` method plays the role of the client.

---

## 5. Using Packages to Organize Code

When we have layers, we should keep our classes in **different packages**. Java will not give an error if you do not, but it is much easier to manage and find classes this way.

```
com.telusko.app
 ├── App.java                 (main class)
 ├── model
 │     └── Laptop.java        (data objects / entities)
 ├── service
 │     └── LaptopService.java (processing logic)
 └── repo
       └── LaptopRepository.java (database work)
```

- **model package:** Holds the objects that travel between layers (for example `Alien`, `Laptop`, `Desktop`). These represent the real data that will be stored in the database.
- **service package:** Holds service classes.
- **repo package:** Holds repository classes.

> **Important:** `@SpringBootApplication` scans the main class package **and its sub-packages**. Since `model`, `service` and `repo` are sub-packages of the main package, Spring finds all the beans.

---

## 6. The Service Layer

For this example, we only work with `Laptop`. The `Laptop` class is moved to the `model` package.

### 6.1 The `LaptopService` class

The service layer does the processing for a laptop. For example:

- Is this laptop good for programming?
- Is this laptop good for gaming?

```java
package com.telusko.app.service;

import com.telusko.app.model.Laptop;
import org.springframework.stereotype.Service;

@Service
public class LaptopService {

    public void addLaptop(Laptop lap) {
        System.out.println("method called");
    }

    // Example of a processing method
    public boolean isGoodForProgramming(Laptop lap) {
        // check the configuration and decide
        return true;
    }
}
```

We can return `true` or `false` after checking the laptop configuration. In this example we simply return `true`.

### 6.2 Calling the service from `main`

```java
Laptop lap = context.getBean(Laptop.class);

LaptopService service = context.getBean(LaptopService.class);
service.addLaptop(lap);
```

**Output:**

```
method called
```

> **Note on scope:** In a real application we would make `Laptop` a **prototype** bean because we create many laptop objects. Here we use only one, so the default is fine for the example.

### 6.3 Why `@Service`?

`context.getBean(LaptopService.class)` only works if Spring manages this class. So it needs a stereotype annotation.

- We can use `@Component` and it will work.
- But for a service class, we use `@Service`.

**Is there a difference?** No. Look inside `@Service` and you will see that it is itself annotated with `@Component`. Both behave the same.

**Why use `@Service` then?**

- It tells other developers: "This is a service class."
- It is good for documentation and for domain-specific applications.
- Your code becomes easier to read.

---

## 7. The Repository Layer

Where should database code (for example JDBC steps) go?

- It could go in the service class. It will not give an error, but it is **not a good practice**.
- The correct place is a **separate repository class**. Its only job is to work with the database.

### 7.1 The `LaptopRepository` class

```java
package com.telusko.app.repo;

import com.telusko.app.model.Laptop;
import org.springframework.stereotype.Repository;

@Repository
public class LaptopRepository {

    public void save(Laptop lap) {
        // Imagine the database steps are written here:
        // connect, run the query, save the data
        System.out.println("Saved in database");
    }
}
```

The repository can hold all **CRUD** operations: **C**reate, **R**ead, **U**pdate, **D**elete.

### 7.2 Using the repository inside the service

The service should **call** the repository. It should not print anything or run database code itself. To call `save`, the service needs a `LaptopRepository` object, so we inject it with `@Autowired`.

```java
package com.telusko.app.service;

import com.telusko.app.model.Laptop;
import com.telusko.app.repo.LaptopRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class LaptopService {

    @Autowired
    private LaptopRepository repo;      // field injection

    public void addLaptop(Laptop lap) {
        repo.save(lap);                 // service asks repository to save
    }
}
```

> We used field injection here for simplicity. Setter or constructor injection also works.

### 7.3 What if we forget the annotation?

If `LaptopRepository` has no annotation, Spring does not manage it, and we get an error:

```
Bean of type LaptopRepository could not be found
```

**Fix:** Add an annotation on top of the class. `@Component` will work, but the best choice is `@Repository`.

### 7.4 Why `@Repository`?

Just like `@Service`, `@Repository` is also built on top of `@Component`. It behaves the same way. We use it because:

- It clearly shows that this class is the repository (database) layer.
- Developers who read the code understand it faster.
- It fits domain-driven design.

**Output after running:**

```
Saved in database
```

---

## 8. Stereotype Annotations Summary

Annotations that mark a class as a Spring-managed bean are called **stereotype annotations**.

| Annotation | Used on | Layer |
|---|---|---|
| `@Component` | Any class | General purpose |
| `@Service` | Service classes | Processing / business logic |
| `@Repository` | Repository (DAO) classes | Database access |

- `@Service` and `@Repository` both contain `@Component` inside them.
- They all create a managed bean in the Spring container.
- Choosing the right one is about **clarity**, not about different behavior.

---

## 9. Quick Reference

| Topic | Remember |
|---|---|
| `@SpringBootApplication` | Starts Spring Boot, enables defaults, scans the same package and its sub-packages |
| Configuration in Spring Boot | No XML or Java config needed for basic use |
| `@Value("25")` | Gives a default value to a variable |
| `@Autowired` | Can be used on a field, setter or constructor |
| Two beans of one type | Error: "required a single bean, but found 2" |
| `@Primary` | Default bean choice |
| `@Qualifier` | Pick an exact bean; it wins over `@Primary` |
| Controller | Handles request and response only |
| Service | Does the processing only |
| Repository | Talks to the database only |
| `model` / `service` / `repo` | Packages that keep code clean |

---

## 10. Common Mistakes

- **Putting database code in the service class.** It works, but it breaks the "one layer, one job" rule. Use a repository class.
- **Forgetting a stereotype annotation.** Spring will say "bean not found."
- **Putting classes outside the main package.** Spring Boot will not find them unless you change the scan settings.
- **Believing `@Service` and `@Repository` behave differently from `@Component`.** They are the same in behavior; the difference is meaning.

---

## 11. Practice Questions

**Q1. Why does a Spring Boot project work without XML or Java configuration?**
Because `@SpringBootApplication` turns on Spring Boot's default behavior, which includes scanning components in the main package and starting the container.

**Q2. What happens if two classes implement the same interface and both are beans?**
Spring throws an error because it finds two beans where one is required. Fix it with `@Primary` or `@Qualifier`.

**Q3. If `Desktop` is `@Primary` but the injection point uses `@Qualifier("laptop")`, which bean is injected?**
`Laptop`. `@Qualifier` wins.

**Q4. What is the job of the Service layer?**
To do processing (logic). It does not talk to the client or directly to the database.

**Q5. What is the job of the Repository layer?**
To connect with the database and perform CRUD operations.

**Q6. Is there a technical difference between `@Component`, `@Service` and `@Repository`?**
No. `@Service` and `@Repository` include `@Component`. The difference is in meaning and readability.