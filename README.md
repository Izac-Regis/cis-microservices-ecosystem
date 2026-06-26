# CIS API Ecosystem (Microservices)

This project is a Crowdsourced Ideation Solution (CIS) implemented through a modern **Microservices Architecture**. It leverages multiple programming languages and dual-database support, connected through a shared Docker network.

## 🌟 Key Features
- **Polyglot Stack**: Combines **Java (Spring Boot)** and **C# (.NET 9)**.
- **Clean Architecture**: Both services strictly follow Clean Architecture for separation of concerns and maintainability.
- **Database Agnostic**: Implements logic to seamlessly toggle between **MySQL** (Relational) and **MongoDB** (NoSQL).
- **Security**: Secured with stateless JWT Authentication.
- **API-First**: Includes separate Swagger UI documentation services.

---

## 🏗️ Architecture Diagram

```mermaid
flowchart TD
    Client((Client Application))

    subgraph "cis-network (Docker)"
        UsersAPI["Users API (Java/Spring Boot) :8001"]
        CisAPI["CIS API (C#/.NET 9) :8005"]
        
        MySQL[("MySQL Database :3306")]
        MongoDB[("MongoDB Database :27017")]
    end

    subgraph "API Documentation"
        SwaggerUsers["Users API Swagger :8080"]
        SwaggerCis["CIS API Swagger :8082"]
    end

    Client -->|HTTP/REST| UsersAPI
    Client -->|HTTP/REST| CisAPI
    
    UsersAPI -.->|Validates Token| CisAPI
    
    UsersAPI --> MySQL
    UsersAPI --> MongoDB
    
    CisAPI --> MySQL
    CisAPI --> MongoDB
```

---

## 🚀 Running the Project

The entire infrastructure can be orchestrated effortlessly using the global Docker Compose file.

### 1. Requirements
- Docker & Docker Compose installed.

### 2. Start Services
From the root of this repository, run:

```bash
docker network create cis-network
docker compose up --build
```

This single command will spin up:
- **`users-api`** (Java) on `http://localhost:8001`
- **`cis-api`** (C#) on `http://localhost:8005`
- **`mysql-db`** and **`mongodb_ds3`** databases with persistent volumes.
- **`users-api-swagger`** on `http://localhost:8080`
- **`cis-api-swagger`** on `http://localhost:8082`

---

## 📂 Repository Structure

- `/users-api`: User authentication, registration, and management. Built with Java 21 & Spring Boot 3.
- `/cis-api`: Core topics and ideas voting system. Built with C# & .NET 9.
- `/users-api-swagger` & `/cis-api-swagger`: OpenAPI 3.0 specification schemas and Swagger UI viewers.

---

## 🧪 Testing

Each service maintains high test coverage:
- **Java (Users API)**: Run `mvn clean test` in `/users-api`
- **C# (CIS API)**: Run `dotnet test` in `/cis-api`
