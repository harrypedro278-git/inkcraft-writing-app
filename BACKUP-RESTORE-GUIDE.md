# InkCraft backup and restore guide

## Export
1. Open InkCraft and select **More** in the bottom navigation.
2. Choose **Download full backup**.
3. Keep the downloaded `inkcraft-backup-YYYY-MM-DD.json` file in a safe second location (for example, a separate drive or trusted cloud folder).
4. Export again after meaningful progress.

The backup is readable JSON and contains the app's `ink_*` local browser-storage records, a format identifier, backup version and creation timestamp. It can contain personal writing; protect it accordingly.

## Restore
1. Open the same InkCraft version or a compatible newer release.
2. Open **More → Restore from backup** and select the JSON file.
3. InkCraft validates the format, version, language, progress, story and draft data before writing.
4. At the confirmation, choose **OK** to replace current InkCraft data or **Cancel**, then confirm to merge.
5. A replace operation attempts to download a snapshot of current data before restoring.
6. The app reloads after a successful restore.

Merge retains current completed lesson indices and the higher star total, and combines stories while skipping matching stable IDs. Replacement overwrites the supported InkCraft keys. Keep your own backup copy; never rely only on the automatic pre-restore download.

## Troubleshooting
- Use a `.json` backup exported by InkCraft. Unsupported or malformed files are rejected.
- If browser storage is disabled/full, free browser storage space or use a normal (non-private) browser session.
- If the app is open on multiple tabs, close stale tabs before restoring.
