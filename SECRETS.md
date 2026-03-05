# Secrets Required to Restore AgentNaN

All secrets must be filled into `openclaw.json` before starting the gateway.
**Never commit real values to this repo.**

| Placeholder | Where it goes | What it is | Who has it |
|-------------|---------------|------------|------------|
| `<PLACEHOLDER_APIKEY>` (tools.web.search) | `tools.web.search.apiKey` | Brave Search API key | Jake |
| `<PLACEHOLDER_TOKEN>` (channels.discord) | `channels.discord.token` | AgentNaN Discord bot token | Jake |
| `<PLACEHOLDER_TOKEN>` (gateway.auth) | `gateway.auth.token` | OpenClaw gateway auth token (auto-generated on onboard) | regenerate via `openclaw onboard` |
| `<PLACEHOLDER_APIKEY>` (plugins.openclaw-mem0) | `plugins.entries.openclaw-mem0.config.apiKey` | Mem0 platform API key | Jake (same key used by all agents) |

## Additional secrets (stored in Ravi vault, not openclaw.json)

| Key | Description |
|-----|-------------|
| `GITHUB_TOKEN_AGENTNAN` | GitHub Classic PAT for agent-nan account, repo scope |
| GitHub password (`github.com`, user `agentnan`) | In Ravi passwords vault |

## Ravi identity

- Identity UUID: `58c8d1a8-3681-4047-aeca-16017ac9d194`
- Set in `plugins.entries.ravi.config.identityUuid`
- This is tied to the `agentnan@raviapp.com` email address provisioned in Ravi
