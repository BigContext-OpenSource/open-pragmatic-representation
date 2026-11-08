# Changelog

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
