---
name: pr-reviewer-artefact
description: Builds a claude.ai artifact that explains one pull request to its reviewer, with the data, APIs and behavior it changes shown in tables. Use when asked for a page, artifact or explainer for a PR's reviewer, or to reshape one.
---

# PR reviewer artefact

One page per pull request. Its reader is the **reviewer**: someone who opens the diff next to the page and wants to know what is new, what changed, what stays the same, and how big the work is. Everything on the page answers one of those four. The page shows the PR as it is at the current tip.

The rules below come from a reviewer's comments on a real page of this kind.

## Steps

1. **Gather facts from the PR itself**: the diff at the tip, line counts per part, schema and migration, enums, every API the PR adds or changes with its exact name or path, and who calls it. Read each fact in code. A name or claim that is not read goes on the page as "(TBD)" or is left off. Done when every table cell below has a source in the diff.
2. **Get real rows** from a local or test install running the branch, when the PR changes stored data. Done when each changed table has at least one real row, ids cut to their last four characters, secrets never shown.
3. **Build the page** in the section order below, then apply every rule in the reference. Done when each rule has been checked against the page, not just the ones that came to mind.
4. **Publish** with `claude-artifacts` (read its `pages` and `design` guide topics first in the session). Draw the hover bubble and check it renders: open the page and hover a row.
5. **Reshape from comments.** Each comment is one correction: apply it, reply in the thread with what changed in one or two sentences, and carry the same fix to every place the page repeats the pattern (all tables, all rows). A comment that questions the PR rather than the page gets an answer in the thread and leaves the page alone unless the author asks.

## Section order

Use the sections that apply to this PR, in this order:

1. **Summary**: one sentence, then three bullets for what the PR adds (for example tables, API, what happens to existing installs). It names every kind of change, APIs included.
2. **Line counts**: a table right under the summary, columns Part, Lines, Files (code, schema and migration, tests, generated files). It keeps the reviewer from being scared off by the total.
3. **Data**: each table once, with its real rows. A table the PR leaves alone is still shown, for its structure, labeled "existing, unchanged". No before and after pairs.
4. **How the rows connect**: short bullets naming tables and the columns that link them.
5. **Enums**: a table with Enum, Status (new or existing), Column, What it says, Values.
6. **What writes to the tables, and when**: rows grouped by who writes (migration, admin on a screen, a new API). Group names read from the customer's side, for example "Existing customer upgrades to a version with these tables (migration, runs once)".
7. **APIs**: only the ones the PR touches, columns API, Status, What it does, Tables it writes, Called by. Status is New, Existing changed or Not implemented yet. A planned API with no name yet is a row "… (name TBD)", not a paragraph.
8. **What does not change**: two or three bullets, last on the page.

## Reference

### Content
- Every column and row carries information the reviewer uses. Timestamps like `updated`, and rows that describe normal behavior (no migration on the next start), stay off.
- Each statement appears once. A sentence that repeats a table goes.
- Facts about the page's own data come from the rows. Notes on where data came from, disclaimers, and "how this was checked" sections stay off.
- Write in the present. Words like "today" or "currently" add nothing, since the whole page describes now.

### Tables
- Name tables in running text with an underline, so the reader links text to table.
- Next to a product name, put the enum value in parentheses: "Checkout (`CHECKOUT`) and billing (`BILLING`)". Name every value instead of "both" or "all".
- Column headers say what the column is ("`PaymentMethod`: new, one row per method"). Cells are full sentences that say what happens: "Gets one row of type CARD for the existing card".
- One style rule per table: bold only the group column. Each group's label makes its difference from the neighbor group plain.
- Where a row could mislead (secrets that look like provider keys), add one short note under the table.

### Real rows and example rows
- Add an **example** for the next case the PR enables (the next provider, the next type) as rows in every affected table, complete: every row that case would write.
- Background color marks rows the new code writes, real and example alike. Border marks the kind: solid for real, dashed for example.
- Every row explains itself on hover, in a bubble the page draws (a native `title` tooltip does not show inside an artifact).
- The legend is one line: "Dashed rows are an example of adding X, not real data. Hover over a row for details."
- After adding examples, update every note that counts rows or lists ids.

### Wording
- Short sentences. A sentence the reader may meet with no context from the session must still make sense.
- Product words and the customer's view first, code names in parentheses or in code formatting.
