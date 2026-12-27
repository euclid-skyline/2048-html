# 2048 HTML

A browser-based implementation of the 2048 puzzle game, built with TypeScript
and the HTML Canvas API. Move the tiles, merge equal values, and try to create a
tile worth 2048.

## Features

- 4 x 4 game board rendered with HTML Canvas
- Score tracking
- Random `2` and `4` tiles after valid moves
- Single-move undo
- New game button
- Win and game-over detection
- Option to continue playing after reaching 2048

## Getting Started

### Prerequisites

Install [Node.js](https://nodejs.org/), which includes `npm`.

Then install the project dependencies, including the TypeScript 7.1 compiler
declared in `package.json`:

```sh
npm install
```

To add or update TypeScript 7.1 explicitly, use:

```sh
npm install --save-dev typescript@^7.1.2
```

### Build

From the project root, compile the TypeScript source:

```sh
npm run build
```

This creates `out/main.js` and its source map.

### Run

Open `index.html` in a web browser, or serve the project root with a local web
server. For example, if Python is installed:

```sh
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Controls

| Direction / Action | Keys |
| --- | --- |
| Left | `Left Arrow` or `A` |
| Right | `Right Arrow` or `S` |
| Up | `Up Arrow` or `W` |
| Down | `Down Arrow` or `Z` |
| Undo the previous move | `U` |

Use **Start New Game** to reset the board and score.

## Project Structure

```text
.
|-- index.html       # Page shell, score display, and new-game button
|-- src/
|   `-- main.ts      # Game state, movement, merging, rendering, and controls
|-- tsconfig.json    # TypeScript compiler configuration
|-- package.json     # Build script and TypeScript dependency
`-- out/             # Generated JavaScript (created by `tsc`)
```

## How to Play

Each move slides every tile in the selected direction. Adjacent tiles with the
same value merge into one tile with twice the value, and the merged value is
added to the score. A new `2` or `4` tile appears after each successful move.
The game ends when the board is full and no adjacent tiles can be merged.

## Development

After changing `src/main.ts`, run the compiler again:

```sh
npm run build
```

The project uses TypeScript 7.1. The compiler configuration uses strict type
checking, targets ES6, emits CommonJS, and writes generated files to `out/`.
