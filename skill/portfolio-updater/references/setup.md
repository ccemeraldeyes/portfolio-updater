# Setup

Get a new person from nothing to a working portfolio, a saved config and a weekly schedule. Apart from the portfolio doc itself, nothing is read from their tools until the interview is done and they've agreed to the plan.

## Contents
1. Interview (five rounds)
2. Seed documents
3. Coverage check, then the backfill question
4. Create or connect the doc
5. Save config and schedule the weekly run
6. Hand off to backfill

## 1. Interview

Ask for facts that need typing (start date, level, links) in a plain message, and use AskUserQuestion for choices. When someone accepts "your recommendations", use the option marked recommended and tell them what you chose. Group related questions into rounds (up to four per call). One question at a time is slow; everything at once is overwhelming. Save each answer into `config.md` (from `assets/config-template.md`) as you go.

**Round 1: the doc and the role**
- **Portfolio doc:** first, because the answer can settle most of what follows. Options:
  - "Use a doc I already have", blank or partly filled in
  - "Copy a template my team uses"
  - "Give me an empty template", created right away so they can look at it and change it before going on. Ask Role and Format first in this case.

  Connect and read the doc now (section 4, steps 1 and 2). It's the one thing read before the interview ends. Skip any later question its layout already answers.
- **Purpose:** promotion packet, performance review, running record (brag doc, recommended if unsure), or job search. This sets how polished entries should be and how far back a backfill is worth going.
- **Role:** individual contributor, tech lead, manager, director or above, or another role (product, design, data, etc.). This sets the default format in the next question.
- **Format:** how their work is organized. Default to **projects** for individual contributors and tech leads, and **categories** for managers and above, but let them choose: a staff engineer working across many teams may prefer categories. Show both in the option descriptions ("a block per project with your role, the problem and the outcome" / "dated one-line entries under headings such as Hiring or Process").
  - **Categories:** use the headings in their doc if they have one. Otherwise pick a starting set from `references/categories.md` and let them rename, add or drop.
  - **Projects:** ask for their framework, and add any competency their doc names or that they use themselves (prompts in a template may show only some of them): a career-ladder link and the competency names. Save the names and the link, never a copy of the ladder, which may be internal. Write a one-line meaning beside each name in the config. With no ladder, offer:
      - Scope and impact: size of the work and its effect on users
      - Intentionality: defining the problem and using data before building
      - Pragmatism: right-sized solutions, phases, managing scope and risk
      - Ownership: reliability, monitoring, incidents, unblocking
      - Generosity: reviews, shared knowledge and tools that help others
      - Communication: design docs, explaining tradeoffs, updates that change a plan
      - Leadership: leading workstreams, mentoring, hiring, setting direction
- **Level** (optional): helps word entries against the next level's expectations.
- **Date stamps** (only if the doc doesn't already show a convention): on or off, with the suggestions in `references/doc-structure.md`.
- **Run log:** recommend keeping it on their computer, outside the doc. The alternative is a "Claude update log" tab in the doc, which anyone they share the portfolio with can see.
- **Start date** in their current role or company. Activity sources can't go back further than this. Earlier work can only come from documents they provide.

**Round 2: where the evidence lives**
- **Managers only: feedback and coaching notes for their reports.** Ask which places should be read in full every run as the main source for feedback given and coaching: 1:1 canvases or docs, a running notes doc per report, a performance tool, a Confluence space, or none yet. Without such a source, feedback and coaching are usually the thinnest part of a manager's portfolio, so if they say none, ask again after a few runs.
- **Managers only: Performance Management.** Include it (written at a high level only) or leave it out (recommended). Skip this if their doc has a section for it.
- **Projects format only, their current projects:** ask for the 1 to 5 projects they're on now. They can paste an epic, channel or doc link for each, and you find the rest. Save the links now and search for the rest after the interview.

**Round 3: how their notes work** (only if they named a notes source)
- **How they mark feedback they give**: a prefix such as "feedback:", their initials, or nothing.
  - If nothing: treat unsigned items in notes they created as their own topics, put anything that reads like feedback under confirmation questions for the first few runs, and suggest a prefix so it can be picked up without asking.
- **How entries are dated**: section headers, a date per line, or not at all.
- **How their items differ from the other person's**: initials, mentions, sections.
- Warn plainly that these notes hold sensitive information about other people, and that entries will only name the kind of feedback or conversation and the person's role.

**Round 4: sources, schedule and alerts**
- **Sources:** list the connectors you can see and let them pick. Record each answer, including declines, in the config's Sources table so they're never asked twice. For the projects format, GitHub is a main source: ask which organization and repositories to include. Without it, say that most of their evidence will have to come from Jira and docs. Suggest any obvious missing source (calendar, applicant tracking, incident tool, performance tool) once.
- **Schedule:** day and time for the weekly run (Friday afternoon is a good default; Monday morning works for reviewing last week).
- **Alerts:** a push notification when the run starts and when it's ready. A Slack message to yourself is a record only, because Slack doesn't notify you of your own messages, so don't offer Slack alone as the alert.

**Round 5: the unfinished-items list** (its own round, because it's easy to miss among the others)
Explain it first: each run can also list open loops it found, such as unpublished drafts, action items they own, tickets waiting on them, commitments from 1:1 notes and TODOs in the portfolio, each with the next step and a link. Then ask:
- Whether they want it at all (recommended: yes, in the run's report, every item). Off is fine; the run then skips it.
- Where it goes: a Slack message to themselves listing every item, only the run's report in Claude, a separate Google Doc replaced each run, or a Slack list or canvas they can check off.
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

## 4. Create or connect the doc

Follow `references/doc-structure.md`:
- **A doc they already have:** use it as it is.
- **A template they supply:** if it's shared, copy it with their OK and work in the copy. Save the copy in their own My Drive, not beside the original, and check that only they can open it. If others can, tell them before writing anything.
- **An empty template from this skill:** create it from `assets/doc-template-projects.md` or `assets/doc-template.md`.

Then, for all three:
1. Read the doc and build `doc-map.md`.
2. Show the summary and fix what they correct. If the doc's structure doesn't match the Format they chose, follow the doc and say so. For the projects format, ask here whether to add competency bullets under each project's fields (recommended), if their doc doesn't already show them. Record the answer in the map.
3. Create the config folder, readable only by them (`chmod 700`), with `config.md`, `suggested.jsonl`, `preferences.md`, `run-log.md` (unless they chose a doc tab) and, for the projects format, `projects.md`. Use the templates in `assets/`; `suggested.jsonl` starts empty. Never overwrite one that already exists.
4. Record the doc ID and tab IDs in the config.
5. Log any entries already in the doc with `source: "existing"`.
6. Write the first run log entry: `<date> · Completed · setup`, with **Started** and **Sources checked** bullets.

## 5. Save config and schedule the weekly run

- Finish `config.md` with the remaining answers.
- Create the scheduled task from `assets/scheduled-task-prompt.md`, filling in the config path and schedule. Tell them it runs only while the Claude app is open, and that a missed week is picked up by the next run because the window starts at the last completed watermark.

## 6. Hand off to backfill

If they chose a backfill, continue with `references/backfill.md`. Otherwise, for the projects format, offer to write a block for each current project now, using "Write one project at a time" in `references/projects-format.md`.

Either way, save the first `last-seen.md` once nothing more will be written to the doc, then finish with a short summary: the doc link, what runs when, and what they'll be asked.
