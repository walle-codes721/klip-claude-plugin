---
description: Search your Klip library, or save a URL with "save <url>"
argument-hint: <query> | save <url>
---

The user typed: `/klip $ARGUMENTS`

- If the arguments start with `save ` followed by a URL, call the `save_klip` tool with that URL, then report the status and the link `klip.social/k/<id>`.
- Otherwise treat the whole argument as a search query: call `search_klips` with `query` set to it, then show up to 5 results as compact cards (title, platform, creator, one-line summary, `klip.social/k/<id>`).
- If the arguments are empty, ask what to search for.
