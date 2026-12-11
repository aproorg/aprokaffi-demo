# Phase 1 — Bare API

The starting point for this workshop: `DemoTaskApi`, a plain .NET 9 minimal API, with no
GitHub Copilot setup at all — no `.github/copilot-instructions.md`, no `.vscode/mcp.json`,
no custom agents, skills or instructions.

## Try it yourself

From this bare state, prompt Copilot:

> Please init a new copilot-instructions.md in the phase 1 project

If the Atlassian MCP isn't connected in your Copilot yet, also add it (this prompt is not
part of the live-demo notes; replace the ticket with your own):

> now please add an atlassian MCP server to this project's MCP configuration so I can call
> this ticket https://programm.jira.com/browse/GENAI-1805

The file Copilot writes depends on where you run it: VS Code reads `.vscode/mcp.json`,
while Copilot CLI reads `.mcp.json` or `.github/mcp.json` (and a user-level server added
with `copilot mcp add`). Workspace servers load only for trusted folders.

Those prompts produce the starting point for [phase 2](../phase-2/README.md): a documented
project with a live Jira MCP connection, but still no reusable Copilot setup.

Then, from this same state:

> ok please use the mcp to read the ticket and implement it https://programm.jira.com/browse/GENAI-1805

(replace the ticket with your own) to see the ticket implemented directly, by hand, with
no skill or agent involved — the baseline every later phase improves on.
