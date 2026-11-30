# v0 for Codex

An independent Codex plugin that connects to [Vercel's official v0 MCP server](https://v0.app/docs/api/v2/guides/mcp-server). Codex can list and resume v0 chats, generate and edit apps, read files, and fetch preview links using your v0 account or team.

## Install

With a recent Codex CLI, run:

```sh
codex plugin marketplace add MooseGooseConsulting/v0-codex
codex plugin add v0@v0-codex
```

In Codex desktop, the registered marketplace also appears in **Plugins** as **v0 for Codex**. Reopen Codex if the source or installed plugin does not appear immediately.

## Connect and try it

Open a new Codex chat with **v0 for Codex** enabled. When Codex asks you to connect, sign in to v0 in the browser, choose the v0 account or team you want to use, and approve access. The plugin uses OAuth with dynamic client registration, so you can connect without creating an API key.

Try a read-only request first:

> Use v0 to list my five most recent chats.

Codex sends v0 tool requests and their inputs directly to Vercel. Creating or continuing a generation can consume v0 credits for the connected account or team.
