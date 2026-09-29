---
id: BR-01m3mbeerv8n2pbne4dbcdwdf2
form: business-rule
title: Approval lands the model; archive closes the change when its work is done
capability: planning-phase
provenance:
  level: partly-inferred
  decided_by: agent-proposed-human-approved
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · Why"
    - "chat with the operator, 2026-09-28"
    - "src/commands/archive.ts · archiveChange"
    - "src/commands/approve.ts · approveChange"
  quote: "rp, 2026-09-28, chat: plan, implement és ??? … ok — plan → approve → implement → archive"
  inferred: "The operator set the order (plan, approve, implement, archive), that approve lands the model, that archive only closes, and that the model may change in the same change after approval. The landed_at record, approve refusing with the landing's checks before writing anything, a repeated approval of a landed delta landing nothing, a re-approval refusing to overwrite a node edited since the landing, an already-removed node being no error, and archive refusing model changes that never got a yes are the agent's."
---
# Approval lands the model; archive closes the change when its work is done

## Rule

A change SHALL move in one order: plan, approve, implement, archive. `kotta approve <change> --by <who>` SHALL record the human's yes and, in the same step, land exactly the approved delta in the accepted specification and regenerate the narrative of every capability it touches; it SHALL run every check of the landing before it writes anything, the receipt included, and SHALL record in the receipt when the model landed (`landed_at`) and what each landed node was. The change SHALL stay open in `openspec/changes/<change>/`, with its proposal, design and tasks, while it is implemented. Its model MAY change after approval and before it is archived: planned again and approved again, the new yes SHALL land only the difference and replace the receipt; approving again a delta that already landed SHALL land nothing and say so. A re-approval SHALL refuse, naming each node, when an accepted node it would overwrite or remove changed in the accepted specification since the previous landing; a node the delta removes that is already gone is not an error. `kotta archive <change>` SHALL only close the change, moving it to `openspec/changes/archive/<date>-<change>/`, and SHALL NOT write the accepted specification or the narrative; it SHALL refuse a change that was never approved, and a change whose `model/` changed after the last yes, naming what never got a yes: the remedy is to plan and approve again. Archived means done, as in OpenSpec.

## Rationale

In OpenSpec an archived change is a finished one. While `kotta archive` both landed the model and filed the change away, an agent that landed the model right after the yes, as the planning skill told it to, also filed the change away: its unticked `tasks.md` left `openspec/changes/`, `opsx:apply` could no longer find it, and it looked finished with no code behind it. The operator rolled it back and chose the order: the yes lands the model, so the accepted model says what the code will keep before the code is written and `kotta gap` measures missing evidence against accepted promises; archive comes last and means what it means in OpenSpec.

## Scope

`kotta approve`, `kotta archive`, the change's `approval.yaml`, and `kotta plan` on a change whose model landed. Implementation is not a Kotta command: OpenSpec's apply or a hand does it, and the code cites the nodes it keeps. Neither step asks the human again beyond the one yes — except archiving unfinished work, which the rule on unfinished tasks governs — and neither commits anything. OpenSpec's own `openspec archive` is not Kotta's close: with `narrative: generated` it would apply the change's `specs/` deltas to `openspec/specs/` a second time, after Kotta regenerated them from the model, and OpenSpec 1.13.1 refuses every ADDED requirement that already exists; `openspec archive --skip-specs` only moves the directory, without Kotta's checks.
