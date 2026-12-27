# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JS + HTML5 Canvas. No dependencies, no build, no lint, no tests. The README is in Spanish; UI text is Spanish too.

## Run

Open `index.html` directly, or serve statically: `python3 -m http.server 8000` and visit `http://localhost:8000`.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, `game.js` (all logic, ~300 lines, global script scope, `'use strict'`).

- `game.js` state lives in module-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, etc.), all reset in `init()`. Restart button calls `init()` again.
- Board is a `ROWS × COLS` matrix of `0` or a piece-type index 1–7. The same index selects the entry in `PIECES` and `COLORS` (index 0 is `null` in both), so adding/reordering pieces means keeping both arrays aligned.
- Piece lifecycle: `spawn()` promotes `next` to `current` and calls `endGame()` if it collides immediately. `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. Hard drop, soft drop and the gravity tick in `loop()` all end in `lockPiece()`.
- `loop()` runs on `requestAnimationFrame`, accumulating `dropAccum` against `dropInterval`. `endGame()` and pause both `cancelAnimationFrame(animId)`; unpausing restarts `loop` manually.
- Rotation (`tryRotate`) rotates clockwise only, with horizontal kicks `[0, -1, 1, -2, 2]`. No SRS, no floor kicks.
- Scoring: `LINE_SCORES[cleared] * level`; soft drop +1/cell, hard drop +2/cell. Level = `floor(lines / 10) + 1`; `dropInterval = max(100, 1000 - (level - 1) * 90)`.

## Gotchas

- Changing `COLS`, `ROWS` or `BLOCK` requires updating the `width`/`height` attributes of `<canvas id="board">` in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`). The next-piece canvas is a fixed 120×120 (4×4 cells of 30px, hardcoded in `drawNext`).
- Piece randomness is plain `Math.random()` per piece (no 7-bag).
- Keyboard handler matches `e.code` (physical keys), not `e.key`.
- Rotation only tries horizontal kicks, so a piece (e.g. the I) against the floor or ceiling may fail to rotate.
- `endGame()` cancels the animation frame, but `lockPiece()` still calls `spawn()` afterwards, so `drawNext()` runs even on game over.
