# Spring Java-Based Configuration and Annotations

## What You Will Learn

- How to configure Spring using a Java class instead of XML
- `@Configuration` and `@Bean`
- Bean names (default name, custom name, many names)
- `@Scope` (singleton and prototype)
- Autowiring in Java configuration
- `@Primary` and `@Qualifier`
- Stereotype annotation `@Component` and `@ComponentScan`
- Three types of injection: field, constructor, setter
- Injecting simple values with `@Value`

---

## 1. Why Java-Based Configuration?

Until now, we told Spring which beans to manage by writing them in an **XML file** (`spring.xml`).

Many developers do not like XML. So Spring also lets you do the **same configuration using a Java class**.

| Way | Where you write the configuration |
|---|---|
| XML configuration | `spring.xml` file |
| Java-based configuration | A Java class (for example `AppConfig`) |
| Annotation-based configuration | Annotations on the classes themselves (shown later in this tutorial) |

> **Note:** If your project already uses XML, you must use XML. If it uses Java configuration, you must use that. So it is good to know all the ways.

**Important:** In both cases (XML or Java), Spring uses the **same container**. Only the way you talk to the container changes.

---

## 2. The Classes Used in This Tutorial

We use these simple classes. The package is `com.telusko`.

```java
// Computer.java
public interface Computer {
    void compile();
}
```

```java
// Desktop.java
public class Desktop implements Computer {

    public Desktop() {
        System.out.println("Desktop object created");
    }

    public void compile() {
        System.out.println("Compiling using Desktop");
    }
}
```

```java
// Laptop.java
public class Laptop implements Computer {

    public Laptop() {
        System.out.println("Laptop object created");
    }

    public void compile() {
        System.out.println("Compiling using Laptop");
    }
}
```

```java
// Alien.java
public class Alien {

    private int age;
    private Computer com;     // Alien depends on a Computer

    public Alien() {
        System.out.println("Alien object created");
    }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    public Computer getCom() { return com; }
    public void setCom(Computer com) { this.com = com; }

    public void code() {
        System.out.println("Coding");
        com.compile();        // fails with NullPointerException if com is null
    }
}
```

`Alien` **depends on** `Computer`. `Desktop` and `Laptop` are two different implementations of `Computer`.

---

## 3. Creating a Java Configuration Class

### Step 1: Create the config class

Create a new package called `config`, and inside it create a class `AppConfig`.

```java
package com.telusko.config;

public class AppConfig {
}
```

This class **replaces your XML file**.

### Step 2: Change how the container is created

**With XML (old way):**

```java
ApplicationContext context = new ClassPathXmlApplicationContext("spring.xml");
```

**With Java config (new way):**

```java
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
```

- `AnnotationConfigApplicationContext` is the container class used for Java configuration.
- You pass your config class (`AppConfig.class`) to its constructor.

### Step 3: Ask for a bean

```java
Desktop dt = context.getBean(Desktop.class);
dt.compile();
```

If you run this now, you get an error:

```
No qualifying bean of type 'Desktop' available
```

**Why?** `AppConfig` is empty. We have not told Spring about any bean.

### Step 4: Add `@Configuration` and `@Bean`

```java
package com.telusko.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import com.telusko.Desktop;

@Configuration                 // 1. This class is a configuration class
public class AppConfig {

    @Bean                      // 2. Spring should manage the object returned by this method
    public Desktop desktop() {
        return new Desktop();
    }
}
```

| Annotation | Meaning |
|---|---|
| `@Configuration` | Tells Spring: "This class contains configuration." |
| `@Bean` | Tells Spring: "Call this method and manage the returned object as a bean." (Same as the `<bean>` tag in XML.) |

Now run the code. Output:

```
Desktop object created
Compiling using Desktop
```

### "But we used `new`. Are we creating the object ourselves?"

We write `return new Desktop();`, but **we do not call this method**. Spring calls it.

- Spring **creates** the object
- Spring **injects** the object
- Spring **manages** the object

We only give the instructions.

### Flow Diagram

```mermaid
flowchart TD
    A[AnnotationConfigApplicationContext AppConfig.class] --> B[Spring reads @Configuration class]
    B --> C[Finds methods with @Bean]
    C --> D[Spring calls each @Bean method]
    D --> E[Returned objects are stored in the container]
    E --> F["context.getBean(Desktop.class)"]
    F --> G[Spring gives the object from the container]
```

