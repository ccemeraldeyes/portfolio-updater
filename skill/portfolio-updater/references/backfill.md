# Backfill

Fill in history from the start date chosen in setup up to the first weekly watermark. The weekly run's rules still apply (gather, verify, map, write, questions), with the differences below.

## How much detail, by age

| Age of activity | Grain | Entry style |
|---|---|---|
| Last 3 months | Item, `[YYYY-MM-DD]` | Specific, same as weekly runs |
| 3 to 12 months | Month, `[YYYY-MM]` | 1 to 3 themed bullets per category per month, focused on outcomes |
| Over 12 months | Quarter or theme, `[YYYY-Qn]` | Outcomes only, no step-by-step detail |

Budget about 5 entries per month across all categories, choosing the strongest. Older sources are sparser and less reliable, so fewer, broader entries are more honest than many thin ones.

## Short or long

- **Short backfill** (a few weeks, roughly 20 entries): do it in one run. Gather all groups in parallel, narrow the candidates to the strongest, and write them straight into By Category as one suggestion per entry, exactly like a weekly run. A three-week backfill typically produces about 60 candidates, narrowed to about 20.
- **Long backfill** (months or more):
  - **One month per run, working backward** from the present. People check recent work best, so it comes first.
  - Write entries as plain text (not suggestions) into a **"Backfill draft"** tab, grouped by month, newest first. Backfill is drafting, not approving, and a separate tab keeps the main tab clean. The person edits the draft freely and moves what they want into By Category, or asks Claude to suggest the entries they pick.
  - Remove the draft tab only when the person asks, after confirming nothing is left in it.

## Resumable

Each backfill run writes its own update log entry: `<date> · Completed · backfill`, with a **Period covered** bullet and a **Backfilled back to:** bullet (the low watermark), and no high watermark. An interrupted backfill resumes from the newest Completed low watermark. Weekly runs ignore backfill entries when finding their high watermark, and backfills ignore weekly entries.

When the low watermark reaches the backfill start date, write "Backfill complete." in that bullet.

## Accuracy for older data

`references/attribution-and-privacy.md` applies in full, plus:
- **Cautious verbs:** prefer "contributed to" over "led" unless the evidence clearly shows ownership.
- **Single weak source:** ask rather than guess.
- **Ownership look-alikes:** forwarded messages, documents created by a tool or transferred to the person, tickets created before they joined and later reassigned to them.
- **Before the start date:** nothing from activity sources. Only seed documents the person provides can cover it.

## Privacy for older data

Older material is more likely to include performance problems, departures, compensation or health information. Never copy these. Include Performance Management entries only if the person opted in, and only at a high level ("Ran a performance improvement process for a report"). Skip items that are mainly about a third person.

## Questions

Backfills raise more questions than weekly runs. Batch them with AskUserQuestion (up to 4 per call), with the clearest options first, and apply the answers in the same session. Typical questions: did the person give or receive this feedback; is this a new entry or part of an existing one; which of these outcomes to include; is this hands-on work worth an entry.
