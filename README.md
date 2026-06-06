# Watchtower Design Language — Handoff

This bundle is everything an AI coding assistant (Claude in VS Code / Claude Code) needs
to build any **…Watch** app — NetWatch, LogWatch, and future siblings — in the
Watchtower design language, consistently and without re-deriving the rules each time.

## What's in here

| File | What it is | What to do with it |
|---|---|---|
| **`CLAUDE.md`** | The agent-facing rulebook: principles, color & status system, type rules, tokens, component catalog, app-shell layout, signature-hue recipe, do/don'ts. | **Put it at the root of each app's repo.** Claude Code auto-loads a root `CLAUDE.md` into context on every session, so the agent follows the design language without being re-told. |
| **`watchtower.css`** | The source-of-truth stylesheet: all design tokens (color/type/space/radius/shadow/motion) + every shared component (`wt-*`) + the dark theme. | **Drop into the app and load it before any app-specific CSS.** Don't fork or duplicate it across apps — share one copy so updates propagate. |

## How to use it (per app)

1. Copy both files into the app repo. `CLAUDE.md` goes at the **repo root**;
   `watchtower.css` wherever you keep global styles.
2. Load the two family fonts (Hanken Grotesk + JetBrains Mono) — exact snippet is in
   `CLAUDE.md §1`.
3. Set `data-theme="light"` (or `"dark"`) on the root element.
4. Start prompting. Because `CLAUDE.md` is in the repo root, the agent already knows the
   principles, tokens, and components — your prompts can be about *features*
   ("add an incidents timeline to the monitor detail view"), not styling.

## A note on the design files

The existing HTML files in this project (`NetWatch.html`, `LogWatch.html`,
`Watchtower Hub.html`, and the `Watchtower Design Language.html` reference) are
**high-fidelity design references** — working prototypes that show the intended look and
behavior. They are not meant to be shipped verbatim. The task for any app is to
**recreate these patterns in that app's real environment** (React, Vue, SwiftUI,
native, etc.) using the tokens and components defined here. If a repo has no framework
yet, pick the most appropriate one and implement the language there.

Want the prototype HTML files included in this bundle as reference too? Say the word and
I'll add them.

## Keeping it in sync

`watchtower.css` is versioned at the top of the file (currently **v1.0**). When the
design language evolves, update that one file and the `CLAUDE.md` rules, then re-share
this bundle — every app consumes the same source of truth, so the family stays coherent.
