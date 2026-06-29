# Vite Guidance

Use this document when customizing the frontend template for a Vite project.

## App Shell

Keep the app shell focused on providers and routing.

Typical structure:

```text
src/
+-- main.tsx
+-- app.tsx
+-- routes/
+-- core/
+-- modules/
+-- shared/
+-- styles/
```

The router configuration should import feature page components from modules.

Example:

```tsx
import { LoginPage } from "@/modules/users/features/auth";

export const routes = [
  {
    path: "/login",
    element: <LoginPage />,
  },
];
```

Do not place complete feature implementations directly inside route configuration.

## Environment Values

Document every client-exposed environment variable.

Do not place secrets in Vite-exposed variables.

## Build And Type Checking

For Vite projects, the Vite build alone may not prove TypeScript correctness.

The customized template should identify:

- type-check command
- production build command
- preview command
- environment validation command, if present

## Routing Decisions

Document the router library and rules for:

- protected routes
- nested layouts
- route-level loading states
- route-level errors
- search parameter ownership
- navigation after mutations
