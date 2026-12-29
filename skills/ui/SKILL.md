---
name: ui
description: Morizuq's UI rules for building or reshaping any interface (web or mobile). Use for every task that changes how something looks or is laid out, including new screens, redesigns, components, states, themes and responsive fixes, even if the user doesn't say "UI".
---

# UI

## Scope
Visuals, layout, interface copy and interaction states only. Don't change data fetching, business logic, routes, APIs or architecture. If a design needs one of those, say what is needed and stop at the UI.

## Choose a style (exactly one)
1. Use the style the user names.
2. Else use the one set in the project's AGENTS.md.
3. Else keep the project's existing look and apply only the core rules.
4. New project: `styles/calm.md`. Don't ask.

Styles: `styles/calm.md`, `styles/futuristic.md`.
Where a style conflicts with a core rule, the core rule wins. The user's request wins over both.

## Then load
- Web project: `platforms/web.md`
- Filtering, search or catalogue browsing: `patterns/filtering.md`

## Core rules
- Simple and functional first. Every element helps the person read or act.
- Build hierarchy with type size, weight and spacing before adding containers.
- One primary action per view.
- No heavy bold borders. No card inside a card, no box inside a pill.
- No divider lines between navigation groups.
- Readable by older and less technical users: body text at least 16px, secondary text at least 14px with 4.5:1 contrast.
- Touch targets at least 44px.
- Never rely on colour alone to show state. Current, completed and upcoming must look different.
- Plain labels that say what happens. No filler or marketing copy in the interface.
- Clean user-entered text for display (e.g. strip stray `*` from product titles) without altering stored data.

## States
Cover every state the screen can reach: default, hover, focus, pressed, selected, disabled, loading, empty, error, success.

## Before you finish
- Look at the screen at 360px and desktop width. If you can't render it, say so.
- Check: text centred in badges and buttons, nothing clipped or overlapping, long names and large amounts still fit.
- Confirm no behaviour changed.
