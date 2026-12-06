# AI retrieval and search routing

## Question → first source
| Question | Start here | Then inspect |
| --- | --- | --- |
| Laegna / SpiReason foundations | Notion `Laegna` root; SpiReason homepage | LaegnaDocumentation; relevant book |
| Letter, glyph, alphabet, number representation | Notion Base Alphabet; `LaegnaBaseAlphabet` repo | LaeGOS-Alpha DataCore docs and JSON |
| Exact generated number rows | LaeGOS-Alpha canonical JSON | Python generators, JS implementation, tests |
| Lane/radius/coordinate data | LaeGOS-Alpha LaneDatabase; LaeLane | Number-system bridge docs |
| Theorem or proof | LaeSpiEssentialTheorems; LaeMath | Explicit definitions, proof files, counterexamples; use `connections.md` as a reading map, not cross-proof |
| Infinity model or conceptual framework | SimplyAboutInfinities; LaeArve | LaeSpiEssentialTheorems connections maps; then inspect exact definitions, data and proof status |
| Physics model or physical claim | LaegnaPhysics; LaGOS-Physics-Laegna | Theorem/data repositories and independent science references |
| Laegna programming language | Notion programming pages | Language/parser/driver repositories and executable tests |
| Calculator, visualizer, app behavior | Relevant source repository | Neocities manual and deployed app |
| AI, training, RAG, knowledge portal | LaegnaAIBasics; LaegnaPracticalAI; LaegnaAITraining; LaegnaAIExperiments | Distinguish AI learning material, document-collection workflow guides, draft experiments, training education and actual service implementations; then inspect LaegnaAITrainer/Spider/FS/Website and HF dataset |
| Books, essays, PDF edition | Neocities `/books` | LaegnaPDFSources and dated source exports; use SpireasonWebsite31122025 only as a historical snapshot unless live parity is checked |
| SpiBody practice | SpiBody repo | SpiZenTao and public intro pages |
| I Ching / Dao / Vi Ching | LaeChing repo | Source tradition, Laegna adaptation and app |
| History or older wording | LaegnaPDFSources; SpireasonWebsite31122025; ObsidianLaegna31122025 | Git history, exact Notion page IDs and current live page; exports are snapshots, not automatic mirrors |
| Find a deployed app | applications.json; Neocities `/apples`; `/Additional/webpages` | Linked source repo/export, if any |
| Where to search generally | This README and JSON indexes | Ecosystem audit and project-specific README |

## Authority and source precedence
1. **GitHub:** exact repository files, source code, tests, canonical JSON and commit history. Use file path + branch/commit + blob SHA.
2. **Notion:** editable source for authored pages. Fetch the exact page ID; check page timestamp, parent path, truncation and unknown blocks.
3. **Notaku:** public reader-facing projection of selected Notion pages. Similar titles do not prove content parity.
4. **Neocities:** current public navigation and served downloads; not necessarily editable source.
5. **PDF:** exact published reading artifact, not automatically latest editable source. Trace to LaegnaPDFSources.
6. **External app:** evidence only of what the running build does. Description text is not proof of implementation.
7. **AI summary / third-party presentation:** discovery aid only; follow links to author sources.

If sources conflict, preserve both with timestamps and explain the difference. Do not silently merge them.

## Retrieval procedure
Identify the question type and choose a JSON index. Search by stable ID, repository name, page ID, filename, symbol or exact phrase. Fetch canonical source and its README/parent context. Inspect the smallest relevant files or page sections. Capture revision information (Git commit/blob SHA, Notion page timestamp, PDF build/source date). Check whether a generated copy, mirror or public release differs from editable source. State what is fact, implementation, proof, hypothesis, analogy or unverified.

### GitHub
Fetch repository metadata and README first; inspect tree and relevant source/test files. For generated datasets compare canonical JSON, generator and tests. A README saying "planned" is not evidence the feature is implemented.

### Notion / Notaku
Search workspace, then fetch by stable page ID. Verify parent/ancestor path and page timestamp. For Study Book sources compare the dated export snapshot in LaegnaPDFSources. Do not infer Notaku and Notion revision parity.

### Neocities
Start at homepage or use website-pages.json. `/books` = publications; `/repos` = curated GitHub list; `/apples` = app directory; `/Additional/webpages` = wider project/application links. Use `/sitemap.xml` or Firecrawl map for discovery, then scrape important pages. URL map is not content verification; injected chatbot/provider chrome may appear in scrapes.

