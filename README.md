# React + NestJS + Prisma Boilerplate

## About

This repository is maintained as a reusable full-stack boilerplate intended for professional web application development.

Its goal is to provide a consistent architecture, development workflow and project structure that can be reused across multiple client projects while following modern software engineering practices.

---

## Philosophy

This boilerplate evolves through real-world client projects.

Instead of creating a new architecture for every application, the goal is to continuously improve a single, well-tested foundation that can be reused across multiple projects.

Every improvement becomes part of the boilerplate, making future development faster, more consistent and easier to maintain.

---

## Tech Stack

* React (Vite)
* NestJS
* Prisma ORM
* PostgreSQL
* Docker Compose
* TypeScript

---

This repository serves as a reusable foundation for future client projects.

During development:

* PostgreSQL runs in Docker.
* React runs locally using Vite.
* NestJS runs locally in development mode.

The project is designed to be extended with additional Docker services (backend and frontend) when needed.

---

# Project Structure

```text
project/
│
├── frontend/
├── backend/
│   ├── prisma/
│   └── src/
├── FEATURES/
│   ├── README.md
│   ├── HISTORY.md
│   ├── TEMPLATE.md
│   └── ...
├── docker-compose.yml
├── CLAUDE.md
├── README.md
├── .env.example
└── .gitignore
```

---

# Requirements

* Node.js 20+
* npm
* Docker Desktop (Windows) or Docker Engine + Docker Compose (Linux)

---

# Quick Start

## 1. Clone the repository

```bash
git clone <repository-url>
cd <project-folder>
```

---

## 2. Create the environment file

```bash
cp .env.example .env
```

Update the values as required.

---

## 3. Start PostgreSQL

```bash
docker compose up -d
```

Verify that the container is running:

```bash
docker compose ps
```

---

## 4. Install dependencies

Backend:

```bash
cd backend
npm install
```

Frontend:

```bash
cd ../frontend
npm install
```

---

## 5. Configure Prisma

From the `backend` directory:

Create and apply the initial migration:

```bash
npx prisma migrate dev --name init
```

Generate the Prisma Client:

```bash
npx prisma generate
```

(Optional) Open Prisma Studio:

```bash
npx prisma studio
```

---

## 6. Start the application

Backend:

```bash
cd backend
npm run start:dev
```

Frontend:

```bash
cd frontend
npm run dev
```

---

# Docker

Currently Docker is responsible only for PostgreSQL.

Future versions of this boilerplate may also include:

* Frontend
* Backend
* Reverse Proxy
* Monitoring services
* Additional infrastructure services

without requiring changes to the PostgreSQL configuration.

---

# Database

Database schema is managed exclusively through Prisma.

Workflow:

```text
schema.prisma
        │
        ▼
Prisma Migration
        │
        ▼
PostgreSQL
```

Never modify the database manually.

Always use Prisma Migrations to evolve the database schema.

---

# Features

Project functionality is documented inside the `FEATURES` directory.

Contents:

* `README.md` — explains the feature documentation workflow.
* `HISTORY.md` — chronological history of implemented features.
* `TEMPLATE.md` — template used when documenting new features.

Every implemented feature receives its own Markdown document.

---

# Documentation

Project conventions are documented in:

* `CLAUDE.md`
* `FEATURES/`

---

# Local Development Workflow

1. Start PostgreSQL.
2. Install project dependencies.
3. Run Prisma migrations.
4. Start the backend.
5. Start the frontend.
6. Implement new features.
7. Update feature documentation.
8. Commit changes.

---

# Future Improvements

This boilerplate is intended to grow continuously with reusable functionality such as:

* Authentication
* Authorization
* User Management
* Role-Based Access Control (RBAC)
* Logging
* Email Integration
* Notifications
* Background Jobs
* Testing
* Dockerized Deployment
* CI/CD Pipelines
* Monitoring
* API Documentation
* Rate Limiting
* Audit Logs
* Multi-tenancy
* Internationalization (i18n)

Each improvement should remain modular and reusable across future projects.

---

# Author

Created and maintained by **Alexandra Statie**.

This boilerplate is part of my personal full-stack development workflow and evolves continuously through real-world projects.

* GitHub: https://github.com/ast511

