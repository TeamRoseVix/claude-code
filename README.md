# TeamRoseVix automation

Skills and automation for Rose Han / 30-Minute Money operations.

## `circle-30mm-tracker`

A skill for **Claude for Chrome** that updates the 30-Minute Money (30MM) client
progress tracker (Google Sheets) each day from member activity in the Circle
community at `learn.rosehan.com/c/30mm-community`.

What it does, briefly:

- Reads the cohort's tracker sheet and learns the weekly schedule from its header
  row (deliverables + deadlines) — no hardcoded calendar.
- Reads the Circle feed and the team's "show us your ___" prompt posts to find
  who submitted this week's accountability deliverable (Money Flywheel Mapper,
  Cashflow Planner, Turn-on checklist, retirement account screenshot, proof of
  buying TDF).
- Marks the matching **Accountability Post** cells (conservatively — never
  overwrites human values, never guesses a name), adds new members as rows, and
  writes an auditable `Sync Log` tab.

### Design decisions baked in

- **Browser-side:** runs in Claude for Chrome using the operator's own Circle +
  Google logins. Nothing is scraped from a server.
- **Per-cohort pointer:** the current cohort's sheet URL lives in the daily
  scheduled-task prompt. One line to update when a new cohort starts.
- **Fail safe:** no sheet URL → it stops and asks. Unsure match or unsure
  submission → it logs instead of acting. Attendance is intentionally out of
  scope for now.

### Files

- `skills/circle-30mm-tracker/SKILL.md` — the skill itself (workflow + rules).
- `skills/circle-30mm-tracker/references/field-guide.md` — header parsing,
  deadline math, deliverable recognition, name-matching examples.
- `skills/circle-30mm-tracker/references/setup.md` — how to install the skill and
  set up the daily scheduled task in Claude for Chrome.

See `references/setup.md` for installation and the scheduled-task prompt
template.
