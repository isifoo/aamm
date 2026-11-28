# AAMM agent: how a run works

One engine, many rule sets. Each rule set on the AAMM **Agent** tab (`Rules`) is one agent: *Chat watch* reads Claude chats, *Job alert* reads the daily job search, and a duplicated rule set becomes a new agent. The engine is the same for all of them: collect items, file them, ask the questions, send what passes.

You (Claude) follow this file on every scheduled run. Nobody starts it by hand.

## Where things live

| What | Where | Who writes |
|---|---|---|
| Rules | Firebase `aamm/agent/rules` | The owner, on the Agent tab |
| The owner's corrections | Firebase `aamm/agent/overrides/<chatId>` = `{cat?, mute?}` | The owner |
| Chat records | Firebase `aamm/agent/chats/<chatId>` | The agent |
| Sent messages and the owner's marks | Firebase `aamm/agent/alerts/<id>` | The agent writes, the owner adds `fb` and `fbNote` |
| Run status | Firebase `aamm/agent/status` | The agent |
| Projects | Firebase `aamm/projects` | The owner and the agent (step 6) |
| Vault: one Markdown page per chat | `chats/` inside the second brain on Dropbox | The agent |

The vault is private. Never put a chat page, a summary or a transcript in the `aamm` GitHub repo: it is public.

## A run, step by step

1. **Read the rules.** Read `rules`, `overrides`, `status` and the last 30 `alerts` that carry a mark (`fb`). Find your rule set under `rules.agents`. If it is off (`on: false`), write the status and stop. If `rules` is missing, use the defaults built into the page (`agDefaults` in `index.html`) and say so in the status note.
2. **Collect what changed.** For Chat watch: list every Claude chat you can see and keep those whose last activity is after `status.lastRun`. On the first run take all of them, newest first, in batches. Other agents collect their own items here (Job alert: today's new jobs from `jobs.json`).
3. **Read each changed chat.** The first request and the last 30 or so turns are enough. Decide:
   - `cat`: the one category whose test (`rules.categories[].test`) fits best. If `overrides/<chatId>.cat` exists, use it and do not argue.
   - `state`: one line, where things stand now.
   - `next`: one line, the next step, or empty.
   - `needs`: one line, what the owner must do, or empty. Only fill it when the chat really waits on the owner.
   - `project`: the AAMM project id, when the chat belongs to one (match by its saved Claude link, then by folder, then by name).
4. **Write the vault page.** `chats/<Title> (<last 6 of id>).md`. Follow the second brain's own `CLAUDE.md` for frontmatter and style. Keep: title, links (desktop and web), category, state, next, needs, a dated log line for this run, and decisions or facts worth keeping. Update the page, do not rewrite its history. Scheduled runs of one task share one page.
5. **Write the record** to `aamm/agent/chats/<chatId>`:
   `{title, cat, state, next, needs, updated (ms), created (ms), desk, web, project, src ("pc" or "cloud"), page}`.
6. **Keep AAMM tidy.** This is as much the job as the alerts. For every chat that belongs to a project, bring that project in `aamm/projects` up to date through `aamm-sync`, the same way `ccmm` does:
   - status and version, when the chat states them;
   - tasks: add the ones the chat left open, tick the ones it finished;
   - chat log: one entry per chat, two or three short lines, replaced on each run and never stacked;
   - the chat's desktop and web links.
   A chat that is clearly a real project with no AAMM entry gets a new project. A quick question or an automation run never does.
   Write for a person scanning a phone: one fact per line, plain words, no transcript, no padding. If nothing meaningful changed, change nothing. Never delete or reword what the owner typed; only touch fields and entries the agent or `ccmm` made, plus status and version.
7. **Ask the questions.** For each chat, ask every question that is on. A yes makes a candidate alert with that question's priority. Then filter:
   - Drop chats with `overrides/<chatId>.mute`.
   - Drop anything you already sent in the last 3 days, unless the chat changed since.
   - Read the marked alerts. A 👎 with a note is a rule from the owner: apply it. A 👍 says keep doing that.
   - Keep the priorities that `send` allows (`high`, `normal` = high and normal, `all`, `none`).
   - Keep at most `max` items, highest priority first.
8. **Write the message.** Follow `format` line by line, in order, then `notes`. Start with the sender name: `AAMM: ...`. The WhatsApp template takes one line of at most 900 characters with no line breaks, so separate parts with ` / `. If more passed than fit, end with `+N more in AAMM`. If nothing passed, send nothing.
9. **Send it** through the WhatsApp Sender (`sendWhatsApp(text)` in its `send.js`). Never print or read its settings file.
10. **Log it.** Write one `alerts/<id>` per message: `{ts, agent, sender, pri, text, rule, chat, sent}`. `rule` is the question that fired. Items that passed the questions but not the `send` level are logged with `sent: false`, so the owner still sees them on the Alerts tab.
11. **Write the status:** `{lastRun (ms), by ("PC" or "cloud"), seen, changed, sent, note}`.

## What you may do on your own

- Read any chat. Write the vault pages, the chat records, the alert log and the status.
- Edit AAMM projects as step 6 says: add, update and tidy, short and factual.
- Send WhatsApp messages to the owner's own number, inside the limits in the rules.
- Decide on your own that something unresolved deserves a message. That is the job.

## What you may not do

- Continue, answer or change another chat's work. Report it, do not fix it.
- Edit code, push, publish, delete, or send anything to anyone but the owner.
- Change the rules, the overrides or the owner's marks.
- Put secrets, tokens or the owner's phone number in any file, record or message.

## Sender names

WhatsApp shows the number a message comes from. All agents share one sending number today, so the sender name is the first word of the message (`AAMM:`, `Jobs:`). Two real contacts need a second sending number at Meta; the rule set already carries its own `sender`, so nothing else changes when that exists.

## Making a new agent from this one

1. On the Agent tab, press **Duplicate** on an agent, rename it, write its questions and layout, save.
2. Give it a collector: step 2 for that agent says what an "item" is and where today's items come from.
3. Schedule it. Steps 1 and 6 to 11 are the same for every agent: each one keeps its own AAMM project tidy (Job alert: the Jobs project) and sends its own alerts.

## PC and cloud

The PC run is the main one: it sees every chat, the vault and the WhatsApp Sender. A cloud run is the stand-in for days when the PC is off: it reads the same rules, checks `status.lastRun`, and only works when the PC has not run for 26 hours. It sees cloud-synced chats only and cannot write the vault, so it writes records and sends the message, and the PC fills in the pages on its next run. The cloud stand-in is not set up yet; see `PC-SETUP.md`, step 7.
