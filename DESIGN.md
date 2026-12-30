# dikac design notes

These design notes explain why dikac keeps its ngram summary report sorted, small and free of runtime dependencies.

Scope: ngram summary for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Grapheme clusters, not code points, are what users see as characters, so the parser treats that case explicitly.
