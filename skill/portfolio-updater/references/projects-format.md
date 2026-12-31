# Projects format

For people whose work is organized around projects, which is most individual contributors. The portfolio is a small set of project blocks that grow over time, plus tables for work that belongs to no project. Read this when the config says `Format: projects`. It replaces the entry format, category mapping and backfill order used by the categories format. Everything else (review window, run log, attribution, privacy, learning from edits, notifications) is shared.

## Contents
- The doc
- The project list
- Matching activity to projects
- What to write
- Outcomes, misses and growth areas
- Weekly run differences
- Backfill differences
- Suggestion log fields

## The doc

The layout comes from `doc-map.md`. The usual sections, as in `assets/doc-template-projects.md`: **Projects**, **Non-project work** (table), **Feedback and recognition** (table), **Growth areas** (table). Find sections by heading text, not heading level, and follow the doc's own field labels and table columns if the person has changed them.

Each project is a heading with these bullets, newest project first by start date:

- **Dates:** start – end, or "ongoing"
- **My role:** what they owned, how they worked, and who with (by role)
- **References:** links to the PRD, design doc, epic, project channel
- **Problem:** what needed solving, and why it mattered
- **Outcome:** what changed for users, the team or the business
- Then **competency bullets**, oldest first, each starting with a bold competency name from the config: "**Pragmatism:** I split the migration into three phases, so we could stop after any of them. (Rollout plan)" If the doc's blocks don't show these, add them only if the person agreed at setup (recorded in `doc-map.md`). If date stamps are on, put the date after the competency name.

## The project list

`projects.md` in the config folder (from `assets/projects-template.md`) maps each project to the places its work happens: Jira epics, repositories or paths, Slack channels, design docs, recurring meetings. Matching depends on it, so read it at the start of every run and update it at the end.

Statuses:
- `active`, `paused`
- `shipped`: the main release reached everyone it was meant for, and no planned phase or rollback fix is open. If that's unclear, keep `active` and ask.
- `ended`: work stopped, or the result is unknown
- `not a project`: the person said so, or rejected the block. If they reject a block, ask once whether the project or the wording was wrong before using this status. Never propose it again.

**Block** is tracked separately (`not written`, `pending`, `in the doc`, `rejected`), so a finished project keeps its real status while its block waits for review.

## Matching activity to projects

Always try to match first. Reviews, talks and incidents that belong to a project go in its block, not in the tables. Match in this order, and stop at the first that applies:
1. **Explicit link:** the item belongs to a listed epic, or links to or is linked from a listed doc or ticket.
2. **Listed place:** it happened in a project channel, a project meeting, or a path that only one project uses. A shared repo or team channel isn't enough on its own.
3. **Content:** it is clearly about the project's named feature or system. Say what connected them in the log's `match` field.

If two projects fit, or only a similar topic connects them, don't guess: a contribution under the wrong project makes both blocks wrong. Ask if the item clears the bar; otherwise put it under "Also considered" as unmatched. If the work truly serves both (a shared component), use Non-project work and name both projects.

**Work that matches no project:**
- **Propose a new project** when there is a shared goal and either an epic, PRD or design doc, or substantial work across two or more weeks. A cluster of unrelated tickets isn't a project.
- **Otherwise use the Non-project work table,** if it clears the bar below: reviews that changed an outcome, mentoring, interviews, incidents, tooling others use, talks.

## What to write

**Voice:** first person, past tense, plain: "I split the rollout into two phases." This is the one format that uses "I"; follow the doc if the person writes another way. Use the present tense for a current role ("I own the rewrite"). Table cells leave out the "I": "Paired with a new teammate on their first ticket".

**Dates:** `YYYY-MM-DD – YYYY-MM-DD` or `– ongoing`, starting with the first real work (often the problem statement or design doc). When someone joined partway, use their own dates, not the epic's. If a date isn't in the evidence, write `[start date]` or `[end date]` rather than using the nearest one you have. With date stamps on, bullets older than three months get `[YYYY-MM]` in backfills.

