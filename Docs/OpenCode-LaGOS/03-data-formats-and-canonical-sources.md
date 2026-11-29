# 03 - Data Formats and Canonical Sources

## 1. Canonical vs Derived

| Category | Files | Rule |
|---|---|---|
| Canonical/reference | `DataRfx/laegna.json`, `Examples/decoder.py`, `Examples/numbers.json`, `Examples/numbers.bin.json` | Do not modify when building RT ports; consume as input/golden reference. |
| Core spec/docs | `DataCore/README.md`, `DataCore/DiscreteNumbers.md`, `PhysicalUnits.md`, `linlogexp_conventions.md` | Human/spec source; changes should be deliberate and versioned. |
| Existing prototype | `DataLib/*.js`, `DataLib/unittest.js`, `DataCode/*` | Working reference/prototype; can inform RT but has known gaps. |
| RT scaffold | `DataCore/rt_src`, `rt_tests`, `rt_ports`, `.github/workflows/datacore-rt.yml` | New implementation layer; should align to canonicals and tests. |

## 2. `laegna.json` (DataRfx)

Primary machine-readable digit/system source for current JS/RT work.

Contains:
- `laegnaNumberSystems` entries for base2/4/8/16 with `id`, `name`, `base`, `digits`, descriptions/metadata.
- Additional symbolic alphabets/mappings (I Ching, Laegna base alphabet, operators).

RT rule: load digit order and base definitions from this file; do not hardcode divergent digit orders.

## 3. `Examples/decoder.py`

Reference waveform/number behavior. Important functions/concepts:

- `LaegnaValueBase4(digits)` - rank/value style conversion for base4 digit lists.
- `WaveweaverValueBase4(digits)` - waveform to value.
- `WaveweaverDigitsBase4(digits)` - waveform digit transform.
- `numberlist(R)` - generates Laegna/Wave/Decimal rows for width R.

RT rule: waveform behavior in ports should be tested against the same semantics/vectors.

## 4. `Examples/numbers.json` / `numbers.bin.json`

Golden example files.

- `numbers.json`: base4 chapters by R; rows include `Decimal`, `Wave`, `Laegna` with `Num`, optional `Digits`, and special values like `W,V,U,∞`.
- `numbers.bin.json`: base2/binary examples.

Use for regression/golden tests. Be careful with JSON numeric forms (some values appear as strings/numbers depending context).

## 5. Driver / Internal Data Model

### Driver array

```js
["B4", "O", "A"]
```

### Bit semantics

| Bit/Symbol | Meaning |
|---|---|
| `O` | 0 / false / off |
| `A` | 1 / true / on |
| `U` | unknown |
| `V` | known/omitted position (context-dependent by type) |
| `x` | removed bit / garbage-collect candidate |
| `W` | special zero marker (type/context dependent) |

### Mixed-base tagged sequence (spec intent)

```js
["B4","V","U","B4","A","A"]
```

This allows multiple tagged segments; RT implementation should parse conservatively and test any normalization rules before applying lossy cleanup.

## 6. Conversion Rules

### Value-preserving base conversion
When converting base/radix representation, preserve numeric value; compute target width by bit capacity:

```text
targetWidth = ceil(sourceWidth * sourceBitsPerDigit / targetBitsPerDigit)
```

Example: 3 base4 digits (2 bits each = 6 bits) -> 2 base16 digits (4 bits each).

### Standard <-> Wave
- Convert through defined permutation (base4) or dual-axis permutation (base16).
- Round-trip tests required: `wave -> rank -> wave` and `rank -> wave -> rank` for supported ranges.

### Symbolic/unknown conversion
- Arithmetic conversion may be unsupported for symbolic unknown inputs.
- Conversions that drop unknown state must be explicitly marked lossy; silent coercion is a bug.

## 7. JSON/Runtime Data Shapes

Recommended RT JSON shape for test vectors:

```json
{
  "base4": [{"R":1,"base":4,"value":1,"laegna":"I","wave":"I","laegnaDigits":[0],"waveDigits":[0]}],
  "base2": [{"R":1,"base":2,"value":1,"laegna":"O","bin":"O"}]
}
```

Recommended runtime number object:

```json
{
  "type": "base4",
  "digits": [0,1,1,2],
  "value": "23",
  "negative": false,
  "driver": ["B4","O","O","O","A","O","A","A","O"],
  "meta": {"width":4, "space":"X"}
}
```

Use strings for BigInt-safe transport across JSON/ports.
