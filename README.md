# fin123-examples

Example projects for [fin123-core](https://github.com/reckoning-machines/fin123-core), the deterministic financial modeling engine.

Each example documents a finance use case and the fin123 concepts it
exercises. Examples are structured as documentation-first project
scaffolds, intended to expand into fully runnable fin123 projects.

## Repo Status

This is a documentation-first example scaffold. Each example describes
a real fin123 use case with model logic, inputs, and expected outputs
grounded in actual fin123-core capabilities. Runnable workbook files
(`workbook.yaml`, input data) will be added incrementally.

## How fin123 Works

fin123 separates three things that spreadsheets collapse into one:

- **Spreadsheet** = model authoring. A YAML workbook with explicit
  parameters, formulas, table plans, and assertions. This is where the
  financial logic lives.

- **Worksheet** = structured view of model output. A declarative spec
  that projects build results into derived columns, display formats,
  sorts, and flags. This is what analysts define.

- **Compiled worksheet artifact** = what applications consume. An
  immutable JSON file with full provenance and a deterministic content
  hash. This is what gets embedded, served, or verified.

```
Spreadsheet (workbook.yaml)
        │
        │  fin123 build
        ▼
Build Outputs (scalars + tables)
        │
        │  fin123 worksheet compile
        ▼
Compiled Worksheet Artifact (immutable JSON)
        │
        ▼
Application / Viewer / API
```

See [architecture/how_fin123_works.md](architecture/how_fin123_works.md)
for a deeper explanation.

## Examples

| Example | Concept | Description |
|---------|---------|-------------|
| [dcf-valuation](examples/dcf-valuation/) | Scalar DAG + formulas | DCF model with NPV, parameter-driven assumptions, and scenarios |
| [earnings-review](examples/earnings-review/) | Worksheet runtime | Quarterly results view with derived metrics, formatting, and flags |
| [sensitivity-sweep](examples/sensitivity-sweep/) | Batch builds | Parameter matrix sweep with deterministic, comparable outputs |

See [examples/README.md](examples/README.md) for a compact index.

## Start Here

Recommended reading order:

1. **[dcf-valuation](examples/dcf-valuation/)** — core lifecycle:
   parameters, scalar formulas, NPV, assertions, scenarios
2. **[earnings-review](examples/earnings-review/)** — worksheet runtime:
   compiled artifacts with derived columns and flags
3. **[sensitivity-sweep](examples/sensitivity-sweep/)** — batch execution:
   parameter matrix, deterministic comparison

## Related

- [fin123-core](https://github.com/reckoning-machines/fin123-core) — Open-source engine (Apache-2.0)
- [fin123-pod](https://github.com/reckoning-machines/fin123-pod) — Enterprise layer: registry, runner, hosted delivery (private, requires license)
- [fin123.dev](https://fin123.dev) — Product overview

## License

Apache-2.0
