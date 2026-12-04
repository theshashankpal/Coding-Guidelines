# Antigravity Bootstrap Prompt

```text
Set up this project using a Spec-Driven and Test-Driven (SDD + TDD) workflow with hierarchical memory files:

1. Governance & Memory First (create before coding):
   - Create `GEMINI.md` at the repo root with strict engineering rules: clarity and DRYness, small single-responsibility functions (<= 5 params), early returns, strict typing (no `Any`), Google-style docstrings, structured logging to `stderr` (never `print()`), no bare `except:`, and security hygiene (never commit `.env*`, cookies, tokens, logs, or local session state). Adapt the toolchain section to the project stack (default for Python: Python 3.12+, `uv`/`.venv`, `pyproject.toml`, `orjson`, `ruff`, `mypy --strict`, `pytest`).
   - Create `SPEC.md` as the single source of truth for functional requirements, public interfaces, bounds/edge cases, and a 3-phase TDD plan (Phase 1: failing tests, Phase 2: minimal code + refactor, Phase 3: independent code review + verification).
   - Create root `summary.md` (Goal, Architecture & Key Decisions, Current Status, links to folder summaries) and a `summary.md` inside every major folder (`src/<pkg>/summary.md`, `tests/summary.md`, etc.) documenting its files, public interfaces, and invariants.
   - Create `.gitignore` first to exclude virtualenvs, secrets, caches, logs, and test output artifacts.

2. Workflow Rules for All Work:
   - Strictly follow: update `SPEC.md` -> write/update failing tests first (Red) -> implement minimal code to pass (Green) -> refactor cleanly -> update affected `summary.md` files -> run the full test, type-check, lint, and format suite after the final edit.
   - Use an orchestrator + subagent pattern: keep the main context focused on architecture and planning, delegate parallel/multi-file work when appropriate, and finish every milestone with an independent read-only Code Reviewer subagent audit against `GEMINI.md` and `SPEC.md`.

First, propose the `SPEC.md`, folder layout, and `GEMINI.md` for: <DESCRIBE YOUR PROJECT HERE>.
```
