---
change: modell-a-kapunal-change-a-vegen
generated_at: 2026-09-29T06:27:35.836Z
delta_hash: sha256:c84d1ed697b2ba43b5cef95da4ffaf876da4e4adc88d33f268b0c9dd32dee661
ready_for_approval: true
---

# Planning: modell-a-kapunal-change-a-vegen

Written by `kotta plan`. Every conflict below is a candidate awaiting a human's judgement, not a verdict; nothing here was decided by the machine except what section (f) lists.

## Delta

Added:
- Approval lands the model; archive closes the change when its work is done (BR-dbcdwdf2) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/approval-lands-the-model-archive-closes-the-change-when-its-dbcdwdf2.md
- Archiving a change with unfinished tasks asks the human first (BR-gmpacn63) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/archiving-a-change-with-unfinished-tasks-asks-the-human-first-gmpacn63.md
- Promises of an open approved change are in progress (BR-jz4t50vb) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/promises-of-an-open-approved-change-are-in-progress-jz4t50vb.md
- A landed node of an open change is in progress, not missing (EX-hk6efw11) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/a-landed-node-of-an-open-change-is-in-progress-not-missing-hk6efw11.md
- A model changed after approval lands only the difference (EX-9td97m3j) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/a-model-changed-after-approval-lands-only-the-difference-9td97m3j.md
- A re-approval does not overwrite a node edited since the landing (EX-0pag03vz) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/a-re-approval-does-not-overwrite-a-node-edited-since-the-lan-0pag03vz.md
- After the archive a landed node needs its evidence (EX-6c2g9vwt) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/after-the-archive-a-landed-node-needs-its-evidence-6c2g9vwt.md
- Approval lands the model and leaves the change open (EX-0w91vxp2) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/approval-lands-the-model-and-leaves-the-change-open-0w91vxp2.md
- Archive moves a finished change and refuses one never approved (EX-w0fyhcbs) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/archive-moves-a-finished-change-and-refuses-one-never-approved-w0fyhcbs.md
- Archive refuses model changes that never got a yes (EX-ecfyk08s) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/archive-refuses-model-changes-that-never-got-a-yes-ecfyk08s.md
- Unticked tasks stop the archive until the human says yes (EX-kbyjwwev) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/unticked-tasks-stop-the-archive-until-the-human-says-yes-kbyjwwev.md

Changed:
- Every accepted promise is kept or admitted (BR-51zm9svr) — business-rule, openspec/changes/modell-a-kapunal-change-a-vegen/model/business-rules/every-accepted-promise-is-kept-or-admitted-zm9svr.md
- An approval leaves a receipt (EX-3wmn4brs) — example, openspec/changes/modell-a-kapunal-change-a-vegen/model/examples/an-approval-leaves-a-receipt-3wmn4brs.md

Removed: none

## (a) Structure of the delta

Every delta node satisfies its form: sections, required edges, id and provenance.

## (b) The merged view

The accepted model with this delta applied validates as a whole.

## (c) Conflict candidates

1. **An unadmitted promise fails the gap check (EX-zhfg56b2)** — names the changed node in 'subjects' (references-changed; because of Every accepted promise is kept or admitted (BR-51zm9svr)). Awaits judgement.
2. **A node named only in an excluded source says which (EX-jpvk80dx)** — names the changed node in 'subjects' (references-changed; because of Every accepted promise is kept or admitted (BR-51zm9svr)). Awaits judgement.
3. **Consequential transitions are human gates (BR-3y4d20a7)** — is named by the changed node (referenced-by-changed; because of An approval leaves a receipt (EX-3wmn4brs)). Awaits judgement.
4. **Approve a gate in conversation (UC-5vg5012n)** — is named by the changed node (referenced-by-changed; because of An approval leaves a receipt (EX-3wmn4brs)). Awaits judgement.

The machine's candidates are mechanical and narrow. Contradictions the agent found by comparing every claim of the delta with the accepted nodes it touches, each marked `judged`:

<!-- kotta:judged — the agent's own findings; `kotta plan` keeps this block as written -->
- judged: *An unadmitted promise fails the gap check* (machine candidate 1) still holds: its third node is landed by no open change, so it is measured as before and refused. The in-progress state is an exception only for nodes an open approved change landed.
- judged: *A node named only in an excluded source says which* (machine candidate 2) still holds: an open change's `model/` copy stays an excluded source; the in-progress status is reported beside the evidence level, which is still `none`.
- judged: *Every accepted promise is kept or admitted* said "there is no third state"; it contradicted the new in-progress rule, so it is changed in this delta to name the temporary state. Its third paragraph ("a promise whose work has not begun is not an unaccounted one") already pointed this way.
- judged: *Consequential transitions are human gates* (machine candidate 3) still holds: the delta's gate stays one. The question before archiving unfinished work is a second human yes, but about closing, not about what the model accepts; it comes only when tasks are open, and it is recorded like the gate's.
- judged: *Approve a gate in conversation* (machine candidate 4) is not contradicted: the changed example says the approval lands the delta and archive later closes the change. Its Preconditions still list the pre-1.0 transitions (task close, batch close, observation resolve) — outside this change.
- judged: *Say when the code runs ahead of the spec* is unchanged; the "ne legyen erőszakos" quote belongs to it and no longer justifies anything in this delta.
- judged: the shipped rules say Kotta 1.0 "does not track who is doing what". Reading `tasks.md` and open changes' receipts is reading files the change already holds, not tracking work; no Kotta state is kept about tasks or people.
- judged: *The kotta CLI* interface lists the pre-1.0 command families; `--unfinished` extends an existing operation, so its "one operation declaration per command" invariant holds. The stale list is outside this change.
<!-- /kotta:judged -->

## (d) Silences

No open decision, and no question a form asks is left unanswered.

## (e) Narrative drift

No narrative requirement bound to a node says something else than the node.

## (f) Provenance

13 delta nodes: 0 stated, 13 partly-inferred, 0 inferred.
Decided by: 0 human, 7 agent-proposed-human-approved, 6 agent-decided.

What the machine decided alone:

- Every accepted promise is kept or admitted (BR-51zm9svr) — Where the sentence sits in the accepted rule, and the capability it now belongs to, were chosen by the agent; the accepted text is otherwise unchanged. The temporary in-progress state of an open approved change's nodes was added by the agent in the change that moved landing to the approval.
- Promises of an open approved change are in progress (BR-jz4t50vb) — The operator's order lands the model before the code is written. That kotta gap then reports those nodes as in progress, naming the change, and does not fail on them until the change is archived, is the agent's, from a critique of the change.
- A landed node of an open change is in progress, not missing (EX-hk6efw11) — The in-progress status and its exit behaviour are the agent's.
- A re-approval does not overwrite a node edited since the landing (EX-0pag03vz) — Detecting an accepted node edited directly since the previous landing, and treating an already-removed node as done, are the agent's.
- After the archive a landed node needs its evidence (EX-6c2g9vwt) — That the in-progress status ends with the archive is the agent's.
- Archive refuses model changes that never got a yes (EX-ecfyk08s) — The operator said archive refuses a change never approved. Refusing, too, a change whose model/ changed after the last yes — naming what never got one — keeps the stale-approval check the old archive had; that is the agent's.

Conversation: none distilled for this change (`kotta narrative`).
