# <Project Name> Specification & TDD Plan

## 1. Functional Specification

### 1.1 <Component / Module> (`<file>`)
- Public contracts, inputs, bounds/validation rules, and error handling.
- Invariants and security constraints.

---

## 2. TDD Execution Plan (Red -> Green -> Refactor -> Review)

### Phase 1: Test Suite Specification (`tests/`)
- `tests/test_<module>.py`: list expected behaviors, edge cases, and failure modes.

### Phase 2: Red -> Green -> Refactor
- Run tests to confirm Red -> implement minimal code to pass (Green) -> refactor for DRYness and strict typing.
- Update folder `summary.md` files and root `summary.md`.

### Phase 3: Independent Subagent Review & Verification
- Delegate to a read-only Code Reviewer subagent to audit `src/` and `tests/` against project guidelines and `SPEC.md`.
- Fix any findings via TDD and verify the full test, type-check, lint, and format suite.
