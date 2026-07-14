---
type: reference
tags: [repo/HAL]
up: "[[Repos/HAL/planning/PLAN_MAIN|PLAN_MAIN]]"
---
# Phase 1 — Dashboard (projects + Claude interactions)

The first major phase: a Qt desktop app that opens to a **Home** dashboard, drills into a
**Project** page, and lets you drive **Sessions** ("terminal but prettier"). Tabs for Obsidian /
TODO / Workforce are present but inert (Phases 3–5); HAL's control panel is Phase 6.

Goal: **stop touching the terminal to talk to Claude on your active projects.**

---

## Locked decisions (from the kickoff interview, 2026-06-21)

| Area | Decision |
|------|----------|
| **UI toolkit** | PySide6 (Qt6) — official, LGPL. |
| **Session engine** | Drive the real `claude` CLI: `claude -p --output-format stream-json --verbose`, parse the JSON stream into bubbles. Skills/MCP/tools come for free. |
| **Turn model** | One `claude` process **per turn**, continued with `--resume <session_id>`. Each user message = one streamed turn, then the process exits. (Streaming-input single-process mode is a later optimization if needed.) |
| **Session store** | Claude Code's own transcripts (`~/.claude/projects/<enc>/<uuid>.jsonl`) are the source of truth **for now**. Wrap reads behind a `SessionStore` seam so a memory-server-backed store can replace it later. *Future:* (1) a mobile client, (2) transcripts mirrored into the memory server as ground truth. |
| **Phase 1 scope** | Fully interactive — type and stream replies from day one. |
| **Backend** | Self-contained. No server process. The Qt app reads local sources directly. HAL v2 orchestrator service is wired in at Phase 6. |
| **Permissions** | `--dangerously-skip-permissions` (single-user, tailnet posture). Review lands via git/PRs. |
| **Tool/thinking display** | Collapsible chips: assistant prose as bubbles; each tool call a compact, expandable chip; thinking behind a toggle. |
| **Usage bar** | 5-hour rolling Max-plan window. ⚠ No official API — derived from `~/.claude` usage data (ccusage-style token parse within the rolling window). Flagged for validation. |
| **Sessions Thinking** | Count of **any** Claude loop mid-turn across the desktop. Maintained by hooks writing a counter to the memory DB (see Cross-repo). |
| **Recaps / synopsis** | **Read** from the memory server — HAL does not spend usage generating them. Project synopsis = `project.summary`; session recap = session row. Shows a placeholder where memory is empty (it is empty today). |
| **Session names** | Auto-titled from the first user prompt, editable. |
| **Shipping** | PyInstaller one-file `.exe` with the HAL icon. Dev runs from source; the exe is the Phase 1 exit deliverable. |

---

## Architecture

Single PySide6 process, no server. All data read locally:

```
┌─ HAL 333 (PySide6) ───────────────────────────────────────────┐
│  Home ── Project ── Session   (QStackedWidget navigation)      │
└───────────────────────────────────────────────────────────────┘
        │ reads                          │ spawns (per turn)
        ▼                                ▼
  data sources:                    claude CLI
   • memory.db (SQLite, direct read)   claude -p --resume <id>
       projects, summaries, threads,     --output-format stream-json
       sessions-thinking counter         --dangerously-skip-permissions
   • ~/.claude/projects/<enc>/*.jsonl  → stdout JSON stream → bubbles
       session transcripts             (QProcess, async)
   • git (last commit, remote url)
   • TODO.md (tile todo list)
   • ~/.claude usage data (usage bar)
```

**Key seam:** read the memory **SQLite DB directly** (`~/.claude/memory-shared/memory.db`) rather than
running an MCP client inside the GUI. The MCP is for Claude sessions; the GUI is just another reader of
the same DB. One read-only `memory.py` module behind which the source can later become an HTTP call to
the memory server (mobile-ready).

**Transcript path map:** `enc = re.sub(r'[^A-Za-z0-9]', '-', repo_path)`; sessions for a project are the
top-level `*.jsonl` files in `~/.claude/projects/<enc>/` (ignore `subagents/`, `tool-results/`).

### Proposed layout (thin, grows as needed)
```
src/hal333/
  __main__.py        # entry; PyInstaller target
  app.py             # QApplication, window, navigation stack, theme
  data/
    memory.py        # read-only memory.db access (projects, summaries, threads, thinking-count)
    transcripts.py   # list + parse session JSONL → message objects
    git.py           # last commit, remote url
    usage.py         # 5h rolling usage derivation  (ponytail: validate metric)
  session/
    runner.py        # QProcess wrapper: spawn claude per turn, emit stream events
  ui/
    home.py project.py session.py
    widgets/  (tile, bubble, chip, usage_bar, header, footer)
  config.toml        # Notion TODO url, editor/terminal cmds, paths
```

---

## Screen build

### Home (`ui/home.py`)
- **Header:** HAL logo (top-left) · tabs `Home | Obsidian | TODO | Workforce` (only Home live) · `< >` pager · top-right shortcuts → Claude Desktop, VSCode, Notion(→TODO page).
- **Search:** a box above the tiles searches all projects by name/slug (QCompleter, contains-match); Enter or pick-from-dropdown jumps straight to that Project page.
- **Body:** 3 project tiles/page, ordered by memory `last_touched`. Tile = name · repo-slug · last commit message · todo list. Whole tile clickable → Project page.
- **Footer:** usage bar (bottom-left) · `Sessions Thinking: X`.
- Tile todo source: project's `TODO.md` verbatim if present, else open threads from memory.

### Project page (`ui/project.py`)
- Title + shortcuts: Open in **VSCode** (`code <path>`), **GitHub** (remote url in browser), **Terminal** (wt/powershell at cwd).
- **Synopsis** panel = memory `project.summary` (placeholder if empty).
- **Sessions** list (each row: auto-title + recap) + **`+`** new session button.

