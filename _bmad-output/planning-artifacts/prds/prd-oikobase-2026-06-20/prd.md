---
title: OikoBase
status: final
created: 2026-06-20
updated: 2026-06-20
---

# PRD: OikoBase

*Decision-ready product requirements for launch, investor, and denomination pitch audiences.*

## 0. Document Purpose

This Product Requirements Document (PRD) defines OikoBase — a cloud-based, mobile-first, multi-tenant Church Management System (ChMS) for Ghana and West Africa, expandable globally. It is written for product managers, UX designers, solution architects, engineering leads, investors, and denomination partners who need a single authoritative source to scope epics, user flows, and acceptance criteria without reading the full 3,700-line source specification.

The document follows a Glossary-anchored vocabulary: every domain noun is defined once in §3 and used consistently in Functional Requirements (FRs), User Journeys (UJs), and Success Metrics (SMs). Features are grouped by module (A–M); FRs are numbered globally (FR-1 through FR-N) for stable downstream references. Assumptions are tagged inline as `[ASSUMPTION: ...]` and indexed in §9. Technical depth — architecture, API contracts, database schema, CI/CD, and runbooks — is deferred to `addendum.md` in this PRD folder.

**Source inputs:** `docs/CHURCH MANAGEMENT SYSTEM (1).md` (v2.0, April 2026), `extract-chms-doc.md`, and default assumptions provided for this PRD pass.

---

## 1. Vision

OikoBase (*oikos* — household; *base* — foundation) is the central database and operational foundation for the church household. Ghana alone hosts an estimated 71,000 churches; the vast majority still manage members in paper registers, collect tithes in cash, and compile leadership reports by hand. OikoBase meets these churches where they already are — on smartphones — with trusted local payment methods (Paystack, mobile money, USSD), SMS-first communication, and pricing in Ghana cedis that respects local economics.

The platform unifies People, Attendance, Giving & Finance, Events, Small Groups, Communications, Pastoral Care, Volunteers, Children's Ministry, Multi-Branch Denomination management, Reporting, Admin & Security, and Data Import into one configurable SaaS workspace per church. Each Tenant receives isolated data, branding, users, and configuration while the operator deploys updates once for all churches. A Free Forever tier removes adoption friction; paid tiers unlock digital giving, mobile apps, pastoral workflows, and denomination-scale dashboards.

OikoBase is designed for global expandability from day one: per-church country, currency, tax regime, payment gateways, lifecycle stages, and compliance behaviors (Ghana Data Protection Act, GDPR, US 501(c)(3), COPPA) are configuration, not code forks. The Ghana beachhead validates product-market fit; Nigeria, Kenya, and diaspora churches in the UK and US follow the same platform with regional adapters for SMS and payments.

---

## 2. Target User

### 2.1 Jobs To Be Done

**Church leadership (Pastors, Elders, Board)**
- Know who is in the congregation, who is drifting away, and who needs pastoral attention — without manual register cross-checks.
- See giving, attendance, and welfare trends in one dashboard for board meetings and stewardship conversations.
- Onboard new members and visitors through structured workflows that do not lose people between Sundays.

**Finance and administration**
- Record digital and physical offerings with audit trails leadership can trust.
- Reconcile bank statements against internal records without spreadsheet gymnastics.
- Issue donation receipts and annual statements compliant with local tax expectations.

**Members and visitors**
- Give tithes and offerings via preferred channels (MoMo, card, bank) from a phone in under a minute.
- Check in to services, RSVP to events, and submit prayer requests without queuing at an usher desk.
- Access giving history and download statements for personal records.

**Denomination executives**
- See consolidated membership, attendance, and giving across branches without compromising campus-level data isolation.
- Provision branch Tenants from a single white-label contract.

**Platform operator**
- Onboard churches self-serve 24/7, enforce plan limits server-side, and support tenants without per-church infrastructure.

### 2.2 Non-Users (v1)

- **Full church accounting and payroll teams** seeking general ledger, chart of accounts, and payslip generation — Module N is post-MVP; Module C covers budget, expense, and reconciliation only.
- **Churches requiring on-premise deployment** — OikoBase is SaaS-only.
- **Marketplace consumers** looking for an app store of third-party church plugins — not a platform goal.
- **Worship-tech teams needing ProPresenter export and CCLI reporting** — Module O is post-MVP (Growth plan entitlement rolls out via feature flag after core validation).
- **Enterprise HR departments** outside church volunteer/ministry context — volunteer management is ministry-scoped, not corporate HR.

### 2.3 Key User Journeys

#### UJ-1. Pastor Kwame launches Grace Community Chapel online in one evening

- **Persona + context:** Rev. Kwame Mensah, 42, lead pastor of a 180-member independent Pentecostal church in East Legon, Accra. His secretary keeps a handwritten register; tithes are counted in envelopes after Sunday service. He heard about OikoBase at a pastors' WhatsApp group.
- **Entry state:** Unauthenticated visitor on marketing site from mobile browser (Infinix Android). No existing Tenant.
- **Path:**
  1. Kwame taps **Start Free Trial**, enters church name, country (Ghana), currency (GHS), and his email. Completes email verification and reCAPTCHA.
  2. Platform provisions Tenant, subdomain `grace-community.yoursystem.com`, and starts **30-day Growth plan trial** (full Growth entitlements; auto-transitions to Free Forever if no payment).
  3. Onboarding wizard: upload logo → set lifecycle stages (Crèche → Full Members) → connect Paystack test keys → configure Africa's Talking SMS → import 180-member CSV with duplicate merge → create first Sunday service occurrence.
  4. Invites Finance Admin Esi and one Cell Leader via email invite links with role assignment.
- **Climax:** Dashboard shows imported member count, first service scheduled, Paystack giving page live at public URL. Elapsed time under 31 minutes (validates FR-106, FR-107, SM-1).
- **Resolution:** Kwame shares giving link in church WhatsApp group. Trial countdown visible; upgrade prompt appears when he attempts a second payment gateway before Community plan.
- **Edge case:** CSV import flags 12 duplicate phone numbers; wizard pauses on validation report until Kwame confirms merge strategy.

#### UJ-2. Ama gives her tithe via MoMo before Sunday service

- **Persona + context:** Ama Osei, 28, nurse, regular attender at Grace Community. She prefers MTN Mobile Money and often forgets cash on Sunday.
- **Entry state:** Authenticated Member on Android member app (Google Play, Month 7+). Biometric session from prior week.
- **Path:**
  1. Opens app → **Give** → selects Tithe fund → enters GHS 200.
  2. Chooses Paystack → MoMo → enters number → confirms on phone USSD prompt.
  3. Webhook confirms payment within 60 seconds; push notification and SMS receipt arrive.
  4. Giving history updates; annual statement accumulator increments.
- **Climax:** Receipt shows pledged amount GHS 200, Paystack gateway fee, 1% platform fee, and net settled amount to church subaccount.
- **Resolution:** Ama closes app. Finance dashboard reflects transaction in real time for Esi.
- **Edge case:** MoMo timeout → donation stays Pending; member sees retry prompt; Finance Admin sees failed payment in reconciliation view (FR-24).

#### UJ-3. Esi closes Sunday offering with dual-entry verification

- **Persona + context:** Esi Adom, 35, volunteer Finance Admin at Grace Community. Two ushers deliver sealed offering bags after second service.
- **Entry state:** Authenticated Finance Admin on admin web app, Monday morning.
- **Path:**
  1. Opens **Physical Offering** → selects Sunday 2nd service → enters denomination breakdown (GHS 1×50, GHS 5×120, …).
  2. Second Finance Admin Yaw logs in independently and enters same count sheet.
  3. System compares totals; GHS 5 discrepancy flagged → Esi adjusts after recount → both confirm.
  4. Records bank deposit date and reference; unified giving dashboard merges digital and physical totals.
- **Climax:** Dual-entry match unlocks deposit confirmation; audit log records both admins and timestamps (FR-27).
- **Resolution:** Monthly financial report ready for Pastor Kwame's review; welfare fund entries remain segregated (FR-66).
- **Edge case:** Only one Finance Admin available → system blocks final confirmation until second entry or Super Admin override with audit reason.

#### UJ-4. Cell Leader Yaw follows up an at-risk member

- **Persona + context:** Yaw Boateng, 31, zone leader overseeing six cell groups in Kumasi branch of a mid-sized church on Growth plan.
- **Entry state:** Authenticated Cell Leader on mobile app after receiving push: "Akua marked At Risk — 4 weeks absent."
- **Path:**
  1. Opens member profile → sees engagement score 24 (Inactive tier) [ASSUMPTION: engagement score opt-in per church; enabled at Grace Community].
  2. Creates follow-up task: call Akua → assigns to self → sets due tomorrow.
  3. Logs call outcome; triggers optional Day 7 cell invite SMS from automated sequence (Module G).
  4. Marks Akua attendance at cell meeting next week via group check-in.
- **Climax:** Engagement score recalculates nightly; Akua moves to At Risk tier 45 after attendance + task completion (FR-9).
- **Resolution:** Pastoral dashboard shows reduced inactive count; Senior Pastor sees zone summary without finance export access.
- **Edge case:** Akua opted out of SMS → sequence skips SMS steps; push and email used if opted in.

