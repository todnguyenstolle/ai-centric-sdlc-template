# TypeScript Coding Standards

**Style Guide:** Airbnb + modifications  
**TypeScript Version:** 5.x  
**Naming Convention:** camelCase

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Variables | camelCase | `sensorReading` |
| Functions | camelCase | `validateTemperature()` |
| Classes | PascalCase | `SensorValidator` |
| Interfaces | PascalCase | `SensorData` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_TEMPERATURE` |
| Files | kebab-case | `sensor-validator.ts` |

## Examples
```typescript
// ✅ Good
function calculateAverage(values: number[]): number {
  const sum = values.reduce((a, b) => a + b, 0);
  return values.length > 0 ? sum / values.length : 0;
}

class SensorValidator {
  private static readonly MAX_TEMPERATURE = 120;
  
  validate(temp: number): boolean {
    return temp >= 0 && temp <= SensorValidator.MAX_TEMPERATURE;
  }
}

// ❌ Bad
function calculate_average(vals) {  // snake_case
  return vals.reduce((a,b) => a+b) / vals.length;
}

class sensorValidator {  // camelCase for class
}
```

## Type Safety

Always use explicit types:
```typescript
interface SensorData {
  machineId: string;
  temperature: number;
  timestamp: Date;
}

function processSensor(data: SensorData): ValidationResult {
  // ...
}
```

## Documentation

Use JSDoc for public functions:
```typescript
/**
 * Validate temperature is within acceptable range.
 * @param temp - Temperature in Celsius
 * @returns True if valid
 * @throws {ValidationError} If temperature out of range
 */
function validateTemperature(temp: number): boolean {
  // ...
}
```

## Tools

- `prettier` - Code formatter
- `eslint` - Linter
- `typescript` - Type checker
- `jest` - Testing
