---
name: "MartLLM"
link: "https://martllm.com"
tags: [mcp, skill]
---

Paid image, video, music and speech models from one key (286 image and 572 video models listed by the public [`/v1/models?type=image`](https://api.martllm.com/v1/models?type=image) and [`?type=video`](https://api.martllm.com/v1/models?type=video) endpoints, counted 2026-12-26), through an MCP server and an agent skill (`https://martllm.com/SKILL.md`). Remote Streamable HTTP with OAuth at `https://api.martllm.com/mcp/connect`; the keyless `https://api.martllm.com/mcp/public` lists models and prices a request without spending anything. To cap spend, call `quote` first: it returns `cost_usd` and `max_cost_usd`. Pass that `max_cost_usd` as `max_cost` on the generation call (`generate_image`, `start_video` and the other spending tools) and the request is never billed above it; without it, a request that moves to another offer is billed at that offer's price. Prepaid balance, no free tier. (Disclosure: submitted by the MartLLM maintainer.)
