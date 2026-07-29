# Async and Lifecycle Safety

Handle the lifecycle of async operations and resources carefully:
- **Mounted Checks:** Always verify if a widget is `mounted` after asynchronous gaps before calling `setState` or accessing `BuildContext`.
- **Async Boundaries:** Be careful with `BuildContext` usage across async boundaries.
- **Cancellation:** Handle cancelled or stale requests gracefully.
- **Disposal:** Ensure proper disposal of:
  - Controllers (TextEditingController, etc.)
  - Stream subscriptions
  - Timers
  - Focus nodes
  - Animation controllers
- **Navigation:** Be cautious of navigation occurring after async work completes, especially if the user has already navigated away.
