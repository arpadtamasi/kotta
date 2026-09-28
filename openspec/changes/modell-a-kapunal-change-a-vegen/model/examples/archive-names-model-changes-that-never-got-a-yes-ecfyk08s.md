---
id: EX-01m3mjz5rwr3xepnstecfyk08s
form: example
title: "Archive names model changes that never got a yes"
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
  inferred: "The operator said archive refuses only a change never approved. What archive does when model/ changed after the last yes — a warning naming what did not land, not a refusal — is the agent's."
---
# Archive names model changes that never got a yes

## Given

"Add filtered export", approved and landed, after which someone edited one of its rules in `model/` and never planned or approved it again.

## When

The agent runs `kotta archive add-filtered-export`.

## Then

The change moves to the archive and the command exits zero. It warns that `model/` changed after the last yes and names the edited rule as not landed; the accepted specification still holds the approved version.
