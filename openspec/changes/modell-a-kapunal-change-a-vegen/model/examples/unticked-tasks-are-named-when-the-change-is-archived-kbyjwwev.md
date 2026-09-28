---
id: EX-01m3mbefwhb168hc5rkbyjwwev
form: example
title: "Unticked tasks are named when the change is archived"
capability: planning-phase
subjects:
  - BR-01m3mbeez6wc8sz1kggmpacn63
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The operator approved the warning, its code, its JSON field and the zero exit. The task text is the agent's illustration."
---
# Unticked tasks are named when the change is archived

## Given

"Add filtered export", approved and landed, whose `tasks.md` still reads `- [ ] 2.1 Export only the filtered rows` among ticked items — as it would if an agent archived it right after approving it.

## When

The agent runs `kotta archive add-filtered-export --json`.

## Then

The change moves to the archive and the command exits zero. It warns `UNFINISHED_TASKS`, naming `2.1 Export only the filtered rows`, and the JSON result carries the item in `unfinishedTasks`. Nothing is asked and nothing refused; the human, reading the warning, can move the change back or finish the work.
