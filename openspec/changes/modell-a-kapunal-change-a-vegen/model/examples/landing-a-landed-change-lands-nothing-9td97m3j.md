---
id: EX-01m3mbefgp5j6mfkp09td97m3j
form: example
title: Landing a landed change lands nothing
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
  inferred: "Idempotence follows from landing and closing becoming two steps: a change can now be landed and still open. The behaviour is the agent's."
---
# Landing a landed change lands nothing

## Given

"Add filtered export", whose model landed an hour ago and whose `model/` has not changed since.

## When

Someone runs `kotta archive add-filtered-export` again, and then `kotta plan add-filtered-export`.

## Then

The archive writes nothing — no node, no narrative, no receipt — succeeds, and says the model already landed and when. The planning report says the same: the delta is in the accepted model, and what is left is the implementation and the close.
