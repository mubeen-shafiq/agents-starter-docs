# Frontend AGENTS.md

## 1. Purpose

This file defines how coding agents must understand, modify, test, and extend the frontend codebase.

It applies to frontend applications using:

* React
* TypeScript
* Vite or Next.js
* TanStack Query, React Query, SWR, or another approved server-state library
* shadcn/ui or another approved UI component library
* A feature-oriented modular architecture

The frontend follows modular separation of concerns without reproducing backend Clean Architecture.

Do not introduce:

* Ports
* Adapters
* Commands
* Queries as application command objects
* Use-case classes
* Infrastructure layers
* Backend-style dependency inversion

unless the repository already uses them or a concrete frontend requirement justifies them.

When instructions conflict, use this priority:

1. Current user requirements
2. The nearest applicable `AGENTS.md`
3. Existing application contracts and tests
4. Established repository conventions
5. This document
6. Framework defaults

Do not silently resolve material conflicts.

---

### 1.1 Companion Documentation

Use these companion files when the task needs more detail than routine agent instructions:

* `CUSTOMIZATION.md` for required project-specific values before adopting this template.
* `docs/architecture.md` for frontend module, feature, core, and shared ownership.
* `docs/api-repositories.md` for API repository, DTO, entity, and mapper guidance.
* `docs/server-state.md` for query and mutation ownership.
* `docs/component-design.md` for atoms, molecules, feature components, pages, and accessibility.
* `docs/nextjs.md` for Next.js routing, rendering, and server/client boundaries.
* `docs/vite.md` for Vite app shell, routing, environment, and build guidance.
* `docs/testing.md` for frontend testing strategy and validation categories.
* `examples/users-auth.md` for a Markdown users auth golden-path walkthrough.

Keep hard routine rules in this `AGENTS.md`. Use companion docs for extended explanation and adoption guidance.

---

## 2. Core Agent Rules

### 2.1 Think Before Coding

Do not assume. Do not hide uncertainty. Surface relevant trade-offs.

Before implementation:

1. Read the applicable `AGENTS.md`.
2. Inspect the relevant module and feature.
3. Inspect nearby components, hooks, repositories, and tests.
4. Inspect the routing and rendering model.
5. Inspect installed package versions.
6. Identify the source of truth for:

   * Server state
   * Local component state
   * Form state
   * URL state
   * Authentication state
7. Identify existing UI and design-system components.
8. Define success criteria.
9. Ask for clarification when unresolved ambiguity materially affects behavior.

Clarification is required when uncertainty affects:

* User-facing behavior
* API contracts
* Authentication
* Authorization-related UI
* Routing
* Data mutation
* State ownership
* Design-system conventions
* Accessibility
* Browser compatibility
* Server-side versus client-side execution
* Backward compatibility

Do not ask questions that can be answered by inspecting the repository, tests, package versions, API schemas, or official documentation.

For low-risk implementation details, follow the established repository pattern and report the assumption.

### 2.2 Simplicity First

Write the minimum code required to satisfy the verified requirement.

Do not add:

* Features not requested
* Generic abstractions for one component
* Interfaces for every repository by default
* Wrapper components without meaningful behavior
* Configuration that has no current consumer
* State-management libraries for local state
* Design patterns merely to demonstrate them
* A full Atomic Design hierarchy when three levels are sufficient
* Custom UI components when an approved primitive already solves the problem

Prefer functions and plain TypeScript types over unnecessary classes.

Before introducing an abstraction, identify:

* What duplication or coupling it removes
* How many current consumers need it
* Why composition or a plain function is insufficient
* Which boundary it protects

### 2.3 Surgical Changes

Touch only what the task requires.

Do not:

* Refactor unrelated components
* Reorganize unrelated folders
* Rename unrelated exports
* Reformat unrelated files
* Change global styling for a local requirement
* Replace an established library without approval
* Upgrade packages without approval
* Move working code into `shared` opportunistically
* Rewrite a component when a focused patch is sufficient

Remove only imports, variables, functions, files, and styles made obsolete by the current change.

Every changed line must trace to the requested behavior.

### 2.4 Goal-Driven Execution

Translate work into observable success criteria.

Examples:

* “Add validation” means invalid values display the expected errors and tests cover them.
* “Fix loading state” means loading, success, empty, and error states are verified.
* “Add a mutation” means success handling, error handling, invalidation, and duplicate submission behavior are defined.
* “Improve responsiveness” means the affected layouts are checked at the supported viewport sizes.
* “Refactor the component” means visible behavior remains unchanged and tests pass before and after.

