# Setting up the AAMM agent on the PC

For a Claude Code chat on the owner's Windows PC (the AllAppsMindMap chat is the natural one). The page side is done: AAMM v27 has the **Agent** tab and stores its data under `aamm/agent` in Firebase. This file is what is left, and it can only be done on the PC.

Read `agent/AGENT.md` first. It is the run procedure.

Rules for this setup: never ask for a password or token in chat, never print the helper login or the WhatsApp settings file, and keep every chat summary out of this public repo.

## 1. Database access for the helper account

The helper account can only write `aamm/projects` today. The agent also needs:

- read `aamm/agent` (rules, overrides, alerts, status)
- write `aamm/agent/chats`, `aamm/agent/alerts`, `aamm/agent/status`

The owner's own account must be able to read and write all of `aamm/agent`. Read the current rules from the Firebase console with the owner, write the smallest change, and walk the owner through pasting it. Do not widen anything else, and do not make any path public.

Check: on the Agent tab, **Rules → Save rules** shows "Rules saved".

## 2. Teach the sync script the agent paths

Extend `aamm-sync` (next to the AllAppsMindMap project) with commands the agent can call:

- `--agent-read` prints rules, overrides, status and the marked alerts as JSON
- `--agent-write <file>` merges chat records, alerts and status from a JSON file

Same login handling as today. Field shapes are in `AGENT.md`.

## 3. The vault

Make a `chats/` folder inside the second brain vault on Dropbox. Follow that vault's `CLAUDE.md` (frontmatter, links, log) and add `chats/` to its structure section. The existing "... Chat History" wiki pages stay; link to them from the chat pages.

## 4. The scheduled task

Create a daily scheduled task `chat-watch` in the Claude desktop app, in Auto mode, like `daily-jobs`. Its prompt: follow `agent/AGENT.md` for the rule set `chats`. Keep a working copy of AGENT.md in a `Chat-Watch` folder on Dropbox so the task does not depend on a repo checkout. Take the run time from `rules.agents.chats.time`; when the owner changes it on the page, a run notices and reschedules itself.

First run: start it by hand with the owner watching. It backfills every chat, so do it in batches and send **no** WhatsApp on the backfill; write the records and pages only.

## 5. WhatsApp

Use `sendWhatsApp` from the WhatsApp Sender folder. Send one test line and ask the owner for a screenshot: "accepted" from Meta is not proof of arrival. Note in the vault that the free test number ends about 2027-02-11.

## 6. Job alert, after Chat watch has run well for a week

- Fill the `jobs` rule set on the Agent tab with the real criteria from `Daily-Jobs/search-config.json` and `Daily-Jobs/AGENT.md`, with the owner.
- Change step 7 of `Daily-Jobs/AGENT.md`: instead of the calendar event, run steps 1 and 6 to 10 of this engine with the rule set `jobs`. Links go first in the message, as the layout says.
- Keep the calendar event for the first week of WhatsApp, then remove it when the owner says so.

## 7. Cloud stand-in, last

Only when the PC run is trusted. It needs two things the cloud does not have yet: a way to read and write `aamm/agent`, and the WhatsApp token. Both are secrets, so they go through the cloud environment's own secret form, never through chat or this repo. Ask the owner in a cloud chat on the `aamm` repo to set it up; that chat will schedule a daily cloud task that follows `AGENT.md` and only acts when `status.lastRun` is older than 26 hours.

## 8. Report

Tell the owner in a few lines: what is running, when the next run is, and what still needs them.
