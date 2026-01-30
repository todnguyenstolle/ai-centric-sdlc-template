# Refactoring Guidelines

## When to Refactor

- After tests passing (GREEN phase)
- Code works correctly
- Not during feature development
- Not mixed with bug fixes

## What to Refactor

- Extract duplicated code
- Improve naming
- Simplify logic
- Optimize performance

## What NOT to Refactor

- Unrelated code
- Code outside current task
- Multiple things at once

## Process

1. All tests passing ✅
2. Make one refactoring change
3. Run tests ✅
4. Commit
5. Repeat

## Remember

Refactoring = Better code, same behavior

Tests must pass after every change.
