---
id: BR-01m3mbeez6wc8sz1kggmpacn63
form: business-rule
title: Archiving a change with unfinished tasks warns and archives
capability: planning-phase
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The operator approved archive warning on and naming unticked tasks, with UNFINISHED_TASKS, unfinishedTasks and exit 0, never refusing for them. Counting '- [ ]' lines as OpenSpec does is the agent's."
---
# Archiving a change with unfinished tasks warns and archives

## Rule

When a change is archived, Kotta SHALL read the change's `tasks.md` and, for every item still unticked (`- [ ]`), SHALL name it in a warning (`UNFINISHED_TASKS`), as the file writes it, and SHALL list the same items in one field of the `--json` result (`unfinishedTasks`). It SHALL NOT refuse, ask or wait because of them: the change is archived and the command exits zero. A change without `tasks.md`, or with every item ticked, is archived without this warning.

## Rationale

Unticked tasks at the moment of archiving are the visible trace of the mistake that prompted this change: a change filed away with no code behind it. It is also what an agent following the old planning skill would produce, archiving right after approving. Naming the items there lets the human see it at once and move the change back or finish the work. A refusal would add a second gate after the one at approval, and the operator does not want Kotta to be forceful: it signals, the human decides. OpenSpec's own archive asks interactively, or refuses without `--yes`; Kotta's archive is run by agents as often as by people, so it says what it found and does not stop.

## Scope

`kotta archive` only. Approval never reads `tasks.md`. A tick is the change's own claim: Kotta reads it and does not check the code against it — that is `kotta gap`'s measure, by node.
