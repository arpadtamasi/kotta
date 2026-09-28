---
change: modell-a-kapunal-change-a-vegen
generated_at: 2026-09-28T15:55:15.933Z
delta_hash: sha256:c73fa251a2d371230d5c29894688bc3a236a39946ab5a02a18f6f650ee54e45b
ready_for_approval: false
---

# Planning: modell-a-kapunal-change-a-vegen

Written by `kotta plan`. Every conflict below is a candidate awaiting a human's judgement, not a verdict; nothing here was decided by the machine except what section (f) lists.

## Delta

Added:
- Closing a change with unfinished tasks warns and closes (BR-gmpacn63) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/closing-a-change-with-unfinished-tasks-warns-and-closes-gmpacn63.md
- Every surface tells the change in one order (BR-wn7e29c5) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/every-surface-tells-the-change-in-one-order-wn7e29c5.md
- The model lands at the gate; the change closes when its work is done (BR-dbcdwdf2) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/the-model-lands-at-the-gate-the-change-closes-when-its-work--dbcdwdf2.md
- An approved change stays open after its model lands (EX-0w91vxp2) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/an-approved-change-stays-open-after-its-model-lands-0w91vxp2.md
- Closing moves the change to the archive (EX-w0fyhcbs) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/closing-moves-the-change-to-the-archive-w0fyhcbs.md
- Landing a landed change lands nothing (EX-9td97m3j) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/landing-a-landed-change-lands-nothing-9td97m3j.md
- The public page tells the flow in the product's order (EX-k14yg4vk) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/the-public-page-tells-the-flow-in-the-product-s-order-k14yg4vk.md
- The rules file, the skill and the guide agree on the order (EX-a5sghn2h) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/the-rules-file-the-skill-and-the-guide-agree-on-the-order-a5sghn2h.md
- Unticked tasks are named when the change closes (EX-kbyjwwev) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/unticked-tasks-are-named-when-the-change-closes-kbyjwwev.md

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
- judged: *Consequential transitions are human gates* (machine candidate 1) still holds: the gate stays one, at the end of planning; landing the model and closing the change both run on its receipt and ask nothing again, and the warning on unfinished tasks refuses nothing, so it adds no second gate.
- judged: *Approve a gate in conversation* (machine candidate 2) is not contradicted: the changed example only adds that the landing records its time and leaves the change open. Its Preconditions still list the pre-1.0 transitions (task close, batch close, observation resolve) — outside this change, for the next clean-up.
- judged: *Say when the code runs ahead of the spec* lets an agent implement before the gate; *Every surface tells the change in one order* makes the surfaces describe implementation after the landing. No contradiction: the order is what the surfaces tell, the earlier rule is what an agent may still do, and the order's implementation step names the signal.
- judged: *Every accepted promise is kept or admitted* — between the landing and the implementation, the landed nodes have no evidence, so `kotta gap` refuses them until the code cites them. That was already so with plan → gate → archive → implement; this change makes the interval visible (the change is still open) rather than new. Worth a sentence in the guide; no node changes.
- judged: the shipped rules say Kotta 1.0 "does not track who is doing what". Reading `tasks.md` at close is reading OpenSpec's own file once and naming what it says, not tracking work; no Kotta state is kept about tasks.
- judged: *A copy of the specification is not evidence* — a change that now stays open longer keeps its `model/` copy under `openspec/changes/`, which the evidence filter already excludes as `openspec-change`; consistent.
- judged: *The kotta CLI* interface lists the pre-1.0 command families and not `plan`, `approve` or `archive`; `--close` extends an existing operation, so its "one operation declaration per command" invariant holds. The stale list is outside this change.
<!-- /kotta:judged -->

## (d) Silences

- Open: The model lands at the gate; the change closes when its work is done (BR-dbcdwdf2) BR-dbcdwdf2/Q1 — **What the two steps are called.** One command, `kotta archive`, puts the approved model into the accepted specification today and also files the change away as finished. This change splits them. The word matters because "archive" means "done" in OpenSpec, and that word is what misled the agent. (a) Keep `kotta archive` for putting the model in and add `kotta archive --close` for filing away: nothing that people or agents already run changes meaning, and an agent following old instructions does the right thing; but the word still says "done" where nothing is done yet. (b) A new `kotta land` puts the model in and `kotta archive` only files away: the words say what happens and match OpenSpec; but every existing instruction that runs `kotta archive` right after the yes would now file the change away — the very mistake this change fixes, with only a warning — until those instructions are updated. My suggestion: (a). (openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/the-model-lands-at-the-gate-the-change-closes-when-its-work--dbcdwdf2.md:34)
- Open: The model lands at the gate; the change closes when its work is done (BR-dbcdwdf2) BR-dbcdwdf2/Q2 — **Changing the model after it landed, before the change is closed.** Implementation often shows that part of the accepted model was wrong. Today that moment does not exist: the change is gone once its model lands. (a) Edit the same change's model, plan it again, ask for a new yes, and `kotta archive` lands the difference; the new receipt replaces the old one, and the change stays one unit of intent from proposal to close. (b) A landed change's model is frozen; any correction is a new change with its own proposal: the history is cleaner, at the cost of a second change for what is often a one-line fix. My suggestion: (a). (openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/the-model-lands-at-the-gate-the-change-closes-when-its-work--dbcdwdf2.md:35)

## (e) Narrative drift

No narrative requirement bound to a node says something else than the node.

## (f) Provenance

10 delta nodes: 0 stated, 10 partly-inferred, 0 inferred.
Decided by: 0 human, 0 agent-proposed-human-approved, 10 agent-decided.

What the machine decided alone:

- Closing a change with unfinished tasks warns and closes (BR-gmpacn63) — The operator's wish that Kotta signal rather than force was said about the rule on code running ahead of the spec; applying it to closing a change — a warning naming each unticked task and one JSON field, never a refusal — is the agent's.
- Every surface tells the change in one order (BR-wn7e29c5) — The operator asked that the documentation and the public page describe the process properly. That every shipped surface uses the same six-step order, and which surfaces those are, was supplied by the agent.
- The model lands at the gate; the change closes when its work is done (BR-dbcdwdf2) — The operator named the failure (an unimplemented change archived) and rolled it back. Separating landing the model from closing the change, the landed_at record, the --close step and its behaviour on a change not yet landed were supplied by the agent from the code and OpenSpec 1.13.1's own archive.
- An approval leaves a receipt (EX-3wmn4brs) — The accepted example closed a task in review, a transition the release removed; the agent restated it for the planning gate, keeping who, when and on what basis, and the counter-cases. That the landing leaves the change open, and records when it landed, was added by the agent in the change that separated landing the model from closing the change.
- An approved change stays open after its model lands (EX-0w91vxp2) — The export instance and the output wording are the agent's illustration.
- Closing moves the change to the archive (EX-w0fyhcbs) — The close step's name and its landing a not-yet-landed change first are the agent's.
- Landing a landed change lands nothing (EX-9td97m3j) — Idempotence follows from landing and closing becoming two steps: a change can now be landed and still open. The behaviour is the agent's.
- The public page tells the flow in the product's order (EX-k14yg4vk) — The six step names and the quickstart's shape are the agent's; the page keeps its structure, accessibility and test suite.
- The rules file, the skill and the guide agree on the order (EX-a5sghn2h) — Which surfaces are read together, and the wording checked, are the agent's.
- Unticked tasks are named when the change closes (EX-kbyjwwev) — The task text and the field name are the agent's illustration.

Conversation: none distilled for this change (`kotta narrative`).
