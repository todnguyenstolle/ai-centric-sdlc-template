# .claude Directory

Complete AI-assisted development documentation.

## Structure
```
.claude/
├── auth/                      # Credentials
├── architecture/              # System design
├── methodology/               # TDD workflow
├── gates/                     # Milestone reviews
├── requirements/              # Business requirements
├── functionality/             # Testable specifications
├── standards/                 # Coding standards
├── legal/                     # Copyright/license
├── project/                   # Vision & roadmap
├── development/               # Dev standards
├── tasks/                     # Task management
├── decisions/                 # ADRs
├── context/                   # Domain knowledge
└── prompts/                   # AI instructions
```

## For AI (Claude)

Before every task:
1. Read `.claude/prompts/coding-context.md`
2. Review relevant requirements and architecture
3. Follow standards in `.claude/standards/`
4. Only modify code related to current task

## For Developers

1. Define requirements in `requirements/`
2. Document architecture in `architecture/`
3. Review and approve tests before implementation
4. Approve at gate milestones

## Quick Start
```bash
# View project status
cat .claude/gates/README.md

# Check active tasks
ls .claude/tasks/active/

# Review coding standards
cat .claude/standards/coding-standards.md
```

## Key Principles

1. Human defines architecture, AI implements
2. Test-first development (TDD)
3. Gate-based progress with approvals
4. Complete traceability (Req → Test → Code)
5. Minimal scope changes per task