For multi-step changes, define:

```text
1. Implementation step → verification
2. Implementation step → verification
3. Implementation step → verification
```

Never report a test, build, lint, or type-check command as passed unless it was executed.

---

## 3. Documentation and Version Verification

Before writing version-sensitive code:

1. Inspect `package.json`.
2. Inspect the lockfile.
3. Identify the installed framework and library versions.
4. Consult official documentation.
5. Check migration guides when APIs may have changed.
6. Verify examples against installed TypeScript types.

Use primary sources:

* React documentation
* Next.js documentation
* Vite documentation
* TanStack Query documentation
* Router documentation
* shadcn/ui documentation
* UI library documentation
* State-management library documentation
* Testing-library documentation

Do not:

* Apply latest documentation blindly to an older installed version.
* Copy code from tutorials without validating it.
* introduce APIs unavailable in the installed version.
* assume the application uses Next.js App Router instead of Pages Router.
* assume the Vite application uses a particular router.
* assume TanStack Query is installed because React Query is mentioned in a requirement.

When the repository and official documentation differ, preserve the repository's established behavior unless the task explicitly requires migration.

---

## 4. Architectural Model

The frontend uses three primary architectural areas:

```text
Application entry and routes
          ↓
        Modules
          ↓
   Core and Shared
```

The intended dependency direction is:

```text
Routes or App
    ↓
Modules and Features
    ↓
Shared UI and utilities

Modules and Features
    ↓
Core technical services
```

Rules:

* `core` must not contain feature-specific behavior.
* `shared` must not contain module-specific behavior.
* Shared components must not import modules.
* Core services must not import modules.
* Route files may import module feature pages.
* Modules may use core and shared.
* Cross-module imports must use a module's public API.
* Deep imports into another module's feature internals are prohibited.

Frontend boundaries should remain understandable without requiring backend-style layers.

---

## 5. Repository Structure

Use the following common structure:

```text
src/
├── core/
│   ├── api/
│   │   ├── http-client.ts
│   │   ├── api-error.ts
│   │   └── request-config.ts
│   ├── auth/
│   ├── config/
│   ├── query/
│   │   ├── query-client.ts
│   │   └── query-provider.tsx
│   ├── routing/
│   ├── providers/
│   ├── monitoring/
│   ├── errors/
│   └── index.ts
│
├── modules/
│   └── <module-name>/
│       ├── entities/
│       ├── repositories/
│       │   ├── dto/
│       │   ├── mappers/
│       │   └── <module>.repository.ts
│       ├── features/
│       │   └── <feature-name>/
│       │       ├── components/
│       │       ├── hooks/
│       │       ├── queries/
│       │       ├── mutations/
│       │       ├── pages/
│       │       ├── schemas/
│       │       ├── types/
│       │       ├── utils/
│       │       └── index.ts
│       └── index.ts
│
├── shared/
│   ├── ui/
│   ├── components/
│   ├── layouts/
│   ├── hooks/
│   ├── lib/
│   ├── types/
│   ├── constants/
│   ├── assets/
│   ├── testing/
│   └── index.ts
│
└── styles/
```

Do not create empty folders merely to match this structure.

Place code at the narrowest correct ownership level.

A folder should exist only when it contains a clear responsibility.

---

## 6. Framework-Specific Structure

### 6.1 Next.js App Router

Use:

```text
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── loading.tsx
│   ├── error.tsx
│   └── <route>/
│       └── page.tsx
├── core/
├── modules/
├── shared/
└── styles/
```

The `app` directory is a routing and rendering boundary.

Route files should remain thin.

Preferred:

```tsx
import { LoginPage } from "@/modules/identity/features/auth";

export default function Page() {
  return <LoginPage />;
}
```

Avoid placing complete feature implementations directly inside `app`.

Route files may own framework-specific concerns such as:

* Route metadata
* Layout composition
* Route parameters
* Search parameters
* Server-side authorization redirects
* Loading boundaries
* Error boundaries
* Server-side data preparation
* Static generation configuration

Business-specific UI and behavior belong in module features.

### 6.2 Next.js Pages Router

When the repository uses Pages Router:

```text
src/
├── pages/
├── core/
├── modules/
├── shared/
└── styles/
```

Do not introduce App Router conventions into a Pages Router application without an explicit migration requirement.

### 6.3 Vite

Use:

```text
src/
├── main.tsx
├── app.tsx
├── routes/
├── core/
├── modules/
├── shared/
└── styles/
```

The router configuration should import feature page components from modules.

Example:

