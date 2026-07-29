---
name: typescript-engineering
description: Focused skill for TypeScript projects. Trigger when writing or modifying TypeScript code to ensure proper types, strictness, and robust data handling.
---

# TypeScript Engineering

This skill complements the `readable-engineering` skill with TypeScript-specific requirements.

## 1. Strictness
Prefer the following compiler options:
- `strict`
- `noUncheckedIndexedAccess`
- `forceConsistentCasingInFileNames`

Do **NOT** globally mandate environment-specific settings (e.g., `module`, `moduleResolution`, `target`, `lib`, `allowJs`, `skipLibCheck`, `removeComments`). Choose these based on the specific runtime, framework, and build tooling of the project.

## 2. Types and Interfaces
Do not rigidly force all object shapes to use interfaces.
See [Type Modelling](references/type-modelling.md) for when to use `type` versus `interface` and rules around type safety.

## 3. External Data
Treat external inputs as untrusted.
See [External Data](references/external-data.md) for handling untrusted data and spread syntax usage.

## 4. Modules and Imports
See [Modules and Exports](references/modules-and-exports.md) for guidance on imports and exports.

## 5. Tooling
Do not mandate `ts-node-dev`.
Allow the project to use its existing runtime and build tools, including `tsx`, native framework tooling, `tsc`, `tsup`, `esbuild`, `swc`, or Node's supported TypeScript execution.
