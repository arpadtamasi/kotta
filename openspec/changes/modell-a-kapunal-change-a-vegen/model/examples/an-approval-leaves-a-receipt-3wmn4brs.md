---
id: EX-01m0f0wn8am4hb2vy03wmn4brs
form: example
title: "An approval leaves a receipt"
subjects:
  - UC-01m0f0wn89p42025mt5vg5012n
  - BR-01m0f0wn89zb3wfb3t3y4d20a7
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "CHANGELOG.md · 1.0.0-alpha.1 · Added · The planning phase and the one human gate"
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · What Changes"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The accepted example closed a task in review, a transition the release removed; the agent restated it for the planning gate, keeping who, when and on what basis, and the counter-cases. That the approval itself lands the delta, records when it landed and leaves the change open, and that archive only closes it, was chosen by the operator on 2026-09-28 in the change that separated landing the model from closing the change."
---

## Given

A change, "Add filtered export", whose planning report the operator has read, with no open decision and a model delta that validates.

## When

The calling-chat agent asks: "Land 'Add filtered export' - yes or no?", the operator answers yes, and the agent records it with `kotta approve` naming the operator.

## Then

The change carries `approval.yaml` naming who approved, when, and on what basis - the fingerprint of the delta that was put to the operator - and the same `kotta approve` lands exactly that delta, adds to the receipt when it landed, and leaves the change open for its implementation; `kotta archive` later closes it without asking again. Had the operator stayed silent, answered a different question, or said yes to something else earlier, there would be no receipt, nothing would land, and the archive would refuse the change as never approved; had the delta changed after the planning report was written, the approval would refuse it as not the one put to the operator.
