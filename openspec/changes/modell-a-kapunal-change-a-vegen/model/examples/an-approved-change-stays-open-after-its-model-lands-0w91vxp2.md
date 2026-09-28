---
id: EX-01m3mbefavz9dpkjh60w91vxp2
form: example
title: An approved change stays open after its model lands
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
  inferred: "The export instance and the output wording are the agent's illustration."
---
# An approved change stays open after its model lands

## Given

A change, "Add filtered export", approved at the gate, whose `tasks.md` still has three unticked items because no code has been written yet.

## When

The agent lands its model with `kotta archive add-filtered-export`, right after the yes.

## Then

The approved nodes are in the accepted specification and the capability's narrative is regenerated from them. The change is still in `openspec/changes/add-filtered-export/`, with its proposal, design and `tasks.md` as they were; its `approval.yaml` now also records when the model landed. `opsx:apply add-filtered-export` still finds it, and the command's output says what comes next: implement, citing the landed nodes, then close the change with `kotta archive add-filtered-export --close`.
