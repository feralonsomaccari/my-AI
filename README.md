# my-AI

My personal AI setup: Claude skills and agents I build and use.

## Structure

```
claude/
└── CLAUDE.md        # copy of my global ~/.claude/CLAUDE.md
skills/
└── dojo/            # elite tutors that teach me a topic
    └── elite-devops # Docker, Kubernetes, CI/CD, Terraform
```

## Install a skill

```bash
ln -s "$(pwd)/skills/dojo/<skill>" ~/.claude/skills/<skill>
```
