---
id: EX-01m3nxdq84926e05ya6c2g9vwt
form: example
title: "After the archive a landed node needs its evidence"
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
  inferred: "That the in-progress status ends with the archive is the agent's."
---
# After the archive a landed node needs its evidence

## Given

"Add filtered export", archived with the operator's yes to one unfinished task, whose rule *Exports carry the filter's name* still no code cites and no admission explains.

## When

The operator runs `kotta gap`.

## Then

The rule is no longer in progress: it is named as a promise with no evidence and no admission, and the report exits non-zero, asking for the citation or an admission.
