---
id: EX-01m3mjz5rwr3xepnstecfyk08s
form: example
title: "Archive refuses model changes that never got a yes"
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
  inferred: "The operator said archive refuses a change never approved. Refusing, too, a change whose model/ changed after the last yes — naming what never got one — keeps the stale-approval check the old archive had; that is the agent's."
---
# Archive refuses model changes that never got a yes

## Given

"Add filtered export", approved and landed, after which someone edited one of its rules in `model/` and never planned or approved it again.

## When

The agent runs `kotta archive add-filtered-export`.

## Then

Nothing moves. The command refuses, naming the edited rule as changed after the last yes, and says the remedy: plan the change again and put it to the human. The accepted specification still holds the approved version.
