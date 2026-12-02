
# Java App Migration: Part 2 - SERVLET APP

Author: Mahdi Aouchiche ([GitHub Repository](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP))

## Overview
This project outlines the migration of an Employee Management System from a console-based application into a dynamic **Java Web Application** utilizing **Java Servlets, JDBC, MySQL, and Apache Tomcat**. Default login credentials are `Admin` / `123`.

---

### Architectural Migration Summary
The application transitions from a local terminal/JVM runtime to an HTTP request-response architecture hosted on a servlet container:
* **UI & Routing:** Moves from `Scanner`-based terminal prompts and `while`/`switch` menus to browser-based HTML/Bootstrap interfaces managed via `@WebServlet` classes.
* **Request Handling:** Replaces synchronous line parsing with `doGet()` and `doPost()` methods handling HTTP parameters and `HttpSession` tracking.
* **Data Layer:** Adapts the existing raw JDBC implementation to multi-request web contexts.

---

### Key Steps
1. **Configuration (`pom.xml`):** Updated packaging to `WAR` and added Jakarta/Java Servlet dependencies.
2. **Servlets:** Implemented controller servlets for authentication, CRUD operations, and view generation via `PrintWriter` and redirects.
3. **Security:** Added session validation and logout handling (`session.invalidate()`).

---

### Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP.git
   ```
2. Configure your MySQL database (`3306`) using the provided schema script.
3. Deploy the Maven project as a `.war` on **Apache Tomcat**.
4. Access `http://localhost:8080/Java-App-Migration-2_Servlet-APP/` and sign in (`Admin` / `123`).

---

### Migration Series Roadmap
* **Part 1:** [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) (Console / JDBC)
* **Part 2:** [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) (Java Servlets)
* **Part 3:** [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) (JavaServer Pages)
* **Part 4:** [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) (Hibernate ORM)
* **Part 5:** [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) (Spring IoC XML)
* **Part 6:** [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) (Spring Annotations)
* **Part 7:** [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) (Spring MVC)
* **Part 8:** [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) (Spring Boot 3 / OAuth 2.0)

---

### Java App Migration Series (Complete Roadmap)

Follow the step-by-step evolution of this Employee Management System from a standalone console application to a modern, OAuth 2.0-secured Spring Boot application:

| Part | Repository | Core Architecture & Tech Stack |
|:---|:---|:---|
| **Part 1** | [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) | Console application using Core Java, raw JDBC, SQL, and MySQL. |
| **Part 2** | **[Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP)** | **Web application introducing a browser UI with Java Servlets and JDBC.** |
| **Part 3** | [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) | Separating presentation views from Servlet controllers using JavaServer Pages (JSP). |
| **Part 4** | [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) | Replacing raw SQL with Hibernate ORM, HQL, many-to-many mapping, and 2nd-level caching. |
| **Part 5** | [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) | Introducing Spring IoC and Dependency Injection via XML configuration (`applicationContext.xml`). |
| **Part 6** | [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) | Migrating Spring IoC from XML to Java annotations (`@Configuration`, `@Bean`, `@Service`, `@Repository`). |
| **Part 7** | [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) | Refactoring Servlets into `@Controller` classes with `DispatcherServlet`, JSTL, and Expression Language (EL). |
| **Part 8** | [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) | Migrating to Spring Boot 3 with embedded Tomcat, JPA `EntityManager`, and Spring Security OAuth 2.0 (GitHub, Facebook, Google). |