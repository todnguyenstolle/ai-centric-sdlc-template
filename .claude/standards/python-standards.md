# Python Coding Standards

**Style Guide:** PEP 8  
**Python Version:** 3.11+  
**Naming Convention:** snake_case

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Variables | snake_case | `sensor_reading` |
| Functions | snake_case | `validate_temperature()` |
| Classes | PascalCase | `SensorValidator` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_TEMPERATURE` |
| Private | _leading | `_internal_method()` |
| Modules | snake_case | `sensor_validator.py` |

## Examples
```python
# ✅ Good
def calculate_average(values: List[float]) -> float:
    """Calculate average of values."""
    total = sum(values)
    count = len(values)
    return total / count if count > 0 else 0

class SensorValidator:
    """Validates sensor data."""
    MAX_TEMPERATURE = 120.0
    
    def validate(self, temp: float) -> bool:
        """Check if temperature is valid."""
        return 0 <= temp <= self.MAX_TEMPERATURE

# ❌ Bad
def calcAvg(vals):  # camelCase, abbreviated
    return sum(vals) / len(vals)

class sensor_validator:  # snake_case for class
    pass
```

## Type Hints

Always use type hints:
```python
def process_data(data: Dict[str, Any]) -> ValidationResult:
    pass
```

## Documentation

All public functions need docstrings:
```python
def validate_temperature(temp: float) -> bool:
    """
    Validate temperature is within range.
    
    Args:
        temp: Temperature in Celsius
    
    Returns:
        True if valid, False otherwise
    
    Raises:
        ValueError: If temp is not a number
    """
    pass
```

## Tools

- `black` - Code formatter
- `mypy` - Type checker
- `pylint` - Linter (min score: 8.0)
- `pytest` - Testing
