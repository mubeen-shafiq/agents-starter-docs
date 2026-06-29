# Frontend Testing

Use tests to verify user-visible behavior and architectural boundaries.

## Unit Tests

Use unit tests for:

- pure mappers
- utility functions
- query key factories
- validation schemas
- state reducers

Keep unit tests focused on behavior, not private implementation details.

## Component Tests

Use component tests for:

- form behavior
- validation messages
- loading states
- error states
- empty states
- keyboard interaction
- conditional rendering
- feature components

Prefer testing components through accessible roles, labels, and user interactions.

## Network Boundary

Mock the network boundary rather than every internal hook when practical.

Repository and mapper tests should verify transport mapping.

Feature component tests should verify user behavior rather than raw HTTP implementation.

## End-to-End Tests

Use end-to-end tests for critical journeys:

- login
- registration
- password recovery
- protected navigation
- create or update workflows
- file upload
- important role-based behavior

## Validation Commands

The customized template must list real project commands for:

- unit tests
- component tests
- end-to-end tests
- type checking
- linting
- formatting checks
- production build

Do not report a skipped check as successful.
