# CIS API (C# + ASP.NET Core)

## 📌 Description

This project provides a **CIS (Crowdsourced Ideation Solution) API** built with **C# and ASP.NET Core**, following clean architecture principles and best practices.

It manages core features such as **topics, ideas, and voting**, serving as the foundation for a scalable and modular backend system.

The goal is to maintain a **standardized architecture**, ensuring separation of concerns and long-term maintainability across services.

---

## 🧱 Architecture Overview

```text
src/
├── Core
│   ├── Application
│   └── Domain
├── Infrastructure
│   ├── Auth
│   ├── Http
│   ├── IoC
│   └── MySQL
├── Presentation
│   └── RestApi
└── Server

tests/
├── Core.Application
├── Core.Domain
├── Infrastructure.MySQL
└── Presentation.RestApi
```

---

## ⚙️ Technologies

- .NET 9 / C#
- ASP.NET Core Web API
- Entity Framework Core
- MySQL
- Docker & Docker Compose

---

## 🐳 Docker & Environment Setup

This project runs in a containerized environment and depends on the Users API being available.

### ⚠️ Prerequisite

Before running the CIS API, ensure the [Users API](https://gitlab.com/jala-university1/cohort-5/PT.CO.CSSD-232.GA.T1.26.M2/SA/group-1/users-api) is running!

The Users API is responsible for:

- managing user data
- sharing the same MySQL database (sd3db)
- being accessible within the cis-network

---

### 🌐 Shared Docker Network

All services communicate through the shared Docker network: `cis-network`

> ⚠️ This network must exist before running the containers.

To **verify** that the network exists:

```bash
docker network ls
```

If the network does not exist, **create** it:

```bash
docker network create cis-network
```

To **inspect** it:
```bash
docker network inspect cis-network
```

---

## 🚀 Running the Project

### 🐳 Docker (recommended)

```bash
docker compose up --build
```

```bash
docker compose up
```

```bash
docker compose down
```

---

## 🗄️ Database

The databases are automatically provisioned by Docker:

- Service 1: `mysql-db` (MySQL) -> Database: `sd3db` (Port: `3306`)
- Service 2: `mongo-db` (MongoDB) -> Databases: `sd3_cis_db` & `sd3_users_db` (Port: `27017`)

No manual setup is required. Note: MongoDB explicitly uses `mongo-init.js` to allocate the empty collections at the start.

---

### 🔌 Connection Strategy

The application supports switching between MySQL and MongoDB configurations utilizing `DatabaseConfig__Provider` mapping inside `appsettings.json` or docker's environment:

#### 💻 Configuration Example

```yaml
# To use MongoDB
DatabaseConfig__Provider: "MongoDB"
ConnectionStrings__MongoDB: "mongodb://root:root@mongo-db:27017"

# To use MySQL
DatabaseConfig__Provider: "MySQL"
ConnectionStrings__CISDB: "server=mysql-db;port=3306;database=sd3db;user=root;password=root"
```

#### 🐳 Docker environment

Connection is easily overridden via environment variables in `compose.yaml`.

```yaml
server=mysql-db;port=3306;database=sd3db;user=root;password=root
```

---

### 🗄️ Accessing the Database (Optional)

You can access the MySQL database running in Docker for debugging or inspection:

```bash
docker exec -it mysql-db mysql -p
```

Password: `root`

---

## 🔄 Migrations

The project uses **Entity Framework Core migrations**.

### Apply migrations

```bash
dotnet ef migrations add MigrationName --project src/Infrastructure/MySQL --startup-project src/Server
```

### Notes

- Migrations are required only when changing database structure
- The database is automatically updated on application startup

---

## 🌐 API Endpoints

### Topics

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| POST | http://localhost:8005/api/v1/topics | Create topic | Implemented |
| GET | http://localhost:8005/api/v1/topics | List topics | Implemented |

### Ideas

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| POST | http://localhost:8005/api/v1/topics/{topicId}/ideas | Create idea | Implemented |
| GET | http://localhost:8005/api/v1/topics/{topicId}/ideas | List ideas | Implemented |

### Votes

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| POST | http://localhost:8005/api/v1/ideas/{ideaId}/vote | Vote idea | Implemented |
| POST | http://localhost:8005/api/v1/ideas/{ideaId}/unvote | Unvote ideas | Implemented |

---

## 🧪 Tests

```bash
dotnet test
```

---

## 🛠️ Development Commands

Useful commands for development and project maintenance:

| Command | Description |
|---------|-------------|
| `dotnet clean` | Clean build artifacts (`bin/` and `obj/`) |
| `dotnet restore` | Restore project dependencies |
| `dotnet build` | Build the solution |
| `dotnet sln add $(find . -name "*.csproj")` | Add all projects to the solution |
| `dotnet format` | Format code according to .NET standards |

---

## 🧩 Services Integration

This API is part of a microservices ecosystem:

- `cis-api` → Core system (this repo)
- `users-api` → User management service
- `mysql-db` → Shared database layer

User data is not owned by CIS API — only referenced via `userId`.