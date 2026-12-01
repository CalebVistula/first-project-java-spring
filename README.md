# First Spring Boot Web Application

**Author:** Mugisha Nkwaya Caleb  
**Student ID:** 77853  
**Group:** 5  
**Course:** Java Programming (Vistula University), Exercise 16, Task 1  
**Lecturer:** mgr inż. Dominik Bielecki

---

##  Description

This is my first web application built with the **Spring Boot** framework. It shows two ways a Spring controller can answer an HTTP request:

1. **Returning plain text directly** (`@ResponseBody`). The home page `/` returns a text message.
2. **Returning a rendered HTML view** (Thymeleaf). The `/greeting` page builds a personalised greeting from a request parameter and displays an image served from static resources.

The application runs on an embedded **Tomcat** server at `http://localhost:8080`.

---

##  Technologies Used

| Technology | Purpose |
|---|---|
| **Java 27** | Programming language |
| **Spring Boot 4.2.0** | Application framework with auto-configuration and embedded Tomcat |
| **Spring Web (Spring MVC)** | Controllers and request mapping (`@Controller`, `@GetMapping`, `@RequestParam`) |
| **Thymeleaf** | Server-side HTML template engine for the greeting page |
| **Maven** | Build tool and dependency management (with Maven Wrapper) |
| **IntelliJ IDEA** | Development environment |
| **Git and GitHub** | Version control and hosting |

---

## Endpoints (Use Cases)

| URL | What it does |
|---|---|
| `GET /` | Returns the text `Hello Vistula, in my first Spring controller.` |
| `GET /greeting` | Displays the greeting page with the default name: `Hello, World!` |
| `GET /greeting?name=Vistula` | Displays the greeting page with the given name: `Hello, Vistula!` |

---

## Project Structure

```
src/main/java/pl/edu/vistula/firstprojectjavaspring
├── FirstProjectJavaSpringApplication.java   # main class, starts the app
└── controller
    └── HelloController.java                 # handles "/" and "/greeting"

src/main/resources
├── static/images/vistula.png                # image shown on the greeting page
├── templates/greeting.html                  # Thymeleaf view
└── application.properties
```

---

## How to Run

1. Clone the repository:
   ```
   git clone https://github.com/CalebVistula/first-project-java-spring.git
   ```
2. Open the project in IntelliJ IDEA and run `FirstProjectJavaSpringApplication`,
   or run it from the terminal:
   ```
   ./mvnw spring-boot:run
   ```
3. Open `http://localhost:8080` in a browser.

---

## Screenshots

### 1. Home page: plain text returned by the controller (`GET /`)
![Home page](screenshots/01-home.png)

### 2. Greeting page with the default name (`GET /greeting`)
The `name` parameter is optional, so the default value `World` is used.

![Greeting default](screenshots/02-greeting-default.png)

### 3. Greeting page with a custom name (`GET /greeting?name=Vistula`)
The value of the `name` parameter is passed to the Thymeleaf view through the `Model`.

![Greeting with name](screenshots/03-greeting-name.png)

### 4. Project structure in IntelliJ IDEA
The image is stored in `static/images`, and the HTML view in `templates`.

![Project structure](screenshots/04-project-structure.png)
