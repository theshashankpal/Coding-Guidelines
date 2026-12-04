# Coding-Guidelines

Shared engineering rules, Spec-Driven & Test-Driven Development (SDD + TDD) workflows, hierarchical `summary.md` templates, and reusable agent skills for AI-assisted projects (Antigravity, Claude Code, Codex, and Cursor).

## Repository Layout

```text
Coding-Guidelines/
├── AGENTS.md                           # Universal cross-tool rules (Antigravity, Codex, Cursor)
├── GEMINI.md                           # Full Antigravity project template (Universal + Python)
├── CLAUDE.md                           # Claude Code project template
├── rules/
│   ├── universal.md                    # Modular always-on rule (SDD + TDD, summary.md, subagents)
│   └── python.md                       # Modular glob-triggered rule (*.py, pyproject.toml)
├── skills/
│   └── sdd-tdd-bootstrap/              # Reusable project-bootstrap skill
│       ├── SKILL.md
│       └── references/
│           ├── gemini-template.md
│           └── spec-and-summary-templates.md
├── templates/
│   ├── SPEC.md
│   ├── summary.md
│   ├── folder-summary.md
│   └── gitignore-python.txt
└── prompts/
    ├── bootstrap-antigravity.md
    └── bootstrap-claude.md
```

## Quick Start

### 1. Use Global Rules on Your Workstation (Antigravity)
Copy or symlink the modular rules into `~/.gemini/config/rules/` (or copy `AGENTS.md` to `~/.gemini/AGENTS.md`):

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config\rules" | Out-Null
Copy-Item .\rules\*.md "$HOME\.gemini\config\rules\"
```

Install the bootstrap skill globally so Antigravity discovers it in every project:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force .\skills\sdd-tdd-bootstrap "$HOME\.agents\skills\"
```

### 2. Use in Claude Code
- **Per-project:** Copy `CLAUDE.md` (and optionally `templates/SPEC.md` + `templates/summary.md`) into your project root.
- **Global:** Copy `CLAUDE.md` to `$HOME\.claude\CLAUDE.md`.

### 3. Share Per-Project with Any Team
Commit `AGENTS.md` (or `GEMINI.md` / `CLAUDE.md`), `SPEC.md`, and `summary.md` directly into each project repository so every collaborator and agent inherits the exact workflow automatically.
