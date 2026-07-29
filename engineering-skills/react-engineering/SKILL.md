---
name: react-engineering
description: Skill for React and React Native projects. Trigger when working on UI components, React state, hooks, or frontend testing.
---

# React Engineering

This skill applies to React and React Native development, focusing on component structure, state management, and rendering behavior.

## 1. Repository-First Behavior
Inspect the repository for established patterns before adding new paradigms:
- Component conventions
- State-management approach
- Routing
- Data-fetching patterns
- Design system
- Form library
- Testing approach
- Accessibility conventions

**Do NOT** introduce a second state-management or data-fetching system when the repository already has one.

## 2. UI Components & Responsibility
Components should have a clear responsibility.
See [UI Components](references/ui-components.md) for guidelines on component splitting, reusable components, and performance optimization.

## 3. State Ownership
Prefer the most localized state possible for the task.
See [State Ownership](references/state-ownership.md) for how to determine where state should live and avoiding derived state.

## 4. Effects and Asynchronous Behavior
Effects are for synchronizing with external systems, not for ordinary derivation.
See [Effects](references/effects.md) for effect requirements, cleanup, and handling asynchronous edge cases.

## 5. Accessibility
Accessibility is a core requirement for all UI code.
- **Web React:** Require semantic HTML, labels, keyboard access, visible focus, accessible names, and appropriate ARIA (only when native semantics are insufficient).
- **React Native:** Require appropriate accessibility labels, roles, and touch targets.

## 6. Testing
Use the repository's established testing stack to test observable behavior.
See [Testing](references/testing.md) for testing guidelines.
