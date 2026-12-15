---
name: "Bite"
link: "https://github.com/connabyss/bite"
tags: [mcp, skill, cli]
---

Checks whether a coding agent's "fixed" commits are really guarded by tests. It takes each change back out of a copy of the project, reruns the project's own tests (pytest, npm, cargo, go, dotnet, Maven or Gradle), and reports any change no test notices. The free check needs no API key and runs as a CLI, a GitHub Action, an MCP server (`check_fix`), an agent skill, and a Claude Code end-of-turn hook. An optional paid step writes a test of the commit's claim with your own Anthropic API key. MIT.
