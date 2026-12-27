
# TaskFlow — Backend API

A production-minded RESTful API built with FastAPI, PostgreSQL, and SQLAlchemy, providing user management, authentication, authorization, and persistent task management for the TaskFlow application.

The backend follows a modular, layered architecture designed to support maintainability, testability, security, and independent deployment.

As part of the TaskFlow project, this repository demonstrates backend engineering principles alongside modern containerization, Cloud Engineering, and DevOps practices.

---

## ✨ Features

The backend's functional scope includes:

### User Management

- User registration and authentication.
- User profile retrieval.
- Secure password storage.
- User-specific resource ownership.

### Task Management

- Create, retrieve, update, complete, and delete tasks.
- User-specific task ownership.
- Persistent storage using PostgreSQL.
- Request and response validation.

### Authentication & Authorization

- JWT-based authentication.
- Protected API endpoints.
- Token validation and expiration handling.
- User-specific resource access.
- Explicit authentication and authorization error handling.

### Engineering & Operations

- Modular, layered application architecture.
- Environment-based configuration.
- Database migrations using Alembic.
- Docker-based application containerization.
- Automated testing using Pytest.
- Interactive API documentation.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API framework |
| PostgreSQL | Relational database |
| SQLAlchemy | Object-relational mapping |
| Pydantic | Data validation and serialization |
| Alembic | Database schema migrations |
| JWT | Token-based authentication |
| Pytest | Automated testing |
| Docker | Application containerization |
| Docker Compose | Local development and orchestration |
| GitHub Actions | Planned continuous integration and delivery |
| Amazon ECS / Fargate | Target cloud deployment environment |

---

## 🧠 Backend Architecture

The backend follows a layered architecture that separates request handling, business logic, data access, and persistence.

```text
Client (Frontend / API Client)
        │
        ▼
API Routes & Dependencies
        │
        ▼
Service Layer
        │
        ▼
CRUD Layer
        │
        ▼
SQLAlchemy ORM
        │
        ▼
PostgreSQL
```

### Architecture Responsibilities

| Layer | Responsibility |
|---|---|
| API | HTTP request handling, routing, and dependencies |
| Schemas | Request validation and response serialization |
| Services | Business logic and application rules |
| CRUD | Database operations and queries |
| Models | Database entities and relationships |
| Core | Configuration, database connectivity, and security |
| Middleware | Request and response processing |

This structure reduces coupling between application components and supports independent testing, maintenance, and extension.

---

## 📂 Project Structure

```text
taskflow-api/
├── app/
│   ├── main.py         # Application entry point
│   ├── core/           # Configuration, database, security
│   ├── api/            # API routes and dependencies
│   ├── models/         # SQLAlchemy database models
│   ├── schemas/        # Pydantic validation schemas
│   ├── crud/           # Database operations
│   ├── services/       # Business logic
│   ├── middleware/     # Request and response processing
│   └── utils/          # Shared utility functions
├── tests/              # Automated tests
├── alembic/            # Database migrations
├── Dockerfile          # Container build configuration
├── docker-compose.yml  # Local backend orchestration
├── requirements.txt    # Python dependencies
└── README.md
```

---

## 📂 Related Repositories

TaskFlow follows a multi-repository architecture.

