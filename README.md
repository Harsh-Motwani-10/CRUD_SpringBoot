# Student Management System – Spring Boot CRUD REST API

A simple **Student Management System** developed using Java and Spring Boot that demonstrates REST API development and CRUD (Create, Read, Update, Delete) operations.

This project allows users to manage student records through RESTful API endpoints and interact with the database using Spring Data JPA.

## 🚀 Technologies Used

- **Java** – Programming Language
- **Spring Boot** – Backend Framework
- **Spring Web** – REST API Development
- **Spring Data JPA** – Database Operations
- **MySQL** – Database
- **Maven** – Dependency Management
- **Postman** – API Testing
- **IntelliJ IDEA** – IDE

## ✨ Features

- Create a new student record.
- Retrieve student details using ID.
- Retrieve all student records.
- Update existing student information.
- Delete student records.
- RESTful API architecture.
- JSON-based request and response handling.
- Database integration using Spring Data JPA.

## 📁 Project Structure

```text
crudSpringBootDemo/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/project/crudSpringBootDemo/
│       │       ├── controller/
│       │       │   └── StudentController.java
│       │       ├── entity/
│       │       │   └── Student.java
│       │       ├── repository/
│       │       │   └── StudentRepository.java
│       │       ├── service/
│       │       │   └── StudentService.java
│       │       └── CrudSpringBootDemoApplication.java
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
└── README.md
```

## 🔗 API Endpoints

Base URL: `http://localhost:8080/api/students`

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/create` | Create a student |
| GET | `/get/{id}` | Get student by ID |
| GET | `/getAll` | Get all students |
| PUT | `/update/{id}` | Update student details |
| DELETE | `/delete/{id}` | Delete a student |

## 🧪 API Testing

All API endpoints can be tested using **Postman**.

### 1. Create Student
- Method: POST
- URL: `/api/students/create`

### 2. Get Student by ID
- Method: GET
- URL: `/api/students/get/1`

### 3. Get All Students
- Method: GET
- URL: `/api/students/getAll`

### 4. Update Student
- Method: PUT
- URL: `/api/students/update/1`

### 5. Delete Student
- Method: DELETE
- URL: `/api/students/delete/1`

## ⚙️ How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Open the project in IntelliJ IDEA or another Java IDE.

3. Configure your MySQL database in `application.properties`.

4. Make sure the required database exists.

5. Update the database username and password.

6. Run the main Spring Boot application class.

7. Test the APIs using Postman.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Building REST APIs using Spring Boot.
- Understanding HTTP methods (GET, POST, PUT, DELETE).
- Implementing CRUD operations.
- Connecting Spring Boot with MySQL.
- Using Spring Data JPA and repositories.
- Testing REST APIs using Postman.
- Understanding Controller-Service-Repository architecture.

## 👨‍💻 Author

**Harsh Motwani**

GitHub: https://github.com/Harsh-Motwani-10
