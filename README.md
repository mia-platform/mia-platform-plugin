# Mia-Platform

Build, preview and ship apps in your Mia-Platform sandbox, following Mia-Platform's build rules.

Mia-Platform is an AI app builder: every person gets a private sandbox with their projects, a shell, live previews,
data stores, traces, quality checks and one-click publishing. This plugin connects your AI assistant to that sandbox
through Mia-Platform's remote MCP server and teaches it Mia-Platform's build rules, so it creates and changes real projects, runs their
previews, debugs failing requests from traces, inspects data safely and verifies its work before saying done.

Nothing runs on your machine: the plugin is skills, slash commands and one remote MCP server
(`https://next.flow.cloud.mia-platform.eu/sandbox/mcp`). You sign in with your Mia-Platform account (OAuth) the first time a Mia-Platform tool is used.

## Install

| Tool | How |
|---|---|
| Claude Code | `/plugin marketplace add https://github.com/mia-platform/mia-platform-plugin` then `/plugin install mia-platform@mia-platform` |
| Codex | `codex plugin marketplace add https://github.com/mia-platform/mia-platform-plugin`, then enable `mia-platform` |
| Cursor | install from the Cursor marketplace, or add this repo as a plugin |
| Gemini CLI | `gemini extensions install https://github.com/mia-platform/mia-platform-plugin` |
| Any MCP client | add the remote server `https://next.flow.cloud.mia-platform.eu/sandbox/mcp` (streamable HTTP, OAuth) |

## What you get

- **Skills**: `mia-platform-sandbox` (the build rules: where code lives, starter stacks, how services run, previews, data,
  traces, quality, secrets, jobs, mail, verifying before done) and skills for Mia-Platform components.
- **Commands**: `new-app`, `fix-preview`, `debug-request`, `check-data`, `check-quality`.
- **MCP server**: the Mia-Platform tools (`sandbox_*`, `vfs_*`).

## Optional: the mia-flow command line

Assistants with a shell can also use the `mia-flow` CLI (`brew install mia-platform/tap/mia-flow`): `mia-flow sync`
keeps a local folder and a Mia-Platform project in sync both ways, and `mia-flow build` builds phone apps on your Mac. The
plugin never installs it; the assistant asks you first.

## Support and privacy

- Support: info@mia-platform.eu
- Privacy policy: https://mia-platform.github.io/mia-platform-plugin/privacy.html
- Terms of service: https://mia-platform.github.io/mia-platform-plugin/terms.html

## License

This plugin is licensed under [Apache-2.0](LICENSE). The licence covers the plugin only: the Mia-Platform service it
connects to is a separate product with its own terms, and needs an account. The Mia-Platform name and logo are trademarks
of Mia s.r.l. and are not licensed for other uses.

## Version

0.26.1. Generated from Mia-Platform's plugin sources; issues and support: see the repository.
