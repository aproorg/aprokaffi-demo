# Phase 1 — Bare API

The starting point for this workshop: `DemoTaskApi`, a plain .NET 9 minimal API, with no
Claude Code setup at all — no `CLAUDE.md`, no `.mcp.json`, no skills or agents.

## Try it yourself

From this bare state, prompt:

> Please init a new instruction.md in the phase 1 project

If the Atlassian MCP isn't connected in your Claude Code yet, also add it (this prompt is
not part of the live-demo notes; replace the ticket with your own):

> now please add to the local claude settings in this project a connection to the
> atlassian mcp so I can call this ticket https://programm.jira.com/browse/GENAI-1805

Those prompts produce the starting point for [phase 2](../phase-2/README.md): a documented
project with a live Jira MCP connection, but still no reusable Claude setup.

Then, from this same state:

> ok please use the mcp to read the ticket and implement it https://programm.jira.com/browse/GENAI-1805

(replace the ticket with your own) to see the ticket implemented directly, by hand, with
no skill or agent involved — the baseline every later phase improves on.
