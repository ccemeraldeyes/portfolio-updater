# Scheduled task prompt

Use this as the prompt when creating the weekly scheduled task. Replace the placeholders.

---

Run my weekly career portfolio review using the portfolio-updater skill (weekly run mode).

- Config: `<config folder>/config.md`
- Suggestion log: `<config folder>/suggested.jsonl`

Follow references/weekly-run.md from step 0. This is an unattended run: if a confirmation question comes up and no one answers, list it in the report and ask at the start of my next interactive session. Stay read-only everywhere except the portfolio doc and the notifications set in my config.

---

Suggested settings: name `weekly-portfolio-review`; schedule from the config (for example Fridays at 3pm local time). Scheduled tasks run only while the Claude app is open; a missed week is caught up by the next run, because the window starts at the last completed high watermark.
