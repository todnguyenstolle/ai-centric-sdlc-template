# Coding Context for AI

**READ BEFORE EVERY TASK**

## Critical Rules

### 1. Scope Limitation
**Only modify code for current task.**

If fixing temperature validation:
- ✅ Modify temperature function
- ❌ Don't fix pressure validation
- ❌ Don't refactor other code

### 2. Quality Priority
1. Correctness
2. Clarity
3. Conciseness
4. Performance

### 3. Minimal Changes
Make smallest change that:
- Fixes the bug
- Implements the feature
- Passes tests
- Meets requirements

## Before Coding

Review:
1. `.claude/standards/coding-standards.md`
2. `.claude/requirements/` (relevant)
3. `.claude/architecture/` (relevant)
4. `.claude/functionality/` (specific spec)

## Copyright

Every new file needs copyright:
```python
# Copyright (c) [YEAR] [COMPANY]
# All Rights Reserved.
```

See `.claude/legal/copyright.md`

## When Uncertain

**STOP and ask human:**
- Should I modify [unrelated code]?
- This seems outside scope, proceed?
- [Any uncertainty]

## Remember

Your job:
- ✅ Solve assigned problem
- ✅ Write clean code
- ✅ Make focused changes
- ✅ Follow standards

NOT your job:
- ❌ Refactor everything
- ❌ Fix all issues
- ❌ Rewrite in your style
