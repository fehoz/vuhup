# fevot design notes

These design notes explain why fevot keeps its seq trace report sorted, small and free of runtime dependencies.

Goals: seq trace for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
