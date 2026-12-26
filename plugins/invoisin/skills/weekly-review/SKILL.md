---
name: weekly-review
description: Review the week in Invoisin - hours logged, gaps, and what is waiting to be invoiced or paid. Use when the user asks how their week went, wants to check their timesheet before submitting it, or asks what needs attention.
---

# Weekly review

Read only, until the user asks for a change.

1. Settle the week: Monday to Sunday of this week, or last week if today is Monday. Say which one you used.
2. Call `list_time_entries` with `from` and `to`. Someone who manages the team sees everyone's entries; for "my week", keep only the user's own, and ask who they are if it isn't clear.
3. If the person's role allows it, also call `list_unbilled_time` and `list_invoices` with `status: "open"`. If Invoisin refuses because of their role, leave that part out without fuss.
4. Report, in this order and only where there is something to say:
   - Total hours, billable and not, then hours by project.
   - Working days with nothing logged or unusually little. A gap may be a day off: ask, don't assume.
   - Entries that need a look: no notes, no task, more than 12 hours, or the same work twice.
   - Unbilled work, by client.
   - Invoices past their due date, oldest first.
5. End with the one or two things most worth doing now, and offer to do them: log a missing day, fix an entry, draft an invoice.

`list_time_entries` returns 200 entries at most. If you get 200, split the week by project or by day before adding up.
