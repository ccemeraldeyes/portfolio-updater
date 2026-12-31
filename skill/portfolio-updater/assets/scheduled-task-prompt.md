# Scheduled task prompt

Use this as the prompt when creating the weekly scheduled task. Replace the placeholders.

---

Run my weekly career portfolio review using the portfolio-updater skill (weekly run mode).

- Config: `<config folder>/config.md`
- Suggestion log: `<config folder>/suggested.jsonl`
- Doc map: `<config folder>/doc-map.md`
- Run log and saved copy: `<config folder>/run-log.md`, `<config folder>/last-seen.md`
- Learned preferences: `<config folder>/preferences.md`
- Project list (projects format only): `<config folder>/projects.md`

Follow references/weekly-run.md from step 0. This is an unattended run: prefer carefully worded suggestions over questions, list at most 3 new questions in the report, and let unanswered ones expire at the next run. Stay read-only everywhere except the portfolio doc and the notifications set in my config.

---

Suggested settings: name `weekly-portfolio-review`; schedule from the config (for example Fridays at 3pm local time). Scheduled tasks run only while the Claude app is open; a missed week is caught up by the next run, because the window starts at the last completed high watermark.
