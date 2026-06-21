---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
inputDocuments:
  - prds/prd-oikobase-2026-06-20/prd.md
  - prds/prd-oikobase-2026-06-20/addendum.md
  - prds/prd-oikobase-2026-06-20/extract-chms-doc.md
  - prds/prd-oikobase-2026-06-20/reconcile-chms-doc.md
  - prds/prd-oikobase-2026-06-20/review-rubric.md
  - prds/prd-oikobase-2026-06-20/.decision-log.md
  - ux-designs/ux-oikobase-2026-06-20/DESIGN.md
  - ux-designs/ux-oikobase-2026-06-20/EXPERIENCE.md
  - ux-designs/ux-oikobase-2026-06-20/reconcile-prd.md
  - ux-designs/ux-oikobase-2026-06-20/reconcile-chms-doc.md
  - ux-designs/ux-oikobase-2026-06-20/review-accessibility.md
  - ux-designs/ux-oikobase-2026-06-20/review-rubric.md
  - ux-designs/ux-oikobase-2026-06-20/validation-report.md
  - ux-designs/ux-oikobase-2026-06-20/.decision-log.md
  - docs/CHURCH MANAGEMENT SYSTEM (1).md
workflowType: architecture
project_name: oikobase
user_name: Solo
date: '2026-06-20'
lastStep: 8
status: complete
completedAt: '2026-06-20'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**

107 FRs span 13 MVP modules (A–M) with globally stable IDs (FR-1 through FR-107). Architecturally, these cluster into:

