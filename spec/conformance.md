<!-- serves: F-060 — Write a plan in Open Pragmatic Representation, an open standard that compiles to SQL, tool calls and API calls -->
# Conformance

Open Pragmatic Representation 2.3. What a document, a checker and a compiler do to conform, and the cases in `tests/` that
show it. A conforming implementation passes every case; how it writes SQL or orders its own output is its own.

## A conforming document

- It validates against `generated/open_pragmatic.schema.json`.
- Its context, the document without its plan parts, is a BigContext Schema document, of version 1.8 or earlier, that
  BigContext Schema's checker accepts.
- It breaks none of the rules O1 to O14 in `guide.md`.

## A conforming checker

- It reports each rule a document breaks by the rule's code (O1 to O14), and reports nothing for a document that breaks
  none.
- `tests/check-cases/<case>/`: `plan.yaml`, and `expected.yaml` with `findings`, the set of codes. An empty set means the
  plan is accepted.

## A conforming compiler

- **Query steps** (`compile.md`): for each case, the first refusal code in `compile.md`'s rank order, or the rows.
  `tests/cases/<case>/`: `plan.yaml` and `expected.yaml` with `rows` (and `ordered: true` when the step orders them), or
  `refused`. The rows are those of the shop in `tests/data/` (Parquet, one file per table of schema `shop`), counted in
  Python from those files, never by an engine. For a step whose statement computes its days, `expected.yaml` also gives
  `period` (`today`, `first_day`, `last_day`, `covered`): the period's columns are read apart from the rows, and the row
  `row_found` marks false is left out of them (`compile.md`, "Calendars and today"). Its cases fix today through the
  one-row table `today`. Rows compare by class: integers and decimals exactly (a decimal at
  scale 12), floats within a relative difference of 1e-9, dates as ISO days, a null only with a null; in the step's order
  when it orders them, else as a set.
- **Tool and API steps**: for each case, the request, or the refusal code. `tests/call-cases/<case>/`: `plan.yaml`, the
  tool's `tools/list` reply (`tools.json`) or the API's OpenAPI description (`openapi.json`), a `catalog.json` when an
  earlier output's type comes from the engine's catalog, and `expected.yaml` with the `step` and its `request` (for a
  tool: the server, the method and the params; for an API: the server and the HTTP request), or `refused`. The JSON-RPC
  id is not compared.

## The cases

| Folder | Cases |
|---|---|
| `tests/check-cases/` | 11 accepted plans (the three examples, a question still open, an action behind an approval, a draft reading an ask step, a proposal stated by the planner, a proposal of the planner that another decided, a 2.2 query step that names its date, a 2.1 query step whose `time_dimension` is an empty list, a 2.3 query step with no metrics); one broken plan per rule O1 to O14; a 2.0 draft reading an ask step (O3), a draft reading an ask step it does not come after (O4), a plan of a later version (O1), a statement the planner decided (O11), a 2.1 query step that names a date (O1), a `time_dimension` that is no list of ids (O1), a step date that is no element of the context, a table, or a metric (O3, three cases), a 2.2 query step with no metrics (O1) |
| `tests/cases/` | 83 query steps on the shop. At 2.0: breakdowns through joins, Sunday weeks of a date and of a date-time, a ratio, an exact average, two tables on one breakdown, a top 3, an `in` filter, a date one join away, and two refusals (`fan-out`; `not-in-this-version` for a comparator that takes one value given two). At 2.1, rules on what a metric counts applied as filters: a segment, a range of two dates compared with each order's date and with a refund's day, a segment on a joined table binding both totals of a derived metric, two segments, a field condition, a ratio limited to another metric's rows; and rules not applied: a field rule scoped to another metric, a rule naming another metric, a label rule, a field the step does not read. Joins: one join in two statements beside a join given only as text, a cardinality from a unique key. A definition with `even_if`, and with an earlier version in an extension. Refusals: `filter-not-reachable`, `no-definition`, `rule-undecidable` (four), `inputs-count-different-rows`, `join-cardinality-unknown` (two), `not-in-this-version`. At 2.1, comparisons with an earlier period: net sales by region and month against the month before, with the change, where the first month's earlier month has no orders; by Sunday week against the week before; with a rule on net sales filtering both periods; the change written times 100. Refusals: `offset-needs-period`, `offset-grain-finer`, `offset-not-whole-grains`, `not-in-this-version` (an offset over an offset, an offset in fiscal years). At 2.1, several chains of joins to one table: a chain through a shared table joined on neither table's unique key, beside the path; a one-to-many chain beside the path. Refusals: `two-join-paths` (two chains that keep one row per row; a chain of unknown cardinality beside the path). At 2.1, rules about fields: a `must use` rule on the field the step breaks down by, which holds. Refusals: `replaced-table` (a `must_not use` rule on the field the step breaks down by; on another field of the column a definition reads). At 2.2, the date of a total, on orders with three dates and refunds with two, under definitions that name none: the step's date for a period and for a time breakdown by week; two tables, each with its date; a ratio over the two; a date named by its concept; one date concept that is a column of each of two tables; a table with one date; a column marked twice, and a column marked by its field and by its concept, each the table's one date; an earlier period on the step's date; an earlier period on another date of the table than the step's own period, each named by its definition; a step date for a table no total is counted over, which changes no row. Refusals: `no-time-dimension` (three dates and none named; a date concept with no column beside a field; a table's one date concept implemented on another table), `not-in-this-version` (a step date beside the definition's; a step date its table does not mark; two metrics of one table and period on two dates), `target-lacks-construct` (a week number marked as a date). At 2.3, periods the statement computes from today, on a 4-4-5 retail calendar table (`retail_calendar`, one row a day, fiscal 2024 and 2028 partial) and a one-row table `today`: the last 7 days of an ordinary calendar whose today is read from that table (case 6, rewritten from 2.0); net sales by fiscal month over two fiscal years; the previous fiscal week, a step with no metrics; net sales by region in the last 3 fiscal months; in a fiscal month written `2026-10`; a today the calendar does not cover; a fiscal year with no orders, whose one row is the row returned when nothing matches; a today that is not one value. Refusals: `not-in-this-version` (an earlier period on a calendar a table implements). A rule against a join of two tables: one of them read alone, and both joined (refused `replaced-table`) |
| `tests/call-cases/` | a tool call, an API request, an API argument refused, a tool call taking an earlier step's rows |

Cases at `opr_version` 2.0.0, 2.1.0 and 2.2.0 are read as 2.3 reads them; `CHANGELOG.md` says what a 2.0 plan gives
that it did not give before. `opr run-cases tests --engine duckdb --data tests/data`, from
[opr-compiler](https://github.com/BigContext-OpenSource/opr-compiler), runs them all.
