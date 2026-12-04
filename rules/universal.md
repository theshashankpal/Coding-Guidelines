---
trigger: always_on
description: "Universal engineering principles, SDD + TDD workflow, hierarchical summary.md maintenance, and orchestrator + subagent review rules."
---

# Universal Engineering & Workflow Rules

## Core Principles
- Prioritize clarity, correctness, and maintainability over cleverness.
- Write optimal, DRY code with no unnecessary complexity or dead code beyond what is needed.
- Keep functions focused on a single responsibility, with `<= 5` parameters, early returns, and no mutable default arguments.
- Never use emojis or decorative unicode symbols in code or logs (except tests explicitly testing multibyte characters).
- Comment *why*, not *what*.

## Error Handling & Security
- Never silently swallow exceptions without logging.
- Catch specific exceptions and return clear, structured error messages.
- Use context managers or `try...finally` for resource cleanup.
- Never commit `.env`, `.env.*`, cookies, tokens, logs, or local session directories.
- Validate/sanitize external URLs (block private/local IPs) and output paths (stay inside the workspace).

## Workflow: Orchestrator, Spec-Driven & TDD
- **Spec-Driven & Test-Driven (SDD + TDD)**:
  - Maintain `SPEC.md` as the source of truth for requirements, contracts, edge cases, and acceptance criteria.
  - For new features or behavior changes: update `SPEC.md` -> write/update failing tests first (Red) -> implement minimal code to pass (Green) -> refactor cleanly -> verify full test/type/lint checks after the final edit.
- **Orchestrator & Subagent Pattern**:
  - Keep the main conversation context clean for planning, architecture, and user communication.
  - Delegate multi-file research, parallel test/module implementation, and independent read-only code review against `GEMINI.md` and `SPEC.md`.
- **Hierarchical `summary.md` Files**:
  - Maintain a root `summary.md` with project goals, architecture, key decisions, current status, and links to folder `summary.md` files.
  - Maintain a `summary.md` inside each major folder describing its files, public interfaces, and invariants.
