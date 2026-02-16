# CLAUDE.md — AI Assistant Guide for reagent-service

## Project Overview

**Repository**: `reagent-service` (also referenced as `hey_agent_service`)
**Status**: Initial / greenfield — the repository has been created but does not yet contain application source code, build configuration, or CI/CD pipelines.

## Repository Structure

```
reagent-service/
├── README.md        # Project title only ("hey_agent_service")
└── CLAUDE.md        # This file — AI assistant guide
```

## Current State

- The repository contains a single initial commit on the `master` branch.
- The default remote branch is `origin/main`.
- No programming language, framework, or build system has been chosen yet.
- No source code, tests, dependencies, Docker configuration, or CI/CD pipelines exist.

## Git Conventions

- **Default branch**: `main` (remote) / `master` (local initial)
- **Remote**: `origin` pointing to the project Git server
- **Branch naming**: Feature branches should use descriptive names (e.g., `feature/add-auth`, `fix/connection-timeout`)

## Development Workflow

> **Note**: The following sections are placeholders. Update them as the project takes shape.

### Build & Run

No build system configured yet. When one is added, document:
- How to install dependencies
- How to build the project
- How to run the application locally
- Required environment variables or configuration files

### Testing

No test framework configured yet. When one is added, document:
- How to run the full test suite
- How to run a single test
- Test naming conventions
- Expected test coverage standards

### Linting & Formatting

No linter or formatter configured yet. When one is added, document:
- How to run the linter
- How to auto-format code
- Configuration file locations

### CI/CD

No CI/CD pipeline configured yet. When one is added, document:
- Pipeline stages and triggers
- Required secrets or environment variables
- Deployment process

## Conventions for AI Assistants

1. **Read before writing** — Always read existing files before proposing changes.
2. **Minimal changes** — Only make changes that are directly requested. Avoid unnecessary refactoring or feature additions.
3. **No secrets in code** — Never commit credentials, API keys, or sensitive configuration values.
4. **Follow existing patterns** — Once source code exists, match the established coding style, naming conventions, and project structure.
5. **Update this file** — When adding significant infrastructure (build system, CI/CD, test framework, Docker), update the relevant sections of this CLAUDE.md.
