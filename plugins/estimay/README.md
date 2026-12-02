# Estimay for Claude Code

A Claude Code plugin with [Estimay](https://estimay.io)'s MCP server and a skill for running planning poker the right way round: the assistant prepares the room and records the outcome; the team votes.

```
/plugin marketplace add grynyk/estimay-claude
/plugin install estimay@estimay
```

Then run `/mcp`, pick **estimay** and allow it in your browser (read only, or read and write). Then ask, for example:

- _"Set up Thursday's planning poker room with our next sprint from Jira."_
- _"Sit in on our planning room and play along until we are done."_
- _"Write the estimates from today's room back to Jira and tell me where we disagreed."_

It can look through the Jira, Linear, Trello, Asana or GitHub account a room is connected to, import a sprint, run the rounds, take a seat of its own marked AI, find what similar finished stories were estimated at, and write the agreed estimates back. Nobody, Claude included, sees the team's cards before the reveal.

What it can do, and how sign-in works: [estimay.io/developers](https://estimay.io/developers). Disconnect at [estimay.io/connect/assistant](https://estimay.io/connect/assistant).
