# Next.js Guidance

Use this document when customizing the frontend template for a Next.js project.

## App Router

Use route files as routing and rendering boundaries.

Preferred:

```tsx
import { LoginPage } from "@/modules/users/features/auth";

export default function Page() {
  return <LoginPage />;
}
```

Route files may own:

- metadata
- route parameters
- search parameters
- server-side redirects
- loading boundaries
- error boundaries
- static generation configuration
- server-side data preparation

Feature UI and product behavior belong in module features.

## Server And Client Components

Use Server Components by default when a component only renders content, reads server-side data, or composes other components.

Use a Client Component when it needs:

- `useState`
- `useEffect`
- event handlers
- browser APIs
- client-side context
- client-side query hooks
- interactive form behavior

Place `"use client"` at the smallest practical boundary.

## Data Ownership

Choose one data path for each requirement:

1. Fetch on the server and render directly.
2. Prefetch on the server and hydrate the client query cache.
3. Fetch on the client through a query hook.

Do not fetch the same data independently on the server and client without an explicit reason.

## Environment Values

Do not import server-only clients, secrets, or server-only environment variables into Client Components.

Document which environment variables are server-only and which are safe to expose to the browser.

## Pages Router

When the project uses Pages Router, do not introduce App Router conventions without an explicit migration task.
