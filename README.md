<!-- serves: F-060 — Write a plan in Open Pragmatic Representation, an open standard that compiles to SQL, tool calls and API calls -->
# Open Pragmatic Representation

An open standard for one request and the plan that fulfils it: what must be true when it is done, the context each step
relies on, and steps a compiler turns into SQL, MCP tool calls and HTTP requests.

Status: version 2.3.0; Databricks' text is written and parsed, and not yet run on the engine (see `CHANGELOG.md`).
Licence: Apache 2.0.

A plan document is a [BigContext Schema](https://w3id.org/bigcontext-schema) document with a plan's own parts. Its
things, concepts and statements are the context the plan relies on, copied unchanged. The planner adds its own questions,
and decides nothing about the business.

| Path | What |
|---|---|
| `spec/open_pragmatic.yaml` | the LinkML schema, importing BigContext Schema 1.8.0 |
| `spec/vendor/bigcontext-schema/` | BigContext Schema 1.8.0, the version imported |
| `spec/importmap.json` | where the import resolves |
| `spec/generated/open_pragmatic.schema.json` | the JSON Schema generated from the LinkML schema |
| `spec/guide.md` | how to write each part of a plan, and the rules a checker applies |
| `spec/examples/` | three plans for an online shop |
| `spec/compile.md` | how a query step compiles: what is read, what each engine writes, every refusal code |
| `spec/conformance.md`, `spec/tests/` | what conforms, and the cases that show it: check cases, query cases on a generic shop with rows counted in Python, call cases |

Check a plan, and compile its query steps, with the `opr` command of
[opr-compiler](https://github.com/BigContext-OpenSource/opr-compiler):
`opr check plan.yaml`, `opr compile plan.yaml --target postgres --catalog catalog.json` (query steps for PostgreSQL,
DuckDB, BigQuery, Snowflake and Databricks; tool steps with `--tools <server>=<tools/list reply>`; API steps with
`--openapi <server>=<OpenAPI description>`).

How changes are decided: `GOVERNANCE.md`. How to contribute: `CONTRIBUTING.md`. Contact: opensource@bigcontext.com.