| Repository | Responsibility |
|---|---|
| [taskflow-web](https://github.com/K3vwe/taskflow-web) | Frontend application and user experience |
| [taskflow-api](https://github.com/K3vwe/taskflow-api) | Backend API, authentication, and business logic |
| [taskflow-infra](https://github.com/K3vwe/taskflow-infra) | Infrastructure, orchestration, and deployment |

---

## ⚙️ Getting Started

### Prerequisites

- Git
- Python
- Docker
- Docker Compose

### 1. Clone the Repository

```bash
git clone https://github.com/K3vwe/taskflow-api.git
cd taskflow-api
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory.

Example development configuration:

```env
DATABASE_URL=postgresql://postgres:postgres@db:5432/todos
SECRET_KEY=replace-with-a-secure-generated-key
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL database connection string |
| `SECRET_KEY` | Secret used for JWT signing |

Environment files containing sensitive information must not be committed to version control.

### 3. Start the Backend

```bash
docker compose up --build
```

This starts the FastAPI and PostgreSQL services using the local Docker Compose configuration.

### 4. Apply Database Migrations

```bash
docker compose exec backend alembic upgrade head
```

### 5. Access API Documentation

The backend is accessible at:

```text
http://localhost:8000
```

Interactive API documentation:

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

For instructions on running the complete frontend, backend, and database environment, refer to the [infrastructure repository](https://github.com/K3vwe/taskflow-infra).

---

## 🗄️ Database Management

PostgreSQL provides persistent application storage, while SQLAlchemy manages database models, relationships, and queries.

Alembic is used to version and manage database schema changes.

### Database Design Objectives

- Clear relationships between users and tasks.
- Referential integrity and appropriate database constraints.
- User-specific data ownership.
- Efficient database queries.
- Version-controlled schema migrations.
- Reliable database connection management.

### Apply Migrations

```bash
alembic upgrade head
```

### View Current Migration Revision

```bash
alembic current
```

### Generate a Migration

```bash
alembic revision --autogenerate -m "describe changes"
```

Generated migrations should be reviewed before being applied to an environment.

---

## 🔐 Security Design

Security is enforced through multiple application layers.

The backend security design emphasizes:

- Secure password hashing.
- JWT generation and validation.
- Token expiration handling.
- Authentication on protected endpoints.
- Resource ownership verification.
- Request and response validation.
- Controlled CORS configuration.
- Environment-based secret management.
- Consistent handling of authentication and authorization failures.

Authorization is enforced by the backend to prevent users from accessing or modifying resources belonging to other users.

---

## 🧪 Testing

Pytest is used as the backend testing framework.

The testing strategy covers:

- User registration and authentication.
- Token validation.
- Task creation, retrieval, modification, and deletion.
- Request validation.
- Authorization and user-specific data isolation.
- Database operations.
- Error handling.

Run tests from an appropriately configured Python environment:

```bash
pytest
```

Or within the backend container, provided the testing dependencies are installed:

```bash
docker compose exec backend pytest
```

Tests should use an isolated test database rather than development or production data.

---

## 🐳 Containerization

The backend is containerized using Docker to provide consistent and reproducible application environments.

The containerization strategy emphasizes:

- Reproducible application builds.
- Consistent Python dependencies.
- Environment-specific configuration.
- Predictable application startup.
- Optimized production images.
- Stateless application containers.
- Graceful application shutdown.

Docker Compose is used for local development and integration with PostgreSQL and the frontend application.

---

## 🚀 CI/CD & Deployment

The target production architecture uses Amazon ECS with AWS Fargate for container orchestration and Amazon RDS for PostgreSQL hosting.

The planned delivery workflow uses GitHub Actions to:

- Install and validate application dependencies.
- Run linting and automated tests.
- Build and validate Docker images.
- Perform dependency and container security checks.
- Publish approved images to Amazon ECR.
- Deploy application updates to Amazon ECS.
- Verify application health and support rollbacks.

Infrastructure provisioning, network configuration, secrets management, monitoring, and deployment orchestration are maintained separately in `taskflow-infra`.

---

## 🧭 Design Philosophy

The backend intentionally prioritizes:

- Separation of concerns.
- Explicit business logic and application behavior.
- Security-conscious API development.
- Maintainable and testable application components.
- Reproducible development environments.
- Reliable database operations.
- Automation over repetitive manual processes.
- Simplicity over premature architectural complexity.

The goal is to build a reliable backend that demonstrates practical engineering principles without introducing unnecessary complexity.

---

## 📦 Future Enhancements

- Expanded automated test coverage.
- Structured application logging.
- API rate limiting.
- Application health and readiness checks.
- Database performance optimization.
- Enhanced role-based access control.

Additional functionality will be considered after the core backend and deployment objectives are completed.

---

## 📌 Project Purpose

This project provides a practical environment for understanding how backend applications are designed, developed, tested, secured, containerized, and deployed.

Its primary objective is to develop practical experience in:

- Backend engineering.
- REST API design.
- Relational database management.
- Authentication and authorization.
- Containerized application development.
- Continuous integration and deployment.
- Cloud infrastructure integration.

The simplicity of the application domain allows greater emphasis on the engineering practices required to build and operate reliable software systems.
