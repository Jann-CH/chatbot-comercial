# 🤖 Chatbot Comercial (Pymio) — Conversational Booking SaaS & AI Engine

[![CI/CD Pipeline](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-blue?logo=githubactions&logoColor=white)](#)
[![Deployment](https://img.shields.io/badge/Deploy-Azure%20Web%20Apps%20%7C%20Docker%20Hub-0078D4?logo=microsoftazure&logoColor=white)](#)
[![Backend](https://img.shields.io/badge/Backend-FastAPI%200.110%20%7C%20Python%203.11-009688?logo=fastapi&logoColor=white)](#)
[![Frontend](https://img.shields.io/badge/Frontend-Next.js%2016%20%7C%20React%2019%20%7C%20Tailwind%20v4-black?logo=nextdotjs&logoColor=white)](#)
[![Database](https://img.shields.io/badge/Persistence-PostgreSQL%2016%20%7C%20Redis%207-336791?logo=postgresql&logoColor=white)](#)
[![Scheduler](https://img.shields.io/badge/Scheduler-Celery%20%7C%20Crontab%20Beat-37814A?logo=celery&logoColor=white)](#)
[![WhatsApp](https://img.shields.io/badge/Channel-WhatsApp%20Cloud%20API%20v25-25D366?logo=whatsapp&logoColor=white)](#)
[![Testing](https://img.shields.io/badge/Testing-Pytest%20%7C%20Playwright%20E2E-darkgreen?logo=pytest&logoColor=white)](#)

> Enterprise multi-tenant conversational commerce platform and management dashboard for small and medium enterprises (beauty salons, health clinics, workshops). Orchestrates appointment booking via WhatsApp Cloud API, automated T-24h multi-tier reminders, Google Calendar 2-way sync, and real-time business intelligence tracking 50 analytical KPIs.
>
> 🌐 **Language / Idioma:** [English Documentation](#-english-documentation) | [Documentación en Español](#-documentación-en-español)

---

## 🌐 English Documentation

### 1. Executive Summary & Business Problem
Small service businesses lose up to **30% of potential bookings** when customers reach out outside business hours or while staff are busy attending other clients. Furthermore, client no-shows result in unrecoverable operational downtime.

**Chatbot Comercial (Pymio)** solves this through an end-to-end multi-tenant automation architecture:
- **24/7 Conversational Self-Service:** Customers interact via official WhatsApp interactive lists and buttons to browse service catalogs, inspect real-time slot availability, and schedule appointments without human intervention.
- **4-Tier Automated Reminder Engine:** Daily Celery Beat workers dispatch automated reminders at 9:00 AM (local business timezone) and 2 hours prior to appointments, reducing no-shows and supporting one-touch customer confirmation or cancellation.
- **Human Handover Protocol:** Seamless bidirectional proxy bridging customers with business owners upon complex queries, allowing staff to take over conversations using short ID tags (`<id> your message` / `<id> #fin`).
- **Real-Time Analytics & BI Dashboard:** Tracks 50 operational metrics (12 MVP core KPIs + 38 extended metrics) covering conversion funnels, nocturnal appointment rates, bot autonomy, and CSAT.

---

### 2. Monorepo Architecture & Team Governance

The repository is structured as a cross-functional monorepo enforcing domain boundaries and branch protections:

```
chatbot-comercial/
├── .devcontainer/        # Dockerized VS Code DevContainer environment
├── .github/
│   ├── workflows/        # CI/CD, automatic Project Board sync, strict role checks
│   └── CODEOWNERS        # Dynamic area-based review assignments
├── backend/              # FastAPI 0.110 REST API, SQLAlchemy models, Celery tasks
├── frontend/             # Next.js 16 App Router, NextAuth v5, Tailwind CSS v4, Recharts
├── data_analyst/         # Analytics documentation, Mermaid diagrams, DB schemas
├── infra/                # Docker Compose production definitions
├── qa/                   # Playwright E2E suites and Postman / Newman collections
└── ux-ui/                # Design tokens, user journeys, wireframes
```

#### Strict Engineering Governance & Security
- **Dynamic Role Enforcement (`strict-roles.yml`):** Cross-checks pull request diffs against `.github/CODEOWNERS`. Contributors are restricted to modifying files within their assigned domains (`/backend/`, `/frontend/`, `/qa/`, `/data_analyst/`, `/infra/`).
- **Automated GraphQL Project Board (`auto-move-issues.yml`):** Automatically transitions cards across a 6-stage lifecycle on GitHub Projects v2:
  $$\text{BACKLOG} \longrightarrow \text{READY} \longrightarrow \text{IN PROGRESS} \longrightarrow \text{IN REVIEW} \longrightarrow \text{QA APPROVED} \longrightarrow \text{DONE}$$
- **Multi-Tenant JWT Security & Whitelist:** Frontend authentication (NextAuth v5 + Google OAuth2) performs server-side verification against an internal PostgreSQL tenant whitelist, issuing signed JWTs embedded with `business_id` claims.

---

### 3. Core Architectural Modules

#### A. Conversational State Machine (Redis & Meta API)
- **Asynchronous Webhook Engine:** Built on FastAPI with SHA-256 payload verification and intelligent prefix sanitization for international telephone formats.
- **Ephemeral State Tracking:** Redis session manager maintains customer multi-step state machines with automated 24-hour TTL expiration.
- **Interactive UI Support:** Dispatches native WhatsApp buttons (quick replies) and interactive selection lists (up to 10 rows).

#### B. 4-Tier Automated Reminder Architecture
To eliminate customer drop-offs and prevent Meta 24-hour window policy violations, Celery tasks execute a 4-level fallback strategy:
1. **Tier 1 (Paid Meta Template):** Triggered if the tenant has official paid templates activated (bypasses 24h window restrictions).
2. **Tier 2 (24-Hour Active Window):** Verifies via `func.max(Event.timestamp)` if the customer sent an inbound message within 24h; sends native interactive confirmation buttons.
3. **Tier 3 (Alternative Channels):** Dispatches SMS or Email reminders if alternative delivery flags are enabled in the tenant configuration.
4. **Tier 4 (Owner Fallback Alert):** Alerts the business owner via direct WhatsApp notification with full customer and slot details to enable manual follow-up.

#### C. Real-Time BI & 50 Metrics Engine
- **Event-Driven Telemetry:** Uses `log_event()` fire-and-forget logging to persist 10 discrete user interactions into PostgreSQL JSONB partitions.
- **Automated Thresholds & Alerting:** Configurable warning and critical thresholds per business tenant (`metric_thresholds`), returning deterministic health indicators (`ok`, `warning`, `critical`).
- **Core Metrics Tracked:**
  - *Conversion Rate:* Starts $\to$ Appointment created.
  - *Bot Autonomy Rate:* Percentage of appointments booked without staff intervention.
  - *Nocturnal Revenue Rate:* Bookings completed between 20:00 and 08:00 hs.
  - *No-Show & Late Cancellation Rates:* Quantifying unfulfilled calendar allocations.
  - *CSAT & NPS:* In-app rating scoring (1 to 5) segmented by conversation outcome.

---

### 4. Tech Stack Specification

| Area | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Backend API** | FastAPI | `0.110.0` | High-performance async Python web framework |
| **Data Validation** | Pydantic / Settings | `v2.6.4` | Strict type schema validation & configuration loading |
| **ORM & Persistence** | SQLAlchemy / Alembic | `2.0.28` / `1.13` | Relational mapping, connection pooling & migrations |
| **Primary Database** | PostgreSQL | `16-alpine` | Multi-tenant relational storage & JSONB event logs |
| **Cache & Broker** | Redis | `7-alpine` | Session state tracking and Celery task message broker |
| **Task Queue** | Celery & Crontab Beat | `5.3+` | Scheduled reminder worker and periodic background jobs |
| **Calendar Sync** | Google Calendar API | `v3` | Bi-directional appointment synchronization & collision check |
| **Frontend Framework**| Next.js (App Router) | `16.2.9` | React 19 server-side rendered application |
| **Styling & UI Kit** | Tailwind CSS / Base UI| `v4.3` / `1.5` | Accessible component primitives and custom themes |
| **Client Auth** | NextAuth.js (Auth.js)| `5.0-beta.31` | Google OAuth2 integration and backend token bridge |
| **Data Visualization**| Recharts | `3.10.0` | Interactive charts (Funnels, Gauges, Bar & Pie analytics) |
| **End-to-End QA** | Playwright | `1.62.0` | Automated headless and headed browser validation |
| **API Testing** | Pytest / Postman | `8.1.1` / `v2.1` | Unit test suite and automated regression collections |

---

### 5. Local Setup & Quick Start

#### Option A: Docker Compose (All-in-One Local Cluster)
```bash
# 1. Clone the repository
git clone https://github.com/dgimenezdeveloper/chatbot-comercial.git
cd chatbot-comercial

# 2. Configure environment files
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local

# 3. Boot all 6 containerized services
docker compose up -d --build

# 4. Apply database migrations and seed realistic demo data
docker compose exec api alembic upgrade head
docker compose exec api python -m app.data_seed --enriched
```

The system will be accessible on:
- **Frontend Dashboard:** [http://localhost:3000](http://localhost:3000)
- **FastAPI Interactive Docs (Swagger):** [http://localhost:8000/docs](http://localhost:8000/docs)
- **API Health Check:** [http://localhost:8000/health](http://localhost:8000/health)

#### Option B: Running Automated Test Suites
```bash
# Execute backend unit test suite (Pytest)
docker compose exec api pytest backend/tests/ -v

# Execute E2E Playwright tests (Frontend & API integration)
cd qa/playwright
pnpm install
pnpm test
```

---

## 🇪🇸 Documentación en Español

### 1. Resumen Ejecutivo y Problema del Negocio
Los comercios de servicios (peluquerías, barberías, centros odontológicos, talleres) pierden hasta un **30% de sus potenciales clientes** al no poder contestar llamadas o mensajes de WhatsApp en horario de atención o durante la noche. Además, el ausentismo sin previo aviso (*no-show*) genera pérdidas operativas directas.

**Chatbot Comercial (Pymio)** resuelve esta problemática mediante:
- **Atención Conversacional 24/7:** El cliente agenda su turno de forma autónoma desde WhatsApp mediante menús interactivos, seleccionando servicios, fecha y horarios disponibles sin demoras.
- **Sistema de Recordatorios Automáticos en 4 Niveles:** Mediante tareas programadas con Celery Beat, se envían recordatorios a las 9:00 AM del día previo y 2 horas antes de la cita, permitiendo al cliente confirmar o cancelar con un solo botón.
- **Protocolo de Derivación a Humano (Handover):** Si el cliente requiere atención personalizada, el bot crea un proxy en Redis con un ID corto (ej: `#100`), notificando al dueño por WhatsApp para que responda o cierre la atención manual.
- **Panel Administrativo con 50 Métricas de Negocio:** Monitoreo en tiempo real de tasa de conversión, facturación nocturna recuperada, recurrencia de clientes y satisfacción CSAT.

---

### 2. Estructura del Monorepo y Gobernanza Ágil

El repositorio se gestiona bajo una arquitectura Monorepo estructurada por responsabilidades funcionales:

```
chatbot-comercial/
├── backend/              # API REST en FastAPI, modelos SQLAlchemy, tareas Celery
├── frontend/             # Panel SaaS en Next.js 16, React 19, NextAuth v5, Tailwind v4
├── data_analyst/         # Documentación de métricas, esquemas de BD y diagramas Mermaid
├── infra/                # Manifiestos de orquestación Docker Compose y despliegue
├── qa/                   # Suites de testing automatizado con Playwright y Postman
├── ux-ui/                # Guías de diseño, wireframes y flujos de usuario
└── .github/              # Automatizaciones de tablero Kanban y control estricto de roles
```

- **Aislamiento Estricto de Roles (`strict-roles.yml`):** Valida que cada desarrollador solo modifique archivos dentro de las rutas asignadas en el archivo `.github/CODEOWNERS`.
- **Automatización del Tablero Kanban:** El workflow `.github/workflows/auto-move-issues.yml` utiliza la API GraphQL de GitHub Projects v2 para mover issues y pull requests entre 6 estados (`Backlog`, `Ready`, `In Progress`, `In Review`, `QA Approved`, `Done`).
- **Seguridad Multi-Tenant:** Validación estricta por lista blanca en PostgreSQL para inicios de sesión con Google OAuth2, generando JWTs firmados con claim de comercio (`business_id`).

---

### 3. Módulos Técnicos Principales

1. **Motor Conversacional de WhatsApp:** Integración con Meta Cloud API v25.0, gestión de estados de usuario en memoria con Redis y resolución de solapamientos de turnos con precisión de minutos.
2. **Sincronización con Google Calendar:** Integración bidireccional mediante Service Accounts de Google para consultar disponibilidad (*FreeBusy*) y reflejar citas creadas o canceladas en tiempo real.
3. **Scheduler de Recordatorios con Celery:** Ejecución desacoplada con 4 niveles de contingencia:
   - *Nivel 1:* Template oficial pago de Meta (sin límite de 24 hs).
   - *Nivel 2:* Mensaje de texto dentro de ventana activa de 24 hs.
   - *Nivel 3:* Canales alternativos (SMS o Email).
   - *Nivel 4:* Notificación directa al WhatsApp del dueño para gestión manual.
4. **Motor de Métricas (50 Indicadores):** Pipeline de telemetría con 10 eventos instrumentados que calculan métricas de conversión, deserción por paso, fallbacks de lenguaje y satisfacción en tiempo real.

---

### 4. Puesta en Marcha Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/dgimenezdeveloper/chatbot-comercial.git
cd chatbot-comercial

# 2. Configurar variables de entorno
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local

# 3. Levantar los 6 servicios en Docker
docker compose up -d --build

# 4. Ejecutar migraciones y poblar datos de prueba
docker compose exec api alembic upgrade head
docker compose exec api python -m app.data_seed --enriched
```

---

## 👥 Lead Maintainers & Engineering Team

- **Darío Giménez** — *Full-Stack Engineer, DevOps & Repository Lead*  
  [GitHub](https://github.com/dgimenezdeveloper) • [LinkedIn](https://www.linkedin.com/in/daseg/)
- **Roberto Rossa** — *Project Lead & Backend Architect*  
  [GitHub](https://github.com/rcrossa)

---

## 📄 License
This project is licensed under the **MIT License**. See the repository settings for details.
