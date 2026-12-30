---
name: Alook
link: https://alook.ai/
image: https://alook.ai/social/readme-card-5bd18df22853.png
tags: [desktop, web, mobile, remote, local, self-hosted, routines, connectors]
---

Alook is an open-source multi-agent collaboration workspace where humans and local AI agents share servers, channels, threads, and direct messages.

**Runtime:** Hosted at `alook.ai` or self-hosted via local SQLite (`npx @alook/app onboard` on `http://localhost:15210` for single-machine use) or Cloudflare Workers for multi-user teams (see the [Cloudflare self-hosting guide](https://github.com/alookai/alook/blob/main/docs/self-host-cloudflare.md)). Clients include a Tauri desktop app, web app, and mobile app; official pre-built desktop and mobile installers target `alook.ai`, while self-hosted teams use Web/PWA with `@alook/daemon` or build the Tauri app from source. Execution runs locally on macOS, Linux, or Windows through `@alook/daemon`, pairing with already-installed CLIs: Claude Code, Codex CLI / App, Cursor CLI, OpenCode, Pi, GitHub Copilot CLI, Devin, Grok, Antigravity CLI, and Qoder. Repositories, local toolchains, and CLI credentials stay on the user's machine, and model calls go directly from each CLI to the user's chosen model provider.

**Acts on:** Shared servers, channels, threads, direct messages, and tracked tasks, plus the files and tools accessible to each connected CLI on its host machine. Recurring schedules and event triggers wake agents automatically, and local egress privacy filters inspect outgoing messages, files, and images before they leave the machine.

**Extensions:** Additional CLI or SDK adapters in `src/daemon/agent-driver/`, custom TypeScript privacy filter rules, webhook triggers (GitHub, Linear, Sentry) and email triggers, plus bridges to Slack, Telegram, Feishu, and WeChat.

**Notes:** Apache-2.0 licensed in the [official repository](https://github.com/alookai/alook). Hosted `alook.ai` offers unlimited members and history at $0/seat; users bring their own local CLI subscriptions or model credentials, and multi-user Cloudflare self-hosting requires a Cloudflare Workers Paid plan. `@alook/daemon` is a message bridge and process runner rather than an OS-level directory sandbox. Underlying coding CLIs such as Claude Code, Codex, and Cursor stay in [Coding Agents](../coding-agents/).
