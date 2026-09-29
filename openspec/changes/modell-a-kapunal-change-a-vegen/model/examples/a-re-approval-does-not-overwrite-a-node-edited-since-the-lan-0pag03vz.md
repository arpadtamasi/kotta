---
id: EX-01m3nxdqdjykq35tm80pag03vz
form: example
title: "A re-approval does not overwrite a node edited since the landing"
capability: planning-phase
subjects:
  - BR-01m3mbeerv8n2pbne4dbcdwdf2
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "Detecting an accepted node edited directly since the previous landing, and treating an already-removed node as done, are the agent's."
---
# A re-approval does not overwrite a node edited since the landing

## Given

"Add filtered export", approved and landed. Since then someone edited the accepted rule *Exports are CSV only* directly in the specification, and the change's model now changes the same rule again. The change also removes a node that someone has already deleted.

## When

After a new yes, the agent runs `kotta approve add-filtered-export --by rp`.

## Then

Nothing is written. The approval refuses, naming *Exports are CSV only* as changed in the accepted specification since the previous landing, so neither edit is silently lost. The already-deleted node is not mentioned as an error: once the conflict is resolved and the change approved again, its removal is simply already done.