#### UJ-5. Bishop Dr. Amoako provisions fifty branch churches for Assemblies of God Ghana

- **Persona + context:** Rt. Rev. Dr. Samuel Amoako, national superintendent, signing Diocese-tier white-label contract. Headquarters in Accra; 50+ district churches nationwide.
- **Entry state:** Authenticated Platform Super Admin and Denomination Admin on Mega/Diocese plan (Phase 5, Month 10+).
- **Path:**
  1. Denomination dashboard created with white-label branding (logo, colours, custom domain).
  2. Bulk-provisions branch Tenants: Kumasi Central, Takoradi Harbour, Cape Coast University — each isolated, shared denomination config.
  3. Headquarters views consolidated giving and attendance; Kumasi pastor sees only Kumasi data.
  4. Member transfers from Cape Coast to Accra: cross-branch transfer workflow updates home branch and history.
- **Climax:** Executive PDF shows national YoY giving growth; branch isolation verified — Kumasi admin cannot query Accra member PII (FR-70).
- **Resolution:** Dedicated account manager SLA (1-hour response) for rollout support; annual white-label fee invoiced.
- **Edge case:** Branch exceeds member limit → PlanGuard blocks new member creation; upgrade prompt to branch admin and HQ notification.

---

## 3. Glossary

- **Tenant** — An isolated church workspace comprising data, configuration, branding, and users. Synonymous with *church tenant*. All FRs assume strict Tenant isolation unless Module H explicitly grants cross-branch visibility.
- **Member** — A Person with relationship to a Tenant; may hold status Visitor, Regular Attender, Member, Staff, Alumni, Former Member, Transferred, or Deceased.
- **Person Profile** — Canonical record of an individual: contact details, milestones, departments, tags, consent flags, and activity timeline.
- **Household** — Grouping of related Persons (spouses, children, guardians) sharing address and communication preferences.
- **Lifecycle Stage** — Church-configurable label (e.g., Crèche → Full Members) driving department assignment, communications, and pastoral routing.
- **Engagement Score** — Numeric 0–100 score per Member from weighted activity signals; tiers Highly Engaged, Engaged, At Risk, Inactive. Opt-in per Tenant [ASSUMPTION].
- **Service Occurrence** — A single instance of a worship service or gathering used for attendance capture and offering workflows.
- **Fund / Designation** — Configurable giving category (Tithe, Offering, Missions, Welfare, etc.); Welfare funds are financially segregated.
- **Donation** — A financial contribution record with pledged amount, settled amount (after gateway and platform fees where applicable), gateway reference, and immutable posted state once confirmed.
- **Gateway** — External payment provider (Paystack, Stripe, PayPal) connected via pluggable adapter per Tenant.
- **PlanGuard** — Server-side middleware enforcing subscription plan limits (members, admins, gateways, SMS quota, modules) on every request.
- **Cell Group** — Small group within zonal structure (Cell → Zone → District) with assigned Cell Leader and roster.
- **Follow-Up Task** — Assignable pastoral action (call, visit, SMS) linked to Person, visitor pipeline, or welfare case.
- **Welfare Case** — Tracked pastoral support instance (food, hospital visit, bereavement) with optional welfare fund disbursement.
- **Volunteer Profile** — Ministry worker record with skills, availability, rota assignments, and background check status.
- **Safe Check-in** — Children's Ministry guardian–child matching via QR or PIN with medical alerts and ratio enforcement.
- **Denomination Dashboard** — HQ view across branch Tenants for consolidated reporting (Mega/Diocese plans).
- **Feature Flag** — Per-Tenant or platform-wide toggle enabling modules without code forks; used for O–U rollout.
- **Member Self-Service Portal** — Web surface at `[church-slug].yoursystem.com/member` for profile, giving, RSVP, and consent.
- **Audit Log** — Immutable record of sensitive actions with actor, timestamp, Tenant scope, and before/after values.
- **Data Residency Region** — Geographic storage routing for Tenant data; Africa region at launch [ASSUMPTION]; EU/US Phase 5.
- **Churned Tenant** — Tenant suspended 30+ days post-payment failure; read-only export window before deletion.
- **Platform Super Admin** — Operator role with impersonation capability (MFA, audit-logged, time-limited).

---

## 4. Features

### 4.1 Module A — People & Households

**Description:** Canonical system of record for Members, visitors, and Households. Supports configurable lifecycle stages, membership application workflow, engagement scoring, referral tracking, and alumni management. Powers segmentation for Communications and Pastoral Care. Realizes UJ-1, UJ-4, UJ-5.

**Functional Requirements:**

#### FR-1: Person Profile Management

Super Admin, Administrative Secretary, and authorized roles can create, read, update, and deactivate Person Profiles with full name, E.164 phone, email, date of birth, optional gender, marital status, occupation, address, country, preferred language, photo, spiritual milestones, department assignments, status, tags, custom fields, notes, timeline, consent flags, birthday/anniversary dates, and tax ID. Realizes UJ-1.

**Consequences (testable):**
- Person created with duplicate E.164 phone within same Tenant returns validation error with merge suggestion.
- Member photo upload accepts JPEG/PNG up to plan storage limit; thumbnail appears in directory within 5 seconds.
- Activity timeline lists attendance, giving, messages, and tasks in reverse chronological order.
- Privacy consent flags block SMS/email sends at query layer when opted out.

#### FR-2: Configurable Lifecycle Stages

Church Super Admin can define ordered lifecycle stage labels as JSON array without code deployment; stages drive targeting filters in Communications and Pastoral Care.

**Consequences (testable):**
- Minimum one stage required; empty array rejected at save.
- Person assigned stage appears in segment filter within 1 minute of save.
- Default Ghana preset includes Crèche through Full Members when country=GH at signup.

#### FR-3: Household Linking

Authorized admins can create Households linking spouses, children, guardians, and extended family; household-level address and comms preferences apply to linked Persons.

**Consequences (testable):**
- Child under 18 requires recorded parental consent flag before Children's Ministry check-in.
- Person cannot belong to more than one active Household per Tenant.
- Household export includes all linked Person IDs.

#### FR-4: Member Directory and Export

Role-gated admin directory with optional member-facing directory (plan-gated); export to Excel and PDF respects RBAC.

**Consequences (testable):**
- Finance Admin export excludes pastoral confidential notes unless explicitly permitted.
- PDF export of 500 members completes within 30 seconds on standard plan.
- Member-facing directory hides phone/email when Person privacy settings restrict visibility.

#### FR-5: Membership Application Workflow

Public and in-app application forms with configurable fields; multi-step approval (Submitted → Under Review → Interview → Approved/Deferred); automated notifications; approved applications create or update Person as Member.

**Consequences (testable):**
- Status transition triggers email/SMS/push per church notification settings within 2 minutes.
- Approved application creates Person if none exists; links if email/phone matches existing record with admin confirmation.
- Application history and reviewer notes persist on Person Profile.

#### FR-6: Member Self-Service Portal

Members authenticate to web portal to update personal details, view giving history, download statements, RSVP, view groups, submit prayer requests, access sermon archive, and manage consent/export/deletion requests.

**Consequences (testable):**
- Profile updates subject to same validation as admin API; sensitive field changes audit-logged.
- Data export request queues job delivering CSV/JSON within 24 hours.
- Deletion request initiates 30-day grace period before anonymization.

#### FR-7: Engagement Scoring

System calculates nightly Engagement Score 0–100 from configurable weighted signals (attendance, giving, groups, events, app logins, tasks, prayer). Opt-in per Tenant [ASSUMPTION: engagement score opt-in per church].

**Consequences (testable):**
- When disabled, score column hidden and pastoral alerts from score suppressed.
- When enabled, tier distribution widget shows four tiers on dashboard.
- Member dropping to Inactive generates pastoral alert task within 24 hours of recalculation.

#### FR-8: Referral Tracking

Referrer captured at visitor registration or membership application; referral chain report and recognition certificates/badges available.

**Consequences (testable):**
- referred_by_person_id stored on Person Profile when provided.
- Top referrers report ranks by count for configurable date range.
- Certificate generation produces PDF with church branding.

#### FR-9: Alumni and Former Member Tracking

Extended statuses Alumni and Former Member; exit reason (pastoral-only visibility); alumni comms with consent; re-engagement flag on return check-in.

**Consequences (testable):**
- Former Member excluded from default active member counts in dashboards.
- Alumni receiving email must have email opt-in true.
- Return check-in creates pastoral welcome task automatically.

#### FR-10: Birthday and Anniversary Automation

System triggers automated SMS/email greetings on birthday and wedding anniversary dates using church templates.

**Consequences (testable):**
- Greeting queued at 08:00 church local time on event date.
- Opted-out channels skipped; greeting logged in message send log.
- Template variables include Person first name and church name.

---

### 4.2 Module B — Attendance

**Description:** Captures engagement across services, ministries, groups, and pastoral appointments via headcount, admin check-in, mobile one-tap, QR scan, and offline SMS. Visitor management feeds Pastoral Care pipeline. Realizes UJ-2, UJ-4.

**Functional Requirements:**

#### FR-11: Service Attendance Capture

