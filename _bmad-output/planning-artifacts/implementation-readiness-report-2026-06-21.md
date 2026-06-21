---
stepsCompleted: [1, 2, 3, 4, 5, 6]
documentsIncluded:
  prd:
    - prds/prd-oikobase-2026-06-20/prd.md
    - prds/prd-oikobase-2026-06-20/addendum.md
  architecture:
    - architecture.md
  epics:
    - epics.md
  ux:
    - ux-designs/ux-oikobase-2026-06-20/DESIGN.md
    - ux-designs/ux-oikobase-2026-06-20/EXPERIENCE.md
assessor: Implementation Readiness Workflow
assessmentDate: 2026-06-21
---

# Implementation Readiness Assessment Report

**Date:** 2026-06-21  
**Project:** oikobase  
**Assessor:** Implementation Readiness Workflow

---

## Document Discovery

### Confirmed Document Set

| Type | Canonical Source | Format |
|------|------------------|--------|
| PRD | `prds/prd-oikobase-2026-06-20/` | Folder (`prd.md` + `addendum.md`) |
| Architecture | `architecture.md` | Whole document (36 KB, 2026-06-20) |
| Epics & Stories | `epics.md` | Whole document (106 KB, 2026-06-21) |
| UX Design | `ux-designs/ux-oikobase-2026-06-20/` | Folder (`DESIGN.md` + `EXPERIENCE.md`) |

### Supporting Artifacts (not primary assessment inputs)

- PRD folder: `extract-chms-doc.md`, `reconcile-chms-doc.md`, `review-rubric.md`, `.decision-log.md`
- UX folder: `reconcile-prd.md`, `reconcile-chms-doc.md`, `review-accessibility.md`, `review-rubric.md`, `validation-report.md`, `.decision-log.md`
- Source material: `docs/CHURCH MANAGEMENT SYSTEM (1).md`

### Discovery Issues

- **Duplicates:** None (no whole + sharded conflict for any document type)
- **Missing required types:** None
- **Notes:** `project-context.md` not found in repo; `addendum.md` is a stub deferring technical depth to architecture pass

---

## PRD Analysis

### Functional Requirements

The PRD defines **107 globally numbered FRs** (FR-1 through FR-107) across Modules A–M, each with testable consequences. Full text lives in `prds/prd-oikobase-2026-06-20/prd.md`.

| Module | FR Range | Count |
|--------|----------|-------|
| A — People & Households | FR-1 – FR-10 | 10 |
| B — Attendance | FR-11 – FR-18 | 8 |
| C — Giving & Finance | FR-19 – FR-35 | 17 |
| D — Events & Registrations | FR-36 – FR-42 | 7 |
| E — Small Groups & Cell Groups | FR-43 – FR-49 | 7 |
| F — Communications Hub | FR-50 – FR-59 | 10 |
| G — Pastoral Care & Follow-Up | FR-60 – FR-66 | 7 |
| H — Multi-Branch & Denomination | FR-67 – FR-71 | 5 |
| I — Volunteer Management | FR-72 – FR-77 | 6 |
| J — Children's Ministry & Safe Check-in | FR-78 – FR-85 | 8 |
| K — Reporting & Dashboards | FR-86 – FR-92 | 7 |
| L — Admin & Security | FR-93 – FR-102 | 10 |
| M — Data Import & Migration | FR-103 – FR-107 | 5 |
| **Total** | | **107** |

**Representative FR summaries (all 107 extracted and inventoried in epics.md Requirements Inventory):**

- **FR-1:** Person Profile Management — CRUD for Person Profiles with contact, milestones, departments, consent, timeline.
- **FR-20:** Digital Donation Flow — pledged/settled amounts after webhook with gateway and platform fee deduction.
- **FR-27:** Physical Offering Dual-Entry Workflow — two Finance Admins enter denomination breakdown; discrepancy flagging.
- **FR-70:** Branch Data Isolation Enforcement — branch-scoped queries server-side; cross-branch ID returns 404.
- **FR-107:** Self-Serve Tenant Provisioning — signup creates Tenant, subdomain, 30-day Growth trial, reCAPTCHA.

### Non-Functional Requirements

PRD **Cross-Cutting NFRs** (§Cross-Cutting NFRs):

