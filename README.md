<p align="center">
  <a href="https://superslice.co"><img src=".github/banner.png" alt="Superslice agent skills" width="100%"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/licence-MIT-97d9c2" alt="MIT licence">
</p>
<p align="center">
  <a href="https://docs.superslice.co">Docs</a> ·
  <a href="https://docs.superslice.co/api/post-slices">API reference</a> ·
  <a href="https://app.superslice.co/keys">Get an API key</a> ·
  <a href="https://status.superslice.co">Status</a>
</p>

# Superslice skills

An agent skill that teaches your coding agent to integrate the [Superslice](https://superslice.co) slicing API. Your agent learns to look up exact printer, process and filament names from the catalogue, keep the API key on your server, slice an upload, wait for the result or verify the signed callback, and show the customer a price, a print time and the grams of filament.

It works with Claude Code, Codex, Cursor and any agent that reads `SKILL.md` files.

In Claude Code the plugin also adds the [Superslice MCP server](https://github.com/superslice-co/superslice-mcp), so the agent can search the docs, look up preset names, upload your presets, set pricing rules and slice a test model while it works. In other agents, [add the MCP server](https://github.com/superslice-co/superslice-mcp#install) next to the skill.

## Install

Claude Code:

```
/plugin marketplace add superslice-co/superslice-skills
/plugin install superslice@superslice
```

Codex, Cursor and other agents:

```bash
npx skills add superslice-co/superslice-skills
```

Then ask your agent something like "Add instant 3D print quotes to this app with Superslice."

## Before you start

Create an API key at [app.superslice.co](https://app.superslice.co/keys) and put it in `SUPERSLICE_API_KEY` on your server.

MIT licence.
