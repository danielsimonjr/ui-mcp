# Documentation index

Active documents:

| Document | Answers |
|---|---|
| [SPEC.md](SPEC.md) | Design intent: purpose, tool contract, catalog, safety invariants, testing strategy, risks |
| [architecture/OVERVIEW.md](architecture/OVERVIEW.md) | What this is, what it does, how it is laid out |
| [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md) | Why it is built this way — principles and decisions |
| [architecture/COMPONENTS.md](architecture/COMPONENTS.md) | Each module, with real signatures |
| [architecture/DATAFLOW.md](architecture/DATAFLOW.md) | How a `ui_render` call travels end to end |
| [architecture/API.md](architecture/API.md) | The MCP tool surface and the tree format |
| [architecture/FILE_INVENTORY.md](architecture/FILE_INVENTORY.md) | Every file, its project and its disposition |
| [architecture/TEST_COVERAGE.md](architecture/TEST_COVERAGE.md) | What is tested, and the gaps that matter |
| [architecture/DEPENDENCY_GRAPH.md](architecture/DEPENDENCY_GRAPH.md) | Who depends on whom |
| [architecture/unused-analysis.md](architecture/unused-analysis.md) | Exports with no external user |
| [architecture/duplicate-symbols.md](architecture/duplicate-symbols.md) | Names defined more than once |

At the repository root: `README.md` (build, publish, install), `todo.md` (open work),
`CHANGELOG.md` (release history). The desktop probe lives in [`tools/`](../tools/README.md).

The architecture set is generated from a parse of the code. Re-check it with:

```powershell
repo-tools check . --docs=docs/architecture
```

## Archive

Completed plans move to [`archive/`](archive/) with a one-line archive note at the top.
Nothing has been archived as of 2026-12-28: `SPEC.md` and `todo.md` both hold open items.