- **NFR-Performance:** Admin dashboard primary views load <3s on 4G; API p95 <500ms excluding reports; report generation async with progress indicator.
- **NFR-Availability:** 99.9% monthly uptime excluding Tuesday 2–4 AM maintenance; never Sunday maintenance.
- **NFR-Scalability:** 500 Tenants Year 1 without architecture change; horizontal worker scaling for imports and messaging.
- **NFR-Security:** Encryption at rest (credentials, bank accounts, pastoral notes); TLS 1.2+; RBAC + Tenant isolation on every query.
- **NFR-Reliability:** Message and payment job queues with retry and dead-letter; idempotent webhooks.
- **NFR-Accessibility:** Admin web WCAG 2.1 AA target for core flows; mobile supports system font scaling.
- **NFR-Observability:** Structured logs with PII redaction; audit retention 7 years; health check endpoint.
- **NFR-Localization:** English MVP; JSON translation files extensible Phase 5+.

**Success Metrics (operational NFRs):** SM-1 (onboarding <31 min), SM-2 (>99.5% payments Paid within 1 min), SM-5 (zero cross-tenant leakage), SM-10 (export within 24 hours), plus SM-3, SM-4, SM-6–SM-9 and counter-metrics SM-C1–SM-C4.

Epics document expands these into **NFR-1 through NFR-18** with architecture traceability.

### Additional Requirements

