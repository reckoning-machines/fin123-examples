# How fin123 Works

fin123 treats financial models as software artifacts. A model is defined
declaratively, built deterministically, and verified cryptographically.

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   workbook.yaml                                              │
│   (params, tables, formulas, assertions)                     │
│                                                              │
│          │                                                   │
│          │  fin123 build                                      │
│          ▼                                                   │
│                                                              │
│   Build Outputs                                              │
│   (scalars.json + tables as parquet)                         │
│                                                              │
│          │                                                   │
│          │  fin123 worksheet compile                          │
│          ▼                                                   │
│                                                              │
│   Compiled Worksheet Artifact                                │
│   (immutable JSON with provenance)                           │
│                                                              │
│          │                                                   │
│          ▼                                                   │
│                                                              │
│   Runtime / Viewer / Application                             │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## Spreadsheet Authoring

A fin123 workbook is a YAML file declaring:

- **Parameters** — named inputs with defaults, overridable at build time
- **Tables** — source data from local CSV or Parquet files
- **Plans** — table derivation chains (filter, sort, join, group, add column) composed as Polars LazyFrame transformations
- **Outputs** — scalar values computed via formulas with topological dependency resolution
- **Sheets** — optional spreadsheet grids with Excel-like cell formulas, cross-sheet references, and named ranges
- **Assertions** — build-time checks (severity `error` fails the build, `warn` allows it)
- **Scenarios** — named parameter overlays

## Deterministic Builds

`fin123 build` evaluates a committed workbook and produces an immutable run:

```
1. Load workbook.yaml (from committed snapshot)
2. Resolve parameters (defaults → scenario → CLI overrides)
3. Hash input files
4. Evaluate table graph (Polars LazyFrame → collect)
5. Evaluate scalar graph (topological order)
6. Check assertions
7. Persist:
   runs/<timestamp>_run_<n>/
   ├── run_meta.json   (hashes, params, engine version)
   └── outputs/
       ├── scalars.json
       └── <table>.parquet
```

Determinism guarantees: pure functions, `maintain_order=True` on group-by,
deterministic secondary sort, offline execution (no network), hash-stable
JSON serialization.

`fin123 verify <run_id>` recomputes all hashes and detects any post-build
tampering.

## Worksheet Views

Worksheets are deterministic projections of build output tables into
structured artifacts. They replace the pattern of reimplementing
spreadsheet logic in application code.

A worksheet spec (YAML) defines:
- **Source columns** from the build output table
- **Derived columns** with row-local expressions (restricted function set)
- **Display formats** (currency, percent, decimal, date)
- **Flags** with severity and message (boolean expressions per row)
- **Header groups** for column organization
- **Sort order** applied at compile time

Allowed functions in expressions: `IF`, `IFERROR`, `ISERROR`, `AND`,
`OR`, `NOT`, `SUM`, `AVERAGE`, `MIN`, `MAX`, `ABS`, `ROUND`, `DATE`,
`YEAR`, `MONTH`, `DAY`, `EOMONTH`. Cross-row references are rejected
by design.

## Compiled Artifacts

`fin123 worksheet compile` produces an immutable JSON artifact containing:

- All rows with source and derived values
- Flag annotations per row
- Column metadata (types, labels, formats)
- Provenance (source table, spec name, column lineage, fin123 version)
- Deterministic content hash

The artifact is what applications render. The application does not
reimplement the calculations — it embeds the compiled result.

## Hosted Delivery (fin123-pod)

fin123-pod extends core with team and enterprise capabilities:

```
┌────────────────────────────────────────────────────────┐
│  fin123-pod (proprietary, requires license)            │
│                                                        │
│  ┌─────────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ SQL Sync    │  │ Registry │  │ Headless Runner  │  │
│  │ + Bloomberg │  │ (Postgres)│  │ (FastAPI)        │  │
│  └─────────────┘  └──────────┘  └──────────────────┘  │
│                                                        │
│  ┌─────────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ Plugins     │  │ Workflows│  │ Hosted Worksheet │  │
│  │             │  │ (v1 steps)│  │ Delivery API    │  │
│  └─────────────┘  └──────────┘  └──────────────────┘  │
│                                                        │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Worksheet Lifecycle Governance                  │   │
│  │ draft → approved → released → archived          │   │
│  └─────────────────────────────────────────────────┘   │
│                                                        │
└────────────────────────┬───────────────────────────────┘
                         │ depends on
                         ▼
┌────────────────────────────────────────────────────────┐
│  fin123-core (open source, Apache-2.0)                 │
│                                                        │
│  Workbook engine, formula parser, versioning,          │
│  worksheet runtime, local UI, CLI                      │
│                                                        │
└────────────────────────────────────────────────────────┘
```

Pod adds: SQL sync, Bloomberg connector, Postgres registry, headless
runner, workflow engine, release management, worksheet lifecycle
governance, and hosted worksheet delivery with ETag caching.

The core engine works fully standalone.

## Three Products

| Product | Description | Repo |
|---------|-------------|------|
| Standalone spreadsheet runtime | Finance-grade modeling engine, no server required | fin123-core |
| Embeddable worksheet runtime | Compile model outputs into artifacts applications render | fin123-core |
| Hosted worksheet platform | Publish, govern, and serve artifacts from a central system | fin123-pod |
