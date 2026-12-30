# kisev design notes

These design notes explain why kisev keeps its zero guard report sorted, small and free of runtime dependencies.

Scope: zero guard for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Case folding is not the same as lowercasing for some scripts, so the parser treats that case explicitly.
