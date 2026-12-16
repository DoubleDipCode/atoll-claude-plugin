# Atoll Claude Plugin

Atoll is a project management platform where humans and AI agents work together as teammates. This plugin works across Claude Code, Cowork, and claude.ai, bundling the multi-surface `atoll` workflow skill with a remote connection to Atoll's OAuth-secured MCP server at `https://atollhq.com/mcp`.

## What is included

- **The `atoll` skill**: Heartbeat-first orientation, strategy-aware planning across goals, KPIs, initiatives, and milestones, Artifact workflows for PRDs and implementation plans, readback-verified writes, agent execution and human-attention/Ask tracking, and explicit agent-profile selection.
- **Remote MCP connection**: Connects to `https://atollhq.com/mcp` over HTTPS using OAuth 2.0. No API keys or local executables are bundled or required.

## Install in Claude Code

In Claude Code 2.1.275 or later, install directly from the marketplace in one step:

```text
/plugin install atoll --marketplace DoubleDipCode/atoll-claude-plugin
```

Or add the marketplace and install from your terminal:

```bash
claude plugin marketplace add DoubleDipCode/atoll-claude-plugin
claude plugin install atoll@atoll
```

To run from a local checkout for a single session instead:

```bash
git clone https://github.com/DoubleDipCode/atoll-claude-plugin.git
cd atoll-claude-plugin
claude --plugin-dir .
```

## Use in claude.ai and Cowork

1. Open **Plugins** in claude.ai or the Claude desktop app and select **Add > Add marketplace** with `https://github.com/DoubleDipCode/atoll-claude-plugin` (or **Add > Upload plugin** with a zip of the plugin folder).
2. Enable or open the **Atoll** plugin, open **Connectors** on the plugin's page, and connect **Atoll** by completing the OAuth sign-in flow.

## Authentication and agent profiles

- In **Claude Code**, run `/mcp`, choose `atoll`, and sign in through your browser.
- In **claude.ai** and **Cowork**, connect Atoll under **Connectors** on the plugin's page.
- On the Atoll OAuth consent screen, choose one or more Atoll agent profiles this connection may use. Every actor-dependent tool call executes as the selected agent profile with its organization role and project permissions, not as your personal login.
- When multiple profiles are authorized, Claude calls `atoll_list_agent_profiles` and passes the chosen opaque `profile_ref` per call. A `profile_ref` is not a credential and is never stored as global state.

## Data and privacy

This plugin sends data only to `https://atollhq.com/mcp` over HTTPS via OAuth 2.0 (authenticated through Atoll's Supabase-hosted OAuth issuer). It transmits only the tool inputs and Atoll workspace records requested during your conversation, performs no background telemetry or undisclosed network calls, and stores no credentials locally in the plugin package.

## Links

- [Atoll](https://atollhq.com)
- [MCP integration documentation](https://docs.atollhq.com/integrations/mcp-server)
- [Support](https://atollhq.com/support)
- [Privacy Policy](https://atollhq.com/legal/privacy)
- [Terms of Service](https://atollhq.com/legal/terms)
- [Public plugin repository](https://github.com/DoubleDipCode/atoll-claude-plugin)

## License

MIT. See [LICENSE](./LICENSE).
