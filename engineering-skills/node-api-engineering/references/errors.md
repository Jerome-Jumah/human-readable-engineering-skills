# Error Handling

Require the following for API errors:
- Central error mapping.
- Typed or structured application errors.
- Safe public error responses (do not leak internal system details).
- Internal logging for unexpected failures.
- Preservation of error context.
- No broad silent catches (`catch (e) {}`).

**Express Specifics:**
- Express error middleware must use all required parameters (e.g., `(err, req, res, next)`).
- Do not assume every thrown value has a `.status` or `.message` property. Handle `unknown` error types safely.