> We asked for the bean by **type** (`Desktop.class`), not by name.

---

## 4. Bean Name

### Default name

If you do not give any name, the **method name** becomes the bean name.

```java
@Bean
public Desktop desktop1() {      // bean name = "desktop1"
    return new Desktop();
}
```

```java
Desktop dt = context.getBean("desktop1", Desktop.class);   // works
Desktop dt = context.getBean("com2", Desktop.class);       // error: no bean named 'com2'
```

### Custom name

Use the `name` attribute of `@Bean`.

```java
@Bean(name = "com2")
public Desktop desktop() {
    return new Desktop();
}
```

```java
Desktop dt = context.getBean("com2", Desktop.class);   // works
```

### Many names for one bean

You can give more than one name using curly brackets `{ }`.

```java
@Bean(name = {"com2", "desktop1", "Beast"})
public Desktop desktop() {
    return new Desktop();
}
```

Now `"com2"`, `"desktop1"` and `"Beast"` all give you the same bean. Any other name will fail.

### Quick summary

| What you write | Bean name |
|---|---|
| `@Bean` | Method name |
| `@Bean(name = "com2")` | `com2` |
| `@Bean(name = {"a", "b"})` | `a` and `b` (both work) |

---

## 5. Scope Using `@Scope`

By default, every bean is a **singleton**. Spring creates only **one object** and gives the same object every time.

Test it:

```java
Desktop dt1 = context.getBean(Desktop.class);
dt1.compile();

Desktop dt2 = context.getBean(Desktop.class);
dt2.compile();
```

Output:

```
Desktop object created        <- only ONE object created
Compiling using Desktop
Compiling using Desktop
```

### Making it a prototype

In XML we used the `scope` attribute. In Java config we use the `@Scope` annotation.

```java
@Bean
@Scope("prototype")
public Desktop desktop() {
    return new Desktop();
}
```

Output now:

```
Desktop object created        <- first getBean
Compiling using Desktop
Desktop object created        <- second getBean
Compiling using Desktop
```

| Scope | Objects created | When |
|---|---|---|
| `singleton` (default) | Only one | When the container starts |
| `prototype` | A new one each time | Every time `getBean()` is called |

---

## 6. Autowiring in Java Configuration

Now we want to use the `Alien` bean.

### Step 1: Add an `Alien` bean

```java
@Bean
public Alien alien() {
    return new Alien();
}
```

### Step 2: Use it in `main`

```java
Alien obj = context.getBean(Alien.class);
System.out.println(obj.getAge());
obj.code();
```

Result: you get a `NullPointerException` in `code()`.

**Why?** `Alien` has two variables: `age` and `com`. Spring created the object, but nobody gave a value to `com`, so it is `null`. In XML we connected them using `ref`. Here we have not connected them.

### Step 3: Set the values inside the `@Bean` method

We can set `age` and `com` in the method:

```java
@Bean
public Alien alien() {
    Alien obj = new Alien();
    obj.setAge(25);
    obj.setCom(desktop());     // we are using Desktop directly
    return obj;
}
```

This works, but there is a **problem: tight coupling**. The `Alien` bean is now fixed to `Desktop`. If you want `Laptop`, you must change this code.

### Step 4: Use a method parameter (the better way)

Ask Spring to give you a `Computer`:

```java
@Bean
public Alien alien(Computer com) {      // Spring will send a Computer here
    Alien obj = new Alien();
    obj.setAge(25);
    obj.setCom(com);
    return obj;
}
```

What happens:

1. Spring sees that `alien()` needs a `Computer`.
2. Spring searches the container for a `Computer` bean.
3. It finds `Desktop` (because `Desktop` implements `Computer`).
4. It passes that object into the method.

```mermaid
flowchart LR
    A["alien(Computer com)"] -->|needs a Computer| B[Spring Container]
    B -->|finds Desktop bean, which is a Computer| A
```

This is **autowiring by type**. Now `Alien` is **loosely coupled**, because it only knows about the `Computer` interface.

> **About `@Autowired`:** In the newer versions of Spring, you do not need to write `@Autowired` here. In older versions you had to. It works with or without it.

---

## 7. `@Primary` and `@Qualifier` in Java Configuration

Now add a `Laptop` bean.

```java
@Bean
public Laptop laptop() {
    return new Laptop();
}
```

