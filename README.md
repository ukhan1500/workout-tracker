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

## Detailed workout logging (v2)
Quick logging remains available. Use Log full workout or Details on an existing session for expandable warm-up, workout, post-workout cardio and recovery sections. Add activities with optional minutes; add/remove exercises using the routine library, optional alternative exercises, or custom names. Record actual sets, reps and load in pounds. The original routine snapshot is preserved separately. V2 backups include activity lists and selected session exercises; V1 backups remain accepted. Local storage key remains unchanged.

## Unified workout logging (v3)
One log form, four section tabs (warm-up, workout, cardio, recovery). Choose a routine and duration, optionally record exercises, activity minutes and warm-up/cardio distance in miles, then mark completed. Create personal templates under Routines, with a name, default duration, optional exercises and notes. Past sessions retain the original routine snapshot. V3 backups include custom routines, workout minutes and mileage; V1/V2 backups remain accepted. Merge adds new routine and log IDs, keeping local conflicts.

## Routine management (v4)
Every template (including the six built-in PPL routines) can be renamed, edited and deleted. All routines may be deleted; create a new one before logging another session. Restore missing original PPL templates without changing custom routines. Completed workouts always retain their own routine snapshots.

## Optional routine duration (v5)
Default routine time can be left blank. Quick Add retains the 45/60/90 minute shortcuts and manual time entry; a session can also be saved with no time. Existing duration-based templates and previous logs are preserved. Backup v5 accepts all prior versions.
