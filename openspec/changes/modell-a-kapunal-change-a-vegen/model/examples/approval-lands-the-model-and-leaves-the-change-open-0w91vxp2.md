---
id: EX-01m3mbefavz9dpkjh60w91vxp2
form: example
title: "Approval lands the model and leaves the change open"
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
  inferred: "The operator approved that approve lands the model and the change stays open until archive. The export instance and the output wording are the agent's illustration."
---
# Approval lands the model and leaves the change open

## Given

A change, "Add filtered export", planned with no open decision, whose `tasks.md` has three unticked items because no code has been written yet.

## When

The operator says yes, and the agent records it with `kotta approve add-filtered-export --by rp`.

## Then

The receipt names who approved, when, on what basis and when the model landed; the approved nodes are in the accepted specification and the capability's narrative is regenerated from them. The change is still in `openspec/changes/add-filtered-export/`, with its proposal, design and `tasks.md` as they were, so `opsx:apply add-filtered-export` still finds it, and the output says what comes next: implement, citing the landed nodes, then `kotta archive add-filtered-export`.
