<!-- serves: F-060 — Write a plan in Open Pragmatic Representation, an open standard that compiles to SQL, tool calls and API calls -->
# Compiling a query step

Open Pragmatic Representation 2.0. A compiler turns a query step into one SQL statement for one engine, from the plan's
context and the engine's catalog, or refuses it with a code from the list below. It chooses nothing the context leaves
open.

## What the compiler reads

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
| `ComputedAs` | `aggregation`, `base`, `calendar`, `denominator`, `dialect`, `expression`, `filters`, `inputs`, `metric_type`, `numerator`, `subject`, `time_dimension` |
| `JoinsTo` | `cardinality`, `join_type`, `key_pairs`, `object`, `role`, `subject` |
| `ImplementedBy` | `expression`, `object`, `primary`, `subject` |
| a condition (a filter) | `about`, `comparator`, `description`, `field`, `values` |
| a value | `datatype`, `value` |
| a key pair | `from_field`, `to_field` |

Tolerated on every statement: `answers`, `as_of`, `because`, `certainty`, `currently`, `decided_by`, `decided_in`, `decided_on`, `decision_status`, `disputed_by`, `endorsed_by`, `evidence`, `extensions`, `held_by`, `id`, `importance`, `informed`, `label`, `note`, `predicate`, `proposed_by`, `ratified_by`, `ratified_in`, `ratified_on`, `recorded_on`, `so_that`, `stated_by`, `supersedes`, `valid_from`, `valid_to`.

On a calendar, `week_start`, `time_zone` are read; `year_start`, `week_pattern` and `day_start` are refused.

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
- **Several tables**: each table's metrics are totalled over its own rows, grouped by the breakdown; a spine of every
  breakdown key with a row in any of them is joined to each, a null key matching a null key.
- **Period**: `start` and `end`, from the first day to the last; `last` n grains, the current one included as far as it
  has gone, the request's day among them; `previous` n whole grains before the current one. A week starts on the
  calendar's `week_start` (Monday or Sunday). The day of a civil date-time is as written; of an instant, in the
  calendar's `time_zone`, else the field's, else its table's.
- **Filters**: a null passes no comparison but `is_null`.
- **Order and limit**: nulls placed explicitly (last unless the step says first), text in byte order; a limit needs an
  order over every breakdown output.
- **Values** are bound as parameters, each typed by its field's class.
- **Only a query** reaches an engine: one statement, holding nothing that writes.

## What each engine writes

Each profile's text for what means different things on different engines, over a date `d`, a civil date-time `c` and
a sum's argument `x` (a float). Values are parameters, written as each driver takes them.

| Profile | Day of `c` | Week from Monday | Week from Sunday | Exact sum | Parameter |
|---|---|---|---|---|---|
| `postgres/1` | `CAST(c AS DATE)` | `CAST(date_trunc('week', d) AS DATE)` | `CAST(d - CAST(EXTRACT(DOW FROM d) AS INTEGER) AS DATE)` | `SUM(CAST(x AS numeric(38,12)))` | `%(p0)s` |
| `duckdb/1` | `CAST(c AS DATE)` | `CAST(date_trunc('week', d) AS DATE)` | `CAST(d - CAST(dayofweek(d) AS INTEGER) AS DATE)` | `SUM(CAST(x AS DECIMAL(38,12)))` | `$p0` |
| `bigquery/1` | `DATE(c)` | `DATE_TRUNC(d, ISOWEEK)` | `DATE_TRUNC(d, WEEK)` | `SUM(ROUND(CAST(x AS BIGNUMERIC), 12))` | `@p0` |
| `snowflake/1` | `TO_DATE(c)` | `DATEADD(day, -(DAYOFWEEKISO(d) - 1), d)` | `DATEADD(day, -MOD(DAYOFWEEKISO(d), 7), d)` | `SUM(CAST(x AS NUMBER(38,12)))` | `:1` |
| `databricks/1` | `CAST(c AS DATE)` | `CAST(DATE_TRUNC('WEEK', d) AS DATE)` | `DATE_SUB(d, DAYOFWEEK(d) - 1)` | `SUM(CAST(x AS DECIMAL(38,12)))` | `:p0` |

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
| `not-in-this-version` | {what} is not compiled by Open Pragmatic Representation 2.0. |
| `no-field` | {name} names no field the context places in a table{where}. |
| `no-data-type` | the engine's catalog has no column for {field}. |
| `type-mismatch` | the context says {field} is {declared}; the engine's catalog says {actual}. |
| `no-time-dimension` | {statement} does not say which date counts {metric}, and {table} has {count} time columns. |
| `join-cardinality-unknown` | the join {statement} between {left} and {right} does not say how many rows match on each side. |
| `fan-out` | reaching {table} from {base} repeats {base}'s rows, so {fn} would count them more than once. |
| `two-join-paths` | {count} chains of joins reach {table} from {base}; the context does not say which one counts. |
| `breakdown-not-reachable` | the breakdown {field} cannot be reached from {base}. |
| `filter-not-reachable` | the filter on {field} cannot be reached from {base}. |
| `no-week-start` | a week is asked for and {calendar} has no week_start in force. |
| `two-calendars` | the definition counts in {first} and the step in {second}. |
| `no-time-zone` | {field} holds instants and no time zone is given for its days. |
| `limit-needs-total-order` | a row limit needs an order over every breakdown output ({missing} is not ordered). |
| `replaced-table` | {table} is replaced by {statement}. |
| `rule-undecidable` | {statement} limits {table} under a condition this version cannot decide. |
| `needs-approval` | {statement} requires an approval{who} before {table} is read, and no approval step approves this step first. |
| `two-systems` | the step reads tables of two systems: {systems}. |
| `no-target` | no engine is named for {system}. |
| `target-lacks-construct` | {engine} cannot write {what}. |
| `no-tool-description` | no description of the tool {tool} was given. |
| `arguments-invalid` | {why} |
| `no-operation` | no operation {operation} in the description given. |
| `no-server` | {why} |
