# Writing to the Google Doc

If the google-workspace skill is available, read its Docs reference first. The essentials are below.

## Basics

- `read_doc` output for a real portfolio is large. Save it to a file and parse it with a script rather than reading it inline.
- Every `update_doc` batch carries `writeControl.requiredRevisionId` from a read taken after your last write. On a revision mismatch, read again and rebuild the batch; never drop the guard.
- Indices are UTF-16 positions within a tab and shift after every insert. Address the tab with `tabId` in every location and range.
- Batches are atomic: if one request fails, nothing applies.

## One suggestion per entry (two-pass method)

Google Docs merges suggestions from the same author that touch each other into one suggestion. Inserting several entries as one block of suggested text would produce one suggestion the person can only accept or reject as a whole. To keep each entry separate:

1. **Placeholders (direct edit, no SUGGEST):** for each section receiving N entries, make sure it has N empty bullets in the right place. Reuse an existing empty bullet if there is one. Record every one you add in `doc-map.md`. Add more by inserting `"\n"` at the end of the anchor paragraph (its `endIndex - 1`), so the new paragraph inherits the bullet. Then read the doc again for fresh indices and a fresh revision ID.
2. **Fill (one batch, `writeMode: "SUGGEST"`):** insert each entry's text into its own empty bullet, plus `updateTextStyle` link styling on the words that should link. Order the requests from the highest index to the lowest so earlier inserts don't shift later ones. The non-suggested paragraph breaks between bullets keep each entry a separate suggestion.
3. **Verify:** read again. Count the distinct `suggestedInsertionIds` in the tab and compare with the number of entries. Check the text and that links appear (suggested links show in `suggestedTextStyleChanges`).

An update to an existing entry, such as a date tag inserted before a smart chip, may show as two suggestions when the inserts sit on both sides of unchanged text. That's fine.

If the API refuses SUGGEST mode, don't make direct edits instead. List the entries in the report and say suggestion mode failed.

## Placement

- In the section named in `doc-map.md`, below its guidance text and above any example block or prompts.
- In the order the map gives, usually newest first within a section: insert entries above older ones, in date order. The one exception is competency bullets inside a project block, which run oldest first.

## Run log entries

One entry per run, newest first, in `run-log.md` or in the doc's "Claude update log" tab (directly under its italic intro line), whichever the config says. Edits to a tab are direct, not suggestions. Never change an older entry.

Format:
- Heading 2: `<YYYY-MM-DD> · <status> · <run type>`
  - status: `In progress`, `Completed`, or `Failed at step N`
  - run type: `weekly run`, `manual run`, `setup`, `backfill`, or `manual rerun, <scope>`
- Bullets, label in bold before the colon:
  - **Started:** local time, e.g. `2026-12-11 3:00 PM PST`
  - **Period covered:** `<start> to <end>`, with a time on the end. It is always the span of activity searched, never a project's own dates.
  - **High watermark:** `activity reviewed through <run start time>`. Completed weekly or manual full runs only.
  - **Backfilled back to:** backfill runs only (the low watermark).
  - **Sources checked:** only when the set of sources differs from the newest entry that lists them, or on the first entry. List the full set.
- Nothing else: no summary of changes and no problems bullet. A failure shows in the heading; details go in the end notification.

Write the entry at the start of the run (In progress, with Started and Period covered) and update the same entry at the end. Partial reruns that cover only some sources are logged as Completed with no high watermark, so they don't move the weekly window.

## Blocks, table rows and spacers

For either format, whenever a section uses blocks or a table.

These recipes were tested on a live doc. The goal is the same as above: one click per entry.

**Suggestions that touch merge.** Two new projects, two new rows or two new bullets next to each other become one suggestion, and so does anything placed against a suggestion still pending from an earlier run. Keep plain, unsuggested content between them. Where there is none, add a **spacer** by direct edit first: an empty Normal text paragraph between project blocks, an empty row between table rows. Bullets don't need one if each goes into its own placeholder bullet, because the unsuggested line breaks already separate them.

**New project block (one suggestion).** In one SUGGEST batch, insert the whole block as a single `insertText` at the start of the heading it goes above, or at the end of the section if it goes last. Then in the same batch:
1. `updateParagraphStyle`: the project heading style on the name line, `NORMAL_TEXT` on the rest.
2. `createParagraphBullets` on the lines below the name.
3. `updateTextStyle`: labels styled like the doc's existing blocks (usually bold), then links.

Set every style explicitly, because inserted text takes the style of the paragraph it lands in.

**New table row (one suggestion).** Never fill an existing empty row: each cell becomes its own suggestion, so one entry would take five clicks. Instead, in one SUGGEST batch:
1. `insertTableRow` with `insertBelow: true` on the row it goes under. Under the header row, that is `rowIndex: 0`.
2. Insert the cell text, last cell first. If the new row starts at index R (the end of the row above), the empty cells take text at R+2, R+4, R+6, R+8 and R+10 for five columns.
3. Set `bold: false` on the text when the row above is the header, because a new row copies its formatting.

For several rows, first add an empty spacer row between each pair by direct edit, then suggest the new rows around them.

**New bullet in an existing block.** For one bullet, suggest `"\n<text>"` at the end of the block's last bullet (its `endIndex - 1`); rejecting it leaves nothing behind. For more than one, when the last bullet has or is a pending suggestion, or when you're also editing the last bullet in this run (for example, replacing an `[Add outcome]` prompt), the edits would merge, so use the two-pass placeholder method above.

**Editing a field.** Add a sentence or link by inserting at the end of that paragraph. To replace a placeholder such as `[Add outcome: ...]`, insert the new text at its end and delete the placeholder in the same batch: it shows as one "Replace" suggestion. Change only the words that change.

**New paragraph entry.** Add an empty paragraph by direct edit, set to Normal text with italic, bold and bullets off, and fill it with one suggestion. Record the blank in `doc-map.md`.

**First bullet in a section with no blank left.** A new line takes the format of the line above, which may be italic guidance text. Add the placeholder by direct edit, clear its text style, then apply `createParagraphBullets`. In both cases, also set `italic: false` and `bold: false` on the filled-in text in the SUGGEST batch, because it can still pick up the guidance line's style.

**Several edits to one project** stay separate as long as they are in different paragraphs with existing text between them.

**Cleanup:** only blanks the review added, as recorded in `doc-map.md` (`references/doc-structure.md`). A blank row that belongs to the doc also works as a spacer. Delete rows from the bottom up. Never delete a row or paragraph with any content.
