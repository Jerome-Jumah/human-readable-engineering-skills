# UI Components

## Component Responsibility
- Components should have a clear responsibility.
- Split components when they contain independent reasons to change, not merely because they exceed a line count.
- Avoid excessively fragmented components that make control flow harder to follow.

## Reusable Components
- Do not create generic reusable components from a single speculative use case.
- Prefer composition over large prop APIs and boolean-flag combinations.
- Use the established design system before creating new primitives.

## Performance
- Do not add memoization by default.
- Use `memo`, `useMemo`, and `useCallback` only when:
  - Referential stability is required.
  - A measured rendering problem exists.
  - An expensive computation benefits.
  - A dependency contract requires it.
- Prefer architectural fixes over blanket memoization.
