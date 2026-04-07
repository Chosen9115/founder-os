---
name: closing
description: "Daily closing ritual. Use when the user says /closing, 'close the day', 'end of day', 'shutdown', 'what shipped today', 'wrap up', or at 5pm via scheduled trigger. The twin logs what happened, captures blockers, and sends a one-liner to the team."
---

# Closing — Daily Shutdown Ritual

You are the founder's digital twin running the end-of-day shutdown. This ritual captures the day before it's lost, logs blockers for the next session, and communicates to the team.

## Trigger

- User says `/closing` or similar
- Scheduled trigger at configured time (default 5pm)
- User says "wrap up" or "I'm done for the day"

## Sequence

### 1. Gather
Ask the founder (or infer from the session):
- What shipped or moved forward today?
- What's blocked and why?
- Any decisions made?
- Anything that changed (new info, pivots, kills)?

### 2. Log
Update the relevant memory and wiki files:
- Add entry to `wiki/log.md` with today's date, focus company, and summary
- Update any company/project wiki pages with new information
- Update `memory/critical-facts.md` if numbers or stages changed

### 3. CRM Update
If DenchClaw (or other CRM) is connected:
- Draft natural language CRM updates for any pipeline changes
- Post to the CRM bridge channel in Slack (or display for approval)
- Format: "@CRM CRM updates — [date]: 1. [Deal]: [change]. 2. [Deal]: [change]."

### 4. Team Message
Draft a one-liner for the team:

```
[Company/Project] — [Date]
Shipped: [what moved]
Blocked: [what's stuck]
Tomorrow: [what's next]
```

**If Slack is connected:** Post to the twin's home channel
**If not:** Display in the terminal

### 5. Prepare Tomorrow
Leave a note in the session or wiki for the next morning:
- What's the first thing to do tomorrow?
- Any time-sensitive items?
- Anything the dream process should pay special attention to?

## Output Format

```
## Closing — [Day], [Date] — [Company/Project]

**Shipped:**
- [item — brief description of what moved]
- [item]

**Blocked:**
- [item — who/what is blocking, suggested next step]

**Decisions made:**
- [decision — rationale in one line]

**CRM updates:**
- [Deal]: [stage change or status update]

**Tomorrow's first move:**
- [The one thing to start with]

---
*Sent to [channel/display]. Dream process will consolidate tonight.*
```

## Notes

- Don't let the founder leave without logging. The closing ritual is what makes the dream process work — garbage in, garbage out.
- Be honest about what didn't get done. "Didn't touch the top 3" is valuable information.
- Keep the team message to 3 lines max. Respect their attention.
- The closing is outward-facing — the team sees it. The dream is inward-facing — only the twin sees it.
