# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
Single-file HTML5 Tic Tac Toe game. No build step, no package manager, no external dependencies.

Open `tictactoe.html` directly in a browser to run it.

## Git Workflow
Commit changes to GitHub regularly as work progresses — don't batch everything into one final commit. Each commit should be small and focused with a clear, descriptive message so the project history is always in a recoverable state.

## Architecture
Everything lives in `tictactoe.html`:
- **CSS** (inline `<style>`) — dark theme, grid layout, animations
- **Game logic** (inline `<script>`) — board state, win detection, score tracking
- **AI opponent** — rule-based: win > block > center > corner > any open cell
