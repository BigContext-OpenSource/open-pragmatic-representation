<!-- serves: F-060 — Write a plan in Open Pragmatic Representation, an open standard that compiles to SQL, tool calls and API calls -->
# Writing a plan

Open Pragmatic Representation 2.1. The examples are from `examples/02-question-and-approval.yaml`.

## The document

A plan document is a BigContext Schema document (`schema_version`, `source`, `things`, `concepts`, `statements`,
`procedures`) with a plan's parts beside them:

| Part | Holds |
|---|---|
| `opr_version` | `"2.1.0"`; a 2.0 plan is read as 2.1 reads it |
| `planned_by` | the thing (a person or an agent) that wrote the plan |
| `request` | what was asked, by whom, when and through what |
| `obligations` | what must be true when the request is done, each with its checks |
| `plan_steps` | the steps, typed |
| `not_followed` | steps of an organization's procedure the plan does not follow, with the context that says why |
| `compiled` | what a compiler made of each step, written by the compiler |

The document without these parts is the plan's context, a BigContext Schema document that BigContext Schema's own
checker accepts. It holds the statements the plan relies on, copied unchanged from where they were read. The planner
writes its own questions, as `Gap` statements. Any other statement the planner stated is a proposal: it carries a
`decision_status`, it is in force only as BigContext Schema reads that status, and the planner is never the one who
decided or ratified it. So a plan may hold a change its planner proposed earlier and a person decided.

## Request

```yaml
request: {id: r.2, request_text: "Post last week's net sales by region to the regional managers.",
          asked_by: t.omar, asked_on: "2026-11-03"}
```

`asked_on` is the plan's date. Statements are read in force on it, and a step's period counts from it: BigContext
Schema counts `last` and `previous` from a statement's `as_of`, else its source's, else the day the statement is
applied, and a plan step is applied on `asked_on`. So the plan's `source` has no `as_of`.

## Obligations and checks

An obligation is met when every one of its checks holds. A check is something code decides from the runner's records:

| `check_kind` | Holds when | Needs |
|---|---|---|
| `done` | the step is done | `of_step` |
| `row_count` | the query step's row count compares as given | `of_step`, `check_comparator`, `values` |
| `any_row`, `every_row` | an output of the query step compares as given, on some or every row | `of_step`, `output`, `check_comparator`, `values` |
| `answered` | a statement answers the Gap | `of_gap` |
| `approved` | the approval step is approved | `of_step` |
| `met` | another obligation is met | `of_obligation` |

A check names a step that serves its obligation, a Gap in the context, or another obligation.

## Steps

Every step has an `id`, a `step_type` (its class name), the obligations it `serves` and the context it `relies_on`.
`after` orders steps; `runs_when` holds checks on earlier steps that must hold before it runs; `replaces` names a step
it takes the place of, whose obligations it then serves.

| `step_type` | Says | A compiler or runner makes of it |
|---|---|---|
| `QueryStep` | `metrics`, `breakdown`, `time_breakdown`, `filters`, `period`, `order_by`, `row_limit`, `output_names` | SQL for one engine, from the context's definitions |
| `ToolStep` | `tool`, `server`, `arguments`, `action` | an MCP `tools/call` request |
| `ApiStep` | as a tool step; the tool is an API operation, its `physical_name` the `operationId` | an HTTP request from the operation's OpenAPI description |
| `AskStep` | `of_gaps`, `ask_to`, `channel` | a question the runner asks |
| `ApprovalStep` | `ask_to`, `channel`, `approves`, `grants` | an approval the runner asks for |
| `DraftStep` | `from_steps`, `draft_outputs` | text the runner writes from query steps' results and, from 2.1, ask steps' answers (a message) |
| `WaitStep` | `until` or `wait_within` | a wait |

A draft step's `from_steps` names query steps and, from 2.1, ask steps. From an ask step it reads the answers: each reply
as received, who gave it, and the statements written from it, which the runner supplies. Like a query step's outputs, an
ask step's answers are read only by a step that comes after it.

