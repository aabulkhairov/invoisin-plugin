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
- Invoices and quotes are always drafts. You review and send them in Invoisin.
- An import shows a preview first and saves nothing until you agree. It can be undone until its records are used.
- An administrator can disconnect it at any time under Settings → API tokens.

The plugin holds only instructions and the address of Invoisin's server, `https://invoisin.com/mcp`. It runs no code of its own.

## Help

[Support](https://invoisin.com/support) · [Privacy](https://invoisin.com/privacy) · [Terms](https://invoisin.com/terms)

Made by [Nocodo LTD](https://nocodo.tech). MIT licensed.
