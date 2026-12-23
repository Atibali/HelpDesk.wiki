# IT Help Desk Ticketing System — v1.0.0 Overview

## Summary
The **IT Help Desk Ticketing System** is an enterprise issue-tracking platform built with **ASP.NET Core Web API (.NET 10)**, **Entity Framework Core + SQL Server 2022**, and **Angular 21**.

## Architecture & Key Links
- **Backend (`backend/src/`):** Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`)
- **Frontend (`frontend/src/app/`):** Angular 21 standalone SPA (served via Nginx in Docker/production)
- **Database (`HelpDeskDb`):** 12 tables + `dbo.TicketNumberSeq` managed via EF Core migrations
- **Repository Docs:**
  - `docs/ARCHITECTURE.md` — System & ER diagrams, ticket state machine
  - `docs/ENVIRONMENT_VARIABLES.md` — All environment variables & `appsettings` keys
  - `docs/TECHNICAL_HANDOVER.md` — Operations, security, migrations, and scaling notes
  - `docs/RELEASE_NOTES.md` — `v1.0.0` release notes
  - `docs/qa/TEST-CLOSURE-REPORT.md` — Final QA closure evidence
  - `docs/qa/DEFECT_TRIAGE_LOG.md` — Complete defect triage log (41/41 Closed)

## Ticket Workflow & Roles
- **Roles:** `Employee`, `SupportTeam`, `ReportingHead`, `Admin`
- **Workflow:** `Open` (Pending Review) → Reporting Head **Approve** → `Assigned` / `Open (Queued)` → Support `InProgress` → `Resolved` → `Closed` (or `Reopened`).
- **Intake Rejection:** Reporting Head **Reject** transitions the ticket to `Closed` (`ReviewStatus = Rejected`) terminally.

## Environments & Deployment
- **Local Dev:** API on `http://localhost:5158`, Angular on `http://localhost:4200`, local SQL Server `HelpDeskDb`.
- **Docker Compose:** `docker compose up --build` → `http://localhost:8080` (Nginx proxies `/api` same-origin).
- **Production Requirements:**
  - `ASPNETCORE_ENVIRONMENT=Production`
  - TLS termination at reverse proxy (`X-Forwarded-For` / `X-Forwarded-Proto`)
  - Durable mounts for `DataProtection__KeyRingPath` and `Storage__AttachmentsRootPath`
  - PKCS#12 certificate via `DataProtection__CertificatePath` and `DataProtection__CertificatePassword`