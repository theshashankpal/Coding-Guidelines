# `SPEC.md` Template

```markdown
# <Project Name> Specification & TDD Plan

## 1. Functional Specification

### 1.1 <Module / Component Name> (`<file.py>`)
- Public contract, inputs, bounds/validation rules, and error behavior.
- Invariants and security constraints.

## 2. TDD Execution Plan (Red -> Green -> Refactor -> Review)

### Phase 1: Test Suite Specification (`tests/`)
- `tests/test_<module>.py`: list exact behaviors, edge cases, and failure modes to test.

### Phase 2: Red -> Green -> Refactor
- Run tests to confirm Red -> implement minimal code for Green -> refactor for DRYness/typing.
- Update folder `summary.md` files and root `summary.md`.

### Phase 3: Independent Subagent Review & Verification
- Delegate to a read-only Code Reviewer subagent to audit `src/` and `tests/` against `GEMINI.md` and `SPEC.md`.
- Fix any findings via TDD and re-verify full test, type-check, lint, and format suite.
```

---

# Root `summary.md` Template

```markdown
# <Project Name> Project Summary

## Goal
One-sentence summary of what the project does and its runtime/constraints.

## Architecture & Key Decisions
- **Runtime**: ...
- **Key Modules / Patterns**: ...
- **Safety / Invariants**: ...

## Current Status
- Completed milestones and current state.
- Pending items (if any).

## Folder Summaries
- [src/<pkg>/summary.md](src/<pkg>/summary.md) — Core package modules and invariants.
- [tests/summary.md](tests/summary.md) — Unit test suite and mocking invariants.
```

---

# Folder `summary.md` Template

```markdown
# `<folder>/` Summary

## Modules / Files
- `<file_a.py>` — Purpose, key classes/functions, and public interfaces.
- `<file_b.py>` — Purpose, key classes/functions, and public interfaces.

## Invariants
- Key constraints that must always hold inside this folder (e.g., no stdout writes, all external I/O mocked in tests, strict typing).
```
