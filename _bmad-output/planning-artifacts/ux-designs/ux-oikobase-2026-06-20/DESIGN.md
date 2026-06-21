---
name: OikoBase
description: Multi-tenant Church Management System for Ghana and West Africa — professional operational backbone with per-church branding.
status: final
updated: 2026-06-20
sources:
  - {planning_artifacts}/prds/prd-oikobase-2026-06-20/prd.md
  - {planning_artifacts}/prds/prd-oikobase-2026-06-20/extract-chms-doc.md
colors:
  # [ASSUMPTION] Platform brand layer — user has not selected final palette.
  # Tenant primary replaces `tenant-primary` at runtime from Church Settings (FR-95).
  primary: '#1B4D6E'
  primary-foreground: '#FFFFFF'
  tenant-primary: '{colors.primary}'
  tenant-primary-foreground: '{colors.primary-foreground}'
  secondary: '#64748B'
  secondary-foreground: '#FFFFFF'
  accent: '#C8922A'
  accent-foreground: '#1A1208'
  success: '#15803D'
  success-foreground: '#FFFFFF'
  warning: '#B45309'
  warning-foreground: '#FFFFFF'
  destructive: '#B91C1C'
  destructive-foreground: '#FFFFFF'
  safeguarding-alert: '#DC2626'
  safeguarding-alert-foreground: '#FFFFFF'
  surface-base: '#FAFAF8'
  surface-raised: '#FFFFFF'
  surface-muted: '#F1F5F9'
  foreground: '#0F172A'
  foreground-muted: '#64748B'
  border: '#E2E8F0'
  primary-dark: '#5B9BD5'
  primary-foreground-dark: '#0A1520'
  tenant-primary-dark: '{colors.primary-dark}'
  surface-base-dark: '#0F172A'
  surface-raised-dark: '#1E293B'
  foreground-dark: '#F8FAFC'
  border-dark: '#334155'
typography:
  # [ASSUMPTION] Inter for admin web — high legibility at small sizes on low-end screens.
  # Mobile maps to platform system sans (React Native).
  display:
    fontFamily: 'Inter, system-ui, sans-serif'
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-sm:
    fontFamily: 'Inter, system-ui, sans-serif'
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.25'
  heading:
    fontFamily: 'Inter, system-ui, sans-serif'
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1.35'
  body:
    fontFamily: 'Inter, system-ui, sans-serif'
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: 'Inter, system-ui, sans-serif'
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.45'
  label:
    fontFamily: 'Inter, system-ui, sans-serif'
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.3'
    letterSpacing: 0.02em
  numeric:
    fontFamily: 'Inter, ui-monospace, monospace'
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    fontVariantNumeric: tabular-nums
rounded:
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
spacing:
  '1': 4px
  '2': 8px
  '3': 12px
  '4': 16px
  '5': 20px
  '6': 24px
  '8': 32px
  '10': 40px
  gutter-mobile: 16px
  gutter-desktop: 24px
  touch-min: 44px
components:
  button-primary:
    background: '{colors.tenant-primary}'
    foreground: '{colors.tenant-primary-foreground}'
    radius: '{rounded.md}'
    minHeight: '{spacing.touch-min}'
  button-secondary:
    background: '{colors.surface-muted}'
    foreground: '{colors.foreground}'
    radius: '{rounded.md}'
    border: '1px solid {colors.border}'
  status-badge-success:
    background: '{colors.success}'
    foreground: '{colors.success-foreground}'
    radius: '{rounded.full}'
  status-badge-warning:
    background: '{colors.warning}'
    foreground: '{colors.warning-foreground}'
    radius: '{rounded.full}'
  status-badge-destructive:
    background: '{colors.destructive}'
    foreground: '{colors.destructive-foreground}'
    radius: '{rounded.full}'
  onboarding-timer:
    foreground: '{colors.foreground-muted}'
    accent: '{colors.accent}'
    fontSize: '{typography.label.fontSize}'
  trial-banner:
    background: '{colors.accent}'
    foreground: '{colors.accent-foreground}'
    radius: '{rounded.md}'
  safeguarding-banner:
    background: '{colors.safeguarding-alert}'
    foreground: '{colors.safeguarding-alert-foreground}'
    radius: '{rounded.sm}'
  reconciliation-match:
    border: '2px solid {colors.success}'
    background: '{colors.surface-raised}'
  reconciliation-discrepancy:
    border: '2px solid {colors.destructive}'
    background: '#FEF2F2'
  offline-indicator:
    background: '{colors.warning}'
    foreground: '{colors.warning-foreground}'
    radius: '{rounded.full}'
  impersonation-banner:
    background: '{colors.destructive}'
    foreground: '{colors.destructive-foreground}'
    radius: '0'
  person-profile-header:
    background: '{colors.surface-raised}'
    borderBottom: '1px solid {colors.border}'
  data-table-row-hover:
    background: '{colors.surface-muted}'
  give-amount-keypad:
    buttonSize: '{spacing.touch-min}'
    radius: '{rounded.lg}'
    primaryAction: '{colors.tenant-primary}'
    keyForeground: '{colors.foreground}'
    keyBackground: '{colors.surface-raised}'
    keyBorder: '1px solid {colors.border}'
    focusRing: '2px solid {colors.tenant-primary}'
    displayBackground: '{colors.surface-muted}'
    displayForeground: '{colors.foreground}'
  plan-guard-modal:
    overlay: 'rgba(15, 23, 42, 0.5)'
    background: '{colors.surface-raised}'
    foreground: '{colors.foreground}'
    border: '1px solid {colors.border}'
    radius: '{rounded.lg}'
    titleFont: '{typography.heading}'
    ctaPrimary: '{colors.tenant-primary}'
    ctaPrimaryForeground: '{colors.tenant-primary-foreground}'
    ctaSecondary: '{colors.surface-muted}'
    limitMeterTrack: '{colors.surface-muted}'
    limitMeterFill: '{colors.tenant-primary}'
    limitMeterWarning: '{colors.warning}'
  church-branding-preview:
    swatchBorder: '1px solid {colors.border}'
    passForeground: '{colors.success}'
    failForeground: '{colors.destructive}'
    previewBackground: '{colors.surface-raised}'
