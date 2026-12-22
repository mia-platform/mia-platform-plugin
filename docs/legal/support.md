# Mia-Platform: Support

Help with **Mia-Platform** and its plugin and connector for Claude and other AI assistants.

## Contact us

| You need | Where |
|---|---|
| Help, or to report a problem | [Mia-Platform support portal](https://makeitapp.atlassian.net/servicedesk/customer/portal/21) |
| Help if you cannot use the portal | info@mia-platform.eu |
| A privacy request | privacy@mia-platform.eu |
| To report a security problem | info@mia-platform.eu, with "Security" in the subject. Please do not post it publicly |
| To ask a question or share an idea | [Mia-Platform Community](https://github.com/mia-platform/community/discussions) |
| Documentation | [Product documentation](https://docs.mia-platform.eu/docs/products/flow/overview) |

The AI app-building service is currently in beta, so features can change. Our [bug policy](https://docs.mia-platform.eu/release-notes/info/bug_policy)
explains how we rank problems by severity.

If your organization has a support agreement, its hours and response times apply. Otherwise we answer Monday to Friday, 9:00 to 18:00
Central European Time, except Italian public holidays, within 2 working days.

You can also ask your AI assistant to report a Mia-Platform problem, where your Mia-Platform has problem reports turned on. It shows you the
report first and sends it only if you agree.

## What to include

- What you were doing, what you expected, and what happened
- The time, and the exact error message
- The project name, and the AI assistant and plugin version you use

**Never send passwords, tokens, keys or personal data.**

## Common problems

**The assistant cannot find Mia-Platform's tools.** In Claude Code, run `/mcp`, choose **mia-platform** and sign in. In the
Claude apps, open your connectors, disconnect Mia-Platform and connect it again.

**You get error 401, or sign-in repeats.** In Claude Code, run `/mcp`, choose **mia-platform**, then **Clear
authentication**, and sign in again.

**You cannot sign in.** You need an account with access to Mia-Platform. Ask your organization's administrator.

**A preview does not start.** In Claude Code, run `/mia-platform:fix-preview`. In other assistants, ask: "Check why my
Mia-Platform preview does not start."

**The tools appear twice.** The plugin or connector is installed more than once. Keep one copy and remove the other.

## Remove the plugin

In Claude Code:

```
claude plugin uninstall mia-platform@<marketplace>
```

Replace `<marketplace>` with the name shown by `claude plugin list`. In the Claude apps, disconnect Mia-Platform in your connectors.
This does not delete your Mia-Platform projects.

## Policies

- [Privacy Policy](https://mia-platform.github.io/mia-platform-plugin/privacy.html)
- [Terms of Service](https://mia-platform.github.io/mia-platform-plugin/terms.html)
