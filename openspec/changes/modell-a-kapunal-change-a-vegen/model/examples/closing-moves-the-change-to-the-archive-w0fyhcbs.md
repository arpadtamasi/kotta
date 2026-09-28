---
id: EX-01m3mbefpkt27hq4g2w0fyhcbs
form: example
title: Closing moves the change to the archive
capability: planning-phase
subjects:
  - BR-01m3mbeerv8n2pbne4dbcdwdf2
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · Why"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: „az oktat-ai agentje simán archivált egy meg nem valósított change-et — nem tárgyaljuk ezt rendesen a doksiban?”"
  inferred: "The close step's name and its landing a not-yet-landed change first are the agent's."
---
# Closing moves the change to the archive

## Given

"Add filtered export", whose model landed, whose code cites the landed nodes, and whose `tasks.md` has every item ticked. Beside it, "Rename the report menu", approved but never landed.

## When

The agent runs `kotta archive add-filtered-export --close`, then `kotta archive rename-the-report-menu --close`.

## Then

"Add filtered export" moves to `openspec/changes/archive/<date>-add-filtered-export/`; the accepted specification and the narrative are not touched again, and no warning is printed. "Rename the report menu" is landed first, under its receipt and with every check of a landing, then moved the same way. Had its delta changed after the yes, nothing would have landed or moved.
