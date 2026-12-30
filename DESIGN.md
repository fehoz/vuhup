# paror design notes

These design notes explain why paror keeps its ini guard report sorted, small and free of runtime dependencies.

Goals: ini guard for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Variable expansion like ${VAR} is loader-specific, so the parser treats that case explicitly.
