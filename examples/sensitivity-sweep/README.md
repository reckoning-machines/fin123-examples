# Sensitivity Sweep

Batch model execution across a parameter matrix to compare scenario
outputs deterministically.

> **Status:** Documentation only. Runnable `workbook.yaml`, input data,
> and parameter CSV to be added.

## What This Demonstrates

- **Batch builds** — `fin123 batch build` runs a model once per row in a parameter CSV
- **Explicit parameter matrix** — each build receives different assumptions
- **Deterministic comparison** — every build is immutable, verified, and diffable
- **Headless execution** — no UI, no manual intervention

## Inputs

The sweep uses the same DCF model as `dcf-valuation`, executed across
a 9-scenario parameter matrix:

| scenario | revenue_growth | margin | discount_rate |
|----------|---------------|--------|---------------|
| base | 0.08 | 0.25 | 0.10 |
| high_growth | 0.15 | 0.25 | 0.10 |
| low_growth | 0.03 | 0.25 | 0.10 |
| high_margin | 0.08 | 0.35 | 0.10 |
| low_margin | 0.08 | 0.15 | 0.10 |
| low_discount | 0.08 | 0.25 | 0.06 |
| high_discount | 0.08 | 0.25 | 0.14 |
| optimistic | 0.15 | 0.35 | 0.06 |
| pessimistic | 0.03 | 0.15 | 0.14 |

Each row produces one independent, immutable build.

## Expected Outputs

Each build produces:

- `scalars.json` — `revenue_y1`..`revenue_y5`, `fcf_y1`..`fcf_y5`, `enterprise_value`
- `run_meta.json` — parameter hash, workbook spec hash, input file hashes

The 9 builds form a comparable result set. `fin123 diff run` shows
parameter and scalar differences between any two scenarios.

Optimistic vs pessimistic enterprise values will differ substantially,
with the full parameter and output chain auditable for both.

## Why This Matters in fin123

In a spreadsheet, sensitivity analysis means manually changing inputs
and recording outputs. Intermediate states are overwritten. Results
cannot be independently verified.

In fin123, the model is committed once. Each parameter set produces
an independent, immutable build. Each build can be verified and diffed.
The entire chain from input to output is recorded and hashable.

## Files

| File | Description |
|------|-------------|
| `README.md` | This file |
| `model_description.md` | Parameter design, batch execution mechanics, output comparison |
