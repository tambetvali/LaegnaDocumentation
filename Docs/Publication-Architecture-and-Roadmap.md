# Laegna–SpiReason Publication Architecture and Roadmap

**Prepared:** 6 December 2026  
**Companion document:** [Laegna–SpiReason Ecosystem Audit](./Ecosystem-Audit-2026-12-06.md)

## 1. Architectural objective

Build a coherent, public, searchable and maintainable knowledge ecosystem from the existing Laegna and SpiReason material without forcing every source into one platform.

The architecture should support:

- A clear entry point for new readers.
- Deep links to original texts, mathematical definitions, repositories, datasets and apps.
- Reproducible book and document editions.
- Clear separation between source material, editorial derivatives, implementations and interpretations.
- Mobile and desktop access from different computers.
- Minimal operational cost and no requirement that visitors run their own server.
- Optional AI assistance without making paid AI inference a requirement for reading or using the public knowledge base.

The goal is not to rebuild Notion, GitHub or Neocities. It is to make their roles explicit and connect them reliably.

## 2. Recommended source-of-truth model

There should not be one universal source of truth for every kind of content. Authority should follow the type of material.

| Material | Primary authority | Public presentation / derivative |
| --- | --- | --- |
| Source code and executable behavior | GitHub repository and a specific commit | GitHub source links, demos and applets |
| Canonical software data and tests | GitHub repository, canonical JSON and generator/test contract | Documentation, downloadable datasets and visualizers |
| Original authored study pages | The designated Notion source page, with a dated export snapshot in GitHub | Notaku |
| Original early SpiReason texts | The designated source archive in LaegnaPDFSources, with source-file history | Neocities PDFs and book editions |
| Compiled books | Versioned build sources and release manifest in GitHub | Neocities download pages |
| Public introduction and navigation | Neocities presentation layer | Links to the authoritative sources |
| Experimental web applications | Their own source repository, where available | Neocities app directory |
| Historical copies and snapshots | Their dated archive path and commit | Clearly labelled archive links |

This avoids two common mistakes:

1. Treating every copy of a document as an equally authoritative original.
2. Treating the public website as the source of truth for code, data or a mathematical definition that actually lives elsewhere.

A public page may be the best place to read a text while the source authority remains a Notion page or a GitHub file. Both facts should be visible.

## 3. A small metadata contract for every important resource

Every core document, repository, book and app should have a compact metadata record. This can start as a Markdown table or JSON file in LaegnaDocumentation and later become a machine-readable catalogue.

Suggested fields:

| Field | Meaning |
| --- | --- |
| **id** | Stable project-wide identifier; do not derive identity only from the title |
| **title** | Reader-facing name |
| **kind** | Book, article, source page, repository, dataset, app, theorem, experiment or archive |
| **project** | Laegna, SpiReason, SpiBody, LaeGOS or another named branch |
| **canonical_url** | The authoritative source location for this resource |
| **public_url** | Best public reading or interaction URL |
| **source_revision** | Git commit, Notion revision/export date or source archive version |
| **status** | Draft, active, prototype, release, deprecated or archived |
| **epistemic_type** | Definition, convention, proof, implementation, empirical result, hypothesis, analogy or interpretation |
| **license** | Actual licence or rights statement for this resource |
| **language** | Main language and known translations |
| **last_verified** | Date when the links and status were last checked |
| **related** | IDs of related pages, repositories, datasets, books or apps |

The catalogue should not attempt to describe every paragraph. Its purpose is to answer: what is this, where is the source, how mature is it, and what should I read next?

## 4. Status vocabulary

Use a small and consistent status vocabulary across GitHub READMEs, Notion pages, Neocities and the catalogue.

| Status | Meaning |
| --- | --- |
| **Idea** | A direction or concept; not yet a defined deliverable |
| **Draft** | Content exists but is incomplete or not reviewed |
| **Review** | Substantially assembled and awaiting specified checks |
| **Prototype** | A working or compiled demonstration; not a final release |
| **Active** | Maintained and currently relevant |
| **Release** | A named, versioned publication or software release |
| **Deprecated** | Superseded, but retained for historical or compatibility reasons |
| **Archived** | Preserved but not maintained |

Do not use “complete” without saying complete in what sense. A PDF may be structurally assembled while its editorial review is incomplete. A calculator may render correctly while its mathematical coverage is partial.

For books, use separate fields for structural completion, editorial review, mathematical/typesetting review and release status.

## 5. Evidence vocabulary

The ecosystem needs an explicit distinction between mathematical, computational, scientific and philosophical statements.

Recommended labels:

- **Definition:** establishes the meaning of a term or object within a named system.
- **Project convention:** a chosen representation, notation or mapping used by the project.
- **Proof:** a mathematical argument that follows from stated definitions and assumptions.
- **Implementation:** behavior present in code, ideally backed by tests or reproducible outputs.
- **Empirical result:** an observation supported by a method, data and uncertainty statement.
- **Hypothesis / model:** a proposed explanation or formal structure that remains open to testing.
- **Analogy / interpretation:** a conceptual connection that may be useful without establishing identity or causation.

