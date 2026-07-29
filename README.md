# Human-Readable Engineering Skills

A reusable collection of agent skills for producing code that is understandable, maintainable, narrowly scoped, and consistent with the repository being edited.

These skills are designed for agent-assisted development across:

- TypeScript
- Node.js and API backends
- React and React Native
- Dart and Flutter

The central principle is simple:

> Agent-generated code is not complete merely because it works. It must also be understandable, reviewable, verifiable, and safe to maintain.

## Why this repository exists

Coding agents can move quickly, but they can also create problems that are difficult to detect immediately:

- unnecessary abstractions;
- unrelated refactors;
- unfamiliar architectural patterns;
- hidden failure paths;
- weak type safety;
- excessive file fragmentation;
- duplicated utilities;
- speculative reusable components;
- technically correct code that is difficult for a human to explain.

This repository provides a repeatable engineering process for avoiding those outcomes.

The skills focus on how an agent should inspect, reason, implement, verify, and explain a change—not only on formatting or syntax preferences.

## Included skills

### `readable-engineering`

The foundational skill for implementation, refactoring, debugging, and code review.

It enforces:

- repository-first investigation;
- human comprehension;
- narrow scope;
- an abstraction budget;
- domain-oriented naming;
- explicit error handling;
- focused verification;
- clear completion reports.

This skill should normally be used alongside one or more framework-specific skills.

### `typescript-engineering`

TypeScript guidance for:

- strict type checking;
- safe narrowing of unknown values;
- runtime validation at trust boundaries;
- domain-oriented type modelling;
- discriminated unions;
- `type` versus `interface`;
- safe use of spread syntax;
- module and export conventions;
- environment-appropriate TypeScript configuration.

### `node-api-engineering`

Guidance for Node.js APIs and backend services.

It covers:

- transport, application, domain, and infrastructure boundaries;
- request validation;
- authentication and authorisation boundaries;
- centralised error mapping;
- structured logging;
- persistence and transaction concerns;
- idempotency;
- Prisma usage;
- graceful shutdown;
- health checks;
- background job failure handling.

The skill does not force every project into the same controller, service, or repository structure.

### `react-engineering`

Guidance for React web applications and shared React Native principles.

It covers:

- component responsibility;
- state ownership;
- correct use of effects;
- asynchronous UI states;
- accessibility;
- design-system reuse;
- behaviour-focused testing;
- evidence-based performance optimisation;
- avoiding speculative reusable components.

### `dart-flutter-engineering`

Guidance for Dart and Flutter applications.

It covers:

- Dart naming and formatting conventions;
- widget responsibility;
- immutable and explicit state;
- asynchronous lifecycle safety;
- `BuildContext` usage;
- disposal of controllers and subscriptions;
- navigation boundaries;
- domain and presentation separation;
- unit, widget, and integration testing.

## Repository structure

```text
human-readable-engineering-skills/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
└── engineering-skills/
    ├── readable-engineering/
    │   ├── SKILL.md
    │   └── references/
    │       ├── abstraction-budget.md
    │       ├── completion-report.md
    │       ├── repository-first.md
    │       └── verification.md
    ├── typescript-engineering/
    │   ├── SKILL.md
    │   └── references/
    │       ├── external-data.md
    │       ├── modules-and-exports.md
    │       └── type-modelling.md
    ├── node-api-engineering/
    │   ├── SKILL.md
    │   └── references/
    │       ├── api-boundaries.md
    │       ├── errors.md
    │       ├── persistence.md
    │       └── prisma.md
    ├── react-engineering/
    │   ├── SKILL.md
    │   └── references/
    │       ├── effects.md
    │       ├── state-ownership.md
    │       ├── testing.md
    │       └── ui-components.md
    └── dart-flutter-engineering/
        ├── SKILL.md
        └── references/
            ├── async-lifecycle.md
            ├── state-modelling.md
            ├── testing.md
            └── widgets.md
```

## Recommended skill combinations

### TypeScript backend

```text
readable-engineering
typescript-engineering
node-api-engineering
```

### React web application

```text
readable-engineering
typescript-engineering
react-engineering
```

### React Native application

```text
readable-engineering
typescript-engineering
react-engineering
```

### Flutter application

```text
readable-engineering
dart-flutter-engineering
```

## How the skills work together

`readable-engineering` defines the shared engineering process:

1. Inspect the repository.
2. Locate the feature entry point.
3. Trace the affected execution flow.
4. Review neighbouring implementations.
5. identify existing conventions and abstractions.
6. Define the smallest coherent change.
7. Implement using established repository patterns.
8. Verify with focused feedback loops.
9. Explain the final result.

The framework-specific skills add language and ecosystem guidance without duplicating the foundational process.

When instructions conflict, use this precedence order:

1. Correctness and security requirements.
2. Explicit task requirements.
3. Existing repository architecture and conventions.
4. Repository-specific agent instructions.
5. These engineering skills.
6. Framework defaults.
7. Agent preference.

## Installation

Install the repository interactively:

```bash
npx skills add Jerome-Jumah/human-readable-engineering-skills
```

List the available skills:

```bash
npx skills add Jerome-Jumah/human-readable-engineering-skills --list
```

Install all skills:

```bash
npx skills add Jerome-Jumah/human-readable-engineering-skills --skill '*'
```

Install selected skills:

```bash
npx skills add Jerome-Jumah/human-readable-engineering-skills \
  --skill readable-engineering \
  --skill typescript-engineering \
  --skill react-engineering
```

Install globally:

```bash
npx skills add Jerome-Jumah/human-readable-engineering-skills --global
```

Use a skill without permanently installing it:

```bash
npx skills use Jerome-Jumah/human-readable-engineering-skills@readable-engineering
```

## Example usage

```text
Implement debounced user search in the existing users page.

Use readable-engineering, typescript-engineering, and react-engineering.

Follow the repository's existing state-management and request patterns.
Do not introduce a new data-fetching library. Keep the change limited to the
user-search flow, run the focused tests and type-checking, and explain the
final execution path.
```

The skills should lead the agent to inspect the repository before deciding how to implement the feature.

## Core design principles

### Repository first

The repository is treated as evidence.

Agents inspect neighbouring implementations and reuse existing conventions before introducing new approaches.

### Human comprehension

A substantial change must be explainable through:

- its entry point;
- execution flow;
- changed files;
- state transitions;
- side effects;
- errors;
- edge cases;
- tests.

### Smallest coherent change

The skills reject unrelated refactors and speculative architecture.

“Smallest” does not mean applying a fragile patch. It means changing everything required for a complete solution and nothing unrelated.

### Abstraction budget

A new abstraction must solve a current, demonstrated problem.

Possible future reuse is not sufficient justification.

### Trust boundaries

External data remains untrusted until it has been validated and explicitly mapped into application or domain types.

### Verification

Agents begin with the narrowest useful test or static check, then expand verification according to the risk and scope of the change.

## What these skills deliberately avoid

These skills do not enforce:

- arbitrary minimum or maximum file sizes;
- a single folder structure for every repository;
- universal controller-service-repository architecture;
- blanket bans on spread syntax;
- mandatory interfaces for all object types;
- namespace imports to avoid wrapped imports;
- excessive documentation for obvious code;
- speculative abstractions;
- framework changes without clear justification.

## Validation

When contributing new skills or modifying existing ones, ensure they follow the Agent Skills format. Each skill should live in its own directory, contain a `SKILL.md` with YAML frontmatter, and use lowercase letters, numbers, and hyphens for its name.

Validate skills locally:

```bash
skills-ref validate ./engineering-skills/<skill-name>
```

Test local discovery and installation:

```bash
npx skills add . --list
npx skills add . --skill <skill-name>
```

## Contributing

We welcome contributions that improve agent reliability. A proposed rule should answer:

1. Which recurring agent failure does this prevent?
2. Is the rule operational and verifiable?
3. Does it respect existing repository conventions?
4. Does it belong in the shared skill or a framework-specific skill?
5. Could formatting, linting, or static analysis enforce it more reliably?
6. Does it introduce unnecessary context or duplication?

Avoid adding rules only for hypothetical completeness.

## Security

Agent skills are behavioural instructions and should be reviewed as carefully as executable code. We do not accept instructions that:

- expose source code or credentials;
- broaden permissions without justification;
- execute unreviewed scripts;
- weaken tests or security checks;
- override repository or user intent;
- hide side effects;
- silently suppress errors.

## Versioning

This project uses semantic versioning. Because these files influence agent behaviour, meaningful wording changes are recorded in `CHANGELOG.md`.

## Licence

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Status

This collection is intended to evolve through real project use. New rules are added after observing recurring failure modes, not merely to make the collection appear comprehensive.
