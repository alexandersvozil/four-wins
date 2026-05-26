# Connect Four (Four Wins) — Project Plan

## Recommendation in one line
**Rust → WebAssembly for the AI, plain HTML/JS frontend, deploy as a static site to Cloudflare Pages or GitHub Pages.** No server, free hosting, fast AI, works great on mobile as a PWA.

---

## Why this stack

- Connect Four is a small, fully-solved game (7×6 board, ~4.5 trillion positions). A good bitboard engine with alpha-beta + transposition tables runs at >1M nodes/sec and reaches "unbeatable" depth in <1s on a phone.
- Running the AI **client-side in WASM** means:
  - No backend → no server costs, no scaling concerns.
  - Deploy = upload static files → live in minutes.
  - Latency = 0; AI thinks locally.
  - Works offline once cached (PWA).
- Rust is the easiest "efficient language" path to WASM today (`wasm-pack`, great tooling). C++ via Emscripten works too but is rougher.

If you'd rather skip Rust entirely: a **TypeScript** alpha-beta with bitboards (using `BigInt`) is ~5–10× slower but still strong enough to crush a casual player at depth 9–10. Acceptable fallback if you want to ship in an evening.

---

## Architecture

```
┌──────────── Browser ────────────┐
│  index.html + style.css         │
│  app.js  ── renders board, UI   │
│     │                           │
│     ▼ (postMessage)             │
│  ai-worker.js  (Web Worker)     │
│     │                           │
│     ▼                           │
│  ai.wasm  (Rust, ~50–60 KB gz)  │
│   • bitboard game state         │
│   • negamax + alpha-beta        │
│   • transposition table         │
│   • iterative deepening         │
└─────────────────────────────────┘
        ↓ static files
   Cloudflare Pages / GitHub Pages
        + service worker (offline)
```

Single page, no routing, no auth, no DB.

---

## File layout

```
four_wins/
├── ai/                    # Rust crate
│   ├── Cargo.toml
│   └── src/lib.rs         # bitboard + search, #[wasm_bindgen] exports
├── web/
│   ├── index.html
│   ├── style.css
│   ├── app.js             # UI, calls into worker
│   ├── ai-worker.js       # loads wasm, runs search off main thread
│   ├── manifest.webmanifest
│   ├── sw.js              # service worker, caches static bundle
│   └── pkg/               # wasm-pack output (gitignored, built in CI)
├── .github/workflows/deploy.yml   # build wasm + publish web/
└── README.md
```

---

## Milestones

### M1 — Game logic + mobile-ready UI (~half a day)
- 7×6 grid rendered with CSS grid.
- **Aspect-ratio board** sized against `dvh` so iOS Safari's collapsing toolbar doesn't clip it:
  ```css
  .board { aspect-ratio: 7 / 6;
           width: min(100vw - 1rem, 100dvh - 8rem); }
  ```
- **Column-wide tap targets** (one button per column spanning all 6 rows), not per-cell.
- **Ghost-piece preview** using Pointer Events:
  - `pointerdown` → translucent disc appears at landing row.
  - `pointermove` → ghost follows finger across columns.
  - `pointerup` → drop with CSS transform animation.
  - Drag off the board → cancel.
- Kill mobile friction defaults:
  ```css
  .board { touch-action: manipulation;
           -webkit-tap-highlight-color: transparent;
           user-select: none; -webkit-user-select: none; }
  body   { overscroll-behavior: none; }
  ```
