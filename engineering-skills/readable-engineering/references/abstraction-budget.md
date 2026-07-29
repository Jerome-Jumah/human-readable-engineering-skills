# Abstraction Budget

## Criteria for New Abstractions
You may introduce a new abstraction only when it:
- Removes demonstrated duplication.
- Establishes a necessary architectural boundary.
- Materially improves testability.
- Isolates an unstable dependency.
- Simplifies multiple current call sites.
- Follows an abstraction already established in the repository.

## Justification Requirement
Before introducing the abstraction, you must explain:
- The concrete duplication or coupling being solved.
- Why the existing design is insufficient.
- Which current call sites will benefit.
- What complexity the new abstraction introduces.

**Prohibited:** Do not add wrappers, factories, adapters, base classes, generic helpers, configuration layers, or reusable components solely for possible future use.
