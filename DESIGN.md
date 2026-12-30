# wemis design notes

These design notes explain why wemis keeps its rate lint report sorted, small and free of runtime dependencies.

Scope: rate lint for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A 304 response carries no body, so validators matter, so the parser treats that case explicitly.
