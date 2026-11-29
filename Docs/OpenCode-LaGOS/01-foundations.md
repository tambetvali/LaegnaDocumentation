# 01 - Foundations

## 1. What Laegna Math Is Trying to Do

Laegna math in this repository is presented as a number system that can represent **value, rank, octave, curvature, and interpretation space** together. It is not limited to a plain scalar line; it uses:

- **Base/rank-aware digits** (`I,O,A,E` in base 4; `O,A` in binary).
- **Octave/frequency reasoning** (Z/X/Y or log/lin/exp-like projections).
- **Discrete precision tracking** (hidden/omitted digits should be accountable).
- **Structural mappings** to physics units and symbolic systems.

## 2. Core Digit Alphabet (IOAE)

From `DataRfx/laegna.json` and DataCore/DataLib docs:

| Digit | Base-4 role | Common polarity intuition | Binary band intuition |
|---:|---|---|---|
| `I` | 0th in ordered base-4 digit list | inward/minus/initial | 00 in 2-bit encoding |
| `O` | 1st | negative/zero-side | 01 |
| `A` | 2nd | positive/unit-side | 10 |
| `E` | 3rd | outward/plus/maximal | 11 |

Important: in standard Laegna number encoding used by examples/DataLib, digits are ordered symbols with rank-sensitive value rules; do **not** treat `I` as a discardable positional zero like decimal leading zero unless a specific mode says so.

## 3. Ranks, Octaves, and Restarts

A recurring Laegna rule: **counting restarts at each digit length/rank**. A width-R sequence is interpreted in the rank range for that width, not as the same space as width-R+1 with a leading zero.

This is why `Examples/numbers.json` contains width-specific Laegna/Wave representations and why conversion tests compare by `(value, R/width)`.

## 4. Z, X, Y - Log, Lin, Exp Spaces

`linlogexp_conventions.md` defines a three-band convention:

| Band | Name/intuition | Space | Typical mapping |
|---|---|---|---|
| `Z` | Infer | logarithmic / inward | quantum/Planckian in PhySecs metaphor |
| `X` | Enter | linear / ordinary | Newtonian/algorithmic/human scale |
| `Y` | Exter | exponential / outward | relativistic/macro/civilizational-progress metaphor |

The combined realm is described symbolically as `(Z+X+Y)/3 = sqrt(X)` as a **Laegna structural convention**, not ordinary algebraic equality.

## 5. Observer and Coordinate System

The conventions introduce:

- `U` - total spatial coordinate system / Universe-as-space.
- `U'` - observer position/projection.
- `H_int`, `H_ext` - internal and external spaces.

This matters for number interpretation: a value can be read as a local scalar while its meaning depends on rank/band/observer framing.

## 6. Curvature and Frequency View

DataCore and LaeGOS docs use curvature/frequency metaphors:

- Numbers may be seen as **frequency-like compressed structures** over scales.
- A 2D octave can be imagined as doubling/scaling patterns where exponent and mantissa-like aspects separate roles.
- Waveform numbers are alternative representations that preserve value through a defined permutation, not a random visual transform.

## 7. Discreteness Principle

`DataCore/DiscreteNumbers.md` argues for **discrete calculus with retained precision**:

- A visible answer may lose digits at current precision.
- Hidden/remembered precision can allow reversible behavior in a controlled system.
- "CA/CE/C" semantics are suggested as memory-flush vs entry-clear distinctions.

Implementation status: partially represented in DataLib/DataCore RT by explicit unknown/symbolic handling and width/value rules; full reversible hidden-precision memory is a design goal, not fully implemented.

## 8. Even and Odd Basins

`DataLib/Essentials.md` gives a structural interpretation:

- **Even systems** (base 2/4/8/16...) tend to horizontal/mirrored/temporal-scalar behavior.
- **Odd systems** (base 3/5/7...) tend to vertical/layered/vector-matrix-like projection behavior.

This is used as a design heuristic for future basin support and symbolic overlays (elements, chakras, I Ching relations), not as a claim that all standard math treats parity this way.
