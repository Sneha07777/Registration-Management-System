# Registration Management System

A RESTful Registration Management System built using **Java, Spring Boot, Spring Data JPA, and MySQL**. This application provides APIs to create, retrieve, update, and delete registration records with database integration and input validation.

## Overview

The Registration Management System is designed to manage user registration information efficiently through REST APIs. It allows applications to perform CRUD (Create, Read, Update, Delete) operations on registration records.

## Features

- **Create Registration:** Register new users with their personal details.
- **View All Registrations:** Retrieve all registered users.
- **View Registration by ID:** Fetch individual registration details.
- **Update Registration:** Modify existing registration information.
- **Delete Registration:** Remove registration records.
- **Input Validation:** Validate user details such as name, email, and mobile number.
- **Exception Handling:** Handle errors and resource-not-found scenarios.
- **Database Integration:** Store and manage records using MySQL.

## Tech Stack

| Technology | Purpose |
|---|---|
| Java 17 | Programming Language |
| Spring Boot 3.3.3 | Backend Framework |
| Spring Web | REST API Development |
| Spring Data JPA | Database Operations |
| MySQL | Relational Database |
| Maven | Dependency Management |
| Lombok | Reduce Boilerplate Code |
| ModelMapper | Entity and DTO Mapping |
| Bean Validation | Input Validation |

## Project Structure

```text
Registration-Management-System/
│
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/com/api/
│   │   │   ├── controller/
│   │   │   ├── entity/
│   │   │   ├── exception/
│   │   │   ├── payload/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── RegistrationApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## API Endpoints

Base URL: `http://localhost:8080/api/v1/registration`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/registration` | Create a registration |
| GET | `/api/v1/registration` | Get all registrations |
| GET | `/api/v1/registration/{id}` | Get registration by ID |
| PUT | `/api/v1/registration/{id}` | Update registration |
| DELETE | `/api/v1/registration?id={id}` | Delete registration |

## Sample API Request

### Create Registration

**POST** `/api/v1/registration`

Request Body:

```json
{
  "name": "Sneha Shukla",
  "email": "sneha@example.com",
  "mobile": "9876543210"
}
```

### Update Registration

**PUT** `/api/v1/registration/1`

Request Body:

```json
{
  "name": "Sneha Sharma",
  "email": "sneha@example.com",
  "mobile": "9876543211"
}
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Sneha07777/Registration-Management-System.git
```

### 2. Navigate to the Project

```bash
cd Registration-Management-System
```

### 3. Configure MySQL Database

Create a database in MySQL:

```sql
CREATE DATABASE regdbapi1;
```

### 4. Configure Database Credentials

Update `src/main/resources/application.properties`:

```properties
spring.application.name=registration

spring.datasource.url=jdbc:mysql://localhost:3306/regdbapi1
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
```

### 5. Run the Application

Using Maven:

```bash
mvn spring-boot:run
```

Or using the Maven wrapper on Windows:

```bash
mvnw.cmd spring-boot:run
```

The application will start at:

`http://localhost:8080`

## Validation

The application includes validation for registration details:

- Name must contain at least 2 characters.
- Email must follow a valid email format.
- Mobile number must contain exactly 10 characters.

## Future Enhancements

- User authentication and authorization using Spring Security.
- Password encryption.
- Pagination and sorting.
- Search and filtering functionality.
- Frontend integration.
- API documentation using Swagger/OpenAPI.

## Learning Outcomes

Through this project, the following concepts can be explored:

- RESTful API development.
- Spring Boot application architecture.
- CRUD operations using Spring Data JPA.
- Entity and DTO mapping.
- MySQL database connectivity.
- Exception handling and validation.
- Maven dependency management.

## Acknowledgements

This project incorporates an existing registration API implementation and is maintained here as part of a learning and development portfolio. Original implementation credit: [abhishekrajput504/Registration](https://github.com/abhishekrajput504/Registration).

---

**Project:** Registration Management System  
**Category:** Backend Development | REST API  
**Language:** Java  
**Framework:** Spring Boot