These labels should be applied locally to claims, not used to rank the worth of an entire project. A document can contain several evidence types.

The existing [Ecosystem-Map.md](./Ecosystem-Map.md) already provides a good example of separating canonical data, implemented behavior, mathematical results, models and physical claims. Extend that practice to the wider ecosystem.

## 6. Publication flow

### 6.1 Study-book and Notion source flow

Recommended flow:

1. Author and maintain the original study page in Notion.
2. Publish the human-facing Notaku version.
3. Export a dated Markdown/HTML snapshot to the appropriate GitHub source archive.
4. Record the Notion page URL, export date, source ID and Git commit in the catalogue.
5. Generate a PDF/EPUB only from a named source snapshot.
6. Publish the resulting artifact to Neocities with a release note and source link.
7. When the source changes, create a new build record rather than silently replacing the old publication.

Notion/Notaku remains useful for authored, hierarchical study material. GitHub preserves reproducible snapshots and publication tooling.

### 6.2 SpiReason book flow

Recommended flow:

1. Identify the source text and its exact original location.
2. Preserve the source text separately from editorial transformations.
3. Record AI-assisted editing, author changes and manual review in the change log.
4. Build PDF/EPUB/Markdown from versioned inputs.
5. Run checks for duplicate text, missing sections, broken links, tables, lists, bookmarks and page count.
6. Review mathematical notation and socially sensitive wording separately from ordinary proofreading.
7. Publish the named edition and preserve its build sources.

The three public books should have separate release records. The three source texts inside SpiReason Studies should also retain their own source identities.

### 6.3 Software and dataset flow

1. Keep source code, generators, canonical data and tests in the relevant GitHub repository.
2. Link documentation to exact source files and test locations.
3. Use tagged releases or commit hashes for important data formats.
4. Treat generated copies as derivatives unless explicitly declared canonical.
5. Publish demos as demonstrations of a named implementation version.
6. If a visualization uses project-specific symbolic data, label the interpretation and units rather than implying a physical measurement.

## 7. Public navigation design

The Neocities homepage is already a broad portal. It should be organized around a small number of stable reader journeys rather than an ever-growing list of icons.

Recommended top-level navigation:

1. **Start** — what Laegna and SpiReason are, and how they differ.
2. **Study** — the Notaku study book, with the three foundational texts and a suggested reading order.
3. **Books** — the three SpiReason publications, with clear edition status and download versions.
4. **Explore** — mathematics, number systems, logecs, physics proposals, SpiBody and thematic writing.
5. **Apps and experiments** — calculators, visualizers, bots and external prototypes, grouped by maturity.
6. **Repositories** — curated GitHub catalogue, with a link to the complete account.
7. **Collaborate** — licensing, contribution guidance, contact and source conventions.

The homepage can remain visually expressive. The navigation labels should nevertheless be understandable without relying on emoji or icon interpretation.

### Repository directory

The current Neocities repository directory lists 11 repositories, while the connected GitHub inventory returned 94. Do not simply replace the short list with all 94 names.

Instead, show a curated list of perhaps 10–20 core repositories, grouped by purpose, and link to a complete catalogue. Each entry should include:

- Short purpose.
- Current status.
- Whether it is a source repository, implementation, experiment or archive.
- Main README link.
- Latest checked date or release.
- Related public demo, if one exists.

Historical website snapshots should be grouped under an archive section.

### App directory

Each app entry should show:

- What it demonstrates.
- Whether it is experimental or maintained.
- Its source repository, if one exists.
- Host and access conditions.
- Last link check.
- Whether it performs calculations or only illustrates a concept.

This protects readers from mistaking a prototype UI for a verified computational tool.

## 8. Versioning and cross-platform identity

A title is not a stable identifier. A title can change, translations can differ, and multiple versions can exist.

Assign stable IDs to major resources, for example:

- laegna.study.root
- laegna.study.base-alphabet
- laegna.study.discrete-continuous
- spireason.book.first-edition
- spireason.book.studies
- spireason.book.kybalion
- laegos.alpha.number-database
- laegos.alpha.decoder

These are illustrative IDs, not existing identifiers. Adopt a consistent naming convention before creating a large catalogue.

For each release, record:

- Release ID and version.
- Source document IDs.
- Git commit(s) or export revision.
- Build date.
- Output file names and SHA-256 checksums.
- Page count and formats.
- Editorial status.
- Known limitations.
- Licence and attribution.

A reader should be able to tell whether two PDFs are the same build, a corrected re-export or a materially revised edition.

## 9. Zero-budget and nomadic operating constraints

The publication architecture should remain usable from different computers and phones without requiring a personal always-on server.

Recommended constraints:

