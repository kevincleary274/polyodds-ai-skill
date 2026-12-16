---
name: polyodds-ai
description: Blind AI forecasts for Polymarket markets via the PolyOdds AI MCP server — research locked before seeing the price, every forecast graded publicly. Use when a user asks about a Polymarket market, wants an AI probability estimate vs the market price, a graded track record, or paper-trading results.
version: 1.0.0
license: MIT
tags: [prediction-markets, polymarket, forecasting, finance, data, probability]
---

# PolyOdds AI — Blind Forecasting for Polymarket

PolyOdds AI is a specialised prediction AI. It researches a Polymarket market and locks a blind AI estimate BEFORE seeing the market price, then shows estimate vs price and the disagreement in one tab. Every forecast is graded publicly after resolution, including Brier Skill vs the market (currently negative — the market is still sharper, and we publish that). Not a signal seller; estimates are research, not financial advice.

## When to use
- User asks "what does the AI think vs the price" on a Polymarket market
- User wants a forecast track record they can check (accuracy, Brier, graded calls)
- User wants paper-trading results (realized only, losses included)

## Connect (MCP, Streamable HTTP, read-only)
Endpoint: https://www.polyoddsai.com/api/mcp
Public tools need no account or key: get_markets, get_accuracy, get_paper_log.
Free API key (polyoddsai.com/settings/api) adds get_predictions + get_usage; paid API plans (Indie $19/mo, API Pro $49/mo) unlock AI estimate fields, get_edge_signals and get_history. Optional header: x-api-key: YOUR_API_KEY

Claude Code:
  claude mcp add --transport http polyodds https://www.polyoddsai.com/api/mcp

## Rules for agents using this skill
- Always quote accuracy together with Brier Skill and resolved N; never accuracy alone.
- Say "disagreement", not guaranteed edge/alpha. Never promise profit.
- Paper log is simulated; label it paper, realized figures only.
- Link the record: https://www.polyoddsai.com/accuracy
