# Component Design

Use a practical subset of Atomic Design:

```text
Atoms -> Molecules -> Feature Components -> Pages
```

Add another composition level only when it clarifies ownership or reuse.

## Atoms

Atoms belong in `shared/ui`.

Examples:

- Button
- Input
- Label
- Checkbox
- Select
- Dialog
- Badge
- Tooltip
- Skeleton

Atoms may own visual variants, accessible primitive behavior, design tokens, and ref forwarding.

Atoms must not know feature entities, API contracts, routes, repositories, or authorization rules.

## Molecules

Molecules belong in `shared/components`.

Examples:

- Search field
- Password field
- Confirmation dialog
- Empty state
- Pagination control
- Form field wrapper

A shared molecule should be reusable across more than one feature or have clear design-system ownership.

Do not make a component generic by adding many unrelated boolean props.

## Feature Components

Feature components belong in the owning feature.

They may use:

- feature entities
- feature query and mutation hooks
- feature validation schemas
- shared atoms and molecules
- feature-specific interaction rules

Move only neutral reusable UI into shared. Keep business behavior in the feature.

## Pages

Pages are route-level feature compositions.

A page may:

- read route parameters
- read search parameters
- compose feature components
- handle page loading, empty, error, and success states
- coordinate page-level navigation

A page should not make raw HTTP calls or reimplement shared primitives.

## Accessibility

Accessibility is part of correctness.

For interactive UI:

- Use semantic elements.
- Preserve keyboard interaction.
- Preserve visible focus states.
- Associate labels with inputs.
- Provide accessible names.
- Use correct button types.
- Manage dialog focus.
- Provide text alternatives for meaningful images.
- Do not rely only on color to communicate state.