Run the code. You get this error:

```
No qualifying bean of type 'Computer': expected single matching bean but found 2: desktop, laptop
```

**Why?** `Alien` needs one `Computer`, but there are **two** (`Desktop` and `Laptop`). Spring does not know which one to pick.

There are **two solutions**.

### Solution 1: `@Qualifier` (say the name clearly)

Write the bean name you want. This is the same as `ref` in XML.

```java
@Bean
public Alien alien(@Qualifier("desktop") Computer com) {
    Alien obj = new Alien();
    obj.setAge(25);
    obj.setCom(com);
    return obj;
}
```

- `"desktop"` is the **name of the bean** (here, the method name).
- If you write a wrong name (like `"desktop1"`), you get an error.

### Solution 2: `@Primary` (set a default choice)

Mark one bean as the preferred one.

```java
@Bean
@Primary
public Laptop laptop() {
    return new Laptop();
}
```

Now, when there is confusion, Spring picks `Laptop`.

### Comparison

| | `@Qualifier` | `@Primary` |
|---|---|---|
| Where you write it | At the place where the bean is **used** | At the place where the bean is **created** |
| What it does | Chooses one bean by name | Sets a default bean |
| Replaces in XML | `ref="beanName"` | `primary="true"` |

---

## 8. Stereotype Annotation: `@Component`

### Problem with Java configuration

Even with Java config (or XML), we still **create every object ourselves** and write the wiring. This is a lot of work.

Look at `Alien`, `Desktop` and `Laptop`. They do not know that Spring exists. There is no Spring code inside them.

### Solution: `@Component`

`@Component` is a **stereotype annotation**. When you write it on top of a class, you tell Spring:

> "Spring, please create and manage the object of this class."

```java
@Component
public class Alien { ... }

@Component
public class Desktop implements Computer { ... }

@Component
public class Laptop implements Computer { ... }
```

Now you do **not need any `@Bean` method**. The `AppConfig` class can be empty.

### But Spring still says "No qualifying bean"

Spring only reads `AppConfig`. It does not know it must look inside your other classes for `@Component`.

### Fix: `@ComponentScan`

```java
@Configuration
@ComponentScan(basePackages = "com.telusko")
public class AppConfig {
}
```

- `@ComponentScan` tells Spring: "Scan these packages and find classes with `@Component`."
- `basePackages` tells Spring **where to look**.
- All our classes are in `com.telusko`, so we give that package. (If your classes are in a sub-package like `com.telusko.model`, you can give that package instead.)

Now run it:

```
Alien object created
Desktop object created
Laptop object created
```

### What if a class has no `@Component`?

If you remove `@Component` from `Desktop`, Spring does **not** create it. No output for `Desktop object created`.

So: **no `@Component` = no bean.**

### Flow Diagram

```mermaid
flowchart TD
    A[AppConfig with @ComponentScan] --> B[Spring scans package com.telusko]
    B --> C{Class has @Component?}
    C -->|Yes| D[Spring creates and manages the object]
    C -->|No| E[Spring ignores the class]
```

---

## 9. Injecting Dependencies with `@Autowired`

After using `@Component`, you may see this error when calling `code()`:

```
Cannot invoke "Computer.compile()" because "this.com" is null
```

**Why?** Spring created `Alien` with default values. `age` is `0` and `com` is `null`. In the Java config, we passed the objects ourselves. Now nobody does it.

### Fix: use `@Autowired`

`@Autowired` tells Spring: "Go to the container, find the matching object, and put it here."

```java
@Component
public class Alien {

    private int age;

    @Autowired
    private Computer com;
    ...
}
```

### Two beans of the same type again

If both `Desktop` and `Laptop` are `@Component`, you get the same "found two" error.

**Solution A: `@Qualifier`**

```java
@Autowired
@Qualifier("laptop")
private Computer com;
```

**What is the default bean name when using `@Component`?**
It is the **class name with the first letter in small case**.

| Class name | Default bean name |
|---|---|
| `Laptop` | `laptop` |
| `Desktop` | `desktop` |
| `Alien` | `alien` |

**Custom bean name:**

```java
@Component("com2")
public class Desktop implements Computer { ... }
```

Now the bean name is `com2`, so `@Qualifier("com2")` must be used.

### Three types of injection

You can put `@Autowired` in three places.

**1. Field injection** (on the variable)

