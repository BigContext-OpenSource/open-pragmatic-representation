<!-- serves: F-060 — Write a plan in Open Pragmatic Representation, an open standard that compiles to SQL, tool calls and API calls -->
# Compiling a query step

Open Pragmatic Representation 2.3. A compiler turns a query step into one SQL statement for one engine, from the plan's
context and the engine's catalog, or refuses it with a code from the list below. It chooses nothing the context leaves
open. A plan of a later version is refused `not-in-this-version`; a 2.0, 2.1 or 2.2 plan is compiled as 2.3 reads it. A
query step's `time_dimension` is read from 2.2: a step of an earlier plan that carries it is refused
`not-in-this-version`. A step whose `time_dimension` is absent, null or an empty list does not carry it. A query step
may give no metrics from 2.3: a step of an earlier plan that gives none is refused `not-in-this-version`. A period
counted from today is computed by the statement itself, from the data platform's current date, in the same statement
("Calendars and today").

## What the compiler reads

- **The document's `statements`**, and nothing inside an extension: a statement an extension carries (an earlier
  version beside the one in force) is not read.
- **Statements in force** on the request's `asked_on`: dated to include it, not negated, not someone's view, stated as
  certain, decided, and not replaced by one in force (BigContext Schema's own reading).
- **One definition per metric**: of a metric's `ComputedAs` statements in force, those marked variant, alias, broken,
  deprecated or retired are left out, as are those whose concept is; one left is the definition; several, the one
  marked canonical; otherwise `two-definitions`.
- **Names**: an identifier in a definition's expression is an input concept (the last part of its id, then its
  `ImplementedBy` field), else a field of the base table by its name in its system, then its label. A filter's field
  and a time dimension may be a concept, read through its one `ImplementedBy` (several: the one marked primary).
- **Which table a field belongs to**: a `Contains`, else an `IdentifiedBy` member, else a `JoinsTo` key pair, else the
  table whose id the field's id begins with.
- **A table's dates**: the columns its `Contains` statements in force mark with the `data_role` `time_dimension`, and
  each concept so marked that has no column on the table. A mark names a field or a concept. A concept's column on a
  table is the object of its one `ImplementedBy` in force whose object is a field of that table (several on that table:
  the one marked primary). An `ImplementedBy` to a field of another table gives the table no column. Dates are counted
  by column: a column two statements mark, or one marked by its field and by a concept that is that field, is one date.
- **Types come from the engine's catalog** (`information_schema.columns`), each name matched as the engine matches it:
  unquoted names folded (PostgreSQL lower case, Snowflake upper case; DuckDB, BigQuery and Databricks without regard to
  case), quoted names exactly. A `HasProperty data_type` in the context is checked against the catalog.

| Class | Engine spellings |
|---|---|
| date | `DATE` |
| civil date-time | `DATETIME`, `TIMESTAMP_NTZ`, `timestamp without time zone`, DuckDB and PostgreSQL `TIMESTAMP` |
| instant | `TIMESTAMPTZ`, `TIMESTAMP_TZ`, `TIMESTAMP_LTZ`, `timestamp with time zone`, BigQuery and Databricks `TIMESTAMP` |
| integer | integer types, and decimal types of scale 0 |
| decimal | `NUMERIC`, `DECIMAL`, `NUMBER` with a scale |
| float | `DOUBLE`, `FLOAT`, `REAL` |
| string | `CHAR`, `VARCHAR`, `TEXT`, `STRING` |
| boolean | `BOOLEAN` |

### Fields read, tolerated and refused

A field a statement the step uses carries is read, or tolerated (it never changes a result), or the step is refused
`not-in-this-version`, naming it.

