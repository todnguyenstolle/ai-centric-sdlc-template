# Test-Driven Development (TDD) Workflow

## Process

### Phase 1: Test Design
1. AI proposes tests for functionality
2. Tests cover: happy path, edge cases, errors
3. Human reviews and approves tests
4. **GATE: No implementation until tests approved**

### Phase 2: Implementation
5. **RED Phase** - Remove placeholders, tests fail
6. **GREEN Phase** - Implement to pass tests
7. **REFACTOR Phase** - Clean up code
8. Human review and approval

## Rules

1. Tests before code (always)
2. Human approval required for tests
3. Tests must fail first (RED)
4. Only implement what tests require
5. Tests must pass before refactor

## Example
```bash
# Step 1: Write tests
# tests/test_sensor.py created with 10 tests

# Step 2: Human approves tests
# ✅ Approved

# Step 3: RED - Tests fail
$ pytest tests/test_sensor.py
# 10 failed

# Step 4: GREEN - Implement
# sensor.py implemented

$ pytest tests/test_sensor.py
# 10 passed ✅

# Step 5: REFACTOR
# Code cleaned up, tests still pass

# Step 6: Human review
# ✅ Approved for merge
```

See requirements/ and functionality/ for specifications.
