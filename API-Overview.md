# API Reference

## Extension methods on primitives

Available on `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `nint`, `nuint`, `Int128`, `UInt128`, `Half`, `float`, `double`, `decimal` and `char`.

Each type has its own namespace, e.g. `MarcusMedinaPro.TypedMath.IntExtension` for `int`, `MarcusMedinaPro.TypedMath.DoubleExtension` for `double`. Import the one(s) you need:

```csharp
using MarcusMedinaPro.TypedMath.IntExtension;
```

| Method | Description |
|--------|-------------|
| `.Add(value)` | Addition — same-type and cross-type overloads |
| `.Subtract(value)` | Subtraction |
| `.MultipliedWith(value)` | Multiplication |
| `.DividedBy(value)` | Division |
| `.Modulus(value)` | Remainder |
| `.AddPercent(percent)` | Add a percentage of the value to itself |
| `.SubtractPercent(percent)` | Subtract a percentage of the value from itself |
| `.PercentOf(total)` | This value as a percentage of `total` |
| `.DifferenceFrom(value)` | Absolute difference between the two values |
| `.ChooseIfHigher(value)` | Returns whichever of the two is higher |
| `.ChooseIfLower(value)` | Returns whichever of the two is lower |
| `.GreaterThan(value)` | `bool` — is this value greater? |
| `.LessThan(value)` | `bool` — is this value smaller? |
| `.IsEqualTo(value)` | `bool` — equality (floating-point types use an epsilon comparison) |
| `.IsNotEqualTo(value)` | `bool` — inequality |
| `.IsPositive()` | `bool` |
| `.IsNegative()` | `bool` |

Cross-type overloads exist for every method above — e.g. `5.Add(2.5)` compiles because there's an `int Add(this int x, double addend)` overload that casts the argument to the receiver's type (`x + (int)addend`) before doing the arithmetic. So `5.Add(2.5)` silently truncates to `5.Add(2)` = `7` — no rounding, no checked-overflow, no exception. This library does **not** stop you from mixing numeric types at compile time, and cross-type math truncates like a normal C# cast. It exists to make calculations explicit and readable, not to enforce unit or precision safety. See [Advanced Usage](Advanced-Usage) for more on this.

> `Substract`, `SubstractPercent` and `DiferenceFrom` are deprecated misspelt aliases of `Subtract`, `SubtractPercent` and `DifferenceFrom`, kept for backward compatibility. They will be removed in v3.0.0 — use the correctly spelt names.

## Collection extension methods on arrays

Added in v2.1.0. Available on arrays of every supported numeric type, e.g. `int[]`, via `MarcusMedinaPro.TypedMath.IntCollections` (and the matching `<Type>Collections` namespace for other types).

```csharp
using MarcusMedinaPro.TypedMath.IntCollections;
```

| Method | Description |
|--------|-------------|
| `.GetAverage()` | Mean of all values |
| `.GetHighestValue()` | Maximum value |
| `.GetLowestValue()` | Minimum value |
| `.GetFirstValue()` | First element |
| `.GetLastValue()` | Last element |
| `.GetMiddleValue()` | Element at the midpoint |
| `.SumAllValues()` | Sum of all values |
| `.GetFirstHalf()` | First half of the array |
| `.GetLastHalf()` | Second half of the array |
| `.GetMiddle()` | Middle quarter of the array |
| `.GetValuesHigherThan(x)` | Values greater than **or equal to** `x` (new array) |
| `.GetValuesLowerThan(x)` | Values less than **or equal to** `x` (new array) |
| `.IncreaseAllValuesWith(add)` | Adds `add` to every element (returns a new array) |
| `.DecreaseAllValuesWith(dec)` | Subtracts `dec` from every element (returns a new array) |
| `.RotateLeft()` / `.RotateRight()` | Rotate array elements **in place** and return the same array reference |
| `.SortArrayAsc()` / `.SortArrayDesc()` | Sorted copy of the array |
| `.SetNewArraySize(size)` | Resized copy of the array |

Most of these are convenience wrappers over LINQ (`array.Average()`, `array.Max()`, `array.OrderBy()`, etc.) — use whichever reads better for your calculation. Note that unlike every other method in this table, `RotateLeft()`/`RotateRight()` mutate the input array and hand back the same reference rather than a copy — see [Advanced Usage](Advanced-Usage).
