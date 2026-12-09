# Writing to the Google Doc

If the google-workspace skill is available, read its Docs reference first. The essentials are below.

## Basics

- `read_doc` output for a real portfolio is large. Save it to a file and parse it with a script rather than reading it inline.
- Every `update_doc` batch carries `writeControl.requiredRevisionId` from a read taken after your last write. On a revision mismatch, read again and rebuild the batch; never drop the guard.
- Indices are UTF-16 positions within a tab and shift after every insert. Address the tab with `tabId` in every location and range.
- Batches are atomic: if one request fails, nothing applies.

## One suggestion per entry (two-pass method)

Google Docs merges suggestions from the same author that touch each other into one suggestion. Inserting several entries as one block of suggested text would produce one suggestion the person can only accept or reject as a whole. To keep each entry separate:

1. **Placeholders (direct edit, no SUGGEST):** for each section receiving N entries, make sure it has N empty bullets in the right place. Reuse an existing empty bullet if there is one. Add more by inserting `"\n"` at the end of the anchor paragraph (its `endIndex - 1`), so the new paragraph inherits the bullet. Then read the doc again for fresh indices and a fresh revision ID.
2. **Fill (one batch, `writeMode: "SUGGEST"`):** insert each entry's text into its own empty bullet, plus `updateTextStyle` link styling on the words that should link. Order the requests from the highest index to the lowest so earlier inserts don't shift later ones. The non-suggested paragraph breaks between bullets keep each entry a separate suggestion.
3. **Verify:** read again. Count the distinct `suggestedInsertionIds` in the tab and compare with the number of entries. Check the text and that links appear (suggested links show in `suggestedTextStyleChanges`).

An update to an existing entry, such as a date tag inserted before a smart chip, may show as two suggestions when the inserts sit on both sides of unchanged text. That's fine.

If the API refuses SUGGEST mode, don't make direct edits instead. List the entries in the report and say suggestion mode failed.

## Placement

- Under the right Heading 1 or Heading 2, below the italic guidance line.
- Newest first within a section: insert entries above older ones, in date order.

## Update log entries

The "Claude update log" tab holds one entry per run, newest first, directly under its italic intro line. Edits here are direct (not suggestions). Never change an older entry.

Format:
- Heading 2: `<YYYY-MM-DD> · <status> · <run type>`
  - status: `In progress`, `Completed`, or `Failed at step N`
  - run type: `weekly run`, `manual run`, `setup`, `backfill`, or `manual rerun, <scope>`
- Bullets, label in bold before the colon:
  - **Started:** local time, e.g. `2026-12-11 3:00 PM PST`
  - **Period covered:** `<start> to <end>`
  - **High watermark:** `activity reviewed through <run start time>`. Completed weekly or manual full runs only.
  - **Backfilled back to:** backfill runs only (the low watermark).
  - **Sources checked:** only when the set of sources differs from the newest entry that lists them, or on the first entry. List the full set.
- Nothing else: no summary of changes and no problems bullet. A failure shows in the heading; details go in the end notification.

Write the entry at the start of the run (In progress, with Started and Period covered) and update the same entry at the end. Partial reruns that cover only some sources are logged as Completed with no high watermark, so they don't move the weekly window.

## Housekeeping

Rejected suggestions leave empty bullets behind. At the start of each run, delete empty bullets (direct edit), keeping one only in sections with no entries. Never delete a bullet with text.
