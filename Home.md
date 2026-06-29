# MarcusMedina.Fluent.TypedMath

Fluent, type-safe mathematical operations on numbers. Chain calculations on `int`, `double`, `long` and more — including physical units like `Meters`, `Kilograms` and `Fahrenheit`.

```bash
dotnet add package MarcusMedina.Fluent.TypedMath
```

## Pages
- [[Getting Started]]
- [[API Reference]]

## Quick Example

```csharp
using MarcusMedina.Fluent.TypedMath;

int result = 10.Add(5).Multiply(2).Subtract(3);  // 17

var distance = new Meters(100);
var time     = new Seconds(10);
var speed    = distance.Divide(time.Value);       // 10 m/s
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Fluent.TypedMath/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Fluent.TypedMath)
