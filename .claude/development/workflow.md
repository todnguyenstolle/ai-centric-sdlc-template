# Development Workflow

## Daily Workflow

1. **Morning**
   - Review active tasks
   - Pull latest code
   - Check gate status

2. **Development**
   - Follow TDD process
   - Commit frequently
   - Run tests before commits

3. **Evening**
   - Update task status
   - Push code
   - Update documentation

## Branching Strategy
```
main (production)
├── develop (integration)
│   ├── feature/FUNC-001-01
│   ├── feature/FUNC-001-02
│   └── bugfix/BUG-001
```

## Commit Messages

Format: `<type>: <component> - <description>`

Types:
- RED: Tests written
- GREEN: Implementation
- REFACTOR: Code cleanup
- FIX: Bug fix
- DOCS: Documentation
- TEST: Test updates
