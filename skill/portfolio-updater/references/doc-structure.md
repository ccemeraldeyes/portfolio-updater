# Working with the person's document

The portfolio is the person's document, and they may use it with this skill, without it, or with another tool. So the skill fills in the structure it finds and keeps its own records elsewhere. This applies to both formats.

## Contents
- Where the doc comes from
- The doc map
- Leave alone what you didn't write
- Date stamps
- The run log
- The saved copy
- Entries that came from somewhere else
- Upgrading from an earlier version
- If the local files are lost

## Where the doc comes from

Three ways to start. All of them end with a doc map, and none requires restructuring anything.

1. **Their own doc, partly or fully filled in.** Use it as it is.
2. **A blank template they supply.** If it's a shared template (someone else owns it, others use it, or it is a published "template"), never write in it: offer to make a copy for them, and confirm first. If it's already their own copy, use it.
3. **An empty template from this skill.** Offer `assets/doc-template-projects.md` or `assets/doc-template.md`. They can ask for this on its own, before or without setup. Create the doc, give them the link, and let them change anything they like; then read it back to make the map, rather than assuming it still matches the asset.

Reorganize a doc only if the person asks for that. Show the new outline first and get a yes, keep all their content, and tell them File > Version history can undo it.

## The doc map

`doc-map.md` in the config folder (from `assets/doc-map-template.md`) records how this doc works. Build it at setup by reading the doc, show the person a short summary ("New projects go under Projects, in blocks with these five fields. I won't write in Growth areas."), and correct it from their answer.

For each section, record:
- **Heading** text, and which tab
- **Shape:** `bullets`, `table`, `blocks` or `paragraphs`, with the exact field labels or column names, and how labels are styled
- **What belongs there,** from its guidance text, or from the entries already in it
- **Order:** newest first, oldest first, or none
- **Who writes it:** the review, or only the person. Growth areas, goals, self-ratings and anything addressed to the person are theirs unless they say otherwise.
- **Blank bullets and rows that belong to the doc,** as a count
- **Instructions, prompts and example entries,** so they're never mistaken for content

Then write in the shape the section already has: a row where there's a table, a bullet where there's a list, a filled-in copy of the block where there are blocks. Use the doc's labels and column names, not this skill's. Existing entries, then the section's own guidance, are the best guide to voice and length, and override this skill's word limits. If the doc asks for parts the evidence doesn't show (such as "context, decision, result"), leave a short prompt for the missing part instead of inferring it. Check that an entry is true under its heading and column names too: writing up a decision isn't enough for "Decisions I drove". If a section has no obvious place for something, put it in the closest one, or under "Also considered"; don't add a section.

**Each run,** compare the doc's headings, labels and columns with the map. If the person renamed, added, moved or removed something, update the map and follow the new structure. A section with a new heading but the same columns, guidance or entries was renamed, not removed. If a section the review writes to is gone, treat that as a decision: stop writing that kind of entry, and say so once in the report.

Competencies or categories named in the doc win over the defaults in this skill.

## Leave alone what you didn't write

Never edit, move or delete instructions, prompts, example blocks, headings, blank rows, blank bullets or entries the review didn't create. An edit to an existing entry is always a suggestion.

- **Example blocks** ("[Project name]", "Copy this block"): put new blocks above the example, and leave the example in place. The same goes for example rows in a table. If the person's own rows are below the example, add new rows among theirs instead, in the section's order.
- **Blank bullets** can be filled with a suggestion, because rejecting it leaves the blank as it was. If it's accepted, lower that section's blank count in the map. **Blank rows** can't: each cell would be a separate suggestion. Leave them and suggest a whole new row above them.
- **Cleanup** covers only blanks the review added. Record each one in the map under "Blanks added by the review" when you add it (section, what it sits next to). At the start of each run, remove those that are still completely empty and that no pending suggestion touches. Take an item off the list only when it has been removed or filled, so a blank under a pending suggestion is still cleaned up if that suggestion is rejected later. Never go below the section's own blank count. If you can't tell whose a blank is, leave it.

