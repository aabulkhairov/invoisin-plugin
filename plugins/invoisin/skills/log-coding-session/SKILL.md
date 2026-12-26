---
name: log-coding-session
description: Log the current coding session, or a day of work in a repository, to Invoisin as billable time with a clear note. Use when the user finishes a piece of work and wants to log it, asks to track time for this session or repository, or wants commits turned into a timesheet.
---

# Log a coding session

Turn work in this repository into a time entry a client could read on an invoice.

## Find the work

- For this session: use what was done in the conversation and when it began.
- For a day or a range: read the history, for example `git log --all --no-merges --since="2026-01-05 00:00" --until="2026-01-06 00:00" --author="$(git config user.email)" --date=iso --pretty="%h %ad %s"`.

## Estimate the time, then ask

Commit times show when work was saved, not how long it took. Offer an estimate and say how you got it: group commits less than about 90 minutes apart, and add some time before the first one of each group. For this session, use its length without long gaps. Round to the nearest quarter hour. **Always let the user confirm or change the hours before logging.** Don't count the assistant's own running time as the user's work unless they say so.

## Match the project

Call `list_projects` with `status: "active"` and match on the repository's name, its remote's owner, or the client's name. If there is no clear match, ask once, and reuse the answer for the rest of the conversation. Choose the task from that project's list, spelled exactly.

## Check, confirm, log

1. Call `list_time_entries` for the project and dates. If this work is already there, say so and offer to update that entry.
2. Show one line for each entry: date, project, task, hours, note. Wait for a yes.
3. Call `log_time_entry` for each and report the total.

## The note

One or two plain sentences on the outcome: "Checkout: fixed double charges on retry and added tests." Leave out commit hashes, file names, code, secrets, internal addresses and anything about other clients. Add a ticket number if the commits or the branch name one.
