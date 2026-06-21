---
stepsCompleted: [1, 2, 3, 4]
inputDocuments:
  - prds/prd-oikobase-2026-06-20/prd.md
  - prds/prd-oikobase-2026-06-20/addendum.md
  - architecture.md
  - ux-designs/ux-oikobase-2026-06-20/DESIGN.md
  - ux-designs/ux-oikobase-2026-06-20/EXPERIENCE.md
  - ux-designs/ux-oikobase-2026-06-20/review-accessibility.md
---

# oikobase - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for oikobase, decomposing the requirements from the PRD, UX Design if it exists, and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

FR-1: Person Profile Management — Authorized roles create, read, update, and deactivate Person Profiles with full contact, milestone, department, consent, and timeline fields.
FR-2: Configurable Lifecycle Stages — Church Super Admin defines ordered lifecycle stage labels as JSON array driving communications and pastoral targeting.
FR-3: Household Linking — Admins create Households linking spouses, children, guardians; household-level address and comms preferences apply to linked Persons.
FR-4: Member Directory and Export — Role-gated admin directory with optional member-facing directory; Excel/PDF export respects RBAC and privacy settings.
FR-5: Membership Application Workflow — Public/in-app application forms with multi-step approval; approved applications create or update Person as Member.
FR-6: Member Self-Service Portal — Members update profile, view giving history, download statements, RSVP, manage groups, prayer requests, consent, and data export/deletion.
FR-7: Engagement Scoring — Nightly Engagement Score 0–100 from configurable weighted signals; opt-in per Tenant with tier distribution and pastoral alerts.
FR-8: Referral Tracking — Referrer captured at visitor registration or membership application; referral chain report and recognition certificates.
FR-9: Alumni and Former Member Tracking — Extended statuses with exit reason, alumni comms with consent, re-engagement flag on return check-in.
FR-10: Birthday and Anniversary Automation — Automated SMS/email greetings on birthday and wedding anniversary using church templates at 08:00 local time.

FR-11: Service Attendance Capture — Record attendance via headcount batch, admin check-in, member one-tap mobile, and QR scan per Service Occurrence.
FR-12: Visitor Registration and Conversion — First-time visitors registered at door or mobile; automatic follow-up assignment; conversion tracking.
FR-13: Attendance Dashboard and Alerts — Weekly trends, first-timers, drop-off alerts; summaries by service type and campus for multi-branch.
FR-14: Offline SMS Check-In — Members send CHECKIN [member code] to church SMS number; background worker creates attendance record.
FR-15: Pastoral Appointment Attendance — Pastoral appointments scheduled and logged as separate attendance category linked to Pastoral Care.
FR-16: Attendance Offline Mobile Queue — Member app queues check-in locally when offline; syncs on connectivity restore without duplicates.
FR-17: QR Code Generation — Each Member Profile has unique Tenant-scoped QR code for door scanning; printable and revocable.
FR-18: Headcount Batch Entry — Admin enters aggregate headcount per Service Occurrence without individual Person records.

FR-19: Pluggable Payment Gateway Configuration — Finance Admin enables Paystack, Stripe, and/or PayPal per plan limits with test/live API keys.
FR-20: Digital Donation Flow — Member or public donor completes donation; system records pledged_amount and settled_amount after webhook with fee deduction.
FR-21: Funds and Pledge Management — Finance Admin configures funds including segregated Welfare fund; members pledge to campaigns with fulfilment tracking.
FR-22: Donor Records and Statements — Full giving history per Person; annual PDF statement; immutable posted donations with reversing entries only.
FR-23: Financial Dashboard and Expense Tracking — Real-time giving dashboard; expense entry by category; monthly income vs expenditure report.
FR-24: Payment Reconciliation Views — Pending, failed, successful views per gateway; webhook event log for audit.
FR-25: Multi-Currency Display — Church sets primary currency; cross-currency transactions show original and converted amounts.
FR-26: Capital Campaign Management — Campaign with goal, public page, thermometer, pledges, matching gifts, and donor acknowledgments.
FR-27: Physical Offering Dual-Entry Workflow — Two Finance Admins independently enter denomination breakdown; discrepancy flagging; deposit confirmation.
FR-28: Mobile Money and USSD Routing — USSD short code routes payment to church subaccount via registered phone number match.
FR-29: Budget Planning and Approval — Annual budget by fund/category; budget vs actual dashboard; approval workflow with lock.
FR-30: Bank Reconciliation — Bank account registry; statement import; auto-match; exception queue; sign-off locks period.
FR-31: Petty Cash Management — Petty cash fund with disbursements, replenishment request, and reconciliation report.
FR-32: Financial Audit Export — On-demand audit package with trial balance, income statement, fund breakdown, ledger; Excel + signed PDF.
FR-33: Role Separation for Collectors — Offering collector role can record collections but cannot edit posted Donation records.
FR-34: Large Transaction Dual Approval — Configurable threshold triggers second approver for large donations, expenses, or journal corrections.
FR-35: Paystack Platform Transaction Fee — Default 1% platform fee on Paystack subaccount donations deducted before church settlement.

FR-36: Event Creation and Calendar — Admin creates events with public and internal calendar views in church local timezone.
FR-37: RSVP and Capacity Management — Members RSVP; capacity limits enforced; waitlist promotes on cancellation.
FR-38: Custom Registration Fields — Registration form builder with basic custom fields (text, select, checkbox).
FR-39: Paid Event Registration — Paid registrations process through enabled gateways reusing Module C flow.
FR-40: Event Attendance Reconciliation — Compare registered vs attended lists; mark attendance at event check-in.
FR-41: Event Announcements — Push, SMS, email announcements to registrants or segments respecting opt-out.
FR-42: Sermon Archive — Upload audio/video sermon linked to Service Occurrence; members access via app and portal.

FR-43: Group Creation and Roster — Admin creates groups with name, category, schedule, leader, public/private flag; roster roles.
FR-44: Zonal Hierarchy — Cell groups organized into Zones and Districts for large churches and denominations.
FR-45: Group Meeting Attendance — Cell Leader records group meeting attendance via mobile or web.
FR-46: Group Messaging — Permission-limited broadcast to group via SMS, email, push within plan quotas.
FR-47: Cell Leader Mobile Tools — Mobile attendance, prayer request broadcast, group health summary for leaders.
FR-48: Leader Performance Metrics — Zone leaders view cell leader attendance rates and reporting compliance.
FR-49: Department Groups — Ministry teams modeled as groups with department tag and department-scoped visibility.

FR-50: Platform Email Sending — Default send via platform Resend subdomain; Growth+ custom domain with DKIM/SPF verification.
FR-51: Pluggable SMS Provider — Default Africa's Talking; Mega+ custom Sender ID; E.164 normalization; opt-in enforced at query layer.
FR-52: Campaign and Segment Messaging — Comms Admin sends bulk email/SMS to segments with template variables.
FR-53: Push Notifications — FCM push for event reminders, follow-up tasks, giving confirmations, birthdays, urgent announcements.
FR-54: Prayer Request Submission — Members submit prayer requests via app/portal; assigned to pastoral team queue.
FR-55: Digital Weekly Bulletin — Drag-and-drop bulletin builder; publish to app, PDF, optional web page; scheduled publish.
FR-56: Polls and Surveys — Survey builder with multiple choice, rating, open text; anonymous option; analytics dashboard.
FR-57: Anonymous Feedback Channel — Anonymous feedback with safeguarding auto-escalation; restricted inbox; tokenized anonymous reply.
FR-58: WhatsApp Business Integration (Phase 2) — Official WhatsApp Business API for templates, broadcasts, two-way comms.
FR-59: Telegram Bot Integration (Phase 2) — Telegram channel linking, automated posts, prayer/RSVP commands via adapter pattern.

FR-60: Visitor Assimilation Pipeline — New visitor triggers pipeline with optional automated Day 0/2/7/14 sequences.
FR-61: Pastoral Care Assignments — Pastor or elder assigned member cohort; follow-up tasks for inactive, bereaved, welfare cases.
FR-62: Attendance-Based Pastoral Alerts — Auto-flag members missing 3+ consecutive services for follow-up task creation.
FR-63: Welfare Case Management — Track welfare support types; visit logs; welfare fund disbursements segregated.
FR-64: Marriage Counselling Tracking — Pre-marital programme sessions, confidential notes, completion certificate.
FR-65: Bereavement Support Workflow — Case creation triggers automated Day 0/1/3/7/30 tasks; closure requires outcome summary.
FR-66: Welfare Fund Separation — Welfare donations and disbursements report separately from general giving in all Module C reports.

FR-67: Branch Tenant Provisioning — Denomination Admin provisions branch Tenants with inherited config and isolated data.
FR-68: Denomination Dashboard — HQ view of membership, attendance, giving aggregates across branches.
FR-69: Cross-Branch Member Transfer — Record member move between branches with history preservation and optional approval.
FR-70: Branch Data Isolation Enforcement — Branch-scoped queries enforced server-side; cross-branch ID returns 404 not 403.
FR-71: Consolidated Financial Reporting — National executive PDF/Excel across branches with fund and gateway breakdown.

FR-72: Volunteer Profile and Skills — Volunteer profile with skills, availability, service history, role tags.
FR-73: Rota Scheduling and Reminders — Weekly shift assignments with automated reminders 48 hours before.
FR-74: Volunteer Shift Check-In — Volunteer checks in to assigned shift; hours tracked for appreciation reports.
FR-75: Background Check Initiation — Children's Admin initiates check via provider adapter; webhook stores pass/fail/pending only.
FR-76: Background Check Expiry and Blocking — Expired or failed checks block children's ministry scheduling automatically.
FR-77: Volunteer Integration with Events — Volunteer rota links to events and Service Occurrences for ushers, tech, welcome teams.

FR-78: Guardian Check-In and Check-Out — Matching guardian QR or PIN to child; teacher dashboard; parent push on check-in/out.
FR-79: Age-Based Room Assignment — Automatic class/room assignment by age and configured rules with capacity enforcement.
FR-80: Teacher-Child Ratio Enforcement — Configurable ratio with alerts when understaffed (default 1:6 under-12).
FR-81: Digital Parental Consent — Consent forms for activities, medical treatment, photography; immutable storage.
FR-82: Child Medical Records and Allergy Alerts — Allergies, medications, conditions, emergency contacts; snack distribution cross-check.
FR-83: Incident Reporting — Structured incident form with restricted access to Children's Admin and Senior Pastor.
FR-84: Youth Transition Bridge — Age threshold flags transition; parent notification; children's history archived.
FR-85: Camp and Retreat Safeguarding — Elevated requirements: consent, ratio, medical forms, debrief before close.

FR-86: Standard Module Dashboards — Attendance, giving, comms, cell group, welfare dashboards with role-gated CSV/PDF export.
FR-87: Custom Report Builder — Drag-and-drop report from multiple sources; filters, columns, aggregations; save and schedule delivery.
FR-88: Year-on-Year Growth Analytics — Membership, attendance, giving compared across calendar years.
FR-89: Retention and Churn Analysis — Members not attended 30/60/90 days; retention trend lines.
FR-90: Tithe Compliance Report (Opt-In) — Compares giving ≥10% estimated income vs irregular givers when church and members consent.
FR-91: Giving Capacity Scoring (Anonymized) — High/Medium/Low tiers from historical patterns; no individual identification in default view.
FR-92: Referral and Engagement Distribution Reports — Referral source and engagement tier distribution over time.

FR-93: Role-Based Access Control — Church Super Admin assigns roles with optional per-module overrides; server-side enforcement.
FR-94: Audit Logging — Sensitive operations log actor, timestamp, Tenant, before/after values; 7-year retention.
FR-95: Church Settings and Branding — Logo, colours, church name, country, currency, date format, language, tax regime configurable.
FR-96: Integration Settings Management — Payment gateways, email, SMS provider credentials with test connection action.
FR-97: Custom Fields on Person Profile — Admin adds church-specific fields without code changes; usable in segments and reports.
FR-98: Feature Flags per Tenant — Enable/disable modules via configuration for gradual rollout of post-MVP modules O–U.
FR-99: Two-Factor Authentication — TOTP, SMS OTP, email OTP; mandatory default for Finance Admin, Children's Admin, Super Admin.
FR-100: Single Sign-On (Mega/Diocese) — Google Workspace and Microsoft Entra OIDC; JIT provisioning with admin approval.
FR-101: Data Residency Selection — Church selects region at signup; Africa available at launch; EU/US Phase 5.
FR-102: Platform Super Admin Impersonation — Time-limited impersonation with MFA and full audit trail; 1-hour session max.