A query step asks for metrics; it never holds SQL. How each metric is computed, which field a concept is and how
tables join come from the context. A query step's action is to compute its metrics by its breakdown, and it carries no
`action` of its own. A tool or API step carries the BigContext Schema `action` it performs (verb, objects, `to`, `by`).

### Outputs

A query step's outputs are named by the last part of each metric's and breakdown's id (`net_sales`, `region`), joined
to the part before it where two would collide; a time breakdown's output by its grain (`week`); `output_names` renames
one, naming the metric, the breakdown or the time breakdown's calendar. A draft step's outputs are its `draft_outputs`.

An argument is a value, or an earlier query or draft step's output:

```yaml
arguments:
  - {argument_name: channel, argument_value: regional-managers}
  - {argument_name: text, from_step: p.draft, from_output: message}
```

## Following an organization's procedure

When the context holds a procedure for the request, the plan follows it step by step: each procedure step is followed
by exactly one plan step (`follows`), or named in `not_followed` with the context that says why. The plan steps keep
the procedure's order through `after`. A following step carries the procedure step's action (a query step: its metrics
are the procedure step's objects and its breakdown is its `by`) and its `when`, `when_any`, `unless`, `even_if`,
`within` and `due_by`, unchanged. A procedure step a person, team or role performs is followed by an ask with no Gap,
or an approval, to that performer.

## Approvals

A Rule in force can gate an action:
- `modality: must`, its action `approve`, its objects naming a step's tool, the tool's system, or what the step acts
  on, its party in `binds`; or
- `modality: must_not` with a step's verb and objects, `unless` a Condition whose `about` names an approval state.

A step a gate covers comes after an approval step that approves it, asked of the gate's party, granting the named
state. An approval step comes after every step whose output a step it approves reads, so the person approving sees
what will go, with its values.

## What a plan does not hold

What happened when a step ran (results, replies, deliveries), attempts and retries, and people's addresses are the
runner's records. A plan holds what to do, and the context it relies on.

## The checker's rules

A checker reports each finding with its code, where it is and what is wrong. Every rule runs whatever another finds.

| Code | Rule |
|---|---|
| O1 | The document fits `generated/open_pragmatic.schema.json`, and its `opr_version` is one the checker reads (up to 2.1). |
| O2 | BigContext Schema's checker accepts the context. |
| O3 | Every reference names something of its kind in the document; ids are unique; a query step has no `action`; a draft's `from_steps` names query steps, and from 2.1 ask steps. |
| O4 | `after` has no cycle; a step reads outputs (arguments, `runs_when` checks on rows, a draft's `from_steps`) only of query and draft steps it comes after, by names they give, and a draft reads an ask step only after it; a step whose `runs_when` waits on another's state comes after it. |
| O5 | Every step serves an obligation; every obligation is served by a step no other step replaces. |
| O6 | Every step relies on a context element, or follows a procedure step. |
| O7 | Every obligation has a check; each names a step that serves it, a Gap in the context, or another obligation; `met` checks form no cycle. |
| O8 | A step that replaces another serves exactly its obligations; no step comes after a replaced one. |
| O9 | A followed procedure is followed step for step, in order, with each step's action, conditions and times; a performer's step is asked of the performer. |
| O10 | A step that relies on a Gap no statement answers is that Gap's ask, or comes after one. |
| O11 | No context statement or procedure is decided or ratified by the planner. One the planner stated is a Gap, or a statement with a `decision_status`; from 2.1. At 2.0 the planner stated only Gaps. |
| O12 | Each check has what its kind needs; a row check is on a query step and tests an output it gives. |
| O13 | A tool, API or draft step a gate in force covers comes after an approval that approves it, asked of the gate's party; an approval comes after what it shows. |
| O14 | The request has `asked_on`; the plan's `source` has no `as_of`. |

Whether the context is enough to compile a query step (a definition, an aggregation, a join, a field's type) is the
compiler's question, answered with a refusal that names what is missing.
