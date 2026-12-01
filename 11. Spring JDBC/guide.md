# Spring JDBC with JdbcTemplate (H2 and PostgreSQL)

## 1. Why Do We Need Spring JDBC?

Almost every application needs a database. Even a small app must store data somewhere. To connect Java with a database, we use **JDBC**.

But plain JDBC has problems. You must write many steps by yourself:

1. Load the driver
2. Open the connection
3. Create the statement
4. Run the query
5. Process the result
6. Close the connection

This takes time and it is easy to make mistakes (for example, forgetting to close a connection).

**Spring JDBC** solves this. Spring does the boring steps for you. You only write the SQL and handle the data.

### Plain JDBC vs Spring JDBC

| Task | Plain JDBC | Spring JDBC |
|------|-----------|-------------|
| Load driver | You do it | Spring does it |
| Open / close connection | You do it | Spring does it |
| Create statement | You do it | Spring does it |
| Run query | You do it | You call one method on `JdbcTemplate` |
| Handle connections | New connection each time | Connection pool (reuses connections) |

---

## 2. Important Parts of Spring JDBC

### 2.1 JdbcTemplate

`JdbcTemplate` is the main class. It helps you to:

- Connect to the database
- Run queries
- Process data
- Get the output

### 2.2 DataSource and Connection Pooling

Normally, every request creates a new connection. This is slow and wasteful.

A **DataSource** keeps a few connections ready. When a request comes, it gives one of the ready connections. After the work is done, the connection goes back to the pool and can be used again. This is called **connection pooling**.

You do not download any extra library for this. Spring Boot gives you a pool called **HikariCP** by default.

```mermaid
flowchart LR
    A[Your Code] --> B[JdbcTemplate]
    B --> C[DataSource + Hikari Pool]
    C --> D[JDBC Driver]
    D --> E[(Database)]
```

### 2.3 JDBC Driver

Java (JDK) only has the JDBC **standard** (interfaces). The real implementation comes from the database company. This is called the **driver**.

Each database needs its own driver: PostgreSQL, MySQL, Oracle, H2, MS SQL, and so on.

---

## 3. What is H2 Database?

**H2** is a small, light database written in Java (about 2 MB).

- It is an **in-memory** database by default.
- When you stop the application, **all data is lost**.
- When you add the H2 dependency, you also get its JDBC driver.
- Spring Boot gives you a default H2 setup, so you need **no configuration**.

H2 is very good for learning and testing.

---

## 4. Creating the Project

Go to **Spring Initializr** and choose:

| Field | Value |
|-------|-------|
| Project | Maven |
| Language | Java |
| Spring Boot | 3.2 (or latest) |
| Group | `com.telusko` |
| Artifact | `SpringJDBCExample` |
| Packaging | Jar |
| Java | 17 or 21 |

**Dependencies to add:**

1. **JDBC API** (this gives `spring-boot-starter-jdbc`)
2. **H2 Database**

Click **Generate**, unzip the project, and open it in your IDE.

In `pom.xml` you will see only two dependencies:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>

<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

> **Tip:** Always run a new project once before writing code. This confirms the project works.

---

## 5. What We Will Build

A small **Student Management** application:

- Add a student
- Get all students

The business logic is simple on purpose. Our goal is to learn Spring and JDBC.

### Project Layers

```mermaid
flowchart LR
    A[Main class - Client] --> B[StudentService]
    B --> C[StudentRepo]
    C --> D[JdbcTemplate]
    D --> E[(Database)]
```

- **Main class** acts as the client (this is not a web application).
- **Service layer** sits in between. It can hold extra logic (filtering, processing, logging).
- **Repository layer** talks to the database. Only this layer knows how data is stored.

---

## 6. Model Class: Student

A database **table** and a Java **class** are similar:

| Database | Java |
|----------|------|
| Table | Class |
| Column | Variable / property |
| Row | Object |

If you create 10 `Student` objects, it is like having 10 rows in the `student` table.

Our table has three columns: `rollno`, `name`, `marks`. So our class has three variables.

Create the class in a `model` package:

```java
package com.telusko.springjdbcexample.model;

import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@Component
@Scope("prototype")   // new object every time we ask for it
public class Student {

    private int rollNo;
    private String name;
    private int marks;

    // getters and setters for all three variables

    // toString() so we can print the object
    @Override
    public String toString() {
        return "Student{rollNo=" + rollNo + ", name='" + name + "', marks=" + marks + "}";
    }
}
```

