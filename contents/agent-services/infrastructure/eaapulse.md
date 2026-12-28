---
name: "EAAPulse"
link: "https://github.com/karimdjermoun-svg/eaapulse-mcp"
image: "https://opengraph.githubassets.com/345dba236e48ce261adb787e6827905af9f3a05c23ccd3a54640316a05edc745/karimdjermoun-svg/eaapulse-mcp"
tags: [mcp, cli]
---

Inspect a public URL for WCAG 2.2 AA and EU European Accessibility Act (EAA) issues, returning structured severity counts, failing DOM elements, and remediation steps.

The CLI and MCP server run locally via `npx -y eaapulse-mcp` (MIT-licensed stdio MCP server) or `npx -y eaapulse-cli` (no API key required) and send the public URL to EAAPulse for a live accessibility check. Continuous scheduled monitoring is available on [eaapulse.com](https://eaapulse.com).
