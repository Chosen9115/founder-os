# The Weekly Cycle

## The Problem

Running multiple companies means everything gets a little attention and nothing gets enough. Context-switching every hour means you're always warming up, never executing.

## The Solution

One company/project per day. Full attention. Deep work. The cycle rotates so every company gets its day, and your brain gets to go deep instead of wide.

## Default Schedule

| Day | Focus | Mode |
|-----|-------|------|
| Monday | Company A | Deep work |
| Tuesday | Company B | Deep work |
| Wednesday | Company C | Deep work |
| Thursday | Company D | Deep work |
| Friday | DELETE | Cross-project review |
| Saturday | Personal | Optional |
| Sunday | Rest | Non-negotiable |

## Why This Works

- **Batching beats switching.** One context-switch costs 30 minutes of ramp-up. If you switch 5 times a day, you lose 2.5 hours. One company per day means one ramp-up.
- **Things can wait 5 days.** If Company B has a non-emergency on Monday (Company A's day), it waits until Tuesday. This feels wrong but works. Non-emergencies don't become emergencies because you waited 24 hours.
- **The team gets clarity.** They know when you're focused on them. They batch their questions for that day.

## DELETE Day (Friday)

The most important day of the week. You don't work ON any company — you work ACROSS all of them:

1. **Boot with numbers for everything** — all companies, all metrics, one view
2. **Review the week** — what shipped, what didn't, where energy went
3. **Delete** — requirements, meetings, processes, features that shouldn't exist
4. **Simplify** — things that are too complex
5. **Automate** — only things proven to work manually at speed
6. **Plan next week** — set top 3 candidates for each day

See [delete-algorithm.md](delete-algorithm.md) for the full deletion model.

## Cycle Duration

Default: 2 weeks. Then review:
- Is the rotation right?
- Should any company get more days?
- Should we switch to single-focus mode?

## Mode Options

**Multi-company** — Different company each day. Default for founders running several things.

**Multi-project** — Different project each day within one company. Use when you've consolidated to one company but have multiple product lines.

**Single-focus** — All-in on one thing for the full cycle. Use when something needs your undivided attention (fundraise, launch, crisis).

## Configuration

Edit `cycle.yaml` to set your pattern. The twin reads it every morning.
