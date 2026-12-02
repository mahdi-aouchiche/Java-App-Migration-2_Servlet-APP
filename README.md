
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
   git clone https://github.com.git
   ```
2. Configure your MySQL database (`3306`) using the provided schema script.
3. Deploy the Maven project as a `.war` on **Apache Tomcat**.
4. Access `http://localhost:8080/Java-App-Migration-2_Servlet-APP/` and sign in (`Admin` / `123`).

---

### Migration Series Roadmap
* **Part 1:** [JDBC APP](https://github.com) (Console / JDBC)
* **Part 2:** [Servlet APP](https://github.com) (Java Servlets)
* **Part 3:** [JSP APP](https://github.com) (JavaServer Pages)
* **Part 4:** [Hibernate APP](https://github.com) (Hibernate ORM)
* **Part 5:** [Spring XML Configuration APP](https://github.com) (Spring IoC XML)
* **Part 6:** [Spring Annotation Configuration APP](https://github.com) (Spring Annotations)
* **Part 7:** [Spring MVC APP](https://github.com) (Spring MVC)
* **Part 8:** [Spring Boot Security with OAuth 2.0 APP](https://github.com) (Spring Boot 3 / OAuth 2.0)

