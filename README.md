# Hospital Management System – Backend

A RESTful backend application built using **Java, Spring Boot, Spring Data JPA, and MySQL** to manage hospital operations, including doctors, patients, and their visits.

## Features

### Doctor Management
- Register new doctors.
- Retrieve all doctors.
- Search doctors by ID.
- Update doctor information.
- Delete doctor records.
- Retrieve visits associated with a doctor.

### Patient Management
- Register new patients.
- Retrieve all patients.
- Search patients by ID.
- Update patient information.
- Delete patient records.
- Retrieve visits associated with a patient.

### Visit Management
- Create visit records.
- Retrieve all visits.
- Retrieve a visit by ID.
- Update visit records.
- Delete visit records.
- Associate visits with doctors and patients.

### Backend Capabilities
- RESTful API development.
- Layered architecture using controllers, services, and repositories.
- Entity relationships using JPA.
- Custom exception classes.
- Centralized exception handling using `@RestControllerAdvice`.
- Logging using SLF4J.
- API documentation using Swagger / OpenAPI.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot 3.5.7 | Backend framework |
| Spring Web | REST API development |
| Spring Data JPA | Database operations |
| Hibernate | ORM |
| MySQL 8 | Relational database |
| Maven | Build and dependency management |
| Lombok | Boilerplate code reduction |
| MapStruct | Object mapping dependency |
| Swagger / OpenAPI | API documentation |

## Architecture

```text
Client / Frontend
       |
       v
REST Controllers
       |
       v
Service Interfaces
       |
       v
Service Implementations
       |
       v
Spring Data JPA Repositories
       |
       v
MySQL Database
```

## Project Structure

```text
Hospital-Management-System-Backend/
│
├── src/
│   ├── main/
│   │   ├── java/com/codegnan/
│   │   │   ├── controller/
│   │   │   │   ├── DoctorController.java
│   │   │   │   ├── PatientController.java
│   │   │   │   └── VisitController.java
│   │   │   │
│   │   │   ├── exceptions/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── HospitalManagementSystem.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## REST API Endpoints

Base URL: `http://localhost:8080`

### Doctor APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/doctors` | Add a doctor |
| GET | `/doctors` | Get all doctors |
| GET | `/doctors/{id}` | Get doctor by ID |
| PUT | `/doctors/{id}` | Update doctor |
| DELETE | `/doctors/{id}` | Delete doctor |
| GET | `/doctors/{id}/visits` | Get doctor's visits |

### Patient APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/patients` | Add a patient |
| GET | `/patients` | Get all patients |
| GET | `/patients/{id}` | Get patient by ID |
| PUT | `/patients/{id}` | Update patient |
| DELETE | `/patients/{id}` | Delete patient |
| GET | `/patients/{id}/visits` | Get patient's visits |

### Visit APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/visits` | Create a visit |
| GET | `/visits` | Get all visits |
| GET | `/visits/{id}` | Get visit by ID |
| PUT | `/visits/{id}` | Update visit |
| DELETE | `/visits/{id}` | Delete visit |

## Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE hospital_management;
```

Configure the following environment variables:

| Variable | Example |
|---|---|
| `MYSQL_HOSTNAME` | `localhost` |
| `MYSQL_PORT` | `3306` |
| `MYSQL_DATABASE` | `hospital_management` |
| `MYSQL_USERNAME` | `root` |
| `MYSQL_PASSWORD` | Your MySQL password |
| `SERVER_PORT` | `8080` |

The application uses Hibernate's `ddl-auto=update` configuration.

## Getting Started

### Prerequisites
- JDK 17 or later
- MySQL 8
- Git
- IntelliJ IDEA or another Java IDE

### 1. Clone the repository

```bash
git clone https://github.com/VASU-GATTE/Hospital-Management-System-Backend.git
cd Hospital-Management-System-Backend
```

### 2. Configure environment variables

In PowerShell:

```powershell
$env:MYSQL_HOSTNAME="localhost"
$env:MYSQL_PORT="3306"
$env:MYSQL_DATABASE="hospital_management"
$env:MYSQL_USERNAME="root"
$env:MYSQL_PASSWORD="your_mysql_password"
```

### 3. Run the application

```powershell
.\mvnw.cmd spring-boot:run
```

The backend starts at:

`http://localhost:8080`

### 4. Open Swagger UI

`http://localhost:8080/swagger-ui/index.html`

Use Swagger UI or Postman to explore and test the REST APIs.

## Exception Handling

The application includes custom exceptions for:
- Invalid doctor IDs.
- Invalid patient IDs.
- Invalid visit IDs.
- Invalid date formats.

A centralized exception handler returns structured error responses.

## Database Relationships

- `Person` is the base entity for doctor and patient records.
- A doctor can be associated with multiple visits.
- A patient can be associated with multiple visits.
- Each visit references one doctor and one patient.

## Future Improvements

- Complete validation across all API requests.
- Improve update operations and error handling.
- Add authentication and role-based authorization.
- Add automated unit and integration tests.
- Introduce pagination and filtering.
- Add Docker-based deployment.

## Developer

**Vasu Krishna Gatte**

Java | Spring Boot | REST APIs | MySQL

- [GitHub Profile](https://github.com/VASU-GATTE)
- [Portfolio](https://vasukrishnadev.vercel.app/)

---

*Developed as a full-stack hospital management application project.*
