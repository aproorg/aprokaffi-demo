# Phase 1 — Bare API

The starting point for this workshop: `DemoTaskApi`, a plain .NET 9 minimal API, with no
GitHub Copilot setup at all — no `.github/copilot-instructions.md`, no `.vscode/mcp.json`,
no custom agents, skills or instructions.

## Try it yourself

From this bare state, prompt Copilot:

> Please init a new copilot-instructions.md in the phase 1 project

To connect Copilot to Jira, add the Atlassian MCP server from a terminal, then sign in
with `/mcp` inside Copilot. Keep the name `jira`: the agents in later phases use its
tools as `jira/*`.

```shell
copilot mcp add --transport http jira https://mcp.atlassian.com/v1/mcp
```

These two steps produce the starting point for [phase 2](../phase-2/README.md): a documented
project with a live Jira MCP connection, but still no reusable Copilot setup.

Then, from this same state:

> ok please use the mcp to read the ticket and implement it https://programm.jira.com/browse/GENAI-1805

(replace the ticket with your own) to see the ticket implemented directly, by hand, with
no skill or agent involved — the baseline every later phase improves on.
