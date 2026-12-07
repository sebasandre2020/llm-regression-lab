---
type: decisions
title: SDD Decision Log — llm-regression-lab
description: Append-only record of significant architectural, workflow, and constitution decisions.
tags: [sdd, decisions]
timestamp: 2026-12-06T19:45:00-05:00
topic: sdd
---

# SDD Decision Log — llm-regression-lab

## 2026-12-06 — Ratify project constitution v1.0.0 and review/branching policy

- **Status:** Accepted and ratified
- **Context:** Initial ASDD `constitution` phase after `rsc-harness` onboarding (`software`, `growing`, `--workflow branches`, `--emoji off`, targets `codex,gemini,opencode`).
- **Decisions and options considered:**
  1. **Quality bar (tipado y formato):**
     - *Considered:* `1A` (`ruff check` + `ruff format --check` + gradual `mypy src` + existing pytest/scaffold/Terraform gates, no fixed coverage floor yet), `1B` (`mypy --strict` + >= 80% coverage floor), `1C` (only existing CI checks).
     - *Chosen:* `1A` (recommended) — aligns with existing CI (`scaffold.yml`) while adding deterministic formatting and gradual typing without blocking early velocity.
  2. **Commit messages and PR merge strategy:**
     - *Considered:* `2A` (Conventional Commits without emojis, `feat/`/`fix/`/`chore/` branches, squash merge), `2B` (free imperative + merge commit), `2C` (Conventional Commits + rebase and merge).
     - *Chosen:* `2A` (recommended) — keeps `main` history linear, clean, and aligned with `.rsc/.no-emoji`.
  3. **Performance budgets (§7):**
     - *Considered:* `3A` (omit §7 in `v1.0.0` until milestone 3.6 load measurements; keep 1 MiB payload limit and proposed SLOs as reference in `docs/api/conventions.md`), `3B` (enforce proposed p95 SLOs immediately), `3C` (custom budget).
     - *Chosen:* `3A` (recommended) — avoids unmeasured claims and preserves `docs/validation.md` honesty rules.
  4. **Always-human paths and `REVIEW.md`:**
     - *Considered:* `4A` (require human review for `infra/postgres/`, `infra/terraform/`, `.github/workflows/`, `src/llm_regression_lab/api.py`, `src/llm_regression_lab/service.py` with nit cap 3, mirrored in `.rsc/sello-config.json` and `.rsc-risk.json`), `4B` (`REVIEW.md` informational only), `4C` (custom list).
     - *Chosen:* `4A` (recommended) — enforces tier 2 review on migrations, IaC, CI, auth, and release-gating paths.
  5. **Branch/PR automation policy:**
     - *Chosen:* Every `feat` and `fix` (and repository change) must use a new branch off `main` and a PR; green PRs not touching always-human paths may auto-merge via squash when authorized.
- **Outcome:** Ratified `02-DOCS/wiki/sdd/constitution.md` (`v1.0.0`), created `REVIEW.md`, `02-DOCS/wiki/index.md`, `.rsc-risk.json`, and `.rsc/sello-config.json`.
