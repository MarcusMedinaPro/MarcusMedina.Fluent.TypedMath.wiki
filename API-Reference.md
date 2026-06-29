# API Reference

## Extension methods on primitives

Available on `int`, `double`, `long`, `float`, `decimal`, `byte`, `short`, and their unsigned variants.

| Method | Description |
|--------|-------------|
| `.Add(value)` | Addition — type-checked overloads |
| `.Subtract(value)` | Subtraction |
| `.Multiply(value)` | Multiplication |
| `.Divide(value)` | Division |
| `.Power(exponent)` | Exponentiation |
| `.Abs()` | Absolute value |
| `.Clamp(min, max)` | Clamp to range |
| `.Round(decimals?)` | Round to nearest |
| `.Floor()` | Round down |
| `.Ceiling()` | Round up |

## Physical unit types

| Type | Description |
|------|-------------|
| `Meters` | Distance in meters |
| `Kilometers` | Distance in kilometers |
| `Seconds` | Time in seconds |
| `Kilograms` | Mass in kilograms |
| `MetersPerSecond` | Velocity |
| `Fahrenheit` | Temperature |
| `Celsius` | Temperature |
| `Kelvin` | Temperature |

### Temperature conversions

```csharp
new Fahrenheit(212).ToCelsius()   // 100 °C
new Celsius(100).ToFahrenheit()   // 212 °F
new Celsius(0).ToKelvin()         // 273.15 K
```

### Unit arithmetic

```csharp
var d = new Meters(200);
var t = new Seconds(25);
var v = d.Divide(t.Value);   // MetersPerSecond
```
