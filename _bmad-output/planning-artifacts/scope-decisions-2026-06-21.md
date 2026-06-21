---
title: Executive Scope Decisions
date: 2026-06-21
decidedBy: Solo
status: active
---

# Executive Scope Decisions — 2026-06-21

Decisions clearing implementation-readiness gaps. These override prior assumptions in the PRD monetization table and UX backlog where noted.

## D-1: Free-Tier Website, Podcast, Basic Social — Post-MVP

**Decision:** Defer entirely to Post-MVP (Module S). Remove from Phase 1 plan table and Free Forever entitlements.

**Rationale:** No FRs or UX flows exist; prevents scope creep during foundation and Phase 1 delivery.

**Impact:** Free Forever entitlements = directory, basic attendance, cash-only giving, 1 admin, ≤50 members. Website/podcast/social ship when Module S feature flag enables (post-MVP).

## D-2: Dark Mode (UX-DR28) — Post-MVP

**Decision:** Defer dark mode to Post-MVP. Phase 1 is **Light Mode only**.

**Rationale:** Saves development time; dark mode semantic tokens incomplete in DESIGN.md.

**Impact:** No dark mode stories in Phase 1 backlog. UX-DR28 deferred; admin and portal ship light theme only.

## D-3: Epic 12 Structure — Keep Combined

**Decision:** Keep Epic 12 as single epic (Denomination Scale & Member Mobile). Sprint Planning sequences stories so mobile (12.1–12.4) and HQ (12.5–12.10) workstreams do not collide.

**Rationale:** Acceptable with explicit sprint sequencing; split deferred unless team capacity issues arise.

## D-4: PRD Open Questions & Addendum — Living Documents

**Decision:** Leave PRD §8 open questions and `addendum.md` as living documents. They do **not** block foundational architecture and database work (Epic 1 Stories 1.1–1.3).

**Rationale:** Architecture doc is complete enough to start; product details can evolve in parallel.

---

*Referenced by: sprint-status.yaml, implementation-readiness-report-2026-06-21.md*
