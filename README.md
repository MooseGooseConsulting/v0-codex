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

Start the connection with:

```sh
codex mcp login v0
```

Sign in to v0 in the browser, choose the account or team you want to use, and approve access. Codex discovers OAuth and dynamic client registration from Vercel's server. You can connect without creating an API key.

Open a new Codex chat with **v0 for Codex** enabled. If a running desktop session still shows the server as disconnected, reopen Codex after signing in.

Try a read-only request first:

> Use v0 to list my five most recent chats.

Codex sends v0 tool requests and their inputs directly to Vercel. Creating or continuing a generation can consume v0 credits for the connected account or team.