Usher, Cell Leader, and admins can record attendance via headcount batch, individual admin check-in, member one-tap mobile check-in, and QR scan per Service Occurrence.

**Consequences (testable):**
- QR scan resolves Person in under 2 seconds on 3G connection.
- Duplicate check-in same Person same Service Occurrence rejected.
- Ministry attendance (classes, prayer meetings) uses same capture methods with ministry tag.

#### FR-12: Visitor Registration and Conversion

First-time visitors registered at door or via mobile; automatic follow-up assignment; visitor-to-member conversion tracked.

**Consequences (testable):**
- New visitor creates Person with status Visitor and optional referrer.
- Follow-up task assigned to welcome team within 1 minute of registration.
- Conversion report shows count and rate by month.

#### FR-13: Attendance Dashboard and Alerts

Dashboard shows weekly trends, first-timers, drop-off alerts; weekly/monthly/annual summaries; service type and campus breakdown for multi-branch.

**Consequences (testable):**
- Member absent 3+ consecutive services flagged for pastoral follow-up when Module G enabled.
- Campus breakdown visible only to roles with branch or HQ scope.
- Export CSV respects date range filter.

#### FR-14: Offline SMS Check-In

Members send `CHECKIN [member code]` to church SMS number; background worker creates attendance record.

**Consequences (testable):**
- Invalid member code returns SMS error reply.
- Record appears in admin SMS check-in audit list within 60 seconds of provider delivery.
- Duplicate SMS check-in same service rejected.

#### FR-15: Pastoral Appointment Attendance

Pastoral appointments (counselling, interviews) scheduled and logged as separate attendance category linked to Pastoral Care module.

**Consequences (testable):**
- Workflow states: request → assign pastor → confirm → attend → outcome recorded.
- Appointment attendance visible on Person timeline and pastoral case history.
- Confidential outcomes visible only to assigned pastor and Super Admin.

#### FR-16: Attendance Offline Mobile Queue

Member app queues check-in locally when offline; syncs on connectivity restore without duplicate records.

**Consequences (testable):**
- Offline check-in stored with device timestamp; server reconciles to Service Occurrence window.
- Sync completes within 10 seconds of network restore for single check-in.
- Conflict if service ended shows user-friendly retry message.

#### FR-17: QR Code Generation

Each Member Profile has unique QR code for door scanning; printable from admin and visible in member app.

**Consequences (testable):**
- QR encodes Tenant-scoped token not guessable sequentially.
- Revoked Member QR fails scan with "inactive" message.
- QR regenerates on admin request invalidating prior code within 1 minute.

#### FR-18: Headcount Batch Entry

Admin can enter aggregate headcount per Service Occurrence without individual Person records for churches not tracking individually.

**Consequences (testable):**
- Headcount entry does not create Person attendance rows.
- Dashboard distinguishes headcount vs individual capture in service summary.
- Both methods can coexist for same service with admin warning.

---

### 4.3 Module C — Giving & Finance

**Description:** Multi-gateway digital giving, funds, donor records, financial dashboards, physical offering dual-entry, budget planning, bank reconciliation, petty cash, capital campaigns, and audit export. Module N full accounting/payroll is post-MVP; budget/expense/reconciliation IS in MVP. Paystack subaccount donations incur a default 1% platform fee (plus gateway fees); Stripe and PayPal incur gateway fees only unless enterprise contract specifies otherwise. Realizes UJ-2, UJ-3.

**Functional Requirements:**

#### FR-19: Pluggable Payment Gateway Configuration

Finance Admin enables Paystack, Stripe, and/or PayPal per plan limits; enters test/live API keys; sets default gateway; members see enabled gateways at checkout.

**Consequences (testable):**
- Free Forever plan PlanGuard blocks gateway configuration UI and API.
- Gateway without currency support for church primary currency shows admin warning and disables selection.
- Test mode transactions never appear in production financial reports.

#### FR-20: Digital Donation Flow

Member or public donor completes donation selecting fund, amount, and gateway; system records pledged_amount and settled_amount after webhook confirmation, deducting gateway and platform fees per gateway rules.

**Consequences (testable):**
- Idempotency: duplicate gateway transaction ID creates exactly one Donation.
- Successful webhook marks Paid within 60 seconds in 99.5% of cases (SM-2).
- Paystack: settled_amount = pledged_amount minus Paystack gateway fees minus 1% platform fee (FR-35).
- Receipt sent via push, email, SMS per donor contact preferences; itemizes fees for Paystack transactions.

#### FR-21: Funds and Pledge Management

Finance Admin configures funds (Tithe, Offering, Missions, Welfare, custom); members pledge to campaigns with fulfilment tracking.

**Consequences (testable):**
- Welfare fund donations segregated in reports from general funds.
- Pledge reminder triggers per schedule via enabled comms channels.
- Inactive fund hidden from giving form but retained in history.

#### FR-22: Donor Records and Statements

Full giving history per Person; annual PDF statement; transaction log with gateway ID and category.

**Consequences (testable):**
- Member downloads statement from portal covering calendar year totals.
- Statement includes tax ID when configured for US/Ghana receipt templates.
- Immutable posted donations cannot be deleted; corrections via reversing entry only.

#### FR-23: Financial Dashboard and Expense Tracking

Real-time giving dashboard; expense entry by category; monthly income vs expenditure report.

**Consequences (testable):**
- Dashboard refreshes within 5 minutes of webhook confirmation.
- Expense categories configurable per Tenant.
- Monthly report exportable PDF for leadership meeting.

#### FR-24: Payment Reconciliation Views

Pending, failed, successful views per gateway; webhook event log for audit.

**Consequences (testable):**
- Failed payment shows gateway failure reason when provided.
- Webhook log retains encrypted payload and signature validation result 7 years.
- Finance Admin can filter by date range and fund.

#### FR-25: Multi-Currency Display

Church sets primary currency; cross-currency transactions show original and converted amounts using daily rate or manual override.

**Consequences (testable):**
- Member always sees primary currency on giving form.
- Report includes both amounts when gateway currency differs.
- Manual rate override audit-logged with effective date.

#### FR-26: Capital Campaign Management

Campaign with goal, dates, fund, public shareable page, thermometer, pledges, matching gifts, multi-year tracking, donor acknowledgments.

**Consequences (testable):**
- Public page accepts donations without login.
- Matching gift cap enforced in progress calculation.
- Campaign completion triggers thank-you PDF per donor.

#### FR-27: Physical Offering Dual-Entry Workflow

Two Finance Admins independently enter denomination breakdown; system flags discrepancies; deposit confirmation recorded; unified with digital dashboard.

**Consequences (testable):**
- Final confirmation blocked until two matching entries or Super Admin override with reason.
- Discrepancy highlights denomination lines that differ.
- Deposit date and bank reference required before lock.

#### FR-28: Mobile Money and USSD Routing

USSD short code routes payment to church subaccount via registered phone number match.

**Consequences (testable):**
- Unregistered phone payment held in suspense queue for admin allocation.
- Routed payment creates Donation linked to matched Person when found.
- Ghana MoMo network charges documented in receipt footnote, not deducted from church settlement incorrectly.

#### FR-29: Budget Planning and Approval

Annual budget by fund/category; monthly allocation; budget vs actual dashboard; variance alerts; approval workflow Finance Admin → Senior Pastor → Board → lock.

**Consequences (testable):**
- Default variance alert at 10% over budget line triggers notification.
- Locked budget rejects edits without unlock workflow by Super Admin.
- Multi-year budget history retained for comparison.

#### FR-30: Bank Reconciliation

Bank account registry (encrypted); statement CSV/Excel import; auto-match to donations/expenses; exception queue; sign-off locks period.

**Consequences (testable):**
- Unmatched items appear in exception list with assignee.
- Sign-off generates reconciliation report PDF.
- Locked reconciliation period rejects new edits without reversal workflow.

#### FR-31: Petty Cash Management

Petty cash fund with opening balance, disbursements, replenishment request when below threshold, reconciliation report.

**Consequences (testable):**
- Each disbursement requires approver role distinct from recorder when amount exceeds configurable limit.
- Replenishment request notifies Finance Admin.
- Fund balance calculates in real time from entries.

#### FR-32: Financial Audit Export

On-demand audit package: trial balance, income statement, fund breakdown, transaction ledger, reconciliation summaries, webhook logs; Excel + signed PDF; immutable storage.

**Consequences (testable):**
- Export generation completes within 5 minutes for 10,000 transactions.
- Stored export cannot be modified; timestamp and generator recorded.
- Access restricted to Finance Admin and Senior Pastor by default.

#### FR-33: Role Separation for Collectors

Users with offering collector role can record collections but cannot edit posted Donation records.

**Consequences (testable):**
- Edit attempt returns 403 with audit log entry.
- Collector role assignable separately from Finance Admin.
- Separation enforced server-side not UI-only.

#### FR-34: Large Transaction Dual Approval

Configurable threshold triggers second approver for large donations, expenses, or journal corrections.

**Consequences (testable):**
- Pending approval state until second Finance Admin or Senior Pastor approves.
- Threshold configurable per Tenant currency.
- Approval chain audit-logged.

#### FR-35: Paystack Platform Transaction Fee

