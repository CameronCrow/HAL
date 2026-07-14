---
type: reference
tags: [repo/HAL]
up: "[[Repos/HAL/docs/DOCS_MAIN|DOCS_MAIN]]"
---
# HAL 333 — User Manual

A desktop dashboard + control panel for your Claude projects. Half project dashboard, half a way to
talk to Claude without opening a terminal. Phase 1 covers the **Home → Project → Session** flow.

## Running it

- **From source:** double-click `run.bat` (needs the `.venv` with `pip install -r requirements.txt`).
- **As an app:** run `build-exe.ps1` once, then launch `dist\HAL333.exe`.

## Screens

**Home** — your projects, 3 tiles per page, newest first (by memory `last_touched`). Each tile shows
the name, the memory repo-slug, the last git commit, and the todo list (`TODO.md`, else open threads).
- Top tabs: **Home** is live; Obsidian / TODO / Workforce arrive in later phases.
- `<` `>` page through your projects.
- Top-right: open **Claude Desktop**, **VSCode**, or **Notion** (your TODO page).
- Bottom-left: **Usage** (your rolling 5-hour Claude usage) and **Sessions Thinking** (how many Claude
  loops are mid-turn anywhere right now).
- Click a tile to open the project.

**Project** — a synopsis (from memory; blank until something writes one), and the list of sessions for
this project. Buttons open it in **VSCode**, **GitHub**, or a **terminal**. Hit **`+`** to start a new
session.

**Session** ("terminal but prettier") — the conversation as iMessage-style bubbles. Tool calls and
thinking show as collapsible chips you can expand. Type at the bottom: **Enter** sends, **Shift+Enter**
adds a newline. **Aa** changes the font. Each message drives the real `claude` CLI in the project
folder and streams the reply back.

## Config

Edit `config.toml` (repo root): Notion TODO URL, editor/terminal commands, the usage-bar cap, and font.

## Known limits (Phase 1)

- The 5-hour usage cap is an estimate — the number is directional until calibrated.
- Renaming a session isn't saved across restarts yet.
- Sessions run with permissions skipped (single-user desktop) — review work via git/PRs.

## Related
- [[Repos/HAL/docs/DOCS_MAIN|DOCS_MAIN]]
- [[Repos/HAL/docs/notes/notes|notes]]
