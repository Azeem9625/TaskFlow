# TaskFlow — Full-Stack Task Management Platform

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)
![JWT](https://img.shields.io/badge/JWT-Authentication-black)

## Overview

TaskFlow is a full-stack task management platform built
using Java, Spring Boot, MySQL and Vanilla JavaScript.

The application follows a layered MVC architecture,
separating presentation, business logic and persistence
responsibilities.

It incorporates JWT-based authentication, role-based
authorization, RESTful APIs, automated database migrations
and centralized exception handling to provide a modular
and maintainable application architecture.

---

## System Architecture

```text
              +------------------------+
              |    Client Browser      |
              | HTML / CSS / JavaScript|
              +-----------+------------+
                          |
                     HTTP / REST
                          |
                          v
              +------------------------+
              | Spring Security & JWT  |
              | Authentication Layer   |
              +-----------+------------+
                          |
                          v
              +------------------------+
              |    Controller Layer    |
              |     REST Endpoints     |
              +-----------+------------+
                          |
                          v
              +------------------------+
              |     Service Layer      |
              |     Business Logic     |
              +-----------+------------+
                          |
                          v
              +------------------------+
              |    Repository Layer    |
              |    Data Persistence    |
              +-----------+------------+
                          |
                          v
              +------------------------+
              |     MySQL Database     |
              |   Flyway Migrations    |
              +------------------------+
```

### Architecture Breakdown

- Presentation Layer: Handles user interaction through
  a responsive web interface.

- Controller Layer: Exposes RESTful endpoints and
  processes incoming HTTP requests.

- Service Layer: Encapsulates application business logic.

- Repository Layer: Manages database interactions.

- Security Layer: Handles authentication and authorization.

- Persistence Layer: Stores application data in MySQL.

---

## Key Features

### 1. Task Management

- Task creation and management.
- Updating existing tasks.
- Task completion tracking.
- Task deletion.
- Persistent task storage.

### 2. JWT-Based Authentication

- Token-based user authentication.
- Stateless authentication architecture.
- Protected REST API endpoints.
- JWT validation through Spring Security.

### 3. Role-Based Authorization

- Access control based on user roles.
- Authorization of protected resources.
- Separation of authentication and authorization logic.
- Security integration at the API layer.

### 4. RESTful API Architecture

- Structured HTTP request and response handling.
- Separation of controllers and business logic.
- DTO-based data transfer.
- Standard HTTP methods and response codes.

### 5. Responsive Frontend

- HTML5-based application structure.
- CSS-based responsive styling.
- Vanilla JavaScript for client-side functionality.
- REST API integration.
- Dynamic user interface updates.

### 6. Centralized Exception Handling

- Global exception handling using @ControllerAdvice.
- Consistent API error responses.
- Separation of error handling from business logic.
- Improved application maintainability.

### 7. Automated Database Migrations

- Database version management using Flyway.
- Structured SQL migration scripts.
- Reproducible database schema changes.
- Controlled database evolution.

### 8. API Documentation

- Swagger UI integration.
- Interactive REST API documentation.
- Endpoint inspection and testing.
- Request and response documentation.

### 9. Containerization

- Docker-based application packaging.
- Consistent runtime environments.
- Simplified deployment workflow.
- Environment-based configuration.

---

## Authentication Architecture

```text
       User Login Request
               |
               v
       Authentication API
               |
               v
       Credential Validation
               |
               v
        JWT Generation
               |
               v
       Token Sent to Client
               |
               v
       Subsequent API Request
       Authorization: Bearer JWT
               |
               v
        JWT Verification
               |
               v
       Role-Based Authorization
               |
               v
       Protected REST Resource
```

The authentication layer uses JWT tokens to identify
authenticated users and Spring Security to enforce
access-control rules.

---

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Java |
| Backend Framework | Spring Boot |
| Security Framework | Spring Security |
| Authentication | JSON Web Token (JWT) |
| Database | MySQL |
| Database Migration | Flyway |
| Frontend | HTML5, CSS3, JavaScript |
| API Architecture | REST |
| API Documentation | Swagger UI |
| Build Tool | Gradle |
| Containerization | Docker |
| Version Control | Git |

---

## Design Patterns and SOLID Principles

### 1. Model-View-Controller Architecture

The application separates presentation, request handling,
business logic and persistence responsibilities through
a layered architecture.

This improves modularity, readability and maintainability.

### 2. Adapter Design Pattern

Dedicated conversion components handle transformations
between persistence entities and Data Transfer Objects.

Benefits include:

- Separation of internal and external data representations.
- Reduced coupling between application layers.
- Consistent API response structures.
- Improved maintainability.

### 3. Repository Pattern

Database operations are encapsulated within repository
components, separating persistence logic from application
business logic.

### 4. Dependency Injection

Spring manages application dependencies, reducing direct
coupling between components and improving modularity.

### SOLID Principles

The application architecture demonstrates:

- Single Responsibility Principle.
- Open/Closed Principle.
- Separation of Concerns.
- Dependency Inversion.
- Modular Component Design.

---

## Project Structure

```text
TaskFlow/
|
+-- backend/
|   |
|   +-- src/
|   +-- Gradle configuration
|   +-- Application configuration
|   +-- Database migrations
|   +-- Docker configuration
|
+-- frontend/
|   |
|   +-- HTML files
|   +-- CSS files
|   +-- JavaScript files
|
+-- .gitignore
+-- README.md
```

---

## Database Management

MySQL is used as the relational persistence layer.

Flyway manages database schema migrations, enabling
structured and version-controlled database changes.

Database connection settings should be configured
according to the local or deployment environment.

Private credentials should never be committed to
the repository.

---

## Prerequisites

Before running the application locally, ensure that
the following tools are available:

- Java Development Kit
- MySQL Server
- Git
- Docker (optional)
- Modern Web Browser

The Gradle Wrapper is included in the backend project.

---

## Local Setup

### Step 1: Database Configuration

Start MySQL and configure the database connection
settings required by the Spring Boot application.

Set the required environment variables for database
credentials and application security.

### Step 2: Start Backend

Navigate to the backend directory:

```bash
cd backend
```

For Windows:

```powershell
.\gradlew.bat bootRun
```

For macOS or Linux:

```bash
./gradlew bootRun
```

### Step 3: Start Frontend

Open the frontend directory using VS Code.

Serve the frontend using a local development server
such as Live Server.

Configure the frontend API base URL to match the
running backend instance.

### Step 4: Explore REST APIs

Access Swagger UI using the application's configured
Swagger endpoint.

Use the interactive documentation to explore and
test available API operations.

---

## Deployment Architecture

```text
        User Browser
             |
             v
       GitHub Pages
     Frontend Hosting
             |
          HTTPS
             |
             v
          Render
    Spring Boot Backend
             |
             v
          Railway
       MySQL Database
```

### Planned Deployment Stack

| Component | Platform |
|---|---|
| Frontend Hosting | GitHub Pages |
| Backend Hosting | Render |
| Database Hosting | Railway |
| Containerization | Docker |

Independent deployment is planned.

---

## Engineering Concepts Demonstrated

- Full-Stack Application Development
- Layered Software Architecture
- REST API Development
- JWT Authentication
- Role-Based Access Control
- Relational Database Management
- Database Schema Migration
- Object-Oriented Programming
- Design Patterns
- SOLID Principles
- Dependency Injection
- Exception Handling
- API Documentation
- Containerization

---

## Future Enhancements

- Task priority management
- Deadline tracking
- Advanced search and filtering
- Task completion analytics
- Email notifications
- Team collaboration
- Redis-based caching
- CI/CD integration
- Automated integration testing

---

## Project Status

Source code available.

Independent deployment and runtime validation planned.

---

## Credits

Based on the original implementation by Fahad Mubeen,
reused with permission.
