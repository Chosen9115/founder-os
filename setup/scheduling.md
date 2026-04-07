# Scheduling Setup

The rituals work best when they happen automatically. The morning briefing should be waiting for you when you wake up. The closing prompt should nudge you at end of day.

## Month 1: Local Mac (Simple)

### Prevent Sleep

Your Mac needs to stay awake for scheduled tasks:

```bash
# Run in a terminal and leave it open
caffeinate -s
```

Also: System Settings → Lock Screen → "Require password after screen saver" → **Never** (or long delay like 8 hours).

**Why both:** `caffeinate -s` prevents system sleep. The screen lock setting prevents the screen from locking, which blocks keychain access (OAuth tokens for Gmail, etc.).

### Schedule with Claude Code

Claude Code supports scheduled tasks. Set up:

```bash
# Morning briefing at 6am
claude -p "Read CLAUDE.md and cycle.yaml, then run the /morning ritual. Post the briefing to the configured Slack channel."

# Closing prompt at 5pm
claude -p "Send a message to [Slack channel]: 'Time for closing. What shipped today? What's blocked?'"
```

Configure these as cron jobs or launchd plists.

### Limitations

- Mac must stay awake and unlocked
- If the Mac sleeps, the scheduled task misses
- Network interruptions kill the session
- iPhone Mirroring can interfere — disable it (iPhone → Settings → General → AirPlay & Continuity → iPhone Mirroring → Off)

## Month 2: VPS (Proper)

The real solution is running the twin's scheduled tasks on a server that never sleeps:

### Setup

1. Provision a VPS (DigitalOcean, Hetzner, etc. — $5-10/month)
2. Install Claude Code (headless mode)
3. Configure environment: API keys, Slack tokens, Gmail OAuth tokens
4. Set up cron jobs for morning/closing

### Architecture

```
VPS (always on)
├── 6am cron → claude -p "run /morning" → posts to Slack
├── 5pm cron → claude -p "run /closing prompt" → posts to Slack
└── Git sync → pulls latest memory/wiki from GitHub

Your Mac (when you're working)
├── Claude Code interactive sessions
├── Dream process → pushes to GitHub
└── VPS picks up changes on next run
```

### Benefits

- Never misses a scheduled ritual
- Works even when your Mac is off
- The twin is always on — like a real co-founder

## Google Calendar Integration

If you connect Google Calendar (MCP connector), the twin can:
- Include today's schedule in morning briefings
- Flag conflicts between meetings and focus time
- Suggest calendar blocks for deep work

### Setup

1. In Claude Code, add the Google Calendar MCP connector
2. Authenticate with your Google account
3. The morning ritual will automatically pull today's events

## Tips

- Start with just the morning briefing scheduled. Add closing later.
- The VPS approach is the end state. Don't rush it — get the rituals working manually first.
- If scheduled tasks fail, check: Is the Mac awake? Is the screen unlocked? Is caffeinate running? Is iPhone Mirroring disabled?
