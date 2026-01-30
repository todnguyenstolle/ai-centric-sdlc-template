# Testing Strategy

## Test Pyramid
```
      E2E
     /   \
    /     \
   Integration
  /         \
 /___________\
    Unit Tests
```

## Coverage Goals

- Unit: 90%+
- Integration: Critical paths
- E2E: User workflows

## Test Organization
```
tests/
├── unit/
│   ├── test_component1.py
│   └── test_component2.py
├── integration/
│   └── test_api.py
└── e2e/
    └── test_workflow.py
```

## Running Tests
```bash
# All tests
pytest tests/

# Unit only
pytest tests/unit/

# With coverage
pytest --cov=src
```
