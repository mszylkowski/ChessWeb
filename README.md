# ♟️ ChessWeb

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Stockfish_15-WASM-202124?style=for-the-badge" alt="Stockfish 15 WASM">
  <img src="https://img.shields.io/badge/Chessground-UI-FBBC04?style=for-the-badge" alt="Chessground">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"></a>
</p>

**ChessWeb** is a browser-based **chess opening explorer** powered by **[Stockfish 15 WASM](https://github.com/lichess-org/stockfish.wasm)** running locally in a Web Worker. Study lines, draw tactical arrows on the board, traverse the move tree with your scroll wheel, and read live opening theory fetched automatically from Wikibooks.

![ChessWeb Interface Screenshot](imgs/screenshot.png)

## Features

- **Local Stockfish 15 WASM Engine:** Real-time position evaluation running in the browser via `StockfishWorker.ts`.
- **Interactive Move Tree:** Scroll the mouse wheel to navigate variations and branches (`GameTree.tsx`).
- **Opening Theory Panel:** Automatically fetches matching opening explanations via the Wikibooks/Wikipedia API (`Wikibooks.ts`).
- **Chessground Board & Tatiana Pieces:** Responsive board with right-click arrow drawing and Lichess's Tatiana SVG piece set.

## Quickstart

```bash
npm install
npm run dev
```

Build for production with:

```bash
npm run build
```

## Tech Stack

- **TypeScript** + **Webpack 5** + **Less**
- **Stockfish 15 WASM** (`stockfish`)
- **Chessground** + **chess.js**
- **Tatiana** chess piece set
