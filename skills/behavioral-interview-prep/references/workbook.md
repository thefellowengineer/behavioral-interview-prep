# The prep workbook

One spreadsheet, five tabs. Create it at the end of catalog building and keep updating the same workbook. Use a spreadsheet artifact in the candidate's Claude account if one is available, so it stays in one place and they never have to re-upload it. Only if that's not possible, use an .xlsx file, and tell them they'll need to share the latest copy each session.

## Tab 1: Profile

| Field | Value |
|---|---|
| Target level | mid / senior / staff / not given |
| Target company | name / not given |
| Format | CARL / STAR / candidate's own (name it) |
| Created | date |
| Last updated | date |

## Tab 2: Original stories

What the candidate gave, **exactly as given**: their words, unedited. If it came as one long document, split it only at clear story boundaries.

| ID | Original text | Source (doc, chat, story mining) | Date added |
|---|---|---|---|

This tab is the record of what they said. Every fact in the Story bank must trace back to a row here or to an answer they gave later. Add their later answers here too, as new rows linked to the same ID (e.g. "S3, follow-up answer").

## Tab 3: Story bank

One row per **delivery version**. A story with two angles gets two rows sharing the same ID.

| ID | Title | Angle / question type | Format sections (Context, Action, Result, Learning, or Situation, Task, Action, Result) | Lead with | Memory cue | Level read | Gaps | Status | Last practiced |
|---|---|---|---|---|---|---|---|---|---|

- Put each section of the format in its own column.
- **Memory cue:** 3 to 6 words you write yourself, so a short reference from the candidate points to one story.
- **Gaps:** anything missing, phrased as a question to the candidate. Don't ask these before practice. Fill them from what the candidate says in story delivery practice. Never fill a gap yourself.
- **Status:** untested / practiced / interview-ready.
- Add rows for the two openers, "Tell me about yourself" and "Why this company / role", with ID `O1` and `O2`. O2 is never empty: without a company, it's a general "why this kind of role" draft.

## Tab 4: Coverage

Its own tab, so the candidate sees it at a glance. Two grids, one above the other:

1. **Your areas** (only if the candidate brought their own areas, such as signal areas from their journal): their areas down the side, story IDs across the top.
2. **Question types** (always): the common question types from `catalog.md` down the side, story IDs across the top.

In each grid:

- Mark a cell (✓ or a filled colour) where a story's delivery version covers that row.
- Add a **Count** column at the end of each row.
- Colour each row by count: **red** for 0 (no story yet), **amber** for 1 (risky if that story gets used early), **green** for 2 or more.
- Add a short legend above the grids, and a one-line summary at the top (for example "11 of 13 question types covered. No story yet: changing your mind, tough feedback received").

Update it whenever the Story bank changes. Point the candidate to this tab after the catalog is built.

## Tab 5: Practice log

| Date | Mode | Voice or text | Story ID | Question | Estimated time | Fit (selection drill) | What worked | Main fix | Next focus |
|---|---|---|---|---|---|---|---|---|---|

- One row per question or attempt.
- Leave **Estimated time** blank for typed answers.
- In mock interviews, add one summary row for the overall debrief as well.

## Importing an existing catalog

When the candidate brings their own catalog (any structure, for example a journal with several tabs, delivery cuts, opener drafts or their own signal areas):

- **Read all of it. Never edit their file.** It stays theirs, exactly as it is.
- Build this workbook from it:
  - **Profile:** their level and any company they gave, and their format as it is (STAR, CARL or their own).
  - **Original stories:** their raw stories, copied unchanged.
  - **Story bank:** their structured or delivery versions (such as delivery cuts) as the delivery rows, in their wording. Add the memory cue and Gaps columns yourself. Write extra angle versions only where a story clearly supports one they don't have.
  - **O1 / O2:** their opener drafts as given, if they have them. Otherwise write them as described in `catalog.md`.
  - **Coverage:** their own areas as the first grid, the skill's question types as the second.
  - **Practice log:** carry over any practice history they kept.
- Anything that doesn't fit a tab (for example notes or reflections) still counts as their material: use it in practice, and put it in Original stories if it holds story facts.
- Say in one line how their material was mapped, then move on to practice.
