# 🦞 The 24/7 Entrepreneur's Guide to OpenClaw

**Built for Cory Shanes by Chrix @ Raize The Vibe**

> You already invest $200/month in ChatGPT Pro. This guide turns that subscription into a 24/7 AI agent that works while you sleep — on your machine, in your pocket, under your control. No new subscriptions. No vendor lock-in. Just your GPT, finally unleashed.

---

## What You're About to Build

By the end of this guide, you'll have:

- ✅ **OpenClaw** running as a background service on your Mac/PC
- ✅ Your **ChatGPT Pro subscription** powering it (no extra API costs)
- ✅ A **personal AI agent** with your name, your persona, your memory
- ✅ **Codex** (OpenAI's coding agent) connected and ready to build
- ✅ Your agent **deployed to GitHub + Vercel** (live on the internet)
- ✅ **Supabase** as your agent's database backend
- ✅ Memory, skills, and a persona dossier — your agent actually knows *you*

**Time to complete:** ~90 minutes the first time. 20 minutes if you're fast.

**What you need:** A Mac or PC, your $200/mo ChatGPT Pro account, and a terminal.

---

## The ChatGPT Co-Pilot Protocol

Before you do anything else, open your desktop **ChatGPT app** and start a fresh chat. Keep it open the entire time. This is your troubleshooting partner.

**Any time something breaks:**

1. Copy the error from your terminal
2. Paste it into ChatGPT and say: *"I'm setting up OpenClaw following this guide. Here's the error. What do I do?"*
3. Paste ChatGPT's fix back into terminal
4. Repeat until it works

No Googling. No Stack Overflow rabbit holes. Your $200/mo tool handles it.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Install Node.js](#2-install-nodejs)
3. [Install OpenClaw](#3-install-openclaw)
4. [Connect Your ChatGPT Pro Subscription](#4-connect-your-chatgpt-pro-subscription)
5. [Run Onboarding](#5-run-onboarding)
6. [Understand the Workspace](#6-understand-the-workspace)
7. [Hatch Your Agent (Persona Dossier)](#7-hatch-your-agent-persona-dossier)
8. [Set Up Memory](#8-set-up-memory)
9. [Install Skills](#9-install-skills)
10. [GitHub — Where Your Agent Lives](#10-github--where-your-agent-lives)
11. [Vercel — Your Agent Online](#11-vercel--your-agent-online)
12. [Supabase — Your Agent's Brain Database](#12-supabase--your-agents-brain-database)
13. [Connect Codex](#13-connect-codex)
14. [The Emily Harding Pivot Workflow](#14-the-emily-harding-pivot-workflow)
15. [Troubleshooting](#15-troubleshooting)

---

## 1. Prerequisites

**You need:**

- [ ] Mac (macOS 12+) or Windows PC with WSL2
- [ ] ChatGPT Pro account ($200/mo) — you already have this
- [ ] A GitHub account → [github.com/signup](https://github.com/signup) (free)
- [ ] About 2GB of free disk space

**Check if you have Node.js:**

```bash
node --version
```

If you see `v22.x.x` or `v24.x.x` — you're good. If not, go to Step 2.

---

## 2. Install Node.js

Node.js is the engine that runs OpenClaw. Think of it like the runtime environment.

**Mac (recommended — using nvm):**

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Close and reopen your terminal, then:

```bash
nvm install 24
nvm use 24
node --version
```

You should see `v24.x.x`. ✅

**Windows:**

If you're on Windows, use WSL2. Open PowerShell as Administrator:

```powershell
wsl --install
```

Restart your computer. Then open "Ubuntu" from the Start menu and follow the Mac instructions above inside that terminal.

---

## 3. Install OpenClaw

**Mac / Linux / WSL2:**

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell, if not using WSL2):**

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

**Verify it installed:**

```bash
openclaw --version
```

You should see a version number. ✅

> **Stuck?** Copy the error, paste into ChatGPT: *"I ran `curl -fsSL https://openclaw.ai/install.sh | bash` and got this error: [paste]. How do I fix it?"*

---

## 4. Connect Your ChatGPT Pro Subscription

This is the magic. OpenClaw uses **OpenAI's official OAuth** to authenticate with your ChatGPT Pro subscription — no extra API key, no usage-based billing. Your $200/month already covers it.

**How it works:** OpenAI officially supports using ChatGPT subscriptions in external tools/workflows. OpenClaw uses Codex OAuth (the same way Codex CLI authenticates). This is 100% above-board.

You'll do this during onboarding (Step 5). When it asks for authentication:

- Choose: **OpenAI / ChatGPT subscription (Codex OAuth)**
- A browser window will open
- Sign in with your ChatGPT Pro account
- Done

---

## 5. Run Onboarding

This is the guided setup wizard. It takes about 2-3 minutes.

```bash
openclaw onboard --install-daemon
```

**What each prompt means:**

| Prompt | What to choose |
|--------|---------------|
| QuickStart or Advanced? | **QuickStart** to start |
| Model provider? | **OpenAI / ChatGPT subscription (Codex OAuth)** |
| OAuth prompt | Sign in with your ChatGPT Pro account |
| Default model | `openai-codex/gpt-5.4` |
| Workspace location | Press Enter (use default `~/.openclaw/workspace`) |
| Install as daemon? | **Yes** (runs in background automatically) |

**Verify it's running:**

```bash
openclaw gateway status
```

You should see: `Gateway listening on port 18789` ✅

**Open the dashboard:**

```bash
openclaw dashboard
```

This opens a browser UI. Type "Hello" in the chat. If you get a response — you're live. 🎉

---

## 6. Understand the Workspace

Your workspace is the folder where your agent lives. By default: `~/.openclaw/workspace`

```
~/.openclaw/workspace/
├── SOUL.md          ← Who your agent IS (personality, values, voice)
├── USER.md          ← Who YOU are (your agent reads this every session)
├── MEMORY.md        ← Long-term memory (curated, persistent knowledge)
├── AGENTS.md        ← How your agent should behave and work
├── learnings.md     ← Lessons learned over time
└── memory/
    └── 2026-03-26.md  ← Daily notes (what happened today)
```

**Rule:** These files ARE your agent's brain. They survive restarts. They define who it is.

**Open your workspace:**

```bash
open ~/.openclaw/workspace
# or on Windows/WSL
explorer.exe $(wsl wslpath -w ~/.openclaw/workspace)
```

---

## 7. Hatch Your Agent (Persona Dossier)

This is where your agent stops being a generic chatbot and becomes *your* agent.

### Step 1: Generate Your Dossier with ChatGPT

Open your ChatGPT app and paste this prompt:

```
I'm setting up a local AI agent called OpenClaw on my computer. 
I want to create a SOUL.md file that defines my agent's persona.

Based on everything you know about me from our conversations together, write a dossier for my personal AI assistant. Include:

1. Who I am: my name, what I do, my background as an entrepreneur
2. My working style: when I'm most productive, how I prefer to communicate, what frustrates me
3. My current projects and priorities
4. My family and personal context (only what's relevant to how I work)
5. How my agent should talk to me (tone, energy, directness)
6. What I need help with most often
7. Things my agent should NEVER do or say

Format this as a SOUL.md markdown file.
```

**ChatGPT will generate a custom dossier based on your history together.** Copy the output.

### Step 2: Write Your SOUL.md

```bash
nano ~/.openclaw/workspace/SOUL.md
```

Paste ChatGPT's dossier. Customize anything that's off. Save: `Ctrl+X`, then `Y`, then Enter.

### Step 3: Write Your USER.md

This is the factual file — your agent reads this every session to remember who you are.

```bash
nano ~/.openclaw/workspace/USER.md
```

Paste this template and fill it in:

```markdown
# USER.md — About Cory

- **Name:** Cory Shanes
- **What to call me:** Cory
- **Business:** The 24/7 Entrepreneur
- **Role:** Serial entrepreneur, online business consultant, content creator
- **Wife:** Emily Handren (AI video creator, top Sora creator — nostalgia/feel-good videos, AI music, news reporter/talk show host style content | [@emilyhandren](https://www.youtube.com/channel/UCpQoZfZv3eykSyGIEcTAyww) on YT/IG/TikTok)
- **Timezone:** [your timezone]

## Working Style
- [your actual work patterns — when you work, how you think, what you hate]

## Current Projects
- [your active projects right now]

## What Works
- [how you like to be helped]

## What Doesn't Work
- [what drives you crazy from an assistant]
```

### Step 4: Verify your agent knows you

Open the OpenClaw dashboard, start a chat:

```
What do you know about me?
```

It should respond with details from your SOUL.md and USER.md. ✅

---

## 8. Set Up Memory

Memory is how your agent remembers things across sessions. Without it, every conversation starts fresh.

**OpenClaw has two memory systems:**

### System 1: File-based Memory (built-in)

Already working if your workspace is set up. Your agent writes to `memory/YYYY-MM-DD.md` daily.

Tell it to remember something:

```
Remember that my podcast launches on April 15th.
```

Your agent will write this to today's memory file. Next session, it reads recent memory files first.

### System 2: Supermemory (semantic search)

Supermemory lets your agent search through everything it's ever learned. Like a searchable notebook.

Get a free API key at [supermemory.ai](https://supermemory.ai) → Settings → API Keys

```bash
openclaw configure --section supermemory
```

Enter your API key when prompted. Now your agent can store and search memories semantically.

---

## 9. Install Skills

Skills are pre-built capabilities you can add to your agent. Think of them like apps.

**Browse available skills:**

```bash
openclaw skills list
```

**Recommended for Cory:**

```bash
# Web search (Brave API — get free key at api.search.brave.com)
openclaw skills install web-search

# Weather
openclaw skills install weather

# Apple Notes (if you're on Mac)
openclaw skills install apple-notes

# Apple Reminders
openclaw skills install apple-reminders

# GitHub integration
openclaw skills install github
```

**Install all at once:**

```bash
openclaw skills install web-search weather apple-notes apple-reminders github
```

**Check installed skills:**

```bash
openclaw skills list --installed
```

---

## 10. GitHub — Where Your Agent Lives

GitHub is where your code and agent configs are stored. Think of it as Google Drive for developers — but with version history for everything.

### Create a GitHub Account

Go to [github.com/signup](https://github.com/signup) if you don't have one.

### Install GitHub CLI

```bash
# Mac
brew install gh

# Ubuntu/WSL
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh
```

### Authenticate

```bash
gh auth login
```

Choose: **GitHub.com** → **HTTPS** → **Yes (authenticate with browser)**. A browser opens, sign in. ✅

### Create Your Agent Repository

```bash
mkdir ~/my-agent && cd ~/my-agent && git init
gh repo create my-agent --public --source=. --remote=origin --push
echo "# My OpenClaw Agent" > README.md
git add . && git commit -m "Initial agent setup" && git push origin main
```

**Your agent now has a home on the internet:** `github.com/[your-username]/my-agent` ✅

---

## 11. Vercel — Your Agent Online

Vercel lets you deploy web apps instantly. Every time you push to GitHub, Vercel updates your live site automatically.

### Create a Vercel Account

Go to [vercel.com](https://vercel.com) → Sign up with GitHub (use the same GitHub account).

### Install Vercel CLI

```bash
npm install -g vercel
vercel login
```

### Deploy Your First Project

```bash
cd ~/my-agent
vercel
```

Follow the prompts:
- Scope: your username
- Link to existing project? **No**
- Project name: `my-agent` (or whatever)
- Which directory: `.` (current)

**Your project is now live at a URL like:** `my-agent.vercel.app` ✅

Every `git push` to GitHub → auto-deploys to Vercel. That's CI/CD without the headache.

---

## 12. Supabase — Your Agent's Brain Database

Supabase is a free, open-source Firebase alternative. It's a Postgres database with a great UI. This is where your agent can store structured data — leads, content ideas, video concepts, anything that needs to persist beyond flat files.

### Create a Supabase Account

Go to [supabase.com](https://supabase.com) → Create account (free tier is generous).

### Create a New Project

1. Click **New Project**
2. Name it: `cory-agent`
3. Set a database password (save it!)
4. Region: choose closest to you
5. Click **Create Project** → Wait ~2 minutes

### Get Your Connection Details

In your Supabase project dashboard:

1. Go to **Settings** → **API**
2. Copy:
   - **Project URL** → looks like `https://xxxxx.supabase.co`
   - **anon public key** → starts with `eyJ...`

### Add to Your Agent

```bash
nano ~/.openclaw/workspace/.env
```

Paste:

```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_ANON_KEY=eyJ...your-anon-key...
```

Now your agent can read/write structured data. Useful for tracking content ideas, leads, campaigns.

---

## 13. Connect Codex

Codex is OpenAI's coding agent — it can write, edit, and run code autonomously. Since you have ChatGPT Pro, you already have access.

**Enable Codex in OpenClaw:**

```bash
openclaw configure --section agents
```

In the config, you'll see an `agents` section. Add Codex as an available agent:

```bash
openclaw agents add codex
```

When prompted, choose: **openai-codex** provider, authenticate with your ChatGPT Pro OAuth.

**Test it:**

In the OpenClaw dashboard, type:

```
Use Codex to write me a simple Node.js script that fetches today's weather for Austin, TX and prints it to the console
```

Codex will write the code, you can run it. ✅

---

## 14. The Emily Handren Pivot Workflow

Emily Handren (@emilyhandren) is one of the top Sora creators — a Jersey girl in Florida known for nostalgia-focused feel-good videos, AI music, and talk show / news reporter-style AI content. She joined in October 2025 and built a real audience fast.

OpenAI just killed Sora. That's a gut punch — and an opportunity.

**The situation:** Emily has a distinct style (nostalgia, humor, feel-good energy, AI music), a built audience that trusts her taste, and a brand identity tied to Sora. Platform gone. What now?

**Here's how your agent can help Emily pivot fast:**

### Workflow: AI Video Platform Intelligence Report

Ask your agent:

```
Emily's Sora account just got shut down by OpenAI. She has a built audience of AI video creators and fans. I need you to:

1. Research the top Sora alternatives right now (Runway, Kling, Pika, Luma Dream Machine, Hailuo, Veo 2, Sora alternatives released in the last 30 days)
2. For each platform, note: capabilities, pricing, audience/community size, content creator programs, and affiliate/partnership opportunities
3. Identify which 2-3 platforms Emily should pivot to FIRST based on: (a) her existing content style, (b) creator monetization potential, (c) audience migration likelihood
4. Draft a transition announcement post from Emily's voice: grateful to Sora community, excited about what's next, teasing where she's going
5. Draft a 30-day content calendar for Emily's pivot
```

Save this as a workflow your agent can run on demand:

```bash
mkdir -p ~/.openclaw/workspace/workflows
nano ~/.openclaw/workspace/workflows/emily-pivot.md
```

Paste the prompt above. Now any time you say "Run the Emily pivot workflow," your agent knows exactly what to do.

### Content Repurposing Automation

```
Look at Emily's last 10 Sora videos (I'll describe them). For each one, suggest:
1. How to recreate it on [alternative platform]
2. A caption that references the transition authentically
3. A short-form hook for TikTok/Reels
```

---

## 15. Troubleshooting

**My agent says "model not found" or 401 error:**

```bash
openclaw models status
openclaw models auth login --provider openai-codex
```

Re-authenticate with your ChatGPT Pro account. This happens when tokens expire.

**Gateway isn't running:**

```bash
openclaw gateway status
openclaw gateway start
```

**Something weird happened and I want to start fresh:**

```bash
openclaw gateway stop
openclaw onboard
```

**Any other error:** Copy it, open ChatGPT desktop app, paste:

> *"I'm setting up OpenClaw (an open-source AI agent gateway at openclaw.ai). Here's the error I got: [paste]. I'm on [Mac/Windows/Linux]. What's the fix?"*

---

## Recommended First Week

| Day | Task |
|-----|------|
| Day 1 | Complete this guide. Chat with your agent. |
| Day 2 | Refine your SOUL.md based on how it felt. Add 3 more memories. |
| Day 3 | Install 2-3 skills. Build your first workflow. |
| Day 4 | Connect GitHub + Vercel. Push your agent config to a repo. |
| Day 5 | Set up Supabase. Connect one data table. |
| Day 6 | Build the Emily pivot workflow. Let your agent run it. |
| Day 7 | Share your experience. The 24/7 Entrepreneur audience will want this. |

---

## Resources

- **OpenClaw Docs:** [docs.openclaw.ai](https://docs.openclaw.ai)
- **OpenClaw Community:** [discord.gg/clawd](https://discord.com/invite/clawd)
- **Skill Library:** [clawhub.com](https://clawhub.com)
- **GitHub CLI Docs:** [cli.github.com](https://cli.github.com)
- **Vercel Docs:** [vercel.com/docs](https://vercel.com/docs)
- **Supabase Docs:** [supabase.com/docs](https://supabase.com/docs)

---

## About This Guide

Built by **Chrix Colvard** @ [Raize The Vibe](https://raiizethevibe.com) for Cory Shanes.

Chrix runs an AI-first agency helping entrepreneurs automate and scale. If you want help going deeper — custom agents, full automation stacks, the whole thing — reach out.

---

*Last updated: March 2026*
