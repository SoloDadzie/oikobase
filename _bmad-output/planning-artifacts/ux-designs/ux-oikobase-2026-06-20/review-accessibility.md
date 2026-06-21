# Accessibility Review — oikobase (re-validation)

## Overall verdict

**Prior high-severity findings: cleared.** Church Settings WCAG AA contrast gate and public giving keypad keyboard/screen-reader contract are now committed in both spines with resolving DESIGN tokens. Biometric fallback documented. Remaining items are **medium/low** — dual-entry colour-independence, engagement tier non-colour cues, admin table keyboard scroll — suitable for architecture NFRs or story acceptance, not UX phase-blockers.

## Prior high — cleared

| Finding | Resolution verified |
|---|---|
| Runtime tenant-primary contrast unverified | `{components.church-branding-preview}` + save blocked on AA fail (`DESIGN.md` §Colors, Do's; `EXPERIENCE.md` Church branding settings, Accessibility Floor) |
| Public giving keypad — no keyboard/screen-reader spec | Interaction Primitives: tab order, digit keys, `aria-live="polite"`, key labels, CTA naming, `{components.give-amount-keypad.focusRing}` (`EXPERIENCE.md` §Public giving, Accessibility Floor) |

## Remaining findings

### High (0)

*(none)*

### Medium (5)

- **medium** Dual-entry discrepancy may still rely on colour alone (`EXPERIENCE.md` State Patterns "red discrepancy panel" vs Accessibility Floor "not colour alone"). *Fix at story-dev:* icon + text + `aria-live` on match/mismatch.
- **medium** Engagement tier badges — no non-colour differentiation spec in DESIGN. *Fix at Update or architecture:* tier icons/text always visible.
- **medium** Admin table horizontal scroll — keyboard access to off-screen columns not specified (`EXPERIENCE.md` §Responsive). *Fix at architecture NFR.*
- **medium** Dark mode semantic tokens incomplete — dark-mode a11y claim ahead of token coverage (`DESIGN.md` §Colors). *Fix before dark-mode epic.*
- **medium** Safeguarding banner acknowledgment — focus trap/`role="alertdialog"` not fully specified. *Fix at story-dev on Module J.*

### Low (3)

- **low** MoMo pending — no `aria-live` on status transition to failed.
- **low** Ratio violation block — add `role="alert"`.
- **low** Global search — visible keyboard-free alternative to ⌘K.

## Positive patterns (preserve)

- Contrast gate on tenant branding before save — strong regulated-SaaS pattern.
- Guest giving keypad fully specified — UJ-2 unblocked for a11y acceptance criteria.
- PIN/password biometric fallback documented.
- PlanGuard modal focus trap in Accessibility Floor.
