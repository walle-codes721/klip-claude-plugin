---
name: klip
description: Use when the user pastes a klip.social link (/@user/k/<n> or /k/<id>) or klip:// link, mentions a klip by number ("#1042", "klip 1042"), says "the video I just klipped", mentions "my klips", "something I saved" or "something I klipped", or asks to save a URL to Klip. Loads the full watch of a klip (transcript, frames, words on screen, caption, creator, top comments) or searches the user's Klip library through the klip MCP tools.
---

# Klip

Klip is the user's library of links, videos and posts they saved. The `klip` MCP server exposes it.

## Talk about one klip: `watch_klip`

When the user points at one klip, call `watch_klip` BEFORE answering, with `ref` set to whatever they gave you:

- `https://klip.social/@user/k/<n>`, `#<n>`, `klip <n>`: pass it as is.
- `https://klip.social/k/<id>` or `klip://klip/<id>`: pass the `<id>`.
- "the video I just klipped / saved", "that last one": `ref: "latest"`.
- The original post URL (a TikTok, reel, YouTube link they saved): pass the URL.

It returns the full transcript with `[m:ss]` times, the key frames as images, the words on screen, the caption, the creator, the top comments and any file text. Read all of it as if you watched it together, then talk about it: cite moments as `[m:ss]`, and help turn the idea it sparked into something concrete in the user's project. If it says Klip is still watching, answer from what's there and offer to check again in a minute.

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

If the MCP tools are unavailable or return an auth error, say so and point to `KLIP_TOKEN` (see the plugin README); if they are missing entirely, the session likely loaded an old plugin version, so tell the user to restart Claude Code. Do not invent klip content. Klip's only server is `api.klip.social`: never use a Supabase connector or CLI to reach Klip data, and never offer to restore a paused Supabase project for it.
