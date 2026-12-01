# Spring Boot Web Applications: From Servlets to Spring MVC

A simple guide to understand how Java web applications work, what Spring Boot does behind the scenes, and how to build a small MVC web app.

---

## Table of Contents

1. [Why We Build Web Applications](#1-why-we-build-web-applications)
2. [What Is a Servlet?](#2-what-is-a-servlet)
3. [Creating a Servlet Project (Embedded Tomcat)](#3-creating-a-servlet-project-embedded-tomcat)
4. [Writing and Running Your First Servlet](#4-writing-and-running-your-first-servlet)
5. [Servlet Mapping](#5-servlet-mapping)
6. [Sending a Response to the Client](#6-sending-a-response-to-the-client)
7. [HTTP Methods: doGet and doPost](#7-http-methods-doget-and-dopost)
8. [What Is MVC?](#8-what-is-mvc)
9. [Creating a Spring Boot Web Project](#9-creating-a-spring-boot-web-project)
10. [Creating a Controller](#10-creating-a-controller)
11. [Showing a Page (JSP) from a Controller](#11-showing-a-page-jsp-from-a-controller)
12. [Sending Data to a Controller](#12-sending-data-to-a-controller)
13. [Accepting Data the Servlet Way](#13-accepting-data-the-servlet-way)
14. [Sending Data to the Result Page with HttpSession](#14-sending-data-to-the-result-page-with-httpsession)
15. [Simplifying with @RequestParam](#15-simplifying-with-requestparam)
16. [Using the Model Object](#16-using-the-model-object)
17. [View Resolver: Prefix and Suffix](#17-view-resolver-prefix-and-suffix)
18. [ModelAndView](#18-modelandview)
19. [@ModelAttribute](#19-modelattribute)
20. [Using Thymeleaf Instead of JSP](#20-using-thymeleaf-instead-of-jsp)
21. [Quick Summary](#21-quick-summary)

---

## 1. Why We Build Web Applications

- Almost every mobile app also has a web application behind it.
- The **client** can be a browser, a mobile app, or even another server.
- The **server** does the real work: it receives a request, processes it, and sends back a response.

**Static vs dynamic content**

| Type | Example | Built with |
|------|---------|-----------|
| Static | Same page for every user | HTML + CSS |
| Dynamic | Different data for every user (profile, scores, orders) | Backend programming (like Java) |

Today, most modern projects use **Spring in the backend** and **React/Angular in the frontend**. The backend sends only **data (JSON)**. In this guide, we also return full pages from the server, so you understand the complete MVC flow.

**Basic flow**

```
Client (Browser / Mobile)
        |
        |  1. Request
        v
     Server (Java)
        |  2. Process (maybe talk to database)
        |
        |  3. Response (data or page)
        v
Client (Browser / Mobile)
```

---

## 2. What Is a Servlet?

A **servlet** is a Java server component that:

1. Accepts a request from the client.
2. Processes it.
3. Sends a response back.

**Servlet container (web container)**

A normal Java program runs on the JVM. A servlet needs more features (receiving requests from the internet, sending responses). So it must run inside a special container called a **servlet container**.

- The most popular lightweight option is **Apache Tomcat**.

**Why learn servlets if we use Spring?**

- We do **not** build new projects directly with servlets today.
- But **Spring Web / Spring MVC uses servlets behind the scenes**.
- Knowing servlets helps you understand what Spring is doing for you.

---

## 3. Creating a Servlet Project (Embedded Tomcat)

### External vs Embedded Tomcat

| | External Tomcat | Embedded Tomcat |
|---|---|---|
| How it works | You install Tomcat separately and put your `.war` file in its `webapps` folder | Tomcat is inside your project as a library |
| Start/stop | `startup.sh` / `shutdown.sh` in Tomcat's `bin` folder | Just run your `main` method |
| Configuration | More features, more setup | Less setup |

- **WAR** = Web Archive (the package used for web apps on Tomcat).
- **JAR** = Java Archive (normal packaging; can also run web apps when Tomcat is embedded).

We will use **embedded Tomcat** because our real goal is Spring, not servlets.

### Create the Maven project

- Create a Maven project (for example `ServletEx`) with the quickstart archetype, Java 17.
- Add two dependencies in `pom.xml`:

```xml
<!-- Servlet API (not part of the JDK) -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.4</version>
</dependency>

<!-- Embedded Tomcat -->
<dependency>
    <groupId>org.apache.tomcat.embed</groupId>
    <artifactId>tomcat-embed-core</artifactId>
    <version>8.5.96</version>
</dependency>
```

**Why these versions?**

- Servlet API `4.0.4` and Tomcat `8.5.x` work well together.
- Newer versions use the `jakarta.servlet` package (after 2018). The idea is the same.
- Any older version is fine here because we only want to understand the concept.

Reload Maven after adding the dependencies.

---

## 4. Writing and Running Your First Servlet

### Step 1: Create a servlet class

A servlet is just a class that **extends `HttpServlet`**. This gives it the power to handle requests and responses.

```java
public class HelloServlet extends HttpServlet {

    public void service(HttpServletRequest req, HttpServletResponse res) {
        System.out.println("In Service");
    }
}
```

- `service()` runs **every time a request comes in**.
- `HttpServletRequest` holds the data **coming from** the client.
- `HttpServletResponse` is used to send data **back to** the client.

> Naming tip: end the class name with `Servlet` so other developers know what it is.

### Step 2: Start Tomcat from `main`

Running only `main` with "Hello World" will not run the servlet. A servlet runs only when a **request from a browser** reaches it. So we must start Tomcat.

```java
Tomcat tomcat = new Tomcat();
tomcat.start();                 // starts Tomcat
tomcat.getServer().await();     // keeps the server running
```

Important points:

- `start()` may throw `LifecycleException`, so add it to the method signature (`throws LifecycleException`).
- Without `await()`, the program starts Tomcat and then **ends immediately**. A server must keep running, so we call `await()` to make it wait for requests.
- Default port is **8080**.

After this, the browser at `localhost:8080` stops saying "cannot reach", but Tomcat still does not know **which servlet** to call. That is the job of **mapping**.

---

## 5. Servlet Mapping

Mapping connects a **URL** (like `/hello`) to a **servlet**.

### Ways to do mapping

| Way | Where | Used when |
|-----|-------|-----------|
| `web.xml` | XML file | Old way, external Tomcat |
| `@WebServlet("/hello")` | Annotation on servlet class | External Tomcat |
| Manual code | In `main` method | **Embedded Tomcat** (our case) |

### Mapping with embedded Tomcat

```java
public class App {
    public static void main(String[] args) throws LifecycleException {

        Tomcat tomcat = new Tomcat();
        tomcat.setPort(8081);         // optional: change the default port
        tomcat.getConnector();        // needed in some Tomcat versions to create the connector

        // 1. Get the context (default app, no custom directory)
        Context context = tomcat.addContext("", null);

        // 2. Register the servlet with a name
        Tomcat.addServlet(context, "HelloServlet", new HelloServlet());

        // 3. Map the URL to the servlet NAME
        context.addServletMappingDecoded("/hello", "HelloServlet");

        tomcat.start();
        tomcat.getServer().await();
    }
}
```

**Explanation**

- `addContext("", null)` → `""` means the default application; `null` means we do not need a separate directory structure.
- `Tomcat.addServlet(context, name, servletObject)` → gives the servlet a **name** and registers it.
- `addServletMappingDecoded("/hello", name)` → whenever someone requests `/hello`, call the servlet with this name.
- The **servlet name** can be anything (e.g. `h1`), but it must be the same in both calls.
- `setPort(8081)` is useful if port 8080 is already used by another service.

Now open `http://localhost:8081/hello` and the console prints `In Service`. The page is blank because we have not sent anything back yet.

---

## 6. Sending a Response to the Client

By default the response is an **empty page**. We use the response object to write data on it.

```java
public void service(HttpServletRequest req, HttpServletResponse res) throws IOException {
    res.setContentType("text/html");        // tell the browser we are sending HTML
    PrintWriter out = res.getWriter();      // "pen" to write on the response "paper"
    out.println("<h2>Hello World</h2>");
}
```

**Explanation**

- `getWriter()` gives a `PrintWriter`. Think of the response as a paper and the writer as a pen.
- `out.println()` is like `System.out.println()`, but it writes to the **response** (the browser) and **not** the console.
- `setContentType("text/html")` is important. Without it, the browser shows the HTML tags as plain text. With it, the browser understands the content is HTML and displays it properly.
- `getWriter()` can throw `IOException`, so we add `throws IOException`.

**Problem with this approach**

Here one servlet is doing three things:

1. Accepting the request
2. Processing the data
3. Creating the HTML page

Writing hundreds of HTML lines inside Java code is hard to read and hard to debug. That is why we use **MVC** (explained later).

---

## 7. HTTP Methods: doGet and doPost

A browser can send different types of requests:

| Method | Purpose |
|--------|---------|
| **GET** | Get data from the server |
| **POST** | Send (create) data to the server |
| **PUT** | Update data on the server |
| **DELETE** | Delete data on the server |

- Typing a URL in the browser always sends a **GET** request.
- `service()` handles **all** types of requests.
- It is better to use specific methods:

```java
@Override
protected void doGet(HttpServletRequest req, HttpServletResponse res) throws IOException {
    res.setContentType("text/html");
    res.getWriter().println("<h2>Hello World</h2>");
}
```

- `doGet()` → handles GET requests
- `doPost()` → handles POST requests (for example, form submit)

---

## 8. What Is MVC?

### The problem

- Servlets are good at accepting requests.
- But creating full HTML pages inside Java code becomes messy.

### The solution: separate the work

**MVC = Model + View + Controller.** This pattern is used in web applications in general, not only in Java.

| Part | Job | Java technology |
|------|-----|-----------------|
| **Model** | Holds the data (object) | Plain Java class (POJO) |
| **View** | The page the user sees | JSP, Thymeleaf, FreeMarker, Velocity... |
| **Controller** | Accepts request, processes it, decides which view to show | Servlet (or Spring Controller) |

> **POJO** = Plain Old Java Object. A simple class with some properties, such as `class Student { ... }`.

### MVC flow

```
 Client
   |  1. Request (e.g. "get student with ID 101")
   v
Controller  ---- 2. talks to database, gets data ---->  Model (object with data)
   |
   |  3. sends Model object to the View
   v
  View  (fills the page with model data)
   |
   |  4. Final HTML page
   v
 Client
```

### How JSP runs on Tomcat

- **JSP (Java Server Pages)** is an HTML page where you can also write Java code.
- Tomcat only runs servlets. So behind the scenes, **every JSP is converted into a servlet**.
- As a developer, you only write HTML + a little Java.

---

## 9. Creating a Spring Boot Web Project

Spring has two ways to build web apps:

1. **Spring MVC** (normal Spring, needs more configuration)
2. **Spring Boot** (less configuration, much easier)

We start with Spring Boot.

### Create the project from [start.spring.io](https://start.spring.io)

| Setting | Value |
|---------|-------|
| Project | Maven |
| Language | Java |
| Spring Boot | 3.2 (or latest stable) |
| Group | `com.telusko` |
| Artifact | `springboot-web1` (any name) |
| Packaging | Jar |
| Java | 21 (or your version) |
| Dependency | **Spring Web** |

**Notes**

- **Spring Web** = traditional web apps and REST APIs (uses servlets).
- **Spring Reactive Web (WebFlux)** = reactive programming (we are not using it).
- Spring Initializr says: *"Uses Apache Tomcat as the default embedded container."*
- Because Tomcat is **already inside** the project, we can use **Jar** packaging and just run the app.

### Check `pom.xml`

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

This single starter brings embedded Tomcat and all web libraries.

### Run it

- Run the main class. The console shows that Tomcat started on port **8080**.
- Open `http://localhost:8080`. You see **404**. The server is running, but we have no page or controller for `/` yet.

---

## 10. Creating a Controller

In plain servlets, we had to extend `HttpServlet`. In Spring, we only create a **normal class** and mark it with `@Controller`.

```java
@Controller
public class HomeController {

}
```

- `@Controller` is a **stereotype annotation**. It tells Spring: "This class handles web requests."
- Behind the scenes, Spring converts it to servlet-based work (using `DispatcherServlet`). You do **not** write servlets yourself.
- You can create **many controllers** (for example `UserController`, `ProductController`, `OrderController`) and group related requests together.

A controller needs **methods**. Each method handles one kind of request.

---

## 11. Showing a Page (JSP) from a Controller

### Step 1: Create the JSP page

Spring Boot looks for JSP files inside `src/main/webapp`. Create this folder, then add `index.jsp`:

```jsp
<%@ page language="java" %>
<html>
<body>
    <h2>Hello World</h2>
</body>
</html>
```

- `<%@ page language="java" %>` tells the server that this page may contain Java code.

### Step 2: Add a controller method

```java
@Controller
public class HomeController {

    @RequestMapping("/")
    public String home() {
        System.out.println("home method called");
        return "index.jsp";
    }
}
```

**Explanation**

- The method returns a **String**. Spring treats this String as the **name of the view** to show.
- `@RequestMapping("/")` maps the URL `/` (home page) to this method.
  - Without a mapping, Spring does not know which method to call, and the method never runs.
  - To map another URL, use `@RequestMapping("/student")` and so on.
- Other mapping annotations also exist: `@GetMapping`, `@PostMapping`, etc.

### Step 3: Add the JSP support dependency

If you run the app now, the browser **downloads** a file instead of showing the page. The reason: **Spring Boot does not support JSP by default**. Tomcat needs help to convert JSP into servlets.

Add **Tomcat Jasper** (the JSP engine) in `pom.xml`:

```xml
<dependency>
    <groupId>org.apache.tomcat.embed</groupId>
    <artifactId>tomcat-embed-jasper</artifactId>
</dependency>
```

> Use the same version as the Tomcat that your Spring Boot version uses. When your project has the Spring Boot parent, the version is usually managed for you.

Reload Maven, restart, and open `http://localhost:8080`. You now see the page.

> Reminder: JSP is not used in modern real projects. Real projects use a React/Angular frontend and return only data. We use JSP here only to learn how MVC works.

---

## 12. Sending Data to a Controller

We want the client to send data and the server to do some work. A simple example is **adding two numbers**.

### The form (`index.jsp`)

```html
<form action="add">
    Enter first number:  <input type="text" name="num1"><br>
    Enter second number: <input type="text" name="num2"><br>
    <input type="submit">
</form>
```

Important points:

- `action="add"` → the form sends a request to the `/add` URL.
- The `name` attributes (`num1`, `num2`) become **parameter names** in the request.
- A form submit (default GET) puts the values in the URL:

```
http://localhost:8080/add?num1=6&num2=7
```

If you click submit now, you get **404**, because no controller handles `/add`.

---

## 13. Accepting Data the Servlet Way

Spring lets you put **many request mappings in one controller**. Add a new method to `HomeController`:

```java
@RequestMapping("/add")
public String add(HttpServletRequest req) {
    int num1 = Integer.parseInt(req.getParameter("num1"));
    int num2 = Integer.parseInt(req.getParameter("num2"));

    int result = num1 + num2;
    System.out.println(result);

    return "result.jsp";
}
```

Create `result.jsp` (a simple page, for now it just says "Result is").

**Explanation**

- `HttpServletRequest req` → you just ask for it, and **Spring gives you the object**.
- `req.getParameter("num1")` → reads the value sent by the client. It always returns a **String**, so we convert it using `Integer.parseInt()`.
- The method name (`add`) can be anything. What matters is the `@RequestMapping` URL.
- Who finds `result.jsp` and shows it? The **`DispatcherServlet`**. It receives all requests, finds the correct controller method, and then finds the returned view.

At this point the result prints only in the **console**. We want it on the page.

> Tip: When something does not work, test **step by step**. Print a message like `"in add"` first to confirm the method is called.

---

## 14. Sending Data to the Result Page with HttpSession

The `/add` request and the `result.jsp` page are two different things. We need a way to pass data between them.

Options include: URL parameters, **session**, or (better) the Spring **Model**. First, the servlet way with a session:

```java
@RequestMapping("/add")
public String add(HttpServletRequest req, HttpSession session) {
    int num1 = Integer.parseInt(req.getParameter("num1"));
    int num2 = Integer.parseInt(req.getParameter("num2"));
    int result = num1 + num2;

    session.setAttribute("result", result);   // name, value
    return "result.jsp";
}
```

- `HttpSession` is injected by Spring, just like `HttpServletRequest`.
- `setAttribute(name, value)` stores the data in the session.

### Reading the data in the JSP

**Way 1: Java code (scriptlet expression)**

```jsp
Result is <%= session.getAttribute("result") %>
```

- `<% ... %>` is used to write Java code in JSP.
- `<%= ... %>` **prints** the value on the page (don't forget the `=`).
- `session` and `request` are **built-in objects** in JSP. You do not need to create them.

**Way 2: Expression Language (EL / JSTL style)**

```jsp
Result is ${result}
```

- `${result}` looks for `result` in the session/request and prints it.

This works, but it is long. Spring can make it simpler.

---

## 15. Simplifying with @RequestParam

We can remove `HttpServletRequest` and let Spring **directly give us the values** as method parameters.

### Same variable names

If the parameter names in the URL match the Java variable names, it works automatically:

```java
@RequestMapping("/add")
public String add(int num1, int num2, HttpSession session) {
    int result = num1 + num2;
    session.setAttribute("result", result);
    return "result.jsp";
}
```

- Spring reads `num1` and `num2` from the URL.
- Spring also **converts the String to int** for you. No `Integer.parseInt()` needed.

### Different variable names

If the names do **not** match, you get a **500 error** (Spring cannot find the value). Use `@RequestParam` to tell Spring which request parameter to use:

```java
@RequestMapping("/add")
public String add(@RequestParam("num1") int i, @RequestParam("num2") int j, HttpSession session) {
    int result = i + j;
    session.setAttribute("result", result);
    return "result.jsp";
}
```

- `@RequestParam("num1")` → take the request parameter named `num1` and put it in variable `i`.
- If the names are the same, you can skip the name: `@RequestParam int num1`.
- It is a good habit to write `@RequestParam` anyway, because it makes the code clear.

---

## 16. Using the Model Object

Next, we remove `HttpSession`. In MVC, data between the **Controller** and the **View** travels inside a **Model**.

```java
@RequestMapping("/add")
public String add(@RequestParam("num1") int num1,
                  @RequestParam("num2") int num2,
                  Model model) {

    int result = num1 + num2;
    model.addAttribute("result", result);   // name, value
    return "result.jsp";
}
```

**Explanation**

- `Model` is an interface from `org.springframework.ui`. Spring injects an object for you.
- `addAttribute(name, value)` adds data. You can add **many** attributes.
- The view reads it with `${result}`. The JSP page does not change.

Now we have removed both `HttpServletRequest` and `HttpSession`. This is the Spring way.

---

## 17. View Resolver: Prefix and Suffix

### The problem

Writing `"result.jsp"` in every controller has issues:

- If you later move from JSP to Thymeleaf, you must change **every** controller.
- You may want to keep views in a separate folder (for example `views`).

Better: return only the **view name**, like `"result"`.

### The solution: ViewResolver

Spring has a **view resolver** component. It converts a returned name (`"result"`) into a real file location. But it needs to know:

1. **Where** are the files? → **prefix**
2. **What** is the file extension? → **suffix**

Set these in `src/main/resources/application.properties`:

```properties
spring.mvc.view.prefix=/views/
spring.mvc.view.suffix=.jsp
```

With these settings:

```
return "result";   →   /views/result.jsp
return "index";    →   /views/index.jsp
```

**Steps**

1. Create a folder `views` inside `src/main/webapp`.
2. Move `index.jsp` and `result.jsp` into it.
3. Change the controller to return `"index"` and `"result"` (no `.jsp`).

> You don't need to remember every property name. Search for **"Spring common application properties"** in the official docs, or use search/AI tools.

### Where do static files go?

JSP files go in `webapp/views`. **Static files** (CSS, images) should **not** go inside `views`. Put them either in:

- `src/main/resources/static` (recommended, keeps static content in one place), or
- `src/main/webapp`

---

## 18. ModelAndView

`Model` carries only data, and you also return the view name separately. `ModelAndView` combines **both in one object**.

```java
@RequestMapping("/add")
public ModelAndView add(@RequestParam("num1") int num1,
                        @RequestParam("num2") int num2) {

    ModelAndView mv = new ModelAndView();
    int result = num1 + num2;

    mv.addObject("result", result);   // data
    mv.setViewName("result");         // view name

    return mv;
}
```

**Explanation**

- `addObject(name, value)` → adds data (you can add many).
- `setViewName("result")` → sets which view to show. If you forget this, you get a **404**.
- The return type is `ModelAndView`. The view resolver receives **one object** with both the data and the view.

### Model vs ModelAndView

| | `Model` | `ModelAndView` |
|---|---------|----------------|
| Carries data | Yes | Yes |
| Carries view name | No (return a `String`) | Yes |
| Return type | `String` | `ModelAndView` |

You can use either one. Choose what you prefer.

---

## 19. @ModelAttribute

### The need

Imagine you want to send **object-like data** (an entity), not just numbers. For example, an `Alien` (a programmer) with an `id` and a `name`.

### Step 1: Create the model class (POJO)

```java
public class Alien {
    private int aid;
    private String aname;

    // getters and setters
    public int getAid() { return aid; }
    public void setAid(int aid) { this.aid = aid; }
    public String getAname() { return aname; }
    public void setAname(String aname) { this.aname = aname; }

    @Override
    public String toString() {
        return "Alien [aid=" + aid + ", aname=" + aname + "]";
    }
}
```

> Normally this class goes in a separate `model` package. Here it is shown simply.

### Step 2: The form sends `aid` and `aname`

```html
<form action="addAlien">
    Enter ID:   <input type="text" name="aid"><br>
    Enter name: <input type="text" name="aname"><br>
    <input type="submit">
</form>
```

### Step 3: The long way (one by one)

```java
@RequestMapping("/addAlien")
public String addAlien(@RequestParam("aid") int aid,
                       @RequestParam("aname") String aname,
                       Model m) {
    Alien alien = new Alien();
    alien.setAid(aid);
    alien.setAname(aname);

    m.addAttribute("alien", alien);
    return "result";
}
```

This works, but imagine a class with **10 fields**. You would need 10 `@RequestParam` parameters. That is too much code.

### Step 4: The short way with an object

```java
@RequestMapping("/addAlien")
public String addAlien(Alien alien) {
    return "result";
}
```

- Spring **creates the `Alien` object** for you.
- Spring matches request parameter names (`aid`, `aname`) with the fields of the class and **fills the values**.
- The object is automatically sent to the view under the name `alien`.

### What does @ModelAttribute do?

It is the annotation that does this work behind the scenes:

```java
public String addAlien(@ModelAttribute("alien1") Alien alien) {
    return "result";
}
```

- **It is optional** when the name is the same as the class name (in lowercase: `Alien` → `alien`). That is why you usually do not see it.
- Use it when you want a **different name** in the view (for example `alien1`). The view must then use `${alien1}`.

### @ModelAttribute on a method

You can also put `@ModelAttribute` on a **method**. This is useful for values that are **common to many requests**.

```java
@ModelAttribute("course")
public String courseName() {
    return "Java";     // could come from a database in a real project
}
```

- The returned value is added to the model under the name `course`.
- Spring calls this method before the request-handling methods in the same controller.
- In the view you can use `${course}`:

```jsp
<h2>Welcome to Telusko</h2>
<p>${alien}</p>
<p>Welcome to the ${course} world</p>
```

If you do not set `course` anywhere, the page prints an empty value.

---

## 20. Using Thymeleaf Instead of JSP

JSP is old and is not directly supported by Spring Boot (that is why we needed Jasper). **Thymeleaf** is a modern **server-side template engine** and is the one Spring promotes. It is just another **view technology**. The controller code stays almost the same.

### Differences at a glance

| | JSP | Thymeleaf |
|---|-----|-----------|
| File type | `.jsp` | `.html` |
| Folder | `src/main/webapp/views` | `src/main/resources/templates` |
| Needs prefix/suffix in properties | Yes | **No** (defaults work) |
| Extra dependency | `tomcat-embed-jasper` | `spring-boot-starter-thymeleaf` |

### Steps to convert the project

**1. Update `pom.xml`**

Remove Tomcat Jasper (it was only for JSP) and add Thymeleaf:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

Reload Maven.

**2. Remove the prefix and suffix**

Delete these lines from `application.properties`:

```properties
spring.mvc.view.prefix=/views/
spring.mvc.view.suffix=.jsp
```

Once Thymeleaf is on the classpath, Spring Boot automatically looks for **`.html` files inside `resources/templates`**.

**3. Move and rename the pages**

- Create the folder `src/main/resources/templates`.
- Move the pages there and rename them: `index.jsp` → `index.html`, `result.jsp` → `result.html`.
- Remove the `<%@ page language="java" %>` line. This is a normal HTML template now.

**4. The controller stays the same**

```java
@RequestMapping("/")
public String home() {
    return "index";       // finds templates/index.html
}
```

**5. Use Thymeleaf syntax in the page**

If you keep the JSP syntax `${alien}`, the page prints it as plain text. You must use Thymeleaf attributes.

First, add the Thymeleaf namespace to the `<html>` tag:

```html
<html xmlns:th="http://www.thymeleaf.org">
```

Then use `th:text` to put dynamic data in a tag:

```html
<body>
    <h2>Welcome to Telusko</h2>

    <p th:text="${alien}">greeting</p>

    <p th:text="'Welcome to ' + ${course} + ' World'">greeting</p>
</body>
```

**Explanation**

- `th:text="${alien}"` → replaces the tag's text with the value from the model.
- The text inside the tag (`greeting`) is just a **fallback**. It is shown only if the page is opened without the server.
- To join normal text with a value, use quotes and `+`: `'Welcome to ' + ${course} + ' World'`.
- The model data from the controller (`Model`, `ModelAndView`, `@ModelAttribute`) works **without any change**.

---

## 21. Quick Summary

### Concepts

| Concept | Meaning |
|---------|---------|
| Servlet | Java class that handles web requests and responses |
| Servlet container | Runs servlets (for example Tomcat) |
| Embedded Tomcat | Tomcat inside your project, so you can just run it |
| MVC | Model (data) + View (page) + Controller (logic) |
| POJO | Simple Java class used as a model |
| DispatcherServlet | Spring's front servlet that sends each request to the right controller |
| ViewResolver | Converts a returned view name into a real page |

### Annotations and classes

| Item | Use |
|------|-----|
| `@Controller` | Marks a class as a web controller |
| `@RequestMapping("/url")` | Maps a URL to a method |
| `@RequestParam` | Gets a single request parameter |
| `Model` | Sends data from controller to view |
| `ModelAndView` | Sends data **and** view name together |
| `@ModelAttribute` (parameter) | Binds request data to an object (optional if names match) |
| `@ModelAttribute` (method) | Adds common data to the model for the controller's views |

### Final request flow in Spring MVC

```
Browser
  |  GET /addAlien?aid=101&aname=Navin
  v
DispatcherServlet
  |  finds the matching controller method
  v
HomeController.addAlien(Alien alien)
  |  Spring creates Alien and fills the values
  |  returns view name "result"
  v
ViewResolver  --> finds the page (result.jsp or templates/result.html)
  |
  v
View fills the page using the model data
  |
  v
Browser shows the final page
```

### Handy `application.properties` (JSP only)

```properties
spring.mvc.view.prefix=/views/
spring.mvc.view.suffix=.jsp
```

(Not needed with Thymeleaf.)