## Date stamps

The config's `Date stamps` setting is `on` or `off`. If the doc's own entries or labels already show a convention, follow it and don't ask. Otherwise ask at setup:
- **Categories:** suggest `on`. One-line entries have no other date, and stamps let the list become a timeline.
- **Projects:** suggest `off`. The block already has dates. Offer stamps on competency bullets as a help for review periods.

A date field or column that is part of the doc is always filled in, whatever this setting says, and a row or block that has one never gets a stamp as well. Use calendar quarters unless the source says otherwise. With stamps off, leave out the `[YYYY-MM-DD]` prefix wherever this skill's examples show one.

When a message is the only evidence of when something happened, use the message's date and don't claim the work was done that day.

Either way, every line in `suggested.jsonl` records the date of the work, so a timeline or a list for one review period can always be made from the log.

## The run log

The config's `Run log` setting says where it is kept. There is only ever one:
- **`local`** (default): `run-log.md` in the config folder. A portfolio shared with a manager then shows no trace of the tool.
- **`doc tab`:** a "Claude update log" tab in the portfolio, for people who want to see it in Docs. Add the tab only if they choose this.

The entry format is the same in both (`references/google-docs.md`). Newest first; never change an older entry.

## The saved copy

`last-seen.md` in the config folder holds the portfolio's text as it was when the last run finished: every section the review reads or writes, with pending suggestions marked `[pending]`. It is how a run sees what the person did since then, without needing anything in the doc.

- **At the start of a run,** compare the doc with it. For each logged entry, find where it is now by evidence link first, then by its place in the saved copy, then by similar wording and date.
- **At the end of a completed run,** replace it. If the run fails, keep the old one, so the next run still sees every change.
- If a reworded entry can't be matched with confidence, mark its log line `unclear`, leave the doc alone, and don't suggest it again.
- It can contain names the person typed, so keep it on their machine, readable only by them (`chmod 600`). Never copy it anywhere or quote it in a report.

## Entries that came from somewhere else

The person may add entries by hand, and other tools may add them too. Log each one with `source: "external"` and status `accepted`: it is already covered, so don't suggest it or a variation of it. The one exception is filling a gap the person left on purpose, such as an `[Add outcome]` prompt. Don't treat it as something the review missed or learn preferences from it, unless the person says "you should have caught this".

At setup, log everything already in the doc the same way, with `source: "existing"`.

## Upgrading from an earlier version

If `config.md` exists but `doc-map.md` doesn't, the person set up before these files existed. At the start of the next run, before anything else:
1. Keep what they have. If the doc has a log tab, set `Run log: doc tab`. If its entries have date stamps, set `Date stamps: on`. Don't move or remove either one.
2. Build `doc-map.md` from the doc, without asking. Mention it in the report.
3. Read the watermark as usual, sync the pending suggestions without a saved copy this once, and save the first `last-seen.md` at the end.

## If the local files are lost

A new computer or a deleted folder shouldn't mean starting over. If `config.md` is missing, ask whether they already have a portfolio this skill was writing to. In an unattended run, stop and say in the notification that the settings are missing; don't guess. If so, don't run setup or copy a template again:
1. Ask for the doc and rebuild `doc-map.md`. List any blanks that look like leftovers and ask before removing them.
2. Log settled entries as `existing`. Log suggestions that are still open in Docs as `pending`, so accepting or rejecting them is still noticed.
3. Ask what date to review from. If the doc has a log tab, offer its newest watermark. Write a run log entry, `<date> · Completed · recovery`, with that date as its **High watermark**, so the next run starts there.
4. Ask only the setup questions that the doc can't answer, and create the missing files. For the projects format, rebuild `projects.md` from the blocks and confirm the links.
5. Check whether the scheduled task still exists on this computer, and offer to recreate it.
6. Tell them what couldn't be recovered: rejected suggestions, so a few may come back, and learned preferences, which will build up again.
7. Then do the run they asked for.
