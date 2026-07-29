# Effects and Asynchronous Behavior

## Effects
Effects should synchronize with external systems.
**Do NOT** use effects for:
- Ordinary derivation (calculating values).
- Event handling.
- Copying props into state without a clear reason.
- State transitions that belong in the triggering event.

**Cleanup:**
Require cleanup for subscriptions, timers, observers, and cancellable work.

## Asynchronous Behavior
When handling asynchronous work (e.g., data fetching), you must account for all possible states:
- Loading
- Empty
- Success
- Validation failure
- Recoverable error
- Unrecoverable error
- Stale response
- Cancellation
- Retry behavior

Avoid race conditions and stale state updates.
