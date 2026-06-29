# Frontend Template Customization

<!-- REQUIRED: Replace placeholder values before using this template in a production project. -->

Use this file to adapt `frontend/AGENTS.md` to a real frontend project. A copied template with unresolved placeholders must be treated as incomplete.

## Required Project Facts

- Project name: `<REQUIRED>`
- Project purpose: `<REQUIRED>`
- Package manager: `<REQUIRED>`
- Node.js version: `<REQUIRED>`
- React version: `<REQUIRED>`
- TypeScript version: `<REQUIRED>`
- Framework: `<REQUIRED: Vite or Next.js>`
- Source directory: `<REQUIRED>`
- Path aliases: `<REQUIRED>`
- Deployment target: `<REQUIRED>`

## Commands

Do not invent commands. Replace each value with a command that exists in the target project.

- Install command: `<REQUIRED>`
- Development command: `<REQUIRED>`
- Type-check command: `<REQUIRED>`
- Lint command: `<REQUIRED>`
- Format check command: `<REQUIRED>`
- Unit test command: `<REQUIRED>`
- Component test command: `<REQUIRED>`
- End-to-end test command: `<REQUIRED>`
- Production build command: `<REQUIRED>`
- Preview command: `<REQUIRED>`

If a category is intentionally unsupported, write `not supported` and explain why.

## Framework And Rendering Model

- Router: `<REQUIRED>`
- Next.js router type: `<REQUIRED: App Router, Pages Router, or not applicable>`
- Server rendering model: `<REQUIRED>`
- Client rendering model: `<REQUIRED>`
- Static generation usage: `<REQUIRED>`
- Server-only environment variables: `<REQUIRED>`
- Client-exposed environment variables: `<REQUIRED>`

## Frontend Libraries

- UI component library: `<REQUIRED>`
- Styling system: `<REQUIRED>`
- Icon library: `<REQUIRED>`
- Server-state library: `<REQUIRED>`
- Form library: `<REQUIRED>`
- Validation library: `<REQUIRED>`
- Router library for Vite projects: `<REQUIRED>`
- Notification system: `<REQUIRED>`
- Date/time library: `<REQUIRED>`

## Architecture Values

- Module directory: `<REQUIRED>`
- Shared UI directory: `<REQUIRED>`
- Shared component directory: `<REQUIRED>`
- Core runtime directory: `<REQUIRED>`
- API client path: `<REQUIRED>`
- Query client path: `<REQUIRED>`
- Auth integration path: `<REQUIRED>`
- Global provider path: `<REQUIRED>`

## State Ownership

Define the source of truth for each state category.

- Server state: `<REQUIRED>`
- URL state: `<REQUIRED>`
- Form state: `<REQUIRED>`
- Local UI state: `<REQUIRED>`
- Shared client state: `<REQUIRED>`
- Authentication state: `<REQUIRED>`

## API And Authentication

- API base URL source: `<REQUIRED>`
- HTTP client: `<REQUIRED>`
- Error shape: `<REQUIRED>`
- Authentication model: `<REQUIRED>`
- Token/session storage rules: `<REQUIRED>`
- Authorization-related UI rules: `<REQUIRED>`
- API schema source: `<REQUIRED>`
- DTO naming convention: `<REQUIRED>`
- Entity naming convention: `<REQUIRED>`
- Mapper naming convention: `<REQUIRED>`

## UI And Accessibility

- Supported browsers: `<REQUIRED>`
- Responsive breakpoints: `<REQUIRED>`
- Design token source: `<REQUIRED>`
- Accessibility target: `<REQUIRED>`
- Keyboard testing expectations: `<REQUIRED>`
- Image alternative text rules: `<REQUIRED>`
- Loading state conventions: `<REQUIRED>`
- Empty state conventions: `<REQUIRED>`
- Error state conventions: `<REQUIRED>`

## Protected And Generated Files

Protected files must not be changed without explicit approval.

- Protected files: `<REQUIRED>`
- Generated files: `<REQUIRED>`
- Generated file command: `<REQUIRED>`
- Files that must not be committed: `<REQUIRED>`

## Dependency Policy

- Allowed dependency categories: `<REQUIRED>`
- Prohibited dependency categories: `<REQUIRED>`
- Approval required before adding packages: `<REQUIRED>`
- Bundle-size review requirement: `<REQUIRED>`
- License review requirement: `<REQUIRED>`

## Production Readiness Checklist

Before presenting the customized template as ready:

- All `<REQUIRED>` values are replaced or explicitly marked `not supported`.
- Commands are verified against `package.json`.
- Framework versions are checked against the lockfile.
- Router and rendering model are correct.
- API, auth, and environment-variable rules are explicit.
- Validation commands are real project commands.
- Protected and generated files are documented.
- No secrets, private URLs, or realistic credentials are included.
- `frontend/AGENTS.md` links to any required companion docs.
