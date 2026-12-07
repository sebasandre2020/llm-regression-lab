# Code Review Guide — llm-regression-lab

## Summary format

Always start the review with a single count line before any detail:
`<N> findings: <B> blockers, <K> nits`

## Nit cap

Report at most 3 nits per review. Drop any additional nits.

## What failure looks like here (blockers)

1. Cross-project leak: any SQL query, job lookup, or artifact access missing `project_id` or scope authorization.
2. Contract drift: API or schema changes in `src/` without regenerating `contracts/openapi.json` and `contracts/schemas.json` via `scripts/build_contract.py` or updating `Index.md`.
3. Non-additive migration: destructive or non-backward-compatible SQL change in `infra/postgres/`.
4. Fail-open gating: treating HTTP 200 or job `SUCCEEDED` as gate `PASS`, or accepting `NaN` / missing token usage instead of failing closed (`INCONCLUSIVE`).
5. Secret or paid-call leak: credentials in Git/Docker context, or offline tests invoking real paid providers.
6. Unmeasured claims: reporting unmeasured latency, cost, or quality metrics as verified results.
7. Workflow violation: direct push to `main`, emojis in commits/docs, or AI `Co-Authored-By` trailers.

## Paths to skip

- `contracts/openapi.json`, `contracts/schemas.json` (generated; check via `scripts/validate_scaffold.py` and review only for breaking schema changes)
- `requirements-local.lock`
- `.rsc/`, `.codex/`, `.gemini/`, `.opencode/`, `artifacts/`

## Always-human paths (no auto-merge without human review)

Enforced in `.rsc/sello-config.json` (`risk.raise`) and `.rsc-risk.json` for `rsc risk`:

- `infra/postgres/`
- `infra/terraform/`
- `.github/workflows/`
- `src/llm_regression_lab/api.py`
- `src/llm_regression_lab/service.py`
