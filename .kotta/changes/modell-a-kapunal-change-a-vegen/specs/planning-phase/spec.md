## ADDED Requirements

### Requirement: Approval lands the model; archive closes the change when its work is done
<!-- kotta: BR-01m3mbeerv8n2pbne4dbcdwdf2 -->
A change SHALL move in one order: plan, approve, implement, archive. `kotta approve <change> --by <who>` SHALL record the human's yes and, in the same step, land exactly the approved delta in the accepted specification and regenerate the narrative of every capability it touches; it SHALL run every check of the landing before it writes anything, the receipt included, and SHALL record in the receipt when the model landed (`landed_at`) and what each landed node was. The change SHALL stay open in `openspec/changes/<change>/`, with its proposal, design and tasks, while it is implemented. Its model MAY change after approval and before it is archived: planned again and approved again, the new yes SHALL land only the difference and replace the receipt; approving again a delta that already landed SHALL land nothing and say so. A re-approval SHALL refuse, naming each node, when an accepted node it would overwrite or remove changed in the accepted specification since the previous landing; a node the delta removes that is already gone is not an error. `kotta archive <change>` SHALL only close the change, moving it to `openspec/changes/archive/<date>-<change>/`, and SHALL NOT write the accepted specification or the narrative; it SHALL refuse a change that was never approved, and a change whose `model/` changed after the last yes, naming what never got a yes: the remedy is to plan and approve again. Archived means done, as in OpenSpec.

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

#### Scenario: A re-approval does not overwrite a node edited since the landing
<!-- kotta: EX-01m3nxdqdjykq35tm80pag03vz -->
- **GIVEN** "Add filtered export", approved and landed. Since then someone edited the accepted rule *Exports are CSV only* directly in the specification, and the change's model now changes the same rule again. The change also removes a node that someone has already deleted.
- **WHEN** After a new yes, the agent runs `kotta approve add-filtered-export --by rp`.
- **THEN** Nothing is written. The approval refuses, naming *Exports are CSV only* as changed in the accepted specification since the previous landing, so neither edit is silently lost. The already-deleted node is not mentioned as an error: once the conflict is resolved and the change approved again, its removal is simply already done.

#### Scenario: Archive moves a finished change and refuses one never approved
<!-- kotta: EX-01m3mbefpkt27hq4g2w0fyhcbs -->
- **GIVEN** "Add filtered export", approved and landed, whose code cites the landed nodes and whose `tasks.md` has every item ticked. Beside it, "Rename the report menu", planned but never approved.
- **WHEN** The agent runs `kotta archive add-filtered-export`, then `kotta archive rename-the-report-menu`.
- **THEN** "Add filtered export" moves to `openspec/changes/archive/<date>-add-filtered-export/` without asking anything; the accepted specification and the narrative are not touched. "Rename the report menu" is refused, named as never approved, and stays where it was.

#### Scenario: Archive refuses model changes that never got a yes
<!-- kotta: EX-01m3mjz5rwr3xepnstecfyk08s -->
- **GIVEN** "Add filtered export", approved and landed, after which someone edited one of its rules in `model/` and never planned or approved it again.
- **WHEN** The agent runs `kotta archive add-filtered-export`.
- **THEN** Nothing moves. The command refuses, naming the edited rule as changed after the last yes, and says the remedy: plan the change again and put it to the human. The accepted specification still holds the approved version.

### Requirement: Archiving a change with unfinished tasks asks the human first
<!-- kotta: BR-01m3mbeez6wc8sz1kggmpacn63 -->
When a change is archived, Kotta SHALL read the change's `tasks.md`. If any item is still unticked (`- [ ]`), `kotta archive` SHALL refuse, naming every such item as the file writes it (`UNFINISHED_TASKS`, and `unfinishedTasks` in the `--json` result), unless the human's explicit yes to archiving it unfinished is given with `--unfinished --by <who>`. An agent SHALL pass `--unfinished` only after it has put the question to the human in the conversation — which change, which items are open, in plain words — and heard an explicit yes to it; silence, a yes to a different question, an earlier unrelated yes or the agent's own judgement is a no. The yes SHALL be recorded in the change's `approval.yaml` (`archived_unfinished`: who, when, and the items). A change without `tasks.md`, or with every item ticked, SHALL be archived without asking.

#### Scenario: Unticked tasks stop the archive until the human says yes
<!-- kotta: EX-01m3mbefwhb168hc5rkbyjwwev -->
- **GIVEN** "Add filtered export", approved and landed, whose `tasks.md` still reads `- [ ] 2.1 Export only the filtered rows` — as it would if an agent archived it right after approving it.
- **WHEN** The agent runs `kotta archive add-filtered-export`.
- **THEN** Nothing moves. The command refuses with `UNFINISHED_TASKS`, naming `2.1 Export only the filtered rows`. The agent asks the operator: "'Add filtered export' still has one open task — exporting only the filtered rows. Archive it as done anyway? Yes or no." Only on an explicit yes does it run `kotta archive add-filtered-export --unfinished --by rp`; the change moves to the archive and its `approval.yaml` records who allowed it, when, and the open item. On a no, or silence, the change stays open.