---

## Brand & Style

OikoBase is the **operational foundation** for a church household (*oikos*) — a professional, calm control surface that replaces paper registers and cash boxes without feeling like a consumer social app. The aesthetic posture is **trustworthy infrastructure**: audit-friendly density for staff, generous clarity for members giving on a phone after a MoMo prompt.

Admin web and member portal inherit **shadcn/ui on React** [ASSUMPTION]. Mobile inherits **React Native** platform primitives with brand-layer token mapping. Per-tenant branding (logo, primary colour, church name) applies within five minutes of upload (FR-95) across portal, receipts, and member app — the platform chrome stays neutral so the church's identity is what members remember.

Visual discipline: **restraint over decoration**. No gamification chrome, no streak badges, no celebratory confetti on task completion. Success states are quiet confirmations; safeguarding and finance states are visually unmistakable.

## Colors

- **Platform Primary (`{colors.primary}` / `{colors.primary-dark}`)** — OikoBase marketing and platform operator console only. Not used when tenant branding is active on church surfaces.
- **Tenant Primary (`{colors.tenant-primary}` / `{colors.tenant-primary-foreground}`)** — Runtime override from Church Settings (FR-95). Primary buttons, active nav, giving CTAs, receipt header accent. Replaces platform primary inside tenant scope. **Save blocked** when tenant primary on `{colors.surface-raised}` or `{colors.surface-base}` fails WCAG 2.1 AA — Church Settings shows live contrast result via `{components.church-branding-preview}` before apply.
- **Accent Amber (`{colors.accent}`)** — Trial countdown banners, onboarding progress highlights, non-destructive attention (wizard timer, "complete this step"). Not used for errors or safeguarding.
- **Success Green (`{colors.success}`)** — Reconciliation match, confirmed deposits, successful sync, completed onboarding steps.
- **Warning Amber (`{colors.warning}`)** — Pending payments, offline queue indicator, plan limit approaching (80% SMS quota).
- **Destructive Red (`{colors.destructive}`)** — Irreversible actions, impersonation banner, failed payment requiring action.
- **Safeguarding Alert (`{colors.safeguarding-alert}`)** — Medical/allergy banners on children's teacher dashboard, ratio violation blocks. Used nowhere else — red means child safety, not generic error.
- **Surfaces** — `{colors.surface-base}` page background, `{colors.surface-raised}` cards and panels, `{colors.surface-muted}` table zebra/hover. Dark mode pairs provided for admin web extended sessions.

Contrast target: **WCAG 2.1 AA** minimum for all load-bearing text/background pairs. Safeguarding banner and impersonation banner verified at AAA where feasible.

## Typography

Body and UI chrome use **Inter** [ASSUMPTION] at `{typography.body}` (14px) — optimized for dense admin tables and low-end screen readability. `{typography.display}` reserved for onboarding wizard step titles, dashboard greeting, and empty-state headlines. `{typography.numeric}` with tabular figures for all currency and count displays (giving, offering sheets, reconciliation).