Platform applies a default **1% platform fee** on all donations processed via Paystack subaccounts. The fee is deducted before settlement to the church subaccount, alongside Paystack gateway fees. Supports revenue on lower subscription tiers.

**Consequences (testable):**
- pledged_amount equals the member-selected face-value amount.
- settled_amount reflects pledged minus Paystack gateway fees minus 1% platform fee.
- Receipt and settlement report itemize: pledged amount, Paystack fee, platform fee (1%), net to church.
- Stripe and PayPal transactions incur gateway fees only; no platform fee unless overridden by enterprise contract via platform_admin.
- Enterprise/Diocese contracts may negotiate an alternate platform fee percentage via platform_admin flag.

---

### 4.4 Module D — Events & Registrations

**Description:** Event lifecycle from creation through RSVP, waitlist, paid registration, calendar, attendance reconciliation, announcements, and sermon archive. Realizes UJ-2.

**Functional Requirements:**

#### FR-36: Event Creation and Calendar

Admin creates events with title, description, venue, start/end, service type; public and internal calendar views.

**Consequences (testable):**
- Public events visible on `[church-slug].yoursystem.com/events` without auth.
- Internal events hidden from public calendar.
- Timezone displayed in church local time.

#### FR-37: RSVP and Capacity Management

Members RSVP; capacity limits enforced; optional waitlist promotes on cancellation.

**Consequences (testable):**
- RSVP at capacity adds to waitlist with position number.
- Cancellation promotes first waitlist member within 2 minutes notification.
- RSVP count visible on event admin dashboard.

#### FR-38: Custom Registration Fields

Registration form builder with basic custom fields (text, select, checkbox).

**Consequences (testable):**
- Required field validation blocks incomplete submission.
- Field responses exportable CSV per event.
- Paid events require payment before confirmation when fee > 0.

#### FR-39: Paid Event Registration

Paid registrations process through enabled gateways reusing Module C flow.

**Consequences (testable):**
- Registration confirmed only after successful payment webhook.
- Refund workflow creates reversing Donation linked to registration.
- Receipt includes event name and registration ID.

#### FR-40: Event Attendance Reconciliation

Compare registered vs attended lists; mark attendance at event check-in.

**Consequences (testable):**
- No-show report lists RSVP yes without attendance record.
- Walk-in attendance allowed without prior RSVP.
- Reconciliation export available post-event.

#### FR-41: Event Announcements

Push, SMS, email announcements to registrants or segments.

**Consequences (testable):**
- Announcement respects opt-out flags.
- Scheduled send executes within 2 minutes of scheduled time.
- Delivery status visible in comms dashboard.

#### FR-42: Sermon Archive

Upload audio/video sermon linked to Service Occurrence; members access via app and portal.

**Consequences (testable):**
- Storage quota enforced per plan; upload blocked with upgrade prompt when exceeded.
- Streaming playback works on low-end Android over 3G with adaptive quality.
- Sermon searchable by title, date, speaker.

---

### 4.5 Module E — Small Groups & Cell Groups

**Description:** Groups, ministries, departments, zonal hierarchy (Cell → Zone → District), rosters, meetings, group messaging, leader mobile tools, performance metrics. Realizes UJ-4.

**Functional Requirements:**

#### FR-43: Group Creation and Roster

Admin creates groups with name, category, schedule, leader, public/private flag; roster roles leader, assistant, member.

**Consequences (testable):**
- Member can belong to multiple groups.
- Private group invisible to non-members in member app.
- Leader assignment triggers invite notification.

#### FR-44: Zonal Hierarchy

Cell groups organized into Zones and Districts for large churches and denominations.

**Consequences (testable):**
- Zone leader sees aggregated metrics for child cells only.
- District report rolls up zones under permission scope.
- Cross-cell transfer records prior group and effective date.

#### FR-45: Group Meeting Attendance

Cell Leader records group meeting attendance via mobile or web.

**Consequences (testable):**
- Attendance feeds Member activity timeline and engagement score when enabled.
- Absence streak triggers optional leader alert after 3 missed meetings.
- Historical attendance exportable per group.

#### FR-46: Group Messaging

Permission-limited broadcast to group via SMS, email, push within plan quotas.

**Consequences (testable):**
- Cell Leader cannot message members outside their groups.
- Message logged with sender, channel, delivery status.
- Opt-out members excluded from recipient list.

#### FR-47: Cell Leader Mobile Tools

Mobile attendance, prayer request broadcast, group health summary for leaders.

**Consequences (testable):**
- Leader tools available on Android Month 7+; iOS Month 10+ [ASSUMPTION: iOS App Store Month 10].
- Offline attendance queues sync per FR-16 pattern.
- Group health shows active vs inactive roster counts.

#### FR-48: Leader Performance Metrics

Zone leaders view cell leader attendance rates and reporting compliance.

**Consequences (testable):**
- Metrics update within 24 hours of meeting attendance entry.
- Non-compliant leader defined as missing 2+ consecutive weekly reports configurable.
- Metrics not visible to regular members.

#### FR-49: Department Groups

Ministry teams (choir, ushers, youth) modeled as groups with department tag.

**Consequences (testable):**
- Department Head sees only assigned departments.
- Department filter available in People segmentation.
- Same messaging and attendance rules as cell groups apply.

---

### 4.6 Module F — Communications Hub

