# OikoBase — Product Requirements Extract

**Source:** `docs/CHURCH MANAGEMENT SYSTEM (1).md` (v2.0, April 17, 2026)  
**Extract date:** 2026-06-20  
**Scope:** Product requirements only — architecture, tech stack, API, data model, CI/CD, and runbooks excluded.

---

## 1. Product Vision & Positioning

**OikoBase** (ChMS) means *the central database and foundation for the church household*.

- **Cloud-based, mobile-first, multi-tenant SaaS** for church operations.
- **Initially designed for Ghana and West Africa**, with explicit expandability to any country.
- Supports multiple currencies, payment gateways, tax regimes, and language preferences per church.
- Unifies member management, attendance, digital giving, events, pastoral care, groups, communications, volunteer/children's ministry, reporting, and admin into one **locally priced** platform.
- **Ghana beachhead:** ~71,000 churches; most still use paper registers, cash tithing, and no centralized records. Product meets churches on smartphones with trusted local payment methods.
- **Global expandability:** Same operational problems exist worldwide; platform is configurable rather than region-locked.
- **Delivery model (product):** Multi-tenant SaaS — each church gets an isolated workspace (data, config, branding, users) with self-serve signup, free tier, instant updates, and operator oversight via a platform console.

---

## 2. Problem Statement

- Member records kept in physical registers — no attendance tracking or targeted outreach.
- Tithe/offering records in handwritten ledgers — no transparency or analytics.
- Foreign ChMS platforms lack local payment methods (Paystack, M-Pesa, regional cards, etc.).
- No multi-gateway support — churches cannot offer members preferred giving channels.
- Multi-branch denominations lack a centralized cross-campus view.
- Youth lifecycle tracking differs by region; Western platforms do not adapt.
- Financial reporting for leadership is unavailable or requires manual compilation.

**Solution (product):** Configurable multi-tenant SaaS with pluggable payment providers and country-specific adaptations.

---

## 3. Target Users & Roles

### Target market segments

| Segment | Description | Typical size |
|---------|-------------|--------------|
| Small Community Churches | Neighbourhood / independent | 50–300 |
| Mid-Sized Assemblies | Multiple departments | 300–1,500 |
| Large Churches | Mega-churches, multiple services | 1,500–5,000 |
| Multi-Branch Denominations | National/international campuses | Variable |
| Diaspora Churches | Ghanaian/Nigerian/etc. abroad | Variable |

### Role definitions

| Role | Access scope |
|------|--------------|
| **Super Admin / Church Owner / IT** | Full access — all modules, settings, exports, user management |
| **Senior Pastor / Lead Pastor** | People, attendance, groups, follow-up, pastoral care, reports; no finance exports by default |
| **Associate Pastor / Elder** | Pastoral care, follow-up tasks, group oversight, attendance |
| **Finance Admin** | Giving, funds, statements, exports, payment logs, expense tracking |
| **Department Head** | Their department's members, attendance, events, group messaging |
| **Cell / Group Leader** | Group roster, group messaging, group attendance only |
| **Usher / Attendance Volunteer** | Attendance capture — check-in and QR scanning |
| **Children's Admin** | Check-in, child profiles, youth lifecycle tracking, pickup rules |
| **Comms Admin** | Email/SMS campaigns, templates, segments |
| **Administrative Secretary** | Member directory, event admin, general admin tasks |
| **Member (Mobile)** | Own profile, events, giving, prayer requests, sermon archive |
| **Platform Super Admin** | Operator dashboard; can impersonate any church admin (audit-logged) |

**Permission principles (product):** RBAC with optional per-module overrides; audit logging on sensitive operations; financial role separation (collectors cannot edit records); children's data requires elevated permissions and parental consent; all permissions enforced server-side.

---

## 4. Form Factors

| Surface | Primary users | Role |
|---------|---------------|------|
| **Admin web app** | Church staff, pastors, finance, admins | Dashboards, configuration, reporting, bulk operations |
| **Mobile app (iOS/Android)** | **Primary interface for members**; also leaders/admins | Check-in, giving, events, prayer, offline actions; leader tools for attendance, groups, follow-up |
| **Member self-service web portal** | Members | Profile updates, giving history/statements, RSVP, prayer requests, sermon archive, consent/data requests at `[church-slug].yoursystem.com/member` |
| **Public web pages** | Visitors, donors | Public campaign pages, digital bulletin, online membership application |

