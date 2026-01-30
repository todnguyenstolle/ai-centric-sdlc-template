# My AI Project

**Company:** My Company  
**Created:** 2026-01-30  
**Author:** Tod Nguyen  
**Methodology:** AI-Centric SDLC with TDD

## Overview

This project follows a comprehensive AI-centric Software Development Life Cycle (SDLC) methodology with Test-Driven Development (TDD).

## Quick Start

### 1. Configure Authentication

```bash
cp .claude/auth/auth-template.md .claude/auth/auth.md
# Edit .claude/auth/auth.md with your credentials
```

### 2. Review Documentation

```bash
# Project overview
cat .claude/README.md

# Project vision
cat .claude/project/vision.md

# Coding standards
cat .claude/standards/coding-standards.md
```

### 3. Start Development

```bash
# Review TDD workflow
cat .claude/methodology/tdd-workflow.md

# Check current gate status
cat .claude/gates/README.md
```

## Project Structure

```
.
├── .claude/                    # AI SDLC documentation
│   ├── auth/                  # Credentials (gitignored)
│   ├── architecture/          # System design
│   ├── methodology/           # TDD workflow
│   ├── gates/                 # Milestone reviews
│   ├── requirements/          # Business requirements
│   ├── functionality/         # Testable specs
│   ├── standards/             # Coding standards
│   └── legal/                 # Copyright
├── projectweb/                # Project dashboard
├── src/                       # Source code
├── tests/                     # Test suites
└── infrastructure/            # IaC
```

## Development Workflow

1. **Write Tests First** - Define functionality through tests
2. **Get Approval** - Human reviews test suite
3. **RED Phase** - Tests fail (proving they work)
4. **GREEN Phase** - Implement to pass tests
5. **REFACTOR** - Clean up while tests pass
6. **Review** - Human approves implementation

See `.claude/methodology/tdd-workflow.md`

## Gate System

- **Gate 0:** Project Init - Documentation complete
- **Gate 1:** Architecture - Tests designed
- **Gate 2:** Foundation - Core components ready
- **Gate 3:** Alpha - Feature complete
- **Gate 4:** Beta - Production ready
- **Gate 5:** Production - Live release

Current status: `.claude/gates/README.md`

## Project Dashboard

```bash
cd projectweb
npm install
npm run dev
# Open http://localhost:5173
```

## Testing

```bash
# Run all tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=src --cov-report=html
```

## Documentation

All documentation in `.claude/`:

- Requirements: `.claude/requirements/`
- Architecture: `.claude/architecture/`
- Standards: `.claude/standards/`
- Decisions: `.claude/decisions/`

## License

Copyright © 2026 My Company. All Rights Reserved.

See `.claude/legal/copyright.md` for details.

## Contact

**Project Lead:** Tod Nguyen  
**Company:** My Company

---

*Generated with AI-Centric SDLC methodology*
