# Reconcile — extract-chms-doc.md

Source: `_bmad-output/planning-artifacts/prds/prd-oikobase-2026-06-20/extract-chms-doc.md`

## Adopted into spines

- Domain terminology: Tenant, Household, Service Occurrence, Fund/Designation, Cell/Zone/District, Follow-Up Task, Safe Check-in
- ChMS baseline patterns: person-centric profile hub, role-scoped dashboards, fund-before-amount giving, visitor assimilation pipeline
- Competitive positioning context: meets Ghana churches on smartphones + local payments (informs Inspiration section, not copied UI)
- 12+ role personas driving nav and export boundaries
- Ghana regional defaults and launch city context (Accra, Kumasi, etc.)
- Tenant lifecycle UX: trial, suspended read-only, churned export window
- Finance and safeguarding UX tables from extract — merged into Component Patterns and State Patterns

## Dropped or deferred

- Full accounting/payroll (Module N) UI — post-MVP
- Worship planning, LMS, facilities modules — post-MVP flags only
- Two conflicting subscription tables in extract — PRD tier matrix used instead
- Detailed competitive screen-by-screen comparisons — not actionable for spine

## Conflicts resolved (PRD wins)

| Topic | Extract | Resolution in spine |
|---|---|---|
| Trial model | Ambiguous | 30-day Growth trial → Free Forever day 31 |
| Platform fee | Conflicting | 1% on Paystack subaccount; shown on member receipt |
| WhatsApp v1 | Core comms | Phase 2; MVP = email + SMS + push |
| iOS timing | Unstated | Month 10 [ASSUMPTION] |
| Data residency picker | Multi-region at signup | Africa only at launch |
