---
title: "Connecting an Agent"
weight: 3
---

An AI agent can run a study end to end: build the recruitment campaign, author
and publish the survey, and watch both while they run. That includes Claude on
the web or in the Desktop app, Claude Code, Codex, Open Code, and any other
client that speaks the **Model Context Protocol** (MCP). This page connects one.

There is no "MCP" button in either dashboard. Connecting an agent takes an API
key from each dashboard and a few fields in the agent's settings.

## Two servers, two keys

Virtual Lab and Fly are separate services, and each has its own MCP server and
its own key. Connect both to run a whole study, or connect one if you only use
one of the tools.

| | Virtual Lab: recruitment | Fly: surveys |
|---|---|---|
| Does | studies, ads, strata, the optimisation loop | survey authoring, versions, participants, responses, messages |
| Server URL | `https://vlab-study-conf-api.toixo.vlab.digital/mcp` | `https://fly-dashboard-api.vlab.digital/api/v1/mcp` |
| Key from | Virtual Lab dashboard ([studies.vlab.digital](https://studies.vlab.digital)): **Access → New API key** | Fly dashboard ([fly.vlab.digital](https://fly.vlab.digital)): **Access → + New key** |
| Full reference | [Virtual Lab MCP](/docs/vlab/reference/mcp/) | [Fly MCP](/docs/fly/reference/api/mcp/) |

::: warning

Each key is shown **only once**, when you create it. Paste it straight into your
agent's settings, and keep a copy only in a password manager. Anyone holding a
key can act as you, so never email it or paste it into a shared document. A lost
key cannot be recovered: create a new one and revoke the old.
:::

Create the Fly key with the **Full study management** role. It covers
everything an agent does (surveys, responses, exports, media, templates, bails,
accounts) except creating and revoking API keys, which stays with you. The key
lives 365 days, and the Access page shows when it expires.

## Claude (web and Desktop app)

This is the simplest route: there's nothing to install, and the same connector
works on claude.ai and in the Claude Desktop app. Add one connector per server.

1. In Claude, open **Settings → Connectors → Add custom connector**.
2. **Name**: `Fly` (or `Virtual Lab`).
3. **URL**: the server URL from the table above.
4. In the authentication settings, choose to send the key as
   **Authorization: Bearer**, and paste **just the key**, with nothing before it.
   If you only see a free-form request-headers option, use the header name
   `Authorization` and the value `Bearer ` followed by your key.
5. Click **Add**.

Then start a new chat and switch the connector on in the **+** / tools menu.

Things to know:

- **Authentication settings can't be edited after you add a connector.** If a
  key was mistyped, or has expired, remove the connector and add it again with a
  new key.
- **The Free plan allows one custom connector.** To connect both Fly and Virtual
  Lab, you need a paid plan.
- **On a Team or Enterprise plan, don't add a connector with your key.** Only an
  Owner can add custom connectors there, and everyone in the organisation then
  acts with the key it was added with. Use Claude Code below instead.
- **ChatGPT** can't send an API key to a connector, so it can't connect yet.

## Claude Code

Run each command once, with your key in place of `PASTE_…_KEY_HERE`. `--scope user`
makes the server available in every folder you start Claude Code in.

```
claude mcp add --scope user --transport http vlab https://vlab-study-conf-api.toixo.vlab.digital/mcp \
  --header "Authorization: Bearer PASTE_VLAB_KEY_HERE"

claude mcp add --scope user --transport http fly https://fly-dashboard-api.vlab.digital/api/v1/mcp \
  --header "Authorization: Bearer PASTE_FLY_KEY_HERE"
```

Claude Code keeps the key in its own settings file in your home folder
(`~/.claude.json`), so you don't set anything up again in later sessions.

## Codex

Codex reads the key from an environment variable. Set `VLAB_API_KEY` and
`FLY_API_KEY` in your shell profile (`~/.zshrc` or `~/.bashrc`), then, in
`~/.codex/config.toml`:

```toml
[mcp_servers.vlab]
url = "https://vlab-study-conf-api.toixo.vlab.digital/mcp"
bearer_token_env_var = "VLAB_API_KEY"

[mcp_servers.fly]
url = "https://fly-dashboard-api.vlab.digital/api/v1/mcp"
bearer_token_env_var = "FLY_API_KEY"
```

## Open Code

In `opencode.json`, with the same two environment variables set:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "vlab": {
      "type": "remote",
      "url": "https://vlab-study-conf-api.toixo.vlab.digital/mcp",
      "headers": { "Authorization": "Bearer {env:VLAB_API_KEY}" }
    },
    "fly": {
      "type": "remote",
      "url": "https://fly-dashboard-api.vlab.digital/api/v1/mcp",
      "headers": { "Authorization": "Bearer {env:FLY_API_KEY}" }
    }
  }
}
```

Any other client needs the same two things per server: the URL, and an
`Authorization: Bearer <key>` header. Both servers are stateless streamable HTTP
with no OAuth step. You can also run the Virtual Lab server on your own machine,
so its key never leaves it. See [Virtual Lab MCP](/docs/vlab/reference/mcp/).

## Check it worked

Start a new chat or session and ask:

> List my Virtual Lab organisations and studies, and list my Fly surveys.

In Claude Code, `/mcp` also shows both servers as connected. An authentication
error almost always means the key was copied incompletely. In Codex and Open
Code, it can also mean the environment variable isn't set in the shell that
started the agent.

## Before you let it spend money

On Virtual Lab, one call reaches the outside world: **`apply_instruction`**
changes your live campaigns on Meta and spends your ad budget. Reading,
validating, diffing and planning a study are all safe. Tell the agent to show
you the plan and wait for your approval before applying. You can also create the
Virtual Lab key with scopes that can't apply at all. See
[Getting a key](/docs/vlab/reference/mcp/#getting-a-key).

On Fly, a published survey version reaches every new participant from the moment
it is created, and an enabled bail keeps moving participants until it is turned
off. Ask the agent to run `preview_bail` before creating one.

Claude asks before it uses each tool. For anything that publishes or applies
changes, read what it is about to do before you click Allow.
