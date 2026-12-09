# Bloom 1.0 — Personal user guide

## Install or update
Export your three backups first. Extract the ZIP and upload index.html, sw.js, manifest.webmanifest, icon-192.png and icon-512.png to the root of your existing GitHub Pages repository. Commit, wait for deployment, open Bloom online, close and reopen. Confirm v1.0 and offline readiness. Do not delete the installed app or clear browser data to force an update.

## Daily use
Today: choose a date, log foods by meal, review calories and macros, and track water. Save verified food labels to the library. For cups, scoops or pieces, use the measured grams per unit; do not assume volume equals weight. Recipes: enter ingredients and finished batch weight, then log a weighed portion. Progress: record weight and measurements, compare trends and unlock the Photo Vault for photos. Wellness: log sleep, mood and recovery. Cycle: unlock the separate vault to record cycle observations. Estimates are not contraception or medical advice. Settings: adjust goals, export data and check updates.

## Backups and recovery
Every Sunday export the regular nutrition backup, encrypted Cycle Vault backup and encrypted Photo Vault backup separately. Store them in a private location outside the browser; regular nutrition backups are plaintext. Never commit personal data or backups to GitHub. Keep dated copies. Remember both vault passwords; there is no recovery service. Restore each backup through its corresponding restore control. Restoration replaces existing records, so export current data first. Verify restored dates, totals and photos. Test restoration with fictional data in a separate browser profile before relying on it.

## Offline and troubleshooting
Open online first and wait for offline readiness. Test airplane mode by closing and reopening the app. Online barcode lookup and updates need internet. If an update is stale, reconnect, use Check for Updates and reopen. If storage fills, export backups before removing records. Browser storage can be evicted; it is not a permanent backup. Data does not automatically sync across devices. GitHub Pages hosts the code, not your records. The app does not require ChatGPT or an API subscription. Hosting and external barcode services are subject to their own availability and terms.

## Release verification
v0.8: 16/16 user tests passed. v0.9: version and offline readiness confirmed; other device tests outstanding. v1.0: JavaScript syntax checked, not independently security audited or device-tested. Before using sensitive photos, verify migration, lock behavior and encrypted backup recovery using fictional data. Verify offline logging and recovery before relying on offline use. Keep prior backups. 

## v1.0.1
Recipe nutrient subtotals retain known values and mark incomplete totals. Previously logged entries are not changed; re-log affected recipes. Existing recipe ingredients are snapshots; replace ingredients with corrected library entries if needed.

## v1.0.2 personal foods
Four complete-core profiles seed once without overwriting matching foods. Other label starters require missing values or serving weights. Silk weight assumes the previously entered 239.7 g represents 250 mL; verify on your scale. Existing recipe snapshots are unchanged.

## v1.1 partial label integration
10 weight-based foods seeded once, 2 volume-only templates. Existing library records are preserved. JSON includes label metadata not yet displayed in diary. Other uploaded labels still require review. Back up all vaults before upgrading.
