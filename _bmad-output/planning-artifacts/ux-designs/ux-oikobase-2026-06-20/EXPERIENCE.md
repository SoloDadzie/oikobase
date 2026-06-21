---
name: OikoBase
status: final
updated: 2026-06-20
sources:
  - {planning_artifacts}/prds/prd-oikobase-2026-06-20/prd.md
  - {planning_artifacts}/prds/prd-oikobase-2026-06-20/extract-chms-doc.md
---

# OikoBase — Experience Spine

> Multi-tenant ChMS for Ghana and West Africa. Admin web (React + shadcn/ui [ASSUMPTION]), member portal, public pages, marketing signup (Phase 1); Android member app (Phase 3). Paired with `DESIGN.md`. Regulated financials and child safeguarding data — launch / investor / denomination pitch stakes.

## Foundation

**Multi-surface SaaS.** Each church is an isolated **Tenant** with per-church branding, RBAC, and regional adapters (Paystack, MoMo, Africa's Talking SMS, GHS pricing).

| Surface | Phase | Stack / notes |
|---|---|---|
| Marketing site | 1 | Signup, **Start Free Trial**, plan comparison |
| Admin web | 1 | Staff, pastors, finance — config, bulk ops, reporting, imports |
| Member self-service portal | 1 | `[church-slug].yoursystem.com/member` — profile, giving history, RSVP, consent |
| Public web | 1–2 | Giving campaigns, bulletin, membership application, events calendar |
| Platform operator console | 1 | Tenant lifecycle, impersonation, billing, feature flags |
| Android member app | 3 (Month 7) | Check-in, giving, RSVP, push, offline queue — 2GB RAM target |
| iOS member app | 5 (Month 10) | Parity with Android core flows [ASSUMPTION] |

`DESIGN.md` is the visual identity reference; this spine owns behavior, IA, and states. Tenant-scoped surfaces use `{colors.tenant-primary}` at runtime.

## Information Architecture

### Admin web — role-scoped navigation

Nav items visible per RBAC. Senior Pastor sees pastoral dashboards without finance export by default. Finance Admin sees reconciliation, not children's incident reports.

| Surface | Module | Reached from | Purpose |
|---|---|---|---|
| Leadership Dashboard | K | Home / sidebar | Member count, attendance trends, engagement tiers (opt-in) |
| Onboarding Wizard | M | Post-signup / Settings → Setup | 31-min guided launch: branding → locale → gateway → SMS → import → first service |
| People Directory | A | Sidebar | Search, filter, bulk actions, household view |
| Person Profile | A, G | Directory row, search | Timeline: attendance, giving, tasks, messages, consent flags |
| Membership Application Queue | A | Sidebar | Submitted → Under Review → Interview → Approved/Deferred |
| Service Occurrences | B | Attendance | Create/manage worship instances; launch check-in modes |
| Attendance Capture | B | Service detail | Headcount, admin check-in, QR, offline SMS instructions |
| Attendance Dashboard | B, K | Sidebar | Trends, drop-off alerts |
| Giving Dashboard | C, K | Sidebar (Finance+) | Real-time digital + physical totals |
| Give (admin test) | C | Finance setup | Preview public giving page |
| Funds & Pledges | C | Finance | Designations including segregated **Welfare** fund |
| Physical Offering | C | Finance → Sunday | Dual-entry count sheet, deposit confirmation |
| Reconciliation | C | Finance | Pending/failed webhooks, MoMo timeouts, manual verify |
| Budget | C | Finance | Propose → Pastor review → Board approve → lock |
| Bank Reconciliation | C | Finance | Sign-off locks period |
| Events Calendar | D | Sidebar | Internal + public visibility toggle |
| Event Registration Builder | D | Event detail | Forms, paid registration, waitlist |
| Small Groups | E | Sidebar | Cell → Zone → District hierarchy, rosters |
| Cell Leader Tools | E | Leader role nav | Group attendance, messaging, follow-up [mobile Phase 3+] |
| Communications Hub | F | Sidebar | Email/SMS campaigns, templates, delivery status |
| Prayer Request Queue | F | Sidebar | Assign, respond, close |
| Digital Bulletin Editor | F | Comms | Drag-and-drop weekly bulletin |
| Anonymous Feedback Inbox | F | Restricted | Safeguarding category auto-escalates |
| Pastoral Dashboard | G | Pastor nav | Tasks, overdue in red, zone summaries |
| Follow-Up Tasks | G | Profile, dashboard | Call, visit, SMS sequences |
| Welfare Cases | G | Pastoral | Case notes, optional fund disbursement |
| Denomination Dashboard | H | Denomination Admin | HQ consolidated view, branch drill-down |
| Branch Provisioning | H | Denomination | Bulk create branch Tenants |
| Cross-Branch Transfer | H | Person profile | Transfer workflow with audit |
| Volunteer Rota | I | Sidebar | Shifts, check-in, hours |
| Safe Check-in Station | J | Children's | Guardian QR/PIN match, ratio header |
| Teacher Dashboard | J | Children's | Roster, allergy flags, check-in/out |
| Parent Portal (children's) | J | Member portal tab | Consent, check-in history — **no unmonitored chat** |
| Incident Report | J | Restricted | Children's Admin + Senior Pastor only |
| Report Builder | K | Sidebar | Custom exports; role-filtered fields |
| Church Settings & Branding | L | Settings | Logo, colours (WCAG contrast check), locale, engagement score opt-in, integrations |
| Users & Roles | L | Settings | RBAC, 2FA enforcement, invites |
| Audit Log | L | Settings (Admin+) | Immutable action history |
| Data Import | M | Settings / Wizard | CSV mapping, duplicate merge, validation report |
| Billing & Plan | L | Settings | Trial countdown, upgrade, usage meters |

### Member / public surfaces

| Surface | Reached from | Purpose |
|---|---|---|
| Public Giving Page | URL / QR / app | Fund select → amount → Paystack/MoMo |
| Membership Application | Public URL | Online application form |
| Digital Bulletin | Public URL | Weekly bulletin read-only |
| Capital Campaign Page | Public URL | Campaign giving |
| Member Portal Home | Login | Profile, giving history, RSVP, prayer, consent |
| Android App Home | App open | Give, check-in, events, prayer — offline-capable |

### Platform operator console

| Surface | Purpose |
|---|---|
| Tenant List | Search, filter by plan/status |
| Tenant Detail | Impersonate (bannered), suspend, feature flags |
| Billing Overview | MRR, overdue, churn pipeline |

**404 not 403** for cross-branch unauthorized access (PRD security UX).

Modules **O–U** (accounting, worship, LMS, social, etc.) return **404 when feature-flagged off** — no partial broken UI.

## Voice and Tone

Microcopy. Brand posture lives in `DESIGN.md` (professional, trustworthy, locally respectful).

| Do | Don't |
|---|---|
| "Offering recorded. Awaiting second count." | "Success! 🎉 Offering saved!" |
| "MoMo payment pending — check your phone for USSD prompt." | "Processing…" |
| "2 members need duplicate review before import continues." | "Error in CSV" |
| "Safeguarding feedback received — pastoral team notified." | "New message in inbox" |
| "Trial ends in 12 days. Add Paystack to accept mobile giving." | "Upgrade now!" (pressure without context) |
| Receipt: "GHS 50.00 tithe · Paystack fee GHS 1.00 · Platform fee GHS 0.50 · Net to church GHS 48.50" | Single total with hidden fees |

Ghana-first: use **GHS**, **DD/MM/YYYY**, MoMo/USSD vocabulary members recognize. SMS notifications preferred over email for time-sensitive pastoral and giving confirmations.

## Component Patterns

Behavioral. Visual specs in `DESIGN.md.Components`.

| Component | Use | Behavioral rules |
|---|---|---|
| Onboarding wizard | Post-signup | Linear steps with skip where allowed (gateway on Free). **Elapsed timer + checklist** always visible. Pauses on CSV duplicate report until merge confirmed. Saves progress per step. |
| Person profile hub | Admin | Single canonical record; tabs for timeline, household, groups, giving, pastoral, consent. Inline edit for permitted fields; audit on sensitive changes. |
| Dual-entry offering sheet | Finance, Sunday | Two independent sessions (Finance Admin A / B). Side-by-side or sequential. **Block deposit confirm** until match or Super Admin override with reason. Discrepancy highlighted `{components.reconciliation-discrepancy}`. |
| Give flow (member) | App, portal, public | **Fund first → amount → payment method**. MoMo default when Paystack configured. Pending state on timeout with retry. Receipt with full fee breakdown. Amount entry uses `{components.give-amount-keypad}` — keyboard-operable on web (see Interaction Primitives). |
| Engagement score badge | Profile, dashboards | Hidden when tenant opt-in disabled. Tiers: Active / At Risk / Inactive — no public shaming copy. |
| Safe check-in matcher | Children's | Guardian QR/PIN must match authorized pickup list. Ratio enforced (default 1:6 under-12) — block check-in when exceeded. |
| Safeguarding banner | Teacher dashboard | Persistent while child with medical/allergy on roster. Cannot dismiss without acknowledging. |
| PlanGuard gate | Any gated action | Server-side block + `{components.plan-guard-modal}` (shadcn Dialog): limit name, current vs max, plan comparison table, primary upgrade CTA. Focus trapped; Esc closes. Never silent disable. |
| Church branding settings | Settings → Branding | Colour picker + logo upload. **Live WCAG AA contrast preview** (`{components.church-branding-preview}`) against button and receipt surfaces. **Save blocked** if tenant primary fails AA; inline fix suggestion ("Choose a darker shade" / auto-suggest nearest pass). Applies to portal, app, receipts within 5 min (FR-95). |
| Trial banner | Admin top | Days remaining + what downgrades on day 31. Links to billing, not nag on every click. |
| Impersonation banner | Platform console | Full-width; visible on all impersonated pages; exit impersonation one click. |
| Offline queue | Mobile member | Local writes for check-in, prayer, RSVP, giving intent. Sync on reconnect; toast on success/failure. |
| Validation report | Import wizard | Errors, warnings, success count; downloadable error CSV; wizard **pauses** until resolved. |
| Anonymous feedback | Public form | Category picker; safeguarding routes to restricted inbox + **5-minute escalation notification** to Children's Admin + Senior Pastor. |
| Segment → campaign | Comms | Lifecycle stage and tags drive recipient preview before send. Opt-out respected at query layer. |

## State Patterns

| State | Surface | Treatment |
|---|---|---|
| Cold load | Dashboards, directory | Skeleton rows matching table layout; resolve <3s on 4G (PRD). |
| Empty directory | People | "No members yet. Import a CSV or add your first person." Primary: Import. Secondary: Add person. |
| Onboarding in progress | Wizard | Timer running; completed steps checked; current step expanded. |
| CSV duplicate pause | Import wizard | Validation report modal; merge strategy required; timer **paused** not reset. |
| Trial active | Admin global | `{components.trial-banner}` with days left. |
| Trial expired → Free | Admin | Banner: "You're on Free Forever." Gateway config hidden; upgrade CTA on MoMo-gated actions. |
| Plan limit hit | Any gated feature | `{components.plan-guard-modal}` with specific limit, usage meter, and plan comparison. Primary: upgrade. Secondary: dismiss (action remains blocked). |
| MoMo pending | Give flow | "Waiting for MoMo confirmation…" with cancel/retry after timeout. |
| MoMo failed | Give + Finance recon | Member sees retry; Finance Admin sees failed row in reconciliation. |
| Dual-entry mismatch | Physical offering | Red discrepancy panel; cannot confirm deposit. |
| Dual-entry match | Physical offering | Green match state; deposit confirm enabled. |
| Reconciliation locked | Finance period | Read-only with lock icon; unlock requires reversal workflow + audit. |
| Offline (mobile) | Member app | `{components.offline-indicator}`; actions queue locally; banner once per session. |
| Sync complete | Mobile | Toast: "Synced." Failed items stay in queue with retry. |
| Engagement score off | Profile | No score badge, no tier filters in reports. |
| Safeguarding escalation | Feedback inbox | Urgent badge; push/SMS to designated roles within 5 minutes. |
| Ratio violation | Safe check-in | Block with message: adult:child ratio exceeded. |
| Background check expired | Volunteer rota | Shift assignment blocked; volunteer sees renewal prompt. |
| Suspended tenant | All admin | Read-only banner; exports allowed; no new writes. |
| Impersonating | Admin (operator) | `{components.impersonation-banner}` always visible. |
| Permission denied (cross-branch) | Any | **404** page, not 403. |
| Feature flag off | Module nav | Route 404; nav item hidden. |
| Report generating | Report builder | Async progress indicator; notify when download ready. |
| Senior Pastor finance view | Finance dashboard | Charts visible; export buttons absent unless granted. |

## Interaction Primitives

**Admin web**
- Global search (`⌘K` / `Ctrl+K`) [ASSUMPTION]: people, funds, events, actions ("Record offering", "Add member").
- Primary actions top-right on detail pages; destructive actions require confirm + audit reason for finance reversals.
- Tables: sort, filter, paginate — **no infinite scroll** on finance or audit logs.
- Bulk actions: select → action bar appears; confirm for SMS sends >100 recipients.

**Member mobile**
- Bottom tabs: Home, Give, Events, Profile.
- Biometric re-auth before viewing giving history or submitting payment [ASSUMPTION recommended]; PIN/password fallback when biometrics unavailable or disabled in device settings.
- Give tab keypad: same keyboard and `aria-live` amount rules as public giving where webview; native TalkBack/VoiceOver labels on keypress.
- Pull-to-refresh on feeds; offline actions don't require connectivity.
- Check-in: one-tap when authenticated; QR scan for ushers; SMS `CHECKIN [code]` fallback.

**Public giving**
- No account required for guest give (optional login for history).
- Amount keypad: large keys `{spacing.touch-min}`; fund chips above keypad; same `{components.give-amount-keypad}` tokens as app/portal.
- **Keyboard:** Tab order fund chips → amount display → keypad digits (1–9, 0, backspace, clear) → payment method → primary CTA. Enter on focused digit appends; Backspace removes last digit; number keys (0–9) append when keypad region focused.
- **Screen reader:** Page title announces church name + "Give". Amount display is `aria-live="polite"` — announces "Amount: GHS 50.00" on each change. Each key has accessible name ("Digit 5", "Backspace", "Clear amount"). Primary CTA label includes fund + amount: "Pay GHS 50.00 tithe with MoMo".
- **Focus:** Visible focus ring per `{components.give-amount-keypad.focusRing}` — never hover-only on touch-first layout.

**Banned everywhere**
- Unmonitored parent–teacher messaging.
- Inline edit of posted donation amounts.
- UI-only PlanGuard (must fail server-side too).
- Sunday maintenance windows (communicate Tuesday 2–4 AM local only).
- Celebratory gamification (streaks, badges, confetti).
- Hidden fees on receipts.

## Accessibility Floor

- **WCAG 2.1 AA** on admin web core flows (signup wizard, people CRUD, giving config, attendance, finance entry, Safe Check-in).
- **Church branding:** tenant primary must pass AA on button and receipt preview before save (`{components.church-branding-preview}`); server re-validates on apply (FR-95).
- **Public giving keypad:** full keyboard operability, visible focus ring, `aria-live` amount display — guest-accessible without account (UJ-2).
- System font scaling on mobile — layouts reflow, no clipped text.
- All form errors: programmatic association + visible text (not colour alone).
- Safeguarding and impersonation banners: `role="alert"` or live region.
- PlanGuard modal: focus trap, labelled dialog, Esc closes; upgrade CTA reachable by keyboard.
- Keyboard: tab order matches visual order; modals trap focus; Esc closes.
- Touch targets ≥ `{spacing.touch-min}` on mobile giving and check-in.
- Screen reader announces page context: "Physical offering, dual-entry, awaiting second count."; Give flow: "Amount: GHS [value], [fund name] selected."
- Contrast from `DESIGN.md` — safeguarding red not used for non-safety states.

## Responsive & Platform

| Breakpoint / surface | Behavior |
|---|---|
| Admin `≥ lg` | Sidebar expanded; data tables full width |
| Admin `md–lg` | Sidebar collapsed to icons |
| Admin `< md` | Sidebar → sheet; tables horizontal scroll with sticky first column |
| Member portal | Responsive web; single column; same Give flow as app webview |
| Public giving | Single column all sizes; keypad full width on `< md` |
| Android app | Native layout; offline-first; adaptive on 2GB devices — limit animation, prefer skeleton over heavy images |
| iOS app [ASSUMPTION M10] | Parity with Android core flows |

Admin primary target: laptop/desktop in church office. Mobile primary target: member giving and check-in on low-end Android in Ghana.

## Inspiration & Anti-patterns

**Lifted patterns (behavioral, not visual clone)**
- **Planning Center / Breeze:** person-centric profile hub; service occurrence → attendance flow.
- **Tithe.ly / Paystack-native giving:** fund-first, MoMo-default, receipt fee transparency.
- **Dual-control treasury:** two-person physical count — churches already trust this pattern.

**Rejected**
- **Foreign ChMS email-first defaults** — OikoBase is SMS-first for Ghana.
- **Spreadsheet-style infinite finance scroll** — paginate with audit-friendly pages.
- **Engagement score surveillance without opt-in** — PRD counter-metric SM-C3; church must enable.
- **WhatsApp-dependent MVP onboarding** — Phase 2; MVP comms = email + SMS + push.
- **Social feed gamification on Free tier** — Module S scope undefined; no design until scoped.
- **Unmonitored parent–teacher chat** — explicit non-goal.
- **Raw signup volume optimization** — wizard completion (SM-1) is the metric, not form submits alone.

## Key Flows

### UJ-1 — Pastor Kwame launches Grace Community Chapel online in one evening

1. Rev. **Kwame Mensah** opens the marketing site on his phone browser after evening service.
2. He taps **Start Free Trial**, enters church name, Ghana, GHS, email — passes verification and reCAPTCHA.
3. Tenant provisions within 60 seconds; subdomain `grace-community.yoursystem.com` live. **30-day Growth trial** starts; timer visible.
4. Onboarding wizard: uploads logo → accepts default lifecycle stages (Crèche → Full Members) → enters Paystack test keys → connects Africa's Talking SMS → uploads CSV.
5. **Climax:** Wizard pauses on duplicate phone numbers — validation report shows 2 duplicates. Kwame picks merge strategy, timer resumes, completes import. Dashboard shows **847 members imported**, first **Service Occurrence** scheduled Sunday 9:00, public giving URL live. Elapsed time: **28 minutes**.

**Failure:** CSV fatal errors → downloadable error CSV; wizard stays on import step until fixed. Paystack skip allowed but giving page shows "Configure Paystack" CTA.

### UJ-2 — Ama gives her tithe via MoMo before Sunday service

1. **Ama Osei** opens the Android member app on the bus Sunday morning (4G, Infinix 2GB).
2. Bottom tab **Give** → selects **Tithe** fund → enters GHS 50 on keypad → **Pay with MoMo**.
3. Paystack initiates MoMo; USSD prompt on her phone — she confirms.
4. **Climax:** Within 60 seconds, receipt screen itemizes: GHS 50.00 tithe, Paystack fee, **1% platform fee**, net to church. SMS confirmation arrives. She closes the app before entering church.

**Failure:** MoMo timeout → status **Pending** with "Tap to retry." Finance Admin **Esi** sees failed/pending row in reconciliation view for follow-up.

### UJ-3 — Esi closes Sunday offering with dual-entry verification

1. **Esi Adom** (Finance Admin) opens admin web → **Physical Offering** for today's Service Occurrence.
2. She enters denomination breakdown: notes, coins, mobile money collected — saves **Entry A**.
3. Second Finance Admin logs in independently, enters **Entry B** without seeing A's numbers.
4. System compares: **match** — green reconciliation state. Esi confirms bank deposit reference.
5. **Climax:** Unified giving dashboard updates — digital MoMo (from Ama and others) plus physical offering in one Sunday total. Audit log records both entries and deposit.

**Failure:** Entries mismatch → red discrepancy panel; deposit confirm blocked. Super Admin override requires written reason, logged.

**Failure:** Only one Finance Admin available → system blocks second confirmation until second entry or override.

### UJ-4 — Cell Leader Yaw follows up an at-risk member

1. **Yaw Boateng** receives push: member **Kofi** marked **Inactive** (engagement score opt-in enabled).
2. He opens member profile from notification → sees attendance drop-off timeline and last giving date.
3. Creates **Follow-Up Task**: phone call. Logs call outcome. Triggers Day 7 SMS sequence (Module G) — preview shows SMS because Kofi opted in.
4. Marks Kofi present at cell group check-in next week via leader mobile tool.
5. **Climax:** Engagement tier moves from Inactive → At Risk → Active on pastoral dashboard; automated sequence stops. Yaw never opened admin web on laptop — completed on phone.

**Failure:** Kofi SMS opt-out → sequence skips SMS; push/email if opted in. Engagement score disabled for tenant → push uses attendance-only rule [ASSUMPTION].

### UJ-5 — Bishop Dr. Amoako provisions fifty branch churches for Assemblies of God Ghana

1. Rt. Rev. Dr. **Samuel Amoako** logs into **Denomination Dashboard** with white-label branding (denomination logo, custom colours).
2. Bulk branch provisioning: uploads branch list CSV → 50 Tenants created with isolated data.
3. HQ consolidated view: aggregate attendance and giving across branches; drills into Kumasi branch.
4. Initiates **cross-branch member transfer** for relocating member — source branch approves, destination accepts.
5. **Climax:** Denomination dashboard loads 50-branch aggregate in under 10 seconds; bishop exports consolidated report for national executive meeting.

**Failure:** Branch hits member plan limit → PlanGuard block on new imports with upgrade prompt to denomination billing contact.

---

## Open Questions

| ID | Question | Spine handling |
|---|---|---|
| OQ-1 | Final platform brand colours | `[ASSUMPTION]` tokens in DESIGN.md — user to confirm. Tenant override subject to WCAG AA gate in Church Settings. |
| OQ-2 | Module S basic social on Free | IA mentions only; no social feed patterns until scoped |
| OQ-3 | Custom domain vs white-label add-on | Billing UX TBD |
| OQ-4 | Income estimate consent for Tithe Compliance | Placeholder: consent modal before any income field |
| OQ-5 | USSD short code day-one | Phased; Give flow shows MoMo/card first |

Spine wins on conflict with any mock, wireframe, or import.
