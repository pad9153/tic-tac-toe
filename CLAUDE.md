# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A vanilla HTML/CSS/JS browser game — no build tools, no dependencies, no server required. Open `tictactoe.html` directly in a browser to run it.

## Running the Game

```bash
open tictactoe.html
```

## Architecture

Everything lives in a single file (`tictactoe.html`) with three co-located sections:

- **CSS** (`<style>`) — dark-themed layout using CSS Grid for the 3×3 board. Color palette: `#e94560` (X/red), `#a8dadc` (O/blue), `#1a1a2e` (background), `#16213e` (cells).
- **HTML** (`<body>`) — static markup; 9 `.cell` divs identified by `data-i` attributes (0–8).
- **JS** (`<script>`) — pure vanilla JS. Key pieces:
  - `WINS`: hardcoded array of the 8 winning index combinations
  - `board[]`: flat 9-element array mirroring the DOM cells
  - `init()`: resets board state and DOM without clearing `scores`
  - `checkWinner()`: iterates `WINS`; returns `{ winner, line }` on win, `{ winner: null }` on full board, or `null` if game still active
  - Score state (`scores.X`, `scores.O`, `scores.T`) persists across games within the same page session

## Git Workflow

**Commit and push to GitHub after every meaningful unit of work** — feature additions, bug fixes, refactors, and file additions all warrant their own commit. Never leave significant work uncommitted. This ensures the repository on `pad9153/tic-tac-toe` always reflects the latest working state and any point in history can be restored.

Commit message conventions:
- Use the imperative mood: "Add AI opponent" not "Added AI opponent"
- First line is a short summary (≤72 chars); add a blank line + detail if needed
- Be specific: "Fix win detection for diagonal moves" not "Fix bug"

```bash
git add <files>
git commit -m "short imperative summary"
git push
```