| Statement or part | Read |
|---|---|
| `ComputedAs` | `aggregation`, `base`, `calendar`, `denominator`, `dialect`, `expression`, `filters`, `inputs`, `metric_type`, `numerator`, `reporting_grain`, `scope`, `subject`, `time_dimension`, `values` |
| `JoinsTo` | `cardinality`, `join_type`, `key_pairs`, `object`, `role`, `subject` |
| `ImplementedBy` | `expression`, `filters`, `object`, `primary`, `subject` |
| `Rule`, a row rule binding a total | `action`, `binds`, `modality`, `overrides`, `scope`, `unless`, `when`, `when_any` |
| a row rule's action | `objects`, `to`, `verb` |
| a condition (a filter) | `about`, `comparator`, `compare_to`, `description`, `field`, `values` |
| a condition's value | `datatype`, `value` |
| a definition's value (an offset) | `datatype`, `unit`, `value`, `value_role` |
| a key pair | `from_field`, `to_field` |
| `Contains`, a mark of a calendar's table | `data_role`, `object`, `subject`, `time_grain` |

Tolerated on every statement: `answers`, `as_of`, `because`, `certainty`, `currently`, `decided_by`, `decided_in`, `decided_on`, `decision_status`, `disputed_by`, `endorsed_by`, `especially_when`, `even_if`, `evidence`, `extensions`, `held_by`, `id`, `importance`, `informed`, `label`, `note`, `predicate`, `proposed_by`, `ratified_by`, `ratified_in`, `ratified_on`, `recorded_on`, `so_that`, `stated_by`, `supersedes`, `valid_from`, `valid_to`. Tolerated in a row rule's action: `detail`, `specific_verb`. Tolerated on a `JoinsTo`: `dedup`, since every total is made in its own CTE before any join, and a join that would repeat a totalled table's rows is refused `fan-out`. A rule that binds no total is not checked.

On a calendar, `week_start` and `time_zone` are read, and the tables that implement it ("Calendars and today").
`year_start` and `week_pattern` are read as words on a calendar a table implements by its days, whose rows give each
day's grains; on any other calendar they are refused. `day_start` is refused.

## What a step compiles to

- **Metrics**: simple (`aggregation` `average`, `count`, `count_distinct`, `max`, `min`, `sum` over the expression on
  `base`), ratio (`numerator` over `denominator`), derived (the expression over its input metrics). Every division is
  in floating point, and over zero it is null.
- **Totals over exact decimals**: a float column summed is cast to the engine's exact decimal at scale 12 first; an
  average is that exact sum over the count, rounded half away from zero to 12 places.
- **No rows**: a sum or a count over no rows is 0; an average, a minimum or a maximum over no rows is null.
- **Joins**: a field outside the base table is reached through `JoinsTo` statements, walked either way, the cardinality
  inverted when walked backwards. Joins are left joins: no row of the base table is dropped, and a row with no match
  groups under null. A join that repeats the base table's rows refuses a sum, count or average (`fan-out`).
- **One join, several statements**: `JoinsTo` statements with the same two tables and the same key pairs, in either
  direction, are one join; two cardinalities among them are refused `join-cardinality-unknown`. A join with no
  cardinality takes one from the unique key (`IdentifiedBy`) its key pairs are exactly: the object table's, many to one;
  the subject table's, one to many; both, one to one. A cardinality that says many on a side the key makes unique is
  refused `join-cardinality-unknown`. A join given only as text (`keys`, no `key_pairs`) is never a second path; when
  no other path exists it is refused `not-in-this-version`.
- **Several chains of joins** from the base table to one table: a hop repeats rows when its join, as walked, is one to
  many or many to many. A join with no cardinality and no unique key under its key pairs has a many side where that
  side's table has unique keys in the context and none of them is within the join's fields of that table. A hop onto
  that side repeats rows; the join's own cardinality stays unknown. A chain with a hop that repeats rows is not
  counted when another chain has none. One chain left is the path; each chain not counted is named in a finding,
  `join-chain-not-used`, with its joins and the unique keys read, and those keys are among the statements the step
  reads. Several chains left are refused `two-join-paths`, naming each chain's joins; a hop of unknown cardinality
  leaves its chain counted. When every chain repeats rows, all are counted.
- **Several tables**: each table's metrics are totalled over its own rows, grouped by the breakdown; a spine of every
  breakdown key with a row in any of them is joined to each, a null key matching a null key.
