# Widgets

Widgets should have clear responsibilities.

## Extracting Widgets
Extract widgets when:
- They represent a meaningful UI concept.
- They have independent behavior.
- They improve testability.
- They are reused.
- The parent build method becomes difficult to understand.

**Do NOT** extract trivial widgets merely to reduce line count.
