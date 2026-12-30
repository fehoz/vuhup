# leqij design notes

These design notes explain why leqij keeps its host lint report sorted, small and free of runtime dependencies.

Goals: host lint for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Leading zeros in dotted IPv4 are octal to some libraries, so the parser treats that case explicitly.
