# Mia-Platform Flow

Mia-Platform Flow: build, preview and ship apps in the sandbox Flow gives you, with Flow's build rules.

Mia-Platform Flow is an AI app builder: every person gets a private sandbox with their projects, a shell, live previews,
data stores, traces, quality checks and one-click publishing. This plugin connects your AI assistant to that sandbox
through Flow's remote MCP server and teaches it Flow's build rules, so it creates and changes real projects, runs their
previews, debugs failing requests from traces, inspects data safely and verifies its work before saying done.

Nothing runs on your machine: the plugin is skills, slash commands and one remote MCP server
(`https://next.flow.cloud.mia-platform.eu/sandbox/mcp`). You sign in with your Mia-Platform account (OAuth) the first time a Flow tool is used.

## Install

| Tool | How |
|---|---|
| Claude Code | `/plugin marketplace add https://github.com/mia-platform/mia-flow-plugin` then `/plugin install mia-platform-flow@mia-platform` |
| Codex | `codex plugin marketplace add https://github.com/mia-platform/mia-flow-plugin`, then enable `mia-platform-flow` |
| Cursor | install from the Cursor marketplace, or add this repo as a plugin |
| Gemini CLI | `gemini extensions install https://github.com/mia-platform/mia-flow-plugin` |
| Any MCP client | add the remote server `https://next.flow.cloud.mia-platform.eu/sandbox/mcp` (streamable HTTP, OAuth) |

## What you get

- **Skills**: `flow-sandbox` (the build rules: where code lives, starter stacks, how services run, previews, data,
  traces, quality, secrets, jobs, mail, verifying before done) and skills for Mia-Platform components.
- **Commands**: `new-app`, `fix-preview`, `debug-request`, `check-data`, `check-quality`.
- **MCP server**: the Flow tools (`sandbox_*`, `vfs_*`).

## Optional: the mia-flow command line

Assistants with a shell can also use the `mia-flow` CLI (`brew install mia-platform/tap/mia-flow`): `mia-flow sync`
keeps a local folder and a Flow project in sync both ways, and `mia-flow build` builds phone apps on your Mac. The
plugin never installs it; the assistant asks you first.

## Version

0.26.0. Generated from Mia-Platform's plugin sources; issues and support: see the repository.