```java
@Autowired
private Computer com;
```

**2. Constructor injection** (on the constructor)

```java
private Computer com;

@Autowired
public Alien(Computer com) {
    this.com = com;
}
```

**3. Setter injection** (on the setter method)

```java
private Computer com;

@Autowired
public void setCom(Computer com) {
    this.com = com;
}
```

| Type | `@Autowired` is placed on | Remark |
|---|---|---|
| Field injection | The variable | Shortest code, but hard to test |
| Constructor injection | The constructor | Object is complete when it is created |
| Setter injection | The setter method | Good for optional dependencies |

> **Extra note:** In the video, setter injection is preferred over field injection. Also, the Spring team usually recommends **constructor injection** for required dependencies. Any of the three will work.

---

## 10. `@Primary` on a Class

When you use `@Component`, put `@Primary` on the **class** to set the default.

```java
@Component
@Primary
public class Desktop implements Computer { ... }
```

Now, when Spring finds two `Computer` beans, it picks `Desktop`.

### `@Qualifier` vs `@Primary` together

```java
@Autowired
@Qualifier("laptop")
private Computer com;
```

Even if `Desktop` is `@Primary`, Spring picks **`laptop`**.

> **Rule: `@Qualifier` always wins over `@Primary`.**

| Situation | Bean chosen |
|---|---|
| Two beans, no `@Primary`, no `@Qualifier` | **Error** |
| Two beans, `@Primary` on `Desktop` | `Desktop` |
| Two beans, `@Primary` on `Desktop`, `@Qualifier("laptop")` | `Laptop` |

---

## 11. `@Scope` and `@Value` with `@Component`

### `@Scope` on a class

The same `@Scope` annotation works on any class annotated with `@Component`.

```java
@Component
@Scope("prototype")
public class Desktop implements Computer { ... }
```

### `@Value` (inject a simple value)

After using `@Component`, `age` is `0` because Spring creates the object with default values. We want a real value.

**Option 1: Hard-code the value (not good)**

```java
private int age = 21;
```

This is hard coding. To change it, you must change the code.

**Option 2: Use `@Value` (better)**

```java
@Value("21")
private int age;
```

Output of `getAge()` is now `21`.

| | Hard-coded | `@Value` |
|---|---|---|
| Where the value is | Inside the code | Can come from outside the code (like a properties file) |
| Easy to change later | No | Yes |

**Reading the value from a properties file** (small extra example):

`application.properties`
```
alien.age=21
```

```java
@Value("${alien.age}")
private int age;
```

`${alien.age}` tells Spring to read the value of `alien.age` from the properties file.

### `@Autowired` vs `@Value`

| Annotation | Injects |
|---|---|
| `@Autowired` | An **object** (a bean) |
| `@Value` | A **simple value** (number, text, etc.) |

---

## 12. Complete Working Example (Annotation Style)

**AppConfig.java**

```java
@Configuration
@ComponentScan(basePackages = "com.telusko")
public class AppConfig {
}
```

**Desktop.java**

```java
@Component
@Primary
public class Desktop implements Computer {
    public Desktop() { System.out.println("Desktop object created"); }
    public void compile() { System.out.println("Compiling using Desktop"); }
}
```

**Laptop.java**

```java
@Component
public class Laptop implements Computer {
    public Laptop() { System.out.println("Laptop object created"); }
    public void compile() { System.out.println("Compiling using Laptop"); }
}
```

**Alien.java**

```java
@Component
public class Alien {

    @Value("21")
    private int age;

    @Autowired
    @Qualifier("laptop")
    private Computer com;

    public int getAge() { return age; }

    public void code() {
        System.out.println("Coding");
        com.compile();
    }
}
```

**App.java**

```java
public class App {
    public static void main(String[] args) {
        ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

        Alien obj = context.getBean(Alien.class);
        System.out.println(obj.getAge());
        obj.code();
    }
}
```

**Output:**

```
Alien object created
Desktop object created
Laptop object created
21
Coding
Compiling using Laptop
```

(`Laptop` is used because `@Qualifier` wins over `@Primary`.)

---

## 13. Common Mistakes (Anti-Patterns)

