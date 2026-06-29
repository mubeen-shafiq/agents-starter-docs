# AGENTS.md

## Repository Purpose

This repository contains reusable `AGENTS.md` starter templates for AI-assisted software development.

The repository currently provides:

* `frontend/AGENTS.md` for React, TypeScript, Vite, and Next.js projects
* `frontend/CUSTOMIZATION.md`, `frontend/docs/`, and `frontend/examples/` for frontend adoption guidance
* `backend/AGENTS.md` for NestJS, TypeORM, PostgreSQL, Redis, and BullMQ projects
* `backend/CUSTOMIZATION.md`, `backend/docs/`, and `backend/examples/` for backend adoption guidance

These files are templates. They must be reviewed and customized before being copied into a production project.

---

## Instruction Scope

Apply instructions according to the file being modified.

* Files under `frontend/` follow `frontend/AGENTS.md`.
* Files under `backend/` follow `backend/AGENTS.md`.
* This root `AGENTS.md` applies to the entire repository.
* The nearest applicable `AGENTS.md` has priority over broader instructions.
* Explicit user requirements have priority over repository instructions.

Do not apply frontend architectural rules to backend files.

Do not apply backend architectural rules to frontend files.

When changing both templates, verify that the requested rule is genuinely applicable to both.

---

## Core Working Rules

Follow these four rules for every task.

### 1. Think Before Coding

Before making changes:

1. Read the complete user request.
2. Read the applicable `AGENTS.md`.
3. Inspect nearby files and existing conventions.
4. Identify which template owns the requested change.
5. Identify conflicts, assumptions, and missing information.
6. Define the expected result before editing.

Do not guess about material requirements.

Before asking a clarification question:

1. Inspect the repository.
2. Search existing instructions and examples.
3. Check whether an established convention already answers the question.
4. Ask one consolidated question only when ambiguity materially affects the result.

Material ambiguity includes:

* Architectural boundaries
* Supported technologies
* Public template behavior
* Security requirements
* Validation requirements
* Tool compatibility
* Backward compatibility
* The intended meaning of an instruction

For low-risk details, follow the nearest established convention and report the assumption.

### 2. Prefer the Minimum Sufficient Solution

Implement only what is required.

Do not add:

* Unrequested features
* Speculative abstractions
* Extra framework support
* Duplicate documentation
* Placeholder files without a defined purpose
* New architectural patterns without a concrete need
* Tool-specific instructions unless the tool needs them

Prefer concise, explicit, testable instructions over long theoretical explanations.

Each rule should answer at least one of these questions:

* What must the agent do?
* What must the agent not do?
* Where should code be placed?
* How should the result be verified?
* When must the agent ask for clarification?

Remove instructions that do not change agent behavior.

### 3. Make Surgical Changes

Every changed line must be related to the current request.

Do not:

* Rewrite unrelated sections
* Reformat unrelated files
* Rename unrelated headings
* Change both templates when only one is affected
* Introduce broad repository restructuring without approval
* Perform unrelated cleanup
* Replace established terminology without a reason
* Remove useful constraints while simplifying prose

Preserve the intent of existing instructions.

Report unrelated problems instead of fixing them silently.

### 4. Work Toward Verifiable Goals

Before editing, translate the task into observable success criteria.

Examples:

* “Add Codex support” means Codex can determine which nested `AGENTS.md` applies.
* “Improve customization” means project-specific placeholders are clearly marked.
* “Add an example” means the example follows the architecture documented by the template.
* “Reduce ambiguity” means conflicting or vague instructions are replaced by explicit rules.

Never report that validation passed unless the relevant checks were actually performed.

---

## Repository Structure

The preferred repository structure is:

```text
agents-starter-docs/
├── AGENTS.md
├── README.md
├── CHANGELOG.md
│
├── frontend/
│   ├── AGENTS.md
│   ├── CUSTOMIZATION.md
│   ├── docs/
│   └── examples/
│
├── backend/
│   ├── AGENTS.md
│   ├── CUSTOMIZATION.md
│   ├── docs/
│   └── examples/
│
└── scripts/
    └── validate-docs.mjs
```

Do not create an empty directory merely to match this structure.

Add a directory only when there is content with a clear responsibility.

---

## Template Design Rules

Each frontend or backend template should define:

1. Purpose and supported stack
2. Instruction priority
3. Core working rules
4. Architectural model
5. Folder structure
6. Dependency boundaries
7. Responsibilities of major folders
8. Naming conventions
9. Testing expectations
10. Validation commands
11. Security restrictions
12. Prohibited actions
13. Change workflow
14. Definition of done
15. Required project customization

Keep the template actionable.

Prefer:

