---
name: sdd-tdd-bootstrap
description: >-
  Bootstraps any new or existing project with a Spec-Driven and Test-Driven (SDD + TDD)
  engineering setup: GEMINI.md project rules, SPEC.md source of truth, hierarchical
  summary.md files in root and every major folder, .gitignore hygiene, and an
  orchestrator + subagent review workflow. Use when the user asks to set up a new
  project, initialize project structure/rules, or start a project with SDD + TDD
  and hierarchical summary.md files.
---

# Project Bootstrap: SDD + TDD + Hierarchical `summary.md`

Use this skill at the start of a project (or when standardizing an existing repo) to establish a clean, maintainable, spec-driven, and test-driven engineering workflow.

## Workflow Steps

### 1. Gather Project Scope (Ask Only What Is Missing)
Identify from the user's prompt (or ask briefly if unclear):
- Project goal and core capabilities
- Target language/runtime (default to **Python 3.12+ with `uv`/`.venv`, `orjson`, `ruff`, `mypy`, `pytest`** unless the user specifies another stack)
- Key interfaces (CLI, MCP server, HTTP API, library, etc.)

### 2. Scaffold Governance & Memory Files First
Before writing implementation code, create these three foundational documents at the repo root:

1. **`GEMINI.md`** — Project rules and engineering standards.
   - Start from [gemini-template.md](./references/gemini-template.md) and adapt the Toolchain & Verification section if the stack is not Python.
   - Must enforce: DRY/clarity, strict typing, small focused functions (`<= 5` params), structured logging (`stderr`, never `print()`), no bare `except:`, security/secrets hygiene, SDD + TDD, Orchestrator + Subagents, and hierarchical `summary.md` maintenance.

2. **`SPEC.md`** — Single source of truth for requirements, contracts, edge cases, and TDD phases.
   - Use the structure in [spec-and-summary-templates.md](./references/spec-and-summary-templates.md).
   - Break work into **Phase 1: Failing Tests (Red)**, **Phase 2: Minimal Implementation + Refactor (Green)**, and **Phase 3: Independent Subagent Review & Full Verification**.

3. **`summary.md`** (root) — Project memory for fast context recovery / `/resume`.
   - Include: Goal, Architecture & Key Decisions, Current Status, and links to folder-level `summary.md` files.

### 3. Scaffold Repo Hygiene & Folder `summary.md` Files
- Create `.gitignore` first (exclude `.venv/`, `.env`, `.env.*`, caches like `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `__pycache__/`, `*.log`, build artifacts, and any local auth/session directories).
- Create the package/source and test layout (`src/<package>/`, `tests/`, config such as `pyproject.toml`).
- Create a **`summary.md` inside each major folder** (e.g., `src/<package>/summary.md`, `tests/summary.md`) listing every file, its public interfaces, and invariants.
- **Invariant:** Whenever files, public interfaces, or project status change, update the affected folder `summary.md` and root `summary.md`.

### 4. Execute Spec-Driven & Test-Driven Development (SDD + TDD)
For the initial build and every subsequent feature or bugfix:
1. **Spec:** Update `SPEC.md` with the exact contract, bounds, and edge cases.
2. **Red:** Write discrete unit test files under `tests/` (Arrange-Act-Assert, mocked external I/O/network) and run tests to confirm they fail as expected.
3. **Green:** Implement the minimal clean code in `src/` to pass the tests.
4. **Refactor:** Eliminate duplication, check function size (`<= 5` params), verify docstrings and strict types.
5. **Verify:** Run the full verification suite after final edits (for Python: `pytest`, `mypy src tests`, `ruff check src tests`, `ruff format --check src tests`).

### 5. Orchestrator & Independent Subagent Review
- Keep the main conversation clean for architecture, planning, and user decisions.
- Delegate multi-file research, parallel test/module authoring, and **independent code review** to subagents (`research` / read-only subagent for final audit against `GEMINI.md` and `SPEC.md`).
- Address Critical/Major/Minor review findings using the same Red -> Green -> Verify loop before marking the milestone complete.
