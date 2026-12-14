# InkCraft 4.0.0 — QA report

## Automated checks performed
| Check | Result | Evidence |
|---|---|---|
| Main application JavaScript syntax | PASS | `node --check` on extracted inline application script |
| Service worker JavaScript syntax | PASS | `node --check sw.js` |
| Backup validator | PASS | Node assertions accepted valid v1 backup and rejected malformed/unsupported version, invalid lesson indices and invalid story records |
| HTML parser smoke check | PASS | Python `HTMLParser` processed the complete index without parse exceptions |
| Language inventory | PASS | Source contains 29 language choices, 29 lesson datasets and 12 lesson entries in each dataset |
| RTL language configuration | PASS (static inspection) | Arabic, Persian, Urdu and Hebrew are listed in the existing RTL helper |

## Not performed
- No interactive browser session could be launched in this environment.
- Chrome, Edge, Firefox and Safari were not individually tested.
- No physical phone/tablet or screen-reader testing was performed.
- Service-worker installation, actual offline reload, install prompts, quota exhaustion and real restore/download flows were not end-to-end tested.
- Contrast was not measured with an automated accessibility scanner.

## Known limitations / release cautions
- Most app chrome, settings/help, notifications, editor controls and coach copy remain English. Only lesson datasets are available across the 29 language choices; see `TRANSLATION-STATUS.md`.
- Browser local storage can be cleared by users, browser cleanup, private sessions or device changes. There is no cloud sync.
- The service worker is HTTPS/localhost only; direct `file://` use has no offline cache.
- A restore can only restore data represented in the backup. Unsupported future backup versions are rejected.
- The pre-restore snapshot is initiated as a browser download; browser download settings may affect where it is saved.

## Release assessment
**Conditionally deployable for a limited/public static-hosting release with clearly disclosed limitations.** No known JavaScript syntax or backup-validation test failures remain. Do not market this release as fully multilingual or claim cross-browser/offline end-to-end QA until those tests are completed.
