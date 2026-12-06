# Laegna–SpiReason Ecosystem Audit

**Audit date:** 6 December 2026  
**Evidence window:** live/public pages inspected 6 December 2026; Notaku sitemap snapshot dated 4 December 2026; project build plan dated 5 December 2026.  
**Purpose:** map the relationship between GitHub, Notion/Notaku and SpiReason/Neocities, identify source-of-truth and publication risks, and establish a practical basis for future maintenance.

## 1. Executive assessment

Laegna–SpiReason is best understood as a connected research and publishing ecosystem, not as one website or one software repository.

- **Laegna** is the mathematical, symbolic and computational framework: number systems, logecs, notation, geometry, data representations, programming concepts and software experiments.
- **SpiReason** is the wider reasoning and publication practice: essays, philosophical and scientific inquiry, spiritual traditions, skepticism, social questions and interpretive connections.
- **SpiBody** is a related applied branch concerned with whole-body coordination, movement, attention and practice.
- **LaeGOS** and its related repositories are an implementation-oriented branch that attempts to turn parts of Laegna into data tools, calculators, visualizations and a calculator operating environment.

The three main publication systems have complementary roles:

| System | Best current role | What it should not be mistaken for |
| --- | --- | --- |
| GitHub | Versioned source code, technical documents, data, tests, publication sources and development history | A single finished textbook or a complete visitor-facing index |
| Notion / Notaku | Structured authored knowledge, long-form study pages, source hierarchy and reader-facing study navigation | A verified software implementation or a stable release artifact by itself |
| Neocities | Public gateway, presentation, books, essays, applets, downloads and links to the wider ecosystem | The canonical source for every linked repository or third-party application |

The ecosystem has substantial intellectual and technical material. Its main weakness is not a lack of content. It is the absence of one consistently maintained, version-aware catalogue that tells readers which source is authoritative, what is current, what is experimental and how the different copies relate.

**Overall judgement:** preserve the existing material and its different voices. Improve the connective tissue: provenance, version labels, status, navigation, release records and evidence classification.

## 2. Method, scope and confidence

This audit used the connected GitHub, Notion and Firecrawl interfaces directly, with the private Dropbox/Supabase workbench consulted for project boundaries and prior records.

### Sources inspected

