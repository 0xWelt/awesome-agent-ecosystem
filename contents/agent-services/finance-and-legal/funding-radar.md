---
name: "FundingRadar"
link: "https://github.com/adityawirawan002/funding-radar"
tags: [mcp]
---

Cross-venue crypto perpetual futures funding-rate arbitrage radar covering 89 Polymarket Perps plus 7 CEX/DEX venues (Hyperliquid, Binance, Bybit, Lighter, dYdX, Aster, Bitget).

Exposes 4 MCP tools (`get_top_funding_arbs`, `get_symbol_funding_rates`, `get_pro_funding_arbs`, `get_polymarket_perps_funding`) over keyless Streamable HTTP (`https://funding.monis.dpdns.org/mcp`) or local stdio (`npx -y moni-funding-radar-mcp`), published in the Official MCP Registry as `org.dpdns.monis/funding-radar`.
