# Portfolio updater config

Filled in by setup. Every run reads this file first. Update it whenever the person answers a settings or tools question, and add a line to the change log.

## Person
| Setting | Value |
|---|---|
| Purpose | <promotion packet / performance review / running record / job search> |
| Role | <individual contributor / tech lead / manager / director or above / other> |
| Level (optional) | <level> |
| Start date | <YYYY-MM-DD> |
| Time zone | <e.g. America/Los_Angeles> |

## Portfolio doc
| Setting | Value |
|---|---|
| Doc ID | <Google Doc ID> |
| Entries tab ID | <tab ID> |
| Run log | <local / doc tab>; tab ID if in the doc |
| Date stamps | <on / off> |
| Backfill draft doc ID | <doc ID, or none> |

## Format
| Setting | Value |
|---|---|
| Format | <projects / categories> |
| Competencies (projects) | <names, in order, each with a one-line meaning> |
| Career ladder link (projects) | <URL, or none; never copy its text here> |

## Categories (categories format only)
<the final category and subcategory list, in doc order>

## Feedback and coaching
| Setting | Value |
|---|---|
| Primary sources | <e.g. 1:1 canvases they created / per-report notes docs / none> |
| Feedback marker | <e.g. "feedback:" / initials / none> |
| How entries are dated | <section headers / per line / none> |
| How the other person's items are marked | <initials / mentions / sections> |
| Performance Management | <included at a high level / excluded> |

## Schedule and notifications
| Setting | Value |
|---|---|
| Scheduled task | <task name>, <day and time> |
| Push notification | <start and end / end only / off> |
| Slack record to self | <yes / no>; Slack user ID <ID> |

## Unfinished items
| Setting | Value |
|---|---|
| Wanted | <yes / no> |
| Delivered to | <Slack self-message / chat report / separate Google Doc / Slack list> |
| How many | <every item / top N> |
| What counts | <all open loops / only own commitments / ...> |

## Sources
| Source | Status | Notes |
|---|---|---|
| Slack | <connected / wanted / declined / removed / not asked> | <workspace; meeting-report DM if any> |
| Jira | | <site; projects> |
| Confluence | | <site; spaces> |
| Google Drive / Docs | | |
| Meeting tool | | <which tool> |
| GitHub | | <org and repositories; main source for projects, off by default for categories> |
| Calendar | | |
| Email | | |
| Applicant tracking | | |
| Incident / paging tool | | |
| Performance review tool | | |

## Standing notes
<answers that affect future runs, e.g. "Hands-on incident work: ask each time, don't auto-skip.">

## Change log
- <YYYY-MM-DD>: Created by setup.
