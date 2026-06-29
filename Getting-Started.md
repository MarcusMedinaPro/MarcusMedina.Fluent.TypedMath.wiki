# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Fluent.TypedMath
```

Requires .NET 10+

## Fluent math on primitives

```csharp
using MarcusMedina.Fluent.TypedMath;

int    r1 = 10.Add(5).Multiply(2);    // 30
double r2 = 3.14.Multiply(2).Round(); // 6.28
long   r3 = 100L.Subtract(25L);       // 75
```

## Physical units

```csharp
var mass         = new Kilograms(70);
var acceleration = 9.81;
var force        = mass.Multiply(acceleration);  // 686.7 N

var temp = new Fahrenheit(98.6);
Console.WriteLine(temp.ToCelsius());  // 37 °C
Console.WriteLine(temp.ToKelvin());   // 310.15 K
```

## Why TypedMath?

Standard C# arithmetic silently mixes types:

```csharp
int a = 5;
double b = 2.5;
var c = a + b;  // works, but implicit cast — easy to miss
```

TypedMath makes the intent explicit and keeps the fluent style readable:

```csharp
5.Add(2.5)   // type error — you must be intentional about mixing
```
