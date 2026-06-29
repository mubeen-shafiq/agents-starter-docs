# AI Coding Starter Guide

This repository contains starter `AGENTS.md` files for guiding AI coding agents to work in your preferred style.

Your default coding preference is:

* Think before coding.
* Inspect the existing project before making assumptions.
* Make the minimum sufficient change.
* Keep frontend and backend architecture separate.
* Preserve dependency boundaries.
* Add or update tests when behavior changes.
* Run real validation before claiming work is done.
* Report assumptions, skipped checks, and remaining risks honestly.

The templates are intentionally strict. They are meant to make AI agents slower at the beginning of a task and more reliable by the end.

## Repository Contents

```text
agents-starter-docs/
+-- AGENTS.md
+-- README.md
+-- frontend/
|   +-- AGENTS.md
|   +-- CUSTOMIZATION.md
|   +-- docs/
|   +-- examples/
+-- backend/
    +-- AGENTS.md
    +-- CUSTOMIZATION.md
    +-- docs/
    +-- examples/
```

Use the files like this:

* `AGENTS.md` defines universal rules for editing this template repository.
* `frontend/AGENTS.md` defines your frontend coding preferences.
* `frontend/CUSTOMIZATION.md` lists frontend values that must be replaced per project.
* `frontend/docs/` contains focused frontend reference docs.
* `frontend/examples/` contains Markdown frontend architecture examples.
* `backend/AGENTS.md` defines your backend coding preferences.
* `backend/CUSTOMIZATION.md` lists backend values that must be replaced per project.
* `backend/docs/` contains focused backend reference docs.
* `backend/examples/` contains Markdown backend architecture examples.

In real projects, copy the relevant files into the matching locations.

## How To Use These Templates

### Frontend-only project

For a React, TypeScript, Vite, or Next.js project:

```text
my-frontend-app/
+-- AGENTS.md
+-- CUSTOMIZATION.md
+-- docs/
+-- examples/
```

Copy `frontend/AGENTS.md` to the project root as `AGENTS.md`, then copy the frontend customization guide, docs, and examples beside it.

Use this when the repository contains only frontend code.

### Backend-only project

For a NestJS, TypeORM, PostgreSQL, Redis, and BullMQ project:

```text
my-backend-app/
+-- AGENTS.md
+-- CUSTOMIZATION.md
+-- docs/
+-- examples/
```

Copy `backend/AGENTS.md` to the project root as `AGENTS.md`, then copy the backend customization guide, docs, and examples beside it.

Use this when the repository contains only backend code.

### Full-stack monorepo

For a repository with both frontend and backend apps:

```text
my-product/
+-- AGENTS.md
+-- frontend/
|   +-- AGENTS.md
|   +-- CUSTOMIZATION.md
|   +-- docs/
|   +-- examples/
+-- backend/
    +-- AGENTS.md
    +-- CUSTOMIZATION.md
    +-- docs/
    +-- examples/
```

Use:

* a short root `AGENTS.md` for universal workflow rules
* `frontend/AGENTS.md` for frontend architecture
* `frontend/CUSTOMIZATION.md`, `frontend/docs/`, and `frontend/examples/` for frontend adoption details
* `backend/AGENTS.md` for backend architecture
* `backend/CUSTOMIZATION.md`, `backend/docs/`, and `backend/examples/` for backend adoption details

The nearest `AGENTS.md` should win. Frontend rules should not leak into backend code, and backend Clean Architecture should not be forced onto frontend code.

## Customize Before Using

Before putting a template into a real project, replace generic assumptions with project-specific facts.

At minimum, define:

* project name and purpose
* package manager
* Node.js version
* framework versions
* source directory
* path aliases
* dev command
* build command
* type-check command
* lint command
* test commands
* formatting command
* deployment target
* protected files
* generated files
* allowed and prohibited dependencies

For backend projects, also define:

* database migration commands
* database reset commands
* authentication model
* authorization model
* transaction approach
* Redis usage
* BullMQ queue names and reliability expectations
* integration providers
* secret-handling rules

For frontend projects, also define:

* router type
* rendering model
* UI library
* styling system
* server-state library
* form library
* validation library
* supported browsers
* responsive breakpoints
* accessibility expectations

Do not leave realistic-looking fake commands in the final project. If a command is unknown, mark it as unknown and ask the AI agent to inspect the repository before using it.

## Your AI Working Style

Ask the agent to work in this order:

1. Read the applicable `AGENTS.md`.
2. Inspect nearby code, tests, configuration, and package versions.
3. Identify the owning module, feature, layer, or component.
4. Define success criteria.
5. Ask one focused clarification question only if ambiguity materially affects the result.
6. Implement the smallest correct change.
7. Add or update tests when behavior changes.
8. Run the smallest relevant validation commands.
9. Review the diff.
10. Report what changed, what was validated, and what was skipped.

This workflow is useful because it makes the agent prove it understands the project before it starts editing.

