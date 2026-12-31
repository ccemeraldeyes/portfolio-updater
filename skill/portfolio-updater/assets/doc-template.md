# Empty template: categories format

For people who want a starting doc and don't have one. If they supply a template or an existing doc, use that instead (`references/doc-structure.md`).

Create a Google Doc with this structure. Square brackets are placeholders, not date tags.

## Tab 1: "By Category"

- **Title:** `[Name]'s Portfolio` (the person can fill in their name; Claude doesn't need it)
- **Subtitle:** `[Role] · started [Month YYYY]`
- **Intro (normal text, only if date stamps are on):** "Each entry starts with the date the work happened, [YYYY-MM-DD] or [YYYY-MM], so a timeline can be generated at any time. New entries arrive as suggestions: accept or reject each one."
- For each category in the config:
  - **Heading 1:** the category name. Subcategories are Heading 2.
  - **Guidance line** (italic, grey) saying what belongs there, e.g. *"Hiring loops run, roles opened, interview process changes."*
  - **One empty bullet,** where entries will go.

## Tab 2: "Claude update log" (only if the person chose to keep the run log in the doc)

- **Intro (italic):** "One entry per run, newest first. The high watermark is the last point reviewed; the next weekly run starts there. Backfill entries record how far back history has been filled."
- Entries follow the format in `references/google-docs.md`. Example:

> **2026-12-11 · Completed · weekly run** (Heading 2)
> - **Started:** 2026-12-11 3:00 PM PST
> - **Period covered:** 2026-12-04 2:13 PM PST to 2026-12-11 3:00 PM PST
> - **High watermark:** activity reviewed through 2026-12-11 3:00 PM PST
