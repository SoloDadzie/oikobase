# OikoBase PRD Addendum

**Status:** stub — technical depth deferred from `prd.md` (living document; does not block Phase 1 foundation per D-4)  
**Linked PRD:** `prd.md` (final, 2026-06-20)  
**Source:** `docs/CHURCH MANAGEMENT SYSTEM (1).md` v2.0

This addendum captures architecture, API, data model, CI/CD, and operational runbook content referenced by the PRD but intentionally excluded from the product requirements narrative.

## Planned sections

1. **System architecture** — NestJS API, React admin web, React Native mobile, multi-tenant pool + RLS model
2. **Technology stack** — per source doc §5
3. **Data model** — domain schemas (People, Attendance, Giving, Events, Groups, Messaging, Pastoral, Multi-Branch, Platform)
4. **API design** — endpoint groups, tenant resolution, webhook contracts
5. **Security & compliance (technical)** — RLS policies, encryption, penetration testing, ISO 27001 roadmap controls
6. **Platform operations** — CI/CD, migrations (expand/contract), backup/DR, monitoring, tenant lifecycle runbooks
7. **Payment gateway integration reference** — Paystack, Stripe, PayPal adapter interface (Appendix B)
8. **Infrastructure quick reference** — Stage 1 / Stage 2 deployment (Appendix A)

## Reconciliation gaps (product items to track)

From `reconcile-chms-doc.md` — consider promoting to PRD v1.1 if in MVP scope:

- ~~Free-tier website, podcast feed, basic social feed~~ — **Deferred Post-MVP (D-1, 2026-06-21)**
- Demographic Breakdown report (Module K.7)
- YouTube Live embed (Growth plan)
- Routine annual financial leadership PDF (distinct from audit export FR-32)
- Engagement score default weight table vs opt-in model

---

*Populate this addendum via `bmad-create-architecture` or a dedicated technical documentation pass.*
