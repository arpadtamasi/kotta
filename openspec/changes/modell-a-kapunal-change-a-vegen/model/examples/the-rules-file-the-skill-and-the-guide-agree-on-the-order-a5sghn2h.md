---
id: EX-01m3mbeg8bb2055byxa5sghn2h
form: example
title: "The rules file, the skill and the guide agree on the order"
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
  inferred: "The operator chose the order. Which surfaces are read together is the agent's."
---
# The rules file, the skill and the guide agree on the order

## Given

A project where `kotta sync` installed the rules file and the planning skill, and a newcomer who follows the getting-started guide.

## When

An agent reads the rules file and the planning skill after the human's yes, and the newcomer reads the guide's last steps.

## Then

All three say the same thing: the approval has landed the model; implement citing the landed nodes; archive the change when its tasks are done. None tells the agent to archive right after approving, and none presents archiving as anything but the end of the change.
