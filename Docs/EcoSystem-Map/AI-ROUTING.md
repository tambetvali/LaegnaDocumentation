# AI retrieval and search routing

## Question → first source
| Question | Start here | Then inspect |
| --- | --- | --- |
| Laegna / SpiReason foundations | Notion `Laegna` root; SpiReason homepage | LaegnaDocumentation; relevant book |
| Letter, glyph, alphabet, number representation | Notion Base Alphabet; `LaegnaBaseAlphabet` repo | LaeGOS-Alpha DataCore docs and JSON |
| Exact generated number rows | LaeGOS-Alpha canonical JSON | Python generators, JS implementation, tests |
| Lane/radius/coordinate data | LaeGOS-Alpha LaneDatabase; LaeLane | Number-system bridge docs |
| Theorem or proof | LaeSpiEssentialTheorems; LaeMath | Explicit definitions, proof files, counterexamples |
| Physics model or physical claim | LaegnaPhysics; LaGOS-Physics-Laegna | Theorem/data repositories and independent science references |
| Laegna programming language | Notion programming pages | Language/parser/driver repositories and executable tests |
| Calculator, visualizer, app behavior | Relevant source repository | Neocities manual and deployed app |
| AI, training, RAG, knowledge portal | LaegnaAIBasics; LaegnaPracticalAI; LaegnaAITraining | LaegnaAITrainer; LaegnaSpider; LaegnaFS; LaegnaWebsite; HF dataset |
| Books, essays, PDF edition | Neocities `/books` | LaegnaPDFSources and dated source exports |
| SpiBody practice | SpiBody repo | SpiZenTao and public intro pages |
| I Ching / Dao / Vi Ching | LaeChing repo | Source tradition, Laegna adaptation and app |
| History or older wording | LaegnaPDFSources; dated website snapshots; Obsidian export | Git history and current live page |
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