**Description:** Email (platform RESEND default), SMS (Africa's Talking default), push notifications, digital bulletin, polls/surveys, anonymous feedback with safeguarding escalation. WhatsApp and Telegram Phase 2 Months 4–5 [ASSUMPTION: not Month 3 web MVP]. Realizes UJ-1, UJ-4.

**Functional Requirements:**

#### FR-50: Platform Email Sending

Default send via platform RESEND subdomain `[church-slug]@mail.yoursystem.com`; Growth+ custom domain with own API keys.

**Consequences (testable):**
- First email sendable within 5 minutes of Tenant provision without DNS setup.
- Custom domain requires DKIM/SPF verification before activation.
- Failed sends retry per queue policy with max 3 attempts.

#### FR-51: Pluggable SMS Provider

Default Africa's Talking master account; Mega+ custom Sender ID with church credentials; E.164 normalization; opt-in enforced at query layer.

**Consequences (testable):**
- SMS to opted-out Member blocked with log entry "consent_blocked".
- PlanGuard enforces monthly SMS quota on Growth and above.
- Phone normalization converts Ghana local format to E.164.

#### FR-52: Campaign and Segment Messaging

Comms Admin sends bulk email/SMS to segments with template variables.

**Consequences (testable):**
- Segment preview shows recipient count excluding opt-outs.
- Send queued via job system; 10,000 SMS batch completes within 30 minutes.
- Provider response logged per recipient.

#### FR-53: Push Notifications

FCM push for event reminders, follow-up tasks, giving confirmations, birthdays, service reminders, urgent announcements.

**Consequences (testable):**
- Member can disable non-urgent push categories in app settings.
- Urgent announcements bypass category disable with audit reason.
- Device token invalidation removes stale tokens after failed delivery.

#### FR-54: Prayer Request Submission

Members submit prayer requests via app/portal; assigned to pastoral team queue.

**Consequences (testable):**
- Submission creates task visible to pastoral roles within 1 minute.
- Member can mark request private to pastoral team only.
- Closed requests archived on Person timeline when linked.

#### FR-55: Digital Weekly Bulletin

Drag-and-drop bulletin builder; publish to app, PDF, optional web page; scheduled Sunday publish; archive.

**Consequences (testable):**
- Scheduled bulletin publishes at configured local time ±2 minutes.
- PDF download available to members without admin role.
- Archive lists bulletins chronologically with search.

#### FR-56: Polls and Surveys

Survey builder with multiple choice, rating, open text, yes/no; anonymous option; distribution via enabled channels; analytics dashboard.

**Consequences (testable):**
- Anonymous responses do not store Person ID linkage.
- Response rate calculated as submissions / invitations sent.
- Event-attached survey auto-sent post-event when configured.

#### FR-57: Anonymous Feedback Channel

Member submits anonymous feedback with categories; safeguarding auto-escalates to Children's Admin and Senior Pastor; restricted inbox; tokenized anonymous reply.

**Consequences (testable):**
- Safeguarding category notifies designated roles within 5 minutes regardless of selected category tag.
- Inbox accessible only to Senior Pastor and Super Admin.
- Reply token delivers to member registered email without revealing identity to reviewer.

#### FR-58: WhatsApp Business Integration (Phase 2)

Official WhatsApp Business API for templates, broadcasts, two-way comms with opt-in management [ASSUMPTION: Phase 2 Months 4–5].

**Consequences (testable):**
- Feature unavailable before Phase 2 release flag enabled.
- Template messages require provider pre-approval status tracked.
- Opt-in required before marketing broadcast.

#### FR-59: Telegram Bot Integration (Phase 2)

Telegram channel linking, automated posts, prayer/RSVP commands via adapter pattern [ASSUMPTION: Phase 2 Months 4–5].

**Consequences (testable):**
- Credentials stored encrypted equivalent to SMS provider config.
- Feature flag off by default at MVP launch.
- Command responses respect same RBAC as app actions.

---

### 4.7 Module G — Pastoral Care & Follow-Up

**Description:** Visitor assimilation pipeline, ongoing pastoral assignments, welfare cases, marriage counselling tracking, structured bereavement workflow with welfare fund linkage. Realizes UJ-4.

**Functional Requirements:**

#### FR-60: Visitor Assimilation Pipeline

New visitor triggers pipeline from attendance or event; task assignment; optional automated Day 0/2/7/14 sequences.

**Consequences (testable):**
- Pipeline starts within 1 minute of visitor record creation.
- Sequence steps skip channels where Member opted out.
- Admin can pause or customize sequence per Tenant.

#### FR-61: Pastoral Care Assignments

Pastor or elder assigned member cohort; follow-up tasks for inactive, bereaved, welfare cases.

**Consequences (testable):**
- Assignment visible on pastor dashboard with member count.
- Task overdue after due date highlights in red on dashboard.
- Reassignment audit-logged.

#### FR-62: Attendance-Based Pastoral Alerts

Auto-flag members missing 3+ consecutive services for follow-up task creation.

**Consequences (testable):**
- Alert generates once per absence streak until attendance recorded.
- Configurable threshold per Tenant (default 3).
- Alert suppressed for Former Member and Deceased statuses.

#### FR-63: Welfare Case Management

Track welfare support types; hospital/bereavement visit logs; welfare fund disbursements segregated.

**Consequences (testable):**
- Disbursement creates linked expense in welfare fund only.
- Case notes restricted to pastoral and finance roles as configured.
- Open vs closed case filter on dashboard.

#### FR-64: Marriage Counselling Tracking

Pre-marital programme sessions, confidential notes (assigned pastor only), completion certificate, ongoing counselling case type.

**Consequences (testable):**
- Session notes invisible to roles other than assigned pastor and Super Admin.
- Certificate PDF generates on programme completion all sessions logged.
- Counselling cases excluded from public directory.

#### FR-65: Bereavement Support Workflow

Case creation triggers Day 0/1/3/7/30 automated tasks and messages; welfare disbursements linked; closure requires outcome summary.

**Consequences (testable):**
- Day 0 message sends within 4 hours of case creation via enabled channels.
- Open tasks appear on assignee mobile push when app installed.
- Case cannot close without outcome summary min 20 characters.

#### FR-66: Welfare Fund Separation

Welfare donations and disbursements report separately from general giving in all Module C reports.

**Consequences (testable):**
- General fund expense cannot post against welfare fund without transfer workflow.
- Consolidated dashboard shows welfare balance distinct line.
- Audit export includes welfare ledger worksheet.

---

### 4.8 Module H — Multi-Branch & Denomination Management

**Description:** Denomination dashboard, branch isolation, cross-branch transfers, consolidated financial reporting for Mega/Diocese plans. Realizes UJ-5.

**Functional Requirements:**

#### FR-67: Branch Tenant Provisioning

Denomination Admin provisions branch Tenants with inherited config and isolated data.

**Consequences (testable):**
- Branch admin cannot access sibling branch Person records via API.
- HQ admin views all branches with read aggregate by default.
- Provisioning completes within 2 minutes per branch.

#### FR-68: Denomination Dashboard

HQ view of membership, attendance, giving aggregates across branches.

**Consequences (testable):**
- Dashboard loads aggregate for 50 branches within 10 seconds.
- Drill-down to branch requires HQ permission.
- Data refreshed nightly for aggregates; giving near-real-time within 5 minutes.

#### FR-69: Cross-Branch Member Transfer

Record member move between branches with history preservation.

**Consequences (testable):**
- Transfer updates home branch; prior branch retains historical attendance/giving read-only.
- Transfer requires approval from receiving branch admin when configured.
- Transfer audit-logged at both branches.

#### FR-70: Branch Data Isolation Enforcement

Branch-scoped queries enforced server-side for all modules.

**Consequences (testable):**
- Cross-branch ID in API request returns 404 not 403 to prevent enumeration.
- Platform penetration test includes cross-tenant branch isolation cases.
- Zero cross-tenant data leakage incidents (SM-5).

#### FR-71: Consolidated Financial Reporting

National executive PDF/Excel across branches with fund and gateway breakdown.

**Consequences (testable):**
- Report generation for 12 months across 50 branches within 3 minutes.
- Branch opt-out flag excludes branch from consolidation when legally required.
- Currency normalization uses church denomination reporting currency setting.

---

### 4.9 Module I — Volunteer Management

**Description:** Volunteer profiles, skills, rotas, shift reminders, check-in, hours tracking, background check integration with children's ministry blocking.

**Functional Requirements:**

#### FR-72: Volunteer Profile and Skills

Volunteer profile with skills, availability, service history, role tags.

**Consequences (testable):**
- Volunteer linked to Person record when member; standalone volunteer supported.
- Skill tags filter rota assignment suggestions.
- Service history exportable CSV.

#### FR-73: Rota Scheduling and Reminders

Weekly shift assignments with automated WhatsApp/SMS/push reminders 48 hours before.

**Consequences (testable):**
- Double-booking same volunteer same slot blocked.
- Reminder sent at configurable offset default 48h.
- Decline triggers backup list notification per configured roster.

#### FR-74: Volunteer Shift Check-In

Volunteer checks in to assigned shift; hours tracked for appreciation reports.

**Consequences (testable):**
- Check-in outside shift window flagged for admin review.
- Hours accumulate per volunteer per month.
- Appreciation report ranks top volunteers by hours configurable period.

#### FR-75: Background Check Initiation

Children's Admin initiates check via provider adapter; volunteer completes via secure link; webhook stores pass/fail/pending only.

**Consequences (testable):**
- Raw report not stored on platform; only status and expiry date.
- Pending status blocks children's ministry assignment scheduling.
- Initiation email delivered within 5 minutes.

#### FR-76: Background Check Expiry and Blocking

Expired or failed checks block children's ministry scheduling automatically.

**Consequences (testable):**
- Expiry alert 30 days before default 2-year renewal.
- Assignment attempt for blocked volunteer returns validation error.
- Override requires Super Admin with audit reason (emergency only).

#### FR-77: Volunteer Integration with Events

Volunteer rota links to events and Service Occurrences for ushers, tech, welcome teams.

**Consequences (testable):**
- Event rota shows unfilled slots highlighted.
- Volunteer check-in at event updates hours automatically.
- Integration visible on event admin detail page.

---

### 4.10 Module J — Children's Ministry & Safe Check-in

**Description:** Guardian QR/PIN check-in/out, medical alerts, ratio enforcement, consent, incident reporting, youth transition bridge, parent portal, camp safeguarding. Realizes safeguarding requirements across UJ journeys involving families.

**Functional Requirements:**

#### FR-78: Guardian Check-In and Check-Out

Matching guardian QR or PIN to child; teacher dashboard; parent push on check-in/out.

**Consequences (testable):**
- Mismatch PIN blocks check-out until supervisor override with audit.
- Check-in/out events push to linked guardians within 30 seconds.
- Teacher dashboard shows roster with allergy flags color-coded.

#### FR-79: Age-Based Room Assignment

Automatic class/room assignment by age and configured rules.

**Consequences (testable):**
- Age calculated from date of birth at check-in.
- Room capacity enforced; overflow alerts admin.
- Assignment visible to parent in app before arrival.

#### FR-80: Teacher-Child Ratio Enforcement

Configurable ratio with alerts when understaffed (default 1:6 under-12).

**Consequences (testable):**
- Alert triggers when checked-in children exceed ratio threshold.
- Camp mode uses stricter configurable ratio.
- Ratio status visible on teacher dashboard header.

#### FR-81: Digital Parental Consent

Consent forms for activities, medical treatment, photography; immutable storage with timestamp and parent identity.

**Consequences (testable):**
- Off-site event registration blocked without valid consent on file.
- Consent PDF downloadable by Children's Admin.
- Expired consent flagged 30 days before activity date.

#### FR-82: Child Medical Records and Allergy Alerts

Allergies, medications, conditions, emergency contacts; snack distribution cross-check alerts.

**Consequences (testable):**
- Severe allergy displays red banner on check-in dashboard.
- Food distribution log triggers class roster allergy scan.
- Medical data accessible only to Children's Admin and assigned teachers.

#### FR-83: Incident Reporting

Structured incident form with restricted access to Children's Admin and Senior Pastor.

**Consequences (testable):**
- Parent notification status required field before submit.
- Incident records cannot be deleted; amendments audit-logged.
- Export excluded from general member data export.

#### FR-84: Youth Transition Bridge

Age threshold (default 13) flags transition; parent notification; youth leader intro; children's history archived.

**Consequences (testable):**
- Transition workflow tasks created automatically at threshold birthday.
- Guardian permissions on youth profile until age of majority default 18.
- Archived children's check-in history read-only post-transfer.

#### FR-85: Camp and Retreat Safeguarding

Elevated requirements: consent on roster, ratio, medical forms, emergency contact verification, post-retreat debrief before close.

**Consequences (testable):**
- Participant cannot mark confirmed without medical form and emergency contact verified.
- Event close blocked until debrief form submitted by lead volunteer.
- Camp events tagged distinctly in event list.

---

### 4.11 Module K — Reporting & Dashboards

**Description:** Module dashboards, custom report builder, advanced analytics including YoY growth, tithe compliance (opt-in), engagement distribution, giving capacity scoring (anonymized). Realizes UJ-3, UJ-5.

**Functional Requirements:**

#### FR-86: Standard Module Dashboards

Attendance, giving, comms, cell group, welfare dashboards with role-gated CSV/PDF export.

**Consequences (testable):**
- Senior Pastor default access excludes finance export unless granted.
- All exports Tenant-scoped; no cross-tenant data in file.
- Dashboard default date range last 30 days changeable.

#### FR-87: Custom Report Builder

Drag-and-drop report from People, Attendance, Giving, Groups, Events, Pastoral sources; filters, columns, aggregations, charts; save and schedule delivery.

**Consequences (testable):**
- Scheduled report emails PDF at configured cron within 15 minutes of schedule.
- Shared report visible to roles granted by creator.
- Invalid filter combination shows validation message not empty export.

#### FR-88: Year-on-Year Growth Analytics

Membership, attendance, giving compared across calendar years.

**Consequences (testable):**
- YoY chart available for minimum 2 years data else empty state message.
- Branch YoY available on denomination dashboard.
- Export includes raw numbers and percentage change.

#### FR-89: Retention and Churn Analysis

Members not attended 30/60/90 days; retention trend lines.

**Consequences (testable):**
- Cohort definition configurable by join date or status change.
- List export includes contact info only for roles with PII permission.
- Churn count matches inactive status transitions when configured.

#### FR-90: Tithe Compliance Report (Opt-In)

Compares giving ≥10% estimated income vs irregular givers when church enables and members consent to income estimate [ASSUMPTION: tithe report requires member consent for income estimate].

**Consequences (testable):**
- Report unavailable when Tenant opt-in disabled.
- Members without income consent excluded from compliance calculation.
- Estimated income stored encrypted visible only to Finance Admin.

#### FR-91: Giving Capacity Scoring (Anonymized)

High/Medium/Low tiers from historical patterns for stewardship planning; no individual identification in default view.

**Consequences (testable):**
- Aggregate view only for Senior Pastor default role.
- Drill-down to individual requires explicit Finance Admin permission flag.
- Methodology documented in admin help panel.

#### FR-92: Referral and Engagement Distribution Reports

Referral source and engagement tier distribution over time.

**Consequences (testable):**
- Engagement distribution requires FR-7 enabled.
- Referral report ties to FR-8 data.
- Charts exportable PNG and data CSV.

---

### 4.12 Module L — Admin & Security

**Description:** RBAC, audit logs, branding/settings, integrations, custom fields, feature flags, 2FA, SSO (Mega/Diocese), data residency selection, platform impersonation. Realizes UJ-1, UJ-5.

**Functional Requirements:**

#### FR-93: Role-Based Access Control

Church Super Admin assigns roles with optional per-module overrides; server-side enforcement on all endpoints.

**Consequences (testable):**
- Role change takes effect on next API request without re-login.
- Default Senior Pastor lacks finance export until granted.
- Permission denial returns 403 with stable error code.

#### FR-94: Audit Logging

Sensitive operations log actor, timestamp, Tenant, before/after values; 7-year retention.

**Consequences (testable):**
- Financial edit, export, RBAC change, impersonation always logged.
- Audit log query filterable by actor, date, action type.
- PII in audit values encrypted at rest.

#### FR-95: Church Settings and Branding

Logo, colours, church name, country, primary currency, date format, language, tax regime configurable.

**Consequences (testable):**
- Currency change blocked when open donations in flight without admin confirmation.
- Branding appears on member app, portal, and receipts within 5 minutes.
- Tax regime selection enables region-appropriate receipt templates.

#### FR-96: Integration Settings Management

Payment gateways, email, SMS provider credentials with test connection action.

**Consequences (testable):**
- Test connection validates credentials without creating live transaction.
- Invalid credentials show provider error message sanitized.
- Credentials encrypted at rest never returned in API GET responses.

#### FR-97: Custom Fields on Person Profile

Admin adds church-specific fields without code changes; usable in segments and reports.

**Consequences (testable):**
- Field types text, number, date, select supported at MVP.
- Maximum 25 custom fields per Tenant on Community plan; higher on Growth+.
- Custom field deletion soft-archives historical values.

#### FR-98: Feature Flags per Tenant

Enable/disable modules via configuration for gradual rollout of post-MVP modules O–U.

**Consequences (testable):**
- Disabled module API returns 404 feature_disabled.
- Flag change audit-logged.
- New signups inherit platform default flag set per phase.

#### FR-99: Two-Factor Authentication

TOTP, SMS OTP, email OTP; optional/recommended/mandatory policies; mandatory default for Finance Admin, Children's Admin, Super Admin.

**Consequences (testable):**
- Mandatory role login blocked until 2FA enrolled.
- Recovery codes: 8 single-use hashed at enrollment.
- Church policy can elevate minimum for all users.

#### FR-100: Single Sign-On (Mega/Diocese)

Google Workspace and Microsoft Entra OIDC; JIT provisioning with admin approval; SSO users cannot set local password.

**Consequences (testable):**
- SSO configuration requires valid discovery URL test before enable.
- JIT user created with default least-privilege role pending approval.
- Local password login disabled for SSO-linked accounts.

#### FR-101: Data Residency Selection

Church selects region at signup; Africa available at launch; EU/US Phase 5 [ASSUMPTION: data residency Africa region only at launch; EU/US selectable Phase 5].

**Consequences (testable):**
- Signup default Africa for GH/NG/KE country selection.
- EU/US options hidden until Phase 5 flag enabled platform-wide.
- Tenant region immutable without operator migration workflow.

#### FR-102: Platform Super Admin Impersonation

Time-limited impersonation with MFA and full audit trail; 1-hour session max.

**Consequences (testable):**
- Impersonation banner visible in admin UI during session.
- All actions attributed to impersonator in audit log.
- Session auto-terminates at 60 minutes.

---

### 4.13 Module M — Data Import & Migration

**Description:** CSV/Excel import with mapping, duplicate detection, historical giving/attendance import, validation reports; target onboarding under 31 minutes. Realizes UJ-1.

**Functional Requirements:**

#### FR-103: CSV/Excel Import with Column Mapping

Admin uploads file; maps columns to Person fields; preview before commit.

**Consequences (testable):**
- Supported formats CSV, XLSX up to 10MB Community plan.
- Mapping templates savable for repeat imports.
- Preview shows first 10 rows with validation icons.

#### FR-104: Duplicate Detection and Merge

Detect duplicates by phone, email, name similarity; admin chooses merge or skip strategy.

**Consequences (testable):**
- Duplicate confidence score displayed per row.
- Merge preserves giving and attendance history on survivor record.
- Skip leaves duplicate as new record with warning flag.

#### FR-105: Historical Giving and Attendance Import

Import past giving and attendance records linked to matched Person records.

**Consequences (testable):**
- Historical donation import creates read-only records marked imported.
- Date parsing supports DD/MM/YYYY Ghana default.
- Validation report lists unlinked rows for manual resolution.

#### FR-106: Import Validation Report and Onboarding Goal

Post-import report with errors, warnings, success count; wizard tracks elapsed onboarding time targeting under 31 minutes.

**Consequences (testable):**
- Import errors downloadable CSV with row numbers.
- Onboarding wizard displays elapsed timer and step checklist.
- SM-1 measured from signup start to first service + import complete.

#### FR-107: Self-Serve Tenant Provisioning

Signup creates Tenant, subdomain, 30-day **Growth plan trial** (full Growth entitlements), email verification, reCAPTCHA.

**Consequences (testable):**
- Tenant provisioned within 60 seconds of verified signup.
- Trial grants Growth-tier entitlements for 30 days regardless of plan selected at signup.
- Auto-transition to Free Forever on day 31 without payment.

---

## 5. Non-Goals (Explicit)

- **Full church accounting and payroll (Module N)** — general ledger, chart of accounts, payslip generation deferred post-MVP; budget/expense/reconciliation in Module C IS in scope.
- **On-premise deployment** — SaaS only; no customer-managed infrastructure option.
- **Third-party marketplace / plugin store** — integrations via configured adapters only.
- **Modules O–U as MVP commitments** — Worship Planning, full LMS, Facilities, full Social, dedicated Youth Ministry, Missions roll out post-MVP via feature flags per §6.2.
- **WhatsApp/Telegram at web MVP launch** — Phase 2 (Months 4–5); MVP comms minimum email + SMS + push.
- **iOS App Store at Android launch** — Google Play Month 7; iOS Month 10 [ASSUMPTION].
- **EU/US data residency at launch** — Africa region only until Phase 5.
- **Platform transaction fee on Stripe/PayPal donations** — gateway fees only; no platform fee unless enterprise contract overrides.
- **Unmonitored parent–teacher chat** — safeguarding prohibits direct unmoderated messaging in Children's Ministry.
- **Tech stack, API, schema, CI/CD specification in this document** — see `addendum.md`.

---

## 6. MVP Scope

### 6.1 In Scope

**Phase 1 — Core Platform (Months 1–3)**
- Self-serve signup, 30-day trial, Free Forever fallback, onboarding wizard
- Module A People & Households (core profile, households, membership workflow)
- Module B Attendance (headcount, admin check-in, QR)
- Module C Giving (Paystack, funds, donor records, physical offering dual-entry, basic dashboard)
- Module L RBAC, audit logs, branding, Paystack integration settings
- Module M CSV import
- Admin web MVP; member self-service portal (basic)
- PlanGuard enforcement for Free/Community limits
- Africa data residency [ASSUMPTION]
- Email comms via platform RESEND (FR-50)

**Phase 2 — Gateways & Comms (Months 4–5)**
- Stripe and PayPal gateways (FR-19)
- SMS via Africa's Talking (FR-51)
- WhatsApp and Telegram (FR-58, FR-59) [ASSUMPTION: Phase 2 not Month 3]
- Giving receipts, reconciliation views (FR-24)
- Digital bulletin (FR-55)
- Budget planning and expense tracking (FR-29, FR-23)

**Phase 3 — Mobile App (Months 6–7)**
- Android member app: check-in, giving, RSVP, push, prayer, sermon archive
- Google Play launch
- Offline queue for check-in and giving intent (FR-16)
- Cell leader basic tools (FR-47 partial)

**Phase 4 — Groups & Pastoral (Months 8–9)**
- Module E full zonal cell groups
- Module G pastoral care, welfare, bereavement
- Module F polls, anonymous feedback
- Module I volunteer management core
- Module J children's safe check-in core
- Engagement scoring when opted in (FR-7)
- Bank reconciliation and petty cash (FR-30, FR-31)
- Capital campaigns (FR-26)

**Phase 5 — Multi-Branch & International (Months 10–12)**
- Module H denomination dashboard and branch provisioning
- White-label branding
- Cross-branch transfer (FR-69)
- iOS App Store launch Month 10 [ASSUMPTION]
- Country/currency/locale expansion Nigeria/Kenya
- GDPR and 501(c)(3) receipt options
- EU/US data residency selectable [ASSUMPTION: Phase 5]
- SSO for Mega/Diocese (FR-100)
- Custom report builder and advanced analytics (FR-87–FR-92)
- Financial audit export (FR-32)

### 6.2 Out of Scope for MVP

| Item | Phase / Reason |
|------|----------------|
| **Module N — Full accounting & payroll** | Post-MVP; payroll add-on $20/mo when delivered |
| **Module O — Worship & Service Planning** | Post-MVP feature flag; Growth plan entitlement when ready |
| **Module P — Full LMS** | Post-MVP; Community gets 5 courses when flag enabled |
| **Module R — Facilities & Resource Management** | Post-MVP; Community facility booking when flag enabled |
| **Module S — Full Member Social** | Post-MVP; includes website, podcast, basic social when Module S flag enables [Decided 2026-06-21: deferred from Phase 1] |
| **Module T — Dedicated Youth Ministry** | Post-MVP; Module J youth bridge IS in MVP Phase 4 |
| **Module U — Missions & Outreach** | Post-MVP Mega entitlement |
| **ProPresenter/CCLI exports** | Module O dependency |
| **On-premise deployment** | Permanent non-goal |
| **Custom per-church code forks** | Configuration only |
| **Sunday maintenance windows** | Policy: never Sunday; deferred to ops runbook in addendum |

**Post-MVP Modules O–U Rollout (summary):** Following platform validation, modules N through U deploy via feature-flag phases A (off) → B (opt-in) → C (default new signups) → D (onboarding integrated) per source doc §10.5. Module S (website, podcast feed, basic social feed) is Post-MVP only — not in Phase 1 Free Forever entitlements. Community adds LMS (5 courses), media library, facility booking. Growth adds full LMS, service planning, budget-only accounting label. Mega adds full accounting/payroll, social scheduling, missions.

---

## 7. Success Metrics

**Primary**

- **SM-1: Self-serve onboarding time** — Median church completes signup through wizard (branding, locale, gateway or skip, SMS config, lifecycle, CSV import, first service) in **under 31 minutes**. Validates FR-103, FR-106, FR-107, UJ-1. *Measurement:* wizard telemetry timestamps.
- **SM-2: Payment reliability** — **>99.5%** of successful gateway charges marked Paid within **1 minute** of webhook receipt. Validates FR-20, FR-24. *Measurement:* payment lifecycle logs.
- **SM-3: Paid church conversion** — **80+ paying churches** by Month 12 in Ghana beachhead. Validates PlanGuard upgrade flows, UJ-1 resolution. *Measurement:* billing subscription count.
- **SM-4: Mobile adoption** — **200+ Google Play downloads** by Month 7; **40%** of active Members use app monthly by Month 9. Validates FR-11, FR-20 mobile paths, UJ-2.

**Secondary**

- **SM-5: Security — zero cross-tenant leakage** — **0** confirmed cross-tenant data access incidents. Validates FR-70, FR-94, FR-102. *Measurement:* security incident register.
- **SM-6: Messaging delivery** — Email/SMS **>98%** delivery rate excluding opt-outs; failures tracked per Tenant. Validates FR-50, FR-51, FR-52.
- **SM-7: Pastoral workflow completion** — **>70%** of auto-generated visitor follow-up tasks completed within 7 days for Growth+ churches. Validates FR-60, FR-61, UJ-4.
- **SM-8: Denomination deal scale** — **1** white-label denomination deal provisioning **50+** branch Tenants by Month 9. Validates FR-67, FR-68, UJ-5.
- **SM-9: Upgrade reliability** — Feature-flag canary rollback **<5 minutes** without data loss. Validates FR-98. *Measurement:* ops drill quarterly.
- **SM-10: Data export SLA** — Member/church export requests fulfilled **within 24 hours**. Validates FR-6, FR-32.

**Counter-metrics (do not optimize)**

- **SM-C1: Raw signup volume without activation** — Counterbalances SM-3; churches completing signup but not finishing wizard indicate onboarding friction, not marketing success alone.
- **SM-C2: Forced upgrade prompts causing churn** — Counterbalances SM-3; track support tickets and cancellations within 7 days of PlanGuard block.
- **SM-C3: Engagement score surveillance backlash** — Counterbalances FR-7; track opt-out rate and pastoral feedback when scoring enabled.
- **SM-C4: SMS over-send** — Counterbalances SM-6; do not maximize messages; monitor opt-out spike after campaigns.

---

## Why Now

Ghana's estimated 71,000 churches operate largely on paper and cash while smartphone penetration and mobile money adoption accelerate. The Ghana e-Levy cancellation (2023–2024 policy environment) restores full face-value digital transactions, improving donor willingness. Foreign ChMS incumbents (Planning Center, Breeze, Tithe.ly) lack Paystack-first, SMS-first, and cedi-priced models. Denomination headquarters seek centralized visibility after COVID-era fragmentation. OikoBase captures a window to become default infrastructure before a global entrant localizes or a local clone matures.

---

## Platform & Surfaces

| Surface | MVP Phase | Primary Users | Capabilities |
|---------|-----------|---------------|--------------|
| **Admin web app** | Phase 1 | Staff, pastors, finance | Configuration, bulk ops, reporting, imports |
| **Member self-service portal** | Phase 1 (basic) | Members | Profile, giving history, RSVP, consent |
| **Public web pages** | Phase 1–2 | Visitors, donors | Giving campaigns, bulletin, membership application |
| **Android member app** | Phase 3 (Month 7) | Members, leaders | Check-in, giving, RSVP, push, offline queue |
| **iOS member app** | Phase 5 (Month 10) | Members, leaders | Parity with Android core flows [ASSUMPTION] |
| **Platform operator console** | Phase 1 | Platform Super Admin | Tenant lifecycle, impersonation, flags, billing |

Mobile design targets low-end Android (2GB RAM); offline-first for check-in, prayer, RSVP, giving intent; biometric re-auth recommended.

---

## Monetization & Plan Enforcement

[Decided 2026-06-21: Free-tier website, podcast, and basic social feed deferred to Post-MVP Module S — removed from Phase 1 entitlements per `scope-decisions-2026-06-21.md`.]

| Plan | Price (indicative) | Members | Admins | Key Entitlements |
|------|-------------------|---------|--------|------------------|
| **Free Forever** | GHS 0 | ≤50 | 1 | Directory, basic attendance, cash-only giving |
| **Community** | GHS 100 / $10 mo | 51–300 | 3 | + digital giving, 1 gateway, events, email, cell groups, LMS 5 courses, media library, facility booking (when flags on) |
| **Growth** | GHS 250 / $25 mo | 301–1,000 | 10 | + 3 gateways, mobile app, SMS, pastoral care, advanced reports, full LMS, service planning (when flags on), budget accounting |
| **Mega** | GHS 500 / $50 mo | 1,001–5,000 | Unlimited | + multi-branch, sermon archive, priority support, full accounting/payroll (when Module N on), social scheduling, missions |
| **Diocese / Network** | $200+ mo | Unlimited | Unlimited | Full suite, white-label, denomination dashboard, dedicated AM, SLA |

**Trial:** 30-day Growth plan trial at signup (full Growth entitlements); auto-transitions to Free Forever if no payment.

**PlanGuard** enforces members, admins, gateways, SMS/month, storage, branches, API rate, and module access server-side on every request.

**Transaction fees:** **1% platform fee by default on Paystack subaccount transactions** (deducted before church settlement, alongside Paystack gateway fees). Stripe and PayPal: gateway fees only unless enterprise contract specifies a platform fee.

**Additional revenue:** Payroll add-on $20/mo (post-MVP), white-label website $10/mo, SMS bundles, denomination annual fee, setup fee waived self-serve, referral credit GHS 150, annual billing 2 months free.

**Tenant lifecycle:** Trial → Active → Suspended (7+ days overdue, read-only) → Churned (30-day export) → Deleted.

---

## Cross-Cutting NFRs

- **Performance:** Admin dashboard primary views load <3s on 4G; API p95 <500ms excluding reports; report generation async with progress indicator.
- **Availability:** 99.9% monthly uptime excluding scheduled Tuesday 2–4 AM local maintenance windows; never Sunday maintenance.
- **Scalability:** Platform supports 500 Tenants Year 1 without architecture change; horizontal worker scaling for imports and messaging.
- **Security:** Encryption at rest for credentials, bank accounts, sensitive pastoral notes; TLS 1.2+ in transit; RBAC + Tenant isolation on every query.
- **Reliability:** Message and payment job queues with retry and dead-letter; idempotent webhooks.
- **Accessibility:** Admin web WCAG 2.1 AA target for core flows; mobile supports system font scaling.
- **Observability:** Structured logs with PII redaction; audit retention 7 years; health check endpoint for platform monitoring (detail in addendum).
- **Localization:** English MVP; JSON translation files per user preferred language extensible Phase 5+.

---

## Constraints & Guardrails

### Safety

- Children's data: elevated permissions; parental consent required; incident reports limited to Children's Admin + Senior Pastor.
- Youth DMs disabled under 18; group chats require two vetted adult leaders when Module S enables.
- Anonymous feedback safeguarding escalations within 5 minutes.
- Background check fail/expiry blocks children's ministry scheduling (FR-76).
- Camp/retreat: mandatory consent, ratio, medical forms, debrief before close (FR-85).

### Privacy

- Member export/deletion via portal with 30-day grace (FR-6).
- Tithe compliance and income estimates require explicit member consent [ASSUMPTION].
- Giving capacity scoring anonymized in default pastoral view (FR-91).
- Background check raw data never stored (FR-75).
- Opt-in/opt-out enforced at database query layer for all comms.

### Financial Integrity

- Collectors cannot edit posted donations (FR-33).
- Dual-entry physical offerings (FR-27).
- Dual approval for large transactions (FR-34).
- Welfare fund segregation (FR-66).
- Immutable posted records; corrections via reversing entries only (FR-22).
- Bank reconciliation sign-off locks period (FR-30).

---

## Compliance & Regulatory (Multi-Country Product Behaviors)

| Region | Product Behaviors |
|--------|-------------------|
| **Ghana (default)** | Data Protection Act 2012 consent flows; welfare fund separation; tax-exempt tracking on receipts; GHS default; Paystack primary |
| **Nigeria** | NGN currency; Paystack; configurable receipt templates |
| **Kenya** | KES; M-Pesa via Paystack where available; Africa's Talking SMS |
| **South Africa** | ZAR; local tax/receipt templates |
| **European Union** | GDPR consent, export/delete workflows, EU residency Phase 5; feature-flagged GDPR tools |
| **United States** | 501(c)(3) donation statements; COPPA mode auto for US churches (parental consent under 13, data minimization, no marketing to under-13) |

Region-specific modules enabled via feature flags per Tenant country at signup.

---

## Data Governance

- **Classification:** Public (bulletin), Internal (directory), Confidential (pastoral notes, counselling), Restricted (children's medical, incident reports, finance credentials).
- **Residency:** Africa region at launch; Tenant region field drives routing; EU/US Phase 5 [ASSUMPTION].
- **Retention:** Active Tenant data indefinite while subscribed; churned Tenant 30-day read-only then deletion; audit logs 7 years; debug logs 7 days.
- **Portability:** Full export CSV/JSON/PDF on demand within 24 hours; no export fees (FR-6, FR-32).
- **Minimization:** Collect only fields configured by church; children's medical only for check-in module participation.

---

## Operational Requirements

### Support Tiers by Plan

| Plan | Response Time | Channels |
|------|---------------|----------|
| Free | Self-serve | Documentation, community forum |
| Community | 48 hours | Email |
| Growth | 24 hours | Email, in-app chat |
| Mega | 4 hours | Email, phone, Slack |
| Diocese | 1 hour | All channels + on-site training, dedicated AM |

### Release Policy

- No Sunday maintenance; feature freeze Nov–Dec; major updates January.
- Post-MVP modules via feature-flag canary: internal → opt-in → default new → integrated.

### Tenant Lifecycle Operations

- Suspension after 7 days overdue (read-only).
- Churn after 30 days with export window.
- Permanent deletion after churn export period.

---

## Risk & Mitigations (Top 8)

| # | Risk | Impact | Mitigation |
|---|------|--------|------------|
| 1 | Cross-tenant data leakage | Critical reputational/legal | Defence in depth: Tenant ID on all queries, RLS, penetration testing, SM-5 zero-incident target |
| 2 | Payment webhook failures | Financial trust loss | Idempotent processing, reconciliation dashboard, manual verify playbook, SM-2 target |
| 3 | Low-end Android performance | Adoption failure in Ghana | Performance budget, offline-first, pilot on 2GB devices before Play launch |
| 4 | Safeguarding incident from product misuse | Harm to children, liability | Ratio enforcement, moderated comms, background check blocking, incident restricted access |
| 5 | Plan table confusion delays GTM | Wrong entitlements shipped | Merged plan assumption documented; PlanGuard tests per tier |
| 6 | Denomination deal over-customization | Code forks | White-label via config + flags only; custom contracts isolated to platform_admin |
| 7 | SMS cost overrun on Growth plans | Margin erosion | PlanGuard SMS quotas; bundle top-ups; SM-C4 opt-out monitoring |
| 8 | Module scope creep (O–U) | MVP slip | Explicit §6.2 deferral; feature-flag rollout phases; investor narrative separates Year 1 vs roadmap |

---

## 8. Open Questions

1. **Module N specification** — Payroll/full accounting referenced in Mega plan and mobile features but lacks functional spec; confirm MVP boundary vs Module C budget features (partially resolved: budget in MVP, Module N post-MVP).
2. **Module S.1 social feed** — Free tier includes basic social; full Module S spec incomplete in source — define MVP "basic social" UX scope when flag enables.
3. **Custom domain overlap** — Mega/Diocese admin custom domain vs $10/mo white-label website add-on; clarify inclusion per plan.
4. **Giving capacity scoring pastoral boundaries** — Confirm whether individual drill-down ever appropriate for non-Finance roles beyond FR-91 defaults.
5. **Income estimate collection UX** — Tithe compliance requires member consent; design consent capture flow and storage encryption review.
6. **USSD short code provisioning** — Operator partnership and per-country regulatory approval timeline for FR-28.
7. **Background check local Ghana provider** — Sterling default; identify local adapter partner for cost and trust.
8. **Referral programme automation** — GHS 150 credit application rules and fraud prevention.
9. **Churned Tenant data deletion certificaton** — Provide deletion confirmation to churches for GDPR/DPA requests?
10. **addendum.md ownership** — Schedule architecture/API/schema documentation pass linked to this PRD version.
11. **Basic social + website + podcast on Free** — Engineering effort vs Free tier abuse; hosting cost caps.
12. **Diocese pricing custom contracts** — Minimum branch count and SLA penalties not standardized.

---

## 9. Assumptions Index

Every `[ASSUMPTION]` tagged in this document:

1. **§4.1 FR-7 / §6.1** — Engagement score opt-in per church; when disabled, scoring and related alerts suppressed.
2. **§4.3 FR-35 / Monetization** — 1% platform fee by default on Paystack subaccount transactions. **Confirmed by stakeholder.**
3. **§4.3 Module C header / §5** — Module N full accounting/payroll post-MVP; Module C budget/expense/reconciliation IS in MVP.
4. **§4.5 FR-47 / §5 / Platform** — iOS App Store launch Month 10 (3 months after Android Google Play Month 7).
5. **§4.6 FR-58, FR-59 / §5 / §6.1** — WhatsApp/Telegram Phase 2 (Months 4–5), not Month 3 web MVP.
6. **§4.12 FR-101 / Data Governance** — Data residency at launch: Africa region only; EU/US selectable Phase 5.
7. **§6.2 / §4.12 FR-98** — Modules O–U post-MVP feature-flag rollout per source doc §10.5.
8. **§4.11 FR-90 / Constraints** — Tithe compliance report opt-in per church; requires member consent for income estimate.
9. **§Monetization** — Subscription tier entitlements merged from both source tables (§12.2); Free includes website, podcast, basic social. **Confirmed by stakeholder.**
10. **§4.13 FR-107 / Monetization** — 30-day Growth plan trial at signup; auto-transitions to Free Forever if no payment. **Confirmed by stakeholder.**
11. **§2.3 UJ-1** — Trial grants full Growth entitlements during 30-day window. **Confirmed by stakeholder.**

---

*End of PRD. Technical architecture, API endpoints, database schema, and CI/CD: see `addendum.md` (deferred).*
