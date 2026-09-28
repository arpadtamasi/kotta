---
id: BR-01m3mbef4xp0dfwhnawn7e29c5
form: business-rule
title: Every surface tells the change in one order
capability: planning-phase
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · Why"
    - "chat with the operator, 2026-09-28"
    - "docs/getting-started.md · 6. Land it"
    - "docs/openspec.md · What Kotta adds"
    - "skills/plan-change/SKILL.md · Take it to the gate"
    - "site/index.html · #how"
  quote: "rp, 2026-09-28, chat: „nem tárgyaljuk ezt rendesen a doksiban?” … „a folyamat rendesen legyen leírva az oldalon is”"
  inferred: "The operator asked that the documentation and the public page describe the process properly. That every shipped surface uses the same six-step order, and which surfaces those are, was supplied by the agent."
---
# Every surface tells the change in one order

## Rule

Every surface Kotta ships that describes how a change moves — the rules file it writes into a project, the `plan-change` skill, the guides under `docs/`, the README and the public page — SHALL describe it in one order: propose the change; plan it (the model delta with its provenance, measured by `kotta plan`); the one gate (the human's yes, recorded by `kotta approve`); land the model (`kotta archive`); implement it (the code cites the landed nodes' ids, and the agent says when the code runs ahead of the specification); close the change (`kotta archive --close`, which names unfinished tasks). A surface MAY leave steps out; it SHALL NOT put them in another order.

## Rationale

The change that prompted this rule was archived unimplemented because the surfaces disagreed: the getting-started guide said implement, then archive; the planning skill said archive, then implement; the OpenSpec page said Kotta's archive replaces OpenSpec's and nothing about implementation; the public page ended the flow at archive. An agent follows whichever one it read. One order, everywhere, leaves nothing to reconcile.

## Scope

`templates/AGENTS.md` (and the `.kotta/AGENTS.md` generated from it), `skills/plan-change/SKILL.md`, `docs/getting-started.md`, `docs/planning-phase.md`, `docs/openspec.md`, `docs/cli.md`, `README.md` and `site/index.html` — its workflow section and its quickstart. Proven by the tests each surface has: the site suite asserts the step headings in order, the sync test the shipped rules file. Not the generated narrative, which describes what was agreed, not how a change moves.
