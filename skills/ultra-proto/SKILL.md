---
name: ultra-proto
description: Three high-effort subagents each build one all-in plain-HTML prototype of a UI piece, in the project's theme and app shell, behind a picker.
---

# Ultra Proto

Run the `prototype` skill with these overrides. Input: `/ultra-proto <piece> [x4|x5]`. No piece named → ask for one and stop.

1. **Recon.** Collect exact paths to the theme tokens (light and dark), font files and how they load, brand and copy docs, the current version of the piece, and realistic seed data. Then map the **shell**: the layout the piece is inserted into (sidebar, header, rails, mobile nav), what each region already owns (navigation, search, account, page actions), and every keyboard shortcut already bound. Done when every path exists and every shell region and shortcut is listed.
2. **Shell.** Write `.prototypes/<slug>/shell.html`: a static, faithful copy of the app layout at desktop and phone width, with the real nav items, its CSS inline, and one empty `<main data-slot>`. If the piece is itself part of the shell, that part becomes the slot. Done when it matches a screenshot of the real app side by side.
3. **Directions.** One per agent, each on a different axis, per the prototype skill.
4. **Brief.** Write `.prototypes/<slug>/BRIEF.md`: the piece and its job in one sentence, the journey to tap through, the recon paths, the shell's region owners and taken shortcuts, every direction, and the Rules below. Add `.prototypes/` to `.git/info/exclude` if Git doesn't already ignore it.
5. **Agents.** In one message, spawn one `Agent` per direction with `effort: "high"`. Each reads the brief and its paths, loads `frontend-design` and `mobile-native`, goes all in on its own direction, writes only `.prototypes/<slug>/<direction>.html`, and checks it headless at 390×844 and 1440×1000 with a clean console.
6. **Picker.** `.prototypes/<slug>/picker.html` from the `prototype` skill's `PICKER.md` verbatim, loading each file in an iframe.
7. **Hand off.** Flip through every variant at both sizes and fix any that break, then run the Rules as a checklist on each. Done when every variant passes every rule. Then give the prototype skill's table and the picker's absolute path, and stop.

## Rules

- **One self-contained HTML file**: inline CSS and JS. External loads are fonts only.
- **The theme and shell are fixed; the slot is free.** Copy the project's tokens, exact fonts, colour meanings and copy voice, and paste `shell.html` verbatim. Design anything inside the slot.
- **One home.** The piece adds nothing the shell already owns: no second nav, search, account menu or title bar. New shortcuts avoid every taken key.
- **Obvious to a first-timer.** Someone with no feel for software finds and understands every action unaided. Each action the person needs sits visible on screen with a plain-word label (icon plus word), never behind hover, long-press, swipe, a shortcut alone or an unlabelled `⋯` menu, and the next step is always in view.
- **Deference.** Use the product's own nouns and plausible values from its seed data. The prototype proposes layout and never invents domain facts.
- **Container ladder.** Inline first; then popover (one small value), sheet (reference read alongside), modal (a short errand that blocks on purpose). A setting is never a modal.
- **Prune.** Every element is the subject, a value or an action. Cut text that restates a label; one element is the loudest.
- Light and dark from the project's tokens.
- The `mobile-native` baseline, applied in full.
