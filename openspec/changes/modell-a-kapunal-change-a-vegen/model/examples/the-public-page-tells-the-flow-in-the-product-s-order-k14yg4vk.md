---
id: EX-01m3mbeg2azzcpzkxtk14yg4vk
form: example
title: "The public page tells the flow in the product's order"
capability: planning-phase
subjects:
  - BR-01m3mbef4xp0dfwhnawn7e29c5
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The operator asked for the process on the page and chose its order. The step wording and the quickstart's shape are the agent's; the page keeps its structure, accessibility and test suite."
---
# The public page tells the flow in the product's order

## Given

A developer on the public Kotta page who reads how one change moves and then the quickstart.

## When

They read the workflow section and the quickstart block.

## Then

The workflow section names the steps in one order — propose, plan, approve, implement, archive — where approving says the yes lands the model, implementing says the code cites the landed nodes and the agent says when the code runs ahead of the specification, and archiving says it closes the change and names unfinished tasks. The quickstart lists the commands in the same order: `kotta plan`, `kotta approve`, the implementation, `kotta archive`. Nothing on the page puts archiving before implementing, and none of the pre-1.0 process vocabulary appears. The page keeps its keyboard access, its JavaScript-free readability and its freedom from serious or critical accessibility violations.
