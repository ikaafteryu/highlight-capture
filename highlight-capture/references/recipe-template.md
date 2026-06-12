# Recipe — Template (fill this in)

Copy this file, rename it, write your behavior, then set `ACTIVE_RECIPE` in `SKILL.md` to point at it. The core handles capture, translation, and the verbatim must-keep guarantee; your recipe only decides **what to make and where it goes**.

## What a trigger produces
> Describe the artifact. What is it (a note? a flashcard set? an email draft? a JSON record?), and how does it combine the conversation's knowledge with the captured must-keeps?

[your description]

## Arguments after the trigger
> If `sum` can take arguments (a destination, a tag, a title…), define how to parse and use them. If not, say "ignore arguments."

[your rules]

## Routing / modes (optional)
> If behavior should change based on arguments or config (e.g. paste vs. save), describe the branches.

[your modes]

## Output format
> The exact structure of the artifact. Show a literal template if helpful.

```
[your template]
```

## Destination (optional)
> Where it goes and how. Name the connector/tool, the path or target, and any naming conventions. If there's no external destination, say "output for the user to copy."

[your destination rules]

## Non-negotiables (inherited from the core)
- Every captured must-keep appears **verbatim** — never reworded, trimmed, or dropped.
- Keep acknowledgments and tool use minimal; don't bloat the chat.
