# Laegna ecosystem map: data, mathematics, lanes, and physics

This guide is a practical map of the core Laegna repositories. It is not a claim that every repository owned by tambetvali has been reviewed or that all ideas in these projects form one proven theory. The map follows links and contracts verified in the canonical number-system, lane, math, and physics repositories; it marks the difference between inspectable data, implemented behavior, proposed models, and physical claims.

## Start with the question you have

| If you want to… | Start here | What you can verify there |
| --- | --- | --- |
| Read exact number rows and use the canonical generators | [LaeGOS-Alpha / DataCore](https://github.com/tambetvali/LaeGOS-Alpha/tree/main/LaeGOS-Skydrive/DataCore) | JSON database shapes, Python/JavaScript decoder contract, extensions, tests, and ports. |
| Understand radius, glyphs, special rows, and dual ordering | [NumberSpace.md](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/NumberSpace.md) | Definitions and examples tied to canonical JSON. |
| Inspect lane axes, radius/glyph/step paths, and coordinates | [LaneDatabase.md](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/LaneDatabase.md) | SC5N format and the compact canonical `lanes.json` structure. |
| Work on the larger lane database and its exports | [LaeLane / LaneDatums](https://github.com/tambetvali/LaeLane/tree/main/LaneDatums) | Work data and compatibility context; see the nearby [Number-Lane-Bridge](https://github.com/tambetvali/LaeLane/blob/main/LaneDatums/LaneCounterSC5N/Number-Lane-Bridge.md). |
| Browse conceptual number-system chapters | [LaegnaNumberSystems / Chapters](https://github.com/tambetvali/LaegnaNumberSystems/tree/main/Chapters) | Explanatory models and explorations; see its [canonical-data bridge](https://github.com/tambetvali/LaegnaNumberSystems/blob/main/Chapters/Canonical-Data-and-Applications.md). |
| Find the project's mathematical-primitive vocabulary | [LaeMath / MathFuncs](https://github.com/tambetvali/LaeMath/tree/main/MathFuncs) | A conceptual/axiomatic source area; distinguish exposition from tested executable operations. |
| Read physics-oriented proposals and source material | [LaegnaPhysics](https://github.com/tambetvali/LaegnaPhysics) and [LaGOS-Physics-Laegna](https://github.com/tambetvali/LaGOS-Physics-Laegna) | Exploratory physics prose, symbolic models, and Lagenesis material; not experimental validation by themselves. |

## How the core pieces connect

```text
Laegna Logecs / digit vocabulary
                 │ symbols and interpretations
                 ▼
LaeGOS-Alpha canonical number data ─────── LaeGOS-Alpha decoder + tests
                 │ radius + glyph                 │ reproduces canonical files
                 ├────────────────────────────────┘
                 ▼
LaeGOS-Alpha SC5N lane database ◄──── LaeLane larger lane data / exports
                 │ coordinates and spans
                 ▼
visualization, indexing, animation, or a proposed domain model
                 │
                 └── physics meaning requires units, equations, assumptions,
                     and independent checks beyond the symbolic data
```

This map separates an implementation/data path from an interpretation path. A glyph can be a digit code, a key into a lane record, or a symbol in a conceptual text. Those uses may be related, but a reader should not silently identify them as the same mathematical object without the relevant mapping being defined.

## A worked canonical connection

At radius 1, the LaeGOS-Alpha number database has a row for glyph `I` with `Decimal.Signed` label `-8`. The SC5N lane database path `R["1"]["I"]["1"]` gives `Ten.Signed.Y = -2` and `X = 2`. The shared radius and glyph provide a useful lookup relationship; the fields have different meanings. The signed label is not the lane coordinate, and neither is a physical measurement just because it is numeric.

Use the code snippets and caveats in [Number-and-Lane-Recipes.md](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/Number-and-Lane-Recipes.md) for a Python, JavaScript, or `jq` lookup. The file-level contracts are in [NumberDatabase.md](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/NumberDatabase.md) and [LaneDatabase.md](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/LaneDatabase.md).

## A compact glossary

| Term | Read it as | Where to verify / caution |
| --- | --- | --- |
| **Radius (`R`)** | A chapter/size parameter used by number and lane data; JSON keys in lane trees are strings such as `"1"`. | [NumberSpace](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/NumberSpace.md); not automatically a physical radius. |
| **Glyph** | A Laegna symbol such as `I`, `O`, `A`, `E`, or a multi-digit form such as `II`. | [DecoderReference](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/DecoderReference.md). Its meaning depends on which representation is being read. |
| **Canonical database** | A checked-in JSON output that defines the expected output for the repository's generators and parity tests. | [NumberDatabase](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/NumberDatabase.md); canonical means specification for this data format, not a proof of every broader interpretation. |
| **Lane** | A coordinate/ordering view addressed by radius, glyph, and step, with Signed/UnSigned and Ten/Dec readings. | [Lanes](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/Lanes.md) and [LaneDatabase](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/LaneDatabase.md). |
| **Step / `Id`** | A 1-based position within a glyph record in the SC5N lane tree. | Read it from the lane record. Do not equate it with the number JSON row index. |
| **Axis span / `X`** | Stored extent associated with a lane axis at a radius. | It may scale a visualization; it has no unit such as metres unless another source defines one. |
| **Coordinate / `Y`** | Stored lane position on a named axis. | A discrete coordinate is not automatically a measured quantity or continuous function. |
| **Extension** | Added fields derived on top of base rows while preserving canonical base columns. | [ExtensionsReference](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/ExtensionsReference.md). |
| **Model / conjecture / analogy** | A proposed way to interpret or extend the data. | State definitions, assumptions, and possible falsifiers; do not describe an analogy as an implementation or established theorem. |

## Evidence levels for reading claims

Use these labels when documenting connections or asking an AI assistant to explain them:

1. **Data fact:** a field, record, file path, or exact output in a named repository revision.
2. **Implemented rule:** behavior in code with tests or reproducible output; cite the function and test/vector when possible.
3. **Mathematical result:** a proposition with explicit definitions and a proof. A formal-looking equation alone is not proof.
4. **Model or conjecture:** an explicit proposed mapping or hypothesis with assumptions and open checks.
5. **Analogy or interpretation:** a mnemonic or cross-domain resemblance, useful for exploration but not evidence of physical identity.
6. **Physical claim:** requires operational definitions, dimensions/units, equations, data or experiments, and comparison against established models. Symbolic correspondence alone does not establish it.

For example, the canonical SC5N file supports the statement “at `R=1`, glyph `I` has signed `Y=-2` and `X=2` in this record.” It does not by itself support “this coordinate measures a physical distance” or “the lane derives relativity.”

## Reading paths by audience

### New reader

1. [LaegnaDocumentation Introduction](../Introduction.md) — broad ecosystem context; treat it as orientation, not as the source of every technical contract.
2. [LaeGOS-Alpha GettingStarted](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/GettingStarted.md) — choose a data, understanding, or implementation path.
3. [NumberSpace](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/NumberSpace.md) → [Lanes](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/Lanes.md) → [Number-Lane-Bridge](https://github.com/tambetvali/LaeLane/blob/main/LaneDatums/LaneCounterSC5N/Number-Lane-Bridge.md).
4. Continue to the [number-system chapters](https://github.com/tambetvali/LaegnaNumberSystems/tree/main/Chapters) and note whether a passage is data, a derivation, or a proposal.

### Implementer

1. Read [DecoderReference](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/DecoderReference.md) and [ExtensionsReference](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/LaeGOS-Skydrive/DataCore/ExtensionsReference.md).
2. Inspect [DataCore ports](https://github.com/tambetvali/LaeGOS-Alpha/tree/main/LaeGOS-Skydrive/DataCore/ports) and their self-tests. Check the README for language/toolchain requirements.
3. Run `npm test` from the LaeGOS-Alpha repository root and compare against canonical JSON, as described in its [README](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/README.md).
4. For cross-repo changes, record source repository, path, revision, and contract; generated copies should not become independent authorities accidentally.

### Mathematics and physics reader

1. Start with the concrete canonical format and its finite examples.
2. Read [LaeMath MathFuncs](https://github.com/tambetvali/LaeMath/tree/main/MathFuncs) for the project's mathematical vocabulary and [LaegnaPhysics](https://github.com/tambetvali/LaegnaPhysics) for domain proposals.
3. Read [Lagenesis](https://github.com/tambetvali/LaGOS-Physics-Laegna/tree/main/Lagenesis) with its stated exploratory status. Its README expressly cautions that structural resemblance is not literal identity, mathematical consistency is not physical validation, and an exploratory reference is not a finished theory.
4. Before claiming a physical result, define variables, units, transformations, assumptions, predicted observables, and a way to compare with measurements or standard equations.

## Cross-repository stewardship

- Link to source documents rather than copying a long account of them into every repository.
- Keep small, local “start here” or “related work” notes next to the relevant data/code, and keep the longer ecosystem map here.
- Prefer stable paths and include repository names in links. If a link is to an implementation, point to the source file and test, not only to a conceptual overview.
- When a model is revised, record what changed and which canonical dataset or code version it is compatible with.
- Add new repositories to this map only after inspecting their README, contents, and any claimed implementation/test evidence. A profile search result or repository description is a lead, not verification.

## Core repositories covered by this map

- [LaeGOS-Alpha](https://github.com/tambetvali/LaeGOS-Alpha) — canonical number and lane JSON, Python generators, JavaScript DataCore/DataServer, tests, and language ports.
- [LaeLane](https://github.com/tambetvali/LaeLane) — lane concepts, working data, and CanvasMode exports.
- [LaegnaNumberSystems](https://github.com/tambetvali/LaegnaNumberSystems) — conceptual chapters and explorations connected to the canonical format.
- [LaeMath](https://github.com/tambetvali/LaeMath) — mathematical primitives and explanatory material.
- [LaegnaPhysics](https://github.com/tambetvali/LaegnaPhysics) — physics-oriented conceptual and speculative material.
- [LaGOS-Physics-Laegna](https://github.com/tambetvali/LaGOS-Physics-Laegna) — LaGOS/physics narratives and Lagenesis reference material.
- [LaegnaDocumentation](https://github.com/tambetvali/LaegnaDocumentation) — ecosystem-level orientation and cross-repository navigation.

This is a focused map of the mathematical/data/lane/physics spine, not an exhaustive catalogue of all public repositories or all SpiReason branches.


## Cross-system catalogue

This file remains the focused technical map of Laegna's mathematics, canonical data, lanes and physics-oriented work. For the broader catalogue connecting all GitHub repositories, Notion/Notaku sources, SpiReason publications, Neocities pages and external applications, continue to [EcoSystem-Map/README.md](EcoSystem-Map/README.md).

The new directory includes machine-readable JSON listings, AI search-routing guidance, stable identifier and provenance rules, and an open verification queue. It complements rather than replaces this technical map.


## File-level source catalogue (2026-12-06, v1.1)

The [EcoSystem-Map directory](EcoSystem-Map/README.md) now includes 18 detailed repository profiles, 14 exact dataset source records, 7 generator records and 12 epistemic classifications. See [REPOSITORY-GUIDE.md](EcoSystem-Map/REPOSITORY-GUIDE.md) for reading routes and [AI-ROUTING.md](EcoSystem-Map/AI-ROUTING.md) for source precedence. The exact dataset/generator blob SHAs were checked against current branch trees; all 21 matched. LaeGOS-Alpha's local lane snapshot remains distinct from LaeLane's larger upstream data.
