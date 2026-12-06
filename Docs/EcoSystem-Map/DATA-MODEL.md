# Catalogue data model

## Stable identifiers
- `gh:repo:<numeric GitHub repository ID>`
- `notion:page:<page ID without dashes>`
- `site:<site>:<slug>`
- `pub:<series>:<slug>`
- `app:<directory>:<slug>`
- `sys:<platform>`

URLs are locators, not identity. Titles are display labels, not keys. Keep IDs if URLs or names change.

## Common fields
`id` (required), `title/name`, `url/canonical_url`, `role/group`, `status`, `source_system`, `observed_at`, `source_revision`, `related_ids`, `replaced_by`, `notes`.

## Verification states
`listed` = linked by a directory; `reachable` = request succeeded; `content_verified` = content read; `runtime_tested` = app behavior tested; `source_verified` = source and revision inspected; `unverified` = not checked; `moved` = confirmed replacement; `unavailable` = direct check found unavailable; `retired` = deliberately discontinued. Keep lifecycle and verification separate.

## Provenance
GitHub: numeric repo ID, branch, commit and blob SHA. Notion: page ID and page_last_edited_at; fetch time is not a revision. Notaku: public URL and export date. Neocities: page URL and scrape time. PDF: exact file URL, checked page count and build/source commit. App: exact URL, host, linked source/export and runtime test date.

## Relationships
The explicit graph is stored in [relations.json](relations.json). Its edges connect stable catalogue IDs and include short evidence notes. An edge records a known or useful association, not necessarily a byte-identical mirror or complete implementation.

Optional relation object: `{ "from": "pub:...", "type": "compiled_from", "to": "notion:...", "evidence": "..." }`. Suggested types: `documents`, `implements`, `generates`, `tests`, `compiled_from`, `published_at`, `mirrors`, `deploys`, `demonstrates`, `supersedes`, `related_to`, `hosted_by`.

## Update procedure
Fetch current file and retain blob SHA; make minimal changes; validate JSON syntax and unique IDs; check internal references; use null/unknown rather than guesses; update version/date; fetch committed files again and verify.

Initial release 1.0.0 · 2026-12-06 · 94 GitHub repositories · 20 selected Notion pages · 5 publications · 53 app links · 12 website pages.


## File-level source extensions (v1.1)
- `repository-profiles.json`: curated repository role, branch head commit SHA, tree SHA, file count, important paths and maturity caveats.
- `technical-sources.json`: exact dataset/generator paths, blob SHAs, current-tree match and generator relationships.
- `epistemic-map.json`: domain records connecting a source to the epistemic class and validation state.
- `relations.json`: graph edges joining these new records to repositories, files, generators, applications and epistemic records.

A branch commit SHA and its root tree SHA are different Git objects; record both separately. A file blob SHA is the best exact content identity. A tree match proves the file blob at that path matches the recorded SHA at the inspected tree; it does not prove that the file's claims are true or that a test was executed.

Maturity is not a single scalar: distinguish source presence, documentation completeness, tests described, tests executed, CI status, deployment existence and runtime verification.
