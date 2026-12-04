# Universal Engineering Guidelines

## Core Principles
- Prioritize clarity, correctness, and maintainability over cleverness.
- Write optimal, DRY code with no unnecessary complexity or dead code beyond what is needed.

## Code Quality & Structure
- Keep functions focused on a single responsibility, with `<= 5` parameters, early returns, and no mutable default arguments.
- Keep classes focused; keep constructors simple; separate pure data containers from stateful orchestration.
- Handle variants uniformly (mappings, tables, shared helpers) rather than duplicating logic across branches.
- Never use emojis or decorative unicode symbols in source code or logs (except tests explicitly testing multibyte characters).
- Document public interfaces clearly and comment *why*, not *what*.

## Error Handling & Security
- Never silently swallow exceptions without logging.
- Catch specific exceptions and return clear, structured error messages.
- Always clean up resources (files, sockets, DB connections, browser pages) via context managers or `try...finally`.
- Never commit `.env`, `.env.*`, cookies, tokens, logs, or local session directories.
- Validate and sanitize all external inputs, URLs (protect against SSRF to private/local IPs), and output file paths (prevent path traversal outside the workspace).

## Workflow: Orchestrator, Spec-Driven & TDD
- **Spec-Driven & Test-Driven (SDD + TDD)**:
  - Maintain `SPEC.md` as the source of truth for requirements, contracts, edge cases, and acceptance criteria.
  - For new features or behavior changes: update `SPEC.md` -> write/update failing tests first (Red) -> implement minimal code to pass (Green) -> refactor cleanly -> run the full test, type-check, lint, and format suite after the final edit.
- **Orchestrator & Subagent Pattern**:
  - Keep the main conversation context clean for planning, architecture, and user communication.
  - Delegate multi-file research, parallel test/module implementation, and independent code review/verification to subagents; skip delegation for trivial 1-2 line edits.
- **Hierarchical `summary.md` Files**:
  - Maintain a root `summary.md` with project goals, architecture, key decisions, current status, and links to folder `summary.md` files.
  - Maintain a `summary.md` inside each major folder (e.g., `src/<pkg>/summary.md`, `tests/summary.md`) describing its files, public interfaces, and invariants so `/resume` or post-compaction recovery only reads what is needed.
