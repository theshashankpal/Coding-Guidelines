# Project Guidelines (Antigravity)

## Core Principles
- Prioritize clarity, correctness, and maintainability over cleverness.
- Write optimal, DRY code with no unnecessary complexity or dead code beyond what is needed.

## Toolchain & Runtime (Python Default — adapt per project)
- **Python 3.12+**: Use modern syntax (`T | None`, `list[str]`, `dict[str, object]`, `pathlib.Path`).
- **Package management**: Use `uv` with `.venv` and `pyproject.toml`.
- **JSON**: Use `orjson` for JSON serialization and deserialization.
- **Linting & Formatting**: Use `ruff` (88-char line length, 4-space indentation, double quotes, sorted imports).
- **Type Checking**: Run `mypy` (`strict = true`) and resolve all type errors.
- **Logging**: Log errors and diagnostics via `logging` (`logger.error` / `stderr`), never `print()`.

## Code Style & Typing
- Use descriptive `snake_case` for functions/variables, `PascalCase` for classes, and `UPPER_CASE` for constants.
- Never use emojis or decorative unicode symbols in code or logs (except in tests explicitly testing multibyte characters).
- Annotate all function parameters and return types; avoid `Any` unless strictly necessary.
- Keep functions focused on a single responsibility, with `<= 5` parameters, early returns, and no mutable default arguments.
- Keep classes focused; keep `__init__` simple; use `@dataclass` for data containers and `@property` for computed attributes.
- Use `is` / `is not` when comparing with `None`, `True`, or `False`.

## Docstrings
- Include Google-style docstrings (`Args:`, `Returns:`, `Raises:`) on all public functions, classes, and methods.
- Comment *why*, not *what*.

## Error Handling & Security
- Never use bare `except:` or silently swallow exceptions without logging.
- Catch specific exceptions and return clear, structured error messages.
- Use context managers (`with` / `async with`) or `try...finally` for resource cleanup.
- Never commit `.env`, `.env.*`, cookies, tokens, logs, or local browser profiles. Validate/sanitize URLs (including SSRF public-IP checks) and output paths.

## Async, Playwright & MCP Conventions (when applicable)
- **Async-first**: Use `asyncio`, `playwright.async_api`, and `httpx.AsyncClient`. Never block the event loop with synchronous I/O or `time.sleep()`.
- **Persistent profile**: Store browser state in `.browser-profile/` (git-ignored) so users can log in once and reuse sessions.
- **Resource cleanup**: Always close temporary `Page` objects in `finally` blocks while keeping the shared `BrowserContext` healthy; guard shared browser access with `asyncio.Lock`.
- **Resilience**: Use explicit Playwright waits (`wait_for_selector`, `wait_for_load_state`) with sensible timeouts.
- **No anti-bot evasion**: Do not implement CAPTCHA solving or anti-bot bypasses; rely on standard Playwright rendering and user-authenticated sessions.
- **MCP `stdio` safety**: Never write to `stdout` when running over `stdio` transport; log to `stderr` only. Bound/truncate oversized responses.

## Testing & Verification
- Use `pytest` and `pytest-asyncio` following the Arrange-Act-Assert pattern.
- Save unit tests in discrete files under `tests/` and mock external network/Playwright dependencies for fast, deterministic runs.
- Keep test output artifacts in a git-ignored directory if generated.
- Before finishing, verify:
  - `pytest` passes (`.venv\Scripts\pytest.exe` or `uv run pytest`)
  - `mypy src tests` passes
  - `ruff check src tests` and `ruff format --check src tests` pass

## Workflow: Orchestrator, Spec-Driven & TDD
- **Spec-Driven & Test-Driven (SDD + TDD)**:
  - Maintain `SPEC.md` as the source of truth for requirements, tool contracts, edge cases, and acceptance criteria.
  - For new features or behavior changes: update `SPEC.md` -> write/update failing tests first (Red) -> implement minimal code to pass (Green) -> refactor cleanly -> verify (`pytest`, `mypy`, `ruff`).
- **Orchestrator & Subagent Pattern**:
  - Keep the main conversation context clean for planning, architecture, and user communication.
  - Delegate multi-file research, parallel test/module implementation, and independent code review/verification to subagents; skip delegation for trivial 1-2 line edits.
- **Hierarchical `summary.md` Files**:
  - Maintain a root `summary.md` with project goals, architecture, key decisions, current status, and links to folder `summary.md` files.
  - Maintain a `summary.md` inside each major folder (e.g., `src/<pkg>/summary.md`, `tests/summary.md`) describing its files, public interfaces, and invariants so post-compaction recovery only reads what is needed.
