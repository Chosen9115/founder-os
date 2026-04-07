# founder-os

**An AI operating system for founders who run too many things.**
**Five rituals. One cycle. A twin that shows up every day.**

---

## The Problem

You run multiple companies, products, or projects. Your CRM is stale. Your mornings start with anxiety about what you're forgetting. By 5pm you can't remember what shipped. Every AI tool you try is a fancy notebook that doesn't *do* anything.

You don't need another dashboard. You need a co-founder that never forgets, never sleeps, and handles the logistics while you handle the decisions.

## What This Is

founder-os is not a framework you configure — it's a **practice you start**. You clone this repo, tell the twin who you are, and run your first morning ritual. The system emerges through use.

The twin lives in [Claude Code](https://docs.anthropic.com/en/docs/claude-code). It connects to your Slack, your CRM, your email, your calendar. It posts morning briefings, logs your day, updates your pipeline, and consolidates everything while you sleep. It shows up every day — and that showing up is the product.

## The Six-Step Journey

### 1. Articulate
Tell the twin who you are. What you run. What's killing you. What you care about. Fill in the [identity template](CLAUDE.md) — not as a form, but as a conversation. Run `/meditate deep` on your current situation. The twin listens first.

### 2. Ritualize
Five rituals give your day structure:

| Ritual | When | What |
|--------|------|------|
| **morning** | Start of day | Orient, brief, post to Slack — "here's what matters today" |
| **closing** | End of day | Log what shipped, capture blockers, one-liner to the team |
| **updating** | On demand | Sync CRM, compile raw inputs into wiki, push knowledge forward |
| **dream** | End of session | Consolidate memory, reorganize, push to GitHub, prepare tomorrow |
| **cycle** | Weekly/biweekly | Review all projects, delete/simplify/automate, set next focus |

### 3. Connect
Wire the twin into where your work actually lives:
- **Slack** — the nervous system. One channel for the twin's home, one for the CRM bridge.
- **DenchClaw** — AI-native CRM. The twin talks to it in natural language through Slack.
- **Gmail** — work + personal inboxes. The twin reads, drafts, flags what needs attention.
- **Google Calendar** — the twin sees your schedule, finds conflicts, suggests blocks.

### 4. Execute Together
The twin handles logistics. You handle decisions.
- It drafts the email. You decide whether to send it.
- It flags the stale deal. You decide whether to kill it or push it.
- It prepares the briefing. You decide what matters.
- It suggests the top 3. You filter by what only you can do.

### 5. Dream
At the end of every session, the twin consolidates. It updates memory files, reorganizes the wiki, logs what happened, and pushes to GitHub. When the next session starts — even on a different machine, even days later — it wakes up with full context. Nothing is lost.

### 6. Evolve
The system changes as you change. Companies pivot. Priorities shift. You might start with a multi-company rotation and end up going all-in on one thing. The cycle config is a file, not a religion. The twin adapts because it's in conversation with you, not running a static script.

## Quick Start

```bash
# Clone
git clone https://github.com/Chosen9115/founder-os.git
cd founder-os

# Open in Claude Code
claude

# Your first session — tell the twin who you are
# Paste this:
"I just cloned founder-os. I want to set up my digital twin.
Read CLAUDE.md and help me fill in my identity, my companies/projects,
and my cycle. Then run my first morning ritual."
```

**Day 1:** Fill in identity. Run your first `morning`. The twin helps you orient.
**Week 1:** Five mornings, five closings. Connect Slack. Twin starts posting briefings.
**Week 2:** Install DenchClaw. Connect Gmail. Pipeline syncing begins. Dream process keeps everything alive.
**Month 1:** The wiki is growing. The twin knows your companies, your people, your patterns. It's your operating system now.

## The Stack

| Tool | Role | Required? |
|------|------|-----------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | The brain | Yes |
| [Slack](https://slack.com) | Nervous system — twin posts briefings, bridges to CRM | Recommended |
| [DenchClaw](https://github.com/DenchClaw/DenchClaw) | AI-native CRM — natural language pipeline management | Recommended |
| Gmail (MCP) | Input layer — work + personal email | Optional |
| Google Calendar (MCP) | Scheduling surface | Optional |
| Shared org docs | Company knowledge layer (Google Drive, Notion, etc.) | Optional |

Start with just Claude Code. Add the rest as you need them.

## The Framework

The methodology behind founder-os comes from studying how the best operators run companies:

- **Delete before simplify, simplify before automate.** Most things shouldn't exist.
- **Question every requirement.** Especially the ones that feel obvious.
- **Stage-filter your priorities.** Pre-revenue: "What are we learning?" PMF hunt: "What are we closing?" Scaling: "What's the bottleneck?"
- **One person, one issue at a time.** Context-switching is the enemy of depth.
- **Give the goal, not the how.** Trust your team (and your twin) to figure out execution.
- **Eat your own dog food.** Use the product. Note what sucks. Fix it.
- **Weekly iteration cadence.** Compounds advantage over competition.

Full framework docs in [`framework/`](framework/).

## The Cycle

Your focus pattern lives in `cycle.yaml`. Start simple:

```yaml
mode: multi-project
duration: 2-weeks
focus:
  monday: "Company A"
  tuesday: "Company B"
  wednesday: "Company C"
  thursday: "Company D"
  friday: DELETE    # simplify, kill, automate, cross-project review
  saturday: "Personal project"
  sunday: Rest
```

Or go single-focus:

```yaml
mode: single-focus
duration: 2-weeks
focus:
  default: "Company A"
  friday: DELETE
  sunday: Rest
```

The cycle evolves. Change it when your situation changes. The twin reads it every morning to know where to point.

## Project Structure

```
founder-os/
├── README.md              ← You are here
├── CLAUDE.md              ← Identity template — first thing you fill in
├── cycle.yaml             ← Your focus pattern
│
├── skills/
│   ├── meditate/          ← Multi-layered insight generator
│   ├── morning/           ← Daily boot ritual
│   ├── closing/           ← Daily shutdown ritual
│   ├── dream/             ← Session consolidation
│   └── cycle/             ← Weekly review + delete pass
│
├── memory/
│   ├── MEMORY.md          ← Index — twin maintains this
│   └── templates/         ← Starter templates
│
├── wiki/                  ← Twin-compiled knowledge (never edit manually)
│   ├── index.md
│   └── log.md
│
├── raw/                   ← Drop source documents here (immutable)
│
├── framework/             ← The methodology
│   ├── daily-loop.md
│   ├── weekly-cycle.md
│   ├── stage-filter.md
│   └── delete-algorithm.md
│
└── setup/
    ├── quick-start.md
    ├── slack.md
    ├── denchclaw.md
    ├── gmail.md
    └── scheduling.md
```

## What This Is NOT

- **Not a SaaS.** It's a repo you clone and own. Your data stays on your machine.
- **Not a "second brain."** It doesn't just store knowledge — it executes. Posts to Slack, updates CRM, drafts emails.
- **Not a static template.** The system evolves through the dream process. Every session leaves it smarter.
- **Not prescriptive.** The cycle, the stack, the rituals — adapt them to how you actually work.

## Philosophy

> The tedious part of running a company is not the decisions — it's the logistics. Keeping the CRM current. Following up on emails. Remembering what shipped last Tuesday. Knowing which deal is stale. That maintenance burden grows faster than any founder can keep up with.
>
> founder-os gives that burden to an AI that never gets bored, never forgets to update a cross-reference, and can touch 15 files in one pass. Your job is to source opportunities, make decisions, and think about what it all means. The twin's job is everything else.

Inspired by the operational frameworks of Elon Musk, Steve Jobs, and Brian Chesky. Built on the insight that the best operating system is the one that shows up every day.

## Contributing

This project emerged from a real founder running 5 business models simultaneously. If you're using it and find patterns that work, open a PR. The best improvements come from real use, not theory.

## License

MIT — use it, fork it, make it yours.
