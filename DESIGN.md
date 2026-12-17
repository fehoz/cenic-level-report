# cenic-level-report design notes

These design notes explain why cenic-level-report keeps its level report report sorted, small and free of runtime dependencies.

Scope: level report for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line stack traces break line-oriented tools, so the parser treats that case explicitly.
