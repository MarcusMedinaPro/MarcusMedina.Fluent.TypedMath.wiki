# MarcusMedina.Fluent.TypedMath

Fluent, type-safe mathematical operations on numbers. Chain calculations on `int`, `double`, `long` and more — including physical units like `Meters`, `Kilograms` and `Fahrenheit`.

```bash
dotnet add package MarcusMedina.Fluent.TypedMath
```

## Why this exists

> This one comes from 2011, a period when a lot of things in my life — work and home — were going wrong at once. I noticed letters and numbers had started swapping places or seeming to dance on the line, and realised the stress had brought on a mild touch of what's usually called dyslexia. That got me thinking about what it's like for people who deal with that regularly — I researched bionic reading, and stumbled onto dyscalculia along the way. So I decided to turn maths, which I love, into more of a text-based, step-by-step form, to take the pressure off writing long calculations crammed onto a single line. I remembered doing electrical drawings from code once — working out placements on an A4 page — and how breaking those calculations into named, reusable methods, instead of cramming them into one spot, was what made that kind of coding possible again when the stress had made it genuinely hard. The stress eventually settled, and after a few years I was back to programming as usual — but this library is what came out of that stretch.
>
> In this case, I wanted every calculation to be able to stand on its own line, named and reusable, rather than buried inside a longer expression.

## Who this is for

- **New to C#?** See how method chaining turns a cramped one-line calculation into a readable, step-by-step sequence — good for building intuition about fluent APIs.
- **Professional?** Type-safe unit math (`Meters`, `Kilograms`, `Fahrenheit`) that catches unit-mismatch bugs at compile time — useful anywhere a wrong unit conversion would be a costly mistake (engineering calculators, physics sims, scientific tooling).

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
