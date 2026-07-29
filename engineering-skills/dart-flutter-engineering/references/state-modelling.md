# UI State Modeling

Represent meaningful states explicitly instead of using loosely coupled variables.

**Common States:**
- Initial
- Loading
- Success
- Empty
- Validation failure
- Recoverable failure
- Terminal failure

**Implementation:**
- Avoid multiple boolean flags that can create contradictory states.
- Use sealed classes, enums, or other explicit state modeling when appropriate.
