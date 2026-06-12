# Recipe — Plain Markdown (minimal)

The simplest possible recipe: no external destination, no connector, no vault. Good as a starting point or for users who just want clean text to paste wherever they like.

## What a trigger produces

On any trigger word (`sum`, `summarize`, …), summarize the **knowledge points** of the conversation in the user's style, include every captured must-keep **verbatim**, and output a single copy-paste Markdown block. Works with or without captures.

Ignore any arguments after the trigger (no destinations to route to), or treat a trailing word as the note's title.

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

That's all. No saving, no reads, no tools — which makes it the cheapest recipe on tokens. Users wire their own destination by editing this file or starting from `recipe-template.md`.
