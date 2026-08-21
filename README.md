# JobPortal

A full-stack recruitment platform built with Spring Boot, React, and MySQL. It supports secure authentication and separate workflows for candidates, recruiters, and administrators.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

## What it demonstrates

- Role-based access for candidates, recruiters, and administrators
- JWT authentication with Spring Security
- Job discovery, saved jobs, applications, and status tracking
- Recruiter job posting and applicant management
- Administrative user and job oversight
- REST API integration between a React client and Spring Boot backend
- Relational schema, seed data, validation, and global exception handling

## Architecture

```mermaid
flowchart LR
    UI[React + Vite] -->|REST / JWT| API[Spring Boot API]
    API --> SEC[Spring Security]
    API --> DATA[Spring Data JPA]
    DATA --> DB[(MySQL)]
```

| Layer | Technology | Default port |
| --- | --- | ---: |
| Frontend | React 18, Vite, Tailwind CSS, Axios | `5173` |
| Backend | Java 17, Spring Boot 3.2, Spring Security, JPA | `8080` |
| Database | MySQL 8 | `3306` |

## Repository layout

```text
JobPortal/
├── backend/       # Spring Boot REST API
├── frontend/      # React single-page application
└── database/      # Schema and sample data
```

## Run locally

### Prerequisites

- Java 17+
- Node.js 18+
- MySQL 8

### 1. Prepare the database

```sql
SOURCE database/schema.sql;
SOURCE database/seed_data.sql;
```

### 2. Configure secrets

The application reads secrets from environment variables. Do not commit real credentials.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DB_PASSWORD` | Yes | MySQL password |
| `JWT_SECRET` | Yes | Strong Base64-encoded JWT signing key |
| `DB_USERNAME` | No | MySQL user; defaults to `root` |
| `DB_URL` | No | JDBC URL |
| `CORS_ALLOWED_ORIGINS` | No | Frontend origin; defaults to `http://localhost:5173` |

Example for PowerShell:

```powershell
$env:DB_PASSWORD="your-local-mysql-password"
$env:JWT_SECRET="your-strong-base64-secret"
```

Example for macOS or Linux:

```bash
export DB_PASSWORD='your-local-mysql-password'
export JWT_SECRET='your-strong-base64-secret'
```

### 3. Start the backend

```bash
cd backend
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

### 4. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## API snapshot

| Area | Example endpoints |
| --- | --- |
| Authentication | `POST /api/auth/signup`, `POST /api/auth/login` |
| Jobs | `GET /api/jobs`, `POST /api/jobs`, `PUT /api/jobs/{id}` |
| Applications | `POST /api/applications`, `GET /api/applications/my` |
| Companies | `GET /api/companies`, `GET /api/companies/{id}` |
| Administration | `GET /api/admin/dashboard`, `GET /api/admin/users` |

## Security notes

- Real database passwords and JWT signing keys are intentionally excluded from source control.
- Use development-only sample data locally; do not reuse demo credentials in production.
- If a secret has ever been committed, rotate it. Removing it from the latest commit does not remove it from repository history.

## Author

Built by [Aman Koley](https://github.com/Aman10n).
