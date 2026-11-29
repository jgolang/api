# Documentation

`docs/` holds this repo's stable documentation: the decisions (ADRs) in [adr/](adr/), the guides ([migration-v1.md](migration-v1.md), [openapi.md](openapi.md), [tracing.md](tracing.md), [legacy.md](legacy.md)) and the inherited rules in [agents/](agents/project.md). Usage lives in the [README](../README.md) and contributing in [CONTRIBUTING.md](../CONTRIBUTING.md); the API reference is the package documentation on pkg.go.dev, generated from [doc.go](../doc.go) and the doc comments.

A change is not done until the documentation it affects is updated (I6). The index below maps code paths to their documents: before opening a PR, run `mise run docs-update -- api` from the workbench, update what it lists in the same PR, and add a row (and its document) the first time a change touches an area no row covers.

## Documentation index

One row per documented area. Code paths are globs from the repo root, each in backticks and separated by commas (`**` any depth, `*` within one folder); documents and the contract are links relative to this folder.

| Area | Code paths | Documents | Contract |
|---|---|---|---|
| `instance` | `*.go` | [README.md](../README.md), [migration-v1.md](migration-v1.md), [adr/0001-v1-instance-api.md](adr/0001-v1-instance-api.md), [adr/0003-process-request-writes-through.md](adr/0003-process-request-writes-through.md) | |
| `doc-options` | `doc_*.go`, `example_doc_options_test.go`, `example_documented_route_test.go` | [openapi.md](openapi.md), [adr/0004-instance-doc-options.md](adr/0004-instance-doc-options.md), [adr/0007-component-responses-from-route-options.md](adr/0007-component-responses-from-route-options.md) | |
| `trace` | `trace.go`, `trace_test.go` | [tracing.md](tracing.md) | |
| `core` | `core/**` | [README.md](../README.md), [migration-v1.md](migration-v1.md) | |
| `envelope` | `envelope/**` | [legacy.md](legacy.md), [README.md](../README.md) | |
| `openapi` | `doc/**` | [openapi.md](openapi.md), [adr/0005-schema-constraint-tags.md](adr/0005-schema-constraint-tags.md), [adr/0008-servers-set-on-docs.md](adr/0008-servers-set-on-docs.md), [adr/0009-ref-siblings-as-allof.md](adr/0009-ref-siblings-as-allof.md) | |
| `stdadapter` | `stdadapter/**` | [README.md](../README.md), [adr/0002-stdadapter-servemux.md](adr/0002-stdadapter-servemux.md) | |
| `contract-tests` | `contracttest/**` | [adr/0006-contract-tests-in-a-nested-module.md](adr/0006-contract-tests-in-a-nested-module.md) | |
