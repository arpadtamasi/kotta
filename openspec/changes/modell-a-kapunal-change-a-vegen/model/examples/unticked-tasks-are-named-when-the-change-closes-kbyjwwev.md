---
id: EX-01m3mbefwhb168hc5rkbyjwwev
form: example
title: Unticked tasks are named when the change closes
capability: planning-phase
subjects:
  - BR-01m3mbeez6wc8sz1kggmpacn63
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · Why"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: „igen, de ne legyen erőszakos — csak jelezze, ha elúszik a spec”"
  inferred: "The task text and the field name are the agent's illustration."
---
# Unticked tasks are named when the change closes

## Given

"Add filtered export", whose model landed, and whose `tasks.md` still reads `- [ ] 2.1 Export only the filtered rows` among ticked items.

## When

The agent runs `kotta archive add-filtered-export --close --json`.

## Then

The change moves to the archive and the command succeeds. It prints a warning naming the unticked item, `2.1 Export only the filtered rows`, and the JSON result carries it in `unfinishedTasks`. Nothing asked, nothing refused; the human, reading the warning, can move the change back or finish the work.
