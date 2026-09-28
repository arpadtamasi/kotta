---
id: BR-01m3mbeez6wc8sz1kggmpacn63
form: business-rule
title: Closing a change with unfinished tasks warns and closes
capability: planning-phase
provenance:
  level: partly-inferred
  decided_by: agent-decided
  sources:
    - "openspec/changes/modell-a-kapunal-change-a-vegen/proposal.md · Why"
    - "openspec/changes/archive/2026-09-28-kod-a-kapu-utan/model/business-rules/say-when-the-code-runs-ahead-of-the-spec-n9q6hsr2.md · provenance"
    - "chat with the operator, 2026-09-28"
  quote: "rp, 2026-09-28, chat: „igen, de ne legyen erőszakos — csak jelezze, ha elúszik a spec”"
  inferred: "The operator's wish that Kotta signal rather than force was said about the rule on code running ahead of the spec; applying it to closing a change — a warning naming each unticked task and one JSON field, never a refusal — is the agent's."
---
# Closing a change with unfinished tasks warns and closes

## Rule

When a change is closed, Kotta SHALL read the change's `tasks.md` and, for every item still unticked (`- [ ]`), SHALL name it in a warning, as the file writes it, and SHALL list the same items in one field of the `--json` result (`unfinishedTasks`). It SHALL NOT refuse, ask or wait because of them: the change closes, and the command succeeds. A change without `tasks.md`, or with every item ticked, closes without a warning.

## Rationale

Unticked tasks at the moment of closing are the visible trace of the mistake that prompted this change: a change filed away with no code behind it. Naming them there, item by item, lets the human see it at once and move the change back or finish the work. A refusal would add a second gate after the one at the end of planning, and the operator does not want Kotta to be forceful: it signals, the human decides. OpenSpec's own archive asks the same question interactively, or refuses without `--yes`; Kotta's close is run by agents as often as by people, so it says what it found and does not stop.

## Scope

The close step only (`kotta archive <change> --close`). Landing the model never reads `tasks.md`. A tick is the change's own claim: Kotta reads it and does not check the code against it — that is `kotta gap`'s measure, by node.
