---
name: bill-unbilled-time
description: Find work in Invoisin that hasn't been invoiced and draft the invoices. Use when the user asks what they haven't billed, wants to invoice a client for tracked time, or is doing month-end billing.
---

# Bill unbilled time

1. Call `list_unbilled_time`, with `client_id` when the user named a client (find it with `list_clients`).
2. Show hours and amount for each client, largest first, and keep currencies apart. Point out what looks wrong before anything is billed: a rate of 0, a very old entry, a task with no notes.
3. Call `list_invoices` with `status: "draft"` for the clients being billed. If a draft is already waiting, say so and ask whether to add a second one.
4. Ask which clients to invoice, unless the user already said.
5. Call `create_invoice` with only `client_id`. That bills all of the client's unbilled time and marks it as billed. It has no date range: if the user wants only part of it, such as last month, say that this is done in Invoisin, on the client's or project's page. Don't pass `line_items` that copy tracked hours: they would stay unbilled and could be billed twice.
6. Report each draft's number, total and what it covers.

New invoices start as drafts. Say that the user reviews and sends them in Invoisin, and never say that one was sent.
