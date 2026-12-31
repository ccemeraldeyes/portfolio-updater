# Sources

How to gather from each tool, and what to watch for. Count only the person's own activity inside the review window. Return a link for every item.

## What to look for in every source

Obvious outputs (docs, tickets, announcements) are easy to find. These are easy to miss:
- **Persistence and unblocking:** kept a stalled effort alive, brought the right people together, or found another way through.
- **Reuse:** someone else adopted a doc, template, worksheet or process the person made, including one from an earlier week.
- **Big themes:** when one initiative fills the week, report each distinct contribution as its own item instead of folding them into one.

## Slack

Search caps at about 20 results per query, so run several targeted queries rather than one broad one.

- **The person's own messages** (`from:` their user ID or `from:me`, within the window): decisions, announcements, process proposals, hiring, coaching, cross-team coordination, incidents. Skip chatter.
- **Feedback received:** unprompted thanks, praise or recognition sent to them in DMs, group DMs or channels. Use several queries ("thanks", "appreciate", "great job", "kudos", "helpful", plus semantic queries). The best examples name one specific behavior and why it mattered.
- **Canvases:** search with file content types and a canvas filter for the window (one day of slack on each side), with and without "only my channels", plus canvases the person created. Results include other people's canvases updated in the window. Read each one with its comment threads.
  - Canvases don't record who wrote each line. Count content as the person's only when they created the canvas and it's clearly their own content, when the item carries their mention, name or initials, or when it's their comment. Otherwise ask.
- **1:1 notes** (the configured feedback-and-coaching source, often 1:1 canvases): read every one in full, every week, including any backlog section.
  - In notes the person keeps, unsigned items are their topics. Items tagged with the other person's initials or written as the other person's view are the other person's. `<@person> will …` lines are the person's commitments (unfinished items).
  - Dates come from date section headers. Undated backlog items wait until they appear under a dated section.
  - Lines with the configured feedback marker (for example "feedback:") are feedback the person gave, positive or constructive (see `references/categories.md` for where each goes). The marker may be added later to older items, so an edited canvas can carry earlier context: use the date of the section it sits in.
  - With no marker: treat items that read like feedback as confirmation questions for the first few runs.
  - Also look for coaching and career conversations, growth plans, buddy or shadowing arrangements, and process ideas raised in 1:1s.
  - Describe the kind of conversation, never the other person's personal details (see `references/attribution-and-privacy.md`).
- **Meeting reports delivered in Slack** (for example a note-taker's DM): useful when the meeting tool's own connector isn't available. Ignore staging or duplicate bots.

## Jira

- Issues the person created, reported, was assigned or acted on in the window. Check changelogs and comments for what they personally did; there's usually no search by comment author.
- Ignore tickets created before the person joined that were later assigned to them, except for what they did after joining.

## Confluence

- Pages the person created or edited, and pages they commented on. Drafts often don't show in search, so also check their recent activity feed if the connector has one.
- Check version history before claiming authorship of a page with many contributors.

## Google Drive and Docs

- Docs, sheets and slides the person created or edited in the window, and other people's docs where they left comments.
- Skip the portfolio doc itself.
- Check revision history for ownership; files can be copied, transferred or generated. Sheets revision history doesn't show which cells changed.

## Meetings (Read AI, Claude Meetings, or another note-taker)

- Use only meetings the person attended. Meeting lists can include company meetings they could see but didn't attend.
- Claim only action items assigned to the person by name. A group action item isn't theirs.
- Meeting summaries are useful for dates, decisions and who presented, not for attributing ideas, since summaries blur who said what.
- If a connector returns no notes, fall back to reports delivered in Slack or email.

## GitHub (a main source for the projects format; otherwise optional, off by default)

- Pull requests the person authored, reviewed or merged in the window.
- State what the PR did in plain words, with no color commentary about its quality or importance.
- For the projects format, also read what a list of pull requests doesn't show:
  - **Descriptions and design discussion:** the problem, options considered, tradeoffs, rollout plan.
  - **Reviews they gave** that changed the approach or caught a real problem. An approval alone isn't evidence.
  - **Follow-through:** alerts, tests, fixes and cleanup after launch.
  - Use only the repositories named in the config. Describe the work in plain words, and never copy code into the portfolio.
- Check who did the work: a merged pull request may have several authors, and automated ones don't count.
- Many leaders prefer not to have hands-on code in a leadership portfolio, so ask during setup.

## Other sources worth offering once

Calendar (counts of 1:1s, interviews, syncs), email (recognition, reports), applicant tracking (interviews run and shadowed), incident or paging tool, performance review tool. Record every answer, including declines, in the config so it isn't asked again.
