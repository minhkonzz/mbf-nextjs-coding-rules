# Naming Convention

- DO NOT use snake_case or camelCase for any filenames.
- Standard files and directories must strictly use **kebab-case** (e.g., `user-profile.ts`, `api-service.js`).
- Always verify the naming convention before creating a new file or renaming an existing one to maintain project consistency.
- Variable names MUST be semantically clear, DO NOT using ambiguous names such as `items`, `list`, etc.  to enhance code readability.

# Coding Standards

- Use arrow functions for event handlers.
- Use template literals for string concatenation.
- DO NOT forget error handling.
- DO NOT use literal numbers or strings directly in business logic (e.g., `if (status === 1)` or `setTimeout(fn, 3000)`).

# Logic & Code Complexity

- **Single Responsibility Principle**: Each function or component must do only one thing. Break down large functions (>30 lines) into smaller, reusable utilities.
- **Early Returns**: Use early returns to reduce nested `if-else` blocks and improve code readability.
- **Pure Functions**: Favor pure functions without side effects for business logic to ensure easier unit testing.

# Constants Declaration

- All constants should be declared in the `src/constants` directory.
- All constants must be named using **SCREAMING_SNAKE_CASE** (e.g., `MAX_RETRY_COUNT`, `API_BASE_URL`, `DEFAULT_THEME`).
- This applies to all top-level constant definitions, configuration values, and environment variables.
- Constants should be declared in a separate file for each module (e.g., `api.ts`, `config.ts`).
- For constants used across multiple files or modules, they must be defined in `src/constants/common.ts`.

