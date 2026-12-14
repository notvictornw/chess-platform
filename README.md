# Chess

<p align="center">
  <strong>A full chess platform in the browser — custom engine, analysis, review, and PGN tools.</strong><br/>
  Built from scratch with TypeScript. No chess engine libraries. No backend required.
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" />
  <img alt="Vitest" src="https://img.shields.io/badge/Tests-Vitest-6E9F18?logo=vitest&logoColor=white" />
  <img alt="Web Worker" src="https://img.shields.io/badge/Engine-Web%20Worker-F97316" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-22C55E" />
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#engine">Engine</a> •
  <a href="#deploy">Deploy</a> •
  <a href="#project-structure">Structure</a>
</p>

---

## Overview

**Chess** (`chess-platform`) is a portfolio project that implements a real chess product end-to-end: rules, move generation, search, evaluation, UI, clocks, PGN/FEN workflows, and game review.

The engine runs inside a **Web Worker**, so the interface stays smooth while the computer thinks. Everything is client-side and can be deployed as a static site.

## Features

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>Play</h3>
      <ul>
        <li><strong>Human vs Engine</strong> with 10 difficulty levels</li>
        <li><strong>Engine vs Engine</strong> spectator mode</li>
        <li><strong>Time controls</strong> (Bullet / Blitz / Rapid / Classical + increment)</li>
        <li><strong>Game actions:</strong> new game, flip board, take back, resign, draw, rematch</li>
        <li><strong>Synthesized sounds</strong> (no audio assets)</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h3>Analysis</h3>
      <ul>
        <li><strong>Analysis board</strong> for free exploration</li>
        <li><strong>Live evaluation</strong> (eval bar, cp/mate, depth, nodes, NPS)</li>
        <li><strong>MultiPV</strong> (up to 5 lines)</li>
        <li><strong>Best-move arrow</strong> + evaluation graph</li>
        <li><strong>Move navigation</strong> and variation handling</li>
        <li><strong>Opening detection</strong> (ECO/book lookup)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3>Review &amp; Formats</h3>
      <ul>
        <li><strong>Game review</strong> with accuracy / ACPL estimates</li>
        <li><strong>Move classification:</strong> blunder, mistake, inaccuracy, good moves</li>
        <li><strong>PGN import/export</strong> (copy/download), variations and comments</li>
        <li><strong>FEN load/copy</strong> for any position</li>
        <li><strong>Position metadata:</strong> turn, castling, en passant, clocks/counters</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h3>UX</h3>
      <ul>
        <li><strong>Dark / Light / System</strong> theme</li>
        <li><strong>Board themes:</strong> Walnut, Slate, Forest, Ivory, Ocean, Rose</li>
        <li><strong>Configurable UI:</strong> coords, legal moves, highlights, animations, arrows</li>
        <li><strong>Responsive layout</strong> (desktop and mobile)</li>
        <li><strong>Local persistence</strong> for settings and last session</li>
      </ul>
    </td>
  </tr>
</table>

## Quick Start

### Requirements

- **Node.js 20+**
- **pnpm**

### Run locally

```bash
pnpm install
pnpm dev
```

Then open `http://localhost:5173`.

## Scripts

| Command | What it does |
|---|---|
| `pnpm dev` | Start the Vite dev server |
| `pnpm build` | Typecheck + production build (`dist/`) |
| `pnpm preview` | Preview the production build locally |
| `pnpm test` | Run the Vitest suite once |
| `pnpm test:watch` | Run tests in watch mode |
| `pnpm perft` | Run perft correctness checks |
| `pnpm bench 10` | Run a fixed-depth engine benchmark |
| `pnpm deploy` | Build and deploy with Wrangler (Cloudflare config included) |

## Engine

The chess engine is custom TypeScript code (not Stockfish, not a wrapper).

| Area | Implementation |
|---|---|
| **Board** | 0x88 board representation + piece lists |
| **Move generation** | Pseudo-legal generation + legality filtering, castling, en passant, promotions |
| **Search** | Iterative deepening, alpha-beta, PVS, TT, aspiration windows, null-move pruning, LMR/LMP, killer/history heuristics, quiescence, SEE |
| **Evaluation** | Tapered PeSTO-style PSTs, material, mobility, king safety, pawn structure, bishop pair, rook/file bonuses |
| **Execution** | Web Worker protocol for search/stop/eval and live info updates |
| **Validation** | Perft + tests for notation, PGN, and search behavior |

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `←` / `→` | Previous / next move |
| `↑` / `↓` | Jump to start / end |
| `Space` | Toggle analysis |
| `F` | Flip board |
| `N` | New game dialog |
| `Ctrl/Cmd + Z` | Take back |

## Deploy

This is a static Vite app. Build output goes to `dist/`.

```bash
pnpm install
pnpm build
```

### Common hosting options

| Platform | Build command | Output |
|---|---|---|
| **GitHub Pages** | `pnpm build` | `dist` |
| **Cloudflare Pages** | `pnpm build` | `dist` |
| **Vercel** | `pnpm build` | `dist` |
| **Netlify** | `pnpm build` | `dist` |

You can also host it on any static provider (Render Static Sites, Firebase Hosting, GitLab Pages, Azure Static Web Apps, AWS S3 + CloudFront, DigitalOcean App Platform, etc.).

> If you use the included Cloudflare Worker assets config, `pnpm deploy` is available via Wrangler.

## Project Structure

```text
.
├── public/                 # Static assets / headers
├── src/
│   ├── engine/             # Rules, search, eval, notation, PGN, worker protocol
│   ├── ui/                 # App, board, clock, sounds, storage, views
│   ├── test/               # Perft, notation, PGN, search, bench
│   ├── main.ts             # Entry point
│   └── styles.css          # Global styles
├── index.html
├── package.json
├── vite.config.ts
└── wrangler.jsonc
```

## Quality Checks

```bash
pnpm test
pnpm build
pnpm perft
```

## Portfolio Notes

This repository is meant to be easy to discover and evaluate:

- Clear product scope (play + analysis + review)
- Custom engine implementation (not a library wrapper)
- Tests and perft checks for correctness
- Static deployment (simple to run and host)

Suggested GitHub metadata:

- **Description:** Browser chess platform with a custom TypeScript engine, analysis board, PGN/FEN, and game review.
- **Topics:** `chess`, `chess-engine`, `chess-game`, `typescript`, `vite`, `web-worker`, `pgn`, `fen`, `chess-analysis`, `portfolio-project`

## License

MIT — see [LICENSE](./LICENSE).
