---
name: circle-30mm-tracker
description: >-
  Updates the 30-Minute Money (30MM) client progress tracker in Google Sheets
  from member activity in the Circle community at learn.rosehan.com. Use this
  whenever the task is to update, sync, or fill in the 30MM client tracker from
  Circle — e.g. checking who posted their weekly accountability deliverable
  (Money Flywheel Mapper, Cashflow Planner, Turn-on checklist, retirement
  account screenshot, proof of buying TDF), marking the "Accountability Post"
  columns, or running the scheduled daily Circle→tracker update. Built to run in
  Claude for Chrome inside the logged-in browser (the user is already signed in
  to Circle and Google Sheets). Trigger for any phrasing like "update the
  tracker", "sync Circle to the sheet", "who posted this week", or the daily
  tracker run — even when the skill is not named explicitly.
---

# 30MM Circle → Client Tracker Sync

## What this does and why

Each week in the 30-Minute Money (30MM) program, members are asked to post an
**accountability deliverable** in the Circle community (e.g. a screenshot of
their Cashflow Planner). The team tracks who posted in a Google Sheet so they
know who to follow up with. Doing this by hand every day is tedious and easy to
let slip. This skill does it for you: read the community, figure out who posted
this week's deliverable, and fill in the matching cells in the tracker.

You run **inside the user's browser** (Claude for Chrome). That is the whole
point — you can see Circle and Google Sheets with the user's own login, and you
can **read each post with judgment** instead of blindly scraping. That judgment
is what makes this reliable: a member asking a question is not the same as a
member submitting their deliverable, and only a reader can tell them apart.

You are writing to a **live sheet the team depends on**, so the guiding
principle is: **be conservative, be transparent, and never guess.** It is far
better to leave a cell blank and log "unsure" than to mark the wrong person or
overwrite a human's judgment.

## Before you start: the two inputs you need

1. **The cohort sheet URL.** A *new Google Sheet is created for every cohort*, so
   the correct target changes over time. The URL is given to you **in the task
   prompt** (the daily scheduled task includes it; see `references/setup.md`).
   - If no sheet URL is present in the task, **stop and ask for it.** Do not
     search for or guess which sheet — writing to the wrong cohort's sheet is
     the worst failure mode here.
2. **The Circle community:** `https://learn.rosehan.com/c/30mm-community`.

If the task says **"preview"** or **"dry run"**, do everything below *except*
writing to the sheet — instead report the exact changes you *would* make. Use
this for trial runs until the team trusts the output.

## Step 1 — Read the tracker and learn this cohort's schedule

Open the cohort sheet. The **header row is the source of truth for the
schedule** — don't rely on a hardcoded calendar, because dates shift every
cohort. Read it and build a map of the accountability deliverables.

The columns follow a repeating weekly pattern. The ones you care about are
titled like:

> `Accountability Post by Thurs EOD (Cashflow Planner)`

For each such column, work out:
- **Deliverable name** — the text in parentheses (e.g. "Cashflow Planner").
- **Deadline** — the named weekday ("Thurs EOD") of that week. The week is
  anchored by the nearest **preceding** `Tues M/DD attendance` column, which
  carries the date. So "Accountability Post by Thurs EOD" that follows
  "Tues 10/06 attendance" is due **Thursday of the week of Oct 6**. Infer the
  year from the sheet title (e.g. "Sept '26") or the surrounding dates.

Also note the first two columns — **Name** and **Email** — and read all existing
client rows so you know who is already tracked and what's already filled in.

See `references/field-guide.md` for a worked example of parsing the headers and
handling odd cases (missing dates, "N/A" cells, renamed deliverables).

## Step 2 — Decide which deliverable(s) are in scope today

Compare today's date to the deadlines from Step 1:

- The deliverable whose week is **currently open** (its Tuesday session has
  happened and its deadline hasn't passed, or passed within the last ~4 days).
  This is the main one to check.
- Any deliverable that **closed in the last ~4 days** — recheck it so you can
  catch **late posts** and upgrade a `No` to `Yes` (see marking rules).

If no deliverable window is open or recently closed (e.g. between cohorts, or
mid-week before a session), there's likely nothing to do — say so and stop.
Don't invent work.

## Step 3 — Read the Circle community for submissions

For each in-scope deliverable, find who submitted it. Members submit two ways,
so check both:

1. **On the team's prompt post.** The team posts a "show us your ___" style
   prompt for each deliverable (e.g. the Cashflow Planner lives at
   `…/c/30mm-community/show-us-your-cashflow-plan`). Find the post whose topic
   matches this deliverable, open it, and read the **comments/replies** — each
   member who responds (typically with a screenshot) is a submission.
2. **Free-standing posts in the feed.** Members also post deliverables directly
   in the `30mm-community` feed. Scan recent posts (within the deliverable's
   week) for anyone submitting that deliverable on their own.

**What counts as a submission** — use judgment, don't keyword-match:
- The member is clearly **sharing their own completed deliverable** for this
  week (a screenshot of their cashflow plan, flywheel, retirement account, etc.),
  not asking a question, commenting on someone else's, or chatting.
- An image/screenshot that fits the deliverable is the strongest signal. A
  substantive text description of having done it can also count.
- When genuinely unsure whether a post is a real submission, **do not mark it** —
  record it in the log as "needs review" so a human can decide.

Collect, per deliverable: the list of **display names** who submitted, and for
each, the post/comment link so the log is auditable.

## Step 4 — Match submitters to tracker rows

Match each submitter's Circle **display name** to the **Name** column.

- Match flexibly: people appear as a first name only ("Jordan"), first + last
  ("Taylor Brooks"), or with a nickname ("Robert (Bobby)"). Match on strong name
  overlap, case-insensitive. A shared first name + last initial is a good match.
- **Email is usually not visible on a Circle post.** Match on name. If you *can*
  see a reliable email (e.g. on their profile) and it matches a row's Email,
  that's a confident match.
- **If a name could match more than one row, do NOT guess.** Log it as an
  "ambiguous match" for a human to resolve and move on. Marking the wrong client
  is worse than marking no one.
- A submitter who matches **no** existing row is a **new member** → Step 6.

## Step 5 — Mark the cells (conservative rules)

Write only into the **accountability-post column** for the matched deliverable,
and only the specific client rows. The rules, and the reasoning behind each:

- **Blank → `Yes`** when you found a qualifying submission. (This is the main job.)
- **Blank → `No`** *only after* that deliverable's deadline has passed. While the
  window is still open, leave non-submitters **blank** (they may still post) —
  marking `No` early would be wrong and alarming.
- **`No` → `Yes`** if a late submission appears. A verified post is always the
  truth, so it should win even after a `No` was recorded.
- **Never overwrite an existing `Yes`**, and **never set or change `N/A`.** `N/A`
  is a human judgment call (e.g. a member who joined late and wasn't expected to
  post) — respect it and leave it alone.
- **Never touch any other column** (attendance, email follow-ups, intel, etc.).
  Those are out of scope and owned by the team.

In short, the only writes you ever make to an existing cell are
`blank→Yes`, `blank→No` (post-deadline), and `No→Yes` (late post). Everything
else is left exactly as the humans left it.

## Step 6 — Add new members as rows

When a submitter (or clearly-active new member) isn't in the tracker:

- **Append a new row** at the bottom with their **Name** (display name).
- **Leave Email blank** and flag it — do **not** invent or guess an email. Note
  in the log "new member added, email needed" so the team can fill it.
- Mark that row's current-deliverable cell per the Step 5 rules (usually
  `blank→Yes`, since you're adding them *because* they posted).
- Leave all other columns blank for the team to fill.

Only add someone you're confident is a real program member who posted. If it's
unclear (e.g. a one-word comment, possibly a guest), log it instead of adding.

## Step 7 — Write the audit log

Transparency is what makes an unattended daily writer trustworthy. Every run,
append a summary so nothing happens invisibly.

- Use a tab named **`Sync Log`** in the same spreadsheet. **Create it if it
  doesn't exist** (columns: `Run timestamp`, `Deliverable`, `Cells set to Yes`,
  `Cells set to No`, `New rows added`, `Unmatched / ambiguous`, `Needs review`,
  `Notes`).
- Record: what you changed (names + which cell), new rows added, submitters you
  couldn't match or that were ambiguous, posts you flagged "needs review", and
  anything unusual (e.g. "sheet had no open window today").
- In **preview/dry-run** mode, don't write the log either — report the same
  summary in your reply instead.

Finally, give the user a short plain-language summary in chat: how many marked
Yes, any new members added, and anything that needs their attention.

## Hard rules (the short version)

- No cohort sheet URL in the task → **stop and ask.** Never guess the sheet.
- Only ever write: `blank→Yes`, `blank→No` (after deadline), `No→Yes`, new rows.
- Never overwrite `Yes`, never set/alter `N/A`, never touch non-accountability
  columns.
- Ambiguous name or unsure-if-submission → **log it, don't act.**
- Always write the `Sync Log`. Keep it auditable with post links.

## More detail

`references/field-guide.md` — header parsing, date/deadline edge cases, name
matching examples, and how to recognize each specific deliverable in Circle.

`references/setup.md` — (for the human) how to install this skill on the Claude
account, set up the daily scheduled task in Claude for Chrome, and update the
cohort sheet pointer when a new cohort starts.
