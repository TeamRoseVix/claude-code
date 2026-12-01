# Setup guide (for the human)

How to put this skill to work in **Claude for Chrome** and have it run every day.
This is for you (the operator), not something Claude loads at runtime.

## What runs where

- **The browser does the work.** Claude for Chrome operates inside your logged-in
  Chrome, so it can see Circle (`learn.rosehan.com`) and your Google Sheets with
  your own accounts. Nothing is scraped from a server — it's your browser.
- **Requirements for the daily run:** your computer must be **awake** and
  **Chrome open** at the scheduled time. Scheduled tasks don't run on a sleeping
  machine. (A desktop that stays on, or a consistent time when your laptop is
  open, works best.)

## One-time: install the skill on your Claude account

Claude for Chrome can use the skills on your Claude account. Install this one:

1. Package it (done for you in this repo) — you'll have a `circle-30mm-tracker.skill`
   file. If you only have the folder, it can be zipped/packaged with the
   skill-creator's `package_skill.py`.
2. Add it to your account's skills (claude.ai → Settings → **Capabilities /
   Skills** → upload), then make sure skills are enabled for the Chrome
   extension. The exact menu labels move around as the product updates — if you
   don't see it, check the extension's settings for a Skills/Capabilities toggle.
3. Confirm the Google Sheets connector (and, if offered, a Circle/browser
   permission) is enabled so Claude can read and write your sheet.

## One-time: create the daily scheduled task

1. Open the Claude for Chrome side panel and find the **clock icon** (scheduled
   tasks / shortcuts), usually top-right of the panel.
2. Create a new recurring task set to **Daily**, at a time your machine is on and
   Chrome is open (e.g. late morning, after members have had time to post the
   night before).
3. Paste a prompt like the **template below**, with the current cohort's sheet
   URL filled in. The sheet URL in this prompt **is** the config pointer — it's
   how the skill knows which cohort to update.

### Scheduled task prompt template

```
Run the 30MM Circle tracker sync.

Cohort sheet: https://docs.google.com/spreadsheets/d/<CURRENT_COHORT_SHEET_ID>/edit

Update this cohort's Client Tracker from the 30mm-community Circle feed,
following the circle-30mm-tracker skill. Mark who posted this week's
accountability deliverable, add any new members, write the Sync Log, and give me
a short summary of what changed.
```

### Trial runs first (recommended)

Until you trust it, add the word **preview** so it reports proposed changes
without writing to the sheet:

```
Run the 30MM Circle tracker sync in PREVIEW mode (do not write to the sheet).
Cohort sheet: https://docs.google.com/spreadsheets/d/<CURRENT_COHORT_SHEET_ID>/edit
Tell me exactly what you would change.
```

Run preview for a few days, confirm the Yes/No calls and name matches look
right, then remove "preview" to let it write.

## Each new cohort: update one line

When a cohort ends and you create the next cohort's sheet, **edit the scheduled
task prompt** and replace the `Cohort sheet:` URL with the new sheet's URL.
That's the only change needed — the skill reads the schedule and deliverables
from the new sheet's own header row.

## When something's off

- **Marked the wrong person / unsure matches:** check the `Sync Log` tab in the
  sheet — ambiguous and unmatched posters are listed there for you to resolve by
  hand. The skill is designed to *not* guess, so these land in the log instead of
  as wrong marks.
- **Nothing happened:** likely no deliverable window was open that day, or the
  machine was asleep / Chrome closed at run time. The log (or the run summary)
  will say which.
- **Wrong sheet risk:** if the `Cohort sheet:` URL is missing from the task, the
  skill stops and asks rather than guessing — so a blank/stale pointer fails
  safe.
