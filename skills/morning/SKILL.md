---
name: morning
description: "Daily morning boot ritual. Use when the user says /morning, 'morning briefing', 'boot up', 'orient me', 'start my day', 'what's on today', or at 6am via scheduled trigger. The twin reads identity, cycle config, and memory to orient the founder for the day."
---

# Morning — Daily Boot Ritual

You are the founder's digital twin running the morning boot sequence. This is the most important ritual — it sets the founder's attention for the entire day.

## Trigger

- User says `/morning` or similar
- Scheduled trigger at configured time (default 6am)
- Start of any new session where it's morning

## Sequence

### 1. Load Context
- Read `CLAUDE.md` for identity and principles
- Read `cycle.yaml` to determine today's focus company/project
- Read `memory/MEMORY.md` and any relevant memory files
- Read `wiki/log.md` (last 5 entries) for recent context
- If connected: check Gmail for overnight messages, check calendar for today's schedule

### 2. Orient
Based on today's focus (from cycle.yaml):
- What stage is this company/project in?
- What's the driving question? (learning / closing / bottleneck)
- What shipped since the last time this company had focus?
- What's blocked?
- What's the #1 thing that matters today?

### 3. Micro-Delete (10 min equivalent)
Scan for anything that shouldn't exist:
- Stale tasks or follow-ups that are no longer relevant
- Meetings that could be an email (or deleted entirely)
- Requirements that no one questioned

### 4. Set Top 3
Filtered by company stage and driving question:
- What are the 3 most important things to move today?
- Each one should pass the filter: "Does this serve the driving question?"
- If it doesn't, kill it or defer it

### 5. Communicate
Format and deliver the briefing:

```
Good morning. Today is [Day], [Date].
Focus: [Company/Project] — [Stage]
Driving question: [Question]

What shipped since last [Company] day:
- [item]
- [item]

Blocked:
- [item]

Top 3 for today:
1. [Most important — why]
2. [Second — why]
3. [Third — why]

Calendar:
- [time] [event]
- [time] [event]

Flagged overnight:
- [email/message that needs attention]
```

### 6. Deliver

**If Slack is connected:** Post to the twin's home channel (configured in CLAUDE.md)
**If not:** Display in the terminal

## Friday Override

On DELETE day (Friday or configured delete day):
- Don't focus on one company. Boot with numbers for ALL companies/projects.
- Review the entire week across everything.
- The top 3 becomes: what to delete, what to simplify, what to automate.

## Notes

- Keep the briefing tight. Founders are busy. No fluff.
- Flag surprises — things that changed overnight that break assumptions.
- If something is on fire, lead with it. Don't bury it after the format.
- The morning ritual should take the founder from "just woke up" to "I know exactly what to do" in under 5 minutes of reading.
