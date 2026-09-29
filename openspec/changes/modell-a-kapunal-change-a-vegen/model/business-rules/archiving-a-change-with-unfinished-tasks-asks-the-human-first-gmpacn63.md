---
id: BR-01m3mbeez6wc8sz1kggmpacn63
form: business-rule
title: Archiving a change with unfinished tasks asks the human first
capability: planning-phase
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-29"
  quote: "rp, 2026-09-29, chat: „igen” — to: if tasks are unticked, should closing the change ask the human for permission?"
  inferred: "The operator answered yes to asking before archiving unfinished work. The flag (--unfinished --by), the record in approval.yaml, and counting '- [ ]' lines as OpenSpec does are the agent's."
---
# Archiving a change with unfinished tasks asks the human first

## Rule

When a change is archived, Kotta SHALL read the change's `tasks.md`. If any item is still unticked (`- [ ]`), `kotta archive` SHALL refuse, naming every such item as the file writes it (`UNFINISHED_TASKS`, and `unfinishedTasks` in the `--json` result), unless the human's explicit yes to archiving it unfinished is given with `--unfinished --by <who>`. An agent SHALL pass `--unfinished` only after it has put the question to the human in the conversation — which change, which items are open, in plain words — and heard an explicit yes to it; silence, a yes to a different question, an earlier unrelated yes or the agent's own judgement is a no. The yes SHALL be recorded in the change's `approval.yaml` (`archived_unfinished`: who, when, and the items). A change without `tasks.md`, or with every item ticked, SHALL be archived without asking.

## Rationale

A change archived with unticked tasks is exactly the mistake that prompted this change: an agent filed away a change with no code behind it, right after the yes, as the old planning skill told it to. Archived means done, and whether unfinished work may count as done is the human's call, not the agent's; the operator said so. Refusing and naming the items stops the old habit at the moment it would do harm, and the recorded yes keeps the exception auditable the way the approval itself is.

## Scope

`kotta archive` only. Approval never reads `tasks.md`. A tick is the change's own claim: Kotta reads it and does not check the code against it — that is `kotta gap`'s measure, by node.
