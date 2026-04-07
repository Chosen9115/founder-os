# DenchClaw Setup

DenchClaw is an AI-native CRM that the twin talks to through natural language. The twin never touches the CRM database directly — it sends natural language instructions through a Slack bridge channel, and DenchClaw processes them.

## Why DenchClaw

- **Local-first.** Your pipeline data stays on your machine.
- **AI-native.** Built for natural language interaction — no forms, no clicking through UI.
- **DuckDB backend.** Fast, queryable, portable.
- **The twin can read it directly** for morning briefings and cycle reviews, while only writing to it through the Slack bridge.

## Installation

```bash
git clone https://github.com/DenchClaw/DenchClaw.git
cd DenchClaw
pnpm install
pnpm start
```

DenchClaw runs at `http://localhost:3100`.

## Slack Integration

1. Add the DenchClaw bot to your Slack workspace
2. Invite the bot to your CRM bridge channel (`#smith-dench` or your equivalent)
3. Note the bot's user ID for tagging

## How the Twin Uses DenchClaw

### Reading (Direct)
The twin can read the DuckDB database directly for context:
- Pull pipeline status for morning briefings
- Get deal counts and stages for cycle reviews
- Check for stale deals on DELETE day

### Writing (Via Slack Bridge)
The twin NEVER writes to DenchClaw directly. All updates go through natural language in the CRM bridge channel:

```
@DenchClaw CRM updates — April 7, 2026:
1. Tank Payments: moved from Demo to Onboarding. Pricing sent, Matt reviewing Thursday.
2. AtoB: still in Talking stage. 3-week timeline for Q2 payments. Push for LOI.
3. AfterQuery: mark as Lost. Disqualified — spam.
```

### Why the Slack Bridge Pattern?

This was learned the hard way:
- Direct database writes caused duplicates and inconsistencies
- The Slack bridge creates an audit trail — every CRM update is visible in the channel
- Team members can see and correct updates
- DenchClaw's natural language parser handles the structured data mapping

## Configuration

In your `CLAUDE.md`:

```markdown
## My Stack
- **CRM:** DenchClaw (localhost:3100)
  - Database: ~/.openclaw-dench/workspace/workspace.duckdb
  - CRM bridge channel: #smith-dench
  - Bot user: @DenchClaw

## What the Twin Must Never Do
1. Never modify DenchClaw database directly — always go through Slack bridge
2. Always draft CRM updates for approval before sending
3. Always query existing data before suggesting inserts (avoid duplicates)
```

## Pipeline Structure

Set up your CRM with stages that match your sales process:

| Stage | Meaning |
|-------|---------|
| Inbound | New lead, not yet contacted |
| Talking | In conversation, qualifying |
| Demo | Product shown, evaluating |
| Onboarding | Deal closed, implementing |
| Live | Active customer, paying |
| Lost | Disqualified or churned |

Adjust to your business. The twin uses these stages in morning briefings and cycle reviews.

## Alternative CRMs

If you don't use DenchClaw, the pattern still works with any CRM:
- The Slack bridge concept applies to any tool with a bot/API
- The key principle is: **the twin communicates intent, the CRM handles structure**
- You can also use the twin with no CRM — it just tracks pipeline in wiki files instead