**Mobile design intent:** Lightweight on low-end Android; offline-first for check-in, prayer, RSVP, giving intent; biometric re-auth recommended.

---

## 5. Core Modules A–M (Capability Summary)

| Module | Purpose / key capabilities |
|--------|---------------------------|
| **A — People & Households** | Canonical member/visitor records; configurable lifecycle stages; households; membership application workflow; member self-service portal; engagement scoring (0–100); referral tracking; alumni/former member tracking |
| **B — Attendance** | Service/ministry attendance (headcount, admin check-in, mobile one-tap, QR); visitor management and conversion; dashboards and drop-off alerts; offline SMS check-in; pastoral appointment attendance |
| **C — Giving & Finance** | Multi-gateway digital giving (Paystack, Stripe, PayPal); funds/designations; donor records and statements; financial dashboards; reconciliation; capital campaigns; physical offering dual-entry workflow; mobile money/USSD; budget planning; bank reconciliation; petty cash; audit export |
| **D — Events & Registrations** | Event creation, RSVP, capacity/waitlist, custom registration fields, paid registrations, calendar, attendance reconciliation, announcements, sermon archive |
| **E — Small Groups & Cells** | Groups/ministries/departments; zonal structure (cells → zones → districts); rosters, meetings, group messaging, leader mobile tools, leader performance metrics |
| **F — Communications Hub** | Email, SMS (pluggable), WhatsApp Business, Telegram, push notifications; digital bulletin; polls/surveys; anonymous feedback with safeguarding escalation |
| **G — Pastoral Care & Follow-Up** | Visitor assimilation pipeline with automated sequences; ongoing pastoral assignments; welfare cases; marriage counselling tracking; structured bereavement workflow |
| **H — Multi-Branch & Denomination** | Denomination dashboard; branch isolation; cross-branch transfers; consolidated financial reporting *(Mega/Diocese plans)* |
| **I — Volunteer Management** | Profiles, skills, rotas, shift reminders, check-in, hours tracking; background check integration with expiry and assignment blocking for children's ministry |
| **J — Children's Ministry & Safe Check-in** | Guardian QR/PIN check-in/out; medical alerts; ratio enforcement; consent; incident reporting; youth transition bridge (→ Module T); parent portal; camp/retreat safeguarding |
| **K — Reporting & Dashboards** | Attendance, giving, comms, cell group, welfare dashboards; custom report builder; advanced analytics (YoY growth, retention, tithe compliance, engagement distribution) |
| **L — Admin & Security** | RBAC, audit logs, branding/settings, integrations, custom fields, feature flags; 2FA (optional/recommended/mandatory); SSO (Mega/Diocese); data residency selection at signup |
| **M — Data Import & Migration** | CSV/Excel import with column mapping, duplicate detection, historical giving/attendance import, validation reports; target full onboarding in <31 minutes |

---

## 6. Additional Modules O, P, R, S, T, U

| Module | Summary | v1 vs later (per doc) |
|--------|---------|----------------------|
| **O — Worship & Service Planning** | Service plan builder, song/hymn library, CCLI reporting, worship/tech team scheduling, sermon prep notes, presentation software export | **Later** — Growth plan; mobile leader features marked high priority; not in Phase 1–5 MVP roadmap |
| **P — Discipleship & LMS** | Courses, quizzes, certificates, Bible reading plans, digital resource library | **Later** — Community: 5 courses; Growth: full LMS; mobile member features high priority |
| **R — Facilities & Resource Management** | Room register, booking workflow, equipment inventory, vehicles/transport, maintenance requests | **Later** — Community plan includes facility booking; medium-priority mobile features |
| **S — Member Engagement & Social** | Opt-in enhanced directory, in-app DMs (safeguarding rules), live chat with pastoral team | **Later** — Free tier includes basic social feed; full social features post-MVP; Mega adds social media scheduling |
| **T — Youth Ministry** | Youth groups (13–25), attendance/engagement, events/retreats, discipleship tracks, parent communication | **Later** — Module J bridges children's→youth; dedicated Module T is post-core; mobile high priority |
| **U — Missions, Outreach & Partnerships** | Mission trips, outreach projects, partner directory, guest speakers, grant tracking | **Later** — Mega plan; missions module; low–medium mobile priority |

