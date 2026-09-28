---
change: modell-a-kapunal-change-a-vegen
generated_at: 2026-09-28T18:05:15.865Z
delta_hash: sha256:0abf0edebd2764a38a118f9ccacab61986def9d08841f7ffd9e03a0a10ec4742
ready_for_approval: true
---

# Planning: modell-a-kapunal-change-a-vegen

Written by `kotta plan`. Every conflict below is a candidate awaiting a human's judgement, not a verdict; nothing here was decided by the machine except what section (f) lists.

## Delta

Added:
- Approval lands the model; archive closes the change when its work is done (BR-dbcdwdf2) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/approval-lands-the-model-archive-closes-the-change-when-its-dbcdwdf2.md
- Archiving a change with unfinished tasks warns and archives (BR-gmpacn63) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/archiving-a-change-with-unfinished-tasks-warns-and-archives-gmpacn63.md
- Every surface tells the change in one order (BR-wn7e29c5) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/every-surface-tells-the-change-in-one-order-wn7e29c5.md
- A model changed after approval lands only the difference (EX-9td97m3j) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/a-model-changed-after-approval-lands-only-the-difference-9td97m3j.md
- Approval lands the model and leaves the change open (EX-0w91vxp2) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/approval-lands-the-model-and-leaves-the-change-open-0w91vxp2.md
- Archive moves a finished change and refuses one never approved (EX-w0fyhcbs) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/archive-moves-a-finished-change-and-refuses-one-never-approved-w0fyhcbs.md
- Archive names model changes that never got a yes (EX-ecfyk08s) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/archive-names-model-changes-that-never-got-a-yes-ecfyk08s.md
- The public page tells the flow in the product's order (EX-k14yg4vk) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/the-public-page-tells-the-flow-in-the-product-s-order-k14yg4vk.md
- The rules file, the skill and the guide agree on the order (EX-a5sghn2h) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/the-rules-file-the-skill-and-the-guide-agree-on-the-order-a5sghn2h.md
- Unticked tasks are named when the change is archived (EX-kbyjwwev) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/unticked-tasks-are-named-when-the-change-is-archived-kbyjwwev.md

Changed:
- An approval leaves a receipt (EX-3wmn4brs) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/an-approval-leaves-a-receipt-3wmn4brs.md

Removed: none

## (a) Structure of the delta

Every delta node satisfies its form: sections, required edges, id and provenance.

## (b) The merged view

The accepted model with this delta applied validates as a whole.

## (c) Conflict candidates

1. **Consequential transitions are human gates (BR-3y4d20a7)** — is named by the changed node (referenced-by-changed; because of An approval leaves a receipt (EX-3wmn4brs)). Awaits judgement.
2. **Approve a gate in conversation (UC-5vg5012n)** — is named by the changed node (referenced-by-changed; because of An approval leaves a receipt (EX-3wmn4brs)). Awaits judgement.

The machine's candidates are mechanical and narrow. Contradictions the agent found by comparing every claim of the delta with the accepted nodes it touches, each marked `judged`:

<!-- kotta:judged — the agent's own findings; `kotta plan` keeps this block as written -->
- judged: *Consequential transitions are human gates* (machine candidate) still holds: the gate stays one; the approval now also lands the model, which the rule's "lands nothing the receipt does not cover" already requires, and archive asks nothing and refuses only a change never approved — its warnings add no second gate.
- judged: *Approve a gate in conversation* (machine candidate) is not contradicted: the changed example says the approval lands the delta and archive later closes the change. Its Preconditions still list the pre-1.0 transitions (task close, batch close, observation resolve) — outside this change, for the next clean-up.
- judged: *Say when the code runs ahead of the spec* lets an agent implement before the gate; *Every surface tells the change in one order* makes the surfaces describe implementation after approval. No contradiction: the order is what the surfaces tell, the earlier rule is what an agent may still do, and the order's implementation step names the signal.
- judged: *Every accepted promise is kept or admitted* — between approval and implementation the landed nodes have no evidence, so `kotta gap` refuses them until the code cites them. That was already so with approve → archive → implement; the change being still open makes the interval visible rather than new. Worth a sentence in the guide; no node changes.
- judged: the shipped rules say Kotta 1.0 "does not track who is doing what". Reading `tasks.md` at archive is reading OpenSpec's own file once and naming what it says, not tracking work; no Kotta state is kept about tasks.
- judged: *A copy of the specification is not evidence* — a change that now stays open longer keeps its `model/` copy under `openspec/changes/`, which the evidence filter already excludes as `openspec-change`; consistent.
- judged: *The kotta CLI* interface lists the pre-1.0 command families and not `plan`, `approve` or `archive`; this change adds no command, so its "one operation declaration per command" invariant holds. The stale list is outside this change.
<!-- /kotta:judged -->

## (d) Silences

No open decision, and no question a form asks is left unanswered.

## (e) Narrative drift

No narrative requirement bound to a node says something else than the node.

## (f) Provenance

11 delta nodes: 0 stated, 11 partly-inferred, 0 inferred.
Decided by: 0 human, 10 agent-proposed-human-approved, 1 agent-decided.

What the machine decided alone:

- Archive names model changes that never got a yes (EX-ecfyk08s) — The operator said archive refuses only a change never approved. What archive does when model/ changed after the last yes — a warning naming what did not land, not a refusal — is the agent's.

Conversation: none distilled for this change (`kotta narrative`).
