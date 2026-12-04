---
trigger: glob
globs: "*.py, pyproject.toml"
description: "Python 3.12+ toolchain, strict typing, ruff, mypy, pytest, async/Playwright/MCP conventions."
---

# Python Engineering Standards

## Toolchain & Runtime
- **Python 3.12+**: Use modern syntax (`T | None`, `list[str]`, `dict[str, object]`, `pathlib.Path`).
- **Package management**: Use `uv` with `.venv` and `pyproject.toml`.
- **JSON**: Use `orjson` for JSON serialization and deserialization.
- **Linting & Formatting**: Use `ruff` (88-char line length, 4-space indentation, double quotes, sorted imports).
- **Type Checking**: Run `mypy` (`strict = true`) and resolve all type errors.
- **Logging**: Log errors and diagnostics via `logging` (`logger.error` / `stderr`), never `print()`.

## Style, Typing & Docstrings
- Use descriptive `snake_case` for functions/variables, `PascalCase` for classes, and `UPPER_CASE` for constants.
- Annotate all function parameters and return types; avoid `Any` unless strictly necessary.
- Use `@dataclass` for data containers and `@property` for computed attributes.
- Use `is` / `is not` when comparing with `None`, `True`, or `False`.
- Never use bare `except:`.
- Include Google-style docstrings (`Args:`, `Returns:`, `Raises:`) on all public functions, classes, and methods.

## Async, Playwright & MCP Conventions
- **Async-first**: Use `asyncio`, `playwright.async_api`, and `httpx.AsyncClient`. Never block the event loop with synchronous I/O or `time.sleep()`.
- **Persistent profile**: Store browser state in `.browser-profile/` (git-ignored) and support `WEBACCESS_PROFILE_DIR` if shared across workspaces.
- **Resource cleanup**: Close temporary `Page` objects in `finally` blocks; guard shared browser/HTTP clients with `asyncio.Lock`.
- **No anti-bot evasion**: Never implement CAPTCHA solving or anti-bot bypasses; rely on standard Playwright rendering and user-authenticated sessions.
- **MCP `stdio` safety**: Never write to `stdout` when running over `stdio` transport; log to `stderr` only and bound oversized outputs.

## Testing & Verification
- Use `pytest` and `pytest-asyncio` following the Arrange-Act-Assert pattern.
- Save unit tests in discrete files under `tests/` and mock network/Playwright dependencies for fast, deterministic runs.
- Before finishing, verify:
  - `pytest` passes
  - `mypy src tests` passes
  - `ruff check src tests` and `ruff format --check src tests` pass
