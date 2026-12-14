# InkCraft 4.0.0

InkCraft is a browser-based creative-writing learning app. The core app uses vanilla HTML, CSS and JavaScript; no account, paid API, server, database or subscription is required.

## Run locally
- Extract the production ZIP.
- Open `index.html` in a modern browser. The core app works as a local file.
- For PWA/offline installation, serve the folder over HTTPS (or localhost). Service workers are not available from `file://`.

## Publish free
See `DEPLOYMENT-GUIDE.md` for Cloudflare Pages and GitHub Pages.

## Protect your work
Open **More → Download full backup** regularly. The JSON backup includes InkCraft `ink_*` browser storage values. Store it separately from your device.

## Important notes
- Progress and stories remain in this browser's local storage; they are not synced.
- The Writing Coach is a local, rule-based pattern helper, not an AI assistant.
- The 29 lesson datasets are preserved. The surrounding interface is not yet fully translated; see `TRANSLATION-STATUS.md`.
- A browser may clear local storage. Backups are the user's responsibility.

## Files
- `index.html` — full app
- `manifest.webmanifest`, `sw.js`, `icon.svg` — optional PWA shell
- `RELEASE-NOTES.md`, `QA-REPORT.md`, `BACKUP-RESTORE-GUIDE.md`, `TRANSLATION-STATUS.md`, `DEPLOYMENT-GUIDE.md` — project documentation
