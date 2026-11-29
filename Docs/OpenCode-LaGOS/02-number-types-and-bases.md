# 02 - Number Types and Bases

## 1. Standard Base Systems

From `DataRfx/laegna.json` and DataLib/DataCore:

| ID | Base | Digits (ordered) | Layout/notes |
|---|---:|---|---|
| `base2` | 2 | `O, A` | Binary Laegna. |
| `base4` | 4 | `I, O, A, E` | Core quaternary. |
| `base8` | 8 | `I, O, P, Q, R, A, E, F` | Octal-like Laegna digit set. |
| `base16` | 16 | `P,Q,R,S,T,U,V,W,C,D,E,F,G,H,J,K` | 4x4 grid semantics in UI/data. |
| `base4_4` / base44 concept | 16 | base16 digit order linearized | Double-quaternary / diagonal-friendly representation in DataLib. |

## 2. Special, Unknown, and Driver Symbols

| Symbol | Role | Notes |
|---|---|---|
| `W` | explicit zero value/special | `toValue(W...)=0` in DataLib convention; empty screen may display `U` but be value 0. |
| `U` | unknown/symbolic | Not arithmetic digit in normal arithmetic paths. Base4 driver encoding special-cased in DataLib. |
| `V` | known/omitted/unknown-family depending context | In B16D, `V` is known omitted bit position; `U` unknown bit. |
| `x` | removed bit | DataCore spec: bit removed; digit may be garbage-collected when all removed/empty by rule. |
| `∞` | special/extreme marker in some contexts | Appears in examples/ports; handle as symbolic/special, not normal digit. |

## 3. Driver Format

DataCore README defines the internal driver-style representation:

```text
["B4", "O", "A"]
```

- First element: base/driver tag (`B2`, `B4`, `B16D`, etc.).
- Following elements: bit/symbol positions (`O,A,U,V,x`, or symbols by type rule).

Examples from spec:

```text
["B4","V","U"]  # U unknown on less significant bit; first known/omitted
["B4","U","V"]  # upside-down-U case / significant-bit unknown in that notation
["B4","V","U","B4","A","A"] # mixed/tagged sequence concept
```

Driver arrays are **internal/canonical machine form**; UI should display Laegna symbols, not raw driver internals.

## 4. Waveform Numbers

Wave numbers are alternative representations, not a second ordinary positional base.

### Base-4 wave
Per `Examples/decoder.py` and DataLib:

- `WAVE_TO_RANK = [1,3,0,2]`
- `RANK_TO_WAVE = [2,0,3,1]`
- For each digit, if previous *wave* digit is in `{1,2}`, permute axis by table; else identity.
- Applied sequentially left-to-right.

### Base-16 wave
Apply the base-4 wave transform independently to the two base-4 axes of each base-16 digit:

- axes: `[3 - floor(d/4), d % 4]`
- reconstruct: `(3-axis0)*4 + axis1`

## 5. Diagonal / Matrix-Oriented Types

DataCore/DataRfx mention diagonal bases (B4D, B16D concepts). DataLib implements `B16D` as binary driver type:

- `O` = 0 bit
- `A` = 1 bit
- `U` = unknown bit
- `V` = known omitted position

This is useful for bit-state/hologram/driver experiments but is not identical to user-facing standard base-16 digits.

## 6. Even and Odd Base Interpretations

| Class | Examples | Structural interpretation | Possible overlays |
|---|---|---|---|
| Even | 2,4,8,16,64 | horizontal, mirrored, scalar/time-like digit progression | binary, hexagrams, octave grids |
| Odd | 3,5,7 | vertical, layered, band/projection emphasis | ZXY/triads, elements, chakras |

These overlays should be implemented as **skins/mappings or separate domain modules** unless the math rule itself is proven equivalent.

## 7. Symbolic Domain Mappings (Non-canonical math)

| Domain | Base idea | Repo status |
|---|---:|---|
| I Ching trigrams | base-8 / 3-bit | DataRfx has tables/json; interpretation layer. |
| I Ching hexagrams | base-64 / 6-bit | DataRfx/LaeChing references; ordering differs by convention. |
| Five elements | base-5 overlay | mentioned in DataLib/Essentials; not core arithmetic. |
| Seven chakras | base-7 overlay | mentioned as exploratory mapping. |

## 8. Compatibility Rule

When implementing or documenting a type, state clearly:

1. **Canonical value rule** (what numeric value it represents).
2. **Representation rule** (how digits/symbols encode it).
3. **Conversion rule** (what is preserved/lossy).
4. **Arithmetic rule** (what operations are defined/undefined for unknowns).
