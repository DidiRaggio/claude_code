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

**Claude must commit and push after every meaningful unit of work** — a new feature, a bug fix, a significant edit. Do not batch up multiple changes into one commit at the end.

```bash
git add <file>
git commit -m "short description of what changed"
git push
```

Commit message rules:
- Lowercase, imperative tense ("add enemy respawn", not "Added enemy respawn")
- Specific — describe what changed and why if non-obvious
- No generic messages like "update file" or "fix stuff"

GitHub CLI is installed at `~/.local/bin/gh` (not on system PATH).
Remote: `https://github.com/DidiRaggio/claude_code` (branch: `master`).

## Architecture

Each game is a **single HTML file** with inline CSS and JS — no external assets, frameworks, or dependencies.

- `shooter.html` — Top-down shooter on an 800×600 canvas. Game state machine (`MENU / PLAYING / LEVEL_COMPLETE / GAME_OVER`), procedural audio via Web Audio API, tile-based map with `TILE = 40px`.
- `tictactoe.html` — Tic Tac Toe with inline CSS styling (dark theme, `#1a1a2e` background).
