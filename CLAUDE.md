# Project Guidelines (Claude Code)

When resuming a session or recovering after context compaction, read `summary.md` and `SPEC.md` first, then only the folder `summary.md` files relevant to the current task.

## Core Principles
- Prioritize clarity, correctness, and maintainability over cleverness.
- Write optimal, DRY code with no unnecessary complexity or dead code beyond what is needed.

## Code Quality & Typing
- Keep functions focused on a single responsibility, with `<= 5` parameters, early returns, and no mutable default arguments.
- Keep classes focused; keep constructors simple; use immutable/frozen data containers where appropriate.
- Annotate all function parameters and return types; avoid `Any` / `any` unless strictly necessary.
- Never use emojis or decorative unicode symbols in code or logs (except in tests explicitly testing multibyte characters).
- Include clear docstrings on public functions/classes/methods and comment *why*, not *what*.

## Error Handling & Security
- Never swallow exceptions silently; catch specific exceptions, log diagnostics to `stderr` (never `print()` in CLI/MCP `stdio` servers), and return clear structured errors.
- Always clean up resources via context managers or `try...finally`.
- Never commit `.env`, `.env.*`, cookies, tokens, logs, or local session state. Validate and sanitize external URLs (SSRF checks) and output paths (workspace confinement).

## Python Toolchain Defaults (adapt if using another stack)
- **Python 3.12+**, `uv` / `.venv` / `pyproject.toml`, `orjson` for JSON, `ruff` (88-char lines), `mypy` (`strict = true`), `pytest` + `pytest-asyncio` (Arrange-Act-Assert, mocked external I/O).
- Before finishing any task, verify all checks pass after the final edit (`pytest`, `mypy src tests`, `ruff check src tests`, `ruff format --check src tests`).

## Workflow: Orchestrator, Spec-Driven & TDD
- **Spec-Driven & Test-Driven (SDD + TDD)**:
  - Maintain `SPEC.md` as the source of truth for requirements, contracts, edge cases, and acceptance criteria.
  - For any feature or behavior change: update `SPEC.md` -> write/update failing tests first (Red) -> implement minimal code to pass (Green) -> refactor cleanly -> verify.
- **Orchestrator & Subagent Pattern**:
  - Keep the main conversation clean for planning, architecture, and user communication.
  - Delegate multi-file research, parallel module/test work, and an independent read-only subagent code review against `CLAUDE.md` and `SPEC.md` before finishing major milestones.
- **Hierarchical `summary.md` Files**:
  - Maintain a root `summary.md` (goals, architecture, decisions, current status, links to folder `summary.md` files) and a `summary.md` in every major folder describing its files, public interfaces, and invariants.
