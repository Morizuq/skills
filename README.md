# skills

My agent skills. One folder per concern.

| Skill | Covers |
|---|---|
| [ui](skills/ui/SKILL.md) | Look, layout, states and accessibility |

## Install (IDE agents)

    npx skills add Morizuq/skills --skill ui

## Upload (Claude, ChatGPT)

Zip the `skills/ui` folder and upload it as a skill.

## Paste as a link

    Read https://raw.githubusercontent.com/Morizuq/skills/main/skills/ui/SKILL.md
    and every file it tells you to load (paths are relative to that URL).
    Follow it for this UI task. If you can't open a file, say so.

## Improving it

1. Turn each complaint into one rule you can check on screen.
2. Put it in one file: everything = SKILL.md, look = styles/, component = patterns/, stack = platforms/.
3. Change an old rule instead of adding one that contradicts it.
4. Note the change in skills/ui/CHANGELOG.md.
5. Retest on the same three screens: dashboard, catalogue, form.