- **The date of a total**: the field its period and time breakdown are read on. It is found for the total's own base
  table, in this order: (1) its definition's `time_dimension`, which may be a field of a joined table; (2) the entry of
  the step's `time_dimension` that is one of the base table's dates; (3) the base table's one date, when it has exactly
  one and that date has a column. With none of these the step is refused `no-time-dimension`: the words give the number
  of the table's dates, and how many of them are concepts with no column. A step with no period and no time breakdown
  reads no date.
  - An entry of the step's `time_dimension` is a field, or a concept other than a metric; any other id is refused
    `no-field`. An entry belongs to a base table through a field of that table: a field of the table; or a concept the
    table marks as a date, or one implemented by a field of the table, by its column there. One concept implemented on
    two tables is each table's own column. A concept that belongs to a table and has no one column there is refused
    `no-field`.
  - An entry that belongs to a total's base table is the date that total is read on, or the step is refused
    `not-in-this-version`. It is refused as two time columns when the entry is another date of the table: the total's
    definition names another date, or the step names two dates of the table. It is refused by the entry's name when the
    table does not mark the entry as a date. A date the step names for a table is never left out for that table.
  - An entry that belongs to no base table of the step's totals is a finding, `time-dimension-not-used`, and the step
    compiles. So one metric of a step compiles alone, beside the dates the step names for its other metrics' tables.
  - A table has one date in each period of a step. The periods are the step's own, and each earlier period an
    earlier-period metric moves it back by. Two totals over one table in one period on two dates are refused
    `not-in-this-version` (two time columns), whichever rules gave the dates. A total of an earlier period is dated
    apart from the totals of the step's own period: where the two definitions name two dates of the table, each period
    is read on its own. A date the step names belongs to its table in every period.
  - The statements read. Under rule 1: the definition, and the `ImplementedBy` of a concept it names. Under rule 2: the
    `Contains` statements that mark the date on the table, and each `ImplementedBy` that gives the entry, or a concept
    so marked, its field. Under rule 3: only such an `ImplementedBy`; the `Contains` of a table's one date is not among
    the statements read, so a 2.0 or 2.1 step keeps its digest. An entry no total is read on adds no statement.
  - A compiler reports each total's date (`dates`): its metric, its table, the field, the rule that gave it
    (`definition`, `step` or `table`), under rules 2 and 3 the `Contains` statements that mark it (`marked_by`), the
    metrics of the step the total is computed for, and the offset of a total of an earlier period. It is outside the
    digest.
  - A time column is a date, a civil date-time or an instant in the engine's catalog. A number or a text marked as a
    date is refused `target-lacks-construct`, whichever rule found it.
  - A `time_dimension` that is not a list of ids is refused `not-in-this-version`, with one refusal.
- **Period**: `start` and `end` given as days, from the first day to the last, bound as parameters; a year or a month
  given on the ordinary calendar is its first or last day. `last` n grains, the current one included as far as it has
  gone, today among them, and `previous` n whole grains before the current one, are computed by the statement from
  today ("Calendars and today"). A week starts on the calendar's `week_start` (Monday or Sunday). The day of a civil
  date-time is as written; of an instant, in the calendar's `time_zone`, else the field's, else its table's. Each
  table's time column is read in its own zone. A named period, and a period with only a start or only an end, are
  refused `not-in-this-version`.
- **Filters**: a null passes no comparison but `is_null`. A filter given only as text is refused `not-in-this-version`.
  `equal`, `not_equal`, `more_than`, `at_least`, `less_than` and `at_most` take one value, `in` and `not_in` one or
  more, `is_null` and `is_not_null` none. A filter that gives more values than its comparator takes is refused
  `not-in-this-version`, wherever it is read: on a step, in a definition, in a rule's condition or in a segment.
