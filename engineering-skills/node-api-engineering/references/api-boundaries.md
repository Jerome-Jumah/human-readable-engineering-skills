# API Boundaries

## Transport Layer
Routes and controllers should handle:
- HTTP parsing
- Authentication context
- Request validation
- Status codes
- Response serialization
- Forwarding errors

They should not contain substantial business logic.

## Application and Domain Logic
Business operations should be testable without requiring a live HTTP request.
- Do not require every operation name to end in `Handler`.
- Use names based on actual responsibility (e.g., `createUser`, `createUserService`, `createUserCommandHandler`, `handleUserCreated`).

## Validation and Trust Boundaries
Request data must be validated before it is used as an application command.
- Avoid mutating `req.body` or passing it directly into persistence operations.
- Prefer this sequence:
  1. Parse and validate the input.
  2. Explicitly map to domain/application types.
  3. Invoke the application operation.
  4. Serialize the result.
