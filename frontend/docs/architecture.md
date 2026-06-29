# Frontend Architecture

This document explains the practical modular frontend architecture used by `frontend/AGENTS.md`.

## Dependency Direction

The intended flow is:

```text
Routes or app shell
    -> Modules and features
    -> Shared UI and utilities

Modules and features
    -> Core technical services
```

Rules:

- Routes should stay thin and delegate product behavior to feature pages.
- Feature-specific code should stay inside the owning feature until real reuse exists.
- Shared UI must stay product-neutral.
- Core services must stay application-wide and technical.
- Cross-feature imports should use public exports.
- Deep imports into another feature's internals are prohibited.

## Core

Use `core` for application-wide runtime concerns:

- HTTP client setup
- query client setup
- auth runtime integration
- environment configuration
- global providers
- router setup
- monitoring and error boundaries

Do not put feature behavior, feature DTOs, feature query keys, or product-specific components in `core`.

## Modules And Features

A module is a product capability such as `users`, `identity`, `billing`, or `appointments`.

A feature is a focused workflow inside a module, such as `auth`, `profile`, `registration`, or `password-recovery`.

Place code at the narrowest correct level:

```text
modules/users/features/auth/
+-- components/
+-- hooks/
+-- mutations/
+-- pages/
+-- repositories/
+-- schemas/
+-- types/
+-- index.ts
```

Move code upward only when it represents a stable module-level concept with a real second consumer.

## Public Exports

Each feature should expose only the pieces other code is meant to use.

Preferred:

```typescript
export { LoginPage } from "./pages/login-page";
export { useLoginMutation } from "./mutations/use-login-mutation";
export type { LoginFormValues } from "./schemas/login.schema";
```

Avoid exporting every internal component, helper, or test utility by default.

## Adoption Checklist

- Identify the router and rendering model.
- Identify the existing module and shared folders.
- Confirm the API client and query client locations.
- Confirm the UI library and styling system.
- Define path aliases before writing import examples.
- Keep the first customized structure smaller than the ideal structure.
