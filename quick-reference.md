# Quick Reference — Commands You'll Actually Use

## Daily Commands

```bash
# Check if your agent is running
openclaw gateway status

# Start it if it's not
openclaw gateway start

# Open the dashboard (browser UI)
openclaw dashboard

# View logs if something's wrong
openclaw logs
```

## Configuration

```bash
# Re-run setup wizard (reconfigure anything)
openclaw configure

# Add a new channel (WhatsApp, Telegram, etc.)
openclaw configure --section channels

# View your current config
openclaw config get
```

## Authentication (ChatGPT Pro)

```bash
# Re-authenticate (do this if you get 401 errors)
openclaw models auth login --provider openai-codex

# Check model status
openclaw models status

# List available models
openclaw models list
```

## Skills

```bash
# Browse available skills
openclaw skills list

# Install a skill
openclaw skills install [skill-name]

# List installed skills
openclaw skills list --installed
```

## Agents

```bash
# List configured agents
openclaw agents list

# Add Codex
openclaw agents add codex

# Run a one-shot agent command
openclaw agent --message "What's on my plate today?"
```

## Memory & Workspace

```bash
# Open your workspace
open ~/.openclaw/workspace

# Your workspace files
~/.openclaw/workspace/SOUL.md       # Agent personality
~/.openclaw/workspace/USER.md       # About you
~/.openclaw/workspace/MEMORY.md     # Long-term memory
~/.openclaw/workspace/AGENTS.md     # Operating rules
~/.openclaw/workspace/learnings.md  # Lessons learned
~/.openclaw/workspace/memory/       # Daily logs
```

## Gateway Management

```bash
openclaw gateway start    # Start the gateway
openclaw gateway stop     # Stop it
openclaw gateway restart  # Restart after config changes
openclaw gateway status   # Check if it's running
```

## Troubleshooting

```bash
# Full system health check
openclaw doctor

# Detailed logs
openclaw logs --follow

# Reset everything (nuclear option)
openclaw gateway stop && openclaw onboard
```

---

## The ChatGPT Co-Pilot Rule

**Any time you see an error:**

1. Copy the full error text
2. Open ChatGPT desktop → new chat
3. Say: *"I'm setting up OpenClaw. Got this error: [paste]. Fix?"*
4. Paste the fix back into terminal

Simple. Fast. Works every time.
