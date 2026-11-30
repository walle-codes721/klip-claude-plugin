# Klip for Claude Code

Recall and open the links you saved in Klip, straight from Claude Code.

## Install

1. Get a token in the Klip app: Settings → Connect your AI → Create a token.
2. `export KLIP_TOKEN=klp_...`
3. `claude plugin marketplace add walle-codes721/klip-claude-plugin && claude plugin install klip@klip`

Then paste any `klip.social/k/<id>` link, ask "what did I save about X", or run `/klip:klip <query>` (or `/klip:klip save <url>`).

To try it from a local checkout instead: `claude plugin marketplace add /path/to/klip-claude-plugin`.
