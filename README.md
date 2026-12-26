# TaskFlow

A full-stack task management application exploring REST APIs, JWT-based authentication, relational persistence and layered backend architecture.

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.6-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-85EA2D?style=flat-square&logo=swagger&logoColor=black)

## Overview

TaskFlow provides a browser interface for registering, signing in, creating and organizing personal tasks. The frontend communicates with a Spring Boot REST backend.

## Architecture

```mermaid
flowchart TD
    A[Browser: HTML / CSS / JavaScript] -->|HTTP REST + Bearer token| B[Spring Boot / Spring Security]
    B --> C[REST controllers]
    C --> D[Business logic]
    D --> E[Spring Data JPA]
    E --> F[(MySQL)]
```

The diagram represents the documented layered design. The build configuration includes Spring Security, JWT, JPA and Flyway dependencies.

## Features

The frontend source includes:

- Registration, login and logout screens.
- Task creation, editing, deletion and completion controls.
- All, pending and completed task filters.
- Bearer token handling and session restoration using local storage.
- REST request handling and error messages.

Backend dependencies support JWT authentication, relational persistence, validation, database migrations and OpenAPI documentation. End-to-end behavior and authorization rules require runtime verification.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.5.6 |
| Frontend | HTML, CSS, vanilla JavaScript |
| Persistence | MySQL, Spring Data JPA |
| Security | Spring Security, JJWT 0.12.6 |
| Database migration | Flyway |
| API documentation | Springdoc OpenAPI 2.8.8 |
| Build | Gradle |
| Packaging | Multi-stage Dockerfile |

## Repository structure

```text
TaskFlow/
├── backend/
│   ├── src/
│   ├── build.gradle
│   ├── gradle/
│   └── Dockerfile
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── script.js
└── README.md
```

## Getting started

### 1. Prerequisites

- JDK 17, Git and MySQL Server
- A modern browser and a local static web server
- Docker (optional)

### 2. Clone

```bash
git clone https://github.com/Azeem9625/TaskFlow.git
cd TaskFlow/backend
```

### 3. Configure the backend

Start MySQL and configure the database connection and JWT settings required by the backend. The standard application.yml and application.properties paths were not available during documentation review; consult the source for required configuration before running. Keep credentials and signing secrets outside version control.

### 4. Start the backend

Windows PowerShell:

```powershell
.\gradlew.bat bootRun
```

Linux / macOS:

```bash
./gradlew bootRun
```

### 5. Start the frontend

In `frontend/script.js`, replace the existing hosted API URL with your own local backend address:

```javascript
const API_BASE_URL = 'http://localhost:8080/api';
```

Serve the frontend directory using a local static server (for example, VS Code Live Server). Configure backend CORS for your frontend origin. Do not send credentials to the existing third-party hosted URL when testing your own installation.

## REST API reference

The following routes are called by the frontend JavaScript. Backend route compatibility has not been independently verified.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | /api/public/register | Register a user |
| POST | /api/public/login | Sign in |
| GET | /api/todos | List tasks |
| POST | /api/todos | Create a task |
| PUT | /api/todos/{id} | Edit a task |
| PUT | /api/todos/{id}/toggle | Toggle completion |
| DELETE | /api/todos/{id} | Delete a task |

The client attaches an Authorization: Bearer token header when a token is available. The frontend contains a comment about a possible DELETE mapping mismatch; verify this against the backend controller.

Springdoc OpenAPI is included in the build. If enabled with default settings, Swagger UI is typically available at /swagger-ui/index.html.

## Docker

From the backend directory:

```bash
docker build -t taskflow-backend .
```

The Dockerfile uses a Java 17 build stage and a Java 17 runtime stage, exposing port 8080. Supply the required database and security configuration and network connectivity when running the container. The Docker build skips tests.

## Testing

Run the Gradle test task from the backend directory:

```powershell
.\gradlew.bat test
```

On Linux / macOS, use `./gradlew test`. No passing test results or deployment claims are made here.

## Project status and credits

TaskFlow is a learning adaptation of the following projects by Fahad Mubeen, referenced in the original frontend:

- [Original frontend](https://github.com/fahad-mubeen/todoApp-Frontend)
- [Original backend](https://github.com/fahad-mubeen/todoapp-backend-springboot)

Confirm original license and redistribution permissions. Independent deployment, full backend configuration, security behavior and end-to-end testing remain to be verified.
