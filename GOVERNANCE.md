# Governance

Open Pragmatic Representation is an open specification under the Apache License 2.0. This page says who decides what
changes in it, and how.

## Maintainers

The maintainers review proposals, decide what changes and publish versions. Big Context & Company appoints them and holds
the name "Open Pragmatic Representation" and the address `https://w3id.org/open-pragmatic-representation` for everyone who
uses the specification. The maintainers today:

- Joji John, Big Context & Company (GitHub: [@joji-bigcontext](https://github.com/joji-bigcontext))

As other organizations come to depend on the specification, people from them who contribute regularly are invited to
become maintainers.

## How a change is made

1. **Propose it.** Open an issue with a real request and plan, what it should become, and why the specification falls
   short today. Errors in the specification are reported as ordinary issues.
2. **Discuss it in public.** Changes are discussed in the issue. A proposal that would need a major version stays open for
   comment for at least 30 days.
3. **Make the change.** A pull request changes the schema (`spec/open_pragmatic.yaml`), the guide, `compile.md`, the
   examples and the conformance cases together, so they never disagree.
4. **Decide.** The maintainers decide, aiming for agreement among those who took part, and record the decision and its
   reason in the issue.

## Versions

Versions follow semantic versioning: a patch fixes text or cases without changing what conforms; a minor version adds what
a conforming document may say or a compiler may compile, and what conformed still conforms; a major version changes what
conforms, and is announced at least 90 days before it is published, with a note on how to move plans to it. Each published
version is a tagged release of this repository, and its files stay available at that tag. A version names the BigContext
Schema version it imports.
