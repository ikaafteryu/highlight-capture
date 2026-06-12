# Writing recipes

The `highlight-capture` skill is two layers:

- **Core (`SKILL.md`)** — captures highlights from the conversation, holds them verbatim, optionally translates, and on a trigger word hands off to a recipe. It never changes.
- **Recipe (`references/…`)** — decides what the trigger *produces* and where it goes. This is the part you swap.

## How the hand-off works

1. The user captures phrases (`keep`) and runs a trigger (`sum …`).
2. The core reads the file named by `ACTIVE_RECIPE` and follows it.
3. It passes the recipe the **verbatim must-keeps** and the **conversation's knowledge**. The recipe combines them and emits/saves the result.
4. The one rule the recipe cannot break: every must-keep appears verbatim.

Because the recipe is read only at trigger time, plain capturing stays cheap — the heavy logic isn't in context on every turn.

## Activate a recipe

Set one line in `SKILL.md`:
```
ACTIVE_RECIPE = references/recipe-plain-markdown.md
```
Ships with: `recipe-obsidian.md` (generic Obsidian notes — the default), `recipe-obsidian-bilingual.md` (an advanced bilingual example with index/glossary upkeep), `recipe-plain-markdown.md` (minimal, no dependencies), and `recipe-template.md` (blank).

## Write your own

1. Copy `recipe-template.md` → `references/recipe-myidea.md`.
2. Fill in: what the artifact is, how trigger arguments are parsed, the output format, and the destination (a tool/connector, a file, or just paste-out).
3. Point `ACTIVE_RECIPE` at it and reinstall.

### Ideas
- **Notion / Google Docs** — same as the Obsidian recipe but targeting a different connector.
- **Flashcards** — emit Q/A pairs (or Anki-importable CSV) from the kept passages.
- **Daily log** — append a dated section to one rolling note.
- **Email/Slack draft** — turn the summary into a message for review.
- **Clipboard/file only** — the minimal recipe; no connector needed.

### Tip
The fastest way to build a recipe is to describe it to Claude and let it draft the file against this template.