## Prompt Patterns

Use prompts like these when asking AI to code.

### General implementation

```text
Read the applicable AGENTS.md first. Inspect the existing code and tests before editing.
Implement the smallest change that satisfies this requirement:

{describe the requirement}

Preserve existing architecture and naming conventions. Add or update tests if behavior changes.
Run the relevant validation commands and tell me exactly what passed or was skipped.
```

### Bug fix

```text
Read the applicable AGENTS.md first. Reproduce or identify the bug before changing code.
Fix this issue:

{describe the bug}

Prefer a focused patch. Add a regression test when practical.
Do not refactor unrelated code. Report the root cause and validation results.
```

### Frontend feature

```text
Use the frontend AGENTS.md. Keep the route thin and place feature behavior inside the owning module.
Add this UI behavior:

{describe the behavior}

Use existing shared UI primitives, existing state libraries, and existing styling conventions.
Verify loading, error, empty, success, and responsive states where relevant.
```

### Backend feature

```text
Use the backend AGENTS.md. Preserve Clean Architecture boundaries and command-query separation.
Add this backend behavior:

{describe the behavior}

Controllers must stay thin. Business rules belong in domain/application code.
Use ports for persistence, Redis, BullMQ, and third-party integrations.
Add relevant tests and report database, queue, security, and validation implications.
```

### Code review

```text
Review this change using the applicable AGENTS.md.
Prioritize bugs, architectural boundary violations, security issues, missing tests, and behavior regressions.
Give findings first with file and line references.
Do not rewrite the code unless I ask.
```

### Refactor

```text
Read the applicable AGENTS.md and inspect current behavior before editing.
Refactor this area:

{describe the area}

Do not change external behavior unless explicitly required.
Keep the diff focused and run tests that prove behavior stayed the same.
```

## Frontend Preferences Summary

Your frontend template favors practical modular frontend architecture.

The AI should:

* keep route files thin
* put product behavior in modules and features
* keep shared UI free of feature-specific business logic
* use repositories for API transport and DTO mapping
* use query and mutation hooks for server-state behavior
* keep local UI state local
* use URL state for shareable filters, pagination, tabs, and search
* use existing UI primitives before creating new ones
* preserve accessibility and responsive behavior
* avoid backend-style ports, adapters, command classes, use-case classes, and infrastructure folders unless the project already uses them

The frontend golden path is:

```text
Route
    -> Feature Page
    -> Query or Mutation Hook
    -> API Repository
    -> DTO Mapper
    -> Internal Entity
    -> Feature Component
    -> Shared UI
```

## Backend Preferences Summary

Your backend template favors modular Clean Architecture.

The AI should:

* keep controllers thin
* separate commands from queries
* place business rules in domain or application code
* keep domain code independent of NestJS, TypeORM, Redis, BullMQ, HTTP, and SDKs
* access persistence through repository ports
* access Redis, queues, and third-party SDKs through ports and adapters
* use explicit DTOs, presenters, mappers, and error translation
* define transaction boundaries clearly
* use migrations for schema changes
* define retry, idempotency, timeout, and failure behavior for queues and integrations
* consider security, authorization, data ownership, and logging on every backend change

The backend golden path is:

```text
HTTP Controller
    -> Command or Query
    -> Use Case
    -> Port
    -> Infrastructure Adapter
    -> Domain or Response Result
```

## What To Tell The AI Not To Do

These are the most important guardrails to repeat in prompts for risky work:

* Do not guess about material requirements.
* Do not apply backend architecture to frontend code.
* Do not put business logic in controllers.
* Do not call TypeORM, Redis, BullMQ, or third-party SDKs from application/domain code.
* Do not call raw APIs directly from components.
* Do not add dependencies or upgrade packages without approval.
* Do not change public API contracts silently.
* Do not change database schema without a migration plan.
* Do not add broad abstractions for one use case.
* Do not refactor unrelated code.
* Do not weaken TypeScript, linting, or tests to make code pass.
* Do not claim tests passed unless they were actually run.
* Do not add secrets, realistic credentials, or private values.

## Definition Of Done For AI Tasks

Ask the agent to finish with:

* files changed
* behavior implemented
* architectural decisions made
* assumptions followed
* validation commands run
* checks skipped and why
* tests added or not added
* risks or follow-up work

A good final response should be short, specific, and honest. It should not claim that `AGENTS.md` guarantees perfect AI output. The files improve consistency, but code review, tests, and project-specific judgment are still required.

## Maintenance Notes

Keep these templates focused on instructions that change agent behavior.

Prefer adding:

* concrete placement rules
* dependency rules
* verification rules
* naming rules
* examples that follow the documented architecture

Avoid adding:

* long theory sections
* duplicate instructions across files
* tool-specific copies of the same rules
* fake project commands
* empty folders
* speculative framework support

When a rule applies to all projects, put it in the root template. When a rule applies only to frontend or backend work, put it in the matching nested template.
