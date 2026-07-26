# CLAUDE.md

This file guides AI assistants (Claude Code and others) working in this repository.

## Project Overview

**RM Copilot — OPC Demo** is a self-contained, single-page demo that simulates an AI copilot for a bank relationship manager (RM). It shows five simulated "agents" (Diligence, Drafting, Service, Compliance, Pipeline) running against a fictional client file, with typewriter-style output, a human-in-the-loop approval step, and an animated time-comparison banner ("Traditional RM vs RM + AI Copilot").

All data is **fictional and simulated** — there is no backend, no API calls, and no real client information. The footer and the "DEMO · SIMULATED DATA" badge make this explicit; keep them intact.

## Repository Structure

```
rm-copilot-demo/
└── index.html   # The entire application: HTML + CSS + JS in one file
```

That's it. There is intentionally **no build system, no package.json, no dependencies, and no framework**. Everything lives in `index.html`:

- **Lines ~7–134** — `<style>` block: all CSS, organized with `/* ── section ── */` comment banners
- **Lines ~136–200** — Static markup: header/scoreboard, time-comparison banner, client dossier sidebar, empty `.agents` grid (populated by JS), footer
- **Lines ~202–418** — `<script>` block: the `AGENTS` data array, card rendering, the `runAgent` typewriter engine, orchestration ("Run all 5 agents"), and the time-comparison animation

## Development Workflow

- **Run it**: open `index.html` directly in a browser, or serve it with `python3 -m http.server` and browse to it. No install or build step.
- **Test it**: manual only — there is no test suite. After changes, verify in a browser:
  1. Each individual "Run agent" button types out its output and flips the card to "done"
  2. "▶ Run all 5 agents" staggers all cards, shows the time-comparison banner, and ends with "✓ All agents complete"
  3. The Drafting Agent shows the gold "Awaiting RM approval" button after finishing, and clicking it flips to "✓ Approved"
  4. The scoreboard (tasks done / RM time saved) increments correctly
  5. "Reset demo" reloads the page
- **Reduced motion**: the code honors `prefers-reduced-motion` (instant text, no pulsing, static bars). Preserve this in any change that adds animation.

## Key Conventions

### Keep it single-file and dependency-free
Do not introduce external scripts, stylesheets, fonts, frameworks, or a build step. The demo must work when the file is opened from disk. Inline everything.

### Design tokens live in `:root`
All colors are CSS custom properties (`--navy`, `--teal`, `--gold`, `--ice`, `--muted`, `--ok`, `--warn`, `--line`, …). Use these variables instead of hard-coding colors. Semantics:
- **Teal** = agents executing / AI activity
- **Gold** = human decision required (human-in-the-loop)
- **Green (`--ok`)** = success, **`--warn`** = flags/warnings

### Agents are data, not markup
Agent cards are generated from the `AGENTS` array in the script. Each entry has:

```js
{
  id: "dil",            // short id; card element gets id "ag-" + id
  icon: "🔍",           // emoji shown in the card header
  name: "...", role: "...", desc: "...",
  mins: 45,             // minutes of RM time "saved" — feeds the scoreboard
  hitl: true,           // optional: renders the gold approval button (Drafting Agent)
  out: [ [cls, text], … ] // typed output segments; cls ∈ "t" (plain) | "hl" | "ok" | "warn"
}
```

To add or change an agent, edit this array — do not hand-write card markup. Output segments use `\n` for line breaks and render in the monospace `.out` panel.

### Style and tone
- CSS uses the existing compact style with `/* ── name ── */` section banners; add new rules under the relevant banner.
- JS is vanilla ES6+ with no linter or formatter configured — match the existing terse style.
- Typography: `.serif` (Georgia) for headings/branding, `.mono` (Consolas) for agent output, Segoe UI for everything else.
- Copy is banking-flavored but fictional (fictional UEN, "Meridian Foods Pte Ltd", SGD amounts). Any new content must remain clearly fictional; never add real company names, real registry numbers, or real financial data.

### Layout
- Two-column grid (`295px` dossier + fluid agent grid), collapsing to one column below `880px`. Keep the demo responsive.
- Agent grid is `auto-fit, minmax(225px, 1fr)` — new cards slot in automatically.

## Git Conventions

- `main` is the default branch. Do feature work on a branch and push with `git push -u origin <branch>`.
- Commit messages: short, descriptive, imperative mood.