```tsx
import { LoginPage } from "@/modules/identity/features/auth";

export const routes = [
  {
    path: "/login",
    element: <LoginPage />,
  },
];
```

Do not place business implementation directly inside router configuration.

---

## 7. Core Folder

The `core` folder owns application-wide technical configuration and runtime concerns.

Valid responsibilities include:

* HTTP client configuration
* API error normalization
* Query client configuration
* Authentication runtime integration
* Environment configuration
* Root providers
* Router setup
* Monitoring and error reporting
* Feature-flag infrastructure
* Application-wide error boundaries

Invalid responsibilities include:

* User profile behavior
* Authentication form behavior
* Product-specific entities
* Feature-specific query keys
* Feature-specific repositories
* Business-specific components
* Feature validation schemas

The `core` folder must not become a global dumping ground.

---

## 8. Modules and Features

A module represents a product or business capability.

Examples:

```text
identity
users
organizations
billing
appointments
analytics
notifications
```

A feature represents a focused user-facing capability inside a module.

Examples inside `identity`:

```text
auth
registration
password-recovery
session-management
profile
```

Each feature should own its implementation where practical:

```text
features/auth/
├── components/
├── hooks/
├── queries/
├── mutations/
├── pages/
├── schemas/
├── types/
└── index.ts
```

Feature-specific code must remain inside the feature until it has a concrete second consumer.

Do not move code into the module root or `shared` based on hypothetical reuse.

### 8.1 Feature Public API

Each feature should expose a controlled public API through `index.ts`.

Example:

```typescript
export { LoginPage } from "./pages/login-page";
export { useLoginMutation } from "./mutations/use-login-mutation";
export type { LoginFormValues } from "./schemas/login.schema";
```

Do not export every internal component or utility automatically.

Cross-feature imports should use public exports.

Avoid:

```typescript
import { LoginForm } from "../../auth/components/internal/login-form";
```

Prefer:

```typescript
import { LoginForm } from "@/modules/identity/features/auth";
```

---

## 9. Entities and Data Models

Frontend entities represent normalized internal application models.

Examples:

```typescript
export type User = {
  id: string;
  email: string;
  displayName: string;
  status: UserStatus;
};
```

Use plain TypeScript types or interfaces by default.

Use a class only when the model has meaningful behavior, invariants, or identity semantics that justify it.

Do not create backend-style aggregates for simple display data.

### 9.1 API DTOs Versus Entities

API DTOs represent transport contracts.

Entities represent the shape consumed by frontend features and components.

Keep them separate when:

* API field names differ from frontend naming.
* Dates require parsing.
* Nullable fields require normalization.
* Several API fields become one UI field.
* Provider-specific values should not leak into components.
* The frontend model needs a stable shape across API versions.

Example:

```typescript
export type UserResponseDto = {
  id: string;
  first_name: string;
  last_name: string | null;
  created_at: string;
};

export type User = {
  id: string;
  fullName: string;
  createdAt: Date;
};
```

Map explicitly:

```typescript
export function mapUserDto(dto: UserResponseDto): User {
  return {
    id: dto.id,
    fullName: [dto.first_name, dto.last_name]
      .filter(Boolean)
      .join(" "),
    createdAt: new Date(dto.created_at),
  };
}
```

Do not pass transport DTOs through every component merely because their current fields happen to match.

Do not create a mapper when the API response already provides the exact stable internal shape and no transformation is required.

---

## 10. API Repositories

Repositories own communication with backend APIs.

A repository may:

* Build endpoint paths.
* Pass query parameters.
* Send request bodies.
* Invoke the shared HTTP client.
* Parse response DTOs.
* Map DTOs into frontend entities.
* Normalize feature-specific transport details.

A repository must not:

* Call React hooks.
* Use `useQuery` or `useMutation`.
* Access React context.
* Display notifications.
* Navigate between routes.
* Render UI.
* Store component state.
* Invalidate query caches.
* Read form state.
* Contain presentation behavior.

Preferred:

```typescript
export async function getUser(
  userId: string,
  signal?: AbortSignal,
): Promise<User> {
  const response = await httpClient.get<UserResponseDto>(
    `/users/${userId}`,
    { signal },
  );

  return mapUserDto(response);
}
```

Avoid:

```typescript
export function useUserRepository() {
  const navigate = useNavigate();
  const queryClient = useQueryClient();

  // Transport, cache, navigation, and UI concerns mixed together.
}
```

### 10.1 Repository Style

Use plain exported functions by default.

Use a repository object or class when:

