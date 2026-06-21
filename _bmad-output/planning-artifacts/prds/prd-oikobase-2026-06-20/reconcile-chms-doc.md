# Reconciliation: CHMS Source Document vs PRD

**Date:** 2026-06-20  
**Source:** `docs/CHURCH MANAGEMENT SYSTEM (1).md` (v2.0, April 17, 2026) — product sections only  
**Target:** `_bmad-output/planning-artifacts/prds/prd-oikobase-2026-06-20/prd.md`  
**Extract reference:** `extract-chms-doc.md`

---

## 1. Executive Summary

The PRD faithfully compresses the 3,700-line source specification into decision-ready modules A–M with globally numbered FRs, five user journeys, explicit MVP phasing, and indexed assumptions. **Core product scope aligns strongly:** multi-tenant SaaS, Ghana beachhead, pluggable gateways, dual-entry offerings, pastoral workflows, denomination dashboard, PlanGuard tiers, and the <31-minute onboarding target.

**One material policy conflict in the source is now resolved in the PRD:** Module C.1 describes a configurable platform fee (e.g., 1%) on Paystack subaccount settlements, while §12.3 stated no platform fee on donations. The PRD adopts **1% default platform fee on Paystack subaccount transactions** (FR-35), with Stripe/PayPal gateway-fees-only unless enterprise contract overrides — consistent with user confirmation and Module C.1 Ghana context.

Remaining gaps are mostly **underspecified entitlements** (Free-tier digital presence, YouTube Live), **one dropped analytics report**, and **qualitative positioning** (mobile-primary) softened by phased delivery. Architecture, API, schema, CI/CD, and runbooks are correctly excluded from the PRD per scope rules.

---

## 2. Confirmed Alignments

### 2.1 Vision & Problem

| Topic | Source | PRD | Status |
|-------|--------|-----|--------|
| Product name & meaning (OikoBase / oikos) | §1.1 | §1 Vision | ✅ Aligned |
| Ghana beachhead (~71,000 churches, paper/cash ops) | §1.1–1.2 | §1, Why Now | ✅ Aligned |
| Global expandability via configuration | §1.1, §16 | §1, Compliance table | ✅ Aligned |
| Multi-tenant SaaS delivery model | §1.4 (product aspects) | §1, Glossary Tenant | ✅ Aligned |
| Pluggable Paystack / Stripe / PayPal | Module C.1 | FR-19, FR-20 | ✅ Aligned |

### 2.2 Users, Roles & Journeys

| Topic | Source | PRD | Status |
|-------|--------|-----|--------|
| Role definitions (13 roles) | §2.1 | §2.2 Non-Users implies same RBAC | ✅ Aligned |
| RBAC + server-side enforcement | §2.2 | FR-93 | ✅ Aligned |
| Self-serve onboarding wizard (8 steps, ~31 min) | §1.4.5 | UJ-1, FR-106, FR-107, SM-1 | ✅ Aligned |
| 30-day trial → Free Forever fallback | §1.4.5, §1.4.8 | FR-107, Monetization | ✅ Aligned [ASSUMPTION] |
| MoMo giving journey | Module C | UJ-2 | ✅ Aligned |
| Dual-entry physical offering | Module C.8 | UJ-3, FR-27 | ✅ Aligned |
| Cell leader at-risk follow-up | Modules A, E, G | UJ-4 | ✅ Aligned |
| Denomination 50-branch provisioning | Module H, §13.3 | UJ-5, FR-67–FR-71 | ✅ Aligned |

### 2.3 Core Modules A–M

All thirteen MVP modules from source §3 are represented in PRD §4 with equivalent functional coverage:

- **Module A:** Person profile, lifecycle stages, households, membership workflow, portal, engagement score, referral, alumni — FR-1–FR-10 ✅
- **Module B:** Attendance capture methods, visitors, SMS check-in, QR, headcount, offline queue — FR-11–FR-18 ✅
- **Module C:** Gateways, donations, funds, physical offering, USSD, budget, bank recon, petty cash, audit export — FR-19–FR-35 ✅
- **Module D:** Events, RSVP, paid registration, sermon archive — FR-36–FR-42 ✅
- **Module E:** Groups, zonal hierarchy, leader tools, metrics — FR-43–FR-49 ✅
- **Module F:** Email, SMS, push, bulletin, polls, anonymous feedback; WhatsApp/Telegram Phase 2 — FR-50–FR-59 ✅
- **Module G:** Visitor pipeline, pastoral assignments, welfare, bereavement, marriage counselling — FR-60–FR-66 ✅
- **Module H:** Branch provisioning, isolation, transfers, consolidated reporting — FR-67–FR-71 ✅
- **Module I:** Volunteer profiles, rotas, background checks — FR-72–FR-77 ✅
- **Module J:** Safe check-in, ratios, consent, incidents, youth bridge — FR-78–FR-85 ✅
- **Module K:** Dashboards, custom report builder, YoY, retention, tithe compliance, giving capacity — FR-86–FR-92 ✅
- **Module L:** RBAC, audit, branding, integrations, 2FA, SSO, data residency, impersonation — FR-93–FR-102 ✅
- **Module M:** CSV import, duplicate merge, historical import — FR-103–FR-107 ✅

