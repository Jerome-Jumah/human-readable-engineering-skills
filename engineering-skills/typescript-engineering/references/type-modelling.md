# Type Modelling

## Type vs Interface
- Use `type` for unions, intersections, mapped types, conditional types, aliases, and discriminated unions.
- Use `interface` when declaration merging, class contracts, public extension points, or repository convention makes it appropriate.
- Follow repository consistency when either form is equivalent.
- Do not create style-only refactors converting one form to the other.

## Type Safety
- Use `unknown` for genuinely unknown values.
- Narrow types before use.
- Use discriminated unions for meaningful state machines.
- Perform exhaustive checks where appropriate.
- Explicitly define return types when they communicate public contracts.
- Avoid type assertions (`as`) unless firmly justified.
- Design domain types that make invalid states difficult to represent.
