
# Student Management System

A fully functional CRUD (Create, Read, Update, Delete) REST API for managing student records, built with **Spring Boot** and **MongoDB**. This project demonstrates a layered architecture using Spring Boot REST APIs and MongoDB for database operations.

## Developed by

**Madhu Sah**

## Project Architecture

```text
src/main/java/com/studentmgmt
├── controller   ← REST endpoints (@RestController)
├── service      ← Business logic (@Service)
├── repository   ← MongoDB data access (MongoRepository)
└── entity       ← Student model (@Document)
```

## Prerequisites

1. JDK 17 or higher
2. MongoDB running locally on port 27017, or MongoDB Atlas
3. Maven
4. Git
5. Postman or Insomnia for API testing

## Setup

### 1. Configure MongoDB

Edit `src/main/resources/application.properties`

```properties
spring.application.name=student-management-system
spring.data.mongodb.uri=mongodb://localhost:27017/studentdb
server.port=8080
```

### 2. Build

```bash
./mvnw clean install
```

### 3. Run

```bash
./mvnw spring-boot:run
```

The application runs at:

```
http://localhost:8080
```

## API Endpoints

| Method | URL              | Description                |
| ------ | ---------------- | -------------------------- |
| GET    | `/hello`         | Health Check               |
| GET    | `/students`      | Get all students           |
| GET    | `/students/{id}` | Get student by ID          |
| POST   | `/students`      | Add a new student          |
| PUT    | `/students/{id}` | Update student information |
| DELETE | `/students/{id}` | Delete a student           |

---

## Create Student (POST)

**URL**

```
http://localhost:8080/students
```

### Request Body

```json
{
  "name": "Madhu Sah",
  "age": 22,
  "gender": "Male",
  "email": "madhu@gmail.com",
  "course": "BSc IT"
}
```

---

## Update Student (PUT)

**URL**

```
http://localhost:8080/students/{id}
```

### Request Body

```json
{
  "name": "Madhu Sah",
  "age": 23,
  "gender": "Male",
  "email": "madhu@gmail.com",
  "course": "MSc IT"
}
```

---

## Get All Students (GET)

**URL**

```
http://localhost:8080/students
```

### Example Response

```json
[
  {
    "id": "6850ab12c1234567890abcd",
    "name": "Madhu Sah",
    "age": 22,
    "gender": "Male",
    "email": "madhu@gmail.com",
    "course": "BSc IT"
  }
]
```

---

## Get Student by ID (GET)

**URL**

```
http://localhost:8080/students/{id}
```

### Example Response

```json
{
  "id": "6850ab12c1234567890abcd",
  "name": "Madhu Sah",
  "age": 22,
  "gender": "Male",
  "email": "madhu@gmail.com",
  "course": "BSc IT"
}
```

---

## Delete Student (DELETE)

**URL**

```
http://localhost:8080/students/{id}
```

### Example Response

```text
Student deleted successfully.
```

---

## Project Features

* Spring Boot REST API
* MongoDB Database
* Layered Architecture
* CRUD Operations
* Maven Build Tool
* Postman API Testing
* Git Version Control
* Clean Code Structure

---

## Technologies Used

* Java 17
* Spring Boot
* Spring Data MongoDB
* MongoDB
* Maven
* Postman
* Git
* IntelliJ IDEA

---

## Author

**Madhu Sah**