- **Two fields compared** (`compare_to`, with `equal`, `not_equal`, `more_than`, `at_least`, `less_than` or `at_most`):
  two fields of one class, or two numbers, compare as they are; a date with a civil date-time compares with the
  date-time's day; a date with an instant, with the instant's day in its time zone (the field's, else its table's), else
  `no-time-zone`. Any other pair of classes, `values` and `compare_to` together, or another comparator, is refused
  `not-in-this-version`. The other field may be a concept, read through its `ImplementedBy`.
- **Comparisons with an earlier period**: an earlier-period metric is a `derived` `ComputedAs` with one input metric and
  one value with `value_role: offset`, its `value` a whole number from 1 to 100 and its `unit` `day`, `week`, `month`,
  `quarter` or `year`. Its `expression` is absent or the input's name; any other expression is refused
  `expression-not-sql`.
  - It is its input computed over the step's period moved back by the offset, at the step's time breakdown. Each table
    the input's totals are counted over gets a second totals CTE, `<table>_totals_<n>_<unit>_earlier`, and each total
    a second column, `<total>_<n>_<unit>_earlier`.
  - Its rows run from the step's first day moved back to the step's day after moved back, each keeping its day of the
    month. A first day the earlier month lacks becomes that month's last day (29 February a year back is 28 February);
    a day after it lacks becomes the first day of the next month.
  - Its time key is the truncated day moved forward by the offset, so an earlier row lands on the key of the row it
    compares with. Both CTEs join the spine of keys.
  - For a period the statement computes, it computes the earlier period's days the same way, from its own first day
    and day after.
  - Its totals carry the same definition filters, rules and `scope` as the step's own: the definitions in force on
    `asked_on` count both periods.
  - A key with no rows in the earlier period reads a sum or a count as 0, and a change divided by it is null.
  - A `last` period includes today as far as it has gone; its earlier period covers the same days moved
    back, not the whole earlier grain.
  - A change is a derived metric over the two, compiled as its expression is written: one that multiplies by 100 gives
    a percent. No unit is converted.
  - A `reporting_grain` on the earlier-period metric's definition, or on a definition above it in the step's metric,
    needs the step's time grain to be that grain or one it nests in (day in week; day in month in quarter in year), else
    `offset-grain-finer`. With none, the step's time grain is used. On any other definition `reporting_grain` changes
    nothing.
  - The offset is a whole number of the step's time grain (a day: days or weeks; a week: weeks; a month: months,
    quarters or years; a quarter: quarters or years; a year: years), else `offset-not-whole-grains`. With no time
    breakdown, each CTE is one row per breakdown key, and any unit is allowed.
  - A step with no `period` is refused `offset-needs-period`. Another `value_role` on a `ComputedAs`, an offset in
    another unit, an earlier-period metric over an earlier-period metric and an offset on a cumulative metric are
    refused `not-in-this-version`. So is an earlier period on a calendar a table implements by its days.
- **Order and limit**: nulls placed explicitly (last unless the step says first), text in byte order; a limit needs an
  order over every breakdown output.
- **Values** are bound as parameters, each typed by its field's class.
- **Names**: a part of a table's or column's name is written as the context writes it; one that is not a valid
  unquoted identifier (a character other than ASCII letters, digits and `_`, or a leading digit) is written quoted, its
  case kept.
- **Only a query** reaches an engine: one statement, holding nothing that writes. A statement the read guard rejects is
  refused `guard-refused`.

## Calendars and today

- **A calendar's tables**: a calendar is implemented (`ImplementedBy`, a whole table: no `expression`, no `filters`) by
  one or more tables. The one that marks its day field (`Contains`, `data_role: time_dimension`, `time_grain: day`)
  gives its grains: one field per grain (`data_role: dimension`, `time_grain` `year`, `quarter`, `month` or `week`),
  each the grain's whole number within its year, the year field required. A table that implements the calendar may
  mark one field `data_role: current_date` (BigContext Schema 1.7). A `data_role` and a `time_grain` are read as data.
  The `ImplementedBy` and `Contains` statements read are among the statements the step reads, and the tables and
  fields among those it reads.
