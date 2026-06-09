# CLAUDE.md

This file documents the repository for AI assistants (Claude Code and similar tools).

## Project Overview

This is a newly initialized repository with minimal content. The README is written in Japanese and indicates the project is in its earliest stages. No application code, build system, tests, or CI/CD pipelines exist yet.

**Current tracked files:**
- `README.md` — brief Japanese-language notes; no technical specification yet

## Repository State

| Aspect | Status |
|---|---|
| Language / Framework | Not yet determined |
| Package manager | None |
| Build system | None |
| Test suite | None |
| CI/CD | None |
| Database | None |
| Docker / containers | None |

## Git Workflow

- Main integration branch: `main`
- Feature and task branches follow the pattern: `<actor>/<short-description>-<id>` (e.g. `claude/claude-md-docs-wKEyT`)
- Develop on the designated branch; commit with clear messages; push when complete
- Do **not** push to `main` directly without explicit permission

### Commit message style

Keep commit messages concise and in the imperative mood:
```
Add initial project structure
Fix typo in README
Update CLAUDE.md with build instructions
```

## Development Conventions (to be filled in as the project grows)

The sections below are placeholders. Update them as soon as the project gains concrete tooling.

### Running the project

_Not yet defined. Add the start command here once a runtime is chosen._

### Running tests

_Not yet defined. Add the test command here once a test framework is chosen._

### Linting / formatting

_Not yet defined. Add lint/format commands here once tooling is chosen._

### Environment variables

_Not yet defined. Add required env vars and a link to `.env.example` here._

## Working with AI Assistants

- Always read this file at the start of a session to get current project context.
- When the project structure changes significantly (new framework, new build tool, new test runner), update this file in the same commit.
- Prefer editing existing files over creating new ones unless a new file is clearly required.
- Do not add comments that explain *what* code does — only add a comment when the *why* is non-obvious.
- Do not create planning or analysis documents; keep decisions in commit messages or PR descriptions.
- Do not push to GitHub or create pull requests unless the user explicitly asks.
