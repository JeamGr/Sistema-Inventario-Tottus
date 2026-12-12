# Tottus Inventory Management System

**Multi-store inventory management · Full-stack development · Software quality and testing**

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge)

## Overview

A collaborative academic full-stack application designed to support retail inventory operations across multiple stores. It integrates stock control, product catalogs, inbound and outbound movements, procurement, inter-store transfers and user administration through a web interface and a REST API.

The project emphasizes traceability, role-based authorization, relational data integrity, automated testing and reproducible local deployment.

## Core features

| Module | Functionality |
| --- | --- |
| Dashboard | Inventory indicators, stock summaries and operational visibility |
| Inventory | Product catalog, categories, stock by store and stock status filters |
| Kardex | Inventory movement history and traceability |
| Inbound operations | Register, consult and edit incoming stock transactions |
| Outbound operations | Register and consult outgoing stock; approve or reject sensitive outflows |
| Inter-store transfers | Create transfer requests, dispatch, receive and cancel transfers |
| Procurement | Supplier administration, purchase registration and receipt |
| User management | Store-scoped accounts, global administrator bootstrap and password management |
| Access control | JWT authentication, role-based restrictions, store-level access checks and login attempt limiting |

## Architecture

```mermaid
flowchart LR
    U["Store personnel / Administrators"] --> F["Angular 21 frontend"]
    F -->|"REST / JSON + JWT"| A["Spring Boot controllers"]
    A --> S["Business services"]
    S --> R["Spring Data JPA repositories"]
    R --> DB[("MySQL 8.4")]
    SEC["Spring Security / Store authorization"] --> A
```

The backend separates controllers, services, DTOs, persistence models, repositories and security concerns. The Angular frontend uses components, services, protected routes and role guards. Docker Compose defines frontend, backend and database services within a local network.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | Angular 21, TypeScript 5.9, RxJS |
| Backend | Java 21, Spring Boot 3.2.5, Spring Web |
| Persistence | MySQL 8.4, Spring Data JPA, Hibernate |
| Security | Spring Security, JWT (JJWT), Jakarta Validation |
| Build | Maven Wrapper, npm, Angular CLI |
| Testing | JUnit 5, Mockito, Spring Security Test, Playwright, axe-core |
| Deployment | Docker, Docker Compose |
| Database evolution | SQL schema and versioned migration scripts |

## Roles and access

| Role | Primary responsibility |
| --- | --- |
| Global administrator | Global account provisioning and administration |
| Store administrator | Local administration and authorized operations |
| Inventory manager | Inventory oversight, Kardex and sensitive-outflow decisions |
| Warehouse operator | Stock entries, exits and transfer handling |
| Salesperson | Authorized inventory and outbound operations |
| Purchasing officer | Suppliers and procurement |

Consult the backend security configuration and endpoint annotations for exact access rules.

## Repository structure

```text
.
├── backend/
│   ├── scripts/
│   │   ├── 01_schema_inv_tottus_db.sql
│   │   ├── migrations/
│   │   └── *.ps1
│   ├── src/main/
│   │   ├── java/
│   │   └── resources/
│   ├── src/test/
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── src/app/
│   ├── tests/
│   ├── playwright.config.ts
│   ├── Dockerfile
│   └── package.json
├── .env.example
├── docker-compose.yml
└── README.md
```

## REST API overview

| Route group | Purpose |
| --- | --- |
| `/api/inventario` | Inventory queries and summaries |
| `/api/productos` | Product catalog |
| `/api/sedes` | Stores |
| `/api/operaciones/ingresos` | Inbound operations |
| `/api/operaciones/egresos` | Outbound operations and approval workflow |
| `/api/traslados` | Transfer lifecycle |
| `/api/proveedores` | Suppliers |
| `/api/compras` | Procurement and purchase receipt |
| `/api/admin/bootstrap/global` | Token-protected global administrator initialization |

Consult the controller classes for HTTP methods, parameters, DTOs and required roles.

## Getting started

### Docker-based local environment

Requirements: Git, Docker Engine or Docker Desktop, and Docker Compose v2.

```bash
git clone https://github.com/JeamGr/Sistema-Inventario-Tottus.git
cd Sistema-Inventario-Tottus
```

1. Copy `.env.example` to `.env` (Windows PowerShell: `Copy-Item .env.example .env`).
2. Set unique local database passwords and a Base64-encoded JWT secret with at least 32 decoded bytes. Review the Compose configuration for the administrator bootstrap token. Never commit real secrets.
3. Start the database and wait for it to become healthy:

```bash
docker compose up -d mysql
docker compose ps
```

4. Initialize a fresh local database using `backend/scripts/01_schema_inv_tottus_db.sql`. Review the migration scripts in version order (V002–V008) and apply only those appropriate to your schema state. Some structures already exist in the consolidated schema; do not replay migrations blindly. Compose does not automatically import these SQL scripts.
5. Review the account provisioning scripts and global administrator bootstrap configuration to initialize authorized local users. Use synthetic test data only.
6. Build and start the remaining services:

```bash
docker compose up -d --build
docker compose ps
```

| Service | Default local address |
| --- | --- |
| Frontend | http://localhost:4200 |
| Backend | http://localhost:8080 |
| MySQL | localhost:3307 |

Stop services with `docker compose down`. Database data is retained in a named volume.

### Manual development

Install Java 21, a Node.js version supported by Angular 21, npm and MySQL. Initialize the database and supply datasource credentials and JWT configuration through environment variables as defined in `backend/src/main/resources/application.properties`.

Backend (Windows PowerShell):

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

On Linux/macOS use `./mvnw spring-boot:run`.

Frontend (separate terminal):

```bash
cd frontend
npm ci
npm start
```

## Software quality and testing

The repository contains 14 backend test classes and 18 Playwright specification files.

| Test area | Examples |
| --- | --- |
| Unit and service testing | Inventory operations, transfers, user management and DTO validation |
| Security testing | JWT, login attempt limiting, role authorization and store access |
| Integration and concurrency | HTTP security and MySQL concurrency scenarios |
| End-to-end testing | Login, store selector, inventory workflows, procurement and user management |
| UI quality | Accessibility with axe-core, responsive layouts and visual capture scenarios |
| Database checks | Schema consolidation and multi-store account verification scripts |

Run backend tests from `backend/`:

```powershell
.\mvnw.cmd test
```

Run frontend tests from `frontend/` with the local application and required test data available:

```bash
npm ci
npx playwright install
npx playwright test --project=chromium
npx playwright show-report
```

Some scenarios require a configured database, test users or running services. The presence of test files does not imply successful execution of every test.

## Academic context and contributors

Developed collaboratively by Computer Systems Engineering students as a retail inventory and software quality project.

This personal portfolio fork preserves the [original team repository](https://github.com/Doraemon1832/Sistema-Inventario-Tottus) and its development history. Refer to the Git history for recorded individual contributions.

## Project status

Academic implementation for demonstration and local development. Production deployment would require additional security, privacy, operational and acceptance validation. This is not an official Tottus application and does not imply affiliation with or endorsement by the company.
