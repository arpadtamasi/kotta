---
id: EX-01m3nxdq31b63akmd5hk6efw11
form: example
title: "A landed node of an open change is in progress, not missing"
capability: evidence
subjects:
  - BR-01m3nxdpxb7svzfrecjz4t50vb
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "openspec/changes/modell-a-kapunal-change-a-vegen/design.md · 5"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The in-progress status and its exit behaviour are the agent's."
---
# A landed node of an open change is in progress, not missing

## Given

"Add filtered export", approved and landed, still open, whose new rule *Exports carry the filter's name* no code cites yet.

## When

The operator runs `kotta gap`.

## Then

The rule is reported as `in-progress`, naming "Add filtered export", not among the promises without evidence, and the report exits zero if nothing else is unaccounted for.
