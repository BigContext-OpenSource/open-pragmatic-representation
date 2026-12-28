# Changelog

## 2.3.0 (2026-12-27)

The first version published since 2.0.0. It holds the changes of 2.1.0 and 2.2.0, which were not published on their own and
are listed below. A 2.0, 2.1 or 2.2 plan is read as 2.3 reads it.

What a 2.0 plan gives that it did not give before:

- A period counted from today (`last`, `previous`) counts from the data platform's current date, no longer from the plan's
  `asked_on`: the same plan gives other rows on another day.
- Each rule on what a metric counts, and each rule about a field, that 2.0 left out is applied, refused by its code, or
  named in a finding (2.1.0).
- A filter with more values than its comparator takes, and a definition's filter given only as text, are refused.

What is new in 2.3:

- The schema imports BigContext Schema 1.8.0 (it imported 1.7.0): a context may say whether reading is open where no
  access statement speaks (`access_default`). No part of a plan changes, and what a 1.7.0 document says is read as before.
- A period counted from today (`last`, `previous`) is computed by the statement itself, from the data platform's
  current date in UTC, or from the current-date field of a table that implements the step's calendar
  (`data_role: current_date`, BigContext Schema 1.7). `asked_on` is the day the context is read on; periods no longer
  count from it. The statement holds no day, so its text and digest do not change from day to day.
- A calendar a table implements: its day field, one field per grain (`time_grain` year, quarter, month, week; the year
  required) and its current-date field. Its years and months (`2026`, `2026-03`) and `last`/`previous` in its grains
  are counted on its whole grains; a time breakdown by its grain keys each row by the grain's first day. `year_start`
  and `week_pattern` are read as words on such a calendar; on any other they are refused, and `day_start` always.