* Several operations share meaningful configuration.
* Dependency injection is already established.
* A test seam is concretely required.
* Multiple implementations currently exist.
* Instance-level state is genuinely necessary.

Do not create an interface and implementation pair for every repository automatically.

### 10.2 Repository Ownership

Place a repository at module level when several features use the same resource:

```text
modules/users/repositories/users.repository.ts
```

Place it inside a feature when it is specific to one feature:

```text
modules/users/features/profile/repositories/profile.repository.ts
```

Do not create a single application-wide repository containing unrelated endpoints.

---

## 11. HTTP Client

The shared HTTP client belongs in:

```text
core/api/
```

It may own:

* Base URL
* Common headers
* Credential configuration
* Request serialization
* Response parsing
* Abort signal support
* Authentication integration
* Common error normalization
* Request correlation identifiers
* Approved retry behavior

The HTTP client must not own:

* Feature endpoints
* Feature DTOs
* Feature query keys
* Feature-specific error messages
* Notifications
* Route navigation
* Business decisions

Normalize transport errors into an application-safe error shape.

Example:

```typescript
export type ApiError = {
  status: number;
  code?: string;
  message: string;
  details?: Record<string, unknown>;
};
```

Components should not repeatedly parse raw Axios, fetch, or provider-specific errors.

---

## 12. Server-State Management

Use the approved server-state library for remote asynchronous data.

Examples:

* TanStack Query
* React Query
* SWR
* Apollo Client

Do not duplicate server state in:

* React Context
* Redux
* Zustand
* Component state
* Custom singleton caches

unless there is a verified requirement.

### 12.1 Query Ownership

Query hooks belong to the feature that consumes the operation.

Example:

```text
features/profile/queries/
├── profile-query-keys.ts
├── profile-query-options.ts
└── use-profile-query.ts
```

Recommended responsibilities:

```typescript
export const profileQueryKeys = {
  all: ["profile"] as const,
  detail: (userId: string) =>
    [...profileQueryKeys.all, "detail", userId] as const,
};
```

```typescript
export function useProfileQuery(userId: string) {
  return useQuery({
    queryKey: profileQueryKeys.detail(userId),
    queryFn: ({ signal }) => getUser(userId, signal),
    enabled: Boolean(userId),
  });
}
```

Every variable used by a query function that affects returned data must be represented in the query key.

Pass cancellation signals to repository calls where supported.

### 12.2 Query Configuration

Define global query defaults intentionally in `core/query`.

Do not rely unknowingly on library defaults.

For each important query, consider:

* Query key
* Stale time
* Garbage-collection time
* Retry behavior
* Refetch behavior
* Enabled condition
* Placeholder data
* Initial data
* Error handling
* Cancellation
* Pagination
* Selection or transformation

Do not disable retries, refetching, or caching globally to fix one local issue.

### 12.3 Mutations

Mutation hooks belong in:

```text
features/<feature>/mutations/
```

A mutation hook may own:

* Calling a repository mutation
* Mutation lifecycle
* Query invalidation
* Optimistic updates
* Cache reconciliation
* Feature-level callbacks

Example:

```typescript
export function useUpdateProfileMutation() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: updateProfile,
    onSuccess: (profile) => {
      queryClient.setQueryData(
        profileQueryKeys.detail(profile.id),
        profile,
      );
    },
  });
}
```

Do not invalidate every query after every mutation.

Invalidate or update only affected cache entries.

### 12.4 Mutation Safety

For mutations, define:

* Duplicate-submission behavior
* Disabled state
* Loading state
* Error presentation
* Success behavior
* Cache updates
* Invalidation
* Optimistic-update rollback
* Navigation behavior

Navigation and notifications normally belong to feature hooks or page-level orchestration, not repositories.

Do not add optimistic updates when rollback and conflict behavior are unclear.

---

## 13. State Ownership

Choose state ownership by state type.

### Server State

Use the approved server-state library.

Examples:

* API resources
* Paginated lists
* Search results
* Remote status
* Cached server responses

### URL State

Use route parameters and search parameters.

Examples:

* Filters
* Sorting
* Selected tabs that should be linkable
* Pagination
* Search terms
* Resource identifiers

Do not hide shareable navigation state only in component state.

### Form State

Use the approved form library or local form state.

Examples:

* React Hook Form
* Formik
* Controlled React state for small forms

### Local UI State

Use `useState` or `useReducer`.

Examples:

* Modal visibility
* Disclosure state
* Temporary selections
* Local interaction state

### Shared Client State

Use Context or an approved state library only when state is:

* Client-owned
* Shared across distant components
* Not naturally represented by the URL
* Not remote server state
* Not easily lifted to a common owner

Do not introduce Redux, Zustand, or another store for a single component or page.

### Derived State

Calculate derived values during rendering.

Do not synchronize derivable data with effects and duplicate state.

---

## 14. Component Architecture

The project uses a practical subset of Atomic Design:

```text
Atoms → Molecules → Feature Components → Pages
```

Do not force organisms or templates as mandatory folders.

Introduce another composition level only when it provides clear ownership or reuse.

---

## 15. Atoms

Atoms belong in:

```text
shared/ui/
```

Atoms are design-system primitives.

Examples:

* Button
* Input
* Label
* Checkbox
* Select
* Dialog
* Card
* Badge
* Avatar
* Tooltip
* Skeleton
* Separator

shadcn/ui or another approved library should be the preferred source of primitives.

Atoms may own:

* Visual variants
* Accessible primitive behavior
* Low-level interaction behavior
* Design tokens
* Reusable styling contracts
* Ref forwarding where required

Atoms must not:

* Import feature modules
* Call repositories
* Fetch data
* Know API contracts
* Navigate routes
* Apply business authorization
* Contain feature-specific copy
* Depend on feature entities

Prefer composition over adding many unrelated boolean props.

Avoid:

```tsx
<Button
  isProfileButton
  isDangerous
  isAdmin
  isCompact
/>
```

Prefer explicit variants or composed components.

---

## 16. Molecules

Molecules belong in:

```text
shared/components/
```

A molecule combines atoms into a reusable cross-feature component.

Examples:

* Search field
* Password field
* Confirmation dialog
* Empty state
* Pagination control
* File upload field
* Date range input
* Form field wrapper
* Data table shell

A shared molecule must be reusable across more than one module or have clear design-system ownership.

Molecules should normally receive data and callbacks through props.

They must not:

* Import a feature repository
* Own module-specific queries
* Know backend endpoint paths
* Contain feature-specific business rules
* Import private feature implementation
* Become generic through dozens of unrelated props

A component used only by one feature belongs inside that feature, even when it combines several atoms.

---

## 17. Feature Components

Feature components belong in:

```text
modules/<module>/features/<feature>/components/
```

They may:

* Use feature entities
* Use feature query and mutation hooks
* Use feature validation schemas
* Compose shared atoms and molecules
* Contain feature-specific interaction behavior
* Apply feature-specific presentation rules

Examples:

```text
LoginForm
ProfileSummary
UserStatusBadge
AppointmentCalendar
OrganizationMembersTable
```

Do not move a feature component into `shared` only because it looks visually reusable.

Extract its neutral reusable portion first, while leaving business behavior in the feature.

---

## 18. Pages

Pages belong inside the owning feature:

```text
modules/<module>/features/<feature>/pages/
```

Pages are route-level compositions.

A page may:

* Compose feature components
* Invoke page-level query hooks
* Read route parameters
* Read search parameters
* Handle page loading state
* Handle page error state
* Handle page empty state
* Coordinate page-level navigation
* Define page-level layouts

A page should not:

* Implement raw HTTP calls
* Parse provider-specific errors
* Contain large amounts of low-level markup
* Reimplement shared UI primitives
* Contain unrelated feature behavior
* Become a global service locator

Split page content into focused feature components when the page becomes difficult to understand.

---

## 19. Loading, Error, Empty, and Success States

Every asynchronous user interface must consider:

* Initial loading
* Background fetching
* Empty result
* Partial result
* Recoverable error
* Permanent error
* Successful result
* Mutation pending
* Mutation failure
* Mutation success

Do not use one full-page spinner for every loading situation.

Use:

* Skeletons for initial content loading
* Local pending indicators for local mutations
* Existing data during background refetch where appropriate
* Empty states when a successful request returns no records
* Error boundaries for unexpected rendering failures
* Explicit error UI for expected request failures

Do not treat empty data as an error unless the product requirement defines it that way.

---

## 20. Next.js Server and Client Boundaries

When using Next.js App Router, determine whether each component needs to be a Client Component.

Use a Server Component by default when it only:

* Renders content
* Reads server-side data
* Reads route parameters
* Produces metadata
* Composes other components
* Does not need browser APIs or interactive React hooks

Use a Client Component when it needs:

* `useState`
* `useEffect`
* Event handlers
* Browser APIs
* Client-side context
* Client-side query hooks
* Interactive form behavior

Place `"use client"` at the smallest practical boundary.

