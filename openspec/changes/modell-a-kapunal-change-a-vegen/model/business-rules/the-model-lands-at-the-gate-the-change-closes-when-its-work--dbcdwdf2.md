---
id: BR-01m3mbeerv8n2pbne4dbcdwdf2
form: business-rule
title: The model lands at the gate; the change closes when its work is done
capability: planning-phase
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · Why"
    - "chat with the operator, 2026-09-28"
    - "src/commands/archive.ts · archiveChange"
    - "skills/plan-change/SKILL.md · Take it to the gate"
    - "docs/getting-started.md · 6. Land it"
  quote: "rp, 2026-09-28, chat: „az oktat-ai agentje simán archivált egy meg nem valósított change-et — nem tárgyaljuk ezt rendesen a doksiban?”"
  inferred: "The operator named the failure (an unimplemented change archived) and rolled it back. Separating landing the model from closing the change, the landed_at record, the --close step and its behaviour on a change not yet landed were supplied by the agent from the code and OpenSpec 1.13.1's own archive."
---
# The model lands at the gate; the change closes when its work is done

## Rule

After the human's yes is recorded, `kotta archive <change>` SHALL land exactly the approved delta in the accepted specification and regenerate the narrative of every capability it touches, and SHALL leave the change open in `openspec/changes/<change>/`, with its proposal, design and tasks, so that its implementation still finds it. It SHALL record in the change's approval receipt when the model landed (`landed_at`); run again on the same approved delta, it SHALL land nothing and say that the model already landed, and `kotta plan` on a landed change SHALL say so too. The change SHALL move to `openspec/changes/archive/<date>-<change>/` only through a separate close step, `kotta archive <change> --close`, meant for when its work is done; closing an approved change whose model has not landed SHALL land it first, under the same receipt and the same checks. The order is: plan, the gate, land the model, implement citing the landed nodes, close the change.

## Rationale

In OpenSpec an archived change is a finished one. In Kotta, landing only means that the model was accepted — the code usually comes after it. While one command did both, an agent that landed the model right after the yes, as the planning skill told it to, also filed the change away: its unticked `tasks.md` left `openspec/changes/`, `opsx:apply` could no longer find it, and it looked finished with no code behind it. The operator had to roll it back. Landing the model at the gate keeps what that order was for — the accepted model says what the code will keep before the code is written, and `kotta gap` measures missing evidence against accepted promises — and keeping the change open until its work is done keeps OpenSpec's meaning of "archived" true.

## Scope

`kotta archive` with and without `--close`, the change's `approval.yaml`, and `kotta plan` on a landed change. Neither step asks the human again: the receipt is the yes. Neither commits anything. OpenSpec's own `openspec archive` is not the close step: with `narrative: generated` it would apply the change's `specs/` deltas to `openspec/specs/` a second time, after Kotta regenerated them from the model, and OpenSpec 1.13.1 refuses every ADDED requirement that already exists; `openspec archive --skip-specs` only moves the directory, like `--close`, without Kotta's check of the receipt.

## Open decisions

- **What the two steps are called.** One command, `kotta archive`, puts the approved model into the accepted specification today and also files the change away as finished. This change splits them. The word matters because "archive" means "done" in OpenSpec, and that word is what misled the agent. (a) Keep `kotta archive` for putting the model in and add `kotta archive --close` for filing away: nothing that people or agents already run changes meaning, and an agent following old instructions does the right thing; but the word still says "done" where nothing is done yet. (b) A new `kotta land` puts the model in and `kotta archive` only files away: the words say what happens and match OpenSpec; but every existing instruction that runs `kotta archive` right after the yes would now file the change away — the very mistake this change fixes, with only a warning — until those instructions are updated. My suggestion: (a).
- **Changing the model after it landed, before the change is closed.** Implementation often shows that part of the accepted model was wrong. Today that moment does not exist: the change is gone once its model lands. (a) Edit the same change's model, plan it again, ask for a new yes, and `kotta archive` lands the difference; the new receipt replaces the old one, and the change stays one unit of intent from proposal to close. (b) A landed change's model is frozen; any correction is a new change with its own proposal: the history is cleaner, at the cost of a second change for what is often a one-line fix. My suggestion: (a).
