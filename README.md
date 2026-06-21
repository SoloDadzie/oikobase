# OikoBase

Cloud-based, mobile-first, multi-tenant Church Management System (ChMS) for Ghana and West Africa — expandable globally.

**OikoBase** (*oikos* — household; *base* — foundation) is the central database and operational foundation for the church household. It unifies people, attendance, giving, events, small groups, communications, pastoral care, volunteers, children's ministry, multi-branch denomination management, reporting, and admin into one configurable SaaS workspace per church.

## Status

This repository currently holds **planning and implementation artifacts** for OikoBase. Application code (monorepo scaffold, API, web, mobile) is tracked in the sprint backlog and not yet implemented.

| Area | Location |
|------|----------|
| Product requirements | [`_bmad-output/planning-artifacts/prds/prd-oikobase-2026-06-20/`](_bmad-output/planning-artifacts/prds/prd-oikobase-2026-06-20/) |
| UX design | [`_bmad-output/planning-artifacts/ux-designs/ux-oikobase-2026-06-20/`](_bmad-output/planning-artifacts/ux-designs/ux-oikobase-2026-06-20/) |
| Architecture | [`_bmad-output/planning-artifacts/architecture.md`](_bmad-output/planning-artifacts/architecture.md) |
| Epics & stories | [`_bmad-output/planning-artifacts/epics.md`](_bmad-output/planning-artifacts/epics.md) |
| Sprint status | [`_bmad-output/implementation-artifacts/sprint-status.yaml`](_bmad-output/implementation-artifacts/sprint-status.yaml) |
| Source specification | [`docs/CHURCH MANAGEMENT SYSTEM (1).md`](docs/CHURCH%20MANAGEMENT%20SYSTEM%20(1).md) |

## Repository layout

```
oikobase/
├── .agents/              # Cursor agent skills (BMAD, WDS)
├── _bmad/                  # BMAD framework configuration
├── _bmad-output/         # Generated planning & implementation artifacts
├── design-artifacts/     # Design assets
└── docs/                 # Source documentation
```

## Branching (Gitflow)

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready releases |
| `develop` | Integration branch for completed features |
| `feature/*` | New work; merge into `develop` |
| `release/*` | Release preparation; merge into `main` and back into `develop` |
| `hotfix/*` | Urgent production fixes from `main` |

**Typical workflow**

```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-feature

# ... commit work ...

git checkout develop
git merge --no-ff feature/my-feature
git push origin develop
```

When ready to release, merge `develop` into `main` via a `release/*` branch or a tagged merge.

## License

TBD
