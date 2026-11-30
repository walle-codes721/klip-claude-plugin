---
description: Search your Klip library, or save a URL with "save <url>"
argument-hint: <query> | save <url>
---

The user typed: `/klip $ARGUMENTS`

- If the arguments start with `save ` followed by a URL, call the `save_klip` tool with that URL, then reply `Saved to Klip · [klip #N ↗](<link>)` (or "Already in your Klip" when status is duplicate).
- Otherwise treat the whole argument as a search query: call `search_klips` with `query` set to it, then render each result with the template below. Default to 5; if the user says "all", pass `limit: 25` and show every card.
- If the arguments are empty, ask what to search for.

## Rendering

Each result has `title`, `url` (the original post), `link` (the klip, `klip.social/@user/k/N`), `platform`, `author`, `saved_at`, `why_it_matters`, `summary`, `steps`. Render every klip with exactly this template, with `---` between klips:

```
**[<title>](<url>)**
<Platform> · @<author> · saved <Mon D> · [klip #<N> ↗](<link>)

> <why_it_matters, else summary; one line; skip it if it just repeats the title>

1. <first 3 steps, only if any>
```

- The title is the one-click link to the original post. `N` is the number at the end of `link`.
- Use `link` exactly as given. Never build a `klip.social/k/<uuid>` link yourself.
- Leave out any part that is null. Never show ids.
- Don't number the klips or turn them into a table. One short sentence before the cards is fine ("5 football klips, newest first").
