ARM WARRIOR EVENT MANAGEMENT FIX

Replace these three files in the existing application: index.html, admin.html, server.js. Keep your existing package.json, data directory, images, service-worker.js, and other script/assets unchanged.

IMPORTANT DATA SAFETY
- This update does not delete registrations or results.
- Server migration now adds only missing seeded events; it no longer overwrites existing event records or prunes historical event records.
- Close Registration changes only the event status.
- Do not use DELETE EVENT for an event with registrations/results; the existing delete route removes linked records.
- Do not delete or replace the Render persistent disk/database.

Deploy manually through your normal GitHub workflow. Render will deploy from GitHub as currently configured. No database reset or migration command is required.

Changes: close/open status persists; upcoming homepage feature selects the next open future event; public Events screen separates upcoming and past/closed events; schedule and registration selector show only open future events; admin Edit Event now exposes status, weight classes, categories, prizes/notes, description, flyer, fees, date, venue and times.
