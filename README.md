# Employee Management System

## Overview
The **Employee Management System** is a web application designed to manage employee records efficiently. It allows administrators to perform CRUD (Create, Read, Update, Delete) operations on employee data through a user-friendly interface. This project is built using **Spring Boot**, **MySQL**, and **Thymeleaf** for frontend templating.

## Features
- Add, update, and delete employee records
- View all employees in a responsive table
- MySQL database integration for persistent storage
- REST APIs for backend operations
- Simple and clean user interface with CSS styling

## Technologies Used
- **Backend:** Spring Boot, Spring MVC, Spring Data JPA
- **Frontend:** HTML, CSS, Thymeleaf
- **Database:** MySQL
- **Build Tool:** Maven
- **Others:** Java 17, Bootstrap (optional for styling)

## Project Structure
EmployeeManagement/
├── src/main/java/com/example/ems/ # Java source code
│ ├── controller/ # Controllers for handling requests
│ ├── entity/ # Employee entity class
│ ├── repository/ # JPA repositories
│ └── service/ # Service layer for business logic
├── src/main/resources/
│ ├── templates/ # Thymeleaf HTML templates
│ └── application.properties # Project configuration
├── pom.xml # Maven dependencies
└── README.md # Project documentation


## Database Setup
1. Install MySQL.
2. Create a database named `employee_management`.
3. Run the following SQL to create the `employee` table:

```sql
CREATE TABLE employee (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    department VARCHAR(50),
    salary DOUBLE,
    joining_date DATE
);


Update application.properties with your MySQL credentials:

spring.datasource.url=jdbc:mysql://localhost:3306/employee_management
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