FR-103: CSV/Excel Import with Column Mapping — Admin uploads file; maps columns to Person fields; preview before commit.
FR-104: Duplicate Detection and Merge — Detect duplicates by phone, email, name similarity; admin chooses merge or skip strategy.
FR-105: Historical Giving and Attendance Import — Import past giving and attendance records linked to matched Person records.
FR-106: Import Validation Report and Onboarding Goal — Post-import report with errors, warnings, success count; wizard tracks elapsed onboarding time targeting under 31 minutes.
FR-107: Self-Serve Tenant Provisioning — Signup creates Tenant, subdomain, 30-day Growth plan trial, email verification, reCAPTCHA.

### NonFunctional Requirements

NFR-1: Performance — Admin dashboard primary views load in under 3 seconds on 4G connections.
NFR-2: Performance — API p95 response time under 500ms excluding report generation endpoints.
NFR-3: Performance — Report generation runs asynchronously with progress indicator and completion notification.
NFR-4: Availability — 99.9% monthly uptime excluding scheduled Tuesday 2–4 AM local maintenance windows; never Sunday maintenance.
NFR-5: Scalability — Platform supports 500 Tenants in Year 1 without architecture change; horizontal worker scaling for imports and messaging.
NFR-6: Security — Encryption at rest for credentials, bank accounts, and sensitive pastoral notes; TLS 1.2+ in transit.
NFR-7: Security — RBAC plus Tenant isolation enforced on every database query; RLS at PostgreSQL layer.
NFR-8: Security — Cross-branch unauthorized access returns 404 not 403 to prevent branch enumeration.
NFR-9: Reliability — Message and payment job queues with retry policy and dead-letter queue handling.
NFR-10: Reliability — Payment webhooks processed idempotently; duplicate gateway transaction IDs create exactly one Donation.
NFR-11: Accessibility — Admin web WCAG 2.1 AA target for core flows (signup wizard, people CRUD, giving config, attendance, finance entry, Safe Check-in).
NFR-12: Accessibility — Mobile supports system font scaling with layouts that reflow without clipped text.
NFR-13: Observability — Structured logs with PII redaction; audit log retention 7 years; health check endpoint for platform monitoring.
NFR-14: Localization — English MVP; JSON translation files per user preferred language extensible in Phase 5+.
NFR-15: Payment reliability — Greater than 99.5% of successful gateway charges marked Paid within 1 minute of webhook receipt (SM-2).
NFR-16: Onboarding — Median church completes signup through wizard in under 31 minutes (SM-1).
NFR-17: Data export SLA — Member and church export requests fulfilled within 24 hours (SM-10).
NFR-18: Feature-flag rollback — Feature-flag canary rollback in under 5 minutes without data loss (SM-9).

### Additional Requirements

**Starter template (Epic 1 Story 1):** Initialize Turborepo + pnpm monorepo with official scaffolds: NestJS API (`apps/api`), Vite + React + shadcn admin (`apps/admin`), public web (`apps/web`), member portal (`apps/portal`), platform console (`apps/platform`), Expo mobile (`apps/mobile`), shared packages (`packages/database`, `packages/shared`, `packages/ui`, `packages/config`).

**Data architecture:** PostgreSQL 17 with Prisma 7.8.0; shared schema multi-tenancy with RLS policies; `SET app.current_tenant_id` session context per request; integer minor-unit currency storage; append-only audit_logs table with 7-year retention.

**Authentication and security:** JWT access + refresh tokens encoding churchId, userId, role, plan; bcrypt cost 12; mandatory 2FA for Finance Admin, Children's Admin, Super Admin; AES-256-GCM field-level encryption for credentials, bank accounts, pastoral notes; webhook signature verification with idempotency keys in Redis + DB.

**API patterns:** REST over HTTPS with `/api/v1/` prefix; OpenAPI 3.1 via `@nestjs/swagger`; RFC 7807 Problem Details for errors; HTTP 402 for PlanGuard limits; dedicated `/webhooks/paystack`, `/webhooks/stripe`, `/webhooks/paypal` endpoints.

**Frontend architecture:** TanStack Query v5 for server state; React Hook Form + Zod resolver; React Router v7; shadcn/ui in `packages/ui`; tenant theming via CSS variables with server-side WCAG validation on save; TanStack Table v8 for dense admin tables; Expo SQLite + SQLCipher offline queue for mobile.