**Explanation:**

- `@Component` lets Spring manage this object.
- `@Scope("prototype")` is important. By default, Spring beans are **singleton** (only one object). We want **many students**, so we use **prototype** (a new object each time).
- `toString()` helps us to print the student in a readable way.

> **Common mistake:** If you misspell the scope name (for example `"prototye"`), the application fails with *"No scope registered for scope name..."*. Always check the spelling.

---

## 7. Service Layer

Create `StudentService` in a `service` package.

```java
package com.telusko.springjdbcexample.service;

@Service
public class StudentService {

    @Autowired
    private StudentRepo repo;

    public StudentRepo getRepo() { return repo; }
    public void setRepo(StudentRepo repo) { this.repo = repo; }

    public void addStudent(Student s) {
        repo.save(s);
    }

    public List<Student> getStudents() {
        return repo.findAll();
    }
}
```

**Explanation:**

- `@Service` marks this as a service class.
- `@Autowired` asks Spring to give us the `StudentRepo` object.
- The service does not know **how** or **where** data is saved. It only says: "Repo, please save this."
- We use method names `save` and `findAll`. These are the same names used later in Spring Data JPA, so they are easy to remember.

---

## 8. Repository Layer and JdbcTemplate

Create `StudentRepo` in a `repo` package (you can also call it `dao`).

```java
package com.telusko.springjdbcexample.repo;

@Repository
public class StudentRepo {

    @Autowired
    private JdbcTemplate jdbc;

    public JdbcTemplate getJdbc() { return jdbc; }
    public void setJdbc(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    public void save(Student s) {
        // code comes below
    }

    public List<Student> findAll() {
        // code comes below
        return null;
    }
}
```

- Use `@Repository` for classes that work with the database.
- `JdbcTemplate` is created by Spring. Behind the scenes it uses the `DataSource`. You only need `@Autowired`.

### 8.1 Saving data with `update()`

In JDBC, there are two main kinds of operations:

| Operation | Used for | JdbcTemplate method |
|-----------|----------|---------------------|
| `executeUpdate` | INSERT, UPDATE, DELETE | `update()` |
| `executeQuery` | SELECT | `query()` |

`JdbcTemplate` uses shorter names: `update()` and `query()`.

```java
public void save(Student s) {
    String sql = "insert into student (rollno, name, marks) values (?, ?, ?)";

    int rows = jdbc.update(sql, s.getRollNo(), s.getName(), s.getMarks());

    System.out.println(rows + " affected");
}
```

**Explanation:**

- `?` is a placeholder (just like in `PreparedStatement`).
- After the SQL, we pass the real values in the **same order** as the question marks:
  1. first `?` → roll number
  2. second `?` → name
  3. third `?` → marks
- `update()` returns an `int`: the **number of rows affected**.
  - `1` means data was added.
  - `0` means nothing changed.

> **Anti-pattern:** Mixing the order of values. If your SQL says `(rollno, name, marks)`, your values must also be roll number, name, marks.

---

## 9. Creating the Table: `schema.sql` and `data.sql`

If you run the code now, you get this error:

```
Table "STUDENT" not found
```

H2 gives us a database, but **no table**. We must create it.

For H2 (embedded database), Spring Boot reads two files from the `src/main/resources` folder:

| File | Purpose |
|------|---------|
| `schema.sql` | Creates the tables |
| `data.sql` | Inserts the starting data |

### schema.sql

```sql
create table student (
    rollno int primary key,
    name varchar(50),
    marks int
);
```

### data.sql

```sql
insert into student (rollno, name, marks) values (101, 'Kiran', 79);
insert into student (rollno, name, marks) values (102, 'Harsh', 68);
insert into student (rollno, name, marks) values (103, 'Sobha', 82);
```

> **Important:** In SQL, use **single quotes** for text (`'Kiran'`). Double quotes cause a "column not found" error because SQL thinks it is a column name.

Now we have 3 students loaded at startup, and we add a 4th from our code (roll number 104).

---

## 10. Fetching Data with `query()` and `RowMapper`

To read data, use `jdbc.query()`. It needs two things:

1. The SQL query
2. A **RowMapper**

### What is RowMapper?