- **Core platform (L, M):** Self-serve tenant provisioning (<60s), 8-step onboarding wizard (<31 min), RBAC, audit logs, branding, CSV import with duplicate merge, PlanGuard tier enforcement, feature flags, platform operator console with impersonation.
- **People domain (A):** Canonical Person/Household model, configurable lifecycle stages, membership workflow, engagement scoring (opt-in), member self-service portal, referral tracking.
- **Operations (B, D, E, I):** Service Occurrence attendance (headcount, QR, offline SMS, mobile queue), events/RSVP/paid registration, zonal cell group hierarchy, volunteer rotas with background check gating.
- **Finance (C):** Pluggable gateways, digital donation + MoMo/USSD, physical offering dual-entry, funds/pledges, reconciliation, budget approval workflow, bank reconciliation, petty cash, audit export, welfare segregation, 1% Paystack platform fee.
- **Communications (F):** Email (Resend), pluggable SMS (Africa's Talking), push, campaigns/segments, digital bulletin, polls, anonymous feedback with safeguarding escalation.
- **Pastoral & safeguarding (G, J):** Visitor assimilation pipeline, follow-up tasks, welfare cases, bereavement workflow, safe check-in with ratio enforcement, incident reports with restricted access, youth bridge to Module T.
- **Denominations (H):** Branch provisioning, cross-branch isolation, consolidated reporting, member transfer workflow.
- **Analytics (K):** Dashboards, custom report builder (async), YoY/retention/tithe compliance/giving capacity reports.

Post-MVP modules O–U (worship, LMS, facilities, social, youth, missions, full accounting) deploy via feature-flag phases A→D and must return 404 when disabled — no partial UI.

**Non-Functional Requirements:**

| Category | Requirement | Architectural implication |
|----------|-------------|----------------------------|
| Performance | Admin dashboard <3s on 4G; API p95 <500ms | Edge caching, query optimization, CDN for static assets |
| Performance | Report generation async with progress | Background job queue, notification on completion |
| Availability | 99.9% uptime; never Sunday maintenance | Blue-green/canary deploys, Tuesday 2–4 AM windows only |
| Scalability | 500 Tenants Year 1 without architecture change | Shared pool multi-tenancy with RLS; horizontal worker scaling |
| Security | RBAC + tenant isolation on every query | Middleware tenant resolution; RLS policies; 404 for cross-branch |
| Security | Encryption at rest (credentials, bank, pastoral notes); TLS 1.2+ | Secrets management, field-level encryption for sensitive data |
| Reliability | Idempotent webhooks; message/payment queues with DLQ | Event sourcing or idempotency keys; BullMQ/Redis workers |
| Accessibility | WCAG 2.1 AA admin core flows; system font scaling mobile | shadcn/ui baseline; keyboard/screen-reader contracts on giving keypad |
| Observability | Structured logs with PII redaction; 7-year audit retention | Log pipeline, audit table immutability, health check endpoint |
| Localization | English MVP; JSON translation files extensible | i18n layer; per-tenant locale/currency/date format config |

**Scale & Complexity:**

- Primary domain: Full-stack multi-tenant SaaS (NestJS API, React admin, React Native mobile, public pages, platform console)
- Complexity level: **Enterprise** — regulated financial data, child safeguarding, multi-country compliance, payment webhooks, offline sync, denomination hierarchy
- Estimated architectural components: ~15–20 major subsystems (tenant resolution, auth/RBAC, people, attendance, giving/payments, events, groups, comms, pastoral, children's, reporting, import, billing/PlanGuard, feature flags, platform ops, mobile sync, gateway adapters, SMS adapters)

### Technical Constraints & Dependencies

**From PRD and source doc (addendum stub references):**

- SaaS-only — no on-premise deployment
- Africa data residency at launch; EU/US Phase 5
- Tech stack hinted in source/addendum: NestJS API, React admin, React Native mobile, PostgreSQL with RLS, Redis/BullMQ for queues
- Payment integrations: Paystack (primary, subaccounts, 1% platform fee), Stripe, PayPal — adapter interface required
- SMS: Africa's Talking primary with pluggable adapter pattern
- Email: Resend (FR-50)
- Offline mobile: SQLite + SQLCipher pattern referenced in source doc for local queue
- Tenant branding applies within 5 minutes (FR-95) — requires cache invalidation strategy
- `addendum.md` is currently a stub — this architecture workflow will populate system architecture, data model, API design, CI/CD, and runbooks

**Phased delivery constraints:**

| Phase | Months | Architectural focus |
|-------|--------|---------------------|
| 1 | 1–3 | Core platform, admin web, Paystack giving, people, attendance, import, PlanGuard |
| 2 | 4–5 | Stripe/PayPal, SMS, WhatsApp/Telegram, reconciliation, bulletin |
| 3 | 6–7 | Android app, offline queue, Google Play |
| 4 | 8–9 | Groups, pastoral, children's, volunteers, bank recon, engagement scoring |
| 5 | 10–12 | Denomination dashboard, iOS, SSO, GDPR/501(c)(3), custom reports, audit export |

### Cross-Cutting Concerns Identified

1. **Tenant context resolution** — Every API request must resolve tenant from subdomain/JWT/header; RLS or equivalent isolation enforced at database layer
2. **PlanGuard middleware** — Server-side enforcement of member/admin/gateway/SMS/storage/branch limits on every gated operation
3. **Payment webhook pipeline** — Idempotent processing, status lifecycle (Pending → Paid/Failed), reconciliation views, fee calculation (gateway + platform)
4. **Messaging pipeline** — Queue-based email/SMS/push with retry, opt-out enforcement at query layer, segment builder
5. **Audit logging** — Immutable action history for sensitive operations; 7-year retention; impersonation tracking
6. **Feature flag system** — Module O–U gating; canary rollout with <5 min rollback (SM-9)
7. **Import/onboarding pipeline** — CSV parsing, duplicate detection/merge, validation reports, wizard telemetry for SM-1
8. **Offline sync (mobile)** — Local queue for check-in/prayer/RSVP/giving intent; conflict resolution on reconnect
9. **Safeguarding access control** — Restricted data paths for children's incidents, background checks, anonymous feedback escalation
10. **Financial immutability** — Posted donations immutable; corrections via reversing entries; dual-entry/dual-approval workflows
11. **Regional adapters** — Payment gateway, SMS provider, tax/receipt templates, compliance behaviors per tenant country
12. **Branding/theming** — Per-tenant primary color with WCAG validation; logo propagation to portal/app/receipts

## Starter Template Evaluation

### Primary Technology Domain

Full-stack multi-tenant SaaS monorepo based on project requirements: NestJS API, Vite + React admin (shadcn/ui), Expo mobile, PostgreSQL + RLS, Redis/BullMQ workers.

### Starter Options Considered

| Option | Verdict | Rationale |
|--------|---------|-----------|
| Turborepo + pnpm + official CLIs | **Selected** | Matches UX-specified Vite/shadcn admin; shared packages for types/DTOs; official maintenance |
| nextjs-nestjs-expo-template | Rejected | Next.js web conflicts with Vite admin requirement |
| Omni-tRPC-Stack | Rejected | tRPC/HeroUI stack; OikoBase needs REST webhooks + Paystack adapters |
| Separate repos | Rejected | Cross-cutting tenant/RBAC/types require monorepo |

### Selected Starter: Turborepo Monorepo + Official App Scaffolds

**Rationale for Selection:**

OikoBase spans 6 application surfaces with shared domain types, RBAC contracts, and design tokens. A Turborepo + pnpm monorepo provides efficient builds and shared packages without forcing a single web framework. Official CLIs (NestJS, shadcn/Vite, Expo) match the UX spec and source doc stack hints while avoiding third-party template lock-in to Next.js or tRPC.

**Target monorepo structure:**

```
oikobase/
├── apps/
│   ├── api/           # NestJS — REST API, webhooks, workers
│   ├── admin/         # Vite + React + shadcn/ui — church staff
│   ├── portal/        # Vite + React — member self-service
│   ├── web/           # Vite + React — marketing + public giving pages
│   ├── platform/      # Vite + React — operator console (or shared admin shell)
│   └── mobile/        # Expo SDK 56 — member Android/iOS app
├── packages/
│   ├── ui/            # shadcn extensions, design tokens (DESIGN.md)
│   ├── shared/        # Zod schemas, DTOs, enums, RBAC constants
│   ├── config/        # ESLint, TypeScript, Prettier configs
│   └── database/      # Prisma schema, migrations, RLS policies
├── turbo.json
└── pnpm-workspace.yaml
```

**Initialization Commands:**

```bash
# 1. Monorepo shell
pnpm dlx create-turbo@latest oikobase -m pnpm
cd oikobase

# 2. NestJS API
pnpm dlx @nestjs/cli@latest new api --strict --package-manager pnpm --skip-git
# Move into apps/api; add @nestjs/config, class-validator, class-transformer, @nestjs/swagger

# 3. Admin web (Vite + shadcn monorepo)
pnpm dlx shadcn@latest init -t vite --monorepo -n admin
# Scaffold portal and web similarly, sharing packages/ui

# 4. Mobile app
pnpm dlx create-expo-app@latest apps/mobile --template default@sdk-56

# 5. Database package
mkdir -p packages/database
pnpm add -D prisma@7.8.0 --filter database
pnpm add @prisma/client@7.8.0 @prisma/adapter-pg --filter database
pnpm exec prisma init --schema packages/database/prisma/schema.prisma

# 6. Shared dependencies (API)
cd apps/api
pnpm add @nestjs/bullmq bullmq@5.79.0 ioredis
pnpm add -w turbo prisma
```

**Architectural Decisions Provided by Starter:**

**Language & Runtime:**
- TypeScript strict mode across all apps (NestJS `--strict`, shadcn Vite template, Expo TypeScript default)
- Node.js 20.19+ / 22.x recommended (Prisma 7 requirement)
- pnpm workspaces for dependency hoisting and `--filter` targeting

**Styling Solution:**
- Tailwind CSS v4 via `@tailwindcss/vite` (shadcn Vite template)
- CSS variables for platform + tenant theming (DESIGN.md token mapping)
- shadcn/ui Radix primitives for WCAG-accessible admin components

**Build Tooling:**
- Turborepo 2.9.x for parallel builds, task caching, and pipeline orchestration
- Vite for all web apps (fast HMR, optimized for admin data density)
- Metro bundler for Expo mobile
- NestJS CLI for API module generation (`nest g module/controller/service`)

**Testing Framework:**
- NestJS: Jest (included in Nest starter)
- Vite apps: Vitest + Testing Library (add during first admin story)
- Expo: Jest (included in default template)

**Code Organization:**
- `apps/*` — deployable applications
- `packages/shared` — cross-app contracts (FR IDs, plan limits, tenant enums)
- `packages/database` — Prisma schema + migrations + RLS SQL scripts
- `packages/ui` — shadcn components + OikoBase brand-layer overrides (DESIGN.md)
- NestJS modular architecture: one module per domain (people, giving, attendance, etc.)

**Development Experience:**
- `pnpm dev` at root runs all apps via Turborepo pipeline
- Hot reload on API (nest start --watch), Vite HMR, Expo dev server
- Prisma Studio for database inspection
- Shared ESLint/Prettier/TypeScript configs in `packages/config`

**Note:** Project initialization using these commands should be the first implementation story. Phase 1 delivers `api`, `admin`, `web` (marketing + public giving), and `packages/database`. `portal`, `platform`, and `mobile` follow in Phases 1–3 per MVP roadmap.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- PostgreSQL 17 + Prisma 7 with RLS session context pattern
- JWT auth with tenant resolution middleware (subdomain + JWT + X-Church-ID)
- REST API with OpenAPI (Swagger) documentation
- RBAC + PlanGuard server-side enforcement layer
- Payment webhook idempotency pipeline (Paystack first)

**Important Decisions (Shape Architecture):**
- TanStack Query + Zod for frontend data layer
- BullMQ worker separation (API vs workers deployable independently in Stage 2)
- Field-level encryption for credentials and pastoral notes
- Feature flag service (tenant-scoped, module O–U gating)
- Stage 1 single-server deployment path (Docker Compose)

**Deferred Decisions (Post-MVP):**
- Multi-region database routing (EU/US residency — Phase 5)
- Kubernetes orchestration (Stage 2 horizontal scale)
- WhatsApp/Telegram adapter implementation (Phase 2)
- SSO via Google/Microsoft Entra (Mega/Diocese — Phase 5)
- Read replicas for reporting (Stage 2, Month 9+)

### Data Architecture

| Decision | Choice | Version | Rationale |
|----------|--------|---------|-----------|
| Primary database | PostgreSQL with RLS | **17.10** | Source doc pool model; RLS enforces tenant isolation at DB layer even if app bugs omit `church_id` filter |
| ORM | Prisma with `@prisma/adapter-pg` | **7.8.0** | Type-safe schema, migrations, NestJS integration; v7 requires `prisma.config.ts` + driver adapter |
| Multi-tenancy model | Shared schema, shared DB, RLS policies | — | Handles launch → 500 churches without rewrite; matches source doc §1.4.3 |
| Tenant context | `SET app.current_tenant_id` per request via Prisma `$executeRaw` in middleware | — | RLS policies read session variable; migrations use superuser role only |
| Schema organization | Domain modules in Prisma schema; `packages/database` owns schema + migrations + RLS SQL | — | One migration pipeline; RLS policies applied via raw SQL migration files alongside Prisma |
| Data validation | Zod schemas in `packages/shared`; class-validator DTOs in API mirror Zod | — | Single source of truth for API + frontend; FR consequences testable at boundary |
| Caching | Redis 7.4 for session cache, rate limits, PlanGuard counters, tenant branding cache | **7.4** | Sub-5-min branding propagation (FR-95); rate limiting for free-tier abuse controls |
| Job queue persistence | BullMQ on Redis | **5.79.0** | Email/SMS retries, import processing, engagement score recalculation, report generation |
| Mobile offline store | SQLite + SQLCipher (Expo) | — | Source doc §1.4.12; offline queue for check-in, prayer, RSVP, giving intent |
| Migration strategy | Prisma migrate (expand/contract); RLS policies in separate SQL migrations; never auto-seed in CI | — | Prisma 7 removed auto-seed on migrate; production migrations via controlled deploy window |
| Audit log storage | Append-only `audit_logs` table; 7-year retention; no UPDATE/DELETE grants on app role | — | FR-94, SM-5; immutable by DB permissions not just convention |

### Authentication & Security

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Auth protocol | JWT (access + refresh tokens) | Source doc JWT structure encodes `churchId`, `userId`, `role`, `plan`; stateless API nodes |
| Auth library | `@nestjs/passport` + `passport-jwt` | NestJS standard; integrates with TenantMiddleware |
| Password hashing | bcrypt (cost factor 12) | Industry standard; 2FA adds TOTP layer for Finance/Children's/Super Admin |
| 2FA | TOTP via `otplib`; mandatory for Finance Admin, Children's Admin, Super Admin | FR-93, FR-99 |
| Tenant resolution | 3-layer: (1) Host subdomain → church lookup, (2) JWT `churchId` validation, (3) mobile `X-Church-ID` header match | Source doc Methods A/B/C; mismatch → 401 |
| Authorization | RBAC with `@Roles()` decorator + custom `PlanGuard` decorator + service-level checks for safeguarding | 13 roles per PRD; children's incident data requires explicit permission check beyond role |
| Cross-branch access | Return **404** not 403 for unauthorized branch data | UX security requirement; prevents branch enumeration |
| Platform impersonation | Time-limited (1 hour), MFA required, full audit trail attributed to operator | FR-102; impersonation banner in admin UI |
| Encryption at rest | AES-256-GCM for payment credentials, bank accounts, pastoral notes via application-level encryption before DB write | NFR; RLS does not encrypt sensitive column values |
| Encryption in transit | TLS 1.2+ everywhere; HSTS on all web surfaces | NFR |
| Webhook security | Paystack/Stripe signature verification; idempotency keys stored in Redis + DB | FR-20, SM-2; duplicate webhooks must not double-credit |
| API rate limiting | `@nestjs/throttler` + Redis store; strict limits on signup, public giving, SMS send | Free-tier abuse controls per PRD |

### API & Communication Patterns

| Decision | Choice | Rationale |
|----------|--------|-----------|
| API style | REST over HTTPS | Webhook receivers (Paystack, Stripe), mobile clients, public giving pages; OpenAPI spec for agent consistency |
| API documentation | `@nestjs/swagger` auto-generated OpenAPI 3.1 | Downstream epics/stories reference FR IDs; Postman collection export |
| API versioning | URI prefix `/api/v1/` from day one | Denomination/white-label partners may lag upgrades |
| Error format | RFC 7807 Problem Details (`application/problem+json`) | Consistent error handling across admin, portal, mobile |
| Webhook endpoints | Dedicated `/webhooks/paystack`, `/webhooks/stripe`, `/webhooks/paypal` — no auth, signature-verified | Payment providers require public endpoints |
| Internal communication | BullMQ job queues (not HTTP between services in Stage 1) | Single-server Stage 1; workers as separate NestJS process sharing Redis |
| Real-time (deferred) | Server-Sent Events or WebSocket for dashboard live totals — Phase 2+ | MVP giving dashboard can poll; not blocking Phase 1 |
| File uploads | S3-compatible object storage (MinIO Stage 1, S3/R2 Stage 2) | Logo upload, CSV import, sermon archive, audit export packages |
| Email | Resend API via BullMQ worker | FR-50; queued with retry |
| SMS | Africa's Talking adapter interface; `SmsProvider` port/adapter pattern | FR-51; pluggable for Twilio/regional providers |
| Push notifications | Expo Push Notifications API | Phase 3 mobile; token stored per member device |

### Frontend Architecture

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Admin state management | TanStack Query v5 for server state; React Context for tenant branding/theme only | Avoid Redux complexity; cache invalidation on mutations |
| Form handling | React Hook Form + Zod resolver (`@hookform/resolvers`) | Complex finance/pastoral forms; matches shared Zod schemas |
| Routing | React Router v7 in Vite apps | Admin sidebar IA from EXPERIENCE.md; feature-flagged routes return 404 |
| Component library | shadcn/ui (Radix + Tailwind) in `packages/ui` | DESIGN.md brand-layer overrides on shadcn primitives |
| Tenant theming | CSS variables injected at runtime from tenant settings API; WCAG contrast validated server-side on save | FR-95; `{colors.tenant-primary}` pattern from DESIGN.md |
| Data tables | TanStack Table v8 | Dense admin tables (People, Finance, Audit); paginate, never infinite scroll on finance |
| Global search | shadcn `Command` component (⌘K) | EXPERIENCE.md Interaction Primitives |
| Mobile state | TanStack Query + Expo SQLite offline queue | Offline-first per PRD; sync on reconnect with conflict toast |
| Mobile navigation | Expo Router (file-based, included in SDK 56 default template) | Bottom tabs: Home, Give, Events, Profile |
| Public giving | Standalone Vite route in `apps/web`; shared `packages/ui` give keypad component | UJ-2; keyboard/screen-reader contract from EXPERIENCE.md |
| Bundle strategy | Vite code-splitting per route; lazy-load report builder and import wizard | Admin dashboard <3s on 4G NFR |
| i18n (deferred) | `react-i18next` with JSON files in `packages/shared/locales` | English MVP; extensible Phase 5 |

### Infrastructure & Deployment

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Stage 1 hosting | Single VPS (Hetzner/DigitalOcean ~$40–80/mo) with Docker Compose | Source doc Appendix A; Nginx/Caddy reverse proxy |
| Stage 1 services | `api`, `worker`, `admin`, `web`, `postgres`, `redis`, `minio` containers | All on one server for launch; 500 tenants Year 1 |
| Stage 2 scaling | Horizontal API nodes behind load balancer; dedicated worker pool; PostgreSQL read replica | Source doc §1.4.4; Sunday morning SMS spikes isolated from API |
| CI/CD | GitHub Actions: lint → test → build → Docker push → deploy | Turborepo cache in CI; never deploy Sunday |
| Environments | `development`, `staging`, `production` | Staging mirrors production RLS policies |
| Secrets | Environment variables via Docker secrets / host env; never in repo | Payment gateway keys, Resend API key, DB credentials |
| Monitoring | Structured JSON logs (Pino); health check `/api/v1/health`; Uptime monitoring external | NFR observability; PII redaction in log pipeline |
| Backups | PostgreSQL daily automated backup + 30-day retention; point-in-time recovery Stage 2 | Tenant lifecycle requires export on churn; backup for disaster recovery |
| CDN | Cloudflare for static assets and public giving pages | Ghana 4G performance; DDoS on public signup |
| Domain routing | Wildcard `*.yoursystem.com` → tenant subdomain resolution; custom domains Phase 5 | Source doc tenant resolution Method A |
| Feature flags | Database-backed `tenant_features` table + Redis cache; module-level flags for O–U | FR-98; canary rollout SM-9 |
| Database migrations | Run via dedicated migration job with superuser role; app uses `app_user` non-superuser | RLS requires non-superuser app role per source doc |

### Decision Impact Analysis

**Implementation Sequence:**

1. Monorepo scaffold + `packages/database` Prisma schema with Tenant, User, Person core models
2. RLS policies + TenantMiddleware + JWT auth module
3. PlanGuard middleware + subscription/billing stub
4. People module (Module A) — validates full stack
5. Paystack adapter + webhook pipeline + public giving page
6. Admin onboarding wizard (UJ-1 path)
7. Attendance + import pipeline
8. BullMQ workers for email/SMS
9. Portal + remaining modules per MVP phasing
10. Expo mobile app (Phase 3)

**Cross-Component Dependencies:**

- RLS session context must be set before any Prisma query — blocks all domain modules
- JWT must encode `churchId` + `role` + `plan` — blocks PlanGuard and RBAC
- Zod schemas in `packages/shared` must precede API DTOs and frontend forms
- Paystack webhook idempotency must precede giving dashboard (real-time totals)
- Tenant branding API must precede admin theme injection and receipt templates
- Feature flag service must precede any Module O–U route registration

## Implementation Patterns & Consistency Rules

### Pattern Categories Defined

**Critical Conflict Points Identified:** 24 areas where AI agents could make incompatible choices — naming (DB/API/code), response formats, tenant context handling, RBAC checks, date/currency display, job naming, and test placement.

### Naming Patterns

**Database Naming Conventions (PostgreSQL + Prisma):**

- **Tables:** plural `snake_case` — `people`, `households`, `donations`, `audit_logs`
- **Columns:** `snake_case` — `church_id`, `created_at`, `pledged_amount`, `settled_amount`
- **Primary keys:** `id` (cuid string) on all tenant-scoped tables
- **Foreign keys:** `{entity}_id` — `person_id`, `fund_id`, `service_occurrence_id`
- **Tenant column:** always `church_id` (maps to Prisma `churchId` via `@map("church_id")`)
- **Indexes:** `idx_{table}_{columns}` — `idx_people_church_id_phone`, `idx_donations_church_id_status`
- **RLS policies:** `rls_{table}_tenant_isolation`
- **Prisma models:** PascalCase singular — `Person`, `Donation`, `ServiceOccurrence`
- **Prisma fields:** camelCase with `@map` to snake_case DB columns

**API Naming Conventions:**

- **Base path:** `/api/v1/`
- **Resources:** plural kebab-case — `/api/v1/people`, `/api/v1/service-occurrences`, `/api/v1/physical-offerings`
- **Nested resources:** max 2 levels — `/api/v1/people/:personId/giving-history`
- **Actions (non-CRUD):** POST verb + action suffix — `/api/v1/physical-offerings/:id/confirm-deposit`
- **Route params:** camelCase — `:personId`, `:serviceOccurrenceId`
- **Query params:** camelCase — `?lifecycleStage=Full+Members&page=1&pageSize=50`
- **Headers:** `Authorization: Bearer`, `X-Church-Id` (mobile), `X-Request-Id`, `X-Idempotency-Key`
- **Webhooks:** `/webhooks/paystack` (no `/api/v1` prefix)

**Code Naming Conventions:**

| Layer | Convention | Example |
|-------|------------|---------|
| NestJS modules | `{domain}.module.ts` kebab-case folder | `people/people.module.ts` |
| NestJS services | `{Domain}Service` | `PeopleService` |
| NestJS DTOs | `{Action}{Entity}Dto` | `CreatePersonDto` |
| React components | PascalCase file + export | `PersonProfileHeader.tsx` |
| React hooks | `use{Feature}` | `usePersonProfile` |
| Zod schemas | `{entity}Schema` in `packages/shared` | `personSchema` |
| BullMQ queues | `{domain}.{action}` | `messaging.send-sms` |
| Feature flags | `module_{letter}` snake_case | `module_o_worship` |

**Domain vocabulary (PRD Glossary — use consistently):**

| Term | Use | Never use |
|------|-----|-----------|
| Person | Canonical member/visitor record | Member (entity name), User (church members) |
| Tenant / church | Isolated church workspace | Organization, Account |
| Service Occurrence | Single worship service instance | Service, Event (worship) |
| Fund / Designation | Giving category | Category, Account (giving) |
| PlanGuard | Server-side tier enforcement | Feature gate (UI-only) |

### Structure Patterns

**Project Organization:**

- API: `apps/api/src/modules/{domain}/` — one folder per PRD module letter
- Admin: `apps/admin/src/features/{domain}/` — mirrors API modules
- Shared: `packages/shared/src/schemas/` — Zod source of truth
- Tests: co-located `*.spec.ts` / `*.test.tsx`; RLS tests in `packages/database/test/rls/`

### Format Patterns

- **Success (collection):** `{ "data": [...], "meta": { "page", "pageSize", "total" } }`
- **Errors:** RFC 7807 Problem Details only
- **JSON fields:** camelCase; **dates in API:** ISO 8601 UTC; **currency:** integer minor units + currency code
- **HTTP status:** 402 for PlanGuard limits; 404 for cross-branch unauthorized (not 403)

### Communication Patterns

- **BullMQ queues:** `{domain}.{action}` — always include `churchId`, `requestId`, `triggeredBy` in payload
- **TanStack Query keys:** `['domain', 'entity', params]`
- **Never store financial data in localStorage**

### Process Patterns

- PlanGuard enforced in service layer, not controller-only
- Skeleton loaders over spinners for dashboards/tables
- Exact UX microcopy from EXPERIENCE.md for user-facing strings
- CSV import validates per-row in worker before any write

### Enforcement Guidelines

**All AI Agents MUST:**

1. Set RLS tenant context before any database query
2. Import Zod schemas from `packages/shared` — never duplicate validation
3. Use PRD Glossary terms in code, API, and DB
4. Return RFC 7807 errors — never ad-hoc error formats
5. Store currency as integer minor units — never float
6. Reference FR ID in OpenAPI description and test names
7. Return 404 (not 403) for cross-branch unauthorized access

**Pattern Enforcement:** ESLint in `packages/config`; RLS tests in CI block merge; architecture doc is authoritative.

### Pattern Examples

**Good:** `amountMinor: 5000` (GHS 50.00), `prisma.person.create({ data: { churchId, ...dto } })`, PlanGuard in service layer.

**Anti-patterns:** float currency, queries without tenant context, UI-only plan checks, `Member` model (use `Person`), 403 for cross-branch access.

## Project Structure & Boundaries

### Complete Project Directory Structure

```
oikobase/
├── .github/workflows/          # ci.yml, deploy.yml
├── docker-compose.yml          # api, worker, admin, web, postgres, redis, minio
├── pnpm-workspace.yaml
├── turbo.json
├── apps/
│   ├── api/                    # NestJS — modules A–M + webhooks + workers
│   ├── worker/                 # BullMQ consumers (scale-out in Stage 2)
│   ├── admin/                  # Vite + React + shadcn — staff UI
│   ├── portal/                 # Member self-service
│   ├── web/                    # Marketing + public giving/bulletin/apply
│   ├── platform/               # Operator console
│   └── mobile/                 # Expo SDK 56 (Phase 3)
├── packages/
│   ├── database/               # Prisma schema, migrations, RLS SQL, rls tests
│   ├── shared/                 # Zod schemas, types, constants, utils
│   ├── ui/                     # shadcn + OikoBase brand components
│   └── config/                 # ESLint, TypeScript, Prettier
└── infra/                      # nginx, docker, migrate/backup scripts
```

See step-6 full tree in architecture session for expanded `apps/api/src/modules/` breakdown (one folder per PRD module A–M).

### Architectural Boundaries

| Boundary | Scope | Auth |
|----------|-------|------|
| `/api/v1/*` | Church-scoped REST | JWT + TenantMiddleware |
| `/webhooks/*` | Payment callbacks | Signature verification |
| `/api/v1/public/*` | Giving, apply, bulletin | Subdomain tenant, no user JWT |
| `/api/v1/platform/*` | Operator console | Platform Super Admin + MFA |

**Adapter boundaries:** Payment (`giving/adapters/`) and SMS (`communications/adapters/`) implement port interfaces — domain modules never import provider SDKs directly.

**Data boundaries:** Tenant tables RLS-protected; platform tables (`churches`, `platform_admins`) unscoped; audit logs append-only; Redis ephemeral; MinIO for files.

### Requirements to Structure Mapping

| Module | FRs | API | Admin | Key models |
|--------|-----|-----|-------|------------|
| A People | 1–10 | `people/` | `features/people/` | Person, Household |
| B Attendance | 11–18 | `attendance/` | `features/attendance/` | ServiceOccurrence, AttendanceRecord |
| C Giving | 19–35 | `giving/` | `features/giving/` | Donation, Fund, PhysicalOffering |
| D Events | 36–42 | `events/` | `features/events/` | Event, Registration |
| E Groups | 43–49 | `groups/` | `features/groups/` | Group, Zone, District |
| F Comms | 50–59 | `communications/` | `features/communications/` | Campaign, PrayerRequest |
| G Pastoral | 60–66 | `pastoral/` | `features/pastoral/` | FollowUpTask, WelfareCase |
| H Denomination | 67–71 | `denomination/` | `features/denomination/` | Branch, CrossBranchTransfer |
| I Volunteers | 72–77 | `volunteers/` | `features/volunteers/` | VolunteerProfile, Rota |
| J Children's | 78–85 | `childrens/` | `features/childrens/` | ChildProfile, IncidentReport |
| K Reporting | 86–92 | `reporting/` | `features/reporting/` | ReportDefinition, ReportRun |
| L Admin | 93–102 | `admin-security/` | `features/settings/` | User, AuditLog, TenantSettings |
| M Import | 103–107 | `import/` | `features/onboarding/` | ImportJob, ImportRow |

**Cross-cutting:** TenantMiddleware + RLS (`common/middleware/`, `packages/database/`); PlanGuard (`common/services/plan-guard.service.ts`); Zod (`packages/shared/schemas/`); UI (`packages/ui/components/oikobase/`).

### Integration Points

**External (by phase):** Paystack (P1), Resend (P1), Stripe/PayPal/Africa's Talking (P2), Expo Push (P3), Cloudflare CDN (P1).

**MoMo giving flow:** Mobile/Web → `POST /api/v1/public/give` → PaystackAdapter → webhook → BullMQ `giving.process-webhook` → donation Paid → SMS receipt via `messaging.send-sms`.

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:** Turborepo + NestJS + Prisma 7.8.0 + PostgreSQL 17.10 RLS + Redis/BullMQ + Vite/shadcn + Expo SDK 56 form a coherent stack with no version conflicts. REST supports webhooks; Zod bridges API and frontend validation.

**Pattern Consistency:** snake_case DB → camelCase API → PascalCase React; RFC 7807 errors; integer minor-unit currency; 404 for cross-branch access — all aligned with security and UX decisions.

**Structure Alignment:** One API module and admin feature folder per PRD module A–M; adapter pattern for external services; cross-cutting concerns in `common/`.

### Requirements Coverage Validation ✅

**Functional Requirements:** All 107 FRs map to API modules, admin features, and Prisma models. Post-MVP modules O–U gated via feature flags (404 when off).

**Scope decision (2026-06-21):** Module S website/podcast/basic social deferred Post-MVP (D-1). Architecture reserves public web routes; no Phase 1 implementation. See `scope-decisions-2026-06-21.md`.

**Non-Functional Requirements:** Performance (Vite split, CDN, async reports), security (RLS + mandatory isolation tests), compliance (regional adapters), accessibility (shadcn + packages/ui) — all architecturally supported.

### Implementation Readiness Validation ✅

Critical decisions documented with verified versions. Monorepo structure, module mapping, and 24 agent conflict patterns defined. Important gap: `addendum.md` stub (ERD, full API catalog, runbooks) to populate during implementation.

### Gap Analysis Results

| Priority | Gap | Resolution |
|----------|-----|------------|
| Important | `addendum.md` stub | Fill during first implementation stories |
| Important | Prisma 7 + RLS reference impl | First story: middleware + isolation test |
| Resolved | Module S website/podcast/social | Deferred Post-MVP per scope-decisions-2026-06-21.md (D-1) |
| Nice-to-have | Storybook, contract tests, load test plan | Post-scaffold enhancements |

**Critical gaps:** None.

### Architecture Completeness Checklist

**Requirements Analysis:** [x] context, scale, constraints, cross-cutting concerns

**Architectural Decisions:** [x] versions, stack, integrations, performance

**Implementation Patterns:** [x] naming, structure, communication, process

**Project Structure:** [x] directory tree, boundaries, integration points, FR mapping

### Architecture Readiness Assessment

**Overall Status:** READY WITH MINOR GAPS

**Confidence Level:** High

**Key Strengths:** Pool + RLS tenant isolation; 107 FR module mapping; payment/SMS adapter pattern; agent conflict prevention (currency, tenant context, glossary, errors).

**Areas for Future Enhancement:** addendum population; Module S architecture; multi-region DB (Phase 5); read replicas (Stage 2).

### Implementation Handoff

**AI Agent Guidelines:**
- Follow this document as single source of truth for all technical decisions
- Enforce implementation patterns — especially RLS context, minor-unit currency, RFC 7807, PRD Glossary terms
- Reference FR IDs in OpenAPI, tests, and commits
- RLS isolation tests required before merging tenant-scoped table changes

**First Implementation Priority:**

```bash
pnpm dlx create-turbo@latest oikobase -m pnpm
```

Then scaffold `packages/database`, `apps/api` (TenantMiddleware + auth), `apps/admin` (Vite + shadcn). First story: monorepo init + Tenant/User/Person models + RLS proof-of-concept.
