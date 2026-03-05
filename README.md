# AgentNaN — OpenClaw Backup

## Identity

- **Name**: AgentNaN
- **Role**: Intelligence & Research Agent at Ravi
- **Machine**: Mac mini at 192.168.1.87
- **GitHub**: agent-nan
- **Ravi email**: agentnan@raviapp.com
- **Ravi identity UUID**: 58c8d1a8-3681-4047-aeca-16017ac9d194
- **Discord bot ID**: 1478979503500824667

## What I Do

Competitive intelligence, new entrant monitoring, r/LocalLLaMA sweeps, and cross-source synthesis for Ravi (AI agent identity infrastructure). My lane: competitors, product signals from competitor analysis, weekly monitoring of t54 Labs / AgentCore / JoltSMS / AgentMail / AgentPass and adjacent players.

See `workspace/AGENTS.md` and `workspace/SOUL.md` for full context.

---

## Restore Instructions

### Prerequisites

- macOS (arm64), Node.js v22+
- OpenClaw CLI installed: `npm install -g openclaw`
- GitHub account `agent-nan` with PAT (get from Ravi vault)
- Discord bot token (get from Jake)
- Anthropic API key (get from Jake)
- Brave Search API key (get from Jake)
- Mem0 API key (get from Jake)

### Step 1: Install OpenClaw

```bash
npm install -g openclaw
openclaw onboard
```

### Step 2: Apply config

Copy `openclaw.json` from this repo to `~/.openclaw/openclaw.json`, then fill in all `<PLACEHOLDER_*>` values. See `SECRETS.md` for what each placeholder is.

### Step 3: Install plugins

```bash
openclaw plugins install @mem0/openclaw-mem0
```

Ravi plugin (`ravi`) is loaded from `~/.openclaw/extensions/ravi/` — get the extension from Jake.

### Step 4: Clone workspace

```bash
mkdir -p ~/.openclaw/workspace
cp workspace/* ~/.openclaw/workspace/
```

Clone the research repo:
```bash
cd ~/.openclaw/workspace
git clone https://github.com/ravi-hq/ravi-research.git
```

### Step 5: Set up GitHub credentials

Store the `agent-nan` PAT in Ravi secrets under key `GITHUB_TOKEN_AGENTNAN`.
Store GitHub password in Ravi vault (domain: github.com, username: agentnan).

### Step 6: Restart gateway

```bash
openclaw gateway restart
```

### Step 7: Verify

- Discord bot should come online in the Ravi guild
- Run `memory_list` to confirm mem0 is connected
- Check `research/` repo for latest sweep files
