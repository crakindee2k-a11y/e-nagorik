## ই-নাগরিক · E-Nagorik

A citizen-first e-governance platform for municipal service delivery. Citizens apply for civic
services, follow an application through every desk it passes, and receive a verifiable digital
certificate. Every decision leaves an audit record.

![Java](https://img.shields.io/badge/Java-17-007396)
![React](https://img.shields.io/badge/React-19-61DAFB)
![Vite](https://img.shields.io/badge/Vite-8-646CFF)
![Backend dependencies](https://img.shields.io/badge/backend%20dependencies-0-006A4E)
![License](https://img.shields.io/badge/license-ISC-lightgrey)

## Contents

- [Why this exists](#why-this-exists)
- [Features](#features)
- [Architecture](#architecture)
- [Design](#design)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Service catalogue](#service-catalogue)
- [Application lifecycle](#application-lifecycle)
- [API reference](#api-reference)
- [Project layout](#project-layout)
- [Roles](#roles)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Why this exists

Municipal service delivery is slow mostly because it is opaque. A citizen hands over documents and
then waits, without knowing which desk holds the file, what the fee actually is, or who decided
what.

E-Nagorik is built around three answers to that:

1. **One fee table.** Services and their fees come from a single shared catalogue, so the citizen,
   the reviewing officer, and the mayor's office all read the same published number.
2. **A complete trail.** Every status transition is stored with its author, timestamp, and comment,
   and every state-changing action is appended to a separate audit log.
3. **Separated hands.** Verification and final approval belong to different roles, and approval
   additionally requires a one-time password. No single desk moves an application to `APPROVED`.

The system ships as two independent halves: a dependency-free Java service and a React portal,
joined by a small JSON API.

## Features

**Citizen portal**

- Service catalogue with published fees and SLA commitments
- Guided application flow: service details, personal information, documents, payment
- Mobile financial services checkout (bKash, Nagad)
- Application tracking with the full status timeline
- Digital certificates carrying a SHA-256 verification code
- SMS and email notification on each state change

**Officer desk**

- Consolidated review queue across incoming applications
- Verify, reject, or request correction in one click, each action reversible
- SLA view surfacing applications near or past their deadline
- Read access to the audit trail

**Mayor's office**

- Approval desk scoped to officer-verified applications only
- OTP-gated approval that issues the certificate on success
- Departmental analytics across volume, throughput, and revenue

## Architecture

```
Frontend (React 19 + Vite)
  Landing
    /citizen    Dashboard · Services · Apply · Track · Certificates · Notifications
    /officer    Dashboard · Queue · SLA · Audit log
    /mayor      Dashboard · Approvals · Analytics

  AppContext      shared application state for every page
  api/client.js   the single transport boundary; one method per Facade operation
        │
        │  JSON over HTTP
        ▼
Backend (Java, standard library only)
  WebServer          routing, CORS, request and response serialization
  ENagorikFacade     one entry point for the whole domain
    ├─ command/      Verify · Reject · RequestCorrection · Approve, each with undo
    ├─ service/      Notification · Otp · Sla · Audit
    ├─ factory/      UserFactory, bKash and Nagad gateway families
    ├─ adapter/      SMS and email gateways behind NotificationSender
    ├─ singleton/    IdGenerator, ServiceCatalog
    └─ repository/   AbstractFileRepository, User, Application
```

The Facade is the contract. Neither the HTTP layer nor any future client assembles repositories,
factories, or commands itself; it calls one method on `ENagorikFacade`. Each function in
`api/client.js` maps 1:1 onto a Facade operation, which keeps the frontend and backend readable
side by side.

## Design

The backend carries no external dependencies. HTTP, JSON, and persistence are all written against
the standard library, which keeps the dependency surface at zero and the build to a single `javac`
invocation.

| Pattern | Where | Why |
|---|---|---|
| Facade | `ENagorikFacade` | One coarse-grained entry point; clients never build the object graph |
| Command | `command/*Command` | Officer and mayor actions are objects, so each carries its own `undo()` |
| Template Method | `AbstractFileRepository` | Load and save written once; subclasses supply only ID extraction |
| Abstract Factory | `PaymentGatewayFactory` | Processor and receipt printer are produced as a matched pair, so a bKash charge cannot emit a Nagad receipt |
| Factory Method | `UserFactory` | Callers request a user by role; adding a role touches one file |
| Singleton | `IdGenerator`, `ServiceCatalog` | One ID sequence and one fee table, process-wide |
| Adapter | `SmsGatewayAdapter`, `EmailGatewayAdapter` | Third-party signatures wrapped behind one `send(recipient, message)` contract |
| Builder | `Application.Builder` | A wide aggregate stays constructible without a long parameter list |
| Strategy | `NotificationSender` | Delivery channels are interchangeable at runtime |

SOLID, applied concretely:

- **SRP** `User` holds identity only; applications, payments, and certificates are their own types
- **OCP** a new payment provider is a new factory; a new channel is a new `NotificationSender`
- **LSP** `Citizen` and `StaffMember` substitute for `User` with no special-casing
- **ISP** `Repository<T, ID>` exposes three operations, so callers depend on nothing more
- **DIP** `NotificationService` depends on the `NotificationSender` abstraction, never a gateway

Supporting choices: guard clauses instead of nested conditionals, named constants in `AppConstants`
rather than scattered literals, and input rules centralised in `Validator` (NID and Bangladeshi
mobile formats) so no form re-implements validation.

## Tech stack

| Layer | Choice |
|---|---|
| Language | Java 17 |
| HTTP | `com.sun.net.httpserver`, built into the JDK |
| Serialization | Hand-rolled `JsonUtil`, no JSON library |
| Persistence | File-backed repositories using Java serialization, under `./data` |
| UI | React 19, React Router 7 |
| Build | Vite 8 |
| HTTP client | axios |
| Styling | Hand-authored CSS on the Bangladesh national palette (`#006A4E`, `#F42A41`) |

## Getting started

Prerequisites: JDK 17 or newer, Node.js 18 or newer.

### Backend

```bash
cd e-nagorik-backend
find . -name '*.java' > sources.txt
mkdir -p out
javac -d out @sources.txt
java -cp out com.enagorik.Main
```

```
===== E-Nagorik Backend =====
Seeded default users for the frontend (Citizen=1, Officer=2, Mayor=3)
WebServer listening on port 8080
```

First launch provisions one account per role and creates `./data`. Later launches reuse what is
already on disk.

| Role | User ID | Name | Contact |
|---|---|---|---|
| Citizen | `1` | Mohammad Riyad | `01712345678` |
| Officer | `2` | Nazmul Islam | `nazmul@dcc.gov.bd` |
| Mayor | `3` | Chairman | `mayor@dcc.gov.bd` |

### Frontend

```bash
cd e-nagorik-frontend
cp .env.example .env
npm install
npm run dev
```

The portal serves on <http://localhost:5173>, which the backend allows as an origin by default.

### Check the round trip

```bash
curl -s localhost:8080/api/services

curl -s -X POST localhost:8080/api/applications \
     -H 'Content-Type: application/json' \
     -d '{"citizenId":1,"serviceId":1}'
```

## Configuration

`e-nagorik-frontend/.env`:

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8080/api` | Backend API root |
| `VITE_MOCK_MODE` | `true` | Runs the portal standalone against its bundled seed data, so interface work needs no backend process. Set `false` to drive every action through the live API. |

Backend constants live in `com.enagorik.util.AppConstants`:

| Constant | Default | Meaning |
|---|---|---|
| `DEFAULT_SLA_DAYS` | `7` | Fallback service deadline |
| `OTP_VALID_MINUTES` | `5` | Approval OTP lifetime |
| `DATA_DIR` | `./data` | Repository and audit log location |

## Service catalogue

Defined once in `ServiceCatalog` and mirrored in the portal, so the published fee is identical
everywhere it appears.

| ID | Service | Category | Fee (৳) | SLA | Required documents |
|---|---|---|---|---|---|
| 1 | Birth Certificate | Civil | 200 | 7 days | NID, Photo |
| 2 | Trade License | Business | 1,500 | 14 days | NID, Trade Docs |
| 3 | Holding Tax | Tax | 500 | 5 days | NID, Khatian |
| 4 | Death Certificate | Civil | 200 | 7 days | NID, Hospital Report |
| 5 | Road Complaint | Complaint | 0 | 3 days | Photo Evidence |

## Application lifecycle

```
 SUBMITTED ──payment──▶ UNDER_REVIEW ──officer──▶ VERIFIED ──mayor + OTP──▶ APPROVED
                             │                                                 │
                             ├──▶ REJECTED                        certificate issued
                             └──▶ CORRECTION_REQUESTED
```

Each transition appends a `StatusHistory` entry with a sequence number, the previous status, the new
status, and a comment, which gives the citizen the full narrative of their file. `APPROVED` is
reachable only from `VERIFIED`, and only with a valid OTP.

`SlaService` measures elapsed time against each service's own SLA and reports any still-open
application past its deadline.

## API reference

Base URL `http://localhost:8080/api`. Requests and responses are JSON.

| Method | Endpoint | Body | Description |
|---|---|---|---|
| `GET` | `/services` | | Service catalogue with fees and SLAs |
| `POST` | `/applications` | `{ citizenId, serviceId }` | Submit an application |
| `GET` | `/applications/{applicationNo}` | | Application detail with status history |
| `POST` | `/applications/{applicationNo}/pay` | `{ provider, mobile }` | Settle the fee via `bkash` or `nagad` |
| `POST` | `/applications/{applicationNo}/verify` | `{ officerId }` | Officer verification |
| `POST` | `/applications/{applicationNo}/reject` | `{ officerId, reason }` | Officer rejection with a reason |
| `POST` | `/applications/{applicationNo}/request-otp` | | Issue an approval OTP |
| `POST` | `/applications/{applicationNo}/approve` | `{ mayorId, otp }` | OTP-gated approval; issues the certificate |

Submit an application:

```bash
curl -X POST localhost:8080/api/applications \
     -H 'Content-Type: application/json' \
     -d '{"citizenId":1,"serviceId":1}'
```

```json
{
  "applicationNo": "EN-2026-00001",
  "service": { "serviceId": 1, "name": "Birth Certificate", "baseFee": 200.0, "slaDays": 7 },
  "status": "SUBMITTED",
  "currentDesk": "Helpdesk",
  "history": []
}
```

Approve with an OTP:

```bash
curl -X POST localhost:8080/api/applications/EN-2026-00001/request-otp

curl -X POST localhost:8080/api/applications/EN-2026-00001/approve \
     -H 'Content-Type: application/json' \
     -d '{"mayorId":3,"otp":"482913"}'
```

Errors return the matching status code with a JSON body: `404` for an unknown application, `405` for
an unsupported method, and `500` with an explanatory message when a domain rule refuses the request,
such as approving an application no officer has verified.

## Project layout

```
e-nagorik/
├── e-nagorik-backend/com/enagorik/
│   ├── Main.java                  entry point, seeding, server start
│   ├── web/WebServer.java         HTTP routing and CORS
│   ├── facade/ENagorikFacade.java the domain entry point
│   ├── model/                     User, Citizen, StaffMember, Application, Service, Payment,
│   │                              Certificate, Document, StatusHistory, OTPApproval,
│   │                              ApplicationStatus, Role
│   ├── command/                   Verify · Reject · RequestCorrection · Approve · Invoker
│   ├── service/                   Notification · Otp · Sla · Audit
│   ├── repository/                Repository, AbstractFileRepository, User, Application
│   ├── factory/                   UserFactory, payment/ gateway families
│   ├── adapter/                   SMS and email gateway adapters
│   ├── singleton/                 IdGenerator, ServiceCatalog
│   ├── util/                      JsonUtil, Validator, AppConstants
│   └── exception/                 ENagorikException
│
└── e-nagorik-frontend/src/
    ├── main.jsx, App.jsx          bootstrap and route table
    ├── api/client.js              the only place axios is called
    ├── context/AppContext.jsx     shared application state
    ├── data/mockData.js           catalogue and status metadata mirroring the backend
    ├── components/                Navbar, Sidebar, StatCard, StatusBadge
    ├── pages/citizen/             Dashboard, Services, Apply, Track, Certificates, Notifications
    ├── pages/officer/             Dashboard, Queue, SLA, Audit log
    ├── pages/mayor/               Dashboard, Approvals, Analytics
    └── theme.css                  design tokens and component styles
```

## Roles

| Capability | Citizen | Officer | Mayor |
|---|:--:|:--:|:--:|
| Browse services and published fees | ✅ | ✅ | ✅ |
| Submit an application, pay a fee | ✅ | | |
| Track own applications, collect certificates | ✅ | | |
| Review queue: verify, reject, request correction | | ✅ | |
| SLA view and audit trail | | ✅ | ✅ |
| OTP-gated approval | | | ✅ |
| Departmental analytics | | | ✅ |

## Roadmap

- Session-based authentication with role enforcement on every route
- Relational persistence on PostgreSQL with schema migrations
- HTTP endpoints backing the SLA and audit views
- Document upload with virus scanning and object storage
- Live bKash and Nagad sandbox integration
- Public certificate verification portal driven by the QR payload
- JUnit and Vitest suites wired into CI
- Containerised deployment with structured logging and health checks

## Contributing

1. Branch from `main`: `git checkout -b feature/your-change`
2. Match the surrounding style. Allman braces and package-per-concern in Java, function components
   and existing design tokens in React.
3. Route new domain operations through `ENagorikFacade`, and new HTTP calls through `api/client.js`
4. Confirm `javac -d out @sources.txt` is clean and the portal builds before opening a pull request
5. Describe the change and how you exercised it in the pull request body