- **Constraints & Guardrails:** Safety (children's data, ratio enforcement, background check blocking), Privacy (export/deletion 30-day grace, opt-in tithe compliance), Financial Integrity (dual-entry, welfare segregation, immutable posted records).
- **Compliance:** Ghana DPA, GDPR Phase 5, US 501(c)(3), COPPA mode for US churches — per-tenant country configuration.
- **Data Governance:** Classification tiers, Africa residency at launch, 7-year audit retention, 24-hour export SLA.
- **Operational:** Support tiers by plan, no Sunday maintenance, tenant lifecycle (trial → active → suspended → churned → deleted).
- **Monetization:** Free/Community/Growth/Mega/Diocese plans, PlanGuard enforcement, 1% Paystack platform fee.
- **PRD addendum gaps (no dedicated FRs yet):** Free-tier website, podcast feed, basic social feed; demographic breakdown report; YouTube Live embed; routine annual financial leadership PDF; engagement score default weight table.

### PRD Completeness Assessment

The PRD is **decision-ready and comprehensive** for product scope: 107 numbered FRs with testable consequences, five user journeys, glossary, MVP phasing (Phases 1–5), success metrics, and explicit non-goals. **Gaps:** `addendum.md` is a stub; 12 open questions remain (§8); entitled Free-tier features lack FRs; Modules O–U intentionally deferred.

---

## Epic Coverage Validation

### Epic FR Coverage Extracted

`epics.md` contains a complete **FR Coverage Map** assigning all 107 FRs to Epics 1–12:

| Epic | Theme | FR Count |
|------|-------|----------|
| Epic 1 | Church Sign-Up & Guided Launch | 13 (FR-93–107, FR-102) |
| Epic 2 | People, Households & Member Directory | 10 (FR-1–10) |
| Epic 3 | Service Attendance & Visitor Engagement | 7 (FR-11–15, FR-17–18) |
| Epic 4 | Digital & Physical Giving | 17 (FR-19–35) |
| Epic 5 | Events, Registrations & Sermon Archive | 7 (FR-36–42) |
| Epic 6 | Small Groups & Cell Ministry | 7 (FR-43–49) |
| Epic 7 | Church Communications Hub | 10 (FR-50–59) |
| Epic 8 | Pastoral Care & Welfare | 7 (FR-60–66) |
| Epic 9 | Volunteer Scheduling & Safeguarding Checks | 6 (FR-72–77) |
| Epic 10 | Children's Ministry Safe Check-In | 8 (FR-78–85) |
| Epic 11 | Insights, Dashboards & Custom Reports | 7 (FR-86–92) |
| Epic 12 | Denomination Scale & Member Mobile | 9 (FR-16, FR-67–71, FR-100–101) |

**Note:** FR-16 (offline mobile queue) and FR-47 mobile surface intentionally deferred to Epic 12 (Phase 3 mobile).

### FR Coverage Analysis

| Status | Count |
|--------|-------|
| Total PRD FRs | 107 |
| FRs mapped in epics | 107 |
| Missing FR coverage | 0 |
| **Coverage percentage** | **100%** |

### Missing FR Coverage

**None.** Every PRD FR (FR-1 through FR-107) has an epic assignment and corresponding user stories (107 stories total).

**Tracked product gaps without FRs (not coverage failures):** Free-tier website/podcast/social, demographic breakdown report — documented in PRD addendum and epics Additional Requirements.

---

## UX Alignment Assessment

### UX Document Status

**Found.** Primary UX artifacts:

- `ux-designs/ux-oikobase-2026-06-20/DESIGN.md` — design tokens, component contracts, accessibility patterns
- `ux-designs/ux-oikobase-2026-06-20/EXPERIENCE.md` — IA, user flows, voice and tone
- Supporting: `review-accessibility.md`, `validation-report.md`, `reconcile-prd.md`

### UX ↔ PRD Alignment

| Area | Status |
|------|--------|
| User journeys UJ-1–UJ-5 | ✓ Adopted per `reconcile-prd.md` |
| 31-minute onboarding (SM-1) | ✓ Wizard timer/checklist in UX-DR7 |
| Dual-entry offering (FR-27) | ✓ UX-DR11 with reconciliation match/discrepancy components |
| PlanGuard gating | ✓ UX-DR6, UX-DR25 — never silent disable |
| Safe Check-in safeguarding | ✓ UX-DR9, UX-DR27 ratio violation alerts |
| Fee transparency on receipts | ✓ UX-DR20 — pledged, gateway fee, 1% platform fee, net |
| Engagement score opt-in | ✓ UX-DR21 — badge hidden when disabled |
| WhatsApp/Telegram MVP | ✓ Correctly deferred to Phase 2 per PRD |

**UX requirements not in PRD FRs:** UX-DR1–UX-DR30 captured in epics as UX Design Requirements with story-level traceability — appropriate extension of PRD into implementation.

### UX ↔ Architecture Alignment

| UX Requirement | Architecture Support |
|----------------|---------------------|
| WCAG 2.1 AA admin flows | ✓ shadcn/ui, server-side contrast validation on branding save |
| Offline mobile queue | ✓ Expo SQLite + SQLCipher, sync on reconnect |
| Tenant theming via CSS variables | ✓ Church Settings API injection |
| Giving keypad accessibility | ✓ aria-live, 44px touch targets in DESIGN.md |
| 404 not 403 cross-branch | ✓ TenantMiddleware + RLS pattern in architecture |
| Async report generation | ✓ BullMQ workers with progress |

### Alignment Issues

1. **UX-DR28:** Dark mode semantic token pairs incomplete in DESIGN.md — architecture notes dark mode epic blocked until tokens complete.
2. **Free-tier website/podcast/social:** Entitled in monetization table but no PRD FRs or UX flows defined — UX cannot align to undefined scope.

### Warnings

- Platform brand palette marked `[ASSUMPTION]` in DESIGN.md — not a blocker but should be confirmed before marketing surfaces ship.
- iOS parity deferred to Month 10 — UX mobile specs should flag Android-first for Phase 3.

---

## Epic Quality Review

### Best Practices Compliance Summary

| Epic | User Value | Independence | Story Sizing | Forward Deps | FR Traceability |
|------|------------|--------------|--------------|--------------|-----------------|
| Epic 1 | ✓ Pastor onboarding | ✓ Foundation epic | ✓ 12 stories | Sequential OK | ✓ |
| Epic 2 | ✓ Staff manage people | ✓ Uses Epic 1 | ✓ 10 stories | None found | ✓ |
| Epic 3 | ✓ Ushers capture attendance | ✓ Uses 1–2 | ✓ 7 stories | None found | ✓ |
| Epic 4 | ✓ Giving workflows | ✓ Uses 1–2 | ✓ 16 stories | None found | ✓ |
| Epic 5 | ✓ Events | ✓ Uses 1–2, 4 for paid | ✓ 7 stories | 5.3→5.4 within epic OK | ✓ |
| Epic 6 | ✓ Cell ministry | ✓ Uses 1–2 | ✓ 6 stories | FR-47 mobile in Epic 12 noted | ✓ |
| Epic 7 | ✓ Comms | ✓ Uses 1–2 | ✓ 10 stories | Phase 2 for FR-58/59 OK | ✓ |
| Epic 8 | ✓ Pastoral care | ✓ Uses 1–3 | ✓ 7 stories | None found | ✓ |
| Epic 9 | ✓ Volunteers | ✓ Uses 1–2, 5 | ✓ 6 stories | None found | ✓ |
| Epic 10 | ✓ Safe check-in | ✓ Uses 1–2 | ✓ 8 stories | None found | ✓ |
| Epic 11 | ✓ Dashboards | ✓ Uses prior epics data | ✓ 7 stories | Backward deps OK | ✓ |
| Epic 12 | ✓ Denomination + mobile | Mixed personas | ✓ 11 stories | Phase 5 items OK | ✓ |

### Critical Violations

**None.** No forward epic dependencies (Epic N requiring Epic N+1). No epic-sized stories without acceptance criteria.

### Major Issues

1. **Story 1.1 developer persona:** "As a **developer**" for monorepo scaffold — technical story at Epic 1 start. **Mitigation:** Required by architecture starter template; acceptable for greenfield but should remain Epic 1 Story 1 only; subsequent stories are user-facing.

2. **Epic 1 mixes platform infrastructure with pastor onboarding:** Stories 1.2–1.3 (RLS, JWT) are platform-enabling rather than pastor-visible. **Mitigation:** Epic 1 user outcome (31-minute launch) still holds; consider labeling as "enabling stories" in sprint planning.

3. **Epic 12 scope breadth:** Combines denomination HQ workflows (FR-67–71, FR-100–101) with member mobile app (FR-16, FR-47 mobile). Two distinct user personas in one epic — risk of sprint confusion.

4. **PRD open questions unresolved:** 12 items in PRD §8 (Module N boundary, basic social scope, USSD provisioning, etc.) may cause story rework if decided mid-implementation.

### Minor Concerns

- Story count (107) aligns 1:1 with FR count — good traceability but some stories are large (e.g., Story 4.3 webhook pipeline spans multiple concerns).
- Acceptance criteria consistently use Given/When/Then — strong BDD structure throughout sampled stories.
- Historical giving import (FR-105) in Epic 1 before Epic 4 giving module exists — data model dependency acceptable if import creates read-only stub records.

### Recommendations

1. Split Epic 12 into **Epic 12a (Member Mobile)** and **Epic 12b (Denomination Scale)** before sprint planning.
2. Resolve PRD §8 open questions **1, 2, 6** before Phase 1 sprint 1 (MVP scope ambiguity).
3. Promote Free-tier website/podcast/social to FRs or explicitly defer from Free plan marketing until scoped.
4. Complete UX-DR28 dark mode tokens before any dark mode story enters backlog.

---

## Summary and Recommendations

### Overall Readiness Status

**READY FOR PHASE 1 IMPLEMENTATION** — Executive decisions recorded 2026-06-21 in `scope-decisions-2026-06-21.md`. FR traceability remains 100%; sprint-status.yaml generated.

### Critical Issues Requiring Immediate Action

**Resolved (2026-06-21):**

1. ~~Free-tier website/podcast/social~~ → Deferred Post-MVP (D-1); removed from Phase 1 plan table
2. ~~Dark mode UX-DR28~~ → Deferred Post-MVP (D-2); Phase 1 light mode only
3. ~~Epic 12 split~~ → Kept combined; sprint sequencing in sprint-status.yaml (D-3)
4. ~~PRD open questions blocking foundation~~ → Living documents; do not block Epic 1.1–1.3 (D-4)

**Remaining (non-blocking):** PRD §8 open questions evolve in parallel; addendum stub; demographic breakdown and other addendum gaps without FRs.

### Recommended Next Steps

1. Run a **PRD v1.1 micro-pass** to add FRs for Free-tier entitled features or remove them from the plan table until post-MVP.
2. **Split Epic 12** or add explicit sprint boundaries between mobile member app and denomination HQ workstreams.
3. **Close PRD open questions 1–6** with stakeholder decisions documented in `addendum.md` or PRD addendum sections.
4. Proceed to **Epic 1 Story 1.1** (monorepo scaffold) once open question #1 (Module N vs Module C boundary) is confirmed — architecture doc already sufficient for technical start.

### Final Note

This assessment identified **8 issues** across **4 categories** (PRD completeness, epic structure, UX gaps, open decisions). FR traceability from PRD → epics → stories is **complete at 100%**. Architecture and UX support the core MVP journeys (UJ-1 through UJ-5). Address the critical scope ambiguities before Phase 4 full implementation velocity; Epic 1 foundation work can begin in parallel once Module N boundary is confirmed.

---

*Assessment completed 2026-06-21 by Implementation Readiness Workflow (bmad-check-implementation-readiness).*
