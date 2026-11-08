<!-- serves: F-060 — Write a plan in Open Pragmatic Representation, an open standard that compiles to SQL, tool calls and API calls -->
# Conformance

Open Pragmatic Representation 2.0. What a document, a checker and a compiler do to conform, and the cases in `tests/` that
show it. A conforming implementation passes every case; how it writes SQL or orders its own output is its own.

## A conforming document

- It validates against `generated/open_pragmatic.schema.json`.
- Its context, the document without its plan parts, is a BigContext Schema 1.3 document BigContext Schema's checker
  accepts.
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
  Python from those files, never by an engine. Rows compare by class: integers and decimals exactly (a decimal at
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
| `tests/check-cases/` | 5 accepted plans (the three examples, a question still open, an action behind an approval); one broken plan per rule O1 to O14 |
| `tests/cases/` | 12 query steps on the shop: breakdowns through joins, Sunday weeks of a date and of a date-time, a ratio, an exact average, two tables on one breakdown, the last 7 days, a top 3, an `in` filter, a date one join away, and a refusal (`fan-out`) |
| `tests/call-cases/` | a tool call, an API request, an API argument refused, a tool call taking an earlier step's rows |

`opr run-cases tests --engine duckdb --data tests/data`, from the `opr-compiler` package, runs them all.
