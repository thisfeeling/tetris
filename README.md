# Tetris (Vite Starter)

A beginner-friendly Vite + JavaScript starter project. The repository is named Tetris, but it contains the default Vite template as a lightweight scaffold that you can extend into a browser-based Tetris game.

## Prerequisites

- Node.js (>= 18 recommended)
- pnpm (recommended) — or use npm or yarn if you prefer

Install pnpm globally (recommended):

```bash
npm install -g pnpm@latest-10
```

## Getting started

Install dependencies:

```bash
pnpm install
```

Start the dev server:

```bash
pnpm run dev
```

Open the app in a browser using the link Vite prints (usually http://localhost:5173).

## Available scripts

- `pnpm run dev` — Start the Vite dev server with hot module replacement.
- `pnpm run build` — Create a production build in `dist/`.
- `pnpm run preview` — Serve the production build locally on a small static server.

## Project structure

```
.
├── index.html         # App HTML template
├── package.json       # Scripts and dependencies
├── public/            # Static assets
├── src/               # Source files
│   ├── main.js        # App entry point
│   ├── counter.js     # Small demo module used by the template
│   └── style.css      # Styling
└── README.md          # This file
```

## How to convert into a Tetris game

If you want to build a Tetris app from this scaffold, here are the typical steps:

1. Implement a `game` module that handles game state (grid, active piece, lock, line clears, scoring).
2. Add a renderer (Canvas or DOM) and draw the board and tetrominoes.
3. Add input handling for left/right movement, rotation, soft drop, hard drop, and pause.
4. Add sound effects, animations, and a scoring/levels system as needed.

## Contributing

Contributions are welcome! If you’d like to contribute:

1. Fork the repo and create a feature branch.
2. Add tests or update docs for the new feature.
3. Open a Pull Request with a clear description.

## License

This repository doesn’t include a license file yet. If you want to contribute a license to the project, consider MIT if you prefer a permissive license.

---

Happy building! If you’d like help designing the Tetris logic or Canvas rendering, feel free to open an issue and I’ll assist.
# Tetris (Vite Starter)

A simple Vite + JavaScript starter-inspired project that currently acts as a scaffold for a Tetris game.

This repository contains a Vite project (ES Module) with a small example app. It is intended as a lightweight starting point for building a Tetris game using modern tooling.

## Quick start

1. Install or update pnpm (recommended, v10.x+):

```bash
npm install -g pnpm@latest-10
```

2. Install dependencies:

```bash
pnpm install
```

3. Run the local development server:

```bash
pnpm run dev
```

---
Good luck!