**Job queue and messaging:** BullMQ 5.79.0 on Redis 7.4 for email (Resend), SMS (Africa's Talking adapter), imports, engagement score recalculation, report generation; queue naming `{domain}.{action}` with churchId in payload.

**Infrastructure (Stage 1):** Docker Compose on single VPS with api, worker, admin, web, postgres, redis, minio containers; Nginx/Caddy reverse proxy; Cloudflare CDN for static assets; GitHub Actions CI/CD (lint → test → build → deploy); never deploy on Sunday.

**Infrastructure (Stage 2 deferred):** Horizontal API nodes, dedicated worker pool, PostgreSQL read replica, Kubernetes orchestration.

**Payment adapters:** Pluggable Paystack (Phase 1 primary), Stripe, PayPal adapters implementing port interface in `giving/adapters/`; 1% platform fee calculation on Paystack subaccounts.

**SMS adapters:** Pluggable `SmsProvider` port/adapter pattern in `communications/adapters/`; Africa's Talking default.

**Feature flags:** Database-backed `tenant_features` table + Redis cache; disabled module API returns 404 `feature_disabled`; no partial UI for Modules O–U.

**Tenant resolution:** 3-layer — (1) host subdomain lookup, (2) JWT churchId validation, (3) mobile X-Church-Id header match; mismatch returns 401.

**PlanGuard:** Server-side middleware enforcing member/admin/gateway/SMS/storage/branch limits on every gated operation; enforced in service layer not controller-only.

**Naming conventions:** PostgreSQL snake_case tables/columns with `church_id` tenant column; Prisma PascalCase models; API plural kebab-case resources; PRD Glossary terms (Person not Member entity, Tenant/church, Service Occurrence, Fund/Designation, PlanGuard).

**Implementation sequence (architecture):** (1) Monorepo scaffold + core models, (2) RLS + TenantMiddleware + JWT auth, (3) PlanGuard + billing stub, (4) People module, (5) Paystack + webhook + public giving, (6) Onboarding wizard, (7) Attendance + import, (8) BullMQ workers, (9) Portal + remaining modules, (10) Expo mobile Phase 3.

**PRD addendum gaps to track:** Demographic breakdown report; YouTube Live embed; routine annual financial leadership PDF; engagement score default weight table. **Deferred Post-MVP (D-1):** Free-tier website, podcast feed, basic social feed — see `scope-decisions-2026-06-21.md`.

**Regional compliance adapters:** Ghana DPA consent flows; GDPR export/delete Phase 5; US 501(c)(3) receipts; COPPA mode for US churches; per-tenant country drives payment/SMS/tax/receipt templates.

**Mobile offline:** SQLite + SQLCipher local queue for check-in, prayer, RSVP, giving intent; sync on reconnect with conflict resolution toast.

**File storage:** S3-compatible object storage (MinIO Stage 1) for logos, CSV imports, sermon archive, audit export packages.

### UX Design Requirements

UX-DR1: Implement design token system in `packages/ui` from DESIGN.md — colors, typography, spacing, rounded corners, and component token mappings.
UX-DR2: Runtime tenant primary theming via CSS variables injected from Church Settings API; applies to portal, app, and receipts within 5 minutes (FR-95).
UX-DR3: Build `{components.church-branding-preview}` — live WCAG 2.1 AA contrast preview on button and receipt surfaces; save blocked when tenant primary fails AA check.
UX-DR4: Build `{components.give-amount-keypad}` — fund-first → amount → payment method flow; 44px min touch targets; tab order, digit keys, Backspace/Clear, visible focus ring per DESIGN.md.
UX-DR5: Public giving keypad screen reader contract — `aria-live="polite"` amount display, accessible key labels ("Digit 5", "Backspace"), CTA label includes fund + amount ("Pay GHS 50.00 tithe with MoMo").
UX-DR6: Build `{components.plan-guard-modal}` — shadcn Dialog with limit name, usage meter (warning at ≥80%), plan comparison table, focus trap, Esc closes, upgrade CTA.
UX-DR7: Build onboarding wizard with elapsed timer + step checklist always visible; pauses (does not reset timer) on CSV duplicate validation report until merge confirmed.
UX-DR8: Build `{components.trial-banner}` — persistent below top bar during Growth trial with days remaining and day-31 downgrade summary.
UX-DR9: Build `{components.safeguarding-banner}` — full-width persistent banner on teacher roster when allergy/medical flag present; cannot dismiss without acknowledgment; `role="alertdialog"` with focus trap.
UX-DR10: Build `{components.impersonation-banner}` — full-width top strip visible on all impersonated admin pages with one-click exit.
UX-DR11: Build dual-entry physical offering sheet — two independent Finance Admin sessions; side-by-side reconciliation with `{components.reconciliation-match}` (green border) and `{components.reconciliation-discrepancy}` (red border + pale fill); icon + text + `aria-live` on match/mismatch (not colour alone).
UX-DR12: Build `{components.offline-indicator}` — compact pill in mobile status area when offline; toast on sync success/failure.
UX-DR13: Build `{components.person-profile-header}` — photo, name, lifecycle stage pill, engagement tier (when opted in), quick actions.
UX-DR14: Build admin data tables — compact row height, sticky header on scroll, zebra/hover via `{components.data-table-row-hover}`, paginate never infinite scroll on finance/audit.
UX-DR15: Implement admin sidebar IA per EXPERIENCE.md — role-scoped navigation; Senior Pastor excludes finance export by default; feature-flagged modules hidden from nav.
UX-DR16: Implement global search via shadcn Command palette (⌘K / Ctrl+K) plus visible keyboard-free alternative entry point.
UX-DR17: Implement member mobile bottom tabs — Home, Give, Events, Profile; biometric re-auth before giving history/payment with PIN/password fallback.
UX-DR18: Use skeleton loaders matching final layout dimensions on dashboards and directories — no spinners alone on primary views.
UX-DR19: Return 404 page (not 403) for cross-branch unauthorized access and feature-flagged-off module routes.
UX-DR20: Digital receipt template — church logo, tenant-primary header rule, line items for pledged amount, gateway fee, platform fee (1%), net to church in `{typography.numeric}` tabular figures.
UX-DR21: Engagement score badge hidden when tenant opt-in disabled; tier labels Active/At Risk/Inactive with non-colour differentiation (icons/text always visible).
UX-DR22: Admin responsive breakpoints — sidebar expanded ≥lg, collapsed icons md–lg, sheet + horizontal scroll sticky first column <md.
UX-DR23: Public giving single-column layout all viewports; keypad full width on <md.
UX-DR24: Voice and tone microcopy per EXPERIENCE.md — no celebratory gamification, fee transparency on receipts, Ghana-first GHS/DD/MM/YYYY/MoMo vocabulary.
UX-DR25: PlanGuard gate — never silent disable; server-side block always paired with modal explaining specific limit and upgrade path.
UX-DR26: MoMo pending state — "Waiting for MoMo confirmation…" with cancel/retry after timeout; `aria-live` on status transition to failed.
UX-DR27: Ratio violation block on Safe Check-in — `role="alert"` with adult:child ratio exceeded message.
UX-DR28: **[Deferred Post-MVP — D-2]** Dark mode semantic token pairs; Phase 1 ships light mode only.
UX-DR29: Admin table horizontal scroll — keyboard-accessible navigation to off-screen columns per architecture NFR.
UX-DR30: Safeguarding and impersonation banners use `role="alert"` or live region; form errors programmatically associated with visible text (not colour alone).

### FR Coverage Map

FR-1: Epic 2 — Person Profile Management
FR-2: Epic 2 — Configurable Lifecycle Stages
FR-3: Epic 2 — Household Linking
FR-4: Epic 2 — Member Directory and Export
FR-5: Epic 2 — Membership Application Workflow
FR-6: Epic 2 — Member Self-Service Portal
FR-7: Epic 2 — Engagement Scoring
FR-8: Epic 2 — Referral Tracking
FR-9: Epic 2 — Alumni and Former Member Tracking
FR-10: Epic 2 — Birthday and Anniversary Automation
FR-11: Epic 3 — Service Attendance Capture
FR-12: Epic 3 — Visitor Registration and Conversion
FR-13: Epic 3 — Attendance Dashboard and Alerts
FR-14: Epic 3 — Offline SMS Check-In
FR-15: Epic 3 — Pastoral Appointment Attendance
FR-16: Epic 12 — Attendance Offline Mobile Queue
FR-17: Epic 3 — QR Code Generation
FR-18: Epic 3 — Headcount Batch Entry
FR-19: Epic 4 — Pluggable Payment Gateway Configuration
FR-20: Epic 4 — Digital Donation Flow
FR-21: Epic 4 — Funds and Pledge Management
FR-22: Epic 4 — Donor Records and Statements
FR-23: Epic 4 — Financial Dashboard and Expense Tracking
FR-24: Epic 4 — Payment Reconciliation Views
FR-25: Epic 4 — Multi-Currency Display
FR-26: Epic 4 — Capital Campaign Management
FR-27: Epic 4 — Physical Offering Dual-Entry Workflow
FR-28: Epic 4 — Mobile Money and USSD Routing
FR-29: Epic 4 — Budget Planning and Approval
FR-30: Epic 4 — Bank Reconciliation
FR-31: Epic 4 — Petty Cash Management
FR-32: Epic 4 — Financial Audit Export
FR-33: Epic 4 — Role Separation for Collectors
FR-34: Epic 4 — Large Transaction Dual Approval
FR-35: Epic 4 — Paystack Platform Transaction Fee
FR-36: Epic 5 — Event Creation and Calendar
FR-37: Epic 5 — RSVP and Capacity Management
FR-38: Epic 5 — Custom Registration Fields
FR-39: Epic 5 — Paid Event Registration
FR-40: Epic 5 — Event Attendance Reconciliation
FR-41: Epic 5 — Event Announcements
FR-42: Epic 5 — Sermon Archive
FR-43: Epic 6 — Group Creation and Roster
FR-44: Epic 6 — Zonal Hierarchy
FR-45: Epic 6 — Group Meeting Attendance
FR-46: Epic 6 — Group Messaging
FR-47: Epic 6 — Cell Leader Mobile Tools (web); mobile surface in Epic 12
FR-48: Epic 6 — Leader Performance Metrics
FR-49: Epic 6 — Department Groups
FR-50: Epic 7 — Platform Email Sending
FR-51: Epic 7 — Pluggable SMS Provider
FR-52: Epic 7 — Campaign and Segment Messaging
FR-53: Epic 7 — Push Notifications
FR-54: Epic 7 — Prayer Request Submission
FR-55: Epic 7 — Digital Weekly Bulletin
FR-56: Epic 7 — Polls and Surveys
FR-57: Epic 7 — Anonymous Feedback Channel
FR-58: Epic 7 — WhatsApp Business Integration (Phase 2)
FR-59: Epic 7 — Telegram Bot Integration (Phase 2)
FR-60: Epic 8 — Visitor Assimilation Pipeline
FR-61: Epic 8 — Pastoral Care Assignments
FR-62: Epic 8 — Attendance-Based Pastoral Alerts
FR-63: Epic 8 — Welfare Case Management
FR-64: Epic 8 — Marriage Counselling Tracking
FR-65: Epic 8 — Bereavement Support Workflow
FR-66: Epic 8 — Welfare Fund Separation
FR-67: Epic 12 — Branch Tenant Provisioning
FR-68: Epic 12 — Denomination Dashboard
FR-69: Epic 12 — Cross-Branch Member Transfer
FR-70: Epic 12 — Branch Data Isolation Enforcement
FR-71: Epic 12 — Consolidated Financial Reporting
FR-72: Epic 9 — Volunteer Profile and Skills
FR-73: Epic 9 — Rota Scheduling and Reminders
FR-74: Epic 9 — Volunteer Shift Check-In
FR-75: Epic 9 — Background Check Initiation
FR-76: Epic 9 — Background Check Expiry and Blocking
FR-77: Epic 9 — Volunteer Integration with Events
FR-78: Epic 10 — Guardian Check-In and Check-Out
FR-79: Epic 10 — Age-Based Room Assignment
FR-80: Epic 10 — Teacher-Child Ratio Enforcement
FR-81: Epic 10 — Digital Parental Consent
FR-82: Epic 10 — Child Medical Records and Allergy Alerts
FR-83: Epic 10 — Incident Reporting
FR-84: Epic 10 — Youth Transition Bridge
FR-85: Epic 10 — Camp and Retreat Safeguarding
FR-86: Epic 11 — Standard Module Dashboards
FR-87: Epic 11 — Custom Report Builder
FR-88: Epic 11 — Year-on-Year Growth Analytics
FR-89: Epic 11 — Retention and Churn Analysis
FR-90: Epic 11 — Tithe Compliance Report (Opt-In)
FR-91: Epic 11 — Giving Capacity Scoring (Anonymized)
FR-92: Epic 11 — Referral and Engagement Distribution Reports
FR-93: Epic 1 — Role-Based Access Control
FR-94: Epic 1 — Audit Logging
FR-95: Epic 1 — Church Settings and Branding
FR-96: Epic 1 — Integration Settings Management
FR-97: Epic 1 — Custom Fields on Person Profile
FR-98: Epic 1 — Feature Flags per Tenant
FR-99: Epic 1 — Two-Factor Authentication
FR-100: Epic 12 — Single Sign-On (Mega/Diocese)
FR-101: Epic 12 — Data Residency Selection
FR-102: Epic 1 — Platform Super Admin Impersonation
FR-103: Epic 1 — CSV/Excel Import with Column Mapping
FR-104: Epic 1 — Duplicate Detection and Merge
FR-105: Epic 1 — Historical Giving and Attendance Import
FR-106: Epic 1 — Import Validation Report and Onboarding Goal
FR-107: Epic 1 — Self-Serve Tenant Provisioning

## Epic List

### Epic 1: Church Sign-Up & Guided Launch
A pastor can self-serve signup, brand the church, import members, configure integrations, and schedule the first service in under 31 minutes (UJ-1).
**FRs covered:** FR-93, FR-94, FR-95, FR-96, FR-97, FR-98, FR-99, FR-102, FR-103, FR-104, FR-105, FR-106, FR-107

### Epic 2: People, Households & Member Directory
Church staff manage canonical member records — profiles, households, lifecycle stages, applications, engagement scoring, and member self-service portal.
**FRs covered:** FR-1, FR-2, FR-3, FR-4, FR-5, FR-6, FR-7, FR-8, FR-9, FR-10

### Epic 3: Service Attendance & Visitor Engagement
Ushers and leaders capture Sunday attendance, register visitors, and monitor engagement trends.
**FRs covered:** FR-11, FR-12, FR-13, FR-14, FR-15, FR-17, FR-18

### Epic 4: Digital & Physical Giving
Members give via Paystack/MoMo; finance teams record physical offerings with dual-entry verification; leadership sees unified giving dashboards.
**FRs covered:** FR-19, FR-20, FR-21, FR-22, FR-23, FR-24, FR-25, FR-26, FR-27, FR-28, FR-29, FR-30, FR-31, FR-32, FR-33, FR-34, FR-35

### Epic 5: Events, Registrations & Sermon Archive
Staff create events, manage RSVP/waitlists, run paid registrations, and publish sermon archives.
**FRs covered:** FR-36, FR-37, FR-38, FR-39, FR-40, FR-41, FR-42

### Epic 6: Small Groups & Cell Ministry
Cell leaders manage rosters, zonal hierarchy, group attendance, and leader messaging within permission scope.
**FRs covered:** FR-43, FR-44, FR-45, FR-46, FR-47, FR-48, FR-49

### Epic 7: Church Communications Hub
Comms admins send segmented email/SMS/push campaigns, publish bulletins, run polls, and handle safeguarding feedback escalation.
**FRs covered:** FR-50, FR-51, FR-52, FR-53, FR-54, FR-55, FR-56, FR-57, FR-58, FR-59

### Epic 8: Pastoral Care & Welfare
Pastors manage visitor assimilation pipelines, follow-up tasks, welfare cases, bereavement workflows, and welfare fund segregation.
**FRs covered:** FR-60, FR-61, FR-62, FR-63, FR-64, FR-65, FR-66

### Epic 9: Volunteer Scheduling & Safeguarding Checks
Ministry coordinators schedule volunteer rotas, track hours, and enforce background check gating for children's ministry.
**FRs covered:** FR-72, FR-73, FR-74, FR-75, FR-76, FR-77

### Epic 10: Children's Ministry Safe Check-In
Teachers run guardian-matched check-in/out with ratio enforcement, medical alerts, consent, and incident reporting.
**FRs covered:** FR-78, FR-79, FR-80, FR-81, FR-82, FR-83, FR-84, FR-85

### Epic 11: Insights, Dashboards & Custom Reports
Leadership views module dashboards, builds custom reports, and accesses YoY, retention, tithe compliance, and engagement analytics.
**FRs covered:** FR-86, FR-87, FR-88, FR-89, FR-90, FR-91, FR-92

### Epic 12: Denomination Scale & Member Mobile
Denomination HQ provisions branches with data isolation; members use the Android app for giving, check-in, RSVP, and offline sync.
**FRs covered:** FR-16, FR-67, FR-68, FR-69, FR-70, FR-71, FR-100, FR-101

## Epic 1: Church Sign-Up & Guided Launch

A pastor can self-serve signup, brand the church, import members, configure integrations, and schedule the first service in under 31 minutes (UJ-1).

### Story 1.1: Monorepo Scaffold & Development Environment

As a **developer**,
I want a Turborepo monorepo with API, admin web, and shared packages scaffolded,
So that the team can build all OikoBase surfaces with shared types and consistent tooling.

**Acceptance Criteria:**

**Given** a fresh clone of the repository
**When** I run `pnpm install` and `pnpm dev`
**Then** NestJS API (`apps/api`), Vite admin (`apps/admin`), and `packages/database`, `packages/shared`, `packages/ui`, `packages/config` are present and start without errors
**And** Docker Compose provides PostgreSQL 17, Redis 7.4, and MinIO for local development
**And** TypeScript strict mode and shared ESLint/Prettier configs apply across all packages

### Story 1.2: Tenant Core Schema with RLS Isolation

As a **platform operator**,
I want tenant data isolated at the database layer via Row-Level Security,
So that no church can access another church's data even if application code omits a filter (FR-70 pattern, NFR-7).

**Acceptance Criteria:**

**Given** Prisma schema with `Church` and `User` models in `packages/database`
**When** a request sets `app.current_tenant_id` via TenantMiddleware before any query
**Then** RLS policies on tenant-scoped tables return only rows matching the session tenant
**And** CI includes an RLS isolation test that proves cross-tenant reads return zero rows
**And** migrations run via superuser role; app connects as non-superuser `app_user`

### Story 1.3: JWT Authentication & RBAC Foundation

As a **church staff member**,
I want to log in with role-based permissions enforced server-side,
So that I only access features my role permits (FR-93).

**Acceptance Criteria:**

**Given** a user with assigned role (e.g., Finance Admin, Senior Pastor, Super Admin)
**When** I authenticate and receive JWT encoding `churchId`, `userId`, `role`, and `plan`
**Then** protected API endpoints enforce `@Roles()` decorator checks and return 403 with stable error code on denial
**And** role changes take effect on the next API request without re-login
**And** tenant resolution validates subdomain + JWT `churchId` match; mismatch returns 401

### Story 1.4: Self-Serve Church Sign-Up & Tenant Provisioning

As a **lead pastor**,
I want to sign up my church online without sales contact,
So that I can start a 30-day Growth trial immediately (FR-107, UJ-1).

**Acceptance Criteria:**

**Given** I am an unauthenticated visitor on the marketing site
**When** I complete signup with church name, country (Ghana default), currency (GHS), email, reCAPTCHA, and email verification
**Then** a Tenant is provisioned within 60 seconds with subdomain `[slug].yoursystem.com`
**And** a 30-day Growth plan trial starts with full Growth entitlements
**And** on day 31 without payment the tenant auto-transitions to Free Forever plan
**And** Africa data residency is assigned by default for GH/NG/KE country selection (FR-101 partial)

### Story 1.5: Church Branding & Integration Settings

As a **church Super Admin**,
I want to upload my logo, set brand colours, and connect payment/SMS integrations,
So that member-facing surfaces reflect our church identity within five minutes (FR-95, FR-96, UX-DR2, UX-DR3).

**Acceptance Criteria:**

**Given** I am authenticated as Super Admin in Church Settings
**When** I upload a logo, select tenant primary colour, and configure country, currency, date format, and tax regime
**Then** `{components.church-branding-preview}` shows live WCAG 2.1 AA contrast pass/fail on button and receipt surfaces
**And** save is blocked when tenant primary fails AA contrast check with inline fix suggestion
**And** branding propagates to admin, portal shell, and receipt templates within 5 minutes via CSS variable injection
**When** I enter Paystack test keys and click Test Connection
**Then** credentials are validated without creating a live transaction and stored encrypted (never returned in GET responses)

### Story 1.6: Custom Fields & Feature Flag Configuration

As a **church Super Admin**,
I want to add custom Person fields and control module availability,
So that our church-specific data and phased rollouts are configurable without code changes (FR-97, FR-98).

**Acceptance Criteria:**

**Given** I am on Church Settings → Custom Fields
**When** I add a text, number, date, or select custom field
**Then** the field appears in Person profile forms and is usable in segment filters
**And** maximum 25 custom fields enforced on Community plan with upgrade prompt on Growth+
**When** I toggle a feature flag for a post-MVP module (O–U)
**Then** disabled module API returns 404 `feature_disabled` and nav item is hidden
**And** flag changes are audit-logged

### Story 1.7: Two-Factor Authentication for Privileged Roles

As a **Finance Admin or Super Admin**,
I want mandatory two-factor authentication on my account,
So that sensitive church and financial data has stronger access protection (FR-99).

**Acceptance Criteria:**

**Given** a user with Finance Admin, Children's Admin, or Super Admin role
**When** they log in without 2FA enrolled
**Then** login is blocked until TOTP enrollment completes with 8 single-use recovery codes (hashed at enrollment)
**And** church policy can elevate 2FA requirement to all users
**And** SMS OTP and email OTP are available as alternative 2FA methods

### Story 1.8: Audit Logging & PlanGuard Enforcement

As a **church leadership team**,
I want immutable audit trails and subscription limits enforced server-side,
So that sensitive actions are traceable and plan tiers are reliably enforced (FR-94, PlanGuard, NFR-6).

**Acceptance Criteria:**

**Given** sensitive operations occur (RBAC change, financial edit, export, impersonation)
**When** the action completes
**Then** an append-only audit log records actor, timestamp, tenant, action type, and encrypted before/after values
**And** audit logs are queryable by actor, date, and action type with 7-year retention
**When** a Free Forever tenant attempts to configure a payment gateway or exceed member/admin limits
**Then** PlanGuard returns HTTP 402 with `{components.plan-guard-modal}` showing limit name, usage meter, and upgrade CTA (UX-DR6, UX-DR25)
**And** PlanGuard is enforced in the service layer, not UI-only

### Story 1.9: CSV Import with Column Mapping

As an **Administrative Secretary**,
I want to upload a member CSV and map columns to Person fields,
So that I can migrate our paper register into OikoBase quickly (FR-103).

**Acceptance Criteria:**

**Given** I upload a CSV or XLSX file up to 10MB (Community plan limit)
**When** the import wizard displays column mapping with preview of first 10 rows and validation icons
**Then** I can map columns to Person fields and save mapping templates for repeat imports
**And** unsupported formats or oversized files show clear validation errors
**And** import job is queued via BullMQ worker for async processing

### Story 1.10: Duplicate Detection, Merge & Historical Import

As an **Administrative Secretary**,
I want duplicate members detected and merge strategies applied during import,
So that our directory is clean and historical records are preserved (FR-104, FR-105).

**Acceptance Criteria:**

**Given** an import file with potential duplicates by phone, email, or name similarity
**When** the validation report runs
**Then** each row shows duplicate confidence score with merge, skip, or create-new options
**And** merge preserves giving and attendance history on the survivor record
**When** historical giving or attendance rows are included
**Then** matched records create read-only imported donations/attendance with DD/MM/YYYY date parsing (Ghana default)
**And** unlinked rows appear in validation report for manual resolution

### Story 1.11: Onboarding Wizard with 31-Minute Goal

As a **lead pastor**,
I want a guided onboarding wizard with elapsed timer and validation checkpoints,
So that I can launch my church online in one evening under 31 minutes (FR-106, SM-1, UX-DR7, UX-DR8).

**Acceptance Criteria:**

**Given** I have just completed signup
**When** I enter the 8-step onboarding wizard (logo → lifecycle stages → Paystack → SMS → CSV import → first service → invites)
**Then** elapsed timer and step checklist are always visible; timer pauses (not resets) on CSV duplicate validation until merge confirmed
**And** `{components.trial-banner}` shows days remaining on Growth trial with day-31 downgrade summary
**And** post-import validation report shows errors, warnings, success count with downloadable error CSV
**And** wizard telemetry records timestamps for SM-1 measurement from signup to first service + import complete
**And** Paystack can be skipped on Free path with "Configure Paystack" CTA on giving setup step

### Story 1.12: Platform Operator Console & Impersonation

As a **Platform Super Admin**,
I want to view all tenants and impersonate a church admin with full audit trail,
So that I can support onboarding without per-church infrastructure (FR-102, UX-DR10).

**Acceptance Criteria:**

**Given** I am authenticated as Platform Super Admin with MFA
**When** I search tenants by plan/status and select impersonation on a tenant
**Then** `{components.impersonation-banner}` displays full-width on all impersonated pages with one-click exit
**And** impersonation session auto-terminates at 60 minutes maximum
**And** all actions during impersonation are attributed to the operator in audit log
**And** tenant list supports suspend/read-only lifecycle states per monetization policy

## Epic 2: People, Households & Member Directory

Church staff manage canonical member records — profiles, households, lifecycle stages, applications, engagement scoring, and member self-service portal.

### Story 2.1: Person Profile CRUD & Activity Timeline

As an **Administrative Secretary**,
I want to create and manage Person Profiles with a unified activity timeline,
So that our church has one authoritative record per member and visitor (FR-1, UX-DR13).

**Acceptance Criteria:**

**Given** I am authorized (Super Admin, Administrative Secretary, or permitted role)
**When** I create a Person with full name, E.164 phone, email, DOB, address, status, tags, milestones, departments, consent flags, and custom fields
**Then** duplicate E.164 phone within the same Tenant returns validation error with merge suggestion
**And** photo upload accepts JPEG/PNG up to plan storage limit with thumbnail in directory within 5 seconds
**And** `{components.person-profile-header}` displays photo, name, lifecycle stage pill, and quick actions
**And** activity timeline lists attendance, giving, messages, and tasks in reverse chronological order
**And** privacy consent flags block SMS/email sends at query layer when opted out

### Story 2.2: Configurable Lifecycle Stages

As a **church Super Admin**,
I want to define ordered lifecycle stage labels for our congregation,
So that communications and pastoral targeting reflect our church structure (FR-2).

**Acceptance Criteria:**

**Given** I am on Church Settings → Lifecycle Stages
**When** I save an ordered JSON array of stage labels
**Then** empty array is rejected; minimum one stage required
**And** default Ghana preset (Crèche → Full Members) applies when country=GH at signup
**When** I assign a Person to a stage
**Then** the Person appears in segment filters within 1 minute of save

### Story 2.3: Household Linking

As an **Administrative Secretary**,
I want to group related Persons into Households,
So that families share address and communication preferences (FR-3).

**Acceptance Criteria:**

**Given** I create a Household linking spouses, children, guardians, or extended family
**When** I link Persons to the Household
**Then** a Person cannot belong to more than one active Household per Tenant
**And** child under 18 requires recorded parental consent flag before Children's Ministry check-in eligibility
**And** household export includes all linked Person IDs

### Story 2.4: Member Directory & Role-Gated Export

As a **church admin**,
I want a searchable directory with privacy-respecting exports,
So that leadership can find members and produce reports without exposing confidential data (FR-4, UX-DR14, UX-DR18).

**Acceptance Criteria:**

**Given** I open People Directory with my role permissions
**When** I search, filter by lifecycle stage/tags, and view optional member-facing directory (plan-gated)
**Then** skeleton rows display during load matching final table layout (UX-DR18)
**And** member-facing directory hides phone/email when Person privacy settings restrict visibility
**When** Finance Admin exports to Excel or PDF
**Then** pastoral confidential notes are excluded unless explicitly permitted
**And** PDF export of 500 members completes within 30 seconds on standard plan

### Story 2.5: Membership Application Workflow

As a **church admin**,
I want to review and approve membership applications from public and in-app forms,
So that new members enter our system through a structured process (FR-5).

**Acceptance Criteria:**

**Given** a visitor submits a membership application via public URL or in-app form with configurable fields
**When** status transitions (Submitted → Under Review → Interview → Approved/Deferred)
**Then** email/SMS/push notifications fire per church settings within 2 minutes
**And** approved application creates Person if none exists, or links to existing record with admin confirmation on email/phone match
**And** application history and reviewer notes persist on Person Profile

### Story 2.6: Member Self-Service Portal

As a **member**,
I want to manage my profile and privacy preferences through the member portal,
So that I control my data without visiting the church office (FR-6).

**Acceptance Criteria:**

**Given** I authenticate at `[church-slug].yoursystem.com/member`
**When** I update personal details
**Then** updates use the same validation as admin API and sensitive field changes are audit-logged
**When** I request data export
**Then** a queued job delivers CSV/JSON within 24 hours (SM-10)
**When** I request account deletion
**Then** a 30-day grace period begins before anonymization
**And** portal navigation registers routes for giving history, RSVP, groups, prayer, and sermon archive with empty states until respective modules populate data
**And** consent flags for SMS/email are editable and enforced at query layer on next send

### Story 2.7: Engagement Scoring (Opt-In)

As a **Senior Pastor**,
I want optional engagement scoring with tier-based pastoral alerts,
So that we can identify drifting members without mandatory surveillance (FR-7, UX-DR21, SM-C3).

**Acceptance Criteria:**

**Given** engagement scoring is disabled for the Tenant
**When** I view Person profiles or dashboards
**Then** score column and tier badges are hidden; pastoral alerts from score are suppressed
**Given** Super Admin enables engagement scoring in Church Settings
**When** nightly recalculation runs from weighted signals (attendance, giving, groups, events, app logins, tasks, prayer)
**Then** tier distribution widget shows Highly Engaged, Engaged, At Risk, and Inactive tiers with non-colour text labels (UX-DR21)
**And** Member dropping to Inactive generates pastoral alert task within 24 hours of recalculation

### Story 2.8: Referral Tracking & Recognition

As a **church admin**,
I want to track who invited new visitors and members,
So that we can recognize evangelism efforts (FR-8).

**Acceptance Criteria:**

**Given** a referrer is captured at visitor registration or membership application
**When** `referred_by_person_id` is stored on Person Profile
**Then** top referrers report ranks by count for configurable date range
**And** certificate generation produces PDF with church branding for recognition events

### Story 2.9: Alumni & Former Member Management

As a **pastor**,
I want to track alumni and former members separately from active roster,
So that dashboards and communications reflect accurate active counts (FR-9).

**Acceptance Criteria:**

**Given** a Person is set to Alumni or Former Member with exit reason (pastoral-only visibility)
**When** dashboards load default active member counts
**Then** Former Members are excluded from active counts
**And** alumni email requires email opt-in true
**When** a Former Member or Alumni returns and checks in
**Then** a pastoral welcome task is created automatically with re-engagement flag

### Story 2.10: Birthday & Anniversary Automation

As a **church admin**,
I want automated greetings on birthdays and wedding anniversaries,
So that members feel remembered without manual secretary work (FR-10).

**Acceptance Criteria:**

**Given** Person profiles include birthday and anniversary dates with church templates configured
**When** the scheduled job runs at 08:00 church local time on the event date
**Then** SMS/email greetings queue with template variables (first name, church name)
**And** opted-out channels are skipped with entry logged in message send log

## Epic 3: Service Attendance & Visitor Engagement

Ushers and leaders capture Sunday attendance, register visitors, and monitor engagement trends.

### Story 3.1: Service Occurrences & Admin Attendance Capture

As an **usher or admin**,
I want to create worship service instances and record individual check-ins,
So that attendance is captured accurately each Sunday (FR-11).

**Acceptance Criteria:**

**Given** I create a Service Occurrence with date, time, and service type
**When** I record individual admin check-in for a Person against that occurrence
**Then** duplicate check-in for the same Person and same Service Occurrence is rejected
**And** ministry attendance (classes, prayer meetings) uses the same capture methods with ministry tag
**And** attendance record appears on Person activity timeline within 1 minute

### Story 3.2: Headcount Batch Entry

As an **admin**,
I want to enter aggregate headcount when we do not track individuals,
So that attendance totals are still captured for smaller churches (FR-18).

**Acceptance Criteria:**

**Given** a Service Occurrence exists
**When** I enter aggregate headcount without individual Person records
**Then** headcount entry does not create Person attendance rows
**And** dashboard distinguishes headcount vs individual capture in service summary
**When** both methods are used for the same service
**Then** admin receives a warning and both values display separately in summary

### Story 3.3: Member QR Codes & Scan Check-In

As an **usher**,
I want members to check in via scannable QR codes at the door,
So that lines move quickly on Sunday morning (FR-17, FR-11).

**Acceptance Criteria:**

**Given** each Person Profile has a unique Tenant-scoped QR token (not sequentially guessable)
**When** an usher scans the QR at a Service Occurrence on 3G connection
**Then** Person resolves in under 2 seconds and attendance is recorded
**And** revoked or inactive Member QR fails scan with "inactive" message
**When** Super Admin regenerates QR
**Then** prior code invalidates within 1 minute
**And** QR is printable from admin and visible in member portal

### Story 3.4: Visitor Registration & Conversion Tracking

As a **welcome team member**,
I want to register first-time visitors and track conversion to members,
So that no one is lost between Sundays (FR-12, UJ-4 entry).

**Acceptance Criteria:**

**Given** I register a first-time visitor at the door or via mobile
**When** the visitor record is saved
**Then** a Person with status Visitor is created with optional referrer (`referred_by_person_id`)
**And** a follow-up task is assigned to the welcome team within 1 minute
**And** conversion report shows count and rate by month when visitor becomes Member

### Story 3.5: Attendance Dashboard & Drop-Off Alerts

As a **Senior Pastor**,
I want weekly attendance trends and absence alerts,
So that I can respond to engagement drops before members drift away (FR-13).

**Acceptance Criteria:**

**Given** attendance data exists across Service Occurrences
**When** I open the Attendance Dashboard
**Then** skeleton layout displays during load; primary view resolves in under 3 seconds on 4G (NFR-1)
**And** weekly trends, first-timers, and service type breakdown are visible
**When** a Member is absent 3+ consecutive services and Module G is enabled
**Then** the member is flagged for pastoral follow-up
**And** campus breakdown is visible only to roles with branch or HQ scope
**When** I export CSV for a date range
**Then** export respects filter and RBAC scope

### Story 3.6: Offline SMS Check-In

As a **member without smartphone data**,
I want to check in by sending an SMS code,
So that I can still be counted present when the app is unavailable (FR-14).

**Acceptance Criteria:**

**Given** the church has an SMS number configured and member knows their member code
**When** I send `CHECKIN [member code]` to the church SMS number
**Then** invalid member code returns SMS error reply
**And** attendance record appears in admin SMS check-in audit list within 60 seconds of provider delivery
**And** duplicate SMS check-in for the same service is rejected

### Story 3.7: Pastoral Appointment Attendance

As an **assigned pastor**,
I want to schedule and log pastoral appointments as a separate attendance category,
So that counselling and interview engagement is tracked confidentially (FR-15).

**Acceptance Criteria:**

**Given** a pastoral appointment workflow (request → assign pastor → confirm → attend → outcome)
**When** appointment is completed with outcome recorded
**Then** appointment attendance appears on Person timeline and pastoral case history
**And** confidential outcomes are visible only to assigned pastor and Super Admin
**And** appointment states transition with audit logging on sensitive outcome fields

## Epic 4: Digital & Physical Giving

Members give via Paystack/MoMo; finance teams record physical offerings with dual-entry verification; leadership sees unified giving dashboards.

### Story 4.1: Payment Gateway Configuration & Paystack Adapter

As a **Finance Admin**,
I want to connect Paystack and configure gateway settings per plan limits,
So that our church can accept digital tithes and offerings (FR-19, FR-35).

**Acceptance Criteria:**

**Given** I am on Finance → Integrations on a paid plan
**When** I enter Paystack test/live API keys and set default gateway
**Then** test connection validates credentials without creating a live transaction
**And** credentials are encrypted at rest and never returned in GET responses
**When** I am on Free Forever plan
**Then** PlanGuard blocks gateway configuration UI and API with upgrade modal
**And** gateway without currency support for church primary currency shows admin warning and disables selection
**And** Paystack adapter implements port interface; Stripe/PayPal adapter stubs registered for Phase 2
**And** test mode transactions never appear in production financial reports

### Story 4.2: Funds, Pledges & Welfare Designations

As a **Finance Admin**,
I want to configure giving funds including segregated Welfare,
So that donations are categorized correctly for reporting and compliance (FR-21).

**Acceptance Criteria:**

**Given** I create or edit funds (Tithe, Offering, Missions, Welfare, custom)
**When** I save fund configuration
**Then** Welfare fund donations are segregated in reports from general funds
**And** inactive funds are hidden from giving form but retained in history
**When** members pledge to a campaign
**Then** fulfilment tracking shows progress and pledge reminders trigger per schedule via enabled comms channels

### Story 4.3: Digital Donation Flow & Webhook Pipeline

As a **member or public donor**,
I want my digital gift recorded accurately when payment confirms,
So that the church and I both trust the transaction (FR-20, FR-35, SM-2).

**Acceptance Criteria:**

**Given** a donor selects fund, amount, and Paystack/MoMo at checkout
**When** Paystack webhook confirms payment with valid signature
**Then** exactly one Donation is created (idempotent on duplicate gateway transaction ID)
**And** donation is marked Paid within 60 seconds in 99.5% of cases
**And** `pledged_amount` equals face value; `settled_amount` = pledged minus Paystack gateway fees minus 1% platform fee
**And** receipt is queued via push, email, SMS per donor contact preferences with fee itemization
**When** webhook fails or MoMo times out
**Then** donation stays Pending; member sees retry prompt; Finance Admin sees row in reconciliation view

### Story 4.4: Public & Portal Giving Experience

As a **member (Ama)**,
I want to give via MoMo on a keyboard-accessible giving page with transparent fees,
So that I can tithe from my phone before Sunday service (FR-20, UJ-2, UX-DR4, UX-DR5, UX-DR20, UX-DR24, UX-DR26).

**Acceptance Criteria:**

**Given** I open public giving at `[church-slug].yoursystem.com/give` or member portal Give tab
**When** I follow fund-first → amount → payment method flow using `{components.give-amount-keypad}`
**Then** MoMo is default when Paystack is configured; all keys meet `{spacing.touch-min}` touch target
**And** tab order runs fund chips → amount display → keypad → payment method → primary CTA with visible `{focusRing}`
**And** amount display uses `aria-live="polite"` announcing "Amount: GHS [value]" on each change
**And** primary CTA label includes fund and amount: "Pay GHS 50.00 tithe with MoMo"
**When** MoMo is pending
**Then** UI shows "Waiting for MoMo confirmation…" with cancel/retry after timeout and `aria-live` on failure transition
**And** receipt screen itemizes pledged amount, Paystack fee, 1% platform fee, net to church in `{typography.numeric}`

### Story 4.5: Donor Records & Annual Statements

As a **member**,
I want full giving history and downloadable annual statements,
So that I have records for personal stewardship and tax purposes (FR-22).

**Acceptance Criteria:**

**Given** Donations are linked to my Person record
**When** I view giving history in portal or admin donor record
**Then** transaction log shows gateway ID, fund category, pledged and settled amounts
**When** I download annual PDF statement for calendar year
**Then** statement includes tax ID when configured for US/Ghana receipt templates
**And** posted donations cannot be deleted; corrections require reversing entry only with audit log

### Story 4.6: Payment Reconciliation Views

As a **Finance Admin (Esi)**,
I want to review pending, failed, and successful payments with webhook audit,
So that I can follow up on MoMo timeouts and gateway issues (FR-24, UJ-2 failure path).

**Acceptance Criteria:**

**Given** I open Finance → Reconciliation
**When** I filter by date range, fund, or gateway status
**Then** pending, failed, and successful views display gateway failure reason when provided
**And** webhook log retains encrypted payload and signature validation result for 7 years
**And** failed MoMo payments from UJ-2 appear with actionable retry guidance for follow-up

### Story 4.7: Physical Offering Dual-Entry Workflow

As a **Finance Admin**,
I want two independent count entries verified before deposit confirmation,
So that Sunday cash offerings have treasury controls we already trust (FR-27, UJ-3, UX-DR11).

**Acceptance Criteria:**

**Given** a Service Occurrence selected for Physical Offering
**When** Finance Admin A saves Entry A with denomination breakdown
**And** Finance Admin B saves Entry B independently without seeing A's numbers
**Then** matching entries show `{components.reconciliation-match}` green border state with icon + text + `aria-live` announcement
**And** mismatch shows `{components.reconciliation-discrepancy}` highlighting differing denomination lines; deposit confirm blocked
**When** only one Finance Admin is available
**Then** final confirmation blocked until second entry or Super Admin override with written reason audit-logged
**And** deposit date and bank reference are required before lock; unified dashboard merges digital and physical totals

### Story 4.8: Financial Dashboard & Expense Tracking

As a **Senior Pastor or Finance Admin**,
I want real-time giving totals and expense tracking,
So that leadership sees unified financial picture for board meetings (FR-23).

**Acceptance Criteria:**

**Given** digital donations and physical offerings are recorded
**When** I open the Giving Dashboard
**Then** totals refresh within 5 minutes of webhook confirmation
**And** skeleton loaders display during fetch (UX-DR18)
**When** I enter expenses by configurable category
**Then** monthly income vs expenditure report is exportable PDF for leadership meeting
**And** Senior Pastor view shows charts without export buttons unless finance export is granted

### Story 4.9: Financial Role Separation & Dual Approval

As a **church treasurer**,
I want separation between collectors and editors plus dual approval on large amounts,
So that financial integrity controls are enforced server-side (FR-33, FR-34).

**Acceptance Criteria:**

**Given** a user with offering collector role only
**When** they attempt to edit a posted Donation
**Then** API returns 403 with audit log entry; separation enforced server-side not UI-only
**Given** a donation, expense, or correction exceeds configurable threshold
**When** first approver submits
**Then** record stays Pending until second Finance Admin or Senior Pastor approves
**And** approval chain is audit-logged with threshold configurable per Tenant currency

### Story 4.10: Multi-Currency Display

As a **Finance Admin**,
I want cross-currency transactions displayed in primary and original currency,
So that international donors and reports remain accurate (FR-25).

**Acceptance Criteria:**

**Given** church primary currency is set (e.g., GHS)
**When** a gateway processes payment in different currency
**Then** member sees primary currency on giving form; report includes both amounts
**When** admin applies manual rate override
**Then** override is audit-logged with effective date

### Story 4.11: Budget Planning & Approval Workflow

As a **Finance Admin**,
I want annual budgets with approval workflow and variance alerts,
So that spending stays aligned with church plans (FR-29).

**Acceptance Criteria:**

**Given** I propose annual budget by fund/category with monthly allocation
**When** workflow progresses Finance Admin → Senior Pastor → Board → lock
**Then** locked budget rejects edits without Super Admin unlock workflow
**And** default variance alert at 10% over budget line triggers notification
**And** multi-year budget history is retained for comparison

### Story 4.12: Bank Reconciliation

As a **Finance Admin**,
I want to import bank statements and match transactions,
So that our books align with the bank account (FR-30).

**Acceptance Criteria:**

**Given** bank accounts registered with encrypted account details
**When** I import statement CSV/Excel
**Then** auto-match links donations/expenses; unmatched items appear in exception queue with assignee
**When** I sign off reconciliation for a period
**Then** reconciliation report PDF generates and period locks against new edits without reversal workflow

### Story 4.13: Petty Cash Management

As a **Finance Admin**,
I want to track petty cash disbursements and replenishment,
So that small church expenses are controlled (FR-31).

**Acceptance Criteria:**

**Given** a petty cash fund with opening balance
**When** disbursements are recorded
**Then** fund balance calculates in real time
**And** disbursements above configurable limit require approver role distinct from recorder
**When** balance falls below threshold
**Then** replenishment request notifies Finance Admin

### Story 4.14: Capital Campaign Management

As a **church leader**,
I want public campaign pages with goals and matching gifts,
So that we can raise funds for building projects transparently (FR-26).

**Acceptance Criteria:**

**Given** I create a campaign with goal, dates, fund, and optional matching gift cap
**When** public page is published at shareable URL
**Then** unauthenticated donors can give without login reusing Module C payment flow
**And** thermometer progress enforces matching gift cap in calculation
**When** campaign completes
**Then** thank-you PDF generates per donor

### Story 4.15: Financial Audit Export Package

As a **Finance Admin or Senior Pastor**,
I want on-demand audit packages for external review,
So that leadership and auditors receive trustworthy financial records (FR-32).

**Acceptance Criteria:**

**Given** I request audit export with 10,000 transactions or fewer
**When** export job completes within 5 minutes
**Then** package includes trial balance, income statement, fund breakdown, transaction ledger, reconciliation summaries, webhook logs in Excel + signed PDF
**And** stored export is immutable with timestamp and generator recorded; access restricted to Finance Admin and Senior Pastor by default

### Story 4.16: USSD & Mobile Money Routing

As a **member paying via USSD**,
I want my payment routed to the correct church subaccount,
So that MoMo gifts without the app still reach our records (FR-28).

**Acceptance Criteria:**

**Given** USSD short code routes payment via registered phone number match
**When** phone matches a Person record
**Then** Donation is created and linked to matched Person
**When** phone is unregistered
**Then** payment is held in suspense queue for admin allocation
**And** Ghana MoMo network charges are documented in receipt footnote without incorrect church settlement deduction

## Epic 5: Events, Registrations & Sermon Archive

Staff create events, manage RSVP/waitlists, run paid registrations, and publish sermon archives.

### Story 5.1: Event Creation & Public Calendar

As an **event admin**,
I want to create events with public and internal visibility,
So that members and visitors know what is happening at our church (FR-36).

**Acceptance Criteria:**

**Given** I create an event with title, description, venue, start/end, and service type
**When** I mark it public
**Then** it appears at `[church-slug].yoursystem.com/events` without authentication
**And** internal-only events are hidden from public calendar
**And** all times display in church local timezone

### Story 5.2: RSVP & Capacity Management

As a **member**,
I want to RSVP to events with waitlist support when full,
So that organizers know who is coming and capacity is respected (FR-37).

**Acceptance Criteria:**

**Given** an event with capacity limit configured
**When** I RSVP and capacity is available
**Then** my RSVP is confirmed and count appears on event admin dashboard
**When** capacity is reached
**Then** I am added to waitlist with position number
**And** cancellation promotes first waitlist member within 2 minutes with notification

### Story 5.3: Custom Registration Form Builder

As an **event admin**,
I want custom registration fields on event forms,
So that we collect the information we need per event type (FR-38).

**Acceptance Criteria:**

**Given** I configure registration fields (text, select, checkbox) on an event
**When** a registrant submits the form
**Then** required field validation blocks incomplete submission
**And** field responses are exportable CSV per event
**And** paid events require payment before confirmation when fee > 0 (coordinates with Story 5.4)

### Story 5.4: Paid Event Registration

As a **member**,
I want to pay registration fees through our configured gateways,
So that paid conferences and retreats are confirmed only after payment (FR-39).

**Acceptance Criteria:**

**Given** an event with registration fee > 0 and gateway enabled
**When** I complete registration checkout
**Then** registration is confirmed only after successful payment webhook from Module C flow
**When** a refund is processed
**Then** reversing Donation is linked to registration with receipt including event name and registration ID

### Story 5.5: Event Attendance Reconciliation

As an **event admin**,
I want to compare who registered versus who attended,
So that we can follow up no-shows and allow walk-ins (FR-40).

**Acceptance Criteria:**

**Given** registrants and check-in records for an event
**When** I run post-event reconciliation
**Then** no-show report lists RSVP yes without attendance record
**And** walk-in attendance is allowed without prior RSVP
**And** reconciliation export is available post-event

### Story 5.6: Event Announcements to Registrants

As a **Comms Admin**,
I want to send announcements to event registrants or segments,
So that last-minute changes reach the right people (FR-41).

**Acceptance Criteria:**

**Given** an event with registrants
**When** I send push, SMS, or email announcement
**Then** opt-out flags are respected at query layer
**And** scheduled send executes within 2 minutes of scheduled time
**And** delivery status is visible in comms dashboard per recipient

### Story 5.7: Sermon Archive

As a **member**,
I want to stream and search past sermons linked to services,
So that I can revisit teaching on my phone (FR-42).

**Acceptance Criteria:**

**Given** admin uploads audio/video sermon linked to a Service Occurrence
**When** storage quota would be exceeded per plan
**Then** upload is blocked with upgrade prompt
**And** streaming playback works on low-end Android over 3G with adaptive quality
**When** I search by title, date, or speaker
**Then** matching sermons appear in member app and portal archive

## Epic 6: Small Groups & Cell Ministry

Cell leaders manage rosters, zonal hierarchy, group attendance, and leader messaging within permission scope.

### Story 6.1: Group Creation & Roster Management

As a **church admin**,
I want to create groups with leaders and member rosters,
So that cell groups and ministry teams are organized in one system (FR-43).

**Acceptance Criteria:**

**Given** I create a group with name, category, schedule, leader, and public/private flag
**When** I assign roster roles (leader, assistant, member)
**Then** a Person can belong to multiple groups
**And** private groups are invisible to non-members in member app
**When** I assign a leader
**Then** leader receives invite notification

### Story 6.2: Zonal Hierarchy (Cell → Zone → District)

As a **zone leader**,
I want cell groups organized into zones and districts,
So that large churches and denominations can report at each level (FR-44, UJ-4).

**Acceptance Criteria:**

**Given** cell groups are assigned to Zones and Districts
**When** a zone leader views metrics
**Then** aggregated data is limited to child cells only under their permission scope
**And** district report rolls up zones under permission scope
**When** a member transfers between cells
**Then** prior group and effective date are recorded in transfer history

### Story 6.3: Group Meeting Attendance

As a **Cell Leader**,
I want to record group meeting attendance from web or mobile,
So that group engagement feeds pastoral visibility (FR-45).

**Acceptance Criteria:**

**Given** I am assigned leader of a group
**When** I record meeting attendance for members
**Then** attendance appears on each Person's activity timeline
**And** feeds engagement score when FR-7 is enabled for the Tenant
**When** a member misses 3 consecutive meetings (optional config)
**Then** optional leader alert is generated
**And** historical attendance is exportable per group

### Story 6.4: Group Messaging with Permission Limits

As a **Cell Leader**,
I want to message my group via SMS, email, or push within plan quotas,
So that I can coordinate without accessing members outside my groups (FR-46).

**Acceptance Criteria:**

**Given** I am a Cell Leader with messaging permission
**When** I send a broadcast to my group
**Then** I cannot message members outside groups I lead
**And** message is logged with sender, channel, and delivery status
**And** opted-out members are excluded from recipient list at query layer

### Story 6.5: Cell Leader Web Tools

As a **Cell Leader (Yaw)**,
I want group health summary and follow-up tools on admin web,
So that I can shepherd my zone without a laptop at every meeting (FR-47, UJ-4).

**Acceptance Criteria:**

**Given** I am authenticated as Cell Leader on admin web
**When** I open leader tools for my assigned groups
**Then** I can record group attendance, view group health (active vs inactive roster counts), and create follow-up tasks linked to members
**And** prayer request broadcast is available to my group members who opted in
**And** tools respect RBAC — no access to finance or unrelated groups

### Story 6.6: Leader Performance Metrics

As a **zone leader**,
I want visibility into cell leader reporting compliance,
So that accountability is clear without exposing metrics to regular members (FR-48).

**Acceptance Criteria:**

**Given** meeting attendance entries exist for child cells
**When** metrics refresh within 24 hours of attendance entry
**Then** zone leader sees cell leader attendance rates and reporting compliance
**And** non-compliant leader is flagged when missing 2+ consecutive weekly reports (configurable)
**And** metrics are not visible to regular members

### Story 6.7: Department Groups

As a **Department Head**,
I want ministry teams modeled as department-tagged groups,
So that choir, ushers, and youth teams operate with scoped visibility (FR-49).

**Acceptance Criteria:**

**Given** groups are tagged with department (choir, ushers, youth, etc.)
**When** a Department Head logs in
**Then** they see only assigned departments in directory filters and group lists
**And** department filter is available in People segmentation
**And** messaging and attendance rules match cell group behavior for department groups

## Epic 7: Church Communications Hub

Comms admins send segmented email/SMS/push campaigns, publish bulletins, run polls, and handle safeguarding feedback escalation.

### Story 7.1: Platform Email Sending (Resend)

As a **Comms Admin**,
I want to send church email through the platform without DNS setup on day one,
So that we can communicate immediately after signup (FR-50).

**Acceptance Criteria:**

**Given** a newly provisioned Tenant
**When** Comms Admin sends first email
**Then** send is available within 5 minutes via platform Resend subdomain `[church-slug]@mail.yoursystem.com`
**When** Growth+ church configures custom domain with DKIM/SPF
**Then** custom domain activation is blocked until verification passes
**And** failed sends retry per queue policy with max 3 attempts via BullMQ worker

### Story 7.2: Pluggable SMS Provider (Africa's Talking)

As a **Comms Admin**,
I want SMS with E.164 normalization and opt-in enforcement,
So that Ghana members receive time-sensitive messages compliantly (FR-51, SM-6).

**Acceptance Criteria:**

**Given** Africa's Talking is configured as default SMS provider
**When** SMS is queued to a Member who opted out
**Then** send is blocked with log entry `consent_blocked`
**And** Ghana local phone format is normalized to E.164 before send
**When** Growth plan SMS quota would be exceeded
**Then** PlanGuard blocks send with usage meter in modal
**And** Mega+ churches can configure custom Sender ID with church credentials

### Story 7.3: Campaign & Segment Messaging

As a **Comms Admin**,
I want bulk email/SMS to lifecycle and tag segments,
So that the right message reaches the right people (FR-52).

**Acceptance Criteria:**

**Given** I build a segment from lifecycle stage, tags, or group membership
**When** I preview recipients before send
**Then** count excludes opt-outs at query layer
**When** I send a batch of up to 10,000 SMS
**Then** job completes within 30 minutes with provider response logged per recipient
**And** template variables (first name, church name) resolve per recipient

### Story 7.4: Push Notifications

As a **member**,
I want push notifications for giving, events, and pastoral tasks,
So that I stay informed on my phone (FR-53).

**Acceptance Criteria:**

**Given** member device registers FCM/Expo push token
**When** event reminder, follow-up task, giving confirmation, birthday, or urgent announcement fires
**Then** push delivers respecting member category disable settings in app
**And** urgent announcements bypass category disable with audit reason logged
**When** delivery fails due to invalid token
**Then** stale token is removed after failed delivery attempt

### Story 7.5: Prayer Request Queue

As a **member**,
I want to submit prayer requests through app or portal,
So that pastoral team can respond promptly (FR-54).

**Acceptance Criteria:**

**Given** I submit a prayer request via app or portal
**When** submission completes
**Then** task appears in pastoral team queue within 1 minute
**And** I can mark request private to pastoral team only
**When** request is closed and linked to my Person record
**Then** closed request is archived on Person timeline

### Story 7.6: Digital Weekly Bulletin

As a **Comms Admin**,
I want a drag-and-drop bulletin published on schedule,
So that members read weekly announcements in app, PDF, or web (FR-55).

**Acceptance Criteria:**

**Given** I build a bulletin in the editor
**When** I schedule Sunday publish at configured local time
**Then** bulletin publishes within ±2 minutes of scheduled time
**And** PDF download is available to members without admin role
**And** archive lists bulletins chronologically with search

### Story 7.7: Polls & Surveys

As a **Comms Admin**,
I want surveys with anonymous option and analytics,
So that we gather feedback after events and services (FR-56).

**Acceptance Criteria:**

**Given** I create a survey with multiple choice, rating, open text, or yes/no questions
**When** anonymous option is enabled
**Then** responses do not store Person ID linkage
**And** response rate calculates as submissions divided by invitations sent
**When** survey is attached to an event
**Then** auto-send post-event fires when configured

### Story 7.8: Anonymous Feedback & Safeguarding Escalation

As a **member**,
I want to submit anonymous feedback with safeguarding auto-escalation,
So that sensitive concerns reach leadership quickly (FR-57, UX-DR24).

**Acceptance Criteria:**

**Given** I submit anonymous feedback with category selection
**When** safeguarding category is selected (or auto-detected)
**Then** Children's Admin and Senior Pastor are notified within 5 minutes regardless of selected tag
**And** inbox is accessible only to Senior Pastor and Super Admin
**When** reviewer sends tokenized anonymous reply
**Then** reply delivers to member registered email without revealing identity to reviewer
**And** microcopy follows EXPERIENCE.md: "Safeguarding feedback received — pastoral team notified."

### Story 7.9: WhatsApp Business Integration (Phase 2)

As a **Comms Admin**,
I want WhatsApp Business templates and broadcasts when enabled,
So that we reach members on their preferred channel (FR-58).

**Acceptance Criteria:**

**Given** Phase 2 feature flag `module_whatsapp` is enabled for Tenant
**When** I configure WhatsApp Business API credentials
**Then** template messages track provider pre-approval status
**And** marketing broadcast requires opt-in before send
**When** flag is disabled
**Then** WhatsApp UI and API return 404 `feature_disabled`

### Story 7.10: Telegram Bot Integration (Phase 2)

As a **Comms Admin**,
I want Telegram channel linking and command responses,
So that members can interact via Telegram adapter (FR-59).

**Acceptance Criteria:**

**Given** Phase 2 feature flag for Telegram is enabled
**When** I link Telegram channel with encrypted credentials
**Then** automated posts and prayer/RSVP commands work via adapter pattern
**And** command responses respect same RBAC as app actions
**When** flag is off at MVP launch
**Then** Telegram integration is unavailable by default

## Epic 8: Pastoral Care & Welfare

Pastors manage visitor assimilation pipelines, follow-up tasks, welfare cases, bereavement workflows, and welfare fund segregation.

### Story 8.1: Visitor Assimilation Pipeline

As a **pastoral admin**,
I want new visitors to enter an automated follow-up pipeline,
So that welcome sequences start immediately after first visit (FR-60, UJ-4).

**Acceptance Criteria:**

**Given** a new visitor record is created from attendance or event registration
**When** pipeline starts within 1 minute
**Then** optional automated Day 0/2/7/14 sequences queue via enabled comms channels
**And** sequence steps skip channels where Person opted out
**And** admin can pause or customize sequence per Tenant

### Story 8.2: Pastoral Care Assignments & Follow-Up Tasks

As a **pastor**,
I want assigned member cohorts and trackable follow-up tasks,
So that pastoral work is visible and accountable (FR-61, UJ-4).

**Acceptance Criteria:**

**Given** a pastor or elder is assigned a member cohort
**When** they view pastoral dashboard
**Then** assignment shows member count and open tasks for inactive, bereaved, or welfare cases
**And** overdue tasks after due date highlight in red
**When** task is reassigned
**Then** reassignment is audit-logged with prior and new assignee

### Story 8.3: Attendance-Based Pastoral Alerts

As a **pastor**,
I want members absent 3+ consecutive services flagged automatically,
So that we reach out before they drift away (FR-62).

**Acceptance Criteria:**

**Given** attendance records exist and threshold default is 3 consecutive absences
**When** a Member exceeds configurable threshold
**Then** follow-up task is generated once per absence streak until attendance is recorded
**And** alert is suppressed for Former Member and Deceased statuses
**And** threshold is configurable per Tenant in Church Settings

### Story 8.4: Welfare Case Management

As a **pastoral or finance admin**,
I want to track welfare support cases with optional fund disbursements,
So that benevolence is documented and auditable (FR-63).

**Acceptance Criteria:**

**Given** I create a welfare case (food, hospital visit, bereavement, etc.)
**When** I log support activities and optional disbursement
**Then** disbursement creates linked expense in welfare fund only
**And** case notes visibility respects pastoral/finance role configuration
**And** dashboard filters open vs closed cases

### Story 8.5: Marriage Counselling Tracking

As an **assigned pastor**,
I want confidential pre-marital and counselling session tracking,
So that programme completion is documented securely (FR-64).

**Acceptance Criteria:**

**Given** a marriage counselling programme with scheduled sessions
**When** session notes are recorded
**Then** notes are visible only to assigned pastor and Super Admin
**When** all sessions are logged complete
**Then** completion certificate PDF generates with church branding
**And** counselling cases are excluded from public directory

### Story 8.6: Bereavement Support Workflow

As a **pastoral team member**,
I want structured bereavement cases with automated touchpoints,
So that grieving families receive consistent care (FR-65).

**Acceptance Criteria:**

**Given** a bereavement case is created
**When** Day 0/1/3/7/30 automated tasks and messages trigger via enabled channels
**Then** Day 0 message sends within 4 hours of case creation
**And** open tasks appear on assignee mobile push when app installed
**When** case is closed
**Then** outcome summary minimum 20 characters is required before closure is allowed

### Story 8.7: Welfare Fund Separation in Reports

As a **Finance Admin**,
I want welfare donations and disbursements segregated in all finance reports,
So that benevolence funds are never commingled with general giving (FR-66, UJ-3).

**Acceptance Criteria:**

**Given** Welfare fund exists alongside general funds
**When** general fund expense is attempted against welfare fund
**Then** posting is blocked without transfer workflow
**And** consolidated dashboard shows welfare balance as distinct line
**When** audit export runs
**Then** welfare ledger worksheet is included separately from general fund reports

## Epic 9: Volunteer Scheduling & Safeguarding Checks

Ministry coordinators schedule volunteer rotas, track hours, and enforce background check gating for children's ministry.

### Story 9.1: Volunteer Profile & Skills

As a **ministry coordinator**,
I want volunteer profiles with skills and service history,
So that I can match people to the right ministry roles (FR-72).

**Acceptance Criteria:**

**Given** I create or link a Volunteer Profile to a Person record (or standalone volunteer)
**When** I assign skill tags and role tags
**Then** skill tags filter rota assignment suggestions
**And** service history is exportable CSV for appreciation reporting
**And** volunteer record appears on Person timeline when linked to member

### Story 9.2: Rota Scheduling & Reminders

As a **ministry coordinator**,
I want weekly shift assignments with automated reminders,
So that volunteers know when they serve (FR-73).

**Acceptance Criteria:**

**Given** I assign volunteers to weekly shift slots
**When** the same volunteer is assigned to overlapping slots
**Then** double-booking is blocked with validation error
**When** reminder offset default 48 hours before shift arrives
**Then** WhatsApp/SMS/push reminder sends per enabled channels and volunteer opt-in
**When** volunteer declines
**Then** backup list notification fires per configured roster rules

### Story 9.3: Volunteer Shift Check-In & Hours Tracking

As a **volunteer**,
I want to check in to my assigned shift with hours tracked,
So that service is recognized in appreciation reports (FR-74).

**Acceptance Criteria:**

**Given** I am assigned to a shift
**When** I check in within shift window
**Then** hours accumulate per volunteer per month
**When** I check in outside shift window
**Then** check-in is flagged for admin review
**And** appreciation report ranks top volunteers by hours for configurable period

### Story 9.4: Background Check Initiation

As a **Children's Admin**,
I want to initiate background checks via provider adapter,
So that only vetted volunteers serve with children (FR-75).

**Acceptance Criteria:**

**Given** I initiate a background check for a volunteer via provider adapter
**When** initiation completes
**Then** volunteer receives secure link email within 5 minutes
**When** provider webhook returns result
**Then** only pass/fail/pending status and expiry date are stored — raw report is never stored on platform
**And** initiation event is audit-logged

### Story 9.5: Background Check Expiry & Children's Ministry Blocking

As a **Children's Admin**,
I want expired or failed checks to block children's ministry assignments,
So that safeguarding policy is enforced automatically (FR-76).

**Acceptance Criteria:**

**Given** a volunteer's background check is pending, failed, or expired
**When** scheduling attempts assign them to children's ministry
**Then** assignment returns validation error and is blocked
**When** expiry is 30 days away (default 2-year renewal cycle)
**Then** expiry alert notifies Children's Admin and volunteer
**When** Super Admin override is used for emergency
**Then** override requires audit reason and is limited to emergency policy

### Story 9.6: Volunteer Rota Event Integration

As an **event admin**,
I want volunteer rotas linked to events and Service Occurrences,
So that usher, tech, and welcome teams are staffed per service (FR-77).

**Acceptance Criteria:**

**Given** an Event or Service Occurrence with volunteer rota
**When** I view event admin detail page
**Then** unfilled slots are highlighted
**When** volunteer checks in at event
**Then** hours update automatically on volunteer profile
**And** integration is visible on event admin detail with link to rota management

## Epic 10: Children's Ministry Safe Check-In

Teachers run guardian-matched check-in/out with ratio enforcement, medical alerts, consent, and incident reporting.

### Story 10.1: Guardian Check-In & Check-Out

As a **children's ministry teacher**,
I want guardian QR or PIN matching for check-in and check-out,
So that only authorized adults collect children (FR-78).

**Acceptance Criteria:**

**Given** a child is registered for Safe Check-in with authorized pickup list
**When** guardian presents matching QR or PIN at check-in
**Then** check-in is recorded and linked guardians receive push within 30 seconds
**When** check-out PIN does not match authorized pickup list
**Then** check-out is blocked until supervisor override with audit reason
**And** teacher dashboard shows roster with allergy flags color-coded

### Story 10.2: Age-Based Room Assignment

As a **Children's Admin**,
I want automatic room assignment by age and capacity rules,
So that children are in appropriate classes each Sunday (FR-79).

**Acceptance Criteria:**

**Given** room rules configured by age range with capacity limits
**When** child checks in
**Then** age is calculated from date of birth at check-in time
**And** assignment is visible to parent in app before arrival when configured
**When** room capacity is exceeded
**Then** overflow alerts admin with suggested alternate room

### Story 10.3: Teacher-Child Ratio Enforcement

As a **teacher**,
I want ratio limits enforced before check-in proceeds,
So that we never operate understaffed rooms (FR-80, UX-DR9, UX-DR27).

**Acceptance Criteria:**

**Given** default ratio 1:6 for under-12 (configurable per Tenant)
**When** checked-in children exceed ratio threshold for assigned teachers
**Then** check-in is blocked with `role="alert"` message: adult:child ratio exceeded
**And** `{components.safeguarding-banner}` displays ratio violation on teacher dashboard header
**When** camp mode is enabled
**Then** stricter configurable ratio applies

### Story 10.4: Digital Parental Consent

As a **parent**,
I want to sign digital consent forms for activities and medical treatment,
So that off-site events comply with safeguarding policy (FR-81).

**Acceptance Criteria:**

**Given** consent forms for activities, medical treatment, and photography
**When** parent completes consent digitally
**Then** immutable storage records timestamp and parent identity with downloadable PDF for Children's Admin
**When** off-site event registration is attempted without valid consent
**Then** registration is blocked
**And** consent expiring within 30 days of activity date is flagged to admin and parent

### Story 10.5: Child Medical Records & Allergy Alerts

As a **teacher**,
I want allergy and medical flags visible at check-in,
So that we protect children with medical needs (FR-82, UX-DR9).

**Acceptance Criteria:**

**Given** child medical record includes allergies, medications, conditions, and emergency contacts
**When** severe allergy is on file
**Then** `{components.safeguarding-banner}` displays full-width red banner on teacher roster — persistent until acknowledged, cannot dismiss without acknowledgment
**When** snack or food distribution is logged
**Then** class roster allergy scan triggers alert before distribution
**And** medical data is accessible only to Children's Admin and assigned teachers

### Story 10.6: Incident Reporting

As a **Children's Admin**,
I want structured incident reports with restricted access,
So that safeguarding incidents are documented properly (FR-83).

**Acceptance Criteria:**

**Given** I complete structured incident form
**When** I submit
**Then** parent notification status is required field before submit succeeds
**And** incident records cannot be deleted; amendments are audit-logged
**And** access is limited to Children's Admin and Senior Pastor
**And** incident data is excluded from general member data export

### Story 10.7: Youth Transition Bridge

As a **Children's Admin**,
I want automatic youth transition when children reach age threshold,
So that ministry handoff is smooth and history is preserved (FR-84).

**Acceptance Criteria:**

**Given** default age threshold 13 (configurable)
**When** child reaches threshold birthday
**Then** transition workflow tasks are created automatically (parent notification, youth leader intro)
**And** guardian permissions on youth profile continue until age of majority default 18
**And** children's check-in history is archived read-only post-transfer

### Story 10.8: Camp & Retreat Safeguarding

As a **camp lead volunteer**,
I want elevated safeguarding requirements for camp events,
So that retreats meet higher safety standards (FR-85).

**Acceptance Criteria:**

**Given** an event tagged as camp/retreat
**When** participant registration is processed
**Then** confirmation is blocked without medical form and verified emergency contact
**And** camp mode applies stricter ratio rules from Story 10.3
**When** event close is attempted
**Then** close is blocked until post-retreat debrief form is submitted by lead volunteer
**And** camp events are tagged distinctly in event list

## Epic 11: Insights, Dashboards & Custom Reports

Leadership views module dashboards, builds custom reports, and accesses YoY, retention, tithe compliance, and engagement analytics.

### Story 11.1: Standard Module Dashboards

As a **Senior Pastor or module admin**,
I want role-gated dashboards for attendance, giving, comms, groups, and welfare,
So that leadership sees the right metrics without unauthorized exports (FR-86).

**Acceptance Criteria:**

**Given** I open a module dashboard with my role permissions
**When** data loads
**Then** skeleton layout displays during fetch; default date range is last 30 days and is changeable
**And** Senior Pastor default view excludes finance export unless explicitly granted
**When** I export CSV or PDF
**Then** export is tenant-scoped with no cross-tenant data in file
**And** all exports respect RBAC field filtering

### Story 11.2: Custom Report Builder

As a **report admin**,
I want drag-and-drop reports from multiple data sources with scheduling,
So that recurring leadership reports arrive automatically (FR-87, NFR-3).

**Acceptance Criteria:**

**Given** I build a report from People, Attendance, Giving, Groups, Events, or Pastoral sources
**When** I apply filters, columns, aggregations, and charts
**Then** invalid filter combinations show validation message instead of empty export
**When** I schedule report delivery
**Then** PDF emails at configured cron within 15 minutes of schedule via async job with progress indicator
**And** shared reports are visible only to roles granted by creator

### Story 11.3: Year-on-Year Growth Analytics

As a **Senior Pastor**,
I want membership, attendance, and giving compared across calendar years,
So that board meetings show stewardship trends (FR-88, UJ-5).

**Acceptance Criteria:**

**Given** at least two calendar years of data exist
**When** I open YoY analytics
**Then** charts show membership, attendance, and giving with raw numbers and percentage change
**When** fewer than two years of data exist
**Then** empty state explains minimum data requirement
**And** branch YoY is available on denomination dashboard when Module H is enabled

### Story 11.4: Retention & Churn Analysis

As a **pastoral leader**,
I want members not attended 30/60/90 days with retention trend lines,
So that we intervene before people leave (FR-89).

**Acceptance Criteria:**

**Given** attendance and status history exist
**When** I configure cohort by join date or status change
**Then** retention trend lines and inactive lists generate for 30/60/90 day windows
**And** list export includes contact info only for roles with PII permission
**And** churn count matches inactive status transitions when so configured

### Story 11.5: Tithe Compliance Report (Opt-In)

As a **Finance Admin**,
I want optional tithe compliance reporting with member income consent,
So that stewardship conversations are ethical and consented (FR-90).

**Acceptance Criteria:**

**Given** Tenant tithe compliance opt-in is disabled
**When** admin navigates to tithe compliance report
**Then** feature is unavailable with explanation of opt-in requirement
**Given** Tenant and members have consented to income estimate collection
**When** report runs
**Then** compliance compares giving ≥10% estimated income vs irregular givers
**And** members without income consent are excluded from calculation
**And** estimated income is encrypted visible only to Finance Admin

### Story 11.6: Giving Capacity Scoring (Anonymized)

As a **Senior Pastor**,
I want anonymized giving capacity tiers for stewardship planning,
So that we plan without exposing individual giving in default views (FR-91).

**Acceptance Criteria:**

**Given** I view giving capacity report as Senior Pastor
**When** default anonymized view loads
**Then** High/Medium/Low tiers show aggregate counts only with no individual identification
**When** Finance Admin grants drill-down permission
**Then** individual view requires explicit permission flag with audit log
**And** methodology is documented in admin help panel

### Story 11.7: Referral & Engagement Distribution Reports

As a **church admin**,
I want referral source and engagement tier distribution over time,
So that evangelism and engagement initiatives are measurable (FR-92).

**Acceptance Criteria:**

**Given** referral data from FR-8 and engagement tiers from FR-7 when enabled
**When** I open referral and engagement distribution reports
**Then** charts show trends over configurable date range
**And** engagement distribution requires FR-7 enabled; hidden when scoring disabled
**And** charts export as PNG and underlying data as CSV

## Epic 12: Denomination Scale & Member Mobile

Denomination HQ provisions branches with data isolation; members use the Android app for giving, check-in, RSVP, and offline sync.

**Sprint sequencing (D-3):** Stories 12.1–12.4 (mobile) run in Phase 3 after Epics 1–5; Stories 12.5–12.10 (denomination HQ) run in Phase 5 after Epic 11. Do not parallelize mobile and HQ workstreams in the same sprint.

### Story 12.1: Member Mobile App Shell & Authentication

As a **member (Ama)**,
I want the Android member app with tenant branding and secure login,
So that I can access church features on my phone (Phase 3, UX-DR17, UX-DR2).

**Acceptance Criteria:**

**Given** Expo SDK 56 app in `apps/mobile` with bottom tabs Home, Give, Events, Profile
**When** I log in with church subdomain and credentials
**Then** tenant primary colour and logo apply via design token mapping from Church Settings
**And** biometric re-auth is recommended before giving history or payment with PIN/password fallback
**And** app performs acceptably on 2GB RAM Android devices with limited animation per NFR

### Story 12.2: Mobile Offline Sync Queue

As a **member in low connectivity**,
I want check-in, prayer, RSVP, and giving intent queued locally,
So that actions are not lost when network drops (FR-16, UX-DR12).

**Acceptance Criteria:**

**Given** I am offline with SQLite + SQLCipher local queue
**When** I check in, submit prayer, RSVP, or initiate giving intent
**Then** action is stored with device timestamp in local queue and `{components.offline-indicator}` displays once per session
**When** network restores
**Then** sync completes within 10 seconds for single check-in without duplicate server records
**And** failed sync items remain in queue with retry toast; successful sync shows "Synced."

### Story 12.3: Mobile Give, Check-In & RSVP Flows

As a **member**,
I want to give, check in, and RSVP from the mobile app,
So that I can participate without admin web or paper (UJ-2, FR-11 mobile path, FR-37).

**Acceptance Criteria:**

**Given** authenticated member on Give tab
**When** I complete fund-first giving flow with MoMo via Paystack
**Then** flow reuses `{components.give-amount-keypad}` patterns with TalkBack/VoiceOver labels on keypress
**When** I one-tap check in to current Service Occurrence
**Then** duplicate check-in same service is rejected
**When** I RSVP to an event from Events tab
**Then** RSVP syncs to server when online or queues offline per Story 12.2

### Story 12.4: Cell Leader Mobile Tools

As a **Cell Leader (Yaw)**,
I want leader tools on mobile for group attendance and follow-up,
So that I can shepherd my cell without a laptop (FR-47, UJ-4).

**Acceptance Criteria:**

**Given** I am authenticated as Cell Leader on mobile
**When** I open leader tools for assigned groups
**Then** I can record group meeting attendance, view group health summary, and create follow-up tasks
**And** offline attendance queues sync using Story 12.2 pattern
**And** I cannot access finance, unrelated groups, or children's incident data

### Story 12.5: Branch Tenant Provisioning

As a **Denomination Admin (Bishop Amoako)**,
I want to bulk-provision branch Tenants with inherited config,
So that fifty branch churches come online under one denomination contract (FR-67, UJ-5).

**Acceptance Criteria:**

**Given** I am on Denomination Dashboard with Mega/Diocese plan and white-label branding
**When** I provision a branch Tenant individually or via branch list CSV upload
**Then** branch completes provisioning within 2 minutes with isolated data and inherited denomination config
**And** branch admin cannot access sibling branch Person records via API
**And** HQ admin views all branches with read aggregate by default

### Story 12.6: Denomination Dashboard & Branch Drill-Down

As a **denomination executive**,
I want consolidated membership, attendance, and giving aggregates,
So that national leadership sees trends without compromising branch privacy (FR-68).

**Acceptance Criteria:**

**Given** up to 50 branch Tenants exist
**When** HQ admin opens denomination dashboard
**Then** aggregate membership, attendance, and giving load within 10 seconds
**And** giving data is near-real-time within 5 minutes; other aggregates refresh nightly
**When** HQ admin drills into a branch
**Then** drill-down requires HQ permission and respects branch isolation rules

### Story 12.7: Cross-Branch Member Transfer

As a **branch admin**,
I want to transfer a member between branches with history preserved,
So that relocating members retain their story (FR-69).

**Acceptance Criteria:**

**Given** a member moves from source branch to destination branch
**When** transfer workflow runs with optional receiving branch approval
**Then** home branch updates; prior branch retains historical attendance and giving read-only
**And** transfer is audit-logged at both branches with effective date

### Story 12.8: Branch Data Isolation Enforcement

As a **platform security team**,
I want server-side branch isolation with penetration-test coverage,
So that we maintain zero cross-tenant leakage (FR-70, SM-5, NFR-8).

**Acceptance Criteria:**

**Given** branch-scoped API requests across all modules
**When** request includes cross-branch Person or record ID without authorization
**Then** API returns 404 not 403 to prevent enumeration
**And** CI includes cross-tenant branch isolation test cases that block merge on failure
**And** zero cross-tenant data leakage is tracked as SM-5 security incident metric

### Story 12.9: Consolidated Financial Reporting & Enterprise SSO

As a **denomination Finance Admin**,
I want national executive reports and SSO for Mega/Diocese staff,
So that headquarters operates at enterprise scale (FR-71, FR-100).

**Acceptance Criteria:**

**Given** 50 branches with 12 months of financial data
**When** I generate consolidated executive PDF/Excel
**Then** report completes within 3 minutes with fund and gateway breakdown and currency normalization per denomination reporting currency
**And** branch opt-out flag excludes branch when legally required
**Given** Google Workspace or Microsoft Entra OIDC is configured with valid discovery URL test
**When** SSO user authenticates via JIT provisioning
**Then** user is created with least-privilege role pending admin approval and cannot set local password
**And** local password login is disabled for SSO-linked accounts

### Story 12.10: Multi-Region Data Residency (Phase 5)

As a **platform operator**,
I want EU/US data residency selectable for international expansion,
So that churches comply with regional data protection requirements (FR-101).

**Acceptance Criteria:**

**Given** Phase 5 platform flag enables EU/US residency options
**When** church selects EU or US region at signup or migration workflow
**Then** tenant data routing respects selected region per architecture multi-region plan
**And** EU/US options remain hidden until Phase 5 flag is enabled platform-wide
**And** tenant region is immutable without operator migration workflow with audit trail

