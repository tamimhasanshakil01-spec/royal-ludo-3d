# Royal Ludo 3D Website

A responsive browser-based preview of the Royal Ludo 3D brand.

## Current scope
- Royal blue/gold responsive home screen
- Browser-local demo profile and virtual coin balance
- Daily demo reward, demo match entry/results, and demo leaderboard
- Demo admin preview with no privileged operations

## Important limitations
This is a front-end prototype, not the complete production gaming service. It does not yet provide:
- Real account registration, email/phone verification, or password recovery
- Server-authoritative Ludo rules, multiplayer matchmaking, or live rooms
- Persistent server-side wallets, anti-cheat ledger, or real leaderboard
- Secure admin authentication / custom claims
- Production Firebase Web App configuration, deployed backend, monitoring, or tested hosting

All balances and match outcomes are stored in the visitor's browser localStorage and can be reset by clearing browser data. They are fictional demo coins only and have no cash value. No deposits, cash wagering, prizes, purchases, or withdrawals are implemented.

## Deployment
The workflow at `.github/workflows/deploy-website.yml` validates and deploys the `website/` folder to GitHub Pages after a push to `main`. The repository's Pages setting must allow GitHub Actions deployment. A successful workflow and public site URL must be checked before the website is described as live.

## Next engineering gates
1. Register a Firebase Web App for project `royel-ludo-3d` and add its web config through a secure deployment variable.
2. Implement and test server-authoritative multiplayer rooms and wallet ledger using callable Cloud Functions.
3. Add real Firebase Auth, profile lifecycle, admin custom claims, abuse controls and Firestore emulator tests.
4. Run browser/mobile device end-to-end tests, then deploy and verify the public URL.
