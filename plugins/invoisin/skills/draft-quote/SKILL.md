---
name: draft-quote
description: Draft a quote or estimate in Invoisin from a brief, an email or a conversation about scope. Use when the user wants to price work for a client, or asks how earlier quotes are doing.
---

# Draft a quote

1. Find the client with `list_clients`. If the client is new, confirm the name, email and currency with the user, then call `create_client`.
2. Break the work into lines a client understands. Each has a name, a short description of what they get, a quantity and a unit price.
3. Take prices from the user, from their brief or from an earlier quote they point to. If you suggest hours or a price yourself, say that it is your estimate and ask before using it. Never fill in a price without saying so.
4. Show the lines with the total and the date it is valid until (30 days unless told otherwise), and wait for a yes.
5. Call `create_quote` with a `subject`. Put assumptions and what is excluded in `notes`; the client sees them.
6. Report the number and the total. The quote is a draft: the user reviews and sends it in Invoisin.

To change a draft use `update_quote`. For "how are my quotes doing", use `list_quotes`: which were opened, which run out soon, which were accepted and have an invoice drafted.
