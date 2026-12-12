# my-AI

My personal AI setup: Claude skills and agents I build and use. This repo is also a Claude Code plugin marketplace.

## Structure

```
.claude-plugin/marketplace.json  # marketplace manifest
claude/
└── CLAUDE.md                    # copy of my global ~/.claude/CLAUDE.md
plugins/
└── dojo/                        # elite tutors that teach me a topic
    └── skills/
        ├── elite-devops         # Docker, Jenkins, GitHub Actions, Terraform, AWS
        └── elite-system-design  # system design and architecture (DDIA-based)
practice/                        # progress, labs, notes (gitignored)
```

## Install

```
/plugin marketplace add feralonsomaccari/my-AI
/plugin install dojo@my-ai
```

Update: `/plugin marketplace update my-ai`
