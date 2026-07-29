# External Data

Treat the following sources as untrusted:
- Request bodies
- API responses
- Form data
- Environment variables
- Database values from weak schemas
- Message queues
- Files
- Local storage

## Handling Untrusted Data
- Require runtime validation at trust boundaries when data is not guaranteed by the type system.
- Prefer explicit mapping from validated input into domain or application types.

## Spread Syntax
Do not arbitrarily prohibit spread syntax, but use it carefully.

**Allow when:**
- The shape is trusted.
- Immutable updates remain readable.
- Copied fields are intentionally preserved.

**Avoid when:**
- Spreading unvalidated external input.
- It hides which fields cross a trust boundary.
- Property overwrite order is unclear.
- It is incorrectly treated as a deep clone.
- It copies class instances or special objects unexpectedly.