| Part | Length | Write it when |
|---|---|---|
| New project block | All five fields, up to 3 competency bullets | The project is first proposed |
| My role | Up to 5 sentences in total; one is fine if that's all the evidence supports | Their responsibility changed, or a phase finished. Add a sentence; don't rewrite theirs |
| References | Link text only | A key doc, epic or channel appears. Not every PR |
| Problem | 1 or 2 sentences | It was missing, and a source now states it |
| Outcome | 1 or 2 sentences | A result exists: launched, measured, adopted, or stopped |
| Competency bullet | One claim, about 20 words, never over 30 | Something this week shows a competency well |
| Dates | | The project ends or restarts |
| Table row | A few words per cell | Non-project work or feedback clears the bar |

**Missing fields.** Never drop a field or fill it with a guess. Write a short prompt in brackets that says what to add: `[Add problem: why finance needed this]`, `[Add my role: which parts you owned]`. In a session with the person there, ask first. A block with prompts can still be suggested. Leave an empty Impact cell as `[Add impact]`.

**The bar.** Pull requests, tickets and status updates are evidence for an entry, not entries. A bullet earns its place by showing a judgment, a decision, a hard problem or an effect on someone else. Most active projects get 0 to 2 changes a week, and "no change this week" is a normal result. Aim for at most 8 suggestions in a weekly run; backfills have their own limits below.

**Never use activity counts as impact** ("merged 14 PRs", "closed 20 tickets"). They show effort, not results. Describing a share of the work is fine in "My role" ("most of the build"). A talk needs a visible effect, such as a team adopting the idea; attendance isn't one.

**Competencies** come from the config, which records the names and a link to the person's career ladder. Choose the one the evidence shows best, using the config's one-line meanings. If the config has none, use the defaults in `references/setup.md`. Mentoring is Leadership when it's ongoing or about someone's growth, and Generosity when it's one-off help. Use the ladder to choose evidence, not to grade: never write that an entry meets or demonstrates a level. If the ladder can't be read, use those meanings alone.

**Solo and shared work.** Write "I" for what the person did and "we" for what the team did. If the person was one of several engineers, "My role" names their part, not the whole project.

**Links.** Link the evidence when there is a URL, and use plain text when there isn't. For DMs and private channels, follow "Links to private places" in `references/attribution-and-privacy.md`: write "Private message", or leave it out.

**Feedback and recognition.** Suggest the result or the thanks for it, not both: praise for what a project achieved supports its Outcome, and praise for the person goes in this table. Write a role or team in the column that says who it came from, never a name, whatever the column is called. Keep public praise close to its wording. Paraphrase private messages (DMs, 1:1 notes, private channels) without quotation marks: only the person can ask the sender for permission to quote. If the sender asked for confidentiality, keep the message out of the doc and the log, and mention it once in the report so the person can decide. Say only the sender's role, the date and that it was feedback. Record the date and "confidential message, reported" in `projects.md` so it isn't raised again.

## Outcomes, misses and growth areas

- **Outcomes** often aren't visible in activity. Never estimate a number or treat "merged" as "improved". Until there is a result, write `[Add outcome: <what would show it worked>]`. When a project ships, ask once for the result. Use a figure only with a source, and link it.
- **Early results** need care. With less than about two weeks of data, put the timing in the entry itself ("As of 2026-11-26, one day after launch, ..."), because a caution in the report won't be seen later in the doc. If there was an incident or rollback in the same period, don't suggest the result yet: save it under "Held updates", say so in the report, and check again next run.
- **Work that was rolled back** isn't an achievement yet. Hold entries about it until a fix is live. A decision or lesson that still stands can be suggested.
- **Fixes and launches** need evidence that they're live, such as a merged pull request or a working alert. If the only source is the person's own message, say "began" or hold it.
- **Team results:** state the figure without claiming the person caused it ("The flake rate fell from 9% to 1.5% during the project").
- **Misses** belong to the person. Don't suggest a bullet saying they fell short, and don't call an incident their mistake. Their part in fixing it can be a normal entry. If a source names their change as the cause, say under "Check before you accept" that the entry leaves this out, because a reader may learn it elsewhere. Link the fix rather than the incident discussion.
- **Growth areas** also belong to the person: never write in that table. The report may state a gap in evidence, at most once a month: "No Communication entries since October. That may only mean I couldn't see them." Never describe it as a weakness.

