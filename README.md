# Estimay for Claude Code

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/grynyk/estimay-claude)
[![mcptry](https://mcptry.com/badge/io.estimay/estimay)](https://mcptry.com/servers/io.estimay/estimay)

The Claude Code plugin marketplace for [Estimay](https://estimay.io), free planning poker. The `estimay` plugin connects Claude Code to Estimay's MCP server and adds a skill for running planning poker the right way round: the assistant prepares the room and records the outcome; the team votes.

## What is Estimay?

Estimay is a planning poker (scrum poker) app for agile teams. People join a room from a link, with no sign-up, and vote with hidden cards, live or in their own time. Every feature is free today.

With the plugin, Claude Code can:

- set up a room and import a whole sprint, list or milestone from Jira, Linear, Trello, Asana or GitHub;
- run the rounds, and follow a meeting as it goes on;
- sit in with a seat of its own, marked AI, whose card, reason and confidence stay face down until the reveal;
- find finished stories like one, with what they were estimated at;
- say where the team's votes were far apart, and write the agreed estimates back to the tracker.

Nobody, the assistant included, sees the team's cards before the reveal.

This repository holds the plugin, which is open source (MIT). The Estimay app and its MCP server are a hosted service and are not open source.

- Main site: https://estimay.io
- Every tool, prompt and the sign-in: https://estimay.io/developers
- MCP server endpoint: https://estimay.io/api/mcp
- Assistant connections (manage or disconnect): https://estimay.io/connect/assistant

## Install

```
/plugin marketplace add grynyk/estimay-claude
/plugin install estimay@estimay
```

After marketplace approval (official directory), install with:

```
/plugin install estimay@claude-plugins-official
```

Then run `/mcp`, pick **estimay** and allow it in your browser (read only, or read and write).

Not using Claude Code's plugins? Add the server on its own:

```
claude mcp add --transport http estimay https://estimay.io/api/mcp
```

It works in any MCP client that supports remote servers with OAuth (claude.ai custom connectors, Cursor, VS Code, ChatGPT). What it can do and how sign-in works: [estimay.io/developers](https://estimay.io/developers). Disconnect an assistant at [estimay.io/connect/assistant](https://estimay.io/connect/assistant).

Questions or problems: hello@estimay.io.

## Publishing notes

- Submit the MCP server separately as an MCP connector (not as a plugin bundle). Use: https://estimay.io/api/mcp
- Bump `version` in `plugins/estimay/.claude-plugin/plugin.json` on every release before merge to main.
- For fast marketplace updates, configure the GitHub push webhook during submission; otherwise updates are picked up on the scheduled check.

## License

[MIT](LICENSE)
