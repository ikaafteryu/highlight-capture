---
name: highlight-capture
description: >-
  Capture phrases the user highlights from the current conversation and act on them. Use this skill WHENEVER the user quotes/replies to part of an earlier assistant message and follows it with the capture word (default "keep") or the translate word (default "tr"), or runs the action trigger (default "sum" / "summarize"). Captured phrases are held verbatim as must-keep anchors. What the action produces and where it goes is defined by a swappable recipe (the shipped default summarizes the conversation into an Obsidian vault; users can replace it). The defining rule: phrases flagged with the capture word are verbatim must-includes and must never be dropped or paraphrased away. Configure the capture/translate/trigger words and the active recipe in the Configuration section.
---

# Highlight Capture

A small, general capability: **let the user highlight parts of the conversation, hold those parts verbatim, and then act on them.** The "act on them" step is deliberately open — it's defined by a **recipe** you choose. The shipped recipe summarizes the conversation into an Obsidian vault, but the core has nothing to do with Obsidian; swap the recipe and the same capture mechanic feeds anything (a markdown file, Notion, flashcards, clipboard, an email draft…).

The core solves one durable problem: when an AI summary is good *but quietly drops the one line you cared about*, flagging that line guarantees it survives.

There is no side panel and no tooltip button — those are UI this skill cannot draw. Capture happens through ordinary chat messages, and the held list lives in the conversation itself.

---

## Configuration

Edit these, then reinstall. The shipped defaults suit a bilingual (English/Japanese) Obsidian user; change freely.

- **`CAPTURE_WORD`** = `keep` — flags a highlight as a verbatim must-keep.
- **`TRANSLATE_WORD`** = `tr` · **`TRANSLATE_PAIR`** = `English ↔ Japanese` — inline translation of a highlight, auto-directed by the highlighted text's language. (Optional; a recipe may ignore it.)
- **`TRIGGER_WORDS`** = `sum`, `summary`, `summarize` — run the active recipe on what's been captured.
- **`ACTIVE_RECIPE`** = `references/recipe-obsidian.md` — the behavior that runs on trigger. Point this at any file in `references/` or one you write. See `references/writing-recipes.md`.

Rename the words to anything, including another language (`保存` / `訳` / `まとめ`); the grammar below works regardless.

---

## Core behaviors

A message triggers a behavior based on what follows the quoted phrase. A "quoted phrase" is the blockquote produced by the **Reply** action on a selection (it arrives as a `>` quote of something you said), or any short excerpt of a prior assistant message pasted back.

| User sends | Core does |
|---|---|
| quoted phrase + `CAPTURE_WORD` (or the quote alone) | **Capture** — hold it as a verbatim must-keep |
| quoted phrase + `TRANSLATE_WORD` | **Translate** inline (`TRANSLATE_PAIR`); don't save unless paired with the capture word |
| a `TRIGGER_WORD` (optionally followed by recipe arguments) | **Run the active recipe** (see below) |

If a capture/translate word arrives with no quote attached, assume the most recent assistant message the user could plausibly mean; if genuinely ambiguous, ask in one short line.

### Capture (the core promise)

- Acknowledge in **one compact line** — e.g. `📌 kept (3)`, the running total this conversation. Don't restate the phrase or elaborate; terse acknowledgments keep the chat from bloating.
- Held phrases live in the transcript; there's no separate store. At trigger time the recipe gathers them.
- `CAPTURE_WORD` marks a phrase as a **mandatory inclusion** in whatever the recipe produces — reproduced **verbatim**, in its original language, never reworded, trimmed, or paraphrased. This guarantee is the core's job and applies to every recipe.
- On "show my notes" (or similar), reprint the held list as numbered blockquotes. Only on request — never unprompted.

### Batch highlights & numeric selectors

Several phrases can be flagged in one message — each arrives as its own `>` quote, in order. A verb can be **scoped to specific highlights by position number**, or left bare to hit all of them. Leading slashes/commas are noise (`/keep, /tr2` = `keep tr2`).

A number — or a comma-separated list like `1,5,7` (ranges like `2-4` too) — **binds to the verb immediately before it**, up to the next verb. A bare verb = all.

- `keep` → all · `keep 2` → only #2 · `keep 1,5,7` → those three
- `tr` → all · `tr 2,3,4,6` → those four
- `keep tr2` → keep all, translate #2 · `keep 2 tr` → keep #2, translate all

Numbered from 1 in order of appearance; ignore out-of-range numbers and say so briefly.

### Translate

Translate the quoted phrase inline using `TRANSLATE_PAIR`, auto-directed by the quoted text's language. Keep it tight and idiomatic; one short nuance line only if a term is genuinely ambiguous. Save a translation only if the capture word is also present (`tr keep`).

## Running the active recipe

When a `TRIGGER_WORD` fires:

1. **Read `ACTIVE_RECIPE`** (the file named in Configuration) and follow it. It defines what to produce, how to format it, and where it goes — including how it interprets any arguments after the trigger (e.g. a destination name).
2. Hand the recipe two things: the **captured must-keeps** (verbatim) and the **conversation's knowledge** to summarize/transform. The recipe decides how they combine, but it may never drop a must-keep.
3. If `ACTIVE_RECIPE` can't be found, fall back to a minimal behavior: summarize the conversation's knowledge points into a clean Markdown block, include every must-keep verbatim, and output it for the user to copy — then say the recipe file was missing.

The core stops here. Everything about destinations, file formats, languages of the *output*, vault structure, and routing lives in the recipe — keeping this file small and reusable.