### Session view (`ui/session.py`) — "terminal but prettier"
- Header: session name (editable) + the same project shortcuts.
- Transcript as iMessage-style bubbles (user vs assistant). Tool calls = collapsible chips; thinking toggle.
- Input box at bottom; **Enter** sends, **Shift+Enter** newline.
- Send → `session/runner.py` spawns `claude` for the turn, streams stdout JSON into new/updated bubbles; capture `session_id` from the init event on a brand-new session.
- *Wants (not needs):* markdown render (Qt `setMarkdown` — nearly free) and font switching.

---

## Cross-cutting

- **Config** (`config.toml`): Notion TODO page URL (notion:// deep link, web fallback), editor cmd, terminal cmd. Only values that actually vary.
- **Theme:** dark, HAL aesthetic per `planning/concept/` mockups; reuse `Workforce/services/hal/ui/icons/icon.svg`.
- **Packaging:** PyInstaller one-file, `.ico` derived from the SVG. Spec written once the app boots.

## Cross-repo dependency (workforce)
- **Sessions-Thinking hook:** end-of-loop (`Stop`) decrement + turn-start increment, writing a counter
  to `memory.db`. Lives in workforce/global Claude settings, not this repo. Same hook is the natural
  place to later write session **recaps** to memory (which then feed the synopsis/recap panels).

## Deferred / open
- Validate the 5h usage derivation against reality before trusting the bar.
- Streaming-input single-process session mode (only if per-turn spawn feels slow).
- Memory-server-backed SessionStore + mobile client (future; seam is in place).
- In-app permission prompts (currently skipped).

---

## Run / build
- **Dev:** `run.bat` (or `PYTHONPATH=src .venv/Scripts/python -m hal333`). Deps: `requirements.txt` (PySide6). Smoke: `python -m hal333 --smoke` under `QT_QPA_PLATFORM=offscreen`.
- **Ship:** `build-exe.ps1` → `dist/HAL333.exe` (PyInstaller one-file, windowed, HAL icon). Two gotchas baked into the script: (1) the frozen entry is `entry.py` (absolute import) because the package `__main__.py` uses relative imports; (2) the conda Python needs `sqlite3.dll` from `<base>\Library\bin` bundled via `--add-binary` (PyInstaller ships `_sqlite3.pyd` but misses the DLL).
- **Config:** `config.toml` at repo root (Notion URL, editor/terminal commands, usage cap, font).

## Built (vs. plan)
- Code consolidated for laziness: `data.py` holds memory/transcripts/git/usage/config (one module, not a `data/` package); `actions.py` = external-app launchers; `runner.py` = QProcess driver; `widgets.py` = shared UI; `ui_home/ui_project/ui_session.py` = screens; `app.py` = window; `__main__.py` = entry.
- Sessions-Thinking reads `COUNT(*) FROM thinking_sessions` — the table already exists; the workforce hook fills it.
- Recaps read `sessions.summary` (empty today → "no recap yet"); synopsis reads `project.summary`.
- Session titles use Claude's own `aiTitle` line (free), editable in the view (not persisted yet).

### Post-build fixes (first run feedback)
- **~5s UI freeze on click/page-switch** was `last_commit`'s `git` subprocess (5s timeout) re-shelled for every tile on every Home refresh; when a repo's git stalled it blocked the UI thread. Now `_git` is `lru_cache`d per session and the timeout is 2s — navigation/pager after first paint is instant. (Pager was never broken — the freeze just made it feel dead.)
- **Bubbles widened** to ~90% of the window (dropped the 560px cap); the thin gutter still shows who's talking.
- **Project search** added on Home (see Search above).
- **Window/session wouldn't resize smaller.** Two Qt min-width pins: (1) the Home `Tile`s were `Expanding`, so their content (long commit subjects / repo slugs) set the window's *minimum* width — floored the whole app at ~1371px; (2) inside the session scroll, long bubbles and tool-chip headers pinned the inner widget wider than the viewport → a horizontal scrollbar instead of re-wrapping. Fix: give those widgets a horizontal `Ignored` size policy (tiles keep a 220px readable floor) so content shrinks/wraps to whatever width it's given. Window now resizes down to ~956px (header-bound) and session bubbles reflow at every width — no horizontal scrollbar.

## Checklist
- [x] Project skeleton: PySide6 app, window, dark theme, navigation stack
- [x] `data.py` — projects, summaries, threads, thinking-count from memory.db
- [x] transcripts — map project→sessions, parse JSONL to messages
- [x] git — last commit + GitHub url (memory `repo_url` else `git remote`)
- [x] Home: header + tiles + footer; pager; top-right + tile shortcuts
- [x] Project page: synopsis + sessions list + shortcuts + new-session button
- [x] `runner.py` — QProcess per-turn `claude` driver (stream-json) — **validated live (PONG)**
- [x] Session view: bubbles, tool chips, input box, live streaming
- [x] usage bar — 5h rolling (⚠ cap is a guess — calibrate, thread #15)
- [x] Sessions-Thinking wiring (reads counter); workforce owns the hook (separate repo)
- [x] Markdown render (Qt `MarkdownText`) + font switch ("Aa" button)
- [x] PyInstaller one-file exe with HAL icon (`build-exe.ps1`)

### Deferred (small)
- Session rename persistence (editable in-memory only today).
- Token-level streaming (`--include-partial-messages`); currently whole-message.
- Calibrate the usage cap; in-app permission prompts.

## Related
- [[Repos/HAL/planning/PLAN_MAIN|PLAN_MAIN]]
- [[Repos/HAL/planning/TODO|TODO]]
- [[Repos/HAL/planning/FUTURE|FUTURE]]