**Note:** **Module N** (payroll/full accounting) is referenced but not fully specified. Non-goals list full accounting/payroll as Phase 2+; Mega plan and $20/mo payroll add-on imply later delivery. Modules N–V roll out via phased feature flags (opt-in → default for new signups → integrated).

---

## 7. Goals, Non-Goals & Success Metrics (§1.7)

### Goals

- Reliable operational system with Africa-first payments and global adaptability.
- Repeatable self-serve onboarding (sign up → configure → go live in **<31 minutes**).
- Any church can configure payment methods, currency, and tax rules within **1 hour**.
- Controlled updates across all tenants via single deploy and feature flags.
- Zero cross-tenant data leakage incidents.

### Non-goals (explicitly out of scope)

- Full church accounting or payroll *(Phase 2+)*.
- Marketplace or app store model.
- On-premise deployment option.

### Success metrics

| Metric | Target |
|--------|--------|
| Onboarding time | <31 minutes end-to-end via self-serve wizard |
| Payment reliability | >99.5% of successful charges marked Paid within 1 minute of webhook |
| Messaging reliability | Queued email/SMS with retries; failure rate tracked per tenant |
| Upgrade reliability | Feature-flag canary and rollback without data loss |
| Security | Zero cross-tenant data access incidents |

---

## 8. User Journeys & Workflows

### Self-serve church onboarding

1. Admin registers (church name, country, currency, admin details).
2. Platform provisions tenant, subdomain, 30-day trial (free plan has no expiry).
3. Admin completes 8-step onboarding wizard (~31 min): branding → locale → gateways → SMS → email → lifecycle stages → CSV import → first service/attendance.

### Tenant lifecycle (church experience)

Trial (30 days) → Active → Suspended (7+ days overdue, read-only) → Churned (30-day export window) → Deleted (after 30 days churn).

### Visitor assimilation (Module G)

New visitor → automated follow-up tasks → optional sequence: Day 0 welcome SMS, Day 2 service invite, Day 7 cell group, Day 14 membership class.

### Bereavement support

Day 0 condolence → Day 1 family visit task → Day 3 funeral support → Day 7 post-funeral follow-up → Day 30 grief check-in; welfare disbursements linked to case.

### Membership application (Module A)

Online form → multi-step approval (Submitted → Under Review → Interview → Approved/Deferred) → automated notifications → approved creates/updates member record.

### Physical offering (Module C)

Dual-entry count sheet by two Finance Admins → discrepancy flagging → deposit confirmation → unified dashboard with digital giving.

### Budget approval (Module C)

Finance Admin proposes → Senior Pastor reviews → Board/Elders approve → locked for financial year.

### Children's check-in/out

Guardian QR/PIN match → teacher dashboard with medical alerts → parent push on check-in/out → incident reporting with restricted access.

### Youth transition (Module J → T)

Age threshold (default 13) → parent notification → youth leader intro → profile transfer with children's history archived.

---

## 9. Monetization / Pricing (Product Requirements)

### Subscription tiers

| Plan | Price (indicative) | Members | Key product entitlements |
|------|-------------------|---------|--------------------------|
| **Free Forever** | 0 | ≤50 | Directory, basic attendance, 1 admin, cash-only giving (no gateways), church website, podcast feed, basic social feed |
| **Community** | ~$10/mo / GHS 100 | 51–300 | + giving, events, email, cell groups, 1 gateway, LMS (5 courses), media library, facility booking |
| **Growth** | ~$25/mo / GHS 250 | 301–1,000 | + 3 gateways, mobile app, pastoral care, SMS, advanced reports, full LMS, service planning, budget-only accounting |
| **Mega** | ~$50/mo / GHS 500 | 1,001–5,000 | + multi-branch, full financials, sermon archive, priority support, full accounting + payroll, social scheduling, missions |
| **Diocese / Network** | $200+/mo | Unlimited | Full suite, white-label, denomination dashboard, dedicated account manager, SLA |

### Plan limits (product-enforced)

Members, admin users, payment gateways, SMS/month, storage, branches, API rate, denomination dashboard, white-label mobile — enforced server-side on every request (not UI-only).

### Transaction fees

- Primary revenue from subscriptions; no platform fee on top of gateway fees by default.
- Optional per-transaction model (~1%) for churches preferring zero monthly fee (custom contract).

### Additional revenue (product scope)

