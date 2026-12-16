# PolyOdds AI MCP Server

Hosted Model Context Protocol (MCP) server for prediction-market data and AI research estimates. PolyOdds AI publishes blind AI estimates on Polymarket markets — research locked before seeing the price — and grades every call publicly, wins and losses.

- Endpoint: https://www.polyoddsai.com/api/mcp
- Transport: Streamable HTTP, JSON-RPC 2.0 (POST)
- Auth: Optional x-api-key header. No key = public tools. Free key at https://www.polyoddsai.com/settings/api. Paid API Indie $19/mo, API Pro $49/mo unlock AI estimate and edge fields.
- Docs: https://www.polyoddsai.com/developers
- Accuracy record: https://www.polyoddsai.com/accuracy

## Tools
get_markets, get_accuracy, get_paper_log (public, no key); get_predictions, get_usage (free key); get_edge_signals, get_history (paid API).

## Install
claude mcp add --transport http polyodds https://www.polyoddsai.com/api/mcp

## Skill
See SKILL.md for agent usage rules. Homepage: https://www.polyoddsai.com/?utm_source=github&utm_medium=directory&utm_campaign=main-2026-12-16

Estimates are research, not financial advice. Paper trading is simulated.
