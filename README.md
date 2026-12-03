# Safe Uninstall Skill

A Windows-focused agent skill for investigating application removal and residual files without treating personal data or shared components as disposable.

## Install

```sh
npx skills add parraml/safe-uninstall-skill
```

## Use

Ask your agent to investigate uninstalling a specific Windows application. The skill starts read-only, requests approval before uninstalling, and requests separate approval before cleaning an evidenced set of leftovers. It preserves uncertain or shared items and requires a viable backup and recovery plan for cleanup.

This is guidance for an agent, not a guarantee of safe deletion. Review the plan and backups before approving changes. No Windows application is removed by installing the skill.

## Layout

- `skills/safe-uninstall/SKILL.md` — agent instructions.
- `skills/safe-uninstall/references/windows-workflow.md` — detailed Windows investigation and safety guidance.

## License

Apache-2.0. See [LICENSE](LICENSE).
