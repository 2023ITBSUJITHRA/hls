# HLS LIMS - Laboratory Information Management System

Full-stack diagnostic laboratory management system built with **React.js + Tailwind CSS + Vite**, **Java 21 + Spring Boot 3.4.5 + Spring Security + JWT**, and **PostgreSQL**.

## Default Local Database Configuration

Configured in `backend/src/main/resources/application.properties` (overridable via environment variables from `.env.example`):

- `DB_URL`: `jdbc:postgresql://localhost:5432/hls`
- `DB_USERNAME`: `postgres`
- `DB_PASSWORD`: configured via `DB_PASSWORD` env var

## Quick Start

### 1. Start Backend (Spring Boot)
```powershell
$env:JAVA_HOME='C:\Program Files\Java\jdk-21.0.12.1'
$env:PATH="$env:JAVA_HOME\bin;$env:PATH"
mvn -f backend\pom.xml spring-boot:run
```
Backend runs at `http://localhost:8080`. Schema tables and fictional seed data are created automatically on first run.

### 2. Start Frontend (React + Vite)
```powershell
npm --prefix frontend run dev
```
Frontend runs at `http://localhost:5173` and proxies `/api` requests to `http://localhost:8080`.

## Seeded Development Accounts

| Role | Email | Password |
|---|---|---|
| ADMIN | `admin@hlslims.com` | `Admin@123` |
| LAB_MANAGER | `manager@hlslims.com` | `Manager@123` |
| LAB_TECHNICIAN | `tech@hlslims.com` | `Tech@123` |
| RECEPTIONIST | `reception@hlslims.com` | `Reception@123` |
| BILLING_STAFF | `billing@hlslims.com` | `Billing@123` |

## Testing & Verification

- Backend unit tests: `mvn -f backend\pom.xml -o test`
- Frontend production build: `npm --prefix frontend run build`
- API docs: `GET http://localhost:8080/api/docs`
- Postman collection: `postman_collection.json`
- ER diagram: `ER_DIAGRAM.md`
