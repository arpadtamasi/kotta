---
id: EX-01m3mbefpkt27hq4g2w0fyhcbs
form: example
title: "Archive moves a finished change and refuses one never approved"
capability: planning-phase
subjects:
  - BR-01m3mbeerv8n2pbne4dbcdwdf2
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The operator approved archive only closing the change and refusing one never approved. The two instances are the agent's illustration."
---
# Archive moves a finished change and refuses one never approved

## Given

"Add filtered export", approved and landed, whose code cites the landed nodes and whose `tasks.md` has every item ticked. Beside it, "Rename the report menu", planned but never approved.

## When

The agent runs `kotta archive add-filtered-export`, then `kotta archive rename-the-report-menu`.

## Then

"Add filtered export" moves to `openspec/changes/archive/<date>-add-filtered-export/` without asking anything; the accepted specification and the narrative are not touched. "Rename the report menu" is refused, named as never approved, and stays where it was.
