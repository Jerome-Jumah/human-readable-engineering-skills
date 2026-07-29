# State Ownership

Determine state location based on the required scope.

**Prefer:**
- Local state for local concerns.
- Lifted state for shared sibling concerns.
- Context for stable cross-tree dependencies.
- Established global state tools for application-wide state.
- Server-state libraries only when already present or clearly justified.

**Avoid:**
- Storing derived values in state when they can be computed safely during render.