- The statement returns its days (`today`, `first_day`, `last_day`, `covered`, each earlier period's days) as columns of
  every row, and one row when nothing matches, `row_found` false. What a step compiled to names them
  (`period_columns`, outside the digest).
- A query step may give no metrics (`metrics` optional): it compiles to its period's days, for example the most
  recently completed week of a calendar.
- New refusal codes `no-calendar-grain` and `two-calendar-fields`. An earlier period on a calendar a table implements is
  refused `not-in-this-version`.
- A rule against a join (`must_not` with the verb `join`) binds only a step that joins what it names; a step that reads
  one of its tables alone is a finding, `rule-holds`. It was read as `use`, which closed each table it names.
- A filter that gives more values than its comparator takes is refused `not-in-this-version`, wherever it is read: on a
  step, in a definition, in a rule's condition or in a segment (`compile.md`, Filters; case 73). `equal`, `not_equal`,
  `more_than`, `at_least`, `less_than` and `at_most` take one value, `in` and `not_in` one or more, `is_null` and
  `is_not_null` none. The standard did not say what such a filter means.
- The conformance kit: 35 check cases (case 23's later version is now 2.4.0), 83 query cases. The shop gains a 4-4-5
  retail calendar table, `retail_calendar` (one row a day 2024 to 2028, fiscal 2024 and 2028 partial), and a one-row
  table `today`; case 6 (the last 7 days) reads today from that table, and eleven cases are new
  (73 to 83).
- The examples, and the check and call cases made from them, are 2.3.0 plans that name BigContext Schema 1.8.0. The query
  cases keep the version each was written for, so plans of 2.0, 2.1 and 2.2 stay tested.

## 2.2.0 (not published on its own)

A 2.0 or 2.1 plan is read as 2.2 reads it.

- The schema imports BigContext Schema 1.6.0 (2.1 imported 1.5.0): a context may describe a system's connection,
  with the standard attributes `system_role`, `connection_type`, `auth_method`, `secret_store` and `credential_env`
  and HasProperty's `setting`. The examples and the cases still name 1.5.0, which stays valid.
- A ratio's or a derived metric's totals over one table count the same rows when their row rules leave the same rows
  out, whichever statements say so (`compile.md`): 2.1 refused two rules of the same segments and conditions, one on
  each input, as `inputs-count-different-rows`. A rule only one input has, and two rules that leave out different rows,
  are refused as before.
- A query step names its dates (`time_dimension`, a list of fields or concepts; `compile.md`, "The date of a total").
  A total is read on its definition's `time_dimension`; else on the step's entry that is one of its base table's dates;
  else on the base table's one date; else the step is refused `no-time-dimension`, as before. No refusal code is new.
- An entry belongs to a table through a field of that table. An entry that belongs to a total's base table is the date
  that total is read on, or the step is refused `not-in-this-version`: as two time columns beside another date of the
  table, and by name when the table does not mark it as a date. An entry for a table none of the step's totals is
  counted over is a finding, `time-dimension-not-used`: one metric of a step compiles alone beside the dates the step
  names for its other metrics' tables.
- A table's dates are counted by column, where 2.1 counted the marking statements. A date concept has a column on a
  table only through an `ImplementedBy` whose object is a field of that table. Changed for every plan:
  - a column two `Contains` statements mark, or one marked by its field and by a concept that is that field, is one
    date, so it is the table's one date (2.1 refused `no-time-dimension`);
  - a table's one date that is a concept is read through its `ImplementedBy` on that table, and with none it is refused
    `no-time-dimension`, whose words then say that a date is a concept with no column.
- A table has one date in each period of a step, as in 2.1: a total of an earlier period is dated apart from the
  step's own period. `compile.md` now says so.
- Two tables whose time columns are instants are each read in their own zone. A 2.1 compiler that kept one zone for a
  statement read both in one of the two.
- The statements a step reads, and so its digest, are the same for every 2.0 or 2.1 step that compiled, but one with
  instants in two zones. The `Contains` that marks a table's one date is not among them. For a date the step names, the
  marking `Contains` statements, and the `ImplementedBy` that gives a concept its field, are.
- What a step compiled to holds each total's date (`dates`, class `TotalDate`): the metric, the table, the field, the
  rule (`definition`, `step`, `table`), the marking statements, the step's metrics it is computed for, and an earlier
  period's offset. It is outside the digest.
- A time column is a date, a civil date-time or an instant; a number or a text marked as a date is refused
  `target-lacks-construct` (`compile.md`).
- The checker: a query step carries `time_dimension` from 2.2 (O1 on an earlier plan; absent, null and an empty list
  are no key), and each entry is a field or a concept other than a metric (O3). The words of `not-in-this-version` name
  2.2.
- The conformance kit: 33 check cases (the later version of case 23 is 2.3.0), 72 query cases. `orders` gains `paid_on`,
  `shipped_on` and `ordered_week`, and `refunds` gains `approved_on`; no other value of the shop changes. Only the
  nineteen 2.2 cases describe the new columns.

## 2.1.0 (not published on its own)

A 2.0 plan is read as 2.1 reads it; what 2.0 refused or dropped is compiled or refused by name.

- Rules on what a metric counts (`compile.md`): a row rule names segments, each defined by one `ImplementedBy` with
  `filters`, and conditions; it is a filter on each total under a metric its `scope` or `to` names, and refused
  `rule-undecidable` when any part of it cannot run. A rule this version does not apply is a finding, `rule-not-applied`.
- Rules about fields (`compile.md`): a step reads a field in a total's expression, a filter, an applied rule, the
  breakdown, the time column and a join's key, and a field is its column in the engine's catalog. A `must_not` rule with
  `use`, `select`, `join` or `include` refuses a step that reads its field in any of these ways. A rule about fields
  that the statement satisfies is a finding, `rule-holds`, and is among the statements read; a `must` rule naming a
  metric of the step whose field is not read for it is `rule-not-applied`.
- A condition can compare two fields (`compare_to`): two of one class or two numbers, a date with a date-time's day.
- A definition whose `scope` names a metric counts only that metric's rows. A ratio or derived metric whose totals over one
  table carry different rules is refused `inputs-count-different-rows`.
- Comparisons with an earlier period (`compile.md`): an earlier-period metric is its one input metric over the step's
  period moved back by a whole number of days, weeks, months, quarters or years (a value with `value_role: offset`), at
  the step's time breakdown, with the same rules on both periods; a change over the two is compiled as its expression is
  written. A `reporting_grain` limits the step's time grain. New refusals `offset-needs-period`, `offset-grain-finer`
  and `offset-not-whole-grains`.
- Joins: statements with the same tables and key pairs are one join; a missing cardinality comes from the unique key the
  key pairs are; a join given only as text is never a second path.
- Several chains of joins to one table (`compile.md`): a chain with a hop that repeats rows is not counted beside a chain
  with none, and is named in a finding, `join-chain-not-used`. A join with no cardinality has a many side where that
  side's table has unique keys and none is within the join's fields. `two-join-paths` names each chain's joins.
- `even_if` and `especially_when` are tolerated on every statement; a filter given only as text is refused.
- Totals limited to the same metric count the same rows, whichever statement's `scope` names it.
- `dedup` is tolerated on a `JoinsTo`: totals are made before any join, and a join that repeats a totalled table's
  rows is refused `fan-out`.
- A name part that is not a valid unquoted identifier is written quoted; a statement the read guard rejects is refused
  `guard-refused`.
- A draft step reads ask steps' answers (`from_steps`); the checker reports a plan of a later version (O1).
- The schema imports BigContext Schema 1.5.0 (2.0 imported 1.3.0): a context may use what 1.4 and 1.5 added, such as
  the standard attributes `schedule`, `version` and `environment`. The examples and the cases name 1.5.0.
- O11: a statement the planner stated is accepted when it carries a `decision_status` (a proposal, in force only once
  decided), and refused when the planner is who decided or ratified it. 2.0 refused every statement the planner stated
  but a Gap, which refused the plans of an agent whose earlier proposal a person had decided.
- The conformance kit: 26 check cases, 53 query cases (`stores` gains `lease_start` and `lease_end`), 4 call cases.

## 2.0.0

The first published version of Open Pragmatic Representation.

- A plan document: a BigContext Schema 1.3 document with a plan's parts (a request, obligations with checks, plan steps
  and what each compiled to), in a LinkML schema that imports BigContext Schema and leaves its definitions unchanged.
- Plan steps: query, tool and API steps, which a compiler turns into SQL, MCP `tools/call` requests and HTTP requests;
  ask, approve, draft and wait steps, which a runner carries out.
- The checker's rules O1 to O14 (`guide.md`), and how a query step compiles, with every refusal code (`compile.md`).
- Engines: PostgreSQL, DuckDB, BigQuery, Snowflake and Databricks. Databricks' text is written and parsed, and not yet run
  on the engine.
- The conformance kit (`conformance.md`, `tests/`): 19 check cases, 12 query cases on a generic shop with rows counted in
  Python, 4 call cases.