- GitHub repository inventory for the authenticated account: **94 repositories returned**.
- GitHub files inspected in depth included LaegnaDocumentation, LaeArve, LaeGOS-Alpha, LaeGOS, LaeGOS-Widgets, LaegnaBaseAlphabet, LaeSpiEssentialTheorems, LaegnaNumberSystems, LaegnaPhysics, LaeMath, LaegnaAIBasics, LaegnaFS, LaegnaWebsite, LaegnaSpider, LaegnaAITrainer, SpiBody, LaegnaPDFSources and the SpiReason website source snapshots.
- Existing [LaegnaDocumentation ecosystem map](https://github.com/tambetvali/LaegnaDocumentation/blob/main/Docs/Ecosystem-Map.md) and its Docs index.
- Notion pages fetched directly: [Laegna](https://assorted-canopy-961.notion.site/Laegna-1a575bfc115480a38129e9a9787ab565), [Laegna Base Alphabet](https://assorted-canopy-961.notion.site/Laegna-Base-Alphabet-1ad75bfc115480f99312f8a4834456f9), and [Bridging Discrete and Continuous Systems](https://assorted-canopy-961.notion.site/Bridging-Discrete-and-Continuous-Systems-Exploring-Numbers-Geometry-and-Infinity-1af75bfc1154808b8192fdc3d082e2f0).
- Public Notaku pages and URL map, including the home page, Base Alphabet, the Bridging child page and Welcome to Spireason.
- Live SpiReason/Neocities home, Books, repository directory, collaboration page, and selected Laegna Numbers manual.
- GitHub archive files in LaegnaPDFSources, including the Notaku/Notion tree snapshot, SpiReason master plan, study-book source files, PDF/EPUB/Markdown outputs and a live-site HTML snapshot.
- Private workbench records were used to confirm that GitHub, Notion/Notaku and Neocities are official user publication sources, not assistant-private storage.

### Important limitations

The 94 repositories are an authenticated inventory, not proof that every repository was individually audited. The repositories named above received representative README or file inspection; this report does not claim a line-by-line review of all 94.

The Notaku tree snapshot in GitHub says it represents **226 indexed pages as of 4 December 2026**. The Firecrawl map independently exposed the main hierarchy and many pages, but a URL map is not a full content crawl of every page.

The Notion connector returned page content with different source timestamps: the Laegna root page was fetched as of 23 June 2026, while the Base Alphabet and Bridging pages carried March 2025 timestamps. A fetch timestamp is not proof that the content is still the newest version.

Some Firecrawl scrapes of Neocities returned the page text but also unrelated Jotform/Noupe metadata and chatbot chrome. The visible page content and actual source URLs were used; those inconsistent metadata fields should not be treated as authoritative.

No repository test suites were executed, no PDFs were visually proofread page by page, and no scientific claims were independently validated as part of this ecosystem audit.

## 3. GitHub: the source and development layer

### 3.1 Scale and organization

The connected GitHub account returned 94 repositories. They fall into several broad families:

| Family | Representative repositories | Main role |
| --- | --- | --- |
| Foundational and integrative work | [LaeArve](https://github.com/tambetvali/LaeArve), [LaegnaDocumentation](https://github.com/tambetvali/LaegnaDocumentation) | Broad theory, cross-project orientation, documentation and history |
| Core mathematics and notation | [LaeMath](https://github.com/tambetvali/LaeMath), [LaegnaNumberSystems](https://github.com/tambetvali/LaegnaNumberSystems), [LaegnaBaseAlphabet](https://github.com/tambetvali/LaegnaBaseAlphabet), [LaeComplex](https://github.com/tambetvali/LaeComplex), [LaTecimalSystem](https://github.com/tambetvali/LaTecimalSystem) | Mathematical vocabulary, number representations, symbolic systems and explorations |
| Data and calculator implementation | [LaeGOS-Alpha](https://github.com/tambetvali/LaeGOS-Alpha), [LaeGOS](https://github.com/tambetvali/LaeGOS), [LaeGOS-Widgets](https://github.com/tambetvali/LaeGOS-Widgets), [LaeLane](https://github.com/tambetvali/LaeLane), [FrequencyCalculator](https://github.com/tambetvali/FrequencyCalculator) | Canonical data, generators, lanes, calculator UI and visualizations |
| Physics and theorem development | [LaegnaPhysics](https://github.com/tambetvali/LaegnaPhysics), [LaeSpiEssentialTheorems](https://github.com/tambetvali/LaeSpiEssentialTheorems), [LaGOS-Physics-Laegna](https://github.com/tambetvali/LaGOS-Physics-Laegna), [ConjecturesWithTheorems](https://github.com/tambetvali/ConjecturesWithTheorems) | Formal and speculative mathematical/physical models, theorem collections and conjectures |
| AI and knowledge tooling | [LaegnaAIBasics](https://github.com/tambetvali/LaegnaAIBasics), [LaegnaPracticalAI](https://github.com/tambetvali/LaegnaPracticalAI), [LaegnaAITraining](https://github.com/tambetvali/LaegnaAITraining), [LaegnaAIExperiments](https://github.com/tambetvali/LaegnaAIExperiments), [LaegnaAITrainer](https://github.com/tambetvali/LaegnaAITrainer), [LaegnaSpider](https://github.com/tambetvali/LaegnaSpider) | AI education, dataset creation, retrieval, training and experiments |
| Knowledge infrastructure | [LaegnaFS](https://github.com/tambetvali/LaegnaFS), [LaegnaWebsite](https://github.com/tambetvali/LaegnaWebsite), [MDCode](https://github.com/tambetvali/MDCode) | Filesystem mapping, Markdown processing and dynamic documentation concepts |
| SpiReason and applied branches | [LaegnaPDFSources](https://github.com/tambetvali/LaegnaPDFSources), [SpiBody](https://github.com/tambetvali/SpiBody), [SpiZenTao](https://github.com/tambetvali/SpiZenTao), [LaeChing](https://github.com/tambetvali/LaeChing), [Vikingers](https://github.com/tambetvali/Vikingers) | Original texts, publication sources, body practice, Tao/I Ching and creative-cultural work |
| Website and app experiments | [SpireasonWebsite17052026](https://github.com/tambetvali/SpireasonWebsite17052026), [SpireasonWebsite31122025](https://github.com/tambetvali/SpireasonWebsite31122025), [mind-sculptor-engine](https://github.com/tambetvali/mind-sculptor-engine), [exponometer.app](https://github.com/tambetvali/exponometer.app) | Website snapshots, prototypes and experimental interfaces |

This is a working classification by repository purpose and available documentation, not a declaration that every repository is active or complete.

### 3.2 The strongest implementation anchor: LaeGOS-Alpha

The LaeGOS-Alpha README makes a concrete implementation claim: canonical JSON databases, Python generators and a JavaScript implementation that reproduces the generated data. It documents an npm test entry point and points to number-space, database, decoder, extension, lane, port and contribution references.

That makes LaeGOS-Alpha a stronger technical anchor than repositories that currently describe an intended architecture. Its existing relationship to LaeLane and the number-system chapters is already documented in [Docs/Ecosystem-Map.md](https://github.com/tambetvali/LaegnaDocumentation/blob/main/Docs/Ecosystem-Map.md).

The important stewardship rule is to keep canonical data, generators, tests and interpretive documents distinct. A data record can be verified as a record without thereby proving every interpretation attached to it.

### 3.3 Research repositories and evidence maturity

Some repositories present large mathematical or physical interpretations. For example, the LaegnaPhysics README discusses reinterpretations of relativity, quantum scales and infinities. LaeSpiEssentialTheorems also presents physical implications as part of its introductory narrative.

These are valuable research directions, but the README alone does not establish mathematical proof or physical validation. A reader needs to know whether a statement is:

1. A definition or project convention.
2. A reproducible data or software result.
3. A mathematical proposition with a proof.
4. A model or conjecture.
5. An analogy or philosophical interpretation.
6. An empirical physical claim supported by measurements and comparison with established theory.

The existing Ecosystem-Map already applies this distinction to the LaeGOS-Alpha data/lane/physics branch. It should remain the focused technical companion to this broader audit.

### 3.4 Planned infrastructure versus implemented software

The repository family LaegnaFS → LaegnaWebsite → LaegnaSpider → LaegnaAITrainer describes a coherent architecture:

- LaegnaFS maps folders, documents and virtual structures.
- LaegnaWebsite renders those structures as a navigable website.
- LaegnaSpider gathers external sources and creates structured collections.
- LaegnaAITrainer turns those collections into training or Q&A material.

However, their READMEs describe much of this as intended or future functionality. The architecture is meaningful, but the audit does not treat the whole pipeline as a completed product.

Likewise, LaeGOS and LaeGOS-Widgets explicitly describe themselves as starting development. They should not inherit the maturity status of LaeGOS-Alpha merely because they share the LaeGOS name.

### 3.5 Publication sources and historical snapshots

[LaegnaPDFSources](https://github.com/tambetvali/LaegnaPDFSources) is particularly important. It describes itself as an archive of early conceptual texts and contains ODT/PDF sources, the SpiReason book build materials, Notion exports, a Notaku tree snapshot and a snapshot of the live Neocities site.

The repository is therefore both a historical archive and a publication-build workspace. It should not be confused with a single canonical source for every later mathematical or software development.

The website repositories are also generation-specific. The live Neocities repository directory links to older website and Obsidian snapshots, while the PDF source archive contains a live-site HTML snapshot dated 4 December 2026. A dated snapshot is useful for reproducibility, but it does not automatically identify the canonical editable source for the live site.

## 4. Notion / Notaku: the structured knowledge layer

### 4.1 The study-book spine

The Notaku snapshot stored in LaegnaPDFSources identifies the following three-source chain:

1. [Laegna](https://laegna.notaku.site/) — Book I, 33 lamp blocks.
2. [Laegna Base Alphabet](https://laegna.notaku.site/laegna-base-alphabet) — Book II, 14 lamp blocks.
3. [Bridging Discrete and Continuous Systems](https://laegna.notaku.site/laegna-base-alphabet/bridging-discrete-and-continuous-systems:-exploring-numbers-geometry-and-infinity) — Book III, 0 lamp blocks.

This is a nested progression: the Laegna root contains the Base Alphabet branch, which in turn contains the Bridging text. The three texts are not three unrelated pages.

The same snapshot reports **226 indexed pages** across the wider Notaku site. The three-source Study Book is therefore a selected foundational path inside a much larger knowledge collection.

Other major branches visible in the tree include:

- Welcome to Spireason and its article collection.
- Collaborations and AI-bot guidance.
- Laegna introspection and theorem-oriented material.
- Programming in Laegna and the Laegna Programming Environment concept.
- Energies and Chakras from I to E.
- Laegna Thé Iota É.
- Art and Myth of Laegna.
- Laegna Comparisons.
- Meditation, human ponegate, philosophy and spirit, stories and sources.

The 226-page count is from the stored 4 December snapshot, not a fresh count of every live page during this audit.

### 4.2 What the three source texts contribute

The Laegna root page is much larger than a short landing page. The Notion fetch returned approximately 411,000 characters and many nested headings. It combines introductory explanation, symbolic and mathematical material, theorem-like blocks, philosophical discussion and links to additional branches.

The Base Alphabet page contains multiple alphabet arrangements and discussions of letter combinations, accents, number representations, geometric interpretation and symbolic correspondences. The page fetched from Notion carried a March 2025 timestamp.

The Bridging text is a shorter introductory essay about discrete and continuous numbers, geometry, infinity and the proposed Laegna relationship between them. The Notion fetch carried a March 2025 timestamp, and the Notaku page exposes it as the sole child of the Base Alphabet page in the three-book chain.

These texts have different editorial density and different maturity. In particular, the zero lamp count of the Bridging text is a useful editorial fact: it should not be silently presented as equivalent in structure to the two larger lamp-bearing sources.

### 4.3 Notion and Notaku are not automatically version-identical

The LaegnaBaseAlphabet repository README says its document is identical in Notaku and Notion, with separate human-compatible and AI-compatible URLs. That is a useful declared relationship, but the audit found no common visible revision identifier linking all three copies.

The fetched Notion page timestamps differ substantially: the Laegna root is dated June 2026, while the Base Alphabet and Bridging pages returned March 2025 timestamps. The Notaku snapshot is dated December 2026.

This does not prove that the content is inconsistent. It means that a future reader cannot determine the exact source revision of every public copy from the title alone.

Recommended metadata for each major source page:

- Stable source ID.
- Canonical page URL and public Notaku URL.
- Last content revision or export date.
- Corresponding GitHub snapshot path and commit.
- Whether the page is original author text, AI-assisted text, editorial commentary or a derivative.
- Current status: draft, active source, frozen source, replaced or archived.

### 4.4 Notation needs explicit version and context labels

The material includes several related but not identical symbolic arrangements. The Base Alphabet page contains essential, zero-oriented and infinity-oriented alphabet arrangements; the GitHub Base Alphabet README also describes the eightfold cycle with lowercase and uppercase bands. Later Laegna work explores additional symbolic groupings and coordinate interpretations.

These should be treated as a family of related representations, not silently flattened into one universal alphabet. A notation table should state:

- Which system or edition is being used.
- Which symbols are digits, operators, axes or interpretive labels.
- Whether the mapping is mathematical, linguistic, visual or philosophical.
- Whether a notation is current, historical, experimental or normalized.

## 5. Neocities: the public presentation layer

### 5.1 The current homepage

The [SpiReason homepage](https://spireason.neocities.org/) presents Laegna and SpiReason as a broad intellectual and creative environment. It links to:

- The Notaku study book.
- GitHub repositories and contribution routes.
- Books and downloadable PDFs.
- Chat and search services.
- Apps, calculators and visualizations.
- The Laegna Base Alphabet.
- Atlas and thematic pages.
- External AI and web-app prototypes.
- Video and media collections.

This is a broad portal rather than a conventional single-purpose book website. Its strength is that it shows the ecosystem's range. Its weakness is that a new visitor can encounter many external tools before understanding which ones are central, stable or experimental.

The home page should therefore distinguish a few clear reader journeys: **Start learning**, **Read the books**, **Explore mathematics and code**, **Explore SpiReason**, **Try experimental apps**, and **Contribute**.

### 5.2 The Books page and edition status

The [Books page](https://spireason.neocities.org/books) describes three complementary publication routes:

| Publication | Public description | Editorial status indicated by the sources |
| --- | --- | --- |
| SpiReason First Edition | Broad collection of essays, stories, logic, infinity, Laegna and programming; about 470 pages | Structurally assembled, but not fully proofread or typeset |
| SpiReason Studies | A 194-page prototype combining Laegna, Laegna Base Alphabet and Bridging Discrete and Continuous Systems | A substantial prototype; source and build revisions need reconciliation |
| SpiReason Edition of the Kybalion | Hermetic text with material correspondence and Laegna commentary | Early prototype / beta, not the final designed edition |

The book descriptions correctly distinguish the three books as complementary rather than interchangeable. The First Edition offers breadth, Studies provides a more systematic study route, and the Kybalion edition tests a dialogue with a historical text.

The public descriptions also appropriately warn that the books are works in progress. This honesty should be preserved.

### 5.3 A specific build-status discrepancy

The 5 December 2026 master plan in LaegnaPDFSources records:

- Book 1: 470-page PDF, 33 texts, with only 15,007 of 202,633 words hand-edited (7.4%); classified as Alpha.
- Book 2: 21-page preview, 160 headings and 33 lamp blocks; classified as approximately 5% prototype, with the three source texts not yet converted.
- Book 3: 93-page Kybalion beta, approximately 35%, with OCR verification and further content integration still outstanding.

The public Books page, meanwhile, describes SpiReason Studies as a 194-page prototype. The GitHub source archive contains Markdown, HTML and PDF files for the three Book I–III source texts.

These statements may describe different build generations or different artifacts. The audit cannot identify the exact build relationship from the available metadata. The next publication pass should record the precise PDF filename, page count, source commit, generation date and status for the public download.

There is also a naming trap: **Book III of the three-source SpiReason Studies sequence is Bridging Discrete and Continuous Systems, whereas the third publication in the public three-book series is the Kybalion edition.** Future documentation should always use the full book title or distinguish “Studies Book III” from “Publication 3”.

### 5.4 The repository directory is under-maintained

The public [repository directory](https://spireason.neocities.org/repos) lists 11 repositories, including older snapshots and some current projects. The connected GitHub inventory returned 94 repositories.

This is the clearest visible navigation gap. The public directory does not need to list all 94 repositories, but it should identify the current core repositories and link to a maintained catalogue. It should also distinguish:

- Core source repositories.
- Active implementations.
- Research and theory repositories.
- Experimental applications.
- Historical snapshots and archives.

A short curated directory is better than an exhaustive, unclassified list. However, the current list should not imply that the 11 entries are the complete ecosystem.

### 5.5 External applications and hosting dependencies

The homepage links to many applications hosted on different third-party platforms. This makes the site an effective launchpad for experimentation, but it creates several maintenance risks:

- An external app may be deleted or become inaccessible.
- A prototype may change without a corresponding GitHub revision.
- The visible page may not explain whether the app is a demo, a research instrument or a maintained product.
- Different hosts may impose different limits, access requirements or pricing.
- A visitor may mistake an illustrative interface for a verified calculator or scientific result.

Each app link should eventually have a short registry entry: purpose, source repository, owner, current status, host, last checked date and whether it is safe to treat as a reliable tool.

### 5.6 Collaboration and licensing

The [collaboration page](https://spireason.neocities.org/collaborate) states CC BY-NC-SA 4.0 and invites non-commercial adaptation with attribution and the same licence. LaeArve also declares CC BY-NC-SA 4.0 in its README.

The public collaboration statement is useful, but a site-wide claim should not replace checking the licence of each repository, image, quotation, font, dataset or third-party asset. A clear licence register should identify exceptions and material that cannot be redistributed under the same terms.

## 6. Cross-platform consistency and risk register

| Finding | Evidence | Risk | Recommended treatment |
| --- | --- | --- | --- |
| Repository directory lists 11 entries while 94 are visible through GitHub | Live Neocities /repos and GitHub inventory | Readers miss current source repositories | Curate and refresh the directory; link to a complete GitHub catalogue |
| Study-book and PDF build statuses differ | Books page, 5 Dec master plan and source archive | Readers cannot identify the current artifact | Add build IDs, page counts, dates and source commits to each release |
| “Book III” has two meanings | Studies source tree and three-book series | Confusing references in future work | Use full title or qualified numbering |
| Notion/Notaku copies lack common visible revision IDs | Notion fetch timestamps and Notaku snapshot | Silent content drift | Record revision/export metadata and GitHub snapshot paths |
| Several repositories describe future architecture | LaegnaFS, Website, Spider, AITrainer and LaeGOS README files | Planned capability can be mistaken for implemented capability | Use explicit maturity labels |
| Mathematical and physical interpretations vary in evidence level | LaegnaPhysics and theorem repository introductions | Symbolic models may be read as validated physics | Apply the evidence categories in the existing Ecosystem-Map |
| Many public apps use external hosts | Neocities homepage links | Broken links, inaccessible demos and unclear maintenance | Maintain an app registry with last-checked dates |
| Licensing is stated at different levels | Collaboration page and repository files | Reuse or redistribution ambiguity | Verify per-repository and per-asset licences |

## 7. What is already working well

- The ecosystem has a recognizable conceptual distinction between Laegna and SpiReason.
- The Notaku study-book spine provides a meaningful progression from introduction to alphabet to discrete/continuous exploration.
- GitHub preserves source documents, code, data and historical publication materials.
- LaeGOS-Alpha provides a comparatively concrete, test-oriented implementation anchor.
- The SpiReason Books page explains that the books have different purposes and openly labels them as prototypes or works in progress.
- The existing LaegnaDocumentation ecosystem map already demonstrates good practice in separating canonical data, code, models and physical interpretation.
- The public collaboration page makes the intended reuse model visible.

## 8. Priority recommendations

1. **Create one maintained ecosystem catalogue.** It should identify core projects, source repositories, publications, apps and current status. It should link to the existing technical Ecosystem-Map rather than duplicate it.
2. **Resolve the publication build records.** Reconcile the 194-page Studies page with the 21-page preview in the master plan and identify the actual PDF currently linked from Neocities.
3. **Introduce stable source identifiers and revision metadata.** Every major source should identify its canonical page, source commit/export, status and derivative artifacts.
4. **Refresh the Neocities repository directory.** Curate the important repositories and label experimental or historical material.
5. **Publish an evidence and maturity vocabulary.** Readers should be able to distinguish a definition, proof, implementation, hypothesis, analogy and empirical claim.
6. **Create an external-app registry.** Do not rely on homepage links alone to communicate status or maintenance.
7. **Preserve provenance in book editions.** State author text, AI-assisted material, editorial changes, source dates and the exact build version.
8. **Keep the publication workflow portable.** Prefer Markdown/HTML/PDF sources and static outputs that can be moved between free hosting providers.

## 9. Source index

### Primary public sources

- [GitHub profile](https://github.com/tambetvali/)
- [LaegnaDocumentation](https://github.com/tambetvali/LaegnaDocumentation)
- [Existing technical ecosystem map](https://github.com/tambetvali/LaegnaDocumentation/blob/main/Docs/Ecosystem-Map.md)
- [Laegna Notaku study book](https://laegna.notaku.site/)
- [Notion Laegna root](https://assorted-canopy-961.notion.site/Laegna-1a575bfc115480a38129e9a9787ab565)
- [SpiReason homepage](https://spireason.neocities.org/)
- [SpiReason Books](https://spireason.neocities.org/books)
- [SpiReason repositories](https://spireason.neocities.org/repos)
- [Collaboration statement](https://spireason.neocities.org/collaborate)

### Selected source repositories

- [LaeGOS-Alpha](https://github.com/tambetvali/LaeGOS-Alpha)
- [LaeLane](https://github.com/tambetvali/LaeLane)
- [LaeArve](https://github.com/tambetvali/LaeArve)
- [LaegnaBaseAlphabet](https://github.com/tambetvali/LaegnaBaseAlphabet)
- [LaeSpiEssentialTheorems](https://github.com/tambetvali/LaeSpiEssentialTheorems)
- [LaegnaPDFSources](https://github.com/tambetvali/LaegnaPDFSources)
- [SpiBody](https://github.com/tambetvali/SpiBody)
- [LaegnaPhysics](https://github.com/tambetvali/LaegnaPhysics)

### Snapshot and build records

- [Notaku/Notion tree snapshot](https://github.com/tambetvali/LaegnaPDFSources/blob/main/SpiReasonSonnetEditionDraft/Laegna_Notaku_Site_Obsidian_Tree.md)
- [SpiReason project master plan](https://github.com/tambetvali/LaegnaPDFSources/blob/main/SpiReasonSonnetEditionDraft/PROJECT.md)
- [SpiReason build archive README](https://github.com/tambetvali/LaegnaPDFSources/blob/main/SpiReasonSonnetEditionDraft/README.md)
- [Study-book source archive](https://github.com/tambetvali/LaegnaPDFSources/tree/main/SpiReasonSonnetEditionDraft/SpiReasonStudiesSources)

---

**Audit conclusion:** Laegna–SpiReason already has the material for a coherent public knowledge ecosystem. The next improvement should not be another large collection of disconnected pages. It should be a dependable map of the sources that already exist, with clear authority, status, revision and evidence labels.
