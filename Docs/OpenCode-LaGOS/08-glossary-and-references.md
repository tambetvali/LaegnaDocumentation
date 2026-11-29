# 08 - Glossary and References

## Glossary

| Term | Meaning in this repo |
|---|---|
| **Laegna** | The number/math/language framework used by LaeGOS; combines digit systems, rank/octave logic, and interpretive mappings. |
| **LaeGOS** | Laegna-based OS/calculator/app concept in this repository. |
| **IOAE** | Core base-4 digit alphabet: I,O,A,E. |
| **OA** | Base-2 digit alphabet: O,A. |
| **Driver** | Internal machine representation, e.g. `["B4","O","A"]`. |
| **Rank / R** | Width/digit-length/range context; counting can restart per rank. |
| **Octave** | Scale step (often doubling / 2D octave in Laegna discourse). |
| **Z/X/Y** | Infer/log, Enter/lin, Exter/exp projection bands. |
| **Waveform number** | Alternative digit representation preserving value via defined permutation. |
| **B16D** | Binary driver diagonal/base-16-driver form in DataLib; uses O/A/U/V bit states. |
| **U/V/x** | Unknown / known-omitted / removed-bit markers depending context. |
| **W** | Special zero value marker in current DataLib/Examples conventions. |
| **PhySecs** | "Physics Seconds" / Laegna physical-seconds concept: scale-anchored physical mapping layer. |
| **Flower of Life (FoL)** | Sacred-geometry pattern used as structural/cosmological metaphor in AC_FoL. |
| **I Ching** | 64-hexagram symbolic system mapped to binary/trigram/hexagram structures. |

## Notation

| Notation | Meaning |
|---|---|
| `B4`, `B16D` | Driver/base tags. |
| `["B4","O","A"]` | Driver array: tag + bit/symbol sequence. |
| `R=1..4` | Digit width/rank in Examples vectors. |
| `Z,X,Y` | Log, linear, exp bands/spaces. |
| `H_int`, `H_ext` | Internal and external space/horizon terms. |
| `U`, `U'` | Universe/coordinate system and observer position (convention). |

## Key References (Repo Paths)

### Core
- `README.md`
- `linlogexp_conventions.md`
- `PhysicalUnits.md`

### DataCore / DataLib / DataRfx / Examples
- `LaeGOS-Skydrive/DataCore/README.md`
- `LaeGOS-Skydrive/DataCore/DiscreteNumbers.md`
- `LaeGOS-Skydrive/DataCore/rt_README.md`
- `LaeGOS-Skydrive/DataCore/PORTING.md`
- `LaeGOS-Skydrive/DataCore/rt_src/*.mjs`
- `LaeGOS-Skydrive/DataCore/rt_tests/vectors.json`
- `LaeGOS-Skydrive/DataLib/README.md`
- `LaeGOS-Skydrive/DataLib/LaegnaNumberTypes.md`
- `LaeGOS-Skydrive/DataLib/Essentials.md`
- `LaeGOS-Skydrive/DataLib/number-types.js`
- `LaeGOS-Skydrive/DataLib/unittest.js`
- `LaeGOS-Skydrive/DataRfx/README.md`
- `LaeGOS-Skydrive/DataRfx/laegna.json`
- `LaeGOS-Skydrive/DataRfx/iching.md`
- `LaeGOS-Skydrive/DataRfx/physecs.json`
- `LaeGOS-Skydrive/Examples/decoder.py`
- `LaeGOS-Skydrive/Examples/numbers.json`
- `LaeGOS-Skydrive/Examples/numbers.bin.json`

### Symbolic/Narrative
- `LaeGOS-Skydrive/AC_FoL.md`
- `LaeGOS-Skydrive/DataRfx/I-Ching.md`
- `LaeGOS-Skydrive/DataRfx/I-ChingPhilosophy.md`

## Documentation Provenance

This documentation set was generated from repository files present in the local workspace. It is intended as a structured index and synthesis; when code/tests disagree with prose, treat tests/canonical data and explicit spec intent as the debugging starting point, and record the discrepancy.
