<div align="center">

# SwiftRide ERP

**Vehicle rental, fleet management, booking and billing — built as a Laravel microservices platform.**

[![Live site](https://img.shields.io/badge/Live-swiftride--0tti.onrender.com-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://swiftride-0tti.onrender.com/)
[![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?style=flat-square&logo=laravel&logoColor=white)](https://laravel.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

</div>

## Overview

**SwiftRide ERP** is a distributed Enterprise Resource Planning platform designed for a regional vehicle rental and logistics company. It was built as a capstone project for a Microservices Architecture and Deployment course.

The system separates fleet inventory, customer relationships, reservations and financial billing into independent services. Each service runs in its own container and uses a dedicated PostgreSQL database. A React single-page application talks only to the API Gateway, which routes requests and enforces JWT-based access control.

**Live deployment:** [swiftride-0tti.onrender.com](https://swiftride-0tti.onrender.com/)

> The production site runs on Render's free tier. The first request after inactivity may take 30–50 seconds while the containers wake up.

## Architecture

```mermaid
flowchart TB
    UI[React 19 + Vite Frontend] --> Gateway[API Gateway]
    Gateway --> Auth[Auth Service]
    Gateway --> Fleet[Fleet Management Service]
    Gateway --> CRM[Customer Management Service]
    Gateway --> Booking[Booking Service]
    Gateway --> Billing[Billing Service]

    Booking -->|vehicle availability| Fleet
    Booking -->|customer & license verification| CRM
    Billing -->|booking details| Booking

    Auth --> DB[(PostgreSQL / Neon)]
    Fleet --> DB
    CRM --> DB
    Booking --> DB
    Billing --> DB
```

Each service owns its own logical database and schema. Local Docker Compose runs one PostgreSQL container and gives each service its own database URL; production uses Neon Serverless PostgreSQL with schema-based isolation.

| Service | Responsibility |
| --- | --- |
| **API Gateway** | Public entry point, request routing and token validation |
| **Auth Service** | JWT authentication, users, roles and RBAC |
| **Fleet Management** | Vehicle records, availability status and maintenance logs |
| **Customer Management (CRM)** | Customer profiles, driver's license records and verification |
| **Booking Service** | Reservation orchestration, date ranges and premium add-ons; queries Fleet and CRM |
| **Billing Service** | Automated invoice generation, tax and add-on calculations, payments, refunds and receipts |
| **Frontend** | React 19 SPA with dashboards, management tables, modals, role-aware navigation and theme switching |

## Features

- **Fleet inventory** — register vehicles, track daily rates and manage `Available`, `Rented` and `Maintenance` states
- **Customer management** — maintain customer records, attach driver's licenses and verify eligibility before booking
- **Reservations** — create bookings with rental dates, vehicle selection, customer validation and premium add-ons
- **Billing and payments** — automatically generated invoices with itemized rates and add-ons, tax calculation, partial or full payments, refunds and receipts
- **Authentication and roles** — JWT login with role-based access for Administrator, Dispatcher, Accountant and Mechanic
- **Modern frontend** — responsive dashboards, light/dark theme, searchable data tables and modal workflows
- **Deployment ready** — Docker Compose for local development and a Render Blueprint backed by Neon Serverless PostgreSQL

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7, Axios, JavaScript/JSX |
| Backend | Laravel 11, PHP 8, REST APIs, JWT |
| Databases | PostgreSQL (one database per service), Neon Serverless PostgreSQL in production |
| Local orchestration | Docker, Docker Compose |
| Production | Render Blueprints, Docker web services |
| Documentation | Mermaid architecture and ER diagrams, API guides, business docs |

## Repository structure

```text
.
├── frontend/          # React + Vite single-page application
├── gateway/           # API Gateway
├── auth/              # Authentication and RBAC service
├── fleet/             # Fleet Management service
├── crm/               # Customer Management service
├── booking/           # Reservation orchestration service
├── billing/           # Invoicing and payments service
├── docs/              # Business, technical, deployment and API documentation
├── assets/            # Shared project assets
├── docker-compose.yml # Local multi-service stack
├── render.yaml        # Render Blueprint
└── .env.example       # Required environment variable names
```

## Run locally

### Prerequisites

- Docker Desktop with Docker Compose
- Git

### Steps

1. Clone the repository and open the project folder.

   ```bash
   git clone https://github.com/jegs-sildora/swiftride.git
   cd swiftride
   ```

2. Create `.env` from `.env.example` and fill in the values.

   ```powershell
   Copy-Item .env.example .env
   ```

   ```bash
   cp .env.example .env
   ```

   Provide the PostgreSQL credentials, the per-service database URLs expected by Compose (`AUTH_DATABASE_URL`, `FLEET_DATABASE_URL`, `CRM_DATABASE_URL`, `BOOKING_DATABASE_URL`, `BILLING_DATABASE_URL`), Laravel `APP_KEY` values for each service, `JWT_SECRET`, service URLs and `VITE_API_GATEWAY_URL`. Generate Laravel keys with `php artisan key:generate --show` where needed.

3. Build and start the containers.

   ```bash
   docker compose up --build -d
   ```

4. Seed the databases.

   ```bash
   docker compose exec -T auth php artisan db:seed
   docker compose exec -T fleet php artisan db:seed
   docker compose exec -T crm php artisan db:seed
   docker compose exec -T booking php artisan db:seed
   docker compose exec -T billing php artisan db:seed
   ```

5. Open the application.

   | Application | URL |
   | --- | --- |
   | Frontend | `http://localhost:3000` |
   | API Gateway | `http://localhost:8000` |
   | Auth service | `http://localhost:8005` |
   | Fleet service | `http://localhost:8001` |
   | CRM service | `http://localhost:8002` |
   | Booking service | `http://localhost:8003` |
   | Billing service | `http://localhost:8004` |

6. Stop the stack.

   ```bash
   docker compose down
   ```

   Add `-v` to remove local database volumes.

## Environment variables

| Variable | Used by |
| --- | --- |
| `DB_USER`, `DB_PASSWORD` | Local PostgreSQL container |
| `AUTH_DATABASE_URL`, `FLEET_DATABASE_URL`, `CRM_DATABASE_URL`, `BOOKING_DATABASE_URL`, `BILLING_DATABASE_URL` | Per-service PostgreSQL connections used by Docker Compose |
| `GATEWAY_APP_KEY`, `FLEET_APP_KEY`, `CRM_APP_KEY`, `BOOKING_APP_KEY`, `BILLING_APP_KEY` | Laravel application keys |
| `JWT_SECRET` | Token signing and validation |
| `GATEWAY_APP_URL`, `FLEET_APP_URL`, `CRM_APP_URL`, `BOOKING_APP_URL`, `BILLING_APP_URL` | Inter-service and frontend API URLs |
| `VITE_API_GATEWAY_URL` | Frontend API base URL |

Never commit a populated `.env` file.

## User roles

| Role | Access |
| --- | --- |
| **Administrator** | Full access to all modules |
| **Dispatcher** | Overview, Fleet Manager, Customer Directory and Bookings |
| **Accountant** | Overview and Billing & Accounts |
| **Mechanic** | Overview and Fleet Manager for maintenance work |

The deployed demo includes a role selector in the profile menu for testing permissions without logging out.

## Production deployment

The repository includes a [`render.yaml`](render.yaml) Blueprint for deploying the backend services and frontend to Render. Databases are hosted with Neon Serverless PostgreSQL. Configure the environment variables from `.env.example` in the Render dashboard and import the Blueprint to create the services.

## Documentation

- [Usage guide](docs/usage.md)
- [Demo script](docs/demo_script.md)
- [Business documentation](docs/business_documentation.md)
- [Technical documentation](docs/technical_documentation.md)
- [Deployment guide](docs/deployment.md)
- [Product requirements](docs/PRD.md)
- [Team roster and contributions](docs/team_roster.md)
- Service API references: [Gateway & Auth](docs/gateway-auth-service.md), [Fleet](docs/fleet-service.md), [CRM](docs/crm-service.md), [Booking](docs/booking-service.md), [Billing](docs/billing-service.md)

## Team

SwiftRide ERP was built as a team capstone project. Individual contributions are itemized in [`docs/team_roster.md`](docs/team_roster.md).

## Author

**Jegrick A. Sildora** — Full Stack Developer

- Portfolio: [jegrick-sildora.netlify.app](https://jegrick-sildora.netlify.app/)
- GitHub: [github.com/jegs-sildora](https://github.com/jegs-sildora)
- Email: [jegs.sildora@gmail.com](mailto:jegs.sildora@gmail.com)
