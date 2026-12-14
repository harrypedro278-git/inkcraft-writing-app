# InkCraft 4.0.0 — Release notes

## Stage 4 — Data protection and offline
- Added versioned JSON export of all `ink_*` local-storage records, including progress, language, stories and draft.
- Added import validation for supported backup version and known data structures.
- Restore offers replace or merge. Replace triggers a downloadable pre-restore snapshot before applying imported values.
- Merge keeps existing lesson completions and stars, combines stories while avoiding duplicate stable IDs, and imports the language and draft when present.
- Improved storage error messaging and guarded language reads/writes.
- Added a versioned service-worker cache, manifest and SVG app icon. PWA caching is registered only on HTTP(S); local-file use remains supported without service workers.

## Stage 4B — Language transparency
- Preserved all 29 existing language choices and all 12 lesson records per language.
- Preserved RTL document direction for Arabic, Persian, Urdu and Hebrew.
- Added an explicit in-app notice and a translation coverage document. The non-lesson interface remains primarily English; this release does not claim complete UI translation.

## Stage 5 — QA and safety
- Checked JavaScript syntax with Node.js.
- Checked service-worker syntax with Node.js.
- Ran focused automated backup-validation tests (valid backup accepted; malformed version, invalid lesson indices and invalid story data rejected).
- Parsed the HTML with Python's HTML parser.
- Full interactive browser/device and cross-browser tests were not available in this execution environment; see QA report.

## Stage 6 — Packaging
- Added Help/About, Privacy & Data Storage, offline-use and backup guidance in-app.
- Added README, deployment, backup/restore, translation status and QA documentation.
