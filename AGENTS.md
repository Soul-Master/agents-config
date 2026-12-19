# Shared project guidelines

Repository-specific instructions take precedence when they conflict with the shared guidelines.

## Theme management

- Support both light and dark themes consistently across the application.
- Apply the following theme priority in descending order.
  1. Explicitly saved user preference.
  2. System theme preference.
  3. Light theme as the default fallback.
- Follow system theme changes automatically unless the user has explicitly selected a theme.
- Persist theme preferences only when the user manually changes the theme.
- Keep theme preferences independent of navigation, deep links, and shared application state.
