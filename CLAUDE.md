# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Keep Fit: a gym-beginner workout planner and tracker. The entire app is one file, `index.html` (inline CSS and JS, no framework, no build step, no backend, no network, no image files). `PLAN.md` is the product spec (v1/v2 marked [BUILT], v3 in section 8, including a 30-item acceptance checklist). Read it before changing features.

## Running and testing

- No build, lint or test tooling, and Node is not installed. Open `index.html` directly (`file://`).
- Verify in the browser pane: `mcp__Claude_Browser__navigate` to `file:///C:/Users/ASUS/Desktop/CCC_Class/Keep%20Fit/index.html`, then drive the UI and check with `javascript_tool`. All app functions are globals, so you can call `render()`, `seed()`, `weekInfo(...)`, `missingImages()` etc. directly.
- The preview blocks `localStorage`; the app is written to keep working for the session anyway (`save()` and load are try/catch). Persistence across reload can only be simulated there.
- To test date-dependent behaviour (missed days, week rollover), shim `Date` in the page so `new Date()` returns the day you want (the app only reads today via `new Date()` in `todayStr()`, `weekStart(new Date())`).
- The "Load demo data" button (Profile) seeds 4 weeks of history; handy for charts, the calendar and streak.

## Architecture (all in index.html)

Script order: data constants, state and date helpers, plan logic, log creation, UI render functions, boot (`render()` at the bottom). Rendering is full re-render: each tab function returns an HTML string and `render()` assigns it to `#app` (scroll position is restored). Handlers are inline `onclick="fn(...)"` globals, so new handlers must be global functions.

- **Data**: `EX` (exercise library, accessed through `exd(id)` which tolerates unknown ids), `IMG` (inline SVG pose drawings, `exImg(id)`), `TPL[level][sessionKey]` (session templates), `SPLIT` (d3, d4, daily: Mon–Sun arrays; an array entry means the session alternates by week), `GOALS` (lose/gain/strength).
- **Plan resolution**: `schedFor(date)` finds the active plan (`planAt`) and the day's session, then `tplFor(level,key,goal)` adjusts the template for the user's goal (rep ranges, extra sets, cardio finisher). `restFor(id)` adjusts rest times by goal. `eff(id)` applies per-exercise machine/easier swaps stored in `S.settings.swaps`.
- **State** `S` (localStorage key `keepfit.v1`): `profile`, `plans[]` (each `{level,split,start}`; the plan in force for a date is the latest with `start <= date`, so switching plans keeps history), `logs{'YYYY-MM-DD': {tpl,name,done,ex:[{id,base,range,sets:[{r,w,d}]}]}}`, `settings` (`theme` light/dark/auto, `unit`, `swaps`). Weights are always stored in kg and converted for display (`kgToDisp`/`dispToKg`).
- **Logs are snapshots**: `ensureLog`/`mkEntry` copy the exercises into the log when first opened (prefilled from the last session, with the +2.5 kg progression bump when every set hit the top of the range). Old logs therefore never change when templates change. **Never rename or remove an `EX` id**; logs, imports and swaps reference them. Unknown ids must still render.
- **Flexible weeks**: the weekly goal is the number of scheduled sessions; any done log in the week counts, on any day. `weekInfo` derives each day's status (done / missed / madeup / planned / today / rest); sessions done on unscheduled days cover the earliest missed days. `weekRemaining`, `switchBox` and `pickSession` let the user swap a day's session for a missed one (never after sets are logged). `streak()` and the Progress charts/calendar all derive from `weekInfo`/`allWeeks`.
- **Import/export/reset**: export wraps state as `{app:'keepfit',version:1,data:S}`; import validates logs/plans/profile shape before replacing, and runs `migrateSettings` (old `settings.dark` becomes `theme`). Reset requires typing RESET and keeps theme.

## Conventions worth knowing

- Keep it a single dependency-free file; images must stay inline SVG (every `EX` id needs an `IMG` entry; `missingImages()` should return `[]`).
- New user-visible text is built into template strings; pass any data-derived text through `esc()`.
- When adding a feature, update `PLAN.md` (spec and acceptance checklist) and re-check the "must not regress" list in its section 6.