When you run a SELECT query in JDBC, you get a `ResultSet` with many rows. `RowMapper` is an interface that tells Spring **how to convert one row into one Java object**.

It has one method:

```java
T mapRow(ResultSet rs, int rowNum) throws SQLException
```

- `rs` → the result set, already pointing to the current row
- `rowNum` → current row number (we usually do not use it)
- Spring calls `mapRow` **once for every row**, and collects all returned objects in a `List`.

### Using an anonymous class

```java
public List<Student> findAll() {
    String sql = "select * from student";

    RowMapper<Student> mapper = new RowMapper<Student>() {
        @Override
        public Student mapRow(ResultSet rs, int rowNum) throws SQLException {
            Student s = new Student();
            s.setRollNo(rs.getInt("rollno"));
            s.setName(rs.getString("name"));
            s.setMarks(rs.getInt("marks"));
            return s;
        }
    };

    return jdbc.query(sql, mapper);
}
```

**Explanation:**

1. Create an empty `Student` object.
2. Read each column from the `ResultSet` using the column name (`getInt`, `getString`).
3. Put the values in the `Student` object and return it.
4. `jdbc.query()` returns a `List<Student>`.

### Using a Lambda expression (shorter)

`RowMapper` is a **functional interface** (only one method), so we can use a lambda:

```java
public List<Student> findAll() {
    String sql = "select * from student";

    return jdbc.query(sql, (rs, rowNum) -> {
        Student s = new Student();
        s.setRollNo(rs.getInt("rollno"));
        s.setName(rs.getString("name"));
        s.setMarks(rs.getInt("marks"));
        return s;
    });
}
```

Both versions do the same work. The lambda version is shorter.

---

## 11. Main Class

```java
@SpringBootApplication
public class SpringJdbcExampleApplication {

    public static void main(String[] args) {
        ApplicationContext context =
            SpringApplication.run(SpringJdbcExampleApplication.class, args);

        Student s = context.getBean(Student.class);
        s.setRollNo(104);
        s.setName("Navin");
        s.setMarks(78);

        StudentService service = context.getBean(StudentService.class);
        service.addStudent(s);

        List<Student> students = service.getStudents();
        System.out.println(students);
    }
}
```

**Output (example):**

```
1 affected
[Student{rollNo=101, name='Kiran', marks=79},
 Student{rollNo=102, name='Harsh', marks=68},
 Student{rollNo=103, name='Sobha', marks=82},
 Student{rollNo=104, name='Navin', marks=78}]
```

- `1 affected` → our insert worked.
- The list shows 3 students from `data.sql` and the 1 student we added.

---

## 12. Switching to PostgreSQL

H2 is an in-memory database. What if you want an external database like PostgreSQL or MySQL?

**The best part:** you do **not** change `StudentRepo`, `StudentService`, or the main class. Nowhere in them did we write anything specific to a database. Only **two things** change:

1. The dependency in `pom.xml`
2. The configuration in `application.properties`

### Step 1: Prepare the PostgreSQL database

Create a database (for example `telusko`) and run the same table query inside it:

```sql
create table student (
    rollno int primary key,
    name varchar(50),
    marks int
);

insert into student (rollno, name, marks) values (101, 'Kiran', 79);
insert into student (rollno, name, marks) values (102, 'Harsh', 75);
insert into student (rollno, name, marks) values (103, 'Sobha', 82);
```

Here Harsh has **75** marks (in H2 it was 68). This helps us check that the data really comes from PostgreSQL.

### Step 2: Change the dependency in `pom.xml`

Remove (or comment) the H2 dependency and add the PostgreSQL driver:

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

Reload the Maven changes. (You can also find this dependency on the Maven Repository website.)

> H2 gave us its driver by default. For PostgreSQL, we must add the driver ourselves.

### Step 3: What happens if we skip the configuration?

The app fails to start with this error:

```
Failed to determine a suitable driver class / URL for DataSource is not specified
```

H2 is embedded, so Spring knows how to connect to it. For an external database, Spring has no idea about the URL, user, or password. We must tell it.

### Step 4: Add properties in `application.properties`

There are a few ways to give configuration (XML, a `DataSource` bean, a configuration class). The easiest way is `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/telusko
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver
```

### Understanding each property

| Property | Meaning |
|----------|---------|
| `spring.datasource.url` | Address of the database |
| `spring.datasource.username` | Database user name |
| `spring.datasource.password` | Database password |
| `spring.datasource.driver-class-name` | Driver class of your database |

### Understanding the URL

```
jdbc:postgresql://localhost:5432/telusko
 │       │          │        │      │
 │       │          │        │      └── database name
 │       │          │        └───────── port number
 │       │          └────────────────── host (IP or localhost)
 │       └───────────────────────────── DBMS name
 └───────────────────────────────────── always starts with jdbc
```

### Changing DBMS: what to change

| Database | Default port | Driver class |
|----------|-------------|--------------|
| PostgreSQL | 5432 | `org.postgresql.Driver` |
| MySQL | 3306 | MySQL driver class |
| H2 | not needed (embedded) | not needed (default) |

### Step 5: Run again

Now the output shows Harsh with marks **75**. This proves the data comes from PostgreSQL, and the new student is also saved there.

> **Notes:**
> - `schema.sql` and `data.sql` are for the embedded H2 database. With PostgreSQL we created the table ourselves, so these files are not used. Keeping them in the project is harmless.
> - The order of rows may be different in PostgreSQL. A plain `select *` does not guarantee order. Use `order by` if you need a fixed order.
> - Do not store real passwords in code or in Git. Use environment variables or a secrets tool in real projects.

---

## 13. Complete Flow

```mermaid
flowchart TD
    A[main: getBean Student] --> B[service.addStudent]
    B --> C[repo.save]
    C --> D[jdbc.update INSERT]
    D --> E[(Database)]
    A --> F[service.getStudents]
    F --> G[repo.findAll]
    G --> H[jdbc.query SELECT + RowMapper]
    H --> E
    H --> I[List of Student objects]
```

---

## 14. Quick Reference

| Concept | Summary |
|---------|---------|
| Spring JDBC | Removes the repeated JDBC steps (driver, connection, statement, closing) |
| `JdbcTemplate` | Main class to run SQL; auto-configured and injected with `@Autowired` |
| `DataSource` | Gives connections; Hikari pool reuses them |
| JDBC Driver | Database-specific implementation of JDBC |
| H2 | In-memory database; zero config; data lost on stop |
| `update(sql, values...)` | INSERT / UPDATE / DELETE; returns affected rows |
| `query(sql, rowMapper)` | SELECT; returns a `List` |
| `RowMapper` | Converts one `ResultSet` row into one object |
| `schema.sql` / `data.sql` | Create tables / insert data at startup (embedded DB) |
| `@Scope("prototype")` | New object each time |
| `@Service` / `@Repository` | Mark service and database layers |
| Switch database | Change `pom.xml` dependency + `application.properties` only |

### Anti-pattern Checklist

- Writing database-specific code in the service layer (keep it in the repo only)
- Using double quotes for text in SQL (use single quotes)
- Wrong order of values compared to `?` placeholders
- Forgetting `prototype` scope when you need many objects
- Not adding the datasource URL, username, password, and driver for an external database

---

## 15. Practice Questions

**Q1. Why is Spring JDBC better than plain JDBC?**
Spring handles loading the driver, opening and closing connections, and creating statements. You write less code and make fewer mistakes.

**Q2. What does `JdbcTemplate` do?**
It connects to the database, runs queries, processes data, and returns the output.

**Q3. What is the advantage of a DataSource with connection pooling?**
Connections are reused instead of created for every request. This is faster and uses fewer resources.

**Q4. Which dependencies do we need for a Spring JDBC + H2 project?**
`spring-boot-starter-jdbc` (JDBC API) and `h2`.

**Q5. Why do we get "Table STUDENT not found"?**
H2 creates a database but not your tables. Create the table with `schema.sql`.

**Q6. What does `jdbc.update()` return?**
The number of rows affected (an `int`).

**Q7. What is a `RowMapper`?**
A functional interface with the method `mapRow(ResultSet, int)`. It turns one row of the result set into one Java object.

**Q8. Why is `Student` given `prototype` scope?**
We need a new `Student` object each time. The default singleton scope gives only one object.

**Q9. Which files must change when we move from H2 to PostgreSQL?**
Only `pom.xml` (replace H2 with the PostgreSQL driver) and `application.properties` (URL, username, password, driver class name).

**Q10. Why do we not need to change the repository class when we change the database?**
The repository only uses `JdbcTemplate` and standard SQL. It has no database-specific code.