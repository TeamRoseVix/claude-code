# Field guide: parsing the tracker and recognizing deliverables

Read this when you need the details behind the main workflow: how to parse the
header row, compute deadlines, match names, and recognize each deliverable in
Circle. The deliverables and dates **change every cohort**, so always defer to
the actual header row of the sheet you were given — the examples below are from
one real cohort and are illustrations, not a fixed schedule.

## 1. The weekly column pattern

A cohort tracker repeats a weekly block. From the "Sept '26" cohort, the header
row read (abbreviated):

```
Name | Email | intel | Salaried? | Focus Group? |
Tues 9/29 attendance | Accountability Post by Wed EOD (Money Flywheel Mapper) | Thurs personal follow-up by email | Sat 10/03 attendance |
Tues 10/06 attendance | Accountability Post by Thurs EOD (Cashflow Planner) | Friday personal follow-up by email | Sat 10/10 attendance |
Tues 10/13 attendance | Accountability Post by Thurs EOD (Turn-on checklist) | Friday personal follow-up by email | Sat 10/17 attendance |
Tues 10/20 attendance | Accountability Post by Thurs EOD (retirement account screenshot) | Friday personal follow-up by email | Sat 10/24 attendance |
Tues 10/27 attendance | Accountability Post by Thurs EOD (proof of buying TDF) | ...
```

**You only write to the `Accountability Post by … (…)` columns.** Everything
else (attendance, personal follow-up, intel) is owned by the team.

## 2. Computing a deliverable's deadline

Each accountability column names a weekday ("Wed EOD", "Thurs EOD") but not a
full date. Anchor it to the **nearest preceding `Tues M/DD attendance`** column,
which carries the date:

- `Accountability Post by Wed EOD (Money Flywheel Mapper)` follows
  `Tues 9/29` → due **Wed Sep 30** (the Wednesday of that same week).
- `Accountability Post by Thurs EOD (Cashflow Planner)` follows
  `Tues 10/06` → due **Thurs Oct 8**.

Infer the **year** from the sheet title ("… Sept '26") or the run date. If a
`Tues M/DD` date is missing or ambiguous, fall back to: the deadline is in the
same week as that block's session; if you can't determine it confidently, log
"couldn't determine deadline for <deliverable>" and skip marking `No` for it
(you can still mark `Yes` for confirmed posts).

**In scope "today"** = the deliverable whose deadline is today or within the last
~4 days (recheck for late posts), plus the one whose window is currently open
(session happened, deadline not yet passed).

## 3. Recognizing each deliverable in Circle

Members submit on the team's "show us your ___" prompt post (read its
comments/replies) and sometimes as free-standing feed posts. Find the prompt
post whose topic matches the deliverable name from the header. Known examples:

| Deliverable (header text)      | What a real submission looks like                                   | Likely prompt post |
|--------------------------------|----------------------------------------------------------------------|--------------------|
| Money Flywheel Mapper          | A filled-in money-flywheel worksheet/diagram (their own numbers)     | "show us your money flywheel" |
| Cashflow Planner               | A screenshot of their cashflow/budget plan                           | `show-us-your-cashflow-plan` (confirmed) |
| Turn-on checklist              | Their completed "turn-on" checklist (automation/accounts turned on)  | "show us your turn-on checklist" |
| retirement account screenshot  | A screenshot of an opened/funded retirement account (401k, IRA)      | "show us your retirement account" |
| proof of buying TDF            | A screenshot showing a Target Date Fund purchase/holding             | "show us proof you bought your TDF" |

These are cues, not rules — deliverables may be renamed or reordered per cohort.
Trust the **header text** for which column to fill, and the **post content** for
whether someone genuinely submitted it. If you can't find a matching prompt post,
rely on free-standing feed posts and the deliverable description; if you still
can't tell, log it rather than guessing.

## 4. Name matching examples

Name-column values vary in shape: single names ("Jordan", "Taylor"), full names
("Taylor Brooks", "Dana Rivera"), and nicknames ("Robert (Bobby)"). Circle
display names won't always match exactly. (Names here are illustrative.)

- **Confident match:** display "Taylor Brooks" → row "Taylor Brooks". Display
  "Bobby" → row "Robert (Bobby)" (nickname in parentheses). Display "Dana R." →
  row "Dana Rivera" if no other "Dana" exists.
- **Ambiguous (do NOT guess, log it):** display "Chris" when there are rows
  "Chris Morgan" **and** "Chris Nolan". Display "Dana" when both "Dana Rivera"
  and "Danielle" exist and the post gives no other signal.
- **No match → new member** (Step 6): display "Sam Patel" with no similar row.

When in doubt, prefer logging an ambiguous/unmatched entry over marking a cell.
A human can resolve a name in seconds; an incorrectly marked client erodes trust
in the whole tracker.

## 5. "N/A" and other human-entered values

Cells may already contain `Yes`, `No`, or `N/A` entered by the team. `N/A`
usually means "not expected to post this week" (joined late, exempt, etc.).
**Treat every existing non-blank value as off-limits**, with the single
exception of upgrading a `No` to `Yes` when you have a verified late post. Never
convert anything to `N/A` yourself.

## 6. If the sheet structure looks different than expected

Cohorts evolve. If you don't find `Accountability Post by … (…)` columns, or the
layout is unfamiliar:

- Don't force a match or write anything speculative.
- Identify the accountability columns as best you can from the header wording,
  and if you're not confident, **stop and report what you see** to the user so
  they can point you at the right columns. A short pause for confirmation is
  cheap; a corrupted tracker is not.
