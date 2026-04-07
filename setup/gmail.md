# Gmail Setup

The twin reads your email to flag important messages, draft responses, and surface things that are falling through cracks. It can handle both work and personal accounts.

## Prerequisites

- Gmail account(s)
- Claude Code with Gmail MCP connector(s) enabled

## Connecting Your Work Email

1. In Claude Code, go to Settings → Connectors
2. Add the Gmail connector
3. Authenticate with your work email

The twin can now:
- Search your inbox during morning briefings
- Flag urgent messages
- Draft responses for your review
- Track email threads related to deals in the pipeline

## Connecting a Personal Email

If you want the twin to also manage your personal email:

1. Add a second Gmail MCP connector (labeled as "personal-gmail" or similar)
2. Authenticate with your personal email

**Important:** Personal email data should stay in personal briefings (Slack DM to you), not in shared channels.

## How the Twin Uses Gmail

### Morning Ritual
- Scans overnight messages
- Flags anything urgent or time-sensitive
- Surfaces emails related to today's focus company (from cycle.yaml)
- Notes any follow-ups that are overdue

### Closing Ritual
- Drafts responses to emails that came in during the day
- Flags threads that need a response tomorrow

### Updating Ritual
- Compiles email threads into wiki pages for important deals/relationships
- Archives processed threads (with your approval)

## Configuration

In your `CLAUDE.md`:

```markdown
## My Stack
- **Email:** carlos@company.com (work)
- **Personal email:** carlos@gmail.com (personal — briefing goes to DM only)
```

## Rules

1. **The twin drafts, you send.** The twin never sends emails autonomously. It drafts and shows you.
2. **Personal stays personal.** Personal email context goes to private Slack DM or terminal only, never to shared channels.
3. **Don't over-process.** The twin flags what matters, not every message. Most email can be ignored.

## Without Gmail

If you don't connect Gmail, the twin still works — it just can't proactively surface email context. You can manually share important threads during sessions.
