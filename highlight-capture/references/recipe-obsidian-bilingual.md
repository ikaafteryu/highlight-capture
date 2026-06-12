# Recipe — Obsidian, bilingual knowledge notes (advanced example)

This is an **advanced, heavily personalized example** — a bundle of preferences (bilingual EN+JA output, a numbered `NN — Title` scheme, per-category index and glossary upkeep). It exists to show how far a recipe can go, and it's what the author uses. For a simpler starting point, use `recipe-obsidian.md` (generic) or `recipe-plain-markdown.md`. Treat every value here as editable.

## What a trigger produces

Summarize the **knowledge points** of the conversation — the actual substance, in the user's style — and weave in every captured must-keep **verbatim**. This runs with or without captures; with none, still produce a full summary. Notes are written in `NOTE_LANGUAGES` (default **English + Japanese**); must-keeps stay verbatim in their original language regardless.

## Routing — decided by whether a destination is named

This is the key behavior. **The presence of a destination after the trigger decides the mode:**

| Command | Mode | Behavior |
|---|---|---|
| `sum` (nothing after it) | **paste / light** | Skip all vault reads and connector calls. Build the note from the *light template* below and output it as one copy-paste Markdown block. Cheapest on tokens. |
| `sum [branch]` | **vault** | Mirror that category's style and write via the Obsidian connector (new note + index/glossary upkeep). |
| `sum [branch] [NN]` | **vault** | Append into the existing note numbered `NN` in that branch. |
| `sum [new branch]` / `sum [new branch] + glos` | **vault** | Create a new simple / new rich category. |

### Light template (paste mode)
```
> File under: [branch or "your choice"] — as the next number  ·  languages: [NOTE_LANGUAGES]

# [Title] / [タイトル]

## Summary / 要約
[bilingual summary of the conversation's knowledge points]

## Key points / 要点
- [point] / [要点]

## Key passages (kept) / ハイライト
> [each must-keep, verbatim]
```
No number is assigned (the folder wasn't read). Collapse to one language if `NOTE_LANGUAGES` is monolingual.

## Vault mode

`NOTE_LANGUAGES` = English + Japanese. The skill **discovers** structure by reading existing notes, so it adapts; the values below are only fallbacks for empty folders.
- `FILENAME_PATTERN` = `NN — Title` (zero-padded number, spaced em-dash, title).
- `SIMPLE_START_INDEX` = `01` · `RICH_START_INDEX` = `00`.
- `INDEX_NOTE` = a `00 — Start Here` learning-path note · `GLOSSARY_NOTE` = a file whose name contains `Glossary`.
- `AUTO_SAVE` = true (write straight to the vault; set false to draft first).

**Resolve the branch name leniently** — case-insensitive, tolerant of singular/plural, light typos, and obvious synonyms (`Investment` → `Investing`). Note the normalization in the report.

### Existing branch — new note
1. List the folder (`search_query` with a path glob).
2. Detect satellites: an index (`INDEX_NOTE`) and a glossary (`GLOSSARY_NOTE`).
3. Read one regular note to mirror its body style; read the index/glossary if present.

Then write everything applicable:
- **New note** — next number, in that folder's style, must-keeps verbatim as anchors.
- **If an index exists** — append an entry in its existing format (new note = highest number = end).
- **If a glossary exists** — append a *small* number of genuinely new, salient terms in its exact format (bilingual if it is); skip duplicates; when unsure add fewer.
- A folder with no satellites just gets the note.

### Append into a specific note — `sum [branch] [NN]`
Target the existing note whose two-digit prefix is `NN`. If none matches, say so in one line and offer to create one or fix the number — don't write blindly. Read it, mirror its layout, and append a tidy bilingual continuation block at the end (`vault_append`) with must-keeps verbatim (use `vault_patch` only if there's a clean matching heading). The note already exists, so **no index entry**; glossary terms may still be added.

### New simple branch — `sum [new]`
Create the folder and first note at `SIMPLE_START_INDEX`. Tell the user.

### New rich branch — `sum [new] + glos`
Scaffold: index note at `RICH_START_INDEX` (`00 — Start Here`), a bilingual glossary, and the first content note — all seeded and wired.

### Save and report
In vault mode, `vault_write` for new files and `vault_append` for index/glossary additions; if the connector is unavailable, fall back to the light template and say so. Report all writes in one line, e.g.
`Saved → Investing/16 — Index Investing.md (new) · index +1 · glossary +2 (expense ratio, drawdown)`
In paste mode, just output the block — no report line needed.
