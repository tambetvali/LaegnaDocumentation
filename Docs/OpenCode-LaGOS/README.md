# Laegna Math and LaeGOS Documentation

This folder is a structured documentation map for the **Laegna number/mathematics system** as represented across the `LaeGOS-Alpha` repository, with careful separation between:

- **Mathematical/specification material** (number systems, formats, operations, conversions, DataCore RT).
- **Physics/scale associations** (Planck/PhySecs mappings, Z/X/Y space conventions).
- **Mystic/symbolic associations** (Flower of Life, I Ching, chakra/element overlays) - included where they intentionally collide with Laegna structure, but not treated as the same kind of claim as tested math/code.

> Status note: this is documentation synthesized from repository files on 2026-11-29. Some concepts are implemented in code (`DataLib`, `DataCore/rt_*` scaffold), while others are described in specs/notes and should be read as design intent or interpretive framework.

## Document Map

| File | Purpose |
|---|---|
| [01-foundations.md](01-foundations.md) | Core Laegna ideas: ranks, octaves, log/lin/exp, Z/X/Y, observer/curvature framing. |
| [02-number-types-and-bases.md](02-number-types-and-bases.md) | Base systems, digits, even/odd basins, wave/diagonal/special types, unknowns. |
| [03-data-formats-and-canonical-sources.md](03-data-formats-and-canonical-sources.md) | Driver format, JSON/reference files, canonical generators, conversion rules. |
| [04-operations-and-calculus.md](04-operations-and-calculus.md) | Arithmetic, discrete/reversible precision, matrix/curvature intent, ZXY transforms. |
| [05-physics-and-scale-associations.md](05-physics-and-scale-associations.md) | Planck/PhySecs mappings, IOAEUV physical alphabet, scale-boundary interpretations. |
| [06-flower-of-life-iching-and-symbolic-collisions.md](06-flower-of-life-iching-and-symbolic-collisions.md) | Where symbolic systems collide with Laegna structure: Flower of Life, I Ching, elements/chakras. |
| [07-implementation-and-rt-roadmap.md](07-implementation-and-rt-roadmap.md) | What exists in DataLib/DataCore/rt, test vectors, port status, next implementation steps. |
| [08-glossary-and-references.md](08-glossary-and-references.md) | Glossary, notation, and source-file references. |

## Scope Boundary

| Layer | Treated as | Examples |
|---|---|---|
| Math/spec | Formalizable system rules | Base-4 digits `I,O,A,E`, driver `["B4","O","A"]`, width conversion, waveform permutation. |
| Code/implementation | Testable behavior | `DataLib/number-types.js`, `DataCore/rt_src/*.mjs`, `rt_tests/vectors.json`. |
| Physics association | Mapping/interpretation anchored to units | IOAE <-> Planck mass/length/time/energy; Z/X/Y <-> quantum/Newtonian/relativistic scale language. |
| Mystic/symbolic association | Interpretive overlay, useful for structure mnemonic | Flower of Life at t=2, I Ching 64/hexagrams, 5 elements, 7 chakras. |

## High-Level Summary

Laegna, as used in this repo, is not only a numeral notation. It is a **multi-layer number system** where:

1. **Digits carry structure**: binary/OA bands, quaternary IOAE, higher bases, and special unknown/special symbols.
2. **Values carry rank/octave context**: numbers can be interpreted by positional/rank conventions and by log/lin/exp (Z/X/Y) projections.
3. **Representation is transformable**: standard, wave, driver, and base-converted forms should preserve defined value semantics.
4. **Operations aim at discrete precision**: DataCore spec emphasizes retaining/remapping precision rather than losing it opaquely.
5. **Symbolic systems are mapped, not substituted**: I Ching and Flower of Life are used as structural mirrors in specific places, while physics uses Planck-scale correspondences as a separate mapping layer.

## Primary Source Areas

- `README.md` - LaeGOS-Alpha purpose and app vision.
- `linlogexp_conventions.md` - Z/X/Y, U, verse/subverse/metaverse, Laegna conventions.
- `PhysicalUnits.md` - Planck/IOAEUV physical alphabet mapping.
- `LaeGOS-Skydrive/DataCore/` - core number format/spec intent.
- `LaeGOS-Skydrive/DataLib/` - existing JS prototype and tests.
- `LaeGOS-Skydrive/DataRfx/` - `laegna.json`, I Ching, PhySecs, symbolic data.
- `LaeGOS-Skydrive/Examples/` - decoder and numeric golden examples.
- `LaeGOS-Skydrive/AC_FoL.md` - Flower of Life / Algorithm Consciousness narrative.
