# PRD Quality Review — OikoBase (2026-06-20)

## Overall verdict

This is a unusually rigorous PRD for a greenfield ChMS: 107 FRs each carry testable consequences, five named-protagonist UJs anchor Ghana-specific workflows, and Non-Goals, Assumptions Index, and counter-metrics show genuine scope discipline. The strategic thesis — Ghana beachhead, Paystack/MoMo-first, multi-tenant SaaS — is coherent and earned, not template filler.

What puts decision-readiness at risk is unresolved monetization (merged plan tables remain an assumption, not a decision), trial-entitlement inconsistency across UJ-1 and FR-107, and multiple broken FR cross-references in UJs that will poison downstream story extraction. The missing `addendum.md` and 12 Open Questions are acceptable for a draft pitched to investors, but not yet for a green-light-to-build handoff without resolving plan-table and cross-ref fixes first.

---

## Decision-readiness — adequate

The PRD states real decisions with trade-offs named: SaaS-only (§5), 1% Paystack platform fee vs gateway-only on Stripe/PayPal (FR-35, §Monetization), Africa-only data residency at launch (FR-101), post-MVP deferral of Modules N and O–U (§6.2). Open Questions (§8) are genuinely unresolved — Module S "basic social" scope, USSD provisioning timeline, Diocese pricing — not rhetorical. Risk table (§Risk & Mitigations) names what was given up (e.g., no code forks for denomination deals).

However, the highest-stakes commercial decision — subscription tier entitlements — is still tagged `[ASSUMPTION: Subscription tables merged]` (§Monetization) rather than decided. Trial logic splits: UJ-1 provisions a "30-day full Growth plan trial" while FR-107 says "Trial entitlements match selected plan tier." Assumption #11 in §9 resolves toward Growth, but FR-107's consequence was not updated — a PM pushing back on trial economics would find the objection acknowledged in one place and contradicted in another. No `[NOTE FOR PM]` callouts appear anywhere; tensions are buried in assumptions and Open Questions instead of flagged at decision points.

### Findings

