ARM WARRIOR - FLORIDA STATE CHAMPIONSHIP PAYMENT FIX

Replace these files in the GitHub repository:
- index.html
- admin.html
- server.js

Only index.html and server.js contain changes for this payment correction; admin.html is included unchanged so the package is complete.

Florida State Championship category prices (per hand):
Kids: $0 (FREE)
Ladies: $50
Amateur: $40
Pro: $50
Masters: $50

Both Arms automatically doubles the per-hand amount. The registration summary labels the total as AMOUNT DUE, and the server independently applies the official Florida State Championship rates when creating the Square payment.

After replacing the files, commit to the Render-connected GitHub branch and wait for Render to deploy. Do not delete or reset the persistent data directory/database.
