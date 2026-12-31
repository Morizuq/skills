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
3. If asked to redesign, polish, "unslop" or make it premium: `styles/calm.md`, in the project's light or dark theme, keeping its brand accent.
4. New project: `styles/calm.md`. Don't ask.
5. Otherwise (small changes) keep the existing look and apply the core rules.

Styles: `styles/calm.md`, `styles/futuristic.md`, `styles/editorial.md`.
Where a style conflicts with a core rule, the core rule wins. The user's request wins over both.

## Then load
- Canvas app, design tool or editor: `patterns/editor.md`
- Web project: `platforms/web.md`
- Mobile app (Flutter, React Native, Android): `platforms/mobile.md`
- Filtering, search or catalogue browsing: `patterns/filtering.md`
- Landing page, hero, lookbook or featured product: `patterns/showcase.md`
- Illustration, hero graphic or empty-state art: `patterns/illustration.md`

## Core rules
- Simple and functional first. Every element helps the person read or act.
- Build hierarchy with type size, weight and spacing before adding containers.
- One primary action per view.
- Items at the same level share one colour, icon size and weight. Only the active item differs.
- No heavy bold borders. No card inside a card, no box inside a pill.
- No divider lines between navigation groups.
- Readable by older and less technical users: body text at least 16px, secondary text at least 14px with 4.5:1 contrast.
- Touch targets at least 44px (platform files may require more).
- Never rely on colour alone to show state. Current, completed and upcoming must look different.
- Plain labels that say what happens. No filler or marketing copy in the interface.
- Clean user-entered text for display (e.g. strip stray `*` from product titles) without altering stored data.

## Colour
In every style: two quiet colours carry the layout (background and text), and one loud colour marks what matters. Status colours are used only for status.

## Composition
Apply to every view, in every style.
- Before laying out, rank the content: one focal point, then supporting information, then details.
- The focal point is visibly dominant through size and space: an image, a headline, a key number or the current task.
- When an image is the subject, give it the most room. Crop around the subject without cutting it off, and don't surround it with competing text or badges.
- Use at most three text levels, clearly different in size or weight. Scale up the headline, not everything.
- Highlight one thing per group (price, status or action). If everything is highlighted, nothing is.
- Align to a shared grid. Keep related items close and separate groups with more space.
- Cut or move secondary text before shrinking it.
- Keep text off busy image areas. If it must sit on an image, keep 4.5:1 contrast.
- Test: at a glance, or blurred, the focal point is still the first thing seen.

## States
Cover every state the screen can reach: default, hover, focus, pressed, selected, disabled, loading, empty, error, success.

## Before you finish
- State the style used and the skill files read.
- Look at the screen at 360 wide and at the largest size it targets. If you can't render it, say so.
- Check: text centred in badges and buttons, nothing clipped or overlapping, long names and large amounts still fit.
- Confirm no behaviour changed.