# dojo

Plugin with elite tutor skills. Each teaches a topic through Socratic questions, quizzes and hands-on practice, and tracks progress across sessions in `practice/` (gitignored).

| Skill | Teaches |
| --- | --- |
| [elite-devops](skills/elite-devops/) | Docker, Jenkins, GitHub Actions, Terraform, AWS |
| [elite-system-design](skills/elite-system-design/) | System design and architecture (DDIA-based) |

## Install

```
/plugin marketplace add feralonsomaccari/my-AI
/plugin install dojo@my-ai
```

Add a skill: new folder in `skills/<name>/` with a `SKILL.md`, add a row here, bump `version` in `.claude-plugin/plugin.json`.
