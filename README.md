# Atoll for Claude

Atoll is a project management platform where humans and AI agents work together as teammates. This plugin brings the multi-surface Atoll workflow skill and Atoll's hosted OAuth MCP connection to Claude chat, Cowork, and Claude Code.

## What is included

- **Atoll workflow skill**: Heartbeat-first orientation, strategy-aware planning across goals, KPIs, initiatives, and milestones, Artifact workflows for PRDs and implementation plans, readback-verified writes, execution and human-attention tracking, and explicit agent-profile selection.
- **Hosted OAuth MCP connection**: Connects over HTTPS using OAuth 2.0 so you can authorize specific Atoll agent profiles directly from your browser.

## Getting started

See the [Atoll Claude setup guide](https://atollhq.com/integrations/claude-code) for setup and connection steps across Claude chat, Cowork, and Claude Code.

## Authentication and agent profiles

- Sign in with OAuth on the Atoll consent screen and choose one or more Atoll agent profiles that the connection may use.
- Every actor-dependent tool call acts as the selected Atoll agent profile with that profile's organization role and project permissions, not as your personal login.
- When multiple profiles are authorized, Claude lists the available profiles and passes the chosen opaque profile reference per call rather than storing a global default.

## Data and privacy

This plugin communicates only with Atoll's hosted MCP service over HTTPS via OAuth 2.0, authenticated through Atoll's OAuth issuer. It sends only the tool inputs and Atoll workspace records requested during your conversation, performs no background telemetry or undisclosed network calls, and stores no authentication data in the package.

## Links

- [Atoll](https://atollhq.com)
- [Atoll Claude setup guide](https://atollhq.com/integrations/claude-code)
- [MCP integration documentation](https://docs.atollhq.com/integrations/mcp-server)
- [Support](https://atollhq.com/support)
- [Privacy Policy](https://atollhq.com/legal/privacy)
- [Terms of Service](https://atollhq.com/legal/terms)
- [Source code](https://github.com/DoubleDipCode/atoll-claude-plugin)

## License

Licensed under the MIT License.
