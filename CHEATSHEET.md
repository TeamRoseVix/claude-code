# 30MM Tracker Auto-Updater — Cheat Sheet

*A robot assistant in Claude for Chrome that reads your Circle community and fills
in the 30-Minute Money client tracker for you.*

---

## 🟢 Day to day: nothing to do

Once the daily timer is on, it runs itself and messages you a short summary.
Just keep your **computer awake and Chrome open** at its scheduled time — if the
machine is off or Chrome is closed, it can't run that day.

## 🔁 The only recurring chore: each new cohort

When you start a new cohort (and make its new tracker sheet):

1. Open **Claude for Chrome** → the **clock icon** (scheduled tasks).
2. Open your daily tracker task and change **one line** — the `Cohort sheet:`
   link — to the new cohort's Google Sheet link. Save.
3. **First run, watch it once:** paste the *preview* prompt (below) to eyeball
   its first batch of marks, then let the timer take over.

That's it. The skill reads the new cohort's schedule from the new sheet
automatically — you don't touch anything else.

## 👀 Once in a while: check its work

Open the **`Sync Log`** tab inside the tracker sheet. Every run it lists what it
changed and flags anyone it wasn't sure about. That's your safety net — skim it
and you always know what it did.

---

## 📋 Prompts (copy-paste into the Claude for Chrome panel)

**Preview (safe — changes nothing, just reports):**
```
Use the circle-30mm-tracker skill to run the 30MM Circle tracker sync in PREVIEW
mode — do NOT write to the sheet.
Cohort sheet: PASTE_SHEET_LINK_HERE
Tell me exactly what you would change.
```

**Real run (actually updates the sheet):**
```
Use the circle-30mm-tracker skill to run the 30MM Circle tracker sync.
Cohort sheet: PASTE_SHEET_LINK_HERE
Mark who posted this week's deliverable, add new members, write the Sync Log,
and give me a short summary.
```

---

## 🛟 What it will NEVER do (your guarantees)

- Never guesses — unsure about a name or a post? It **logs it** instead of
  marking the wrong person.
- Never overwrites a **Yes** you entered, never changes an **N/A**.
- Never touches anything but the "Accountability Post" columns.
- Never writes to a sheet if the link is missing — it stops and asks.

## 🩹 Quick fixes

| If this happens… | Do this |
|---|---|
| It didn't seem to find the skill | Check claude.ai → **Customize → Skills** → `circle-30mm-tracker` is toggled **on**. |
| A name looks wrong / got missed | Open the **Sync Log** tab — unsure matches are listed there to fix by hand. |
| "Nothing happened" today | Usually no deliverable was due, or the computer was off / Chrome closed. The summary says which. |
| Wrong cohort got updated | Fix the `Cohort sheet:` link in the scheduled task. |

---

## 📦 Where things live

- **The skill:** claude.ai → Customize → Skills → `circle-30mm-tracker`
- **The daily timer:** Claude for Chrome → clock icon
- **The backup copy of everything:** your team's `claude-code` repository

*Want it to run even when your computer is off? That's possible via a cloud +
Circle-API setup — just ask and we'll build it.*