Do not mark an entire page or layout as client-side merely because one nested control is interactive.

### 20.1 Server Data and React Query

Choose one clear ownership path for each data requirement:

1. Fetch on the server and render directly.
2. Prefetch on the server and hydrate the client query cache.
3. Fetch on the client through a query hook.

Do not fetch the same data independently on the server and client without an explicit reason.

Use server fetching when server rendering, SEO, secure credentials, or early data loading is required.

Use client query hooks when data requires:

* Client-side polling
* Interactive refetching
* Client-only filters
* Optimistic updates
* Frequent mutations
* Shared client cache
* Offline-aware behavior

Do not import server-only clients, credentials, or environment variables into Client Components.

---

## 21. Forms and Validation

Use the established form and schema libraries.

Potential libraries include:

* React Hook Form
* Zod
* Yup

Do not introduce a new form library for one form when an existing library is established.

Frontend validation exists for user experience.

Backend validation remains authoritative.

A form feature should define:

* Input schema
* Default values
* Field-level messages
* Submission behavior
* Pending behavior
* API field-error mapping
* Form-level error handling
* Successful completion behavior
* Reset behavior where applicable

Do not manually duplicate repetitive form wiring when a shared form-field molecule already exists.

Do not place form-specific validation in shared utilities unless it is genuinely cross-feature.

---

## 22. Hooks

Custom hooks encapsulate reusable React behavior.

A custom hook should have one coherent responsibility.

Valid examples:

```text
useDebouncedValue
usePaginationSearchParams
useLoginMutation
useProfileQuery
useMediaQuery
```

Avoid vague hooks:

```text
useCommon
useHelpers
useData
useEverything
```

Rules:

* Follow React Hook rules.
* Include hook dependencies correctly.
* Do not hide major side effects behind an unexpectedly named hook.
* Do not use effects for values that can be calculated during render.
* Do not create a custom hook around one line unless it adds meaningful semantics or reuse.
* Keep query hooks separate from repositories.
* Keep generic hooks separate from feature hooks.

Generic hooks belong in:

```text
shared/hooks/
```

Feature hooks belong inside the feature.

---

## 23. TypeScript Rules

Use TypeScript strictness as configured by the repository.

Do not weaken TypeScript configuration to make code compile.

Do not use `any` to bypass type design.

Use `unknown` for untrusted values and narrow them explicitly.

Define explicit types at important boundaries:

* Component props
* Repository input and output
* API DTOs
* Entities
* Public hooks
* Route parameters where supported
* Form schemas
* Context values
* Error contracts

Allow inference for obvious local implementation details.

Prefer discriminated unions for states with mutually exclusive variants.

Example:

```typescript
type UploadState =
  | { status: "idle" }
  | { status: "uploading"; progress: number }
  | { status: "success"; fileId: string }
  | { status: "error"; message: string };
```

Avoid objects containing several booleans that can represent impossible states.

Do not use non-null assertions unless the invariant is established and documented.

---

## 24. Styling and UI Libraries

Use the established styling system.

Potential systems include:

* Tailwind CSS
* CSS Modules
* Styled Components
* Emotion
* Vanilla Extract

Do not mix styling systems without a concrete requirement.

When using shadcn/ui:

* Treat generated components as project-owned source code.
* Preserve accessibility behavior.
* Follow documented component composition.
* Extend through variants and composition.
* Avoid modifying primitives for one feature-specific requirement.
* Keep business-specific variants in feature components when appropriate.

Use shared design tokens instead of arbitrary repeated values.

Avoid inline styles except for values that are genuinely dynamic.

Do not copy and modify the same UI primitive across several features.

---

## 25. Accessibility

Accessibility is part of component correctness.

For interactive UI:

* Use semantic elements.
* Preserve keyboard interaction.
* Preserve visible focus states.
* Associate labels with inputs.
* Provide accessible names.
* Use correct button types.
* Announce meaningful asynchronous status where required.
* Manage dialog focus correctly.
* Provide text alternatives for meaningful images.
* Do not rely only on color to communicate state.

Prefer accessible primitives from the approved UI library.

Do not replace a semantic element with a styled `div` without a valid reason.

---

## 26. Responsive Design

Components and pages must follow the established responsive breakpoints.

For changed layouts, verify:

* Mobile width
* Tablet width where supported
* Desktop width
* Long text
* Empty data
* Validation errors
* Loading states
* Overflowing tables
* Dialog and drawer behavior

Do not implement desktop-only layouts unless explicitly required.

Prefer layouts that adapt naturally over large collections of breakpoint-specific overrides.