Mobile maps `{typography.body}` → platform Body; `{typography.display}` → Title 2 equivalent. System font scaling supported on mobile (PRD NFR).

Rules: never set long-form pastoral notes in `{typography.display}`; never use decorative serif — this is operational software, not liturgical print.

## Layout & Spacing

Admin web: **sidebar + content** from `lg` (1024px+). Content gutters `{spacing.gutter-desktop}` (24px). Data-dense modules (Finance, People directory) use full content width; onboarding wizard constrained to `max-w-2xl` for focus.

Mobile member app: single-column, bottom tab navigation (Give, Home, Events, Profile). Minimum touch target `{spacing.touch-min}` (44px) on all primary actions — critical for ushers and members on low-end Android.

Public giving page: single-column, amount keypad centered, fund selector above amount, payment method below — no multi-column on any viewport.

## Elevation & Depth

Minimal elevation — trust comes from clarity, not shadow depth. Cards use `{colors.border}` 1px border before shadow. Modals and sheets: subtle shadow on `{colors.surface-raised}` only. Finance reconciliation match/discrepancy uses **border colour** (`{components.reconciliation-match}` / `{components.reconciliation-discrepancy}`) as primary state signal, not animation.

## Shapes

Professional crispness: `{rounded.sm}` inputs, `{rounded.md}` buttons and cards, `{rounded.lg}` modals and mobile keypad keys. `{rounded.full}` reserved for status badges and offline dot indicator. No pill-shaped primary buttons — reads too consumer.

## Components

**Inherited from shadcn unchanged:** `Dialog`, `Sheet`, `DropdownMenu`, `Toast`, `Tabs`, `Avatar`, `Separator`, `Skeleton`, `Command` (admin global search).

**Brand-layer overrides:**

| Component | Visual spec |
|---|---|
| **Button (primary)** | `{components.button-primary}` — tenant fill, 44px min height on mobile breakpoints |
| **Onboarding timer** | `{components.onboarding-timer}` — elapsed time + step fraction; accent on current step |
| **Trial banner** | `{components.trial-banner}` — persistent below top bar during Growth trial |
| **Safeguarding banner** | `{components.safeguarding-banner}` — full-width, always visible on teacher roster when allergy/medical flag present |
| **Reconciliation panel** | Match = green border; discrepancy = red border + pale red fill — side-by-side dual-entry columns |
| **Offline indicator** | `{components.offline-indicator}` — compact pill in mobile status area |
| **Impersonation banner** | `{components.impersonation-banner}` — full-width top strip, platform operator only |
| **Give amount keypad** | `{components.give-amount-keypad}` — large numeric keys on `{keyBackground}`; amount display on `{displayBackground}`; visible `{focusRing}` on keyboard focus (not hover-only) |
| **PlanGuard modal** | `{components.plan-guard-modal}` — shadcn Dialog shell; limit meter `{limitMeterFill}` on `{limitMeterTrack}`; switches to `{limitMeterWarning}` at ≥80% quota |
| **Church branding preview** | `{components.church-branding-preview}` — live swatch of tenant primary on receipt/button surfaces; pass/fail label in `{passForeground}` / `{failForeground}` |
| **Person profile header** | Photo, name, lifecycle stage pill, engagement tier (when opted in), quick actions |
| **Data table** | Compact row height, `{components.data-table-row-hover}`, sticky header on scroll |

Receipt template (digital): church logo, `{colors.tenant-primary}` header rule, line items for pledged amount, gateway fee, platform fee (1%), net to church — all in `{typography.numeric}`.

## Do's and Don'ts

| Do | Don't |
|---|---|
| Apply tenant primary inside church-scoped surfaces | Use platform marketing colours inside tenant admin after branding upload |
| Use `{colors.safeguarding-alert}` only for child safety/medical | Use red for generic validation errors (use `{colors.destructive}`) |
| Show fee breakdown on every digital receipt | Hide platform or gateway fees — transparency is trust |
| Keep admin tables scannable — zebra, sticky headers, tabular nums | Decorative empty states with illustration-heavy marketing art |
| Skeleton loaders matching final layout dimensions | Spinners alone on dashboard primary views |
| Respect `{spacing.touch-min}` on mobile giving and check-in | Hover-only affordances on touch surfaces |
| Dark mode for admin web (long evening admin sessions) | Light-only finance screens that glare in dim church offices |
| Per-tenant logo on portal, app, receipts within 5 minutes | Generic OikoBase logo on member-facing surfaces post-setup |
| Block branding save when tenant primary fails WCAG AA contrast check | Allow low-contrast church colours on giving CTAs or receipts |

Spine wins on conflict with any mock, wireframe, or import.
