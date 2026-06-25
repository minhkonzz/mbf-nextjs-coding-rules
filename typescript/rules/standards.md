# Type Safety

**Strict Typing**

Avoid using `any` at all costs. Use `unknown` if the type is truly dynamic, or define proper `interface`/`type` for all data structures.

**Explicit Return Types**

Always define explicit return types for functions and class methods to improve code readability and maintainability.

**Interfaces vs. Types**

- Use `interface` for defining object structures and classes to leverage declaration merging.
- Use `type` for unions, intersections, and primitive aliases.

**Null & Undefined Safety**

Use Optional Chaining (`?.`) and Nullish Coalescing (`??`) instead of loose falsy checks.

**Enum Restriction**

Prefer `const enums` or Literal Type Unions (e.g., `type Status = 'active' | 'inactive'`) over standard `enum` to reduce bundle size and ensure better type inference.

# Reliability

**Utility Types**

Leverage built-in utility types like `Pick`, `Omit`, `Partial`, and `Readonly` to avoid duplicating interface definitions.

**Exhaustive Checks**

Use the `never` type for exhaustive checks in `switch` or `if-else` blocks to ensure all union types are handled (e.g., `const _exhaustiveCheck: never = value`).

**Tuple & Array Safety**

Use `readonly` for array parameters that should not be mutated within a function.

**Type Guards & Assertions**

- Prefer Custom Type Guards (`is` keyword) over type assertions (`as`).
- Use `as const` for literal objects or arrays that should be treated as immutable values.

**No Non-null Assertions**

Avoid the non-null assertion operator (`!`). Use proper null checking or provide a fallback value.

**Generic Constraints**

Always use descriptive names for Generics (e.g., `TData`, `TResponse`) and apply constraints using `extends` where possible to maintain type safety.
