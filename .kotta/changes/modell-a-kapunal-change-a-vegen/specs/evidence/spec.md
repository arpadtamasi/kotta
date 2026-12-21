## MODIFIED Requirements

### Requirement: Every accepted promise is kept or admitted
<!-- kotta: BR-01m0qtshfqhcrrqtz051zm9svr -->
An accepted specification node either has evidence — code, a test, or a command definition naming it by its id — or it declares an accepted implementation gap saying why it does not yet. The one other state is temporary: a node landed by an approved change that is still open is in progress, and is measured by this rule again once that change is archived. Evidence SHALL be what keeps or checks the promise — code, a test, a command definition — and never what states or copies it: the specification and every copy of it, in the workspace, in a change, in the archive or in a generated narrative, MUST NOT count as evidence. `kotta gap` refuses a workspace holding a node that is none of these: it names each node that is neither, says where evidence was sought, and exits non-zero. Admitting a gap does not dispose of a promise. It is a readable statement that the promise stands and is not yet kept, and removing the admission is part of the work that keeps it.

A promise is evidenced by citation: the site that keeps it names the node id, and the report looks for that identifier and nothing else, because the check has to be fast and exact (D-01m14bh1g2pk1fdwm9wpsmx9zg). Naming the node is therefore a term of the agreement, not a habit of this repository: a task that keeps a promise without citing it leaves the promise unaccounted for, however well the code behaves, and the refusal asks for the citation rather than for an implementation the reader may already have written.

A promise whose work has not begun is not an unaccounted one. Where an agreement lands before the code that keeps it - the order this project's own shaping advises - the ratchet asks what is true of each node, not whether it is implemented yet, and a workspace that has just written its specification is not refused for having written it. What the ratchet exists to stop is a promise nobody has accounted for, and "the work has not started" is an accounting.

**Rationale**

Coverage already binds the front of the lifecycle: a task cannot become defined until every acceptance condition cites a node that has landed. Nothing bound the other end, so the number of accepted promises with no evidence could only grow. On the day this rule was written it stood at 108 of 119 nodes; eleven were named anywhere in the repository.

Driving that number to zero is not the remedy and would be the opposite of one — writing node ids into comments produces exactly the narration this project keeps removing. The remedy is to make the number a choice. Every promise sits in one of two columns, and a promise reaches the admitted column only when someone writes down why it is there.

**Scope**

`kotta gap`, and the specification nodes it reads. Not `validate`, which never reads the repository tree and would have to scan all of it to answer this. Not the task lifecycle: no gate moves, no task changes shape, and a task's coverage map means what it meant before.

#### Scenario: A node named only in an excluded source says which
<!-- kotta: EX-01m3cqmvs23cfzrxwfjpvk80dx -->
- **GIVEN** An accepted node whose id appears in an archived change's `model/` and in a generated narrative spec, and nowhere else.
- **WHEN** `kotta gap --json` runs.
- **THEN** The node is at level `none`, and beside it the report names the excluded classes that mention it — `openspec-archive` and `openspec-spec` — in the field `excluded` —, and the head of the report summarizes the exclusions once.

#### Scenario: An unadmitted promise fails the gap check
<!-- kotta: EX-01m0qtshfq4gx91qt7zhfg56b2 -->
- **GIVEN** Three accepted specification nodes: one a test names by id, one whose frontmatter admits an implementation gap with a reason, and one that has neither.
- **WHEN** `kotta gap` runs.
- **THEN** It names the third node and where evidence was sought, and exits non-zero. The first is reported as evidenced and the second as an admitted gap, and neither contributes to the refusal. Adding the missing admission, with its reason, is enough to make the command pass — and says in the node itself that the promise is not yet kept.

## ADDED Requirements

### Requirement: Promises of an open approved change are in progress
<!-- kotta: BR-01m3nxdpxb7svzfrecjz4t50vb -->
An accepted node with no evidence that was landed by an approved change still open in `openspec/changes/` SHALL be reported by `kotta gap` as `in-progress`, naming that change, and not as a promise without evidence; it SHALL NOT make `kotta gap` exit non-zero. Once the change is archived, or when no open approved change landed the node, the node SHALL be measured as every other: evidence or an admission, or the report refuses it.

#### Scenario: A landed node of an open change is in progress, not missing
<!-- kotta: EX-01m3nxdq31b63akmd5hk6efw11 -->
- **GIVEN** "Add filtered export", approved and landed, still open, whose new rule *Exports carry the filter's name* no code cites yet.
- **WHEN** The operator runs `kotta gap`.
- **THEN** The rule is reported as `in-progress`, naming "Add filtered export", not among the promises without evidence, and the report exits zero if nothing else is unaccounted for.

#### Scenario: After the archive a landed node needs its evidence
<!-- kotta: EX-01m3nxdq84926e05ya6c2g9vwt -->
- **GIVEN** "Add filtered export", archived with the operator's yes to one unfinished task, whose rule *Exports carry the filter's name* still no code cites and no admission explains.
- **WHEN** The operator runs `kotta gap`.
- **THEN** The rule is no longer in progress: it is named as a promise with no evidence and no admission, and the report exits non-zero, asking for the citation or an admission.
