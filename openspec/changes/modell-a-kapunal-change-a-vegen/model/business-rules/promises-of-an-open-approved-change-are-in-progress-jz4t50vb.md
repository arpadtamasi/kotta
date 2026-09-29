---
id: BR-01m3nxdpxb7svzfrecjz4t50vb
form: business-rule
title: Promises of an open approved change are in progress
capability: evidence
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "openspec/changes/modell-a-kapunal-change-a-vegen/design.md · 5"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The operator's order lands the model before the code is written. That kotta gap then reports those nodes as in progress, naming the change, and does not fail on them until the change is archived, is the agent's, from a critique of the change."
---
# Promises of an open approved change are in progress

## Rule

An accepted node with no evidence that was landed by an approved change still open in `openspec/changes/` SHALL be reported by `kotta gap` as `in-progress`, naming that change, and not as a promise without evidence; it SHALL NOT make `kotta gap` exit non-zero. Once the change is archived, or when no open approved change landed the node, the node SHALL be measured as every other: evidence or an admission, or the report refuses it.

## Rationale

The yes lands the model before the code that keeps it is written. Between the two, the landed nodes have no evidence by construction, and a report that failed on them would fail every workspace in the middle of honest work — pushing people either to admit gaps they are about to close or to stop running the report. The open change is the accounting: it says who is keeping the promise, and the archive is where that claim ends and the normal rule resumes.

## Scope

`kotta gap` and its JSON. Only nodes landed by a change whose `approval.yaml` records a landing and which is still under `openspec/changes/`, not `openspec/changes/archive/`. A node the open change modified that already has evidence is measured as usual.