- `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
- Respect notch / home indicator with `env(safe-area-inset-*)`.
- Haptic feedback: `navigator.vibrate?.(10)` on drop, `vibrate([30, 50, 30])` on win.
- State as a 2D array initially (clarity > speed here). Win check covers horizontal, vertical, both diagonals.
- Controls (New game, difficulty, who-starts) below the board, in the bottom third → thumb reach.
- Random-move AI as placeholder so the loop is testable.
- Persist game state to `localStorage` after every move (cheap insurance against tab kills).

**Deliverable:** playable hot-seat on `localhost`, feels native on phone.

### M2 — Rust AI core (1–2 days)
- New crate `ai/` with `wasm-pack` setup.
- Bitboard representation: two `u64` (one per player). Standard Connect Four trick — 7 columns × 7 bits (6 cells + 1 sentinel) = 49 bits, fits in one `u64`.
- Win detection via bit-shift masks (4 directions, ~12 ops, no loops).
- Move ordering: center column first, then outward (huge alpha-beta speedup).
- Negamax with alpha-beta pruning.
- Transposition table (hash → score, depth, flag). Fixed-size, allocation-free.
- Iterative deepening with a time budget (e.g. 500 ms per move).
- Optional: opening book for the first 4–6 moves.
- Build with `wasm-opt -Oz`, strip debug info, no `console_error_panic_hook` in release. Target **<60 KB gzipped**.
- Export `best_move(board_state, time_ms) -> column` and `benchmark() -> nodes_per_sec` via `wasm-bindgen`.

Reference: **Pascal Pons' Connect Four tutorial** (`blog.gamesolver.org`) — walks through this engine in C++. Port the ideas to Rust.

**Deliverable:** WASM module callable from JS.

### M3 — Wire WASM into the UI (a few hours)
- Replace placeholder AI with worker import: `import init, { best_move } from './pkg/ai.js'`.
- AI runs **only** inside `ai-worker.js` — main thread must stay free or iOS will blank the tab as "unresponsive."
- Show a "thinking…" indicator while the worker runs.
- Preload the WASM during title screen: `<link rel="preload" as="fetch" href="ai_bg.wasm" crossorigin>`.
- **Adaptive difficulty:** on first launch, run `benchmark()` in the worker (50 ms). Pick per-move time budgets so even hardest difficulty completes in <1.2 s on that device. Store in `localStorage`.
  - Easy = 100 ms or depth 2 + random tiebreak.
  - Medium = 500 ms.
  - Hard = up to 2000 ms / unbeatable.

### M4 — Polish + deploy (1–2 hours)
- Win/draw banner, move counter, undo (optional).
- **PWA bits:**
  - `manifest.webmanifest` with `display: "standalone"`, theme color, 192/512 icons.
  - 20-line service worker caching `index.html`, `app.js`, `ai-worker.js`, `ai_bg.wasm`, `style.css` on install.
  - Result: installable on Android home screen, plays offline.
- Deploy:
  - **Cloudflare Pages**: connect repo → auto-deploy on push. Serves WASM with correct MIME type out of the box.
  - **GitHub Pages**: also fine; ensure `.wasm` is served as `application/wasm`.

---

## Mobile testing checklist (do this on real hardware, not just DevTools)

- [ ] iPhone Safari: board fully visible with toolbar showing **and** hidden.
- [ ] iPhone Safari: no rubber-band scroll when dragging on the board.
- [ ] Android Chrome: install to home screen → launches standalone, plays offline.
- [ ] Android Chrome: vibrate fires on drop.
- [ ] Old/cheap Android (or Chrome DevTools "CPU 4× slowdown"): hardest difficulty still moves in <1.5 s.
- [ ] Tap each column 10× rapidly — no missed columns, no stuck ghost piece.
- [ ] Rotate phone mid-game — board reflows, state preserved.
- [ ] Lock phone, return → game state intact.
- [ ] Lighthouse mobile score ≥ 90.

---

## Risks & shortcuts

| Risk | Mitigation |
|---|---|
| Rust/WASM toolchain friction | Ship M1's TS AI first, swap to WASM later — UI doesn't change. |
| AI too slow on mobile | Adaptive time budget from `benchmark()`; iterative deepening handles partial searches gracefully. |
| "Unbeatable" feels frustrating | Three difficulty levels; Easy = depth 2 + random tiebreak. |
| WASM MIME type on host | Cloudflare Pages handles it; on plain Nginx/S3 you'd need to configure. |
| iOS Safari `100vh` clipping | Use `100dvh`; tested with toolbar shown and hidden. |

---

## Stretch (only if you want)
- Hint button (uses AI to suggest your best move).
- Show evaluation bar.
- Move history / replay.
- Sound effects (with mute toggle).

---

## Things I'd *not* bother with
- Custom landscape layout. Just center and cap max-width.
- Tablet-specific design.
- Drag-and-drop "throw" gestures. Tap-column-with-ghost is enough.
- Multiplayer / accounts / leaderboards. Out of scope.

---

## Suggested order of attack
1. **M1 today** — playable board with dumb AI, mobile UX correct from the start.
2. **M4 deploy step early**, even with the dumb AI, so hosting is solved and you just `git push` to update.
3. **M2 + M3** — build the real AI and slot it in.
