---
name: dart-flutter-engineering
description: Skill for Dart and Flutter development. Trigger when creating or modifying Flutter widgets, Dart services, state management, or UI architecture.
---

# Dart and Flutter Engineering

This skill applies to all Dart and Flutter projects, focusing on widget design, state management, and async lifecycle safety.

## 1. Dart Conventions
Follow standard Dart naming and formatting conventions:
- `UpperCamelCase` for types.
- `lowerCamelCase` for variables, methods, and parameters.
- `lowercase_with_underscores` for file names.
- Formatter-controlled layout.

**Do NOT** invent cross-language naming rules that conflict with Dart conventions.

## 2. Widget Responsibility
Widgets should have clear responsibilities.
See [Widgets](references/widgets.md) for guidelines on when to extract widgets.

## 3. State Ownership and Modeling
- Follow the repository's existing state-management approach. Do NOT introduce new state management libraries (e.g., Bloc, Riverpod, Provider, Redux, MobX, Signals) if a coherent solution already exists.
- Prefer immutable state and explicit state transitions.
- See [State Modeling](references/state-modelling.md) for representing UI state properly.

## 4. Lifecycle and Async Safety
Flutter has specific lifecycle considerations, especially when dealing with async work.
See [Async Lifecycle](references/async-lifecycle.md) for safe async handling and resource disposal.

## 5. Domain and Presentation Separation
Maintain separation between:
- Network and persistence concerns
- Application decisions
- Domain rules
- UI rendering
**Do NOT** add architectural layers that the application's size does not justify.

## 6. Navigation
- Follow the established navigation system in the repository.
- Avoid triggering navigation from deeply nested services or repositories.
- Make route arguments and result handling explicit.

## 7. Testing
Use appropriate testing strategies. See [Testing](references/testing.md).
