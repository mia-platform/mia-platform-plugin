# Mia-Platform

Build, preview and ship apps in your Mia-Platform sandbox, following Mia-Platform's build rules.

Every person gets a private sandbox with their projects, live previews, data stores, traces and quality checks. This
plugin connects Claude to that sandbox through Mia-Platform's remote MCP server and teaches it the build rules, so it
creates and changes real projects, runs their previews, debugs failing requests, inspects data safely and verifies its
work before saying done.

Nothing runs on your machine: the plugin is skills and one remote MCP server (`https://next.flow.cloud.mia-platform.eu/sandbox/mcp`). You sign in with your
Mia-Platform account (OAuth) the first time a tool is used. It is for Mia-Platform customers: without an account the tools
do not answer.

## Install

`/plugin install mia-platform --marketplace mia-platform/mia-platform-plugin`, then `/mcp` to sign in.

## What you get

- **Skills**: `mia-platform-sandbox` (where code lives, starter stacks, how services run, previews, data, traces, quality,
  secrets, jobs, mail, verifying before done) and skills for Mia-Platform components.
- **Commands**: `new-app`, `fix-preview`, `debug-request`, `check-data`, `check-quality`.
- **MCP server**: the sandbox's tools (`sandbox_*`, `vfs_*`).

## Support and privacy

- Support: info@mia-platform.eu
- Privacy policy: https://mia-platform.github.io/mia-platform-plugin/privacy.html
- Terms of service: https://mia-platform.github.io/mia-platform-plugin/terms.html

## License

[Apache-2.0](LICENSE). Copyright 2026-present Mia s.r.l. The licence covers the plugin only: the Mia-Platform service it
connects to is a separate product with its own terms. The Mia-Platform name and logo are trademarks of Mia s.r.l.
