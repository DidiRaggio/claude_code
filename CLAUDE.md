# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

Open any HTML file directly in a browser:
```
xdg-open shooter.html
xdg-open tictactoe.html
```

No build step, no dependencies, no server required — each game is a single self-contained HTML file.

## Git & GitHub Workflow

After every meaningful change: commit with a clean message and push.

```bash
git add <file>
git commit -m "short description of what changed"
git push
```

GitHub CLI is installed at `~/.local/bin/gh` (not on system PATH).
Remote: `https://github.com/DidiRaggio/claude_code` (branch: `master`).

## Architecture

Each game is a **single HTML file** with inline CSS and JS — no external assets, frameworks, or dependencies.

- `shooter.html` — Top-down shooter on an 800×600 canvas. Game state machine (`MENU / PLAYING / LEVEL_COMPLETE / GAME_OVER`), procedural audio via Web Audio API, tile-based map with `TILE = 40px`.
- `tictactoe.html` — Tic Tac Toe with inline CSS styling (dark theme, `#1a1a2e` background).
