---
name: "Cublet"
link: "https://cublet.cc"
image: "https://cublet.cc/images/cublet-space.webp"
tags: [mcp, skill, cli]
---

Open-source (MIT) macOS disk space analyzer, scan-diff viewer, and local Model Context Protocol (MCP) cleaner built with a native Rust scanner and local SQLite index. It detects APFS storage usage and growth across a Mac, while the `cublet-cleaner` MCP server performs explicitly authorized cleanup of rebuildable developer build and package caches (such as Xcode DerivedData, Rust, Go, Homebrew, npm/pnpm/yarn/bun, pip/uv, CocoaPods, and Gradle) with active-build guards. The bundled Agent Skill provides triage and safety guidance, and the `cublet-cleaner` CLI (`brew install undertone0809/tap/cublet-mcp`) handles setup, configuration, and diagnostics (`--doctor`, `--install-skill`, `--print-config`).