### 2.4 Monetization & Plans

| Topic | Source | PRD | Status |
|-------|--------|-----|--------|
| Five tiers (Free → Diocese) with member/admin limits | §12.2 | Monetization table | ✅ Aligned |
| PlanGuard server-side enforcement | §1.4.7, §12.2 | Glossary, Monetization | ✅ Aligned |
| Merged plan tables (Free website/podcast/social; Community LMS/facilities) | §12.2 Updated table | Monetization [ASSUMPTION] | ✅ Aligned (assumption documented) |
| Payroll add-on $20/mo | §12.2 Updated, §12.4 | §6.2 Out of Scope | ✅ Aligned (post-MVP) |
| Referral credit GHS 150 | §13.1 | Monetization Additional revenue | ✅ Aligned |
| Annual billing 2 months free | §12.1 | Monetization | ✅ Aligned |
| **1% platform fee on Paystack** | Module C.1 (conflicts §12.3) | FR-35, Monetization | ✅ **Resolved** — user confirmed; PRD supersedes §12.3 |

### 2.5 MVP Phasing & Deferred Modules

| Topic | Source | PRD | Status |
|-------|--------|-----|--------|
| Phase 1–5 roadmap (Months 1–12) | §15 | §6.1 | ✅ Aligned |
| Modules O–U post-MVP via feature flags | §10.5, Modules O–U | §6.2, FR-98 | ✅ Aligned |
| Module N (full accounting/payroll) post-MVP | §1.7.2, Mega plan | §5 Non-Goals, §6.2 | ✅ Aligned — budget in Module C IS MVP |
| WhatsApp/Telegram not Month 3 | §15 Phase 2 | FR-58, FR-59 [ASSUMPTION] | ✅ Aligned |
| Success metrics (>99.5% payment, zero leakage, <31 min onboarding) | §1.7.3 | §7 SM-1, SM-2, SM-5 | ✅ Aligned |

### 2.6 Compliance, Safeguarding & NFRs

| Topic | Source | PRD | Status |
|-------|--------|-----|--------|
| Welfare fund segregation | Module C, G | FR-22, FR-66 | ✅ Aligned |
| Children's safeguarding, ratio, incident access | Module J | FR-78–FR-85, Constraints | ✅ Aligned |
| Dual-entry offerings, collector role separation | Module C.8, §8.5 | FR-27, FR-33, FR-34 | ✅ Aligned |
| GDPR / 501(c)(3) / COPPA behaviors | §8.4, §16.3 | Compliance table | ✅ Aligned (Phase 5 for EU residency) |
| Ghana e-Levy cancellation context | Module C.1 | Why Now | ✅ Aligned |
| Tenant lifecycle (Trial → Suspended → Churned → Deleted) | §1.4.8 | Monetization, Operational Requirements | ✅ Aligned |

---

## 3. Gaps — Most Important (PRD Missing or Under-Specified)

### Gap 1: Free-Tier Digital Presence (Website, Podcast, Basic Social) — No Functional Spec

**Source:** §12.2 Updated Subscription Plans assigns **church website, podcast feed, and basic social feed** to Free Forever. Module S jumps from purpose to S.2 (enhanced directory); **S.1 is absent**. Mobile §4.7 lists church social feed (Module S) as High priority.

**PRD:** Monetization table and [ASSUMPTION] merge both plan tables, listing Free entitlements. Open Questions #2 and #11 flag undefined UX scope. **No FR covers website builder, podcast RSS, or basic social feed.**

**Impact:** High — Free tier is the acquisition engine (§13.2). Shipping entitlements without FRs risks scope creep or silent omission.

**Recommendation:** Add lightweight FRs or a Module S.1 stub defining MVP "basic" vs post-MVP "full social" before Phase 1 marketing commits.

---

### Gap 2: Demographic Breakdown Report (Module K.7)

**Source:** Module K.7 Advanced Analytics includes **Demographic Breakdown** — distribution by age bands, gender, occupation, marital status.

**PRD:** FR-88–FR-92 cover YoY, retention, tithe compliance, giving capacity, referral/engagement distribution. **Demographic breakdown is omitted.**

**Impact:** Medium — useful for leadership dashboards; data likely exists on Person Profile (FR-1). Easy to add as FR extension.

