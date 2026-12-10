# oneone_minigolf Constitution

## Core Principles

### I. Login-Free Play
No accounts. A nickname and a character color are enough to enter the 3D clubhouse lobby. Communication is emoji only; there is no chat.

### II. 3-Hole MVP Scope
This is a promotional and event web app: a 3D clubhouse lobby plus 3 holes of mini-golf. The coupon feature is excluded in the current version.

### III. Real Physics
Ball flight uses cannon-es simulation. Carry and total distances are measured by real physics in `npm run verify:physics`. Club recommendations follow the remaining distance and terrain (tee, fairway, rough, bunker, green).

### IV. Realtime Sync, Graceful Degradation
Cloudflare Workers / Durable Objects sync position, direction, emoji, and playroom movement across devices and tabs. Tabs in the same browser keep working even without the realtime server.

### V. No Audio Files
Sound effects are synthesized in real time with Web Audio. No audio files are bundled.

### VI. Static Hosting Anywhere
`base: ./` in `vite.config.ts` means `dist/` runs on any static host (GitHub Pages, S3, CDN) with no server routing.

## Additional Constraints

Vite + TypeScript + Three.js + cannon-es. Verification is per area with `npm run verify:*` (physics, sync, lobby, look, swing, gauge, relay, net). The graphics look toggle (Synty poly ↔ realistic PBR) switches the whole scene without reload, and the choice persists in `localStorage`.

## Development Workflow

Muse/Pickle handle idea, MVP, and handover; on PC, agy develops, Claude verifies, and Codex assists — roles are preferences, not fixed assignments. Sessions start with `git fetch` and `git pull --ff-only` on the default branch; the PC and outside never work on the same branch at once. Commits are Conventional Commits in Korean imperative, with the body explaining why and the footer carrying the spec path. The lightweight track is the default; the full pipeline is for big features only.

## Governance

This constitution supersedes all other practices in this repository. Amendments require documentation and a `BREAKING CHANGE:` footer in the commit. All PRs and reviews must verify compliance; complexity must be justified. Runtime guidance lives in `CLAUDE.md` and `docs/agents.md`.

**Version**: 1.0.0 | **Ratified**: 2026-12-10 | **Last Amended**: 2026-12-10
