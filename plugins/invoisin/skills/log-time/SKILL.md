---
name: log-time
description: Log hours to Invoisin from a plain description of the work. Use when the user says what they worked on and for how long, wants to fill in their timesheet, or asks to correct or remove an entry they logged.
---

# Log time

Turn what the user says into time entries in Invoisin, on the right project and task.

1. Call `list_projects` with `status: "active"`. Match the client or project the user named. If two could fit, ask which. If none fits, say so and list the close ones; projects are created in Invoisin, not here.
2. Pick the task from that project's own task names, spelled exactly as listed, because the task decides the rate. If none fits, ask.
3. Work out the date and the duration. "Yesterday" and "Monday" are the user's own days. `hours` takes `1.5` or `1:30`. If the user gave a start and an end, subtract the breaks they mention. Never invent a duration.
4. For several entries, or for a day that may already have some, call `list_time_entries` for those dates first. Point out anything that looks like the same work instead of logging it twice.
5. When the user gave one clear entry, log it. When you worked out several, show them as a short table (date, project, task, hours, notes) and wait for a yes.
6. Call `log_time_entry` for each. Write the notes as the user would want their client to read them, because they can appear on an invoice.
7. Report what was logged and the total for each day.

To correct an entry, find it with `list_time_entries` and use `update_time_entry`. Use `delete_time_entry` only when the user asks to remove it. Entries already invoiced or in an approved week can't be changed; pass on the reason Invoisin gives.
