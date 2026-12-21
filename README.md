# 🧠 NomoAI — Backend API (Graduation project at the Information Technology Institute (ITI)).

The core backend of **NomoAI**, an AI-powered platform that delivers home speech-therapy sessions for children with speech impairments, particularly children with Down syndrome, under the supervision of specialized doctors. It is built with **ASP.NET Core 8**, **Vertical Slice Architecture**, and **CQRS**, and it orchestrates a Python **FastAPI** AI service that uses **RAG** for session planning, attempt evaluation, and summaries.

| Repository | Description |
|---|---|
| **[NomoAI-Backend](https://github.com/KHALEDMO07/NomoAI-Backend)** | ASP.NET Core API (this repo) |
| [NomoAiFrontEnd](https://github.com/NOMO-AI-2026/NomoAiFrontEnd) | React web app for doctors, parents, and admins |
| [Nomo-ai-service](https://github.com/NOMO-AI-2026/Nomo-ai-service) | FastAPI AI Core (RAG, speech analysis, adaptive engine) |

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![MediatR](https://img.shields.io/badge/CQRS-MediatR-0A66C2)
![Hangfire](https://img.shields.io/badge/Hangfire-1.8-2C3E50)
![Redis](https://img.shields.io/badge/Redis-Upstash-DC382D?logo=redis&logoColor=white)
![xUnit](https://img.shields.io/badge/Tests-xUnit-5E1F87)

---

## 🏛️ System Architecture

```text
React web app  →  NomoAI ASP.NET Core API  →  FastAPI AI Core
                        │                          │
                   SQL Server, Redis         OpenRouter / Qdrant / Whisper
```

Clients never call the AI service directly. The API attaches a shared service key (`X-AI-Service-Key`), forwards a correlation ID, and owns all persistence. See [docs/ai-core-integration.md](docs/ai-core-integration.md).

## ✨ Features

- **Role-based access** — `Doctor`, `Parent`, and `Admin` roles with JWT access tokens and refresh tokens
- **Auth flows** — register, login, logout, refresh, email confirmation, forgot/reset password, change password and email, with **email OTP** (Redis-backed) and rate limits on resends
- **Doctor verification** — doctors upload license documents; admins accept or reject them and toggle approval
- **Children management** — add, update, and delete children, assign a child to a parent, and track **speech-level history**
- **Activities** — doctors create activities per child (words, sounds, and more) with a gate that decides whether a session can start
- **AI-powered sessions** — plan a session with RAG, run it step by step, evaluate each spoken attempt (audio upload), adapt difficulty, and generate a summary
- **Doctor review** — doctors review session summaries and add notes per child
- **Dashboards** — dedicated doctor, parent, and admin dashboards with system analytics
- **Payments & credits** — subscription plans, doctor credit wallet, **Paymob** quick payment links with webhook, and transaction history
- **Support tickets** — users open tickets; admins handle them
- **Background jobs** — Hangfire (for example, expiring payment links); dashboard at `/jobs`
- **Health checks** — `/health/ai` reports the AI service status without leaking secrets

## 🧰 Tech Stack

| Area | Technologies |
|---|---|
| Framework | ASP.NET Core 8 (Minimal APIs), C# |
| Architecture | Vertical Slice Architecture, CQRS with **MediatR**, pipeline validation behavior |
| Validation & mapping | FluentValidation, AutoMapper |
| Data | EF Core 8, SQL Server, LINQ |
| Auth | ASP.NET Core Identity, JWT Bearer, refresh tokens |
| Caching / OTP | Redis (Upstash) via StackExchange.Redis |
| Background jobs | Hangfire (SQL Server storage) |
| Payments | Paymob |
| Email | MailKit (SMTP) with HTML templates |
| AI integration | Typed HTTP client to FastAPI, retries, health check |
| Testing | xUnit, `Microsoft.AspNetCore.Mvc.Testing`, EF Core InMemory |
| Deployment | AWS Elastic Beanstalk scripts, nginx config |

## 🗂️ Project Structure

Features are organized as **vertical slices**: each use case (for example `Login User` or `AddPlan`) keeps its endpoint, request, handler, and validator together.

```text
NomoAI-Backend/
├── NomoAI.API/
│   ├── Features/            # One folder per feature, one slice per use case
│   │   ├── Auth/  Children/  Activities/  Sessions/  Payment/  Plans/
│   │   ├── DoctorDashboard/  ParentDashboard/  AdminDashboard/  Admin/
│   │   └── DoctorNotes/  SpeechLevels/  Profile/  Support/  Parents/
│   ├── Domain/              # Entities and enums
│   ├── Infrastructure/      # AI client, Paymob, email, background jobs
│   ├── Common/              # Behaviors, options, JWT, Redis, OTP, abstractions
│   └── Persistence/         # AppDbContext
├── NomoAI.API.Tests/        # Unit and integration tests
├── docs/                    # AI integration and Sessions module guides
└── scripts/                 # AWS Elastic Beanstalk deploy helpers
```

## 🔌 API Overview

Routes live under `/api`. Most require a JWT (`Authorization: Bearer <token>`).

| Area | Examples |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login` (plus refresh, confirm email, reset password) |
| Profile | `GET/PUT /api/me/profile`, `DELETE /api/me/account` |
| Children | `POST /api/children`, `GET /api/parent/children`, `GET /api/Doctor/Children`, `PUT /api/children/{childId}/parent` |
| Notes | `GET/POST /api/children/{childId}/notes`, `PUT/DELETE /api/notes/{noteId}` |
| Activities | `GET /api/children/{childId}/activities`, create, update, delete |
| Sessions | start a session, `GET /api/sessions/{sessionId}/runtime`, submit attempts, `POST .../steps/continue`, session history and summaries |
| AI proxy | `POST /api/sessions/ai/plan`, `/evaluate` (multipart audio), `/summary` |
| Dashboards | `GET /api/doctor/dashboard`, `GET /api/parent/dashboard` |
| Plans & payments | `GET/POST/PUT/DELETE /api/plans`, `POST /api/payments/quick-link`, `POST /api/payments/paymob/webhook` |
| Support | `POST /api/support/tickets`, `GET /api/support/tickets/me` |
| Admin | `/api/admin/doctors`, `/api/admin/parents`, `/api/admin/support/tickets`, `GET /api/admin/analytics/overview` |

The full contract is in **Swagger UI** at `/swagger` when the API is running.

## 🚀 Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server
- A Redis instance (for example [Upstash](https://upstash.com))
- An SMTP account (for example, Gmail with an app password)
- The [AI service](https://github.com/NOMO-AI-2026/Nomo-ai-service) running locally or deployed
- (Optional) a Paymob account for payments

### 1. Clone

```bash
git clone https://github.com/KHALEDMO07/NomoAI-Backend.git
cd NomoAI-Backend/NomoAI.API
```

### 2. Configure secrets

Do **not** put real secrets in `appsettings.json`. Use user secrets locally and environment variables in deployment.

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=NomoAI;Trusted_Connection=True;TrustServerCertificate=True;"
dotnet user-secrets set "Jwt:Key" "a-long-random-secret-at-least-32-characters"
dotnet user-secrets set "Email:Username" "your-email@example.com"
dotnet user-secrets set "Email:Password" "your-smtp-app-password"
dotnet user-secrets set "Email:FromAddress" "your-email@example.com"
dotnet user-secrets set "UpstashRedis:Endpoint" "your-redis-host"
dotnet user-secrets set "UpstashRedis:Password" "your-redis-password"
dotnet user-secrets set "EmailOtp:HashKey" "a-long-random-secret"
dotnet user-secrets set "AiService:BaseUrl" "http://localhost:8000"
dotnet user-secrets set "AiService:ServiceKey" "local-development-secret"
```

Other settings (CORS origins, Paymob, free hours, and price per hour) are in `appsettings.json`. In production, use environment variables with double underscores, for example `AiService__BaseUrl`. `BaseUrl` is the AI service host root only (no `/api/v1`).

### 3. Create the database

The repository has no migrations yet, so create the first one:

```bash
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate --output-dir Persistence/Migrations
dotnet ef database update
```

### 4. Run

```bash
dotnet run --launch-profile http
```

| URL | Purpose |
|---|---|
| `http://localhost:5221/swagger` | Swagger UI |
| `http://localhost:5221/health/ai` | AI service readiness |
| `http://localhost:5221/jobs` | Hangfire dashboard |

The API starts even if the AI service is offline. `/health/ai` will report it as unhealthy until it is up.

### 5. Run the AI service

Start the [Nomo-ai-service](https://github.com/NOMO-AI-2026/Nomo-ai-service) on port `8000` and make sure `AiService:ServiceKey` matches its `AI_SERVICE_API_KEY`.

## 🧪 Running Tests

```bash
dotnet test
```

The test project covers the AI client (multipart, retries, error mapping), session lifecycle and runtime, summary mapping, credit debiting, and activity rules.

## ☁️ Deployment

`scripts/` includes PowerShell helpers for **AWS Elastic Beanstalk** (`aws-eb-publish.ps1`, `aws-eb-set-env.ps1`) and an options template. The `.platform` folder holds the nginx configuration.

## 📚 Documentation

- [AI Core integration (ASP.NET ↔ FastAPI)](docs/ai-core-integration.md)
- [Sessions module guide](docs/Sessions-Module-Discussion-Guide.md)

## 🔗 Related Repositories

- **Frontend (React):** https://github.com/NOMO-AI-2026/NomoAiFrontEnd
- **AI service (FastAPI):** https://github.com/NOMO-AI-2026/Nomo-ai-service