- **Refused**: two fields for one grain, two day fields or two current-date fields, `two-calendar-fields`; a grain the
  step asks for that the table marks no field for, or no year field, `no-calendar-grain`; a day or current-date field
  that holds no date, a grain field that holds no whole number, grain fields on a table that marks no day field, a
  calendar's date marked at another grain than day, and a mark that is no field, `not-in-this-version`.
- **Today** is the current-date field's one value (its minimum where it equals its maximum, else null); with no such
  field, the data platform's current date in UTC, which each profile writes explicitly ("What each engine writes"). The
  statement reads it once. `asked_on` is the day the context is read on, not the day periods count from.
- **Whole grains**: a grain of a calendar table is whole when each of its days has a row the day before and a row the
  day after, each with a year. Whole grains are ranked by their first day. A year or a grain cut at the table's first
  or last filled day is not whole.
- **A period computed by the statement**:
  - On the ordinary calendar, or in days on any calendar: `last` and `previous` counted from today with the engine's
    date functions, as `periods.py` of the reference compiler counts them (a week from `week_start`; a day a month
    lacks becomes its last day).
  - On a calendar table's grains: `last` n runs from the first day of the n-th whole grain back, today's grain the
    first, to today; `previous` n is the n whole grains before today's grain. `start` and `end` written as a year
    (`2026`) or a month (`2026-03`) name the table's year, or its year and month number, from the first day of the
    start's grain to the last of the end's; written as days they are days. A start and an end in two forms are refused
    `not-in-this-version`.
  - **Covered**: on the ordinary calendar when today is known; on a calendar table when today falls in a whole grain
    and every grain the period names is whole. A period not covered has no first or last day: no row is counted, and
    the statement says it is not covered. It is never reported as zero rows of data.
- **A time breakdown by a calendar table's grain**: each day of a total's date joined to the whole grain it falls in;
  the row's key is the grain's first day. A day in no whole grain groups under null.
- **What the statement holds and returns**: a CTE `clock` (today); for a calendar table, `calendar_days` (one row a
  day, with whether both its neighbours are days with a year) and one CTE per grain read, `calendar_<grain>s` (one row
  a whole grain: year, number, first day, day after, rank); and `days`, one row: today, the first day and the day after,
  each earlier period's, and `covered`. Totals filter on `days`. The outputs are a CTE `result`; the final SELECT is
  `days` left-joined to it, so one row comes back when no row matches. After the outputs each row gives `today`,
  `first_day`, `last_day`, `covered`, then `first_day_<n>_<unit>_earlier` and `last_day_<n>_<unit>_earlier` for each
  earlier period, then `row_found`, false on the one row returned when no row matches. A compiler reports these
  columns' names in order (`period_columns`), outside the digest. No day is written into the statement: its text and
  digest do not change from day to day.
- **A step with no metrics** (from 2.3) compiles to its period's `days` alone: `today`, `first_day`, `last_day`,
  `covered` (for the most recently completed week of a calendar, `previous: 1`, `time_grain: week`). It needs a
  period, and gives no breakdown, time breakdown, filters, order, limit, output names or `time_dimension`; else it is
  refused `not-in-this-version`.
- **Refused in this version** (`not-in-this-version`): an earlier period on a calendar a table implements by its days;
  `day_start`; `year_start` or `week_pattern` on a calendar no table implements by its days; a period and a time
  breakdown in two calendars. An offset in another unit than day to year, a named period, and a period with only a
  start or only an end are refused as before.

## Rules on what a metric counts

- **A row rule** is a `Rule` in force with `modality: must_not` and the verb `count`, `include`, `select` or `use`, or `modality: must` and the verb `exclude`. It names the rows a total must not count.
- **Its rows are segments.** Each concept in the action's `objects` is a segment: the rows of the table its one
  `ImplementedBy` in force names (several: the one marked primary) where every one of that statement's `filters` holds.
  Two segments in `objects` mean a row in either one. A range is two filters of one segment, `at_least` and `at_most`,
  each with `compare_to` another column.
