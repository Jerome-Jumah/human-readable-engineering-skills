---
name: readable-engineering
description: Foundational engineering skill for readable, maintainable, and repository-consistent code. Trigger when implementing a feature, modifying code, refactoring, reviewing generated code, investigating a bug, or making architecture-affecting changes.
---

# Readable Engineering

This is the foundational skill for all code modifications. It prioritizes human comprehension, scope control, and repository consistency.

## 1. Repository-First Behavior
Before modifying code:
1. Locate the feature entry point.
2. Trace the affected execution path.
3. Inspect neighboring implementations.
4. Identify existing helpers, utilities, abstractions, and conventions.
5. Determine the smallest coherent change.
6. State material uncertainty before making assumptions.

See [Repository First](references/repository-first.md) for execution precedence and architectural boundaries.

## 2. Human Comprehension Requirement
Code is incomplete if the repository owner cannot reasonably explain how it works.
- For substantial changes, you must explain:
  - Entry point and execution flow.
  - Responsibility of every changed file.
  - State changes and external side effects.
  - Error paths and edge cases.
  - Tests protecting the behavior.
- Prefer simpler code when two approaches satisfy the same requirement.

## 3. Scope Control
Make the smallest coherent change possible.
**Do NOT:**
- Refactor unrelated files or rename unrelated symbols.
- Reformat untouched files.
- Replace dependencies without demonstrated need.
- Add architecture for hypothetical future requirements.
- Change public APIs unless strictly required.
- Remove apparently unused code without proving it is unused.

**Stop and Report If:**
- An architectural replacement is needed.
- Public APIs or persisted schemas must change.
- Contradictory tests or unclear existing behavior are found.
- The task scope expands unexpectedly.

## 4. Abstraction Budget
Introduce new abstractions only when strictly justified.
See [Abstraction Budget](references/abstraction-budget.md) for criteria on adding new abstractions.

## 5. Naming
- Use domain-oriented names.
- Use verbs for actions and nouns for entities/values.
- Use commonly understood abbreviations only.
- Match established repository terminology.
- **Avoid:** Ambiguous abbreviations, deleted letters, meaningless single-letter names, and generic names (`data`, `result`, `manager`) when domain-specific alternatives exist.

## 6. Comments and Documentation
- Do not document obvious code.
- Write comments to explain: *why* a decision exists, business constraints, invariants, non-obvious side effects, surprising behavior, and compatibility decisions.
- Use JSDoc/Dart documentation for public APIs only if it adds information beyond names and types.

## 7. Verification
Use the narrowest useful feedback loop first to verify changes.
See [Verification](references/verification.md) for testing requirements and anti-patterns.

## 8. Completion Report
Conclude your work with a concise final report.
See [Completion Report](references/completion-report.md) for required contents.
