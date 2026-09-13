# Advanced Usage

TypedMath is deliberately simple — it's extension methods, not a framework — but a few behaviors are worth knowing before you rely on it.

## Cross-type math truncates, it doesn't convert

Every arithmetic method (`Add`, `Subtract`, `MultipliedWith`, `DividedBy`, `Modulus`, `ChooseIfHigher`, `ChooseIfLower`, `DifferenceFrom`...) has an overload for every other supported numeric type. The receiver's type wins: the argument is cast to it with a plain C# cast before the operation runs.

```csharp
using MarcusMedinaPro.TypedMath.IntExtension;

int result = 5.Add(2.9);   // 7, not 7.9 or 8 — 2.9 is cast to (int)2.9 = 2 first
```

If you need the precision of the wider type, chain on that type instead:

```csharp
using MarcusMedinaPro.TypedMath.DoubleExtension;

double result = 5.0.Add(2.9);  // 7.9
```

## Floating-point equality uses an epsilon

`IsEqualTo` / `IsNotEqualTo` on `float`, `double`, and `Half` compare with `Math.Abs(x - other) < Epsilon` rather than `==`, so two values that differ only by floating-point rounding error still compare equal. Integer types use plain `==`.

## Deprecated misspelt aliases

`Substract`, `SubstractPercent`, and `DiferenceFrom` exist on every numeric type and behave identically to `Subtract`, `SubtractPercent`, and `DifferenceFrom` — they're `[Obsolete]`-marked leftovers from an early typo, kept only for backward compatibility and slated for removal in v3.0.0. Don't write new code against them; your IDE will flag them.

## Array extensions: watch which ones mutate

Almost every array extension (`SortArrayAsc`, `SortArrayDesc`, `GetFirstHalf`, `GetLastHalf`, `GetMiddle`, `IncreaseAllValuesWith`, `DecreaseAllValuesWith`, `SetNewArraySize`, `GetValuesHigherThan`, `GetValuesLowerThan`) returns a **new** array and leaves the original untouched.

`RotateLeft()` and `RotateRight()` are the exception — they shift elements in the existing array in place and return that same reference:

```csharp
using MarcusMedinaPro.TypedMath.IntCollections;

int[] values = { 1, 2, 3, 4 };
int[] rotated = values.RotateLeft();   // { 2, 3, 4, 1 }
// values is now { 2, 3, 4, 1 } too — rotated is the same array, not a copy
```

`GetValuesHigherThan(x)` / `GetValuesLowerThan(x)` are inclusive of `x` (`>=` / `<=`), not strictly greater/less than — worth checking if you're filtering on a boundary value.

## Everything is `[Pure]`-style, not fluent-chained state

Unlike a builder-style fluent API, TypedMath has no shared context object — each call takes its inputs and returns a value. That means you can freely chain (`10.Add(5).MultipliedWith(2)`), but each step is an independent, side-effect-free computation (aside from the two `Rotate*` methods above).
