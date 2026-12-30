# wonor design notes

These design notes explain why wonor keeps its escape trace report sorted, small and free of runtime dependencies.

Goals: escape trace for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Empty trailing columns change the field count per row, so the parser treats that case explicitly.