**Recommendation:** Add FR-93+ or extend FR-86 standard dashboards with demographic segmentation export.

---

### Gap 3: YouTube Live Embed (Growth Plan Entitlement)

**Source:** §12.2 Updated table — Growth plan adds **YouTube Live embed** (alongside full LMS, service planning).

**PRD:** Growth entitlements list full LMS and service planning (when flags on) but **do not mention YouTube Live embed**.

**Impact:** Low–Medium — may be Events/Communications surface feature or public website widget; unclear if intentional drop or oversight.

**Recommendation:** Confirm with product owner: add to Growth entitlements + FR (e.g., public events page embed) or explicitly defer to Module S website.

---

### Gap 4: Routine Annual Financial Report PDF vs Audit Export

**Source:** Module C.4 — **Annual financial report (auto-generated PDF)** structured for local tax filing, configurable per country. §12.4 also monetizes **Annual Financial Report PDF at GHS 200/church** as a revenue stream (December sales).

**PRD:** FR-23 covers monthly income vs expenditure PDF; FR-32 covers on-demand **audit export package** (trial balance, ledger, webhook logs). **Neither captures the routine annual leadership/board PDF** distinct from audit export or the optional paid product.

**Impact:** Medium — churches expect year-end stewardship reports; conflating with FR-32 audit package may over-engineer a simpler deliverable.

**Recommendation:** Add FR for scheduled annual leadership report generation; decide if GHS 200 product remains or is included in Growth+.

---

### Gap 5: Engagement Scoring — Opt-In Assumption Not in Source

**Source:** Module A.7 specifies engagement score with **default weight table** (attendance 30%, giving 20%, etc.), nightly recalculation, tier alerts — presented as **always available** when configured per church weights.

**PRD:** FR-7 adds **[ASSUMPTION: engagement score opt-in per church]** — when disabled, scores hidden and pastoral alerts suppressed.

**Impact:** Medium — product behavior change. Source pastoral alerts (Module B.3, A.7) assume scoring exists; PRD correctly adds privacy counter-metric SM-C3 but **drops the default weight specification** useful for acceptance criteria.

**Recommendation:** Keep opt-in if confirmed by user; restore default weights in FR-7 consequences for testability.

---

## 4. Qualitative Ideas Dropped or Softened

These are product-adjacent concepts present in the source that the PRD omits, defers, or reframes — not necessarily errors, but worth tracking.

| Idea | Source | PRD Treatment |
|------|--------|---------------|
| **Mobile app as PRIMARY member interface** | §4.1 — "PRIMARY interface… most members will never use web" | Web portal Phase 1; Android Month 7 — mobile deferred without retaining primary-interface principle in Platform & Surfaces |
| **WhatsApp as "Core Channel for Ghana"** | Module F.5 — primary for reminders, prayer, RSVP | Phase 2 Months 4–5 [ASSUMPTION]; MVP comms = email + SMS + push |
| **Engagement score default weights** | Module A.7 weight table (30/20/15/10/10/10/5) | FR-7 mentions configurable weights but no defaults |
| **ISO 27001 compliance roadmap controls** | Module L.8 — asset register, annual pen test, etc. | Not in PRD (ops/compliance program, not product FR) |
| **Additional revenue products** | §12.4 — annual report PDF (GHS 200), on-site training (GHS 300), custom app branding (GHS 500) | PRD lists payroll add-on, white-label website, SMS bundles; **drops training/branding/annual PDF products** |
| **Free tier abuse controls** | Extract §14 / source security sections — reCAPTCHA, rate limits, content moderation, spam suspension | UJ-1 mentions reCAPTCHA; **no dedicated FR or Constraints section for abuse controls** |
| **Feature-flag rollout Phase B survey** | §10.5 — early adopter in-app survey on opt-in | PRD references phases A–D summary only |
| **GTM channel detail** | §13.1 — Joy FM, Adom FM, conference booths, pastoral seminars | Not in PRD (appropriate for GTM doc, not PRD) |
| **Year 1 revenue projection** | §12.5 — GHS 216K annual estimate | Not in PRD (appropriate for business plan) |
| **Spiritual milestones enumeration** | Module A.1 — salvation, water baptism, Holy Spirit baptism, ordination | FR-1 mentions "spiritual milestones" generically |
| **In-app referral badges** | Module A.8 — badges plus certificates | FR-8 certificates only; badges not specified |
| **Data residency EU/US at signup** | Module L.7 — church selects region at signup | PRD limits to **Africa at launch**; EU/US Phase 5 [ASSUMPTION] — intentional scope cut |
| **On-premise deployment option** | Module L.7 — "even on-premise bare metal" | PRD §5 Non-Goals — SaaS only ✅ correct exclusion |

---

## 5. Items Correctly Deferred to `addendum.md`

