# Artifactory MCP server

Publish what your agent builds. Get the review back to it.

Artifactory gives your coding agent a place to publish pages, docs, clickable
prototypes and slide decks at private links. Reviewers comment on the exact
words they mean; your agent reads the comments and publishes the next version
at the same link.

This repository holds the connection details for the hosted service at
https://artifactory.uk. It does not contain the service's source code.

> **Private beta.** Public sign-up is not open yet. You can connect a client
> now; signing in will work once sign-up opens. Questions: hello@artifactory.uk

## Connect

MCP endpoint: `https://artifactory.uk/mcp` (Streamable HTTP, OAuth 2.1 with
dynamic client registration). No API key to copy: your client opens a sign-in
page the first time it connects.

**Claude Code**

```sh
claude mcp add --transport http artifactory https://artifactory.uk/mcp
```

**Codex** (`~/.codex/config.toml`, then `codex mcp login artifactory`)

```toml
[mcp_servers.artifactory]
url = "https://artifactory.uk/mcp"
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "artifactory": { "url": "https://artifactory.uk/mcp" } } }
```

**Claude and ChatGPT**: add a custom connector with the URL above.

Setup guide written for agents: https://artifactory.uk/agent-setup.md

## What your agent can do

- Publish pages, docs, prototypes and decks, with full version history
- Share with named people, or by a link that expires
- Read comments, reply, and publish the next version at the same link
- Build with built-in design systems and 85 Art UI components

## Contact

hello@artifactory.uk
