# RepLog
A private-by-device workout tracker, built with plain HTML/CSS/JS. No dependencies, accounts, analytics, database or subscriptions.

## GitHub Pages
Create a new public GitHub repository, upload all app files at its root (including .nojekyll), commit to main, then open Settings > Pages, choose Deploy from a branch, main / (root), and Save. Visit the Pages URL once online. On iPhone Safari, choose Share > Add to Home Screen. The service worker caches the application shell for offline use. Device-specific localStorage holds all data; backups in JSON can transfer it.

## Backup
Settings > Download Backup saves a versioned JSON containing logs, routine snapshots, exercise records and preferences. Upload Backup validates the file. Merge adds new log IDs and keeps existing logs and templates/settings (including conflicting log IDs). Replace restores everything after confirmation. Backup is not encrypted; store it privately.

## Routines
Six routines transcribed from Shared_PPL_Strength_Updated(1).pdf. Editing a template does not change historical logs. The 45-minute Push routine includes three alternative flies; choose one, as stated in its notes.

## Local test
Run python3 -m http.server 8000 from this directory, then open http://localhost:8000. Service workers require localhost or HTTPS. Neither Safari-only nor installed PWA storage should be assumed to sync; transfer with backup if needed.
