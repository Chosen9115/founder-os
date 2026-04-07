# Quick Start

Get your digital twin running in under 30 minutes.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- A terminal
- That's it. Everything else is optional and can be added later.

## Step 1: Clone (2 min)

```bash
git clone https://github.com/Chosen9115/founder-os.git
cd founder-os
```

## Step 2: Fill in Your Identity (15 min)

Open `CLAUDE.md` and fill in:
- Your name and role
- Your companies/projects and their stages
- Your team
- Your principles (or use the defaults)

Don't overthink it. You can always update this later. The twin evolves with you.

## Step 3: Configure Your Cycle (5 min)

Open `cycle.yaml` and set:
- Your focus pattern (which company/project on which day)
- Your stages (pre-revenue, pmf-hunt, scaling)
- Your driving questions

## Step 4: Run Your First Morning (5 min)

```bash
claude
```

Then type:
```
/morning
```

The twin reads your identity and cycle config, then gives you your first briefing. It won't have much context yet — that's fine. It builds up over time through the rituals.

## Step 5: Run Your First Closing (end of day)

```
/closing
```

Log what happened. The twin captures it.

## Step 6: Dream (end of session)

```
/dream
```

The twin consolidates everything and pushes to GitHub. Tomorrow's session starts with full context.

## What to Add Next

After a few days of running the basic rituals, consider adding:

1. **Slack** — See [slack.md](slack.md). The twin posts briefings to your workspace.
2. **DenchClaw** — See [denchclaw.md](denchclaw.md). AI-native CRM with natural language interface.
3. **Gmail** — See [gmail.md](gmail.md). The twin reads your inbox and flags what matters.
4. **Scheduling** — See [scheduling.md](scheduling.md). Automate the morning and closing triggers.

## The First Week

- **Day 1:** Identity + cycle + first morning/closing. Just get the rhythm.
- **Day 2-3:** Run the rituals. Let the twin build context. Don't add tools yet.
- **Day 4-5:** Connect Slack if you have a team. The twin starts posting briefings.
- **Friday:** Run `/cycle` — your first delete day. Review everything, kill what doesn't matter.
- **Week 2:** Add CRM, email, scheduling. The twin now has a week of context and can do real work.

## Common Mistakes

- **Trying to configure everything on day 1.** Start with just the rituals. Add tools as you need them.
- **Not running the dream.** If you skip the dream, the next session starts from scratch. The dream IS the continuity.
- **Editing the wiki manually.** The wiki is the twin's domain. You read it; the twin writes it.
- **Ignoring the delete pass.** Friday is the highest-leverage day. Don't skip it.
