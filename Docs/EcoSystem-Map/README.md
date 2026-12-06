# Laegna–SpiReason Ecosystem Map

Version 1.3.0 · 2026-12-06

This directory extends [../Ecosystem-Map.md](../Ecosystem-Map.md) into a cross-system catalogue linking repositories, Notion pages, publications, website pages, apps and platforms through stable IDs.

## Read first
- [AI-ROUTING.md](AI-ROUTING.md): where an AI should search and in what order.
- [DATA-MODEL.md](DATA-MODEL.md): IDs, provenance, verification states and update rules.
- [OPEN-ITEMS.md](OPEN-ITEMS.md): unresolved questions.

## Listings
- [repositories.json](repositories.json): 94 GitHub repositories and numeric IDs.
- [notion-pages.json](notion-pages.json): selected Notion sources.
- [publications.json](publications.json): main SpiReason PDF/book artifacts.
- [applications.json](applications.json): app/prototype URLs listed on public pages.
- [website-pages.json](website-pages.json): key Neocities pages.
- [systems.json](systems.json): platform roles and source authority.
- [relations.json](relations.json): explicit relationship graph connecting records by stable ID
- [repository-profiles.json](repository-profiles.json): detailed profiles for 26 important repositories
- [technical-sources.json](technical-sources.json): exact 14 datasets and 7 generator files with blob SHA checks
- [epistemic-map.json](epistemic-map.json): 12 source-backed epistemic classifications
- [REPOSITORY-GUIDE.md](REPOSITORY-GUIDE.md): human/AI guide to important repository paths

## Identity and continuity
Use `id`, not title or URL, as identity. GitHub IDs are `gh:repo:<numeric-id>`; Notion IDs are `notion:page:<page-id>`; catalogue objects use `pub:`, `app:`, `site:`, `sys:`. URLs may move. Preserve old records and link confirmed replacements instead of deleting history.

**Continuity assumption:** retain listed links unless evidence shows a move or outage. Do not mark an app broken because of its provider name. Some hosted deployments depend on an account/project, so retain source repositories or exports wherever available. The current app index has 17 candidate app-to-repository links; candidates are not confirmed source mappings.

GitHub is authoritative for repo contents/code/tests; Notion for authored pages; Notaku is the public presentation; Neocities for public navigation and served files; PDFs for exact reading copies; external apps for current demonstrations only.

Coverage: 94 repositories, 20 selected Notion pages, 5 publications, 54 app links and 12 key website pages. The deeper layer adds 26 repository profiles, 14 dataset records, 7 generator records, 12 epistemic classifications and 138 graph relationships. All 21 dataset/generator file blob SHAs match their current branch trees. Inventory does not mean every repository was deeply inspected or every app runtime-tested.

See [../Ecosystem-Audit-2026-12-06.md](../Ecosystem-Audit-2026-12-06.md) and [../Publication-Architecture-and-Roadmap.md](../Publication-Architecture-and-Roadmap.md).
