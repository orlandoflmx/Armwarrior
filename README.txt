ARMWARRIOR.COM — FLORIDA STATE REGISTRATION + DISPLAY FIX
Prepared: November 27, 2026

FILES IN THIS PACKAGE
- index.html
- admin.html
- server.js

FLORIDA STATE CHAMPIONSHIP PRICING
- Kids: FREE
- Ladies: $50 per hand
- Amateur: $40 per hand
- Masters: $50 per hand
- Pro: $50 per hand

PUBLIC PAGE AND REGISTRATION
- The main home-page feature, event cards, and event details show "$40/$50 entry" for the Florida State Championship, rather than displaying one misleading single price.
- The extra price note directly under the Category selector is removed. Pricing is shown in Registration Details.
- Left Hand and Right Hand each charge one per-hand entry.
- Both Hands charges two per-hand entries and the Registration Details summary explicitly says "TOTAL — BOTH HANDS".
- Kids remain free for one or both hands.
- The Square card token amount and the server-side Square payment amount use the same calculated total.

DATA AND ADMIN SAFETY
- The admin.html file is unchanged from the preceding event-management version.
- Existing event editing fields and close/open registration controls are retained.
- Startup migration enforces the Florida State category fee table and fills missing category/weight defaults without replacing the event's administrator-edited description, flyer, date, venue, address, status, divisions, or prizes.
- Existing registrations and results remain linked to their event IDs and are not deleted or rewritten by this update.
- The existing Render persistent disk/data directory is not reset or replaced.
- Do not use DELETE EVENT to close registration or move an event into Past Events. Use CLOSE REGISTRATION; the event and its records remain stored.

VERIFICATION PERFORMED ON THIS PACKAGE
- Node syntax check passed for server.js and all 8 inline script blocks in index.html.
- API tests verified Kids $0; Ladies $50/$100; Amateur $40/$80; Masters $50/$100; Pro $50/$100 for one hand / both hands.
- A mocked Square endpoint verified the exact cents sent for each category and hand selection. No real payment was charged.
- Admin API tests verified event edits (name, date, venue, address, fee/unit, times, status, weight classes, categories, prizes, description, flyer) and close-registration status persistence.
- Migration tests verified custom event edits, an existing registration, and an existing result remained intact.
- admin.html was byte-for-byte unchanged from the preceding event-management version.

GITHUB / RENDER DEPLOYMENT
1. Replace only the repository-root index.html, admin.html, and server.js with the matching files in this ZIP.
2. Keep package.json, image assets, service-worker.js, other scripts/assets, and the existing persistent data directory unchanged.
3. Commit through the normal GitHub workflow. Render will deploy from the connected branch.
4. Wait for Render to report Live before testing the public page and registration flow.

This package has been prepared and tested locally. It has NOT been deployed to the live website.
