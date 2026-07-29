# Verification

Always verify your changes. Use the narrowest useful feedback loop first:
1. Focused unit, component, or widget tests.
2. Affected feature tests.
3. Type-checking or static analysis.
4. Linting.
5. Formatting.
6. Integration tests.
7. Build.
8. Manual verification where automation is insufficient.

## Verification Anti-Patterns
You must **NOT**:
- Add unjustified `any` (in TypeScript).
- Add `@ts-ignore` or similar suppressions.
- Disable lint rules broadly.
- Weaken test assertions to make them pass.
- Catch and ignore errors silently.
- Return fallback values that hide invalid states.
- Mark tests as skipped merely to obtain a passing result.
