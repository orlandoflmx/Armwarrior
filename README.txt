ARMWARRIOR.COM - EVENT / REGISTRATION FIX
Prepared: November 27, 2026

FILES
- index.html: fixes the public Upcoming Events / Past Events navigation so it refreshes from the live event API rather than showing the old hard-coded event list. Past-dated events are categorized as Past Events, even if their registration status was never manually changed. The next open, future event is used for the home-page featured event.
- index.html: adds Florida State Championship category pricing in the registration form: Amateur $40 per hand and Pro $50 per hand. The displayed registration total and Square payment token amount calculate one or both hands correctly.
- server.js: stores the Florida State Championship category fees and calculates the payment amount on the server (Amateur $40 / Pro $50 per hand). Existing Florida State event records receive the fee settings without replacing their other saved fields.
- server.js: retains existing event records, registrations, results, flyers, and event edits during startup migration.
- admin.html: includes the updated admin event editor from the preceding event-management fix.

DEPLOYMENT
1. In GitHub, open the repository's main branch.
2. Replace the repository-root files named index.html, admin.html, and server.js with the matching files in this package. Do not upload the folder itself; upload the three files to the same root locations.
3. Commit the changes to main. Render should then start its automatic deploy.
4. Wait until Render reports Live before testing the public site.

IMPORTANT DATA SAFETY
- Do not delete the existing Render persistent disk or its data directory.
- Do not delete events to move them to Past Events. The site now classifies events by date/status for display; event records, registrations, and results remain stored.
- This package does not contain or replace your database, uploaded photos, flyers, or other static image assets.
- Do not use any destructive delete/clear actions while testing.

TESTS RUN ON THE PREPARED SOURCE
- Node syntax check passed for server.js and all inline scripts in index.html.
- Local server test verified Florida State Championship totals: Amateur right $40, Amateur both $80, Pro right $50, Pro both $100.
- Migration test verified existing event custom fields, historical event records, one existing registration, and one existing result remained intact.
