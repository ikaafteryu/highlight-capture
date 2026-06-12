# Recipe — Obsidian notes (generic)

Turns captured highlights + the conversation into a note saved to an Obsidian vault. Deliberately plain: no numbering scheme, no index/glossary, no bilingual output. It matches whatever your vault already looks like. (For a heavily customized version, see `recipe-obsidian-bilingual.md`.)

## What a trigger produces

Summarize the **knowledge points** of the conversation in the user's own style and language, and weave in every captured must-keep **verbatim**. Runs with or without captures.

## Routing — decided by whether a folder is named

| Command | Mode | Behavior |
|---|---|---|
| `sum` (nothing after) | **paste** | Output the note as one copy-paste Markdown block. No vault reads or writes — cheapest on tokens. |
| `sum [folder]` | **vault** | Write a note into that folder via the Obsidian connector. |

Resolve the folder name leniently (case-insensitive, tolerant of typos and singular/plural).

## Output format
```
# [Title]

## Summary
[summary of the conversation's knowledge points]

## Key points
- [point]

## Key passages (kept)
> [each must-keep, verbatim]
```

## Vault mode

- Read one existing note in the target folder and **mirror its style** (headings, filename convention). If the folder is empty, save as `[Title].md`.
- `vault_write` the new note. `AUTO_SAVE` = true; set false to show a draft first.
- If the connector isn't available, output the block to paste and say so.
- Report in one line, e.g. `Saved → Notes/Index Investing.md`.
