# suwiz design notes

These design notes explain why suwiz keeps its page fix report sorted, small and free of runtime dependencies.

Goals: page fix for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