- **Its conditions**: each condition of `when`, `when_any` and `unless` is a field condition (`field`, `comparator`, and
  `values` or `compare_to`), a segment of one filter, or a condition whose `about` names one segment. A row is left out
  when it is in a segment of `objects` (when any is given), meets every condition of `when` and one of `when_any` (when
  any is given), and meets none of `unless`. A comparison with a null does not hold: a row whose segment filter meets a
  null is not in that segment.
- **The totals it binds**: a total under a metric the rule's `scope` or its action's `to` names, where that metric is the
  step's metric or one it is computed from (a ratio's numerator or denominator, a derived metric's inputs, and theirs).
  The total's table reaches each segment's table through many-to-one joins; a bound total that cannot is refused
  `filter-not-reachable`, naming the rule, the total and the table.
- **Applied**: one more condition on each total it binds, `NOT (<the rows it leaves out>)`, each comparison written
  `COALESCE(<comparison>, FALSE)`. The joins its filters need are left joins in that table's totals CTE.
- **Refused `rule-undecidable`**: a segment with no `ImplementedBy`, implemented with no filters, with an `expression`, or
  on something other than a table; a filter or a condition given only as a description; a rule with neither segments
  nor conditions. No part of a rule is applied without the rest.
- **A metric in `objects`** is a finding, `rule-not-applied`: the definition in force says which metrics it combines. When
  the named metric is one the step's own definitions combine, the step is refused `rule-undecidable`, naming both
  statements.
- **A table or a field in `objects`**: a step that reads it is refused under `must_not` with
  `include`, `join`, `select` or `use` (`replaced-table` with no condition, `needs-approval` when its `unless` names
  an approval state, else `rule-undecidable`), and under `must approve` until an approval step approves the step
  first. A rule whose `scope` names metrics binds only a step computing one of them. Under `must_not` with `join`, the
  rule binds only a step that joins what it names: one that reads two or more of the tables among its `objects` (a field
  stands for its table), or, when they name one table or something in no table, any two tables. A step that reads one
  of them and does not join them is a finding, `rule-holds`.
- **What a step reads**: a table its statement names; a field its statement names: in a total's expression, in a
  filter of that total's definition or of a rule applied to it, as that total's time column, in the breakdown, in a
  filter of the step, or as a join's key. A field is its column: the engine's catalog entry for its table's and its
  own name, so two fields of one column are read together, and a field of the same name on another table is not.
- **A rule about fields that holds**: a rule that binds the step, with one of those verbs (the action's `verb`, of
  BigContext Schema's closed list; `specific_verb` is never read), whose `objects` are all fields the context places
  in a table. Under `must_not` it holds when the step reads none of them. Under `must` it holds when the step reads
  every one for each metric of the step that its `scope` or its action's `to` names (in one of that metric's totals,
  the breakdown or a filter of the step), or anywhere when they name nothing; a join's key alone is not a use. A
  `must` rule limited to something that is not a metric, or whose action carries more than `verb`, `objects`, `to`,
  `detail` and `specific_verb`, never holds. A rule that holds is a finding, `rule-holds`, and is among the
  statements read. A `must` rule naming a metric of the step that does not hold is a finding, `rule-not-applied`.
- **Any other rule** whose action names the step's metrics, tables or fields (`label`, `aggregate`, `tell` ...) is a
  finding, `rule-not-applied`, reported with the compiled statement for the runner to apply.
- **A definition limited to another metric** (a `ComputedAs` whose `scope` names a metric) counts only that metric's
  rows: each of its totals takes the filters and row rules the named metric's own totals over the same table carry, or,
  over a table the named metric does not count, the rules bound to it. Such a total is kept apart from an unscoped use of
  the same input. A named metric that counts one table in two ways is refused `not-in-this-version`; one with no
  definition, `no-definition`.
- **A ratio or a derived metric** whose totals over one table are limited to different rows is refused
  `inputs-count-different-rows`. Two totals are limited to the same rows when they are limited to the same metrics,
  whichever statement names each, and their row rules leave the same rows out: the same segments and conditions,
  whichever statements they stand in. So a rule on each input that leaves out the same segment is one limit. A segment
  among a rule's `objects` and the same condition under `when` are two conditions. The values of `in` and `not_in` are
  compared as a set, and the values of every other comparator in the order written.