## Weekly run differences

Follow `references/weekly-run.md` with these changes:

- **Step 0:** also read `projects.md`. For each pending block, check whether its heading is now in the doc as normal text, gone, or still pending. While it is pending, don't edit inside the block: save the new facts under "Held updates" in `projects.md` and add them once it is accepted. If a block has been pending for two runs, say so in the report. Projects the person added themselves go into the list; ask for their epic and channel if they can't be found.
- **Rejected edits to existing text:** the original wording is still there. Don't propose the same change again.
- **Step 2:** GitHub and Jira are main sources. Give subagents the project list so each item comes back with a proposed project and what connected it.
- **Step 4:** match to projects instead of categories.
- **Step 6:** write with the recipes in `references/google-docs.md`, "Blocks, table rows and spacers".
- **Step 7:** use the usual report format with two changes. Group "Suggestions added" by project, one line each. Add **Check before you accept** right after it, for early results, omitted causes and anything else the person should verify; leave it out when there is nothing.

## Backfill differences

Work by project, not by month. Projects already in the doc count as confirmed and are never rewritten: suggest only what's missing.

1. **Find the projects.** Search the whole period at low detail: epics they worked on, docs they wrote, repositories with sustained work, project channels. Group into a list with a name, dates and one line on their part.
2. **Confirm the list** before writing anything. Show it as a table (name, dates, their part, suggestion) with what you left out and why. Then use AskUserQuestion only for the uncertain ones, plus "Is anything missing or misnamed?". This is the most useful question in the whole setup, because mistakes here spread to every block. Suggest 3 to 6 projects per half-year and fold small ones into others. Work that began before they joined counts from when they picked it up, for their part only.
3. **Write one project at a time, newest first.** Broad search results aren't enough for a good block, so read the design doc's tradeoffs, the discussion on key pull requests, reviews they gave, launch messages and what happened after launch. Look for 1 to 3 competency bullets; if there are none, suggest the block without them. Ask for a missing problem, role or outcome in the same session, then leave a prompt for anything still unknown. Do about three projects per run, so the person can correct the style early.
4. **Then the tables,** strongest items only, about 2 a month and 12 per run.

There is no draft tab: each block is already a single suggestion. Log entries follow "Resumable" in `references/backfill.md`, except that **Backfilled back to** names the last project finished, and says "Backfill complete." once the last project and the tables are done. Record the confirmed list in `projects.md` first, with Block set to `not written`, so an interrupted backfill can resume and weekly runs leave those projects alone.

**Keep weekly runs in step.** The first weekly window starts where the first backfill run's search ended. Weekly runs can begin before the backfill is finished; for a project whose block is `not written`, save new facts under "Held updates" for the backfill to use.

## Suggestion log fields

Besides the fields in `references/weekly-run.md`, add to each line in `suggested.jsonl`:
- `run`: the run that suggested it. `date` is when the work happened, even when date stamps are off.
- `kind`: `project-block`, `project-edit`, `non-project` or `feedback`
- `project`: the name in `projects.md`, or null
- `field`: `block`, `role`, `references`, `problem`, `outcome`, `dates`, or the competency (for bullets and table rows)
- `match`: what connected it to the project
- `final_project` and `final_field`: where an accepted entry ended up, instead of `final_category`

`edits` can also be `project-changed` (moved to another project) or `competency-changed`. Treat a `project-changed` edit as a fault in the project list: fix the mapping straight away rather than waiting for a second one.