```markdown
Controllers must not call TypeORM repositories directly.
```

Avoid:

```markdown
Controllers should generally attempt to maintain good separation of concerns.
```

Use mandatory language for hard rules:

* `must`
* `must not`
* `required`
* `prohibited`

Use advisory language only for preferences:

* `prefer`
* `consider`
* `when appropriate`

---

## Frontend Template Ownership

The frontend template owns rules related to:

* React
* TypeScript
* Vite
* Next.js
* Routing
* React Server Components
* Client Components
* API repositories
* DTO-to-entity mapping
* TanStack Query or another server-state library
* UI libraries
* Atoms
* Molecules
* Feature components
* Pages
* Form state
* URL state
* Client state
* Accessibility
* Responsive design
* Browser performance
* Frontend testing

The frontend template should remain simpler than the backend template.

Do not add backend-style layers to the frontend unless explicitly required.

The frontend template should not require:

* Ports
* Adapters
* Command classes
* Query classes
* Use-case classes
* Infrastructure folders
* Repository interfaces for every API repository
* Domain aggregates for simple display models

Frontend repositories should handle API transport and mapping.

Server-state hooks should handle caching, invalidation, and mutation lifecycle.

Components should not call raw APIs directly.

---

## Backend Template Ownership

The backend template owns rules related to:

* NestJS
* TypeScript
* TypeORM
* PostgreSQL
* Redis
* ioredis
* BullMQ
* Modules
* Features
* Domain
* Application
* Infrastructure
* Presentation
* Commands
* Queries
* Use cases
* Ports
* Adapters
* Repositories
* Domain policies
* Application services
* Database migrations
* Transactions
* Background jobs
* Third-party integrations
* Backend testing

The backend template must preserve dependency direction.

The domain must not depend on:

* NestJS
* TypeORM
* Redis
* BullMQ
* HTTP
* Third-party SDKs
* Infrastructure implementations

The application layer must not call concrete third-party clients directly.

Third-party integrations must be accessed through ports and implemented by infrastructure adapters.

Controllers must remain thin and must not contain business logic.

Commands and queries must use separate contracts.

Reusable business decisions should be implemented as specifically named policies or services rather than duplicated across use cases.

---

## Root Versus Nested Instructions

Universal rules belong in this root file.

Examples:

* Think before editing
* Keep changes focused
* Do not claim unexecuted validation
* Avoid contradictory instructions
* Protect secrets
* Review the complete diff

Frontend-specific rules belong in `frontend/AGENTS.md`.

Backend-specific rules belong in `backend/AGENTS.md`.

Do not duplicate large sections across all three files.

When a universal rule requires specialized interpretation, keep the general rule here and define only the specialization in the nested template.

---

## Customization Requirements

Each template must make project-specific values explicit.

Use placeholders for values that adopters must replace.

Example:

```markdown
<!-- REQUIRED: Replace before using this template -->

- Project name: `<PROJECT_NAME>`
- Package manager: `<PACKAGE_MANAGER>`
- Node.js version: `<NODE_VERSION>`
- Development command: `<DEV_COMMAND>`
- Test command: `<TEST_COMMAND>`
- Type-check command: `<TYPECHECK_COMMAND>`
- Lint command: `<LINT_COMMAND>`
- Build command: `<BUILD_COMMAND>`
```

Do not use realistic-looking commands as defaults when they may be incorrect for the adopting project.

Required customization should include, where applicable:

* Project name
* Project purpose
* Package manager
* Node.js version
* Framework versions
* Source directory
* Development command
* Build command
* Unit-test command
* Integration-test command
* End-to-end-test command
* Type-check command
* Lint command
* Formatting command
* Database migration command
* Database reset command
* Path aliases
* Authentication model
* Deployment target
* Protected files
* Generated files
* Allowed and prohibited dependencies

Use one of these markers for incomplete values:

```text
<REQUIRED>
<REPLACE_ME>
<TODO>
```

A template with unresolved required markers must not be presented as production-ready.

---

## Documentation Organization

Keep `AGENTS.md` focused on instructions that the coding agent needs during normal work.

Move extensive rationale and reference material into focused documentation files.

Recommended backend documentation:

```text
backend/docs/
├── architecture.md
├── commands-and-queries.md
├── persistence.md
├── redis.md
├── bullmq.md
├── integrations.md
└── testing.md
```

Recommended frontend documentation:

```text
frontend/docs/
├── architecture.md
├── api-repositories.md
├── server-state.md
├── component-design.md
├── nextjs.md
├── vite.md
└── testing.md
```

When detailed documentation is required for a task, the nested `AGENTS.md` should link to it explicitly.

Example:

```markdown
When modifying BullMQ producers or workers, read `docs/bullmq.md`.
```

Do not move a hard rule out of `AGENTS.md` if the agent must see it for routine work.

---

## Example Requirements

Examples must follow the rules documented by the template.

Do not add illustrative code that violates the architecture for brevity.

### Backend Golden Path

The backend examples should eventually demonstrate:

```text
HTTP Controller
    → Command or Query
    → Use Case
    → Port
    → Infrastructure Adapter
    → Domain or Response Result
```

A backend example should include, where relevant:

* Request DTO
* Command or query
* Use case
* Domain policy
* Repository port
* TypeORM implementation
* Third-party port
* Third-party adapter
* Presenter or response mapper
* Unit test
* Integration test

### Frontend Golden Path

The frontend examples should eventually demonstrate:

```text
Route
    → Feature Page
    → Query or Mutation Hook
    → API Repository
    → DTO Mapper
    → Internal Entity
    → Feature Component
    → Shared UI
```

A frontend example should include, where relevant:

* API DTO
* Internal entity
* Mapper
* Repository function
* Query key factory
* Query hook
* Mutation hook
* Feature component
* Page
* Shared atom
* Shared molecule
* Component test

Examples should be minimal but complete enough to demonstrate ownership and dependency direction.

---

## AI Compatibility

`AGENTS.md` is the primary instruction format for this repository.

Do not maintain duplicate instruction content for different AI tools.

When another tool requires a different instruction file, use a lightweight reference or import when supported.

Examples may include:

```text
CLAUDE.md
GEMINI.md
```

These files should not duplicate the full instructions.

Their only purpose should be to direct the tool to the applicable `AGENTS.md`, when the tool supports that behavior.

Tool-specific configuration must not change the architectural meaning of the templates.

---

## Security Rules

Do not add:

* API keys
* Access tokens
* Passwords
* Private URLs
* Personal data
* Production credentials
* Real database connection strings
* Private certificate content

Examples must use obvious placeholders.

Preferred:

```env
DATABASE_URL=<DATABASE_URL>
REDIS_URL=<REDIS_URL>
```

Avoid realistic secret values, even when they are intended to be fake.

---

## Validation Workflow

Before completing any change to this repository:

1. Review the full user request.
2. Identify the owning template.
3. Review the applicable `AGENTS.md`.
4. Inspect the complete diff.
5. Check Markdown syntax.
6. Check heading hierarchy.
7. Check code fences.
8. Check internal paths.
9. Search for unresolved required markers.
10. Search for contradictory rules.
11. Verify examples follow the documented architecture.
12. Verify no secrets or private values were added.
13. Verify frontend and backend terminology has not been mixed.
14. Run repository validation scripts when available.
15. Report checks that were not executed.

Suggested searches:

```bash
rg "<REQUIRED>|<REPLACE_ME>|<TODO>" .
rg "must|must not|required|prohibited" frontend backend
rg "ports|adapters|use-cases" frontend
rg "TypeORM|BullMQ|ioredis" frontend
```

The final two commands are diagnostic. Results may be valid in explanatory sections, but must be reviewed for accidental backend architecture inside the frontend template.

Do not invent validation commands that are not present in the repository.

---

## Change Reporting

When completing a task, report:

* Files changed
* Main decisions
* Assumptions made
* Validation performed
* Validation not performed
* Remaining required customization
* Known limitations

Do not claim that the templates make AI behavior deterministic or perfect.

State that:

* Agent instructions improve consistency.
* Generated changes still require code review.
* Tests and static validation remain mandatory.
* Project-specific customization remains necessary.

---

## Prohibited Actions

Unless explicitly requested, do not:

* Rewrite both templates for a one-template requirement
* Apply backend layering to the frontend template
* Remove backend architectural boundaries for simplicity
* Add tool-specific duplicate instruction files
* Add speculative framework support
* Add fake project-specific commands
* Present unresolved placeholders as completed configuration
* Add empty example files
* Add empty documentation directories
* Change architectural terminology without updating examples
* Add secrets or realistic credentials
* Perform unrelated formatting changes
* Claim validation passed without running it
* Claim that an `AGENTS.md` guarantees correct AI output

---

## Definition of Done

A repository-level task is complete only when:

* The requested change is implemented.
* The correct root or nested template was modified.
* Frontend and backend concerns remain separated.
* No contradictory instruction was introduced.
* Hard rules use explicit language.
* Examples follow the documented architecture.
* Required customization is clearly marked.
* Markdown structure is valid.
* Internal references are valid.
* No secrets or private values were added.
* The complete diff was reviewed.
* Performed and skipped validation are reported accurately.
* No unrelated files were changed.
