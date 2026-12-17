# Christmas Prize Meter – notes for Claude Code

- Plain HTML/CSS/JS, no build, no server, works offline and on `file://`. Knock school branding only (logo slot `assets/logo.png`), no web fonts.
- `control.html` (teacher panel) owns the state; `index.html` (projector, fixed 1920×1080 stage scaled to fit) only draws, plays sounds and forwards key presses. Link in `js/bus.js` (BroadcastChannel + localStorage fallback).
- All tunable values live in `config.js`. Rules are DOM-free in `js/engine.js`. State is saved in localStorage under `storageKey`.
- After changing rules or `config.js`: `node tests/engine.test.mjs` (also checks duplicate/reserved keys). Full run in Chromium: `node tests/browser.mjs` (Playwright).
- README is bilingual (English + Japanese): keep both halves in sync.