- Keep the public reading experience static-first.
- Prefer portable Markdown, HTML, JSON, PDF and EPUB.
- Use GitHub for versioned source and history.
- Use Neocities or another free static host for public presentation, provided its current limits remain suitable.
- Do not require visitors to install software, run a local server or supply an AI API key just to read the material.
- Make AI assistance optional and separate from the public content layer.
- Keep paid AI inference as a separately acknowledged cost category, not a hidden dependency of the free publication.
- Avoid adding a database or server when a static index and downloadable source files solve the problem.
- If a dynamic portal is needed, isolate it from the static publication so the public books and source links remain available if the app host disappears.

“Free forever” cannot be guaranteed by any third-party host. The practical goal is **zero required recurring spend, low dependency and easy migration**. Keep the content and build sources portable enough to move providers without rewriting the publication.

## 10. Roadmap

### Phase 1 — Repair the visible source map

Priority: highest.

- Reconcile the public SpiReason Studies page with the 5 December master plan and the actual PDF build.
- Clarify the two meanings of “Book III”.
- Refresh the Neocities repository directory.
- Add a concise source/status explanation to the Books page.
- Link the existing technical Ecosystem-Map from the new broad ecosystem catalogue.
- Mark old website snapshots as historical.

**Completion test:** a new reader can identify the three public books, the three Study Book source texts, the current technical anchor repositories and the difference between live apps and archived prototypes.

### Phase 2 — Establish the resource catalogue

- Create a small Markdown or JSON catalogue in LaegnaDocumentation.
- Assign stable IDs to core books, pages, repositories, datasets and apps.
- Record canonical URL, public URL, source revision, status, licence and last verification.
- Add the 94-repository inventory as a dated snapshot or link to a generated GitHub catalogue.
- Identify which resources are core and which are experimental or historical.

**Completion test:** every core public navigation item has a catalogue entry and a known source authority.

### Phase 3 — Make publication builds reproducible

- Consolidate source inputs and build scripts for the three books.
- Record build versions and checksums.
- Add automated checks for missing chapters, duplicate sections, broken internal links and missing PDF bookmarks.
- Preserve old releases instead of overwriting them without a version record.
- Keep editorial and mathematical review as separate checklist items.

**Completion test:** the same source revision can reproduce the named publication artifact, or any differences are documented.

### Phase 4 — Improve discovery and usability

- Simplify the homepage reader journeys.
- Add a searchable catalogue or static index.
- Provide short summaries and prerequisite notes for difficult technical pages.
- Add a clear “experimental” label to applets that are not verified calculators.
- Review mobile navigation and accessibility.

**Completion test:** a reader can reach a suitable entry point in a few steps without needing to understand the full project history.

### Phase 5 — Optional AI-assisted knowledge layer

- Generate structured metadata and page summaries from the catalogue.
- Use static search/index data before introducing a paid AI backend.
- Keep source links attached to every AI answer.
- Separate retrieved source content from AI-generated interpretation.
- Make paid AI features optional, with a useful non-AI reading experience.

**Completion test:** the knowledge layer can be disabled without breaking the public books, pages or repository access.

## 11. Open questions to resolve during implementation

| Question | Why it matters | Suggested next evidence |
| --- | --- | --- |
| Which exact SpiReason Studies PDF is the current public 194-page artifact? | Resolves the build-status discrepancy | Fetch the linked PDF, record its page count and checksum, compare with build sources |
| Which repository or archive is the canonical editable source for the live Neocities HTML? | Avoids editing an obsolete snapshot | Compare live HTML with website repositories and the 4 Dec snapshot |
| Are the Notion and Notaku versions identical for all three study texts? | Determines the export workflow | Compare dated exports and content hashes |
| Which repositories are core, experimental or historical? | Makes the public directory useful | Review README, commit activity and implementation evidence |
| Which licence applies to each repository and publication asset? | Clarifies collaboration and redistribution | Inspect each LICENSE/LICENCE file and third-party assets |
| Which notation variants are current and which are historical or experimental? | Prevents accidental mixing of conventions | Create a dated notation and definitions register |
| Which external apps are still reachable and maintained? | Prevents broken or misleading links | Periodic URL and source-repository checks |

## 12. Operating checklist for future publication work

Before publishing:

- [ ] Confirm the canonical source and its revision.
- [ ] Confirm the author/editorial provenance.
- [ ] Assign a maturity and evidence label.
- [ ] Check the licence and asset rights.
- [ ] Check the public URL and navigation.
- [ ] Verify the PDF/EPUB/HTML output.
- [ ] Record build date, version and checksum.
- [ ] Update the resource catalogue.
- [ ] Mark superseded copies as historical rather than silently deleting context.

After publishing:

- [ ] Re-open the public page while signed out.
- [ ] Verify that the download is the intended artifact.
- [ ] Verify internal and external links.
- [ ] Record the source revision and release details.
- [ ] Update the last-verified date.

---

**Architectural recommendation:** keep GitHub, Notion/Notaku and Neocities as separate but connected layers. Build a small, version-aware catalogue and release process around them. That will provide most of the benefits of a unified portal without making the ecosystem dependent on one platform, one paid service or one server.
