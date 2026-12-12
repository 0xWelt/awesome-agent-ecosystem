---
name: "Chief of Staff"
link: "https://github.com/evanl666/chiefofstaff"
image: "https://raw.githubusercontent.com/evanl666/chiefofstaff/main/docs/images/hero.png"
tags: [web]
---

Chief of Staff is an open-source local web app that runs GitHub Copilot CLI, OpenAI Codex CLI and Claude Code as one team. A Router splits a request into workers, each in its own Git worktree, then follows their pull requests, CI and reviews through to done and brings back only the decisions as cards. It tracks each agent's usage, starts new work on the next agent when one hits its plan limit, and takes requests from Slack threads. It runs on the user's machine with no server, account or telemetry. MIT-licensed, installed from PyPI with `uv tool install chiefofstaff`.
