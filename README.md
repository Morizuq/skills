# skills

My agent skills. One folder per concern.

| Skill | Covers |
|---|---|
| [ui](skills/ui/SKILL.md) | Look, layout, states and accessibility. UI only. |

## Install

All projects on this machine:

    npx skills add Morizuq/skills --skill ui -g

One project only (run from its root):

    npx skills add Morizuq/skills --skill ui

Check, update, remove:

    npx skills list -g
    npx skills update -g
    npx skills remove ui -g

## Use in an existing codebase

1. Create a branch: `git checkout -b ui-changes`
2. Start a new agent chat.
3. Prompt:

        Use the ui skill on the <screen name>. First tell me which skill files
        you read, then list what you'd change and why. Wait for my approval.
        UI changes only.

To set a project's style once, add this to its `AGENTS.md`:

    For UI work, use the `ui` skill. Style: calm.

## Styles

Name one in your prompt. Without a name, existing projects keep their look and new projects get calm.

| Style | Use for |
|---|---|
| calm | Apps, dashboards, forms, stores (default) |
| editorial | Landing pages, heroes, illustrations. Palettes: Warm, Cool, Fresh |
| futuristic | Dark, data-focused screens |

## Patterns and platforms

The agent loads these when the task needs them.

- `patterns/showcase.md`: large image, big headline, little text
- `patterns/illustration.md`: hero and empty-state art
- `patterns/filtering.md`: search, filters, catalogues
- `platforms/web.md`, `platforms/mobile.md` (Flutter, React Native, Android)

## Example prompts

    Use the ui skill with the editorial style, Warm palette, on the landing hero.

    Use the ui skill to fix this page on mobile. Keep the desktop layout.

    Use the ui skill on this Flutter screen. Add the missing loading, empty and error states.

## Claude, ChatGPT and other chats

Zip the `skills/ui` folder and upload it as a skill. Upload again after changes.

If a tool can't install skills but can open links, paste:

    Read https://raw.githubusercontent.com/Morizuq/skills/main/skills/ui/SKILL.md
    and every file it tells you to load (paths are relative to that URL).
    Follow it for this UI task. If you can't open a file, say so.

## Improve it

1. Turn each complaint into one rule you can check on screen.
2. Put it in one file: everything = `SKILL.md`, look = `styles/`, component = `patterns/`, stack = `platforms/`.
3. Change an old rule instead of adding one that contradicts it.
4. A new file also needs one line in `SKILL.md`.
5. Note the change in `skills/ui/CHANGELOG.md`.
6. Commit, push, then `npx skills update -g`.