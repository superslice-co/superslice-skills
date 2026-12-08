# Superslice skills

An agent skill that teaches your coding agent to integrate the [Superslice](https://superslice.co) slicing API. Your agent learns to look up exact printer, process and filament names from the catalogue, keep the API key on your server, slice an upload, wait for the result or verify the signed callback, and show the customer a price, a print time and the grams of filament.

It works with Claude Code, Codex, Cursor and any agent that reads `SKILL.md` files.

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

## Links

- [Docs](https://docs.superslice.co)
- [API reference](https://docs.superslice.co/api/post-slices)
- [SDKs](https://docs.superslice.co/sdks)

MIT licence.
