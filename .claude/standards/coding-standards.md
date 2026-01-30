# Coding Standards

## Priority Order

1. **Correctness** - Code must work correctly
2. **Clarity** - Code must be easy to understand
3. **Conciseness** - Code must be as simple as possible
4. **Performance** - Code must be optimized for speed

## Scope of Changes

**CRITICAL: Only modify code directly related to current task.**

### Forbidden
- ❌ Refactoring unrelated functions
- ❌ Fixing unrelated bugs
- ❌ Updating unrelated comments
- ❌ Changing unrelated formatting

### Allowed
- ✅ Modifying function being worked on
- ✅ Updating tests for that function
- ✅ Changing dependencies if required

## Code Quality

### Variable Naming
Use descriptive names:
```
# Good
machine_id = "BM313-001"
temperature_celsius = 85.5

# Bad
mid = "BM313-001"
temp = 85.5
```

### Function Length
- Ideal: <20 lines
- Maximum: 50 lines
- Break into smaller functions if longer

### Comments
- ✅ Explain "why" (business logic, decisions)
- ✅ Complex algorithms
- ❌ Don't explain "what" (code should be self-documenting)

## Performance

1. Correct first, fast second
2. Measure before optimizing
3. Know your performance requirements

## Error Handling

Use specific exceptions:
```python
# Good
try:
    data = validate_sensor_data(raw_data)
except ValidationError as e:
    logger.error(f"Validation failed: {e}")
except DatabaseError as e:
    logger.error(f"Database error: {e}")

# Bad
try:
    data = validate_sensor_data(raw_data)
except Exception as e:  # Too broad
    pass
```

## Forbidden Practices

1. ❌ Hard-coded credentials
2. ❌ Print statements in production
3. ❌ Broad exception catching
4. ❌ Mutable default arguments
5. ❌ SQL injection vulnerabilities

## See Also

- `python-standards.md` - Python specifics
- `typescript-standards.md` - TypeScript specifics
- `code-review-checklist.md` - Review checklist