## Core repository map
| Need | Repository |
| --- | --- |
| Broad foundation | [LaeArve](https://github.com/tambetvali/LaeArve), [LaegnaDocumentation](https://github.com/tambetvali/LaegnaDocumentation) |
| Canonical data + implementation | [LaeGOS-Alpha](https://github.com/tambetvali/LaeGOS-Alpha) |
| Number systems and notation | [LaegnaNumberSystems](https://github.com/tambetvali/LaegnaNumberSystems), [LaegnaBaseAlphabet](https://github.com/tambetvali/LaegnaBaseAlphabet), [LaeMath](https://github.com/tambetvali/LaeMath) |
| Lanes and geometry | [LaeLane](https://github.com/tambetvali/LaeLane) |
| Theorems | [LaeSpiEssentialTheorems](https://github.com/tambetvali/LaeSpiEssentialTheorems) |
| Physics | [LaegnaPhysics](https://github.com/tambetvali/LaegnaPhysics), [LaGOS-Physics-Laegna](https://github.com/tambetvali/LaGOS-Physics-Laegna) |
| AI/training | [LaegnaAITraining](https://github.com/tambetvali/LaegnaAITraining), [LaegnaAITrainer](https://github.com/tambetvali/LaegnaAITrainer), [LaegnaSpider](https://github.com/tambetvali/LaegnaSpider) |
| Knowledge portal | [LaegnaFS](https://github.com/tambetvali/LaegnaFS), [LaegnaWebsite](https://github.com/tambetvali/LaegnaWebsite) |
| Publications | [LaegnaPDFSources](https://github.com/tambetvali/LaegnaPDFSources) |
| Body practice | [SpiBody](https://github.com/tambetvali/SpiBody), [SpiZenTao](https://github.com/tambetvali/SpiZenTao) |
| Dao / I Ching | [LaeChing](https://github.com/tambetvali/LaeChing) |

## Hosted applications and continuity
Keep each listed URL unless evidence confirms a move or outage. Do not infer failure merely from host name; provider migration affects specific projects, not every project on that provider. If an app moves, search its name/slug in GitHub and connected provider accounts, check public directories and historical snapshots, look for exports, then preserve the old URL and add `replaced_by` once the replacement is confirmed. Hosted deployments are not substitutes for durable source repositories.

## Epistemic discipline
Distinguish project convention, data fact, implemented behavior (tested/reproducible), mathematical result (proof), hypothesis/model, analogy/interpretation and empirical physical claim (operational definitions, units, measurements, comparison with established models). A glyph may have different meanings in different systems; name the representation and edition.


## File-level source maps (catalogue v1.1)

Use [repository-profiles.json](repository-profiles.json) for the role, branch head, tree SHA, file count, reading order and caveats of 18 important repositories. Use [technical-sources.json](technical-sources.json) for the exact 14 dataset files and 7 generator files, including blob SHAs verified against the current branch trees. Use [epistemic-map.json](epistemic-map.json) before making a claim about whether something is a definition, tested software behavior, proof, hypothesis, empirical science or interpretation. The narrative [REPOSITORY-GUIDE.md](REPOSITORY-GUIDE.md) explains the important source distinctions.

### Most reliable technical route
1. `LaeGOS-Alpha/README.md`
2. `LaeGOS-Skydrive/DataCore/README.md`
3. `AIExtensionGuide.md` — frozen decoder / additive extensions.
4. `NumberSpace.md` and `NumberDatabase.md`.
5. `DecoderReference.md` and `ExtensionsReference.md`.
6. Exact JSON and generator paths in technical-sources.json.
7. `DataServer/README.md` and test files for verification policy.

### Lane route
Compare `LaeGOS-Alpha/.../Examples/lanes.json` with `LaeLane/CanvasMode/lanedatabase/lanes.json`. These are different source snapshots and should remain distinct. The SC5N generator under `LaeLane/LaneDatums/LaneCounterSC5N/` emits another output family; do not assume every lane folder is the same schema.

### Maturity route
The current tree inspection found only README + LICENCE in LaegnaFS, LaegnaWebsite, LaegnaSpider and LaegnaAITrainer. These are planned architecture seeds, not implemented services. LaeGOS is documentation/planning; LaeGOS-Widgets is an early source-code repository on `master`, linked by its README to `https://laegna.pythonanywhere.com/`. The deployment was not runtime-tested.

### Physics and philosophical route
Read source definitions and derivations, then the relevant theorem/physics repository. Use epistemic-map.json to keep project interpretations and hypotheses from being reported as validated empirical claims.