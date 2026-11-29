# 07 - Implementation and RT Roadmap

## 1. Current Implementation Assets

| Area | Path | What exists | Maturity |
|---|---|---|---|
| DataCore spec | `LaeGOS-Skydrive/DataCore/README.md` | Driver format, discrete precision, ZXY/curvature intent | Spec/design |
| DataLib JS prototype | `LaeGOS-Skydrive/DataLib/` | number types, wave, B16D, screen, browser tests | Prototype, useful reference |
| Canonical refs | `DataRfx/laegna.json`, `Examples/decoder.py`, `Examples/numbers*.json` | digit defs and golden examples | Canonical/reference |
| DataCore RT scaffold | `LaeGOS-Skydrive/DataCore/rt_src`, `rt_tests`, `rt_ports` | JS ESM core, vector tests, browser runner, ports scaffolds, CI workflow | Scaffolded, untested in this session |

## 2. DataCore RT Scaffold (created)

### JS reference (`rt_src`)
- `number-types.mjs` - base types, wave type, driver encode/decode basics.
- `convert.mjs` - conversion/parse/format helpers.
- `arithmetic.mjs` - add/sub/mul/div for arithmetic entries.
- `zxy.mjs` - log/lin/exp projection helpers.
- `driver.mjs` - driver array parsing/mixed segment helper.
- `canonical.mjs` - loaders for canonical JSON (Node fs).
- `index.mjs` - exports.

### Tests
- `rt_tests/vectors.json` - generated from `Examples/numbers.json` and `numbers.bin.json`.
- `rt_tests/rt.test.mjs` - Node test runner (`node --test`).
- `rt_tests/browser.html` - browser ESM runner (needs HTTP server).

### Ports
Scaffolded: JS, Julia, Julia-math, C#, Go, Prolog, Basic (VB.NET). Planned: Python, Assembler, Python-ASM bindings, Julia-ASM bindings.

## 3. What to Test First

1. **Canonical vector parity**: base4 R=1..4 Laegna/Wave, base2 binary vectors.
2. **Wave round-trips**: base4 and base16 axes behavior.
3. **Width conversion**: value preserved; width follows bit-capacity rule.
4. **Arithmetic**: + - * /, sign, div-by-zero, W/zero behavior.
5. **Unknown policy**: U/V/x/W/∞ behavior explicit and tested.

## 4. Known Gaps / Risks

- No local runtime execution was possible in the environment where scaffold was created; all RT code is **untested**.
- Driver mixed-base normalization is conservative; spec allows richer mixed-tag behavior.
- Full DataCore reversible hidden-precision memory is not implemented.
- Symbolic arithmetic and Laegna matrix/hologram calculus are mostly spec-level.
- Unicode symbols (`∞`, `−`) need careful handling across ports.

## 5. Recommended Next Milestones

### M1 - Verified JS core
- Run Node tests and browser runner.
- Fix any vector mismatches.
- Add tests for negative values, W/U/V/x, parse/format edge cases.

### M2 - Canonical DataCore API
- Stabilize `rt_ports` API: parse/format/convert/arithmetic/project/driver.
- Add JSON-serializable number value objects (BigInt as string).
- Document unsupported operations explicitly.

### M3 - Priority ports
- Julia and Julia-math: align with vectors and publish test results.
- C#/Go/Prolog/Basic: same vector suite, CI green.

### M4 - Advanced Laegna
- Reversible precision memory model (CA/CE semantics).
- Mixed-base tagged streams and garbage collection.
- Diagonal/matrix number modes.
- Z/X/Y + PhySecs calculators with provenance tags.

## 6. Suggested Test Command Matrix

```bash
# JS
cd LaeGOS-Skydrive/DataCore && node --test rt_tests/*.test.mjs

# Julia
cd LaeGOS-Skydrive/DataCore/rt_ports/julia && julia --project=. -e "using Pkg; Pkg.test()"

# C#
cd LaeGOS-Skydrive/DataCore/rt_ports/csharp && dotnet run

# Go
cd LaeGOS-Skydrive/DataCore/rt_ports/go && go test ./...

# Prolog
cd LaeGOS-Skydrive/DataCore/rt_ports/prolog && swipl -q -f rt.pl -g run_tests,halt -t 'halt(1)'
```
