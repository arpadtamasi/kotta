## ADDED Requirements

### Requirement: The model lands at the gate; the change closes when its work is done
<!-- kotta: BR-01m3mbeerv8n2pbne4dbcdwdf2 -->
After the human's yes is recorded, `kotta archive <change>` SHALL land exactly the approved delta in the accepted specification and regenerate the narrative of every capability it touches, and SHALL leave the change open in `openspec/changes/<change>/`, with its proposal, design and tasks, so that its implementation still finds it. It SHALL record in the change's approval receipt when the model landed (`landed_at`); run again on the same approved delta, it SHALL land nothing and say that the model already landed, and `kotta plan` on a landed change SHALL say so too. The change SHALL move to `openspec/changes/archive/<date>-<change>/` only through a separate close step, `kotta archive <change> --close`, meant for when its work is done; closing an approved change whose model has not landed SHALL land it first, under the same receipt and the same checks. The order is: plan, the gate, land the model, implement citing the landed nodes, close the change.

#### Scenario: An approved change stays open after its model lands
<!-- kotta: EX-01m3mbefavz9dpkjh60w91vxp2 -->
- **GIVEN** A change, "Add filtered export", approved at the gate, whose `tasks.md` still has three unticked items because no code has been written yet.
- **WHEN** The agent lands its model with `kotta archive add-filtered-export`, right after the yes.
- **THEN** The approved nodes are in the accepted specification and the capability's narrative is regenerated from them. The change is still in `openspec/changes/add-filtered-export/`, with its proposal, design and `tasks.md` as they were; its `approval.yaml` now also records when the model landed. `opsx:apply add-filtered-export` still finds it, and the command's output says what comes next: implement, citing the landed nodes, then close the change with `kotta archive add-filtered-export --close`.

#### Scenario: Landing a landed change lands nothing
<!-- kotta: EX-01m3mbefgp5j6mfkp09td97m3j -->
- **GIVEN** "Add filtered export", whose model landed an hour ago and whose `model/` has not changed since.
- **WHEN** Someone runs `kotta archive add-filtered-export` again, and then `kotta plan add-filtered-export`.
- **THEN** The archive writes nothing — no node, no narrative, no receipt — succeeds, and says the model already landed and when. The planning report says the same: the delta is in the accepted model, and what is left is the implementation and the close.

#### Scenario: Closing moves the change to the archive
<!-- kotta: EX-01m3mbefpkt27hq4g2w0fyhcbs -->
- **GIVEN** "Add filtered export", whose model landed, whose code cites the landed nodes, and whose `tasks.md` has every item ticked. Beside it, "Rename the report menu", approved but never landed.
- **WHEN** The agent runs `kotta archive add-filtered-export --close`, then `kotta archive rename-the-report-menu --close`.
- **THEN** "Add filtered export" moves to `openspec/changes/archive/<date>-add-filtered-export/`; the accepted specification and the narrative are not touched again, and no warning is printed. "Rename the report menu" is landed first, under its receipt and with every check of a landing, then moved the same way. Had its delta changed after the yes, nothing would have landed or moved.

### Requirement: Closing a change with unfinished tasks warns and closes
<!-- kotta: BR-01m3mbeez6wc8sz1kggmpacn63 -->
When a change is closed, Kotta SHALL read the change's `tasks.md` and, for every item still unticked (`- [ ]`), SHALL name it in a warning, as the file writes it, and SHALL list the same items in one field of the `--json` result (`unfinishedTasks`). It SHALL NOT refuse, ask or wait because of them: the change closes, and the command succeeds. A change without `tasks.md`, or with every item ticked, closes without a warning.

#### Scenario: Unticked tasks are named when the change closes
<!-- kotta: EX-01m3mbefwhb168hc5rkbyjwwev -->
- **GIVEN** "Add filtered export", whose model landed, and whose `tasks.md` still reads `- [ ] 2.1 Export only the filtered rows` among ticked items.
- **WHEN** The agent runs `kotta archive add-filtered-export --close --json`.
- **THEN** The change moves to the archive and the command succeeds. It prints a warning naming the unticked item, `2.1 Export only the filtered rows`, and the JSON result carries it in `unfinishedTasks`. Nothing asked, nothing refused; the human, reading the warning, can move the change back or finish the work.

### Requirement: Every surface tells the change in one order
<!-- kotta: BR-01m3mbef4xp0dfwhnawn7e29c5 -->
Every surface Kotta ships that describes how a change moves — the rules file it writes into a project, the `plan-change` skill, the guides under `docs/`, the README and the public page — SHALL describe it in one order: propose the change; plan it (the model delta with its provenance, measured by `kotta plan`); the one gate (the human's yes, recorded by `kotta approve`); land the model (`kotta archive`); implement it (the code cites the landed nodes' ids, and the agent says when the code runs ahead of the specification); close the change (`kotta archive --close`, which names unfinished tasks). A surface MAY leave steps out; it SHALL NOT put them in another order.

#### Scenario: The public page tells the flow in the product's order
<!-- kotta: EX-01m3mbeg2azzcpzkxtk14yg4vk -->
- **GIVEN** A developer on the public Kotta page who reads how one change moves and then the quickstart.
- **WHEN** They read the workflow section and the quickstart block.
- **THEN** The workflow section names the steps in one order — propose, plan, approve, land the model, implement, close — where implementing says the code cites the landed nodes and the agent says when the code runs ahead of the specification, and closing says unfinished tasks are named. The quickstart lists the commands in the same order: `kotta plan`, `kotta approve`, `kotta archive`, the implementation, `kotta archive --close`. Nothing on the page says the change is archived before it is implemented, and none of the pre-1.0 process vocabulary appears. The page keeps its keyboard access, its JavaScript-free readability and its freedom from serious or critical accessibility violations.

#### Scenario: The rules file, the skill and the guide agree on the order
<!-- kotta: EX-01m3mbeg8bb2055byxa5sghn2h -->
- **GIVEN** A project where `kotta sync` installed the rules file and the planning skill, and a newcomer who follows the getting-started guide.
- **WHEN** An agent reads the rules file and the planning skill after the human's yes, and the newcomer reads the guide's last steps.
- **THEN** All three say the same thing: land the model now, implement citing the landed nodes, then close the change when its tasks are done. None tells the agent to implement before the model lands, and none presents landing the model as the end of the change.