---

## 27. Performance

Performance work must be evidence-based.

Default rules:

* Avoid unnecessary network requests.
* Avoid duplicated queries.
* Use stable and complete query keys.
* Paginate or virtualize large datasets.
* Code-split large routes or features when justified.
* Avoid shipping server-only code to the browser.
* Avoid importing complete libraries for one utility.
* Avoid unnecessary context updates.
* Avoid unnecessary state duplication.
* Use image optimization available in the selected framework.
* Pass cancellation signals where supported.
* Avoid expensive calculations during every render.

Do not add `useMemo`, `useCallback`, or `memo` automatically.

Use memoization when:

* Profiling identifies a meaningful cost.
* Referential stability is required by a dependency.
* A calculation is demonstrably expensive.
* A large memoized child benefits from stable props.

Do not sacrifice readability for speculative micro-optimization.

---

## 28. Environment Variables and Secrets

Browser-delivered environment variables are public.

Do not place secrets in:

* Vite client environment variables
* Next.js public environment variables
* Browser bundles
* Client components
* Static assets
* Source-controlled configuration

Validate required environment variables during application startup or build where appropriate.

Use framework-specific access correctly.

Do not assume Vite and Next.js environment-variable conventions are interchangeable.

For Next.js, keep server-only variables inside server-only modules.

For Vite, treat variables exposed through client-side environment access as public configuration.

---

## 29. Authentication and Authorization UI

Authentication implementation must follow the established backend and frontend contract.

Do not invent:

* Token-storage strategy
* Refresh behavior
* Cookie behavior
* Session persistence
* Login redirects
* Logout invalidation
* Cross-tab synchronization

without inspecting the current implementation or receiving explicit requirements.

Client-side authorization checks exist for user experience, not as the security boundary.

The backend must remain authoritative.

When authentication changes:

* Clear relevant query caches.
* Prevent stale user data from crossing sessions.
* Handle expired sessions consistently.
* Preserve intended return URLs safely.
* Avoid leaking tokens through URLs, logs, or errors.

Repositories should not navigate to login directly.

Authentication handling should be coordinated by core auth behavior, route guards, middleware, or framework-specific boundaries.

---

## 30. Error Handling

Normalize API errors before they reach components.

Classify errors where useful:

* Validation
* Authentication
* Authorization
* Not found
* Conflict
* Rate limited
* Network unavailable
* Server failure
* Unknown failure

Components should display errors according to context.

Examples:

* Field validation error → form field
* Form-wide business error → form alert
* Failed page query → page error state
* Failed background refresh → non-destructive notification where appropriate
* Unexpected rendering error → error boundary

Do not expose:

* Stack traces
* Raw server exceptions
* Tokens
* Internal URLs
* SQL errors
* Sensitive payloads

Do not catch errors merely to suppress them.

---

## 31. Testing Strategy

### 31.1 Unit Tests

Use unit tests for:

* Mappers
* Validation schemas
* Entity transformations
* Pure utilities
* Complex hooks with isolated behavior
* Reducers

### 31.2 Component Tests

Test components through user-visible behavior.

Verify:

* Rendering
* User interaction
* Accessibility roles
* Loading states
* Error states
* Empty states
* Disabled states
* Submission behavior

Do not test private implementation details.

Prefer user-oriented selectors.

### 31.3 Feature Integration Tests

Test important feature flows with realistic boundaries.

Examples:

* Repository response → query hook → rendered page
* Form submission → mutation → cache update
* Authentication failure → expected UI
* Pagination and filtering behavior

Mock the network boundary rather than mocking every internal hook when practical.

### 31.4 End-to-End Tests

Use end-to-end tests for critical user journeys:

* Login
* Registration
* Password recovery
* Protected navigation
* Main create/update workflows
* Payment or checkout
* File upload
* Critical role-based behavior

A bug fix should include a regression test whenever practical.

Do not delete or weaken tests to make a change pass.

---

## 32. Validation Commands

Inspect `package.json` and use repository-defined scripts.

The relevant validation categories are:

* Unit tests
* Component tests
* End-to-end tests
* Type checking
* Linting
* Formatting checks
* Production build

For Vite projects, running the Vite build alone is not sufficient proof of TypeScript correctness. Run the configured TypeScript type-check command separately.

Run the smallest relevant test set first, followed by broader checks required by the repository.

Do not invent script names.

Do not report skipped checks as successful.

---

## 33. Dependency Rules

Before adding a dependency:

1. Confirm the current stack does not already solve the problem.
2. Confirm the package is actively maintained.
3. Check compatibility with installed versions.
4. Check bundle impact.
5. Check server and browser compatibility.
6. Check licensing if relevant.
7. Explain why a local implementation is insufficient.

Do not add a dependency without explicit approval when the task can reasonably be completed using the existing stack.

Do not add overlapping libraries for:

* Data fetching
* Forms
* Validation
* Dates
* State management
* UI primitives
* Icons
* Notifications

without an explicit migration or compatibility reason.

---

## 34. Naming Conventions

Use names that communicate product intent.

Preferred:

```text
LoginPage
LoginForm
useLoginMutation
useCurrentUserQuery
profileQueryKeys
usersRepository
mapUserDto
UserStatusBadge
ConfirmationDialog
```

Avoid:

```text
MainComponent
DataComponent
CommonComponent
Helper
UtilsComponent
useData
useApi
Manager
Handler
```

Use:

* `*.page.tsx` for feature page components when established
* `*.repository.ts` for API repositories
* `*.mapper.ts` for transport mapping
* `*.schema.ts` for validation schemas
* `use-*.query.ts` or established query naming
* `use-*.mutation.ts` or established mutation naming

Match existing repository naming over personal preference.

---

## 35. Import Rules

Use configured path aliases.

Avoid deeply nested relative imports.

Cross-module imports must use module public APIs.

Do not introduce circular module dependencies.

If two modules need each other's internal behavior, determine whether:

* Ownership is incorrect.
* A shared neutral component should be extracted.
* One module should expose a public contract.
* Page-level orchestration should coordinate them.
* The modules should remain separate but communicate through shared state or routing.

Do not solve circular dependencies by adding broader barrel exports without understanding the ownership problem.

Avoid oversized barrel files that export internal implementation accidentally.

---

## 36. Change Workflow

### Before Editing

1. Read the requirement.
2. Read applicable instructions.
3. Inspect the relevant module and feature.
4. Inspect nearby implementations.
5. Identify the rendering framework and router.
6. Identify installed package versions.
7. Check official documentation.
8. Identify state ownership.
9. Identify existing reusable UI.
10. Define success criteria.
11. Ask focused clarification questions when required.

### During Editing

1. Keep changes within the owning feature.
2. Use existing atoms before creating new primitives.
3. Keep repositories separate from query hooks.
4. Keep transport DTOs separate from internal entities when necessary.
5. Preserve server and client boundaries.
6. Add or update tests.
7. Keep the diff focused.
8. Avoid unrelated cleanup.
9. Preserve accessibility.
10. Handle all relevant asynchronous states.

### Before Completion

1. Review the complete diff.
2. Run relevant tests.
3. Run type checking.
4. Run linting.
5. Run the production build where applicable.
6. Check responsive behavior where affected.
7. Check loading, empty, error, and success states.
8. Verify no secrets entered the client bundle.
9. Verify no unrelated files changed.
10. Report executed and skipped checks accurately.
11. Report assumptions and unresolved risks.

---

## 37. Prohibited Actions

Unless explicitly requested, do not:

* Add ports or adapters.
* Add backend-style command or use-case layers.
* Add a state-management library.
* Add a form library.
* Add a UI library.
* Add a data-fetching library.
* Replace the established router.
* Change public routes.
* Change API contracts.
* Upgrade packages.
* Move feature code into shared prematurely.
* Call APIs directly from atoms.
* Put React Query behavior inside repositories.
* Parse raw transport errors in every component.
* duplicate server state in a global client store.
* mark broad Next.js trees as client components unnecessarily.
* place secrets in client-accessible environment variables.
* use `any` to bypass type errors.
* disable lint rules to avoid fixing code.
* remove tests.
* weaken assertions.
* create broad scripted rewrites without reviewing the resulting diff.
* claim validation was run when it was not.

---

## 38. Definition of Done

A frontend task is complete only when:

* The requested user behavior is implemented.
* Code is placed in the correct module and feature.
* Repositories contain transport behavior only.
* Server state is owned by the approved fetching library.
* DTO-to-entity mapping is explicit where required.
* Components follow atom, molecule, feature, and page boundaries.
* Next.js server and client boundaries remain correct where applicable.
* Loading, empty, error, and success states are handled.
* Accessibility is preserved.
* Responsive behavior is preserved where affected.
* Relevant tests pass.
* Type checking passes.
* Linting passes.
* The relevant production build passes.
* No secrets are exposed to the browser.
* No unrelated changes are included.
* Executed and skipped validations are reported accurately.
* Assumptions and unresolved risks are documented.