- **critical** Monetization plan table unresolved (§Monetization) — Entire tier entitlement matrix rests on `[ASSUMPTION: Subscription tables merged — Free includes website/podcast/basic social; tier entitlements from BOTH tables in source doc section 12.2]`. Investor and GTM audiences cannot act on indicative GHS pricing without confirmed entitlements. *Fix:* Resolve merged vs single source table; replace assumption with a decided plan matrix or mark entitlements as `[OPEN]` per tier.
- **high** Trial entitlement contradiction (§2.3 UJ-1 step 2 vs §4.13 FR-107) — UJ-1: "30-day full Growth plan trial"; FR-107 consequence: "Trial entitlements match selected plan tier for 30 days." Assumption #11 favors Growth-only but FR text was not reconciled. *Fix:* Pick one policy (always-Growth trial vs selected-tier trial); align UJ-1, FR-107 consequences, and §9 index entry.
- **high** Free-tier scope vs revenue thesis unresolved (§Monetization, §8 OQ #11) — Free Forever includes "church website, podcast feed, basic social feed" while Open Question #11 flags hosting cost and abuse risk. Decision deferred, not surfaced as a trade-off (generosity for adoption vs margin/hosting cost). *Fix:* Add explicit decision or `[NOTE FOR PM]` at §Monetization naming chosen trade-off and cost cap.
- **medium** No PM tension callouts (document-wide) — Rubric expects `[NOTE FOR PM]` at real tensions (plan merge, Module N boundary, USSD regulatory path). Document uses only `[ASSUMPTION]` and Open Questions. *Fix:* Add 3–5 targeted `[NOTE FOR PM]` at highest-stakes unresolved forks.
- **medium** Module N boundary partially open (§8 OQ #1) — Mega plan advertises "full accounting/payroll (when Module N on)" while Module C budget/reconciliation is in MVP; payroll spec absent. Partially resolved in text but still listed as Open Question. *Fix:* Close OQ #1 with explicit Module C vs Module N boundary table or elevate to decision.

---

## Substance over theater — strong

Content is earned, not furniture. Vision (§1) is product-specific — 71,000 Ghana churches, cedi pricing, Paystack/MoMo/USSD, Ghana Data Protection Act — and could not swap into a generic ChMS PRD. Five UJs each drive distinct module decisions (onboarding FR-106/107, giving FR-20, dual-entry FR-27, pastoral FR-7/60, denomination FR-67–70); none are decorative.

NFRs (§Cross-Cutting NFRs) carry product-specific thresholds: admin dashboard <3s on 4G, API p95 <500ms, 99.9% uptime, never-Sunday maintenance. Differentiation in Vision and Why Now is grounded in market gap (foreign incumbents lack Paystack-first, SMS-first, cedi models) rather than innovation boilerplate.

Minor soft spots: FR-42 consequence "adaptive quality" on 3G lacks a measurable threshold; FR-4 references "standard plan" without glossary definition. These are isolated, not pattern-level theater.

### Findings

- **low** Undefined "standard plan" reference (§4.1 FR-4) — "PDF export of 500 members completes within 30 seconds on standard plan" — no glossary entry or plan-table mapping for "standard." *Fix:* Replace with named tier (e.g., Community) or define in Glossary.
- **low** Streaming quality unbounded (§4.4 FR-42) — "Streaming playback works on low-end Android over 3G with adaptive quality" — no bitrate, startup time, or stall threshold. *Fix:* Add measurable bound (e.g., first frame <5s on simulated 3G).

---

## Strategic coherence — adequate

The PRD has a clear thesis: become default church infrastructure for Ghana/West Africa via mobile-first, local-payments, multi-tenant SaaS, then expand via regional adapters. Features serve the arc — PlanGuard and Free Forever reduce adoption friction; Paystack subaccounts and 1% platform fee align revenue with local payment rails; denomination dashboard (Module H) validates expansion beyond independent churches.

Success Metrics validate the thesis, not vanity activity: SM-1 onboarding time, SM-2 payment reliability, SM-3 paid conversion, SM-8 denomination deal. Counter-metrics (SM-C1–C4) name what not to optimize — signup-without-activation, forced-upgrade churn, engagement-score backlash, SMS over-send.

Tension: MVP spans 107 FRs across five phases (Months 1–12) including bank reconciliation, capital campaigns, custom report builder, and SSO — ambitious for a beachhead thesis. §6.1 phasing helps, but Phase 4–5 density risks reading as "backlog with headings" for teams scoping Year 1. SM-3 (80 paying churches Month 12) and SM-8 (50-branch denomination deal Month 9) pull toward different GTM motions without prioritization guidance.

### Findings

- **high** MVP ambition vs beachhead focus (§6.1 Phases 4–5) — Phase 4 adds Module E/G/F/I/J core, engagement scoring, bank reconciliation, petty cash, capital campaigns; Phase 5 adds denomination, SSO, custom report builder, financial audit export, iOS. Each is individually justified but collectively exceeds typical Year-1 Ghana beachhead scope. *Fix:* Mark Phase 4–5 items as "stretch" vs "commit" or tie each phase gate to SM thresholds.
- **medium** Dual GTM success paths unprioritized (§7 SM-3 vs SM-8) — 80 paying churches and 1×50-branch denomination deal are both primary-adjacent goals with different sales motions. *Fix:* State which is the lead GTM motion for Months 1–6 and which is opportunistic.
- **medium** Free-tier generosity vs conversion thesis (§Monetization, §1) — Free Forever includes website, podcast, social — generous for adoption but may delay SM-3 conversion if digital giving is Community-gated. Trade-off not articulated. *Fix:* Document expected Free→Community conversion hypothesis and what Free tier must prove before paywall.

---

## Done-ness clarity — strong

This is the PRD's strongest dimension. All 107 FRs include **Consequences (testable)** with verifiable conditions — duplicate phone validation errors, webhook Paid within 60s at 99.5%, dual-entry blocked until two matching entries, engagement tier alerts within 24h. Cross-Cutting NFRs specify numeric bounds (p95 <500ms, 99.9% uptime, WCAG 2.1 AA target).

Only one vague phrase found document-wide: FR-16 "user-friendly retry message." Phase-tagged FRs (FR-58/59 WhatsApp/Telegram) correctly gate consequences behind feature flags. USSD (FR-28) has testable consequences but no MVP phase assignment — engineers cannot know when "done" is due.

Deferred technical depth (`addendum.md`) means architecture/API/schema "done" is undefined for engineering leads despite §0 promise.

### Findings

- **medium** FR-28 USSD unphased (§4.3 FR-28, §6.1) — Mobile Money and USSD Routing has testable consequences and Vision prominence ("USSD") but appears in no MVP phase; Open Question #6 covers provisioning only. *Fix:* Assign to Phase 2 or mark `[NON-GOAL for MVP]` explicitly.
- **medium** addendum.md missing (§0, §5, document footer) — PRD defers architecture, API contracts, schema, CI/CD to `addendum.md` which does not exist in the PRD folder. *Fix:* Create stub addendum or remove deferral claim until artifact exists (OQ #10).
- **low** Vague acceptance language (§4.2 FR-16) — "user-friendly retry message" — not testable. *Fix:* Specify message content or error code (e.g., "Service ended; check-in not recorded. Tap to retry or contact usher.").

---

## Scope honesty — adequate

Scope honesty is structurally strong: §5 Non-Goals (9 items), §2.2 Non-Users, §6.2 Out-of-Scope table (Modules N, O–U, on-premise, ProPresenter), and 11 indexed assumptions. Post-MVP modules O–U use feature-flag rollout language (§6.2). WhatsApp/Telegram, iOS, EU/US residency explicitly deferred with phase tags.

Open-items density is high for a document claiming "decision-ready" status (§0): 12 Open Questions + 11+ assumptions + bare `[ASSUMPTION]` tags without full text (Glossary §3 Engagement Score, Data Residency Region). Assumption index misses §6.2 Module S "[ASSUMPTION]" entry. Several MVP phase bullets include post-MVP entitlements "when flags on" (Community LMS, facility booking) without clarifying whether flags ship in MVP or post-MVP — reader must infer.

### Findings

- **high** Assumption density vs decision-ready claim (§0, §9, §8) — Document self-describes as "Decision-ready product requirements for launch, investor, and denomination pitch audiences" yet monetization, trial, Free-tier hosting, Module S scope, and USSD remain assumed or open. Acceptable for draft/investor; risky for build green-light. *Fix:* Reframe §0 status to "draft — investor-ready pending plan-table resolution" or close top 3 assumptions before build handoff.
- **medium** Assumptions Index incomplete roundtrip (§9 vs inline tags) — §6.2 Module S row `[ASSUMPTION]` ("Free tier basic social/website/podcast per merged plan table") not indexed in §9. Glossary bare `[ASSUMPTION]` tags (Engagement Score, Data Residency) lack full `[ASSUMPTION: …]` text. *Fix:* Index all inline assumption tags; normalize bare tags to full format.
- **medium** "When flags on" entitlements ambiguous in MVP (§6.1 Phase 2, §Monetization Community tier) — Community plan lists "LMS 5 courses, media library, facility booking (when flags on)" while §6.2 defers Modules O–U post-MVP. Unclear if flags enable during MVP Year 1 or after. *Fix:* State per-entitlement flag timeline (MVP vs post-MVP).
- **low** Module S "basic social" underspecified (§8 OQ #2, §6.2) — Named in Free tier and Non-Goals table but no FR defines "basic social" behavior. *Fix:* Add minimal FR stub or `[NON-GOAL for MVP]` until Module S spec exists.

---

## Downstream usability — adequate

Designed as chain-top PRD (§0: "scope epics, user flows, and acceptance criteria"). Glossary (§3) is comprehensive with 24 domain terms. FR IDs FR-1–FR-107 are contiguous and unique. UJ-1–UJ-5 each have named protagonists (Kwame, Ama, Esi, Yaw, Bishop Amoako) with inline context. SMs cross-reference FRs and UJs.

Critical flaw: multiple UJ→FR cross-references are wrong, breaking traceability for story creation:

| Location | Cites | Should cite |
|----------|-------|-------------|
| UJ-1 Climax | FR-101 | FR-106, FR-107 (onboarding time) |
| UJ-2 Edge case | FR-25 | FR-24 (reconciliation view) |
| UJ-3 Climax | FR-28 | FR-27 (dual-entry workflow) |
| UJ-3 Resolution | FR-22 | FR-66 (welfare fund segregation) |

FR-101 is Data Residency Selection — unrelated to 31-minute onboarding. FR-28 is USSD Routing — unrelated to physical offering dual-entry.

### Findings

- **critical** Broken UJ→FR cross-references (§2.3 UJ-1, UJ-2, UJ-3) — Four incorrect FR citations in primary user journeys will misroute epic/story traceability. *Fix:* Correct UJ-1 → FR-106/FR-107; UJ-2 → FR-24; UJ-3 climax → FR-27; UJ-3 resolution → FR-66.
- **medium** addendum.md referenced but absent (§0) — Downstream architecture workflow cannot source-extract deferred technical spec. *Fix:* Create addendum or remove cross-reference until available.
- **low** Glossary term "Church Super Admin" vs "Super Admin" (§3, §4.1 FR-1) — FR-1 uses "Super Admin, Administrative Secretary"; Glossary defines "Platform Super Admin" but not church-level Super Admin. *Fix:* Add church-level admin roles to Glossary or align FR role names.

---

## Shape fit — strong

Shape matches product type: multi-stakeholder B2B SaaS ChMS with meaningful UX across pastor, member, finance, cell leader, and denomination executive roles. Five UJs with named Ghana-context protagonists are load-bearing, not overhead. Brownfield extraction from 3,700-line source spec (§0) is acknowledged; modules A–M map cleanly to source structure.

Phased MVP (web → comms → mobile → pastoral → denomination) fits mobile-first Ghana beachhead. Compliance section (§Compliance & Regulatory) appropriate for multi-country product without forcing regulatory PRD shape. NFR and operational sections (support tiers, release policy) fit B2B SaaS without over-formalizing.

No shape mismatch detected (e.g., UJ density is warranted; not a single-operator internal tool).

### Findings

- **low** iOS parity assumption repeated (§4.5 FR-47, §5, §6.1, §Platform) — Same `[ASSUMPTION: iOS Month 10]` appears 5+ times; indexed once. Not wrong, but redundant. *Fix:* Reference §9 assumption #4 from other locations instead of re-tagging.

---

## Mechanical notes

### Glossary drift
- "Super Admin" used for both church-level (FR-1, FR-93) and platform operator (Glossary: Platform Super Admin) without disambiguation.
- "Tenant" / "church tenant" — Glossary marks synonymous; consistent usage observed.
- "Member" vs "Person" — Glossary distinguishes; FRs use correctly (Person Profile, Member status).

### ID continuity
- FR-1 through FR-107: contiguous, no gaps or duplicates.
- UJ-1 through UJ-5: contiguous.
- SM-1 through SM-10 plus SM-C1 through SM-C4: contiguous.
- **Broken cross-refs:** UJ-1→FR-101, UJ-2→FR-25, UJ-3→FR-28, UJ-3→FR-22 (see Downstream usability).

### Assumptions Index roundtrip
- §9 lists 11 assumptions; inline document contains additional unindexed tags:
  - §6.2 Module S table row `[ASSUMPTION]` — **missing from index**
  - Glossary Engagement Score bare `[ASSUMPTION]` — partially covered by index #1
  - Glossary Data Residency bare `[ASSUMPTION]` — partially covered by index #6
  - §6.1 Phase bullets with bare `[ASSUMPTION]` — duplicates of indexed items
- Assumption #11 (UJ-2 trial Growth entitlements) not tagged inline at UJ-2 — index-only entry without inline tag.

### UJ protagonist naming
- UJ-1: Rev. Kwame Mensah ✓
- UJ-2: Ama Osei ✓
- UJ-3: Esi Adom ✓
- UJ-4: Yaw Boateng ✓
- UJ-5: Rt. Rev. Dr. Samuel Amoako ✓

### Required sections
Present for agreed stakes (investor + build handoff): Vision, Target User, Glossary, Features/FRs, Non-Goals, MVP Scope, Success Metrics, Open Questions, Assumptions Index, NFRs, Compliance, Risk. Missing: addendum.md (deferred), no explicit Acceptance Criteria section (carried by FR Consequences — acceptable).

### addendum.md
Referenced in §0, §5, footer. **File not present** in PRD folder as of review date.
