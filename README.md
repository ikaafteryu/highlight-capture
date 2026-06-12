# Highlight Capture

An [Agent Skill](https://www.anthropic.com/news/skills) for Claude with one core idea: **highlight parts of a conversation, hold them verbatim, then do anything with them.**

The "do anything" is a swappable **recipe**. A ready-made recipe summarizes the conversation into an **Obsidian** vault; the author's own heavily customized version (bilingual, with index/glossary upkeep) ships as an advanced example. But the core knows nothing about Obsidian — point it at a markdown file, Notion, flashcards, an email draft, or your own idea.

> Works in the Claude desktop app, mobile, web, and other agents — Skills run at the account/model layer, no browser extension needed.

The core solves a durable annoyance: when an AI summary is good *but quietly drops the line you cared about*, flagging that line guarantees it survives, word for word.

---

## Why this exists

I'm a designer, and a lot of my real learning happens in conversation — talking a topic through until it clicks. I keep what I learn in Obsidian: a growing, bilingual (English / Japanese) knowledge base, organized by subject.

The friction was always the last step. When I asked an AI to "summarize what we just covered," the summary was genuinely good — but every so often it would smooth away the *one sentence* I most wanted to keep: a sharp definition, a clean turn of phrase, the line that made the idea finally land. I'd end up with a tidy note that had quietly lost the thing I came for.

I also read a lot in languages that aren't my first, and I kept wishing I could flag a phrase mid-conversation and see it in my own language — without breaking flow to open a separate translator.

I first assumed a browser extension could do this (like the translate popups you get on any web page). But I live in the Claude desktop app, and extensions don't run there. A Skill does — and it works across the app, mobile, and other agents.

So this skill does two small things, carefully:

- **Flag a line while we talk, and it survives — verbatim.** The summary is still written for me, in my style; my flagged lines are non-negotiable anchors *inside* it, never paraphrased away.
- **Highlight a phrase and translate it on the spot**, then fold everything into a note that lands in the right place in my vault.

It's deliberately tiny at the core — *highlight something, keep it, do something with it* — because the destination isn't the point. Obsidian is just where mine go. Yours can go anywhere.

---

---

## How it works

Two layers:

```
highlight-capture/
├── SKILL.md                 ← CORE: capture, verbatim must-keep, translate, trigger → recipe
└── references/
    ├── recipe-obsidian.md             ← default: summarize → Obsidian (generic)
    ├── recipe-obsidian-bilingual.md   ← advanced example (bilingual, index/glossary)
    ├── recipe-plain-markdown.md       ← minimal, no dependencies
    ├── recipe-template.md             ← blank scaffold for your own
    └── writing-recipes.md             ← how recipes work
```

The **core** captures and holds; the **recipe** decides what to make and where it goes. Swapping recipes is a one-line change.

### Capture (core, recipe-independent)

| You do | Result |
|---|---|
| Reply-quote a phrase + `keep` | Held as a verbatim must-keep (`📌 kept (N)`) |
| Reply-quote a phrase + `tr` | Inline translation (optional; configurable language pair) |
| `sum …` | Runs the active recipe on what you captured |

Flag several at once and scope by number: `keep 1,5,7 tr 2,3,4,6`.

### The default recipe (notes → Obsidian)

Routing is decided by whether you name a destination:

```
sum                  → paste mode: a clean markdown block to copy (no vault reads — cheapest)
sum Investing        → vault mode: write a note into that folder, matching its style
```

The advanced bilingual recipe adds numbered filenames and per-category index/glossary upkeep (`sum Investing 16`, `sum Design +glos`) — see `references/recipe-obsidian-bilingual.md`.

## Make it yours

Everything personal is configurable, and the destination behavior is fully swappable.

- **Pick a recipe:** set `ACTIVE_RECIPE` in `SKILL.md` (Obsidian, plain-markdown, or your own).
- **Words:** rename `keep` / `tr` / `sum` to anything, including another language (`保存` / `訳` / `まとめ`).
- **Language:** the Obsidian recipe defaults to bilingual EN+JA; set it to one language, or change the translation pair (e.g. `English ↔ French`).
- **Your own destination:** copy `recipe-template.md`, describe what to build and where to send it, point `ACTIVE_RECIPE` at it. See [`writing-recipes.md`](./highlight-capture/references/writing-recipes.md).

> Easiest path: open the file, tell Claude what you want changed, let it edit the Configuration block or draft a new recipe.

## Requirements

- A Claude plan with **Skills** enabled.
- Only for the Obsidian recipe in vault mode: **Obsidian** + the **Obsidian MCP connector**. Paste mode and the minimal recipe need nothing extra.

## Install

Download [`highlight-capture.skill`](./highlight-capture.skill) → Claude **Settings → Capabilities → Skills** → upload. Or clone, edit, and repackage:

```bash
cd highlight-capture-repo
zip -r highlight-capture.skill highlight-capture -x '*.DS_Store'
```

## Design notes

- **The "store" is the conversation itself** — held quotes live in the transcript; no hidden database, no UI panel (a Skill can't add either to the Claude interface).
- **Verbatim is the core promise**, enforced for every recipe.
- **Recipes load only on trigger**, so capturing stays cheap on tokens.

## License

[MIT](./LICENSE) — swap in your name, or change the license if you prefer.

## Contributing

Recipes especially welcome — new destinations, languages, and artifact types.