The PRD §0 and §5 Non-Goals explicitly defer technical depth. The following source content is **appropriately excluded** from the PRD:

| Source Section | Content | PRD Handling |
|----------------|---------|--------------|
| §1.4.3–1.4.4, 1.4.6, 1.4.11 | RLS pool architecture, tenant resolution, Stage 1/2 infra, security architecture | Deferred to addendum |
| §1.4.6 | Infrastructure cost ($40–80/mo), Nginx/Caddy, single-server launch | Deferred to addendum |
| §5 System Architecture | NestJS, React, PostgreSQL, Redis/BullMQ stack | Deferred to addendum |
| §6 Data Model | All domain schemas (People, Giving, Worship, LMS, etc.) | Deferred to addendum |
| §7 API Design | Endpoint groups, webhook contracts, tenant context | Deferred to addendum |
| §8.2–8.3 | Technical controls, defence-in-depth implementation | Partial NFRs in PRD; detail in addendum |
| §9 Platform Operations Runbooks | CI/CD, migrations, backup/DR, monitoring | Deferred to addendum |
| §10.1–10.4, 10.5 (partial) | Versioning, canary deploy mechanics, church calendar freeze policy | Release policy summarized in PRD §Operational Requirements; deploy mechanics in addendum |
| §11.1–11.2 | Logging field-level requirements, health check endpoint | Observability NFR summary only |
| §11.4 | Support playbooks | Support tiers in PRD; playbooks in addendum |
| Appendix A–C | Infrastructure quick reference, gateway integration, Ghana stats | Deferred to addendum |
| Module C.1 | Database schema note (pledged_amount / settled_amount) | Captured as FR-20 consequences; schema in addendum |
| §4.6 | SQLite + SQLCipher offline implementation | FR-16 behavior specified; implementation in addendum |
| Module L.7 | Dynamic multi-region DB routing implementation | FR-101 product behavior; routing implementation in addendum |

**Note:** Module L.8 ISO 27001 and L.7 on-premise deployment are product-adjacent; PRD correctly excludes on-premise as non-goal while ISO program belongs in addendum/ops docs.

---

## 6. Policy Resolutions (Source Conflicts → PRD Decision)

| Conflict | Source Positions | PRD Resolution |
|----------|------------------|----------------|
| **Platform transaction fee** | C.1: configurable ~1% + Paystack fee on settlement; §12.3: no platform fee, subscription-only revenue | **1% default on Paystack subaccounts** (FR-35); Stripe/PayPal gateway fees only — **user confirmed** |
| **Dual subscription plan tables** | §12.2 original vs Updated with different Free/Growth features | Merged via [ASSUMPTION] — documented in §9 Assumptions Index #9 |
| **Module N scope** | Referenced in Mega plan, mobile §4.8, non-goals Phase 2+; no functional spec | Budget/expense/reconciliation in Module C MVP; Module N post-MVP — Open Q #1 partially resolved |
| **WhatsApp timing** | F.5 "Core Channel" vs §15 Phase 2 | Phase 2 Months 4–5 [ASSUMPTION] — explicit in PRD |
| **iOS launch** | Roadmap mentions Google Play only | Month 10 [ASSUMPTION] — 3 months after Android |
| **Trial entitlements** | §1.4.5 "30-day trial on selected plan" vs Free Forever limits | Full Growth entitlements during trial [ASSUMPTION] — UJ-1 |

---

## 7. PRD Enhancements Beyond Source (Intentional Additions)

These PRD elements add clarity not explicit in source product sections:

- **Globally numbered FRs** with testable consequences — improves traceability to epics/stories
- **Five narrative user journeys (UJ-1–UJ-5)** with edge cases — operationalizes source workflows
- **Glossary (§3)** — anchors vocabulary for downstream docs
- **Counter-metrics (SM-C1–SM-C4)** — balances growth/SMS/scoring optimization risks
- **Assumptions Index (§9)** — makes implicit decisions auditable
- **Open Questions (§8)** — surfaces unresolved items for next PRD pass
- **Explicit 1% Paystack platform fee (FR-35)** — resolves source §12.3 ambiguity

---

## 8. Recommended Next Actions

1. **Define Module S.1 MVP scope** — website, podcast RSS, basic social feed FRs or defer from Free tier marketing until specified.
2. **Add Demographic Breakdown** to Module K FRs or confirm intentional deferral.
3. **Clarify YouTube Live embed** — Growth entitlement yes/no.
4. **Split annual leadership PDF from audit export** — FR + monetization decision on GHS 200 product.
5. **Confirm engagement score opt-in** — if yes, document default weights in FR-7; if no, remove assumption.
6. **Schedule `addendum.md` pass** — architecture, API, schema linked to FR numbers (Open Q #10).

---

*End of reconciliation.*
