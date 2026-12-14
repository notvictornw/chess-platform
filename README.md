# ♟️ Chess

<p align="center">
  <strong>A complete chess platform in your browser.</strong><br/>
  Play, analyze, review games, and explore positions — powered by a custom TypeScript engine.
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white&style=flat-square" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white&style=flat-square" />
  <img alt="Vitest" src="https://img.shields.io/badge/Tests-Vitest-6E9F18?logo=vitest&logoColor=white&style=flat-square" />
  <img alt="Engine" src="https://img.shields.io/badge/Engine-Web%20Worker-F97316?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" />
</p>

<p align="center">
  <a href="https://notvictornw.github.io/chess-platform/"><strong>🌐 Live Demo</strong></a> •
  <a href="#-features">Features</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-engine">Engine</a> •
  <a href="#-deploy">Deploy</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-author">Author</a>
</p>

---

## ✨ Overview

**Chess** (`chess-platform`) is a full-featured chess web app built from scratch in TypeScript.

It includes a custom chess engine (no Stockfish, no external chess libraries), a playable UI, analysis tools, PGN/FEN support, clocks, and game review — all running **100% client-side** in the browser.

> ⚡ The engine runs inside a Web Worker, so the UI stays responsive while it thinks.

## 🎯 Features

### 🎮 Play
- 🧠 **Human vs Engine** — 10 difficulty levels (from fast to deep)
- 🤖 **Engine vs Engine** — watch the computer play itself
- ⏱️ **Time controls** — Bullet, Blitz, Rapid, Classical (with increment)
- 🎛️ **Game controls** — New game, flip board, take back, resign, draw, rematch
- 🔊 **Move sounds** — synthesized in-browser (no audio files)

### 🔎 Analysis
- 📋 **Analysis board** — freely explore any position
- 📊 **Live evaluation** — eval bar, centipawn/mate score, depth, nodes, NPS
- 🧵 **MultiPV** — see up to 5 best lines
- ➡️ **Best-move arrow** on the board
- 📈 **Evaluation graph** across the game
- 📚 **Opening detection** (ECO/book names)
- ⏮️⏭️ **Move navigation** with full variation support

### 📝 Review & Formats
- 🧪 **Game review** — accuracy and ACPL estimates
- 🏷️ **Move classification** — inaccuracies, mistakes, blunders, and strong moves
- 📄 **PGN import/export** — copy or download games (with variations/comments)
- ♟️ **FEN load/copy** — work with any position instantly
- 🧾 **Position details** — side to move, castling rights, en passant, clocks

### 🎨 Experience
- 🌗 **Themes** — Dark / Light / System
- 🪵 **Board themes** — Walnut, Slate, Forest, Ivory, Ocean, Rose
- ⚙️ **Customizable UI** — coordinates, legal-move hints, highlights, animations, arrows
- 📱 **Responsive** — works on desktop and mobile
- 💾 **Local persistence** — settings and last session saved in your browser

## 🚀 Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) **20+**
- [pnpm](https://pnpm.io/)

### Run locally

```bash
pnpm install
pnpm dev
```

Open `http://localhost:5173`.

## 📜 Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start the Vite development server |
| `pnpm build` | Type-check and build for production (`dist/`) |
| `pnpm preview` | Preview the production build locally |
| `pnpm test` | Run the test suite (Vitest) |
| `pnpm test:watch` | Run tests in watch mode |
| `pnpm perft` | Run perft correctness checks |
| `pnpm bench 10` | Run a fixed-depth engine benchmark |
| `pnpm deploy` | Build and deploy with Wrangler (Cloudflare config) |

## 🧠 Engine

The engine is written from scratch in TypeScript and runs in a Web Worker.

```mermaid
flowchart LR
  UI[UI / Board] <-->|messages| W[Web Worker]
  W --> S[Search]
  S --> M[Move Generation]
  S --> E[Evaluation]
  S --> TT[Transposition Table]
  M --> B[0x88 Board]
  E --> B
```

| Component | Details |
|---|---|
| **Board** | 0x88 representation + piece lists |
| **Move generation** | Pseudo-legal generation + legality filtering, castling, en passant, promotions |
| **Search** | Iterative deepening, alpha-beta, PVS, transposition table, aspiration windows, null-move pruning, LMR/LMP, killer/history heuristics, quiescence search, SEE |
| **Evaluation** | Tapered PeSTO-style piece-square tables, material, mobility, king safety, pawn structure, bishop pair, rook/file bonuses |
| **Protocol** | Web Worker messages for search / stop / eval and live info updates |
| **Correctness** | Perft tests + unit tests for notation, PGN, and search behavior |

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `←` / `→` | Previous / next move |
| `↑` / `↓` | Jump to start / end |
| `Space` | Toggle analysis |
| `F` | Flip board |
| `N` | New game dialog |
| `Ctrl/Cmd + Z` | Take back move |

## ☁️ Deploy

This project is a static Vite app. The production build outputs to `dist/`.

```bash
pnpm install
pnpm build
```

### Hosting options

| Platform | Build command | Output directory |
|---|---|---|
| **GitHub Pages** | `pnpm build` | `dist` |
| **Cloudflare Pages** | `pnpm build` | `dist` |
| **Vercel** | `pnpm build` | `dist` |
| **Netlify** | `pnpm build` | `dist` |

> **GitHub Pages (this repo):** a workflow is included at `.github/workflows/deploy-pages.yml`. Push to `main` (or run it manually) and GitHub Pages will publish `dist/` automatically.

It also works on any static hosting provider (Render, Firebase Hosting, GitLab Pages, Azure Static Web Apps, AWS S3 + CloudFront, DigitalOcean App Platform, etc.).

> A `wrangler.jsonc` config is included for Cloudflare Workers/Assets deployment (`pnpm deploy`).

## 🗂️ Project Structure

```text
.
├── public/                 # Static assets / headers
├── src/
│   ├── engine/             # Board, move gen, search, eval, TT, PGN/FEN, worker
│   ├── ui/                 # App, board UI, clocks, sounds, storage, views
│   ├── test/               # Perft, notation, PGN, search tests + bench
│   ├── main.ts             # Entry point
│   └── styles.css          # Global styles
├── index.html
├── package.json
├── vite.config.ts
├── wrangler.jsonc
└── LICENSE
```

## ✅ Quality Checks

```bash
pnpm test
pnpm build
pnpm perft
```

## 🛠️ Tech Stack

- **Language:** TypeScript (strict)
- **Build:** Vite
- **Tests:** Vitest
- **Runtime:** Browser + Web Worker
- **Deploy:** Static hosting (Cloudflare config included)

## 👤 Author

Made by **[notvictornw](https://github.com/notvictornw)**.

## 📄 License

This project is licensed under the **MIT License**.  
See the [LICENSE](./LICENSE) file for details.
