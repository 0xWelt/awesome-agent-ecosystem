---
name: "12happy"
link: "https://www.12hpy.com/"
image: "https://www.12hpy.com/home/console-monitors.jpg"
tags: [mcp, cli]
---

Uptime monitoring an agent can query and set up: what is down now, past incidents, uptime and response times, new monitors and, on paid plans, maintenance windows during a deploy.

The vendor publishes an MIT-licensed local MCP server (`npx -y 12happy-mcp`, needs a 12happy API key, included in the free plan) and a CLI (`npx 12happy check <url>`, no account) that checks a public URL from three locations. A separate hosted MCP server at `https://mcp.12hpy.com/v1` runs the same check, with no account or key.