| Mistake | What happens | Fix |
|---|---|---|
| Forgetting `@Configuration` on the config class | Beans are not registered properly | Add `@Configuration` |
| Forgetting `@Bean` on the method | Spring does not manage the object | Add `@Bean` |
| Using `@Component` but no `@ComponentScan` | `No qualifying bean` error | Add `@ComponentScan(basePackages = "...")` |
| Wrong package in `@ComponentScan` | Spring cannot find your classes | Use the correct base package |
| Forgetting `@Autowired` on a field (with `@Component`) | Dependency is `null`, then `NullPointerException` | Add `@Autowired` |
| Two beans of the same type, no `@Primary`/`@Qualifier` | "expected single matching bean but found 2" | Use `@Primary` or `@Qualifier` |
| Wrong name in `@Qualifier` | Error: no bean found | Use the correct bean name (first letter small for class names) |
| Writing `desktop()` inside another `@Bean` method to link beans | Tight coupling | Pass the dependency as a method parameter |
| Hard-coding values like `age = 21` | Cannot change from outside | Use `@Value` |

---

## 14. Quick Reference

| Annotation | Used on | Purpose |
|---|---|---|
| `@Configuration` | Class | Marks a class as a Java configuration class |
| `@Bean` | Method | Spring manages the object returned by this method |
| `@Bean(name = "x")` | Method | Gives the bean a custom name (or many names) |
| `@Scope("prototype")` | Class or `@Bean` method | Creates a new object every time (default is singleton) |
| `@Primary` | Class or `@Bean` method | Default bean when there are many of the same type |
| `@Qualifier("name")` | Field, parameter, setter | Chooses a bean by name |
| `@Component` | Class | Spring creates and manages this class automatically |
| `@ComponentScan(basePackages = "...")` | Config class | Tells Spring which packages to scan |
| `@Autowired` | Field, constructor, setter | Spring injects the matching bean |
| `@Value("...")` | Field | Injects a simple value |

### Default bean names

| How the bean is created | Default name |
|---|---|
| `@Bean` method | Method name |
| `@Component` class | Class name with first letter in small case |

### Config style comparison

| Style | You write | Effort |
|---|---|---|
| XML | `<bean>` tags | High |
| Java config | `@Configuration` + `@Bean` methods | Medium |
| Annotation-based | `@Component` + `@ComponentScan` + `@Autowired` | Low |

---

## 15. Practice Questions

**Q1. Which class do we use to create the container for Java-based configuration?**
`AnnotationConfigApplicationContext`. We pass the config class to it, for example `AppConfig.class`.

**Q2. What is the difference between `@Configuration` and `@Bean`?**
`@Configuration` is placed on a class to say it has configuration. `@Bean` is placed on a method to say Spring should manage the object it returns.

**Q3. We write `return new Desktop();` inside a `@Bean` method. Who really creates and manages the object?**
Spring. We only write the method. Spring calls it, stores the object, and manages it.

**Q4. What is the default name of a bean created with `@Bean`?**
The method name.

**Q5. How do you give a bean more than one name?**
`@Bean(name = {"com2", "desktop1", "Beast"})`

**Q6. What is the default scope of a bean? How do you change it?**
Singleton. Use `@Scope("prototype")` to get a new object every time.

**Q7. Why do we get "expected single matching bean but found 2"?**
There are two beans of the same type (for example `Desktop` and `Laptop` for `Computer`), and Spring cannot decide which one to use.

**Q8. What are the two ways to solve Q7?**
Use `@Qualifier("beanName")` where the bean is used, or `@Primary` on the bean you want as the default.

**Q9. If `Desktop` is `@Primary` and the field has `@Qualifier("laptop")`, which bean is injected?**
`Laptop`. `@Qualifier` is stronger than `@Primary`.

**Q10. What does `@Component` do?**
It tells Spring to create and manage the object of that class.

**Q11. We used `@Component` on all classes but still got "No qualifying bean". Why?**
Spring does not know where to scan. Add `@ComponentScan(basePackages = "com.telusko")` to the config class.

**Q12. What is the default bean name of a class `Laptop` marked with `@Component`?**
`laptop` (class name with the first letter in small case).

**Q13. Name the three types of injection using `@Autowired`.**
Field injection, constructor injection, and setter injection.

**Q14. Why is `@Value("21")` better than writing `private int age = 21;`?**
`@Value` lets you give the value from outside the code (for example, a properties file). Hard coding keeps the value inside the code.

**Q15. What is the difference between `@Autowired` and `@Value`?**
`@Autowired` injects an object (bean). `@Value` injects a simple value.