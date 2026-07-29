# Persistence

Apply these patterns when working with data stores:
- Use transactions for atomic operations.
- Design for idempotency when retries are possible.
- Use unique constraints in the database schema, not just application code.
- Handle concurrency safely (e.g., optimistic locking).
- Implement efficient pagination for list endpoints.
- Avoid N+1 access patterns when querying related data.
- Maintain a separation between persistence models and domain/application types when the complexity justifies it.