## What each engine writes

Each profile's text for what means different things on different engines, over a date `d`, a civil date-time `c` and
a sum's argument `x` (a float). Values are parameters, written as each driver takes them.

| Profile | Day of `c` | Week from Monday | Week from Sunday | Exact sum | Add n grains to a first day | Parameter |
|---|---|---|---|---|---|---|
| `postgres/1` | `CAST(c AS DATE)` | `CAST(date_trunc('week', d) AS DATE)` | `CAST(d - CAST(EXTRACT(DOW FROM d) AS INTEGER) AS DATE)` | `SUM(CAST(x AS numeric(38,12)))` | `CAST(d + INTERVAL '1 year' AS DATE)` | `%(p0)s` |
| `duckdb/1` | `CAST(c AS DATE)` | `CAST(date_trunc('week', d) AS DATE)` | `CAST(d - CAST(dayofweek(d) AS INTEGER) AS DATE)` | `SUM(CAST(x AS DECIMAL(38,12)))` | `CAST(d + INTERVAL 1 YEAR AS DATE)` | `$p0` |
| `bigquery/1` | `DATE(c)` | `DATE_TRUNC(d, ISOWEEK)` | `DATE_TRUNC(d, WEEK)` | `SUM(ROUND(CAST(x AS BIGNUMERIC), 12))` | `DATE_ADD(d, INTERVAL 1 YEAR)` | `@p0` |
| `snowflake/1` | `TO_DATE(c)` | `DATEADD(day, -(DAYOFWEEKISO(d) - 1), d)` | `DATEADD(day, -MOD(DAYOFWEEKISO(d), 7), d)` | `SUM(CAST(x AS NUMBER(38,12)))` | `DATEADD(year, 1, d)` | `:1` |
| `databricks/1` | `CAST(c AS DATE)` | `CAST(DATE_TRUNC('WEEK', d) AS DATE)` | `DATE_SUB(d, DAYOFWEEK(d) - 1)` | `SUM(CAST(x AS DECIMAL(38,12)))` | `ADD_MONTHS(d, 12)` | `:p0` |

Adding grains is shown for one year and applied only to a truncated first day. PostgreSQL writes a quarter as 3
months (`CAST(d + INTERVAL '3 month' AS DATE)`). Databricks writes `ADD_MONTHS(d, 3)` for a quarter,
`ADD_MONTHS(d, 1)` for a month, `DATE_ADD(d, 7)` for a week and `DATE_ADD(d, 1)` for a day.

Today, the data platform's current date in UTC, and a day moved back 3 months, a day the month lacks becoming its
last day:

| Profile | Today | A day 3 months back |
|---|---|---|
| `postgres/1` | `CAST((CURRENT_TIMESTAMP AT TIME ZONE 'UTC') AS DATE)` | `CAST(d - INTERVAL '3 month' AS DATE)` |
| `duckdb/1` | `CAST(timezone('UTC', current_timestamp) AS DATE)` | `CAST(d - INTERVAL 3 MONTH AS DATE)` |
| `bigquery/1` | `CURRENT_DATE('UTC')` | `DATE_SUB(d, INTERVAL 3 MONTH)` |
| `snowflake/1` | `TO_DATE(CONVERT_TIMEZONE('UTC', CURRENT_TIMESTAMP()))` | `DATEADD(month, -3, d)` |
| `databricks/1` | `DATE_FROM_UNIX_DATE(CAST(UNIX_SECONDS(CURRENT_TIMESTAMP()) DIV 86400 AS INT))` | `ADD_MONTHS(d, -3)` |

