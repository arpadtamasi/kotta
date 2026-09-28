## ADDED Requirements

### Requirement: Approval lands the model; archive closes the change when its work is done
<!-- kotta: BR-01m3mbeerv8n2pbne4dbcdwdf2 -->
A change SHALL move in one order: plan, approve, implement, archive. `kotta approve <change> --by <who>` SHALL record the human's yes and, in the same step, land exactly the approved delta in the accepted specification and regenerate the narrative of every capability it touches; it SHALL run every check of the landing before it writes anything, the receipt included, and SHALL record in the receipt when the model landed (`landed_at`). The change SHALL stay open in `openspec/changes/<change>/`, with its proposal, design and tasks, while it is implemented. Its model MAY change after approval and before it is archived: planned again and approved again, the new yes SHALL land only the difference and replace the receipt; approving again a delta that already landed SHALL land nothing and say so. `kotta archive <change>` SHALL only close the change, moving it to `openspec/changes/archive/<date>-<change>/`, and SHALL NOT write the accepted specification or the narrative; it SHALL refuse a change that was never approved, and SHALL warn, and not refuse, when `model/` changed after the last yes, naming what did not land. Archived means done, as in OpenSpec.

#### Scenario: Approval lands the model and leaves the change open
<!-- kotta: EX-01m3mbefavz9dpkjh60w91vxp2 -->
- **GIVEN** A change, "Add filtered export", planned with no open decision, whose `tasks.md` has three unticked items because no code has been written yet.
- **WHEN** The operator says yes, and the agent records it with `kotta approve add-filtered-export --by rp`.
- **THEN** The receipt names who approved, when, on what basis and when the model landed; the approved nodes are in the accepted specification and the capability's narrative is regenerated from them. The change is still in `openspec/changes/add-filtered-export/`, with its proposal, design and `tasks.md` as they were, so `opsx:apply add-filtered-export` still finds it, and the output says what comes next: implement, citing the landed nodes, then `kotta archive add-filtered-export`.

#### Scenario: A model changed after approval lands only the difference
<!-- kotta: EX-01m3mbefgp5j6mfkp09td97m3j -->
- **GIVEN** "Add filtered export", approved and landed, where the implementation shows that one rule was wrong: the export must also carry the filter's name.
- **WHEN** The agent changes that rule in the change's `model/`, runs `kotta plan add-filtered-export`, puts the difference to the operator, and on a yes runs `kotta approve add-filtered-export --by rp` again.
- **THEN** The planning report shows only the changed rule as the delta, and the approval lands only it; the receipt is replaced by the new yes and its landing time. Had the agent run `kotta approve` again with nothing changed, nothing would have landed and the command would have said the model already landed.

#### Scenario: Archive moves a finished change and refuses one never approved
<!-- kotta: EX-01m3mbefpkt27hq4g2w0fyhcbs -->
- **GIVEN** "Add filtered export", approved and landed, whose code cites the landed nodes and whose `tasks.md` has every item ticked. Beside it, "Rename the report menu", planned but never approved.
- **WHEN** The agent runs `kotta archive add-filtered-export`, then `kotta archive rename-the-report-menu`.
- **THEN** "Add filtered export" moves to `openspec/changes/archive/<date>-add-filtered-export/`, with no warning; the accepted specification and the narrative are not touched. "Rename the report menu" is refused, named as never approved, and stays where it was.

#### Scenario: Archive names model changes that never got a yes
<!-- kotta: EX-01m3mjz5rwr3xepnstecfyk08s -->
- **GIVEN** "Add filtered export", approved and landed, after which someone edited one of its rules in `model/` and never planned or approved it again.
- **WHEN** The agent runs `kotta archive add-filtered-export`.
- **THEN** The change moves to the archive and the command exits zero. It warns that `model/` changed after the last yes and names the edited rule as not landed; the accepted specification still holds the approved version.

### Requirement: Archiving a change with unfinished tasks warns and archives
<!-- kotta: BR-01m3mbeez6wc8sz1kggmpacn63 -->
When a change is archived, Kotta SHALL read the change's `tasks.md` and, for every item still unticked (`- [ ]`), SHALL name it in a warning (`UNFINISHED_TASKS`), as the file writes it, and SHALL list the same items in one field of the `--json` result (`unfinishedTasks`). It SHALL NOT refuse, ask or wait because of them: the change is archived and the command exits zero. A change without `tasks.md`, or with every item ticked, is archived without this warning.

#### Scenario: Unticked tasks are named when the change is archived
<!-- kotta: EX-01m3mbefwhb168hc5rkbyjwwev -->
- **GIVEN** "Add filtered export", approved and landed, whose `tasks.md` still reads `- [ ] 2.1 Export only the filtered rows` among ticked items — as it would if an agent archived it right after approving it.
- **WHEN** The agent runs `kotta archive add-filtered-export --json`.
- **THEN** The change moves to the archive and the command exits zero. It warns `UNFINISHED_TASKS`, naming `2.1 Export only the filtered rows`, and the JSON result carries the item in `unfinishedTasks`. Nothing is asked and nothing refused; the human, reading the warning, can move the change back or finish the work.

### Requirement: Every surface tells the change in one order
<!-- kotta: BR-01m3mbef4xp0dfwhnawn7e29c5 -->
Every surface Kotta ships that describes how a change moves — the rules file it writes into a project, the `plan-change` skill, the guides under `docs/`, the README and the public page — SHALL describe it in one order: propose the change; plan it (the model delta with its provenance, measured by `kotta plan`); approve it (the one gate: the human's yes, recorded by `kotta approve`, which lands the model); implement it (with OpenSpec's apply or by hand; the code cites the landed nodes' ids, and the agent says when the code runs ahead of the specification); archive it (`kotta archive`, which closes the change and names unfinished tasks). A surface MAY leave steps out; it SHALL NOT put them in another order.

#### Scenario: The public page tells the flow in the product's order
<!-- kotta: EX-01m3mbeg2azzcpzkxtk14yg4vk -->
- **GIVEN** A developer on the public Kotta page who reads how one change moves and then the quickstart.
- **WHEN** They read the workflow section and the quickstart block.
- **THEN** The workflow section names the steps in one order — propose, plan, approve, implement, archive — where approving says the yes lands the model, implementing says the code cites the landed nodes and the agent says when the code runs ahead of the specification, and archiving says it closes the change and names unfinished tasks. The quickstart lists the commands in the same order: `kotta plan`, `kotta approve`, the implementation, `kotta archive`. Nothing on the page puts archiving before implementing, and none of the pre-1.0 process vocabulary appears. The page keeps its keyboard access, its JavaScript-free readability and its freedom from serious or critical accessibility violations.

#### Scenario: The rules file, the skill and the guide agree on the order
<!-- kotta: EX-01m3mbeg8bb2055byxa5sghn2h -->
- **GIVEN** A project where `kotta sync` installed the rules file and the planning skill, and a newcomer who follows the getting-started guide.
- **WHEN** An agent reads the rules file and the planning skill after the human's yes, and the newcomer reads the guide's last steps.
- **THEN** All three say the same thing: the approval has landed the model; implement citing the landed nodes; archive the change when its tasks are done. None tells the agent to archive right after approving, and none presents archiving as anything but the end of the change.
