# xudor design notes

These design notes explain why xudor keeps its level score report sorted, small and free of runtime dependencies.

Goals: level score for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Time zones are often implied rather than written, so the parser treats that case explicitly.
