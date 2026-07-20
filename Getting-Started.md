# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Fluent.TypedMath
```

Requires .NET 10+

## Fluent math on primitives

```csharp
using MarcusMedinaPro.TypedMath.IntExtension;
using MarcusMedinaPro.TypedMath.DoubleExtension;
using MarcusMedinaPro.TypedMath.LongExtension;

int    r1 = 10.Add(5).MultipliedWith(2);   // 30
double r2 = 3.14.MultipliedWith(2);        // 6.28
long   r3 = 100L.Subtract(25L);            // 75
```

Each numeric type has its own namespace (`IntExtension`, `DoubleExtension`, `LongExtension`, and so on) — import the ones matching the types you're chaining calculations on.

## Percentages and comparisons

```csharp
using MarcusMedinaPro.TypedMath.IntExtension;

int price       = 100.AddPercent(25);      // 125 — add 25% VAT
int discounted  = 100.SubtractPercent(10); // 90  — 10% off
bool isBigger   = 10.GreaterThan(5);       // true
int larger      = 10.ChooseIfHigher(3);    // 10
```

## Arrays

```csharp
using MarcusMedinaPro.TypedMath.IntCollections;

int[] values = { 4, 8, 15, 16, 23, 42 };
double avg  = values.GetAverage();     // 18
int max     = values.GetHighestValue(); // 42
int[] sorted = values.SortArrayAsc();
```

## Why TypedMath?

Standard C# arithmetic buries a calculation in a single dense line and hides what each step means:

```csharp
int a = 5;
double b = 2.5;
var c = a + b;  // works, but the intent isn't named
```

TypedMath turns each step into a named, readable call so a calculation can stand on its own line:

```csharp
5.Add(2.5)   // clearly "add 2.5 to 5" — easy to follow, easy to reuse
```

Note that TypedMath does not enforce unit or type safety — `Add`, `Subtract` and friends have cross-type overloads, so mixing `int` and `double` still compiles. The goal is readability for people who find dense expressions hard to parse, not compile-time unit checking.
