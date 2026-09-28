---
id: EX-01m3mbefgp5j6mfkp09td97m3j
form: example
title: "A model changed after approval lands only the difference"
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
  inferred: "The operator chose to let the model change in the same change after approval. That the new receipt replaces the old one, and that approving an already landed delta again lands nothing, are the agent's."
---
# A model changed after approval lands only the difference

## Given

"Add filtered export", approved and landed, where the implementation shows that one rule was wrong: the export must also carry the filter's name.

## When

The agent changes that rule in the change's `model/`, runs `kotta plan add-filtered-export`, puts the difference to the operator, and on a yes runs `kotta approve add-filtered-export --by rp` again.

## Then

The planning report shows only the changed rule as the delta, and the approval lands only it; the receipt is replaced by the new yes and its landing time. Had the agent run `kotta approve` again with nothing changed, nothing would have landed and the command would have said the model already landed.
