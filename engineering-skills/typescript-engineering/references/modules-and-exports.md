# Modules and Exports

## Export Strategy
- Prefer named exports for application code.
- Allow framework-required and repository-established default exports.

## Import Strategy
- Do not require namespace imports (`import * as x`) merely because named imports wrap to multiple lines. Let the formatter handle line wrapping.
- Use namespace imports only when the imported module is intentionally used as a namespace.
