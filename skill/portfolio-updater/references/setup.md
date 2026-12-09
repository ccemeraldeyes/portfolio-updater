# Setup

Get a new person from nothing to a working portfolio, a saved config and a weekly schedule. Nothing is read from their tools until the interview is done and they've agreed to the plan.

## Contents
1. Interview (five rounds)
2. Seed documents
3. Coverage check, then the backfill question
4. Create or restructure the doc
5. Save config and schedule the weekly run
6. Hand off to backfill

## 1. Interview

Ask with AskUserQuestion, grouping related questions into rounds (up to four per call). One question at a time is slow; everything at once is overwhelming. Save each answer into `config.md` (from `assets/config-template.md`) as you go.

**Round 1: who they are**
- **Purpose:** promotion packet, performance review, running record (brag doc), or job search. This sets how polished entries should be and how far back a backfill is worth going.
- **Role:** individual contributor, tech lead, manager, director or above, or another role (product, design, data, etc.). Pick starting categories from `references/categories.md` and let them rename, add or drop categories.
- **Level** (optional): helps word entries against the next level's expectations.
- **Start date** in their current role or company. Activity sources can't go back further than this. Earlier work can only come from documents they provide.

**Round 2: where the evidence lives** (managers only for the first question)
- **Feedback and coaching notes for their reports.** Ask which places should be read in full every run as the main source for feedback given and coaching: 1:1 canvases or docs, a running notes doc per report, a performance tool, a Confluence space, or none yet. Without such a source, feedback and coaching are usually the thinnest part of a manager's portfolio, so if they say none, ask again after a few runs.
- **Portfolio doc:** create a new one from the template, or restructure an existing doc they point to.

**Round 3: how their notes work** (only if they named a notes source)
- **How they mark feedback they give**: a prefix such as "feedback:", their initials, or nothing.
  - If nothing: treat unsigned items in notes they created as their own topics, put anything that reads like feedback under confirmation questions for the first few runs, and suggest a prefix so it can be picked up without asking.
- **How entries are dated**: section headers, a date per line, or not at all.
- **How their items differ from the other person's**: initials, mentions, sections.
- **Performance Management**: include it (written at a high level only) or leave it out. Default is out.
- Warn plainly that these notes hold sensitive information about other people, and that entries will only name the kind of feedback or conversation and the person's role.

**Round 4: sources, schedule and alerts**
- **Sources:** list the connectors you can see and let them pick. Record each answer, including declines, in the config's Sources table so they're never asked twice. Suggest any obvious missing source (calendar, applicant tracking, incident tool, performance tool) once.
- **Schedule:** day and time for the weekly run (Friday afternoon is a good default; Monday morning works for reviewing last week).
- **Alerts:** a push notification when the run starts and when it's ready. A Slack message to yourself is a record only, because Slack doesn't notify you of your own messages, so don't offer Slack alone as the alert.

**Round 5: the unfinished-items list** (its own round, because it's easy to miss among the others)
Explain it first: each run can also list open loops it found, such as unpublished drafts, action items they own, tickets waiting on them, commitments from 1:1 notes and TODOs in the portfolio, each with the next step and a link. Then ask:
- Whether they want it at all. Off is fine; the run then skips it.
- Where it goes: a Slack message to themselves listing every item, only the run's report in Claude, an "Unfinished" tab in the portfolio doc replaced each run, or a Slack list or canvas they can check off.
- How many: every item, or a ranked top N.
- What counts: all open loops, or only some kinds (for example only their own commitments).

## 2. Seed documents

Ask whether they have any of these, since they're more reliable than raw activity: past self-reviews or performance reviews, a promotion doc, a resume, goal or OKR docs, launch announcements. Use them as the skeleton; activity adds dates and evidence. This is also the only way to cover work from before their start date.

## 3. Coverage check, then the backfill question

Before offering a backfill length, check how far back each source actually has the person's own activity. Use cheap probes: their earliest Slack message (search `from:` them, oldest first), the oldest ticket they created or were assigned, their oldest owned Drive file, their earliest attended meeting.

Report it as a short table, then explain what it means. Watch for activity that isn't theirs:
- Meeting tools list meetings they can see, including company meetings they never attended. Count only meetings where they attended.
- Jira can show tickets created before they joined and assigned to them later. Count only what they did after joining.
- Drive and Confluence ownership can come from a transfer. Check the created date against the start date.

Then ask how far back to backfill, offering options no earlier than the start date or the oldest data the sources hold, whichever is more recent. If there are only a few weeks of history, say so: the backfill is one short run at full detail. Give a rough estimate of the number of runs and get a go-ahead.

## 4. Create or restructure the doc

- **New doc:** create a Google Doc from `assets/doc-template.md`: title, subtitle, the intro line about date tags, one Heading 1 per category (Heading 2 for subcategories), an italic grey guidance line under each, and one empty bullet per section. Add a second tab named "Claude update log" with its intro line.
- **Existing doc:** read it, map its content into the categories, and propose the new structure before changing anything. Restructuring is a direct edit of their document, so confirm first and tell them it can be undone from File > Version history. Keep all their content; add date tags where the date is known and put entries without one under a "Needs a date" note rather than inventing dates.
- Record the doc ID and both tab IDs in the config.
- Write the first update log entry: `<date> · Completed · setup`, with **Started** and **Sources checked** bullets.

## 5. Save config and schedule the weekly run

- Save `config.md` and create an empty `suggested.jsonl` in the config folder.
- Create the scheduled task from `assets/scheduled-task-prompt.md`, filling in the config path and schedule. Tell them it runs only while the Claude app is open, and that a missed week is picked up by the next run because the window starts at the last completed watermark.

## 6. Hand off to backfill

If they chose a backfill, continue with `references/backfill.md`. Otherwise, finish with a short summary: the doc link, what runs when, and what they'll be asked.
