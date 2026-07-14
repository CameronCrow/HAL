---
type: reference
tags: [repo/HAL]
up: "[[HAL]]"
---
# Planning

The planning/ directory is intended for keeping track of project stages and the current state of the project. For each major stage or phase, create a PHASE_*.md in this directory that contains a detailed plan with notes and a checklist. PLAN_MAIN.md should contain references to those markdown files and brief summaries of what they contain. 

# Goal/Vision
We are building an AI/Agent OS. It is going to be a desktop application (NOT A WEB APP) with a UI built with Qt. This is the next evolution of HAL--"HAL 333". 

This app should essentially eliminate the need to interact with Claude via my terminal. So, the app will act half as a dashboard for my projects and Claude interactions, and half as a main control panel for HAL. 

For the first major phase, we will implement the dashboard for projects and claude interactions. The app will open to the home screen, which displays my 3 most recent projects as tiles. Each tile has the project name, the repo slug as it appears in our memory mcp, the last commit message, and the todo list (very similar to reorient lite). The top of the screen has 4 tabs: Home, Obsidian, TODO, Workforce. Obsidian and TODO will be phases 3 and 4. Workforce will be phase 5. HAL's control panel will be phase 6. There are prev/next page buttons denoted by "< >". In the top right are shortcuts to open Claude Desktop, VSCode, and Notion (opens to my TODO page in Notion app (or Notion web is Notion app is not available)). The HAL logo is in the top left corner (the workforce repo added this logo to the mobile app, if you need to check there for reference). There is a usage bar in the bottom left that shows my Claude plan current session usage. To the right of that is "Sessions Thinking: X". We will need to add hooks for the end of agent loops that updates this number, which should be implemented to be stored on the memory server. This hook may need to be made in the workforce directory. 

Clicking on a project tile opens to that project's page, which has a synopsis (think: a cleaned up output of the /reorient skill) and shows all the sessions associated with this project, as well as a button to create a new session. There are shortcuts to open the project in VSCode, Github, and Terminal. 

Clicking on a session opens the session view. I'm calling this "Terminal but prettier". It shows the user and assistant messages as text messages with a color scheme similar to IOS messages with a text box at the bottom for the user to type in. If possible, I want the text to be rendered as markdown. I also want to be able to change the font. NOTE: these 2 features are wants not needs. 

/planning/concept contains mock-ups of the home, project, and session pages. These should be used for inspiration for the UI layout.

Interview me to get a better sense of what I want the app to look like, feel like, ship like, and what it should be able to do and how it does it.

## Phases

1. **Dashboard** — Home / Project / Session screens; drive Claude without the terminal. → `PHASE_1.md`
2. *(reserved)*
3. **Obsidian** tab
4. **TODO** tab
5. **Workforce** tab
6. **HAL control panel** — wire in the HAL v2 orchestrator backend.

## Current State

**2026-06-21 — Phase 1 built.** Full dashboard implemented under `src/hal333/` (PySide6). Home
(project tiles from memory, last commit, todo), Project page (synopsis + sessions + VSCode/GitHub/
Terminal shortcuts), and the Session view ("terminal but prettier" — iMessage bubbles, collapsible
tool chips, markdown, font switch) all render against **real local data**. Sessions drive the real
`claude` CLI via `--output-format stream-json` (one process per turn, `--resume`,
`--dangerously-skip-permissions`) — **validated live end-to-end**. Usage bar = 5h rolling (cap is a
guess, to calibrate); "Sessions Thinking" reads `thinking_sessions` (workforce owns the hook). Ships
as `dist/HAL333.exe` via `build-exe.ps1`. Run with `run.bat`. Whole Phase 1 checklist is done.

**Next:** calibrate the usage cap; confirm the workforce thinking-hook writes the counter live; then
Phase 3 (Obsidian tab). *Update this section whenever a `PHASE_1.md` checklist item or major change lands.*

## Related
- [[HAL]]
- [[Repos/HAL/planning/PHASE_1|PHASE_1]]
- [[Repos/HAL/planning/TODO|TODO]]
- [[Repos/HAL/planning/FUTURE|FUTURE]]