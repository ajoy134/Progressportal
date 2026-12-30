JOB PROGRESS PORTAL
===================
1. Extract this ZIP file.
2. Open index.html in Chrome or Edge. Keep index.html, styles.css and app.js together.
3. Select a client, frequency and period. Expand a job to update each step.
4. Use Admin Settings to add clients, add/delete jobs, and add/edit/remove/reorder steps. Click Save job changes.
5. Use Start new period to create a new monthly, quarterly or semiannual record. Reset current period clears only the selected client/frequency/period, after confirmation.
6. Use History & Reports to reopen previous periods, download JSON backups, restore backups, and export CSV reports. CSV opens in Excel.
7. Data is stored locally in the browser, NOT synced across devices. Export a JSON backup regularly. Incognito mode, clearing browser data, changing website addresses, or changing browsers can lose access to locally saved data. Import the backup to restore.
8. To publish, upload the three files to a GitHub Pages repository. GitHub Pages is public by default. Do not publish sensitive operational or client data. The initial templates are bundled into app.js and browser data stays local; do not add confidential data to the repository.

NOTES
- BMSX and MCKE have mixed monthly and quarterly jobs. Monthly and quarterly period records are separate.
- The UROC attribution adjustment is modeled as a separate semiannual job.
- Dependent jobs (inpatient, marking, UAT) are assigned to the main cycle shown in the screenshots. You can change their frequency in Admin Settings.
- Template edits immediately update the currently selected client/frequency/period. Other historical periods remain unchanged. Switch to the correct frequency (Monthly/Quarterly) to see newly added jobs.
- Reset current period is destructive. Export a backup first if needed.