Payroll add-on ($20/mo), white-label website ($10/mo), setup/onboarding fee (waived for self-serve), SMS credit bundles, denomination white-label annual fee, annual financial report PDF, training sessions, custom app branding.

Annual billing: 2 months free (~10% discount).

---

## 10. Go-to-Market Highlights Affecting Product Scope

- **Ghana-first (months 1–6):** Perfect self-serve onboarding; Accra/Kumasi/Cape Coast/Takoradi outreach.
- **Free tier as acquisition engine:** Up to 50 members, no credit card; upgrade prompts when limits exceeded.
- **Denomination partnerships:** White-label deals (e.g., Assemblies of God Ghana) → hundreds of branch tenants from one contract; denomination dashboard and branch provisioning are product requirements.
- **Referral programme:** GHS 150 credit per referred church activating paid plan.
- **International expansion:** Nigeria/Kenya (months 7–12) — local SMS, NGN/KES; UK/US diaspora (months 13–18) — Stripe/PayPal, GDPR, 501(c)(3) receipts.
- **Product must support:** Self-serve 24/7 signup, zero-friction free tier, in-app upgrade, white-label branding, multi-branch denomination onboarding.

---

## 11. Competitive Differentiators

- Only ChMS with **pluggable payment gateways** (Paystack, Stripe, PayPal, extensible).
- **SMS-first** communication (Africa's Talking + adapter pattern for local providers).
- **Configurable youth lifecycle** — adapts to any region (not Western-default stages).
- **Low-end Android performance** — mobile-first for emerging markets.
- **Free tier** with self-serve signup — zero adoption barrier.
- **Denomination white-label** — scale hundreds of branches from one deal.
- **Multi-country ready** — currency, tax, language, compliance per church.
- **True multi-tenant SaaS** — instant platform updates for all churches.

*(Competitors cited: Planning Center, Breeze, Church Community Builder, Tithe.ly — all weak on Ghana/local payments.)*

---

## 12. Implementation Roadmap — Product Scope Only

### MVP / Year 1 phases (modules A–M focus)

| Phase | Timeline | Product deliverables |
|-------|----------|---------------------|
| **1 — Core platform** | Months 1–3 | Self-serve signup wizard, people, basic RBAC/audit, Paystack giving, admin web MVP |
| **2 — Gateways & comms** | Months 4–5 | Stripe/PayPal, SMS, WhatsApp, giving receipts, giving dashboard |
| **3 — Mobile app** | Months 6–7 | Member check-in (QR/tap), mobile giving, RSVP, push, prayer, sermon archive, Google Play launch |
| **4 — Groups & pastoral** | Months 8–9 | Cell groups (zonal), pastoral care, welfare, pledges; target 300 churches / 80+ paid |
| **5 — Multi-branch & intl** | Months 10–12 | Denomination dashboard, white-label, cross-branch transfer, country/currency/locale, GDPR/501(c)(3) options |

### Key milestones

- Month 3: Web MVP, 5 pilot churches (Accra).
- Month 5: Multi-gateway live; 20 pilots on paid plans.
- Month 7: Mobile app on Google Play; 200+ downloads.
- Month 9: First denomination white-label deal (50+ churches).
- Month 12: 80+ paying churches; Nigeria/Kenya expansion begins.
- Month 18: First UK/US diaspora church onboarded.

### Post-MVP modules

Modules O–U and N (payroll/accounting) roll out via feature-flag phases after core platform validation. Release calendar: no Sunday maintenance; feature freeze Nov–Dec (peak giving); major updates in January.

---

## 13. Internationalization Requirements (Product Behavior)

### Configurable per church

| Setting | Examples | Ghana default |
|---------|----------|---------------|
| Country | ISO 3166-1 alpha-2 | GH |
| Primary currency | GHS, NGN, USD, GBP, EUR | GHS |
| Date format | DD/MM/YYYY, MM/DD/YYYY, YYYY-MM-DD | DD/MM/YYYY |
| Language | English (extensible) | English |
| Tax regime | Ghana VAT, US tax-exempt, EU VAT, none | Ghana |
| SMS provider | Africa's Talking, Twilio, custom | Africa's Talking |
| Payment gateways | Paystack, Stripe, PayPal, custom | Paystack |
| Lifecycle stages | JSON array of labels | Crèche → … → Full Members |

### Multi-currency behavior

- Members see amounts in church primary currency.
- Cross-currency gateway transactions converted via daily exchange rate (configurable source or manual override).
- Reports show original and primary-currency equivalents.

### Regional compliance behavior

- **EU:** GDPR consent, export/delete workflows.
- **US:** 501(c)(3) donation statements, COPPA mode auto-enabled for US churches (parental consent under 13, data minimization, no marketing to under-13).
- **Nigeria:** Naira, Paystack, configurable receipts.
- **South Africa:** ZAR, local tax/receipt templates.
- **Ghana:** Data Protection Act 2012, welfare fund separation, tax-exempt tracking.

Translations stored as JSON per user preferred language; region-specific modules (e.g., GDPR tools) enabled via feature flags.

---

## 14. Compliance & Security — Product Requirements

### Safeguarding

- Children's data: elevated permissions, parental consent, restricted to Children's Admin; incident reports limited to Children's Admin + Senior Pastor.
- Parent portal: moderated teacher communication (no unmonitored parent–teacher chat).
- Anonymous feedback: safeguarding concerns auto-escalate to Children's Admin and Senior Pastor.
- Youth DMs disabled under 18; group chats require two vetted adult leaders.
- Background checks: pass/fail/expiry only stored; expired/failed blocks children's ministry scheduling.
- Camp/retreat/youth events: mandatory consent, ratio enforcement, medical forms, emergency contact verification, post-event debrief.

### Financial integrity

- Role separation: offering collectors cannot edit financial records.
- Dual-entry physical offering counts; dual approval for large transactions, payroll, journal entries.
- Immutable posted donations and confirmed records; corrections via reversing entries only.
- Welfare funds segregated from general giving.
- Bank reconciliation sign-off locks records; audit export package for leadership/board.

### Data portability & privacy

- Full data export on demand (CSV/JSON/PDF) during active or churned state; delivered within 24 hours; no fee; no data withheld.
- Members can request export/deletion via portal; admin-triggered deletion with 30-day grace period.
- Churned tenants: 30-day read-only retention with export access before permanent deletion.

### Authentication & access (product)

- 2FA available to all roles (TOTP, SMS OTP, email OTP); mandatory default for Finance Admin, Children's Admin, Super Admin.
- SSO via Google Workspace / Microsoft Entra (Mega/Diocese); JIT provisioning with admin role approval.
- Platform Super Admin impersonation: time-limited, audit-logged, MFA required.

### Free tier abuse controls (product-facing)

Email verification, reCAPTCHA on signup, strict rate limits, content moderation on public pages, automated suspension for spam behavior.

---

## 15. Open Questions & Ambiguities

1. **Module N undefined:** Payroll/full accounting referenced in mobile features, Module U, and Mega plan pricing but has no functional specification in the source doc; non-goals say Phase 2+ — scope boundary unclear vs Module C budget/expense features already specified.
2. **Conflicting subscription tables:** Section 12.2 has two plan tables with different feature lists (original vs "Updated Subscription Plans") — which is authoritative for v1?
3. **Platform transaction fee:** Module C mentions configurable platform fee split (e.g., 1% + Paystack) for Ghana; Section 12.3 says no platform fee on donations — product policy unresolved.
4. **Module S.1 missing:** Module S jumps from purpose to S.2 (enhanced directory); social feed/church website mentioned in Free tier but not fully specified in Module S.
5. **iOS app store:** Roadmap mentions Google Play only; iOS launch timing not stated.
6. **Trial vs free plan:** Signup starts 30-day trial on selected plan, then auto-transitions to Free — interaction with "Free Forever" limits and gateway restrictions needs clarification for upgrade UX.
7. **Custom domain:** Mega/Diocese get custom domains for admin; white-label website add-on ($10/mo) scope vs included denomination white-label overlaps.
8. **Tithe Compliance Report (K.7):** Requires estimated income — opt-in and privacy/consent model for members not specified.
9. **Giving Capacity Scoring:** Described as anonymised but methodology and pastoral use boundaries unclear.
10. **Modules O–U in MVP:** Mobile app lists many O/P/S/T/U features as high priority while Phase 1–5 roadmap ends at Module M scope — prioritisation for v1 mobile vs web not fully aligned.
11. **WhatsApp/Telegram:** Core for Ghana/West Africa but Phase 2 roadmap — confirm v1 comms channel minimum (email + SMS only?).
12. **Data residency:** Churches select region at signup (EU, US, Africa) — which regions are available at launch vs later?

---

*End of extract.*