Databricks refuses the day of an instant (its forms depend on the session's time zone), and its profile is not yet
run on the engine.

## Tool and API steps

- A tool step compiles to an MCP `tools/call` request for its server (the step's `server`, else the system its tool is
  part of). Its arguments are checked against the tool's `inputSchema` from a `tools/list` reply, and an argument the
  schema does not name is refused, whatever `additionalProperties` says.
- An API step compiles to an HTTP request from the OpenAPI 3.0 or 3.1 operation whose `operationId` is its tool's name:
  the server URL (the one listed, or the one the step's server names by `web_address`) with its variables, the path
  with its parameters, query and header parameters by their `in`, the JSON body from an argument named `body`, each
  value checked against its schema; the security scheme by name only.
- An argument may be an earlier query or draft step's output, `{"$from": {"step": ..., "output": ...}}`: one value
  when the query step has no breakdown and no time breakdown, or a row limit of 1, else an array; a draft output is a
  string. A count is an integer, a sum or an average a decimal (sent as a JSON number), a ratio a float.
- The digest covers the target, the server and what is sent, never the JSON-RPC id.

## Refusal codes, in rank order

A step reports its refusals in this order; a conforming compiler reports the same first code.

| Code | Words |
|---|---|
| `no-definition` | {metric} has no definition in force. |
| `two-definitions` | {metric} has {count} definitions in force and none is marked canonical. |
| `no-aggregation` | {statement} does not say how {metric} adds up (sum, count, average...). |
| `no-base` | {statement} does not say which table {metric} is counted over. |
| `expression-not-sql` | {statement}'s expression for {metric} is not one SQL expression over columns: {why} |
| `not-in-this-version` | {what} is not compiled by Open Pragmatic Representation 2.3. |
| `no-field` | {name} names no field the context places in a table{where}. |
| `no-data-type` | the engine's catalog has no column for {field}. |
| `type-mismatch` | the context says {field} is {declared}; the engine's catalog says {actual}. |
| `no-time-dimension` | {statement} does not say which date counts {metric}, and {table} has {count} time columns{without}. |
| `offset-needs-period` | {metric} compares with an earlier period, and the step has no period to move back. |
| `offset-grain-finer` | {statement} reports {metric} by {reporting_grain}, and the step asks by {grain}. |
| `offset-not-whole-grains` | {statement} moves back {n} {unit}, which is not a whole number of {grain}s. |
| `join-cardinality-unknown` | the join {statement} between {left} and {right} does not say how many rows match on each side. |
| `fan-out` | reaching {table} from {base} repeats {base}'s rows, so {fn} would count them more than once. |
| `two-join-paths` | {count} chains of joins reach {table} from {base}: {chains}; the context does not say which one counts. |
| `breakdown-not-reachable` | the breakdown {field} cannot be reached from {base}. |
| `filter-not-reachable` | the filter on {field} cannot be reached from {base}. |
| `no-week-start` | a week is asked for and {calendar} has no week_start in force. |
| `two-calendars` | the definition counts in {first} and the step in {second}. |
| `no-calendar-grain` | {calendar} is implemented by {table}, which marks no field for its {grain}. |
| `two-calendar-fields` | {table} marks {count} fields as the {what} of {calendar} ({fields}); the context does not say which one counts. |
| `no-time-zone` | {field} holds instants and no time zone is given for its days. |
| `limit-needs-total-order` | a row limit needs an order over every breakdown output ({missing} is not ordered). |
| `replaced-table` | {table} is replaced by {statement}. |
| `rule-undecidable` | {statement} limits {what} under a condition this version cannot decide. |
| `inputs-count-different-rows` | {metric}'s {a} and {b} count different rows of {table}: {rule} binds one and not the other. |
| `needs-approval` | {statement} requires an approval{who} before {table} is read, and no approval step approves this step first. |
| `two-systems` | the step reads tables of two systems: {systems}. |
| `no-target` | no engine is named for {system}. |
| `target-lacks-construct` | {engine} cannot write {what}. |
| `guard-refused` | the statement written for {target} did not pass the read guard ({why}); nothing was run. |
| `no-tool-description` | no description of the tool {tool} was given. |
| `arguments-invalid` | {why} |
| `no-operation` | no operation {operation} in the description given. |
| `no-server` | {why} |
