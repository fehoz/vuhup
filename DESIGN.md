# galom design notes

These design notes explain why galom keeps its lease guard report sorted, small and free of runtime dependencies.

Scope: lease guard for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- @reboot and other macros are not portable across schedulers, so the parser treats that case explicitly.
