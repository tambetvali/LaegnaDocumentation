# Open items and verification queue

These are unresolved checks, not presumed failures.

## Publications and source identity
- [ ] Identify the exact 21-page preview file distinct from the 194-page SpiReason Studies prototype.
- [ ] Keep Study Book numbering (Laegna / Base Alphabet / Bridging = Books I–III) distinct from public SpiReason series numbering (Kybalion commentary as Book 3).
- [ ] Compare three Notion source pages with 4 December 2026 Notaku export and current public pages; no shared revision IDs are recorded.
- [ ] Track First Edition proofreading, mathematical typesetting, restoration of tables/lists and final build provenance.
- [ ] Record source and editorial status for English, Estonian and Russian Kybalion PDFs.

## GitHub and implementation
- [ ] Classify all 94 repositories by purpose, current status, source authority, license and relationships. Inventory is not deep inspection.
- [ ] Re-run LaeGOS-Alpha tests and compare canonical JSON with generators.
- [ ] Inspect LaeGOS and LaeGOS-Widgets independently; do not inherit Alpha's maturity.
- [ ] Determine which LaegnaFS → LaegnaWebsite → LaegnaSpider → LaegnaAITrainer components are implemented, tested or planned.
- [ ] Identify editable source of live Neocities website and map it to historical snapshots; SpireasonWebsite31122025 claims a source role but remains only a dated candidate until live parity is verified.
- [ ] Verify licenses per repo, document, PDF, image and embedded asset.

## Applications and hosted platforms
- [ ] Map each listed app to a source repository, export or provider project where available.
- [ ] Runtime-test apps relevant to active workflows; do not infer failure from host/provider name.
- [ ] Preserve previous URLs when projects move; add confirmed `replaced_by` links.
- [ ] Identify builder export/backup availability.
- [ ] Inspect current public chat portal backend, model, privacy and limits.

## Website discovery and data quality
- [ ] Reconcile Firecrawl map and Neocities sitemap against website-pages.json; classify articles, manuals, scripts, JSON, PDFs and app directories.
- [ ] Verify Atom/RSS endpoints for low-cost change detection.
- [ ] Decide whether public `/repos` should stay curated or link to this 94-repository inventory.
- [ ] Add automated JSON syntax, unique-ID and internal-link validation.


## File-level source map follow-up
- [ ] Execute LaeGOS-Alpha npm/Node/Python tests in a safe environment and record actual output; current README documents 22 JS + 20 Python checks, but the inspected commit returned no GitHub status checks.
- [ ] Verify whether LaeGOS-Widgets' `LICENCE.md` grants the intended reuse; GitHub API metadata reports Other/NOASSERTION.
- [ ] Runtime-test `https://laegna.pythonanywhere.com/` and map its current build to a source commit; repository README links the deployment but does not establish deployment parity.
- [ ] Compare Notion/Notaku Base Alphabet page against repository README and dated LaegnaPDFSources export; repository README claims equivalence, but revision parity has not been independently established.
- [ ] Classify the remaining 68 repositories beyond the 26 curated profiles; do not bulk infer maturity from names/descriptions.
- [ ] Verify app-to-repository mappings one at a time. Keep candidate name matches separate from confirmed source links; Docu Deploy AI now has a second candidate association from LaegnaAIBasics, not a confirmed build source.\n- [ ] Capture full tree SHAs and tracked-file counts for LaeArve, LaeMath, LaegnaPracticalAI and SimplyAboutInfinities when tree metadata is available; current profiles deliberately leave these fields null.
- [ ] For LaeLane's 25,178-file tree, identify a small authoritative subset of generated datasets and generators; avoid indexing every per-number generated JSON as an independent conceptual source.
