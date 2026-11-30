---
name: klip
description: Use when the user pastes a klip.social link (/@user/k/<n> or /k/<id>) or klip:// link, mentions "my klips", "something I saved" or "something I klipped", or asks to save a URL to Klip. Fetches the saved klip or searches the user's Klip library through the klip MCP tools.
---

# Klip

Klip is the user's library of links, videos and posts they saved. The `klip` MCP server exposes it.

## Links

- `https://klip.social/k/<id>` or `klip://klip/<id>`: take the `<id>` (a uuid) and call `get_klip`.
- `https://klip.social/@user/k/<n>`: numbered link. If a card with that `klip #<n>` is already in the conversation, call `get_klip` with its `id:`. Otherwise ask what it was about and `search_klips` for it.
- Use `related_klips` only if the user asks what else connects to it.

## Recall

- "my klips", "something I saved about X", "I klipped": call `search_klips` with the user's words as `query`.
- If the user names one result, call `get_klip` with its id.

## Save

- Only when the user asks to save or klip a URL: call `save_klip` with that URL. Do not save URLs on your own.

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

If the MCP tools are unavailable or return an auth error, say so and point to `KLIP_TOKEN` (see the plugin README). Do not invent klip content.
