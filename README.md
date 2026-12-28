# Weekly hours

Track the hours you work on each project against a weekly goal. Runs in the browser and installs on a phone like an app.

**Live:** https://pedroferramos.github.io/hours_tracker/

## Features

- **Timer per project.** Tap play to start, tap again to stop. Starting one project stops the one that was running.
- **Weekly goals.** Each project has a goal in hours. A progress bar (with a tick per hour) shows how far along you are.
- **Today.** The header shows how much you've logged today (on the current week).
- **Stats screen.** The bar-chart icon opens it, with three tabs. *Overview*: this week vs last week, hours and days worked per week or month. *Projects*: time split by project, total-hours targets, and a goal history per project. *Habits*: busiest day, time of day, and average/longest session. A range picker (8 weeks, 6 months, 1 year, All) changes the charts on Overview and Projects. Archived projects count; deleted ones don't.
- **On-pace line.** In the current week, each card shows what you need per remaining day to hit the goal and, from day 3 on, where you'd end up at your pace so far (it assumes you work every day).
- **Goal history.** Stats has a card per project: the weeks in the chosen range against the goal line, how many finished weeks you hit it, and your streak.
- **Total-hours target (optional).** Set it in a project's edit menu. Stats shows progress and an estimated finish date based on your last 4 finished weeks.
- **Weekly average.** Shown on each project, calculated over finished weeks only. Weeks with no work count as zero.
- **Day-by-day bars.** Seven small bars per project show which days of the week you worked. Today is marked.
- **Sessions.** Open a project, tap *Sessions*, and edit or delete any session for the week you're viewing.
- **Add a session by hand.** Forgot to start the timer? Tap *+ Add session* (in the project's edit menu or on the Sessions screen) and enter the start and end date and time. It is stored like a normal timer session.
- **Forgotten-timer warning.** After 4 hours of running, the card asks if you forgot to stop it. It only shows while the app is open.
- **Archive and delete.** Archived and deleted projects are kept (with their hours) under *Settings → Archived & deleted*, where you can restore them. There is an Undo button right after archiving or deleting.
- **Reorder.** Press and hold a project card, then drag it up or down. The ▲/▼ buttons in the edit menu do the same.
- **Backup.** *Settings → Export data* saves a backup file (or shares it); *Import data* restores one and replaces everything currently in the app.
- **12 project colors.**
- **Light, dark or device theme.**
- **Week starts on Sunday or Monday.** Change it in *Settings*.
- **Works offline** once it has been opened.

## Install on your phone

Open the link in Chrome, then use the menu → **Install app**.

## Updating

Upload the changed files to the repo root. If you change any file, also bump the version name at the top of `sw.js` (the number at the end of `const CACHE = 'weekly-hours-vN'`) so phones drop their old cached copy.

## Your data

Stored only on the device, in the browser's local storage, and there is no sync between devices. Use *Settings → Export data* to keep a backup file: clearing the app's site data deletes your hours.
