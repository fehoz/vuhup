# bijud design notes

These design notes explain why bijud keeps its sha256 score report sorted, small and free of runtime dependencies.

Goals: sha256 score for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Line-ending conversion changes the hash of a text file, so the parser treats that case explicitly.
