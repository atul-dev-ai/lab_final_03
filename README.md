# 🎓 Student Management System

A clean, responsive, and robust **Student Management System** built with Spring Boot. This application provides full CRUD (Create, Read, Update, Delete) functionality to manage student records efficiently.

## 🚀 Features

- **Add New Students**: Easily add students with their Full Name and CGPA.
- **View Roster**: See a beautiful, tabular list of all students.
- **Update Records**: Edit existing student details seamlessly.
- **Delete Records**: Remove student records with a single click.
- **Data Persistence**: Data is safely stored in a local file-based H2 database, ensuring no data loss upon server restart.
- **Validation**: Strict frontend and backend constraints (e.g., CGPA must be between 0.00 and 4.00).
- **Premium UI**: Designed with **Bootstrap 5**, providing a highly responsive and modern look.

## 🛠️ Tech Stack

- **Backend Framework**: Java 17, Spring Boot 3
- **Database**: H2 Database (File-based storage)
- **Data Access**: Spring Data JPA & Hibernate
- **Frontend / View**: Thymeleaf, HTML5, Bootstrap 5 CSS
- **Build Tool**: Maven
- **Boilerplate Reduction**: Lombok

## 📁 Project Structure

```text
src/main/java/com/example/demo/
├── controller/
│   └── HomeController.java        # Handles HTTP routing and logic
├── entity/
│   └── Student.java               # Database Model / Entity
├── repository/
│   └── StudentRepository.java     # Data Access Layer
└── DemoApplication.java           # Main Spring Boot Application

src/main/resources/
├── templates/
│   └── index.html                 # Frontend Thymeleaf Template (Bootstrap 5 UI)
└── application.properties         # App & Database Configuration
```

## ⚙️ How to Run

1. Make sure you have **Java 17** (or newer) installed on your machine.
2. Open a terminal in the root directory of the project (`demo/`).
3. Run the application using the Maven wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
   *(On Windows, use `mvnw.cmd spring-boot:run`)*

4. Open your favorite web browser and navigate to:
   👉 **http://localhost:8080**

## 🗄️ Database Access

The application uses an embedded H2 database. To view the raw tables:
- URL: **http://localhost:8080/h2-console**
- JDBC URL: `jdbc:h2:file:./data/studentdb`
- Username: `sa`
- Password: *(leave blank)*

## 📝 License
This project is open-source and free to use for learning and development.
