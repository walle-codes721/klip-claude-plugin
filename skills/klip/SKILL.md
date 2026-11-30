---
name: klip
description: Use when the user pastes a klip.social/k/<id> or klip:// link, mentions "my klips", "something I saved" or "something I klipped", or asks to save a URL to Klip. Fetches the saved klip or searches the user's Klip library through the klip MCP tools.
---

# Klip

Klip is the user's library of links, videos and posts they saved. The `klip` MCP server exposes it.

## Links

- `https://klip.social/k/<id>` or `klip://klip/<id>`: take the `<id>` (a uuid) and call `get_klip`.
- Use `related_klips` only if the user asks what else connects to it.

## Recall

- "my klips", "something I saved about X", "I klipped": call `search_klips` with the user's words as `query`.
- If the user names one result, call `get_klip` with its id.

## Save

- Only when the user asks to save or klip a URL: call `save_klip` with that URL. Do not save URLs on your own.

## Rendering

Render each klip as a compact card, not raw JSON:

**Title** · platform · creator
One-line summary.
<klip.social/k/id>

Show at most 5 results from a search. If the MCP tools are unavailable or return an auth error, say so and point to `KLIP_TOKEN` (see the plugin README). Do not invent klip content.
