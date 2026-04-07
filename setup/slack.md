# Slack Setup

Slack is the nervous system. The twin posts briefings, logs the day, and bridges to your CRM — all through Slack channels.

## Prerequisites

- A Slack workspace (can be your company's existing one)
- Claude Code with Slack MCP connector enabled

## Channel Structure

Create two channels:

### 1. Twin Home Channel
**Name:** `#agent-smith` (or whatever you want)
**Purpose:** The twin's home base. Morning briefings, closing logs, and general twin communication go here.
**Who's in it:** You + anyone who should see the twin's output (co-founder, EA, team leads).

### 2. CRM Bridge Channel
**Name:** `#smith-dench` (or whatever you want)
**Purpose:** The bridge between the twin and your CRM. The twin posts natural language CRM updates here. If using DenchClaw, the DenchClaw bot also lives here and processes the updates.
**Who's in it:** You + CRM bot + anyone who manages pipeline.

## Configuration

In your `CLAUDE.md`, add the channel info:

```markdown
## My Stack
- **Slack workspace:** My Company
  - Twin home channel: #agent-smith
  - CRM bridge channel: #smith-dench
```

## How the Twin Uses Slack

**Morning ritual** — Posts the daily briefing to the twin home channel.

**Closing ritual** — Posts the end-of-day summary to the twin home channel.

**CRM updates** — Posts natural language updates to the CRM bridge channel, tagged for the CRM bot:
```
@DenchClaw CRM updates — April 7, 2026:
1. Tank Payments: moved from Demo to Onboarding. Matt reviewing pricing Thursday.
2. Fresherpay: new inbound, needs qualification.
```

**Personal briefing** — If you want a private briefing (personal items, sensitive info), the twin can DM you directly instead of posting to a channel.

## Rules

1. **The twin always drafts before sending.** It shows you the message first. You approve, edit, or kill it.
2. **CRM updates are natural language only.** The twin never modifies CRM data directly — it always goes through the Slack bridge.
3. **Keep the channels focused.** Twin home is for twin output. CRM bridge is for CRM updates. Don't mix.

## Without Slack

If you don't use Slack, the twin displays everything in the terminal. The rituals still work — you just don't get the async posting. Consider adding Slack when you have a team member who benefits from seeing the twin's output.
