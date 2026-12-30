# gaquh design notes

These design notes explain why gaquh keeps its bogon scan report sorted, small and free of runtime dependencies.

Scope: bogon scan for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors), so the parser treats that case explicitly.
