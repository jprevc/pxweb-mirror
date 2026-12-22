# pxweb

## Agent skills

### Issue tracker

Issues and PRs live in the private Forgejo project jprevc/pxweb, used through the `fj` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Uses five triage labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Only `ready-for-agent` starts a run. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one root `GLOSSARY.md` plus `docs/adr/`. See `docs/agents/domain.md`.

### Checks

The checks CI runs (`.github/workflows/ci.yml`): `uv run ruff check . && uv run ruff format --check . && uv run mypy . && uv run pytest`. While iterating, run one test file: `uv run pytest tests/<file>.py`.

### Coding standards

The Python standards every change follows are in `CODING_STANDARDS.md`.
