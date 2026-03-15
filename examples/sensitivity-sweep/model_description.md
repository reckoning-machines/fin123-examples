# Sensitivity Sweep — Model Description

## Overview

A sensitivity sweep runs the same financial model across a matrix of
assumptions. Each combination of inputs produces an independent,
deterministic build. The results can be compared structurally.

This example uses the same DCF logic as the `dcf-valuation` example,
but instead of building once with fixed parameters, it builds once per
row in a parameter CSV.

## The Underlying Model

The workbook defines a five-year DCF:

- `revenue_y1` through `revenue_y5` — projected revenue with compound
  growth from `revenue_prev`
- `fcf_y1` through `fcf_y5` — free cash flow at a flat margin
- `enterprise_value` — `NPV(discount_rate, fcf_y1 .. fcf_y5)`

This is the same model structure as the `dcf-valuation` example.
The difference is in how it is executed.

## Batch Execution

fin123's batch build reads a CSV where each row is a parameter set:

```
scenario,revenue_growth,margin,discount_rate
base,0.08,0.25,0.10
optimistic,0.15,0.35,0.06
pessimistic,0.03,0.15,0.14
```

For each row, the engine:

1. Loads the committed workbook spec
2. Applies the row's values as parameter overrides
3. Evaluates the scalar graph
4. Persists an immutable run directory

Each build is independent. The engine does not carry state between
rows. This is important: it means the output for `row[3]` does not
depend on whether `row[2]` succeeded or failed.

## Parameter Design

The parameter matrix in this example varies three dimensions independently:

**Revenue growth** (0.03 to 0.15) — controls the top-line projection.
At 3%, the model represents a slow-growth or mature business. At 15%,
it represents an aggressive growth assumption.

**Operating margin** (0.15 to 0.35) — controls the conversion of revenue
to free cash flow. A 15% margin is compressed; 35% is strong.

**Discount rate** (0.06 to 0.14) — controls how aggressively future cash
flows are discounted. A 6% rate implies low risk or a low-rate
environment; 14% is conservative.

The sweep also includes two composite scenarios:

- **Optimistic** — high growth (0.15), high margin (0.35), low discount (0.06)
- **Pessimistic** — low growth (0.03), low margin (0.15), high discount (0.14)

These bookend the range and make the diff between best-case and worst-case
immediately visible.

## Comparing Outputs

After a batch build, fin123's diff command compares any two runs structurally:

```bash
fin123 diff run <run_a> <run_b> --project .
```

The diff shows:

- Parameter differences (which inputs changed)
- Scalar value differences (which outputs changed, and by how much)
- Hash differences (proof that the builds are distinct)

With `--json`, the diff output is machine-readable for downstream analysis.

## Key Property

The model is committed once. The parameter matrix is a plain CSV. Each
build is an immutable, independently verifiable record. An auditor can
re-run any individual scenario and confirm the output matches.
