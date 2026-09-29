---
id: EX-01m3mbefwhb168hc5rkbyjwwev
form: example
title: "Unticked tasks stop the archive until the human says yes"
capability: planning-phase
subjects:
  - BR-01m3mbeez6wc8sz1kggmpacn63
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-29"
  quote: "rp, 2026-09-29, chat: „igen” — to: if tasks are unticked, should closing the change ask the human for permission?"
  inferred: "The operator answered yes to asking before archiving unfinished work. The task text, the question's wording and the flag are the agent's."
---
# Unticked tasks stop the archive until the human says yes

## Given

"Add filtered export", approved and landed, whose `tasks.md` still reads `- [ ] 2.1 Export only the filtered rows` — as it would if an agent archived it right after approving it.

## When

The agent runs `kotta archive add-filtered-export`.

## Then

Nothing moves. The command refuses with `UNFINISHED_TASKS`, naming `2.1 Export only the filtered rows`. The agent asks the operator: "'Add filtered export' still has one open task — exporting only the filtered rows. Archive it as done anyway? Yes or no." Only on an explicit yes does it run `kotta archive add-filtered-export --unfinished --by rp`; the change moves to the archive and its `approval.yaml` records who allowed it, when, and the open item. On a no, or silence, the change stays open.
