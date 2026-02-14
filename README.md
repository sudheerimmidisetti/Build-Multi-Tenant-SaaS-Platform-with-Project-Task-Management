# Build Multi-Tenant SaaS Platform with Project & Task Management

------------------------------------------------------------------------

## Overview

A production-ready multi-tenant SaaS platform that allows organizations
(tenants) to securely manage users, projects, and tasks within isolated
environments.

Implements: - Role-Based Access Control (Super Admin, Tenant Admin,
User) - JWT Authentication - Audit Logging - Dockerized Deployment -
Health Monitoring

------------------------------------------------------------------------

## Core Features

-   Multi-tenant architecture with strict isolation
-   Role-based access control (RBAC)
-   Tenant lifecycle management
-   User CRUD management
-   Project & Task management
-   Audit logging system
-   JWT secure authentication
-   Protected frontend routes
-   Docker Compose deployment

------------------------------------------------------------------------

## Technology Stack

### Frontend

-   React 18
-   Vite
-   Axios
-   React Router DOM v6
-   Custom CSS

### Backend

-   Node.js 18
-   Express.js
-   PostgreSQL (pg)
-   JWT
-   bcrypt

### Database

-   PostgreSQL 15

### DevOps

-   Docker
-   Docker Compose
-   Health Checks

------------------------------------------------------------------------

## System Architecture

Three-tier architecture:

Frontend (React)\
↓\
Backend (Node.js + Express)\
↓\
PostgreSQL Database

------------------------------------------------------------------------

# Complete Project Structure

    Build-Multi-Tenant-SaaS-Platform/
    │
    ├── backend/
    │   ├── Dockerfile
    │   ├── package.json
    │   │
    │   ├── migrations/
    │   │   ├── 001_create_tenants.sql
    │   │   ├── 002_create_users.sql
    │   │   ├── 003_create_projects.sql
    │   │   ├── 004_create_tasks.sql
    │   │   ├── 005_create_audit_logs.sql
    │   │   └── 006_seed_data.sql
    │   │
    │   ├── seeds/
    │   │   └── seed_data.sql
    │   │
    │   └── src/
    │       ├── app.js
    │       ├── server.js
    │       │
    │       ├── config/
    │       │   ├── db.js
    │       │   └── jwt.js
    │       │
    │       ├── controllers/
    │       │   ├── auth.controller.js
    │       │   ├── tenant.controller.js
    │       │   ├── user.controller.js
    │       │   ├── project.controller.js
    │       │   └── task.controller.js
    │       │
    │       ├── routes/
    │       │   ├── auth.routes.js
    │       │   ├── tenant.routes.js
    │       │   ├── user.routes.js
    │       │   ├── project.routes.js
    │       │   ├── task.routes.js
    │       │   └── health.routes.js
    │       │
    │       ├── middleware/
    │       │   ├── auth.middleware.js
    │       │   ├── role.middleware.js
    │       │   └── tenant.middleware.js
    │       │
    │       ├── services/
    │       │   ├── auth.service.js
    │       │   ├── tenant.service.js
    │       │   ├── user.service.js
    │       │   ├── project.service.js
    │       │   ├── task.service.js
    │       │   └── audit.service.js
    │       │
    │       ├── utils/
    │       │   ├── password.js
    │       │   └── response.js
    │       │
    │       └── scripts/
    │           └── generate-hashes.js
    │
    ├── frontend/
    │   ├── Dockerfile
    │   ├── index.html
    │   ├── package.json
    │   ├── vite.config.js
    │   ├── SaasPlatform.png
    │   │
    │   └── src/
    │       ├── main.jsx
    │       ├── App.jsx
    │       ├── styles.css
    │       │
    │       ├── api/
    │       │   ├── auth.api.js
    │       │   └── client.js
    │       │
    │       ├── auth/
    │       │   ├── AuthContext.jsx
    │       │   ├── ProtectedRoute.jsx
    │       │   └── RoleProtectedRoute.jsx
    │       │
    │       ├── components/
    │       │   ├── Navbar.jsx
    │       │   ├── DashboardNavbar.jsx
    │       │   ├── EditTenantModal.jsx
    │       │   ├── ProjectModal.jsx
    │       │   ├── TaskModal.jsx
    │       │   ├── UserModal.jsx
    │       │   └── CSS files
    │       │
    │       ├── pages/
    │       │   ├── Home.jsx
    │       │   ├── Login.jsx
    │       │   ├── Register.jsx
    │       │   ├── Dashboard.jsx
    │       │   ├── Projects.jsx
    │       │   ├── ProjectDetails.jsx
    │       │   ├── Tasks.jsx
    │       │   ├── Users.jsx
    │       │   ├── Tenants.jsx
    │       │   ├── Settings.jsx
    │       │   ├── Profile.jsx
    │       │   └── CSS files
    │       │
    │       └── utils/
    │           └── token.js
    │
    ├── docs/
    │   ├── API.md
    │   ├── PRD.md
    │   ├── architecture.md
    │   ├── research.md
    │   ├── technical-spec.md
    │   └── images/
    │       └── system-architecture.png
    │
    ├── docker-compose.yml
    ├── submission.json
    └── README.md

------------------------------------------------------------------------

## Access

- Frontend → http://localhost:3000\
- Backend → http://localhost:5000\
- Health Check → http://localhost:5000/api/health

------------------------------------------------------------------------

## Environment Variables

``` env
# App
NODE_ENV=development
PORT=5000

# Database
DATABASE_URL=postgres://postgres:postgres@database:5432/saas_db

# JWT
JWT_SECRET=supersecretjwtkey
JWT_EXPIRES_IN=24h
```

------------------------------------------------------------------------

## Demo Credentials

| Role         | Email                 | Password  |
|--------------|-----------------------|-----------|
| Super Admin  | superadmin@system.com | Admin@123 |
| Tenant Admin | admin@demo.com        | Demo@123  |
| User         | user1@demo.com        | User@123  |
| User         | user2@demo.com        | User@123  |

------------------------------------------------------------------------
