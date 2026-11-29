# 04 - Operations and Calculus

## 1. Arithmetic (Current Practical Layer)

DataLib/DataCore RT currently target known arithmetic entries first.

| Operation | Status | Notes |
|---|---|---|
| Add `+` | implemented in prototypes | BigInt/integer rank value arithmetic. |
| Subtract `-` | implemented | result may be negative; represent as sign+digits. |
| Multiply `*` | implemented | value/rank multiplication. |
| Divide `/` | implemented (integer truncation in RT scaffold) | divide by zero must error. DataCore spec discusses richer precision behavior. |
| Symbolic unknown arithmetic | not generally supported | should throw/return explicit unsupported status. |

## 2. Discrete Precision and Reversibility

From `DataCore/DiscreteNumbers.md`:

- Visible digit loss should not necessarily mean semantic loss.
- Example: `A / 2` in low visible precision may display `U/0-like`, but a hidden precision state could allow reversing to `A` when multiplied back, unless explicitly flushed.
- `CA` is described as memory flush/reset of hidden precision; `CE`/`C` have more conventional calculator semantics.

This is a key Laegna design requirement for "realtime" number manipulation: **make precision accounting explicit**.

## 3. Octave/Rank Calculus (Z, X, Y)

DataCore describes two related octave views:

- **T calculus**: value-preserving/transforming view across Z/X/Y-like bands.
- **R calculus**: keeps visible value/form while reinterpreting its basin/rank/meaning.

A practical implementation should separate:

1. `value` transform (numeric)
2. `representation` transform (digits/base/wave)
3. `rank/space metadata` transform (Z/X/Y, octave, observer)

## 4. Waveform Transform as Operation

Waveform conversion is an operation with strict semantics, not formatting sugar.

```text
rank digits --RANK_TO_WAVE(prev wave axis)--> wave digits
wave digits --WAVE_TO_RANK(prev wave axis)--> rank digits
```

Properties to test:
- Round-trip equality over supported R widths.
- Value preservation for defined domains.
- Base16 axis-independence (two base4 axes).

## 5. Width/Capacity Conversion

When moving between bases, width should scale by information capacity:

```text
targetWidth = ceil(sourceWidth * sourceBitsPerDigit / targetBitsPerDigit)
```

This preserves representational capacity; value preservation is checked by `toValue(convertedDigits)==originalValue` (within representable conventions).

## 6. Matrix/Curvature Intent (Advanced Spec)

DataCore README sketches a more advanced direction:

- Operations may be mapped from vector-like to matrix-like complexity as precision grows.
- Holographic/self-referential behavior: lost precision in one place may reappear in octave-resonant positions.
- Curvature should be mappable to an expressive simple number.

Implementation caution: treat these as **design targets**. Current code should expose clear, testable primitives before claiming full matrix/holographic calculus.

## 7. Z/X/Y Projection Functions (RT Scaffold)

The RT scaffold includes simple numeric projection helpers:

- `X -> Z`: `log_base(x)` (requires x>0)
- `Z -> X`: `base^z`
- `X -> Y`: `base^x`
- `Y -> X`: `log_base(y)` (requires y>0)

These are engineering helpers for log/lin/exp movement; they do not by themselves implement full Laegna metaphysical/physical claims.

## 8. Error and Unknown Policy

Recommended policy:

| Case | Behavior |
|---|---|
| division by zero | error |
| invalid digit for base | error |
| unknown/symbolic arithmetic | explicit unsupported error/result, never silent numeric coercion |
| lossy conversion | return report/flag; do not silently drop unknown state |
| out-of-range/negative where unsupported | explicit sign handling or error |
