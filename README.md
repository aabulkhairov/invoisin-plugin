# Invoisin for Claude, ChatGPT and Codex

Track time, bill it, and bring your history with you. [Invoisin](https://invoisin.com) is invoicing and time tracking for service companies. This plugin connects your assistant to your Invoisin workspace and teaches it six jobs.

| Skill | Ask for example |
| --- | --- |
| `log-coding-session` | "Log this session to Northlight." |
| `log-time` | "Two hours on the Halden contract yesterday, review." |
| `bill-unbilled-time` | "What haven't I billed? Draft the invoices." |
| `draft-quote` | "Quote this brief at 100 an hour." |
| `weekly-review` | "How did my week go?" |
| `import-data` | "Import this Toggl export into Invoisin." |

## Install

Claude Code:

    /plugin install invoisin --marketplace aabulkhairov/invoisin-plugin

Codex:

    codex plugin marketplace add aabulkhairov/invoisin-plugin
    codex plugin add invoisin@invoisin

## Connect

The first time a skill needs your workspace, your assistant opens Invoisin's sign-in page. Choose the workspace and what the assistant may do: read only, read and write, or read, write and delete. You need an [Invoisin account](https://invoisin.com). There is no key to copy.

## What it can and can't do

- It acts as you, within your role in the workspace. A member can log and correct their own time; importing takes an administrator.
- New invoices and quotes start as drafts. You review and send them in Invoisin.
- An import shows a preview first and saves nothing until you agree. It can be undone until its records are used.
- An administrator can disconnect it at any time under Settings → API tokens.

### Changing and deleting

With your permission, the assistant can also change and delete things in your workspace. It can permanently delete projects with their time, clients without invoices, time entries, tasks, draft invoices and draft quotes, remove bookings and time off, and undo an import. It can finalize a draft invoice or void an open one, which also updates QuickBooks or Xero if you connected them, and edit a quote the client can already see. An administrator can use it to invite people by email, remove them and change their roles. It never emails invoices or quotes to your clients and never takes or makes payments.

### What runs on your computer

The plugin holds only instructions and the address of Invoisin's server, `https://invoisin.com/mcp`. It contains no scripts or programs. Two skills may ask your assistant to run a command in your terminal, under your assistant's own permission settings:

- `log-coding-session` reads your commit history with `git log` when you ask to log a day or a range.
- `import-data` uploads the CSV files you chose to invoisin.com with `curl`. The command is written in the skill; nothing the server returns is run. Without a terminal, the assistant sends their text through the connection instead.

## Help

[Support](https://invoisin.com/support) · [Privacy](https://invoisin.com/privacy) · [Terms](https://invoisin.com/terms)

Made by [Nocodo LTD](https://nocodo.tech). MIT licensed.
