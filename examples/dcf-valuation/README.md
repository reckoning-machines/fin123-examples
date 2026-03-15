# DCF Valuation

A discounted cash flow model built as a fin123 workbook.

> **Status:** Documentation and example inputs. Runnable `workbook.yaml`
> and input data to be added.

## What This Demonstrates

- **Scalar DAG** — named values with formula dependencies resolved in topological order
- **Financial formulas** — `NPV()` applied to a projected cash flow series
- **Explicit parameters** — revenue growth, margin, and discount rate as workbook inputs
- **Assertions** — build-time checks that reject unreasonable assumptions
- **Scenarios** — named parameter overlays (base / bull / bear)

## Inputs

| Parameter | Description | Default |
|-----------|-------------|---------|
| `revenue_prev` | Prior-year revenue | 1000 |
| `revenue_growth` | Annual revenue growth rate | 0.08 |
| `margin` | Operating margin | 0.25 |
| `discount_rate` | Discount rate for NPV | 0.10 |

See [example_inputs.json](example_inputs.json) for a sample parameter set.

Three named scenarios override these defaults:

| Scenario | revenue_growth | margin |
|----------|---------------|--------|
| base | 0.08 | 0.25 |
| bull | 0.12 | 0.30 |
| bear | 0.03 | 0.20 |

## Model Logic

```
revenue_prev (param)
    │
    ├── revenue_y1 = revenue_prev * (1 + revenue_growth)
    ├── revenue_y2 = revenue_y1 * (1 + revenue_growth)
    ├── revenue_y3 = revenue_y2 * (1 + revenue_growth)
    ├── revenue_y4 = revenue_y3 * (1 + revenue_growth)
    └── revenue_y5 = revenue_y4 * (1 + revenue_growth)
            │
            ├── fcf_y1 = revenue_y1 * margin
            ├── fcf_y2 = revenue_y2 * margin
            ...
            └── fcf_y5 = revenue_y5 * margin
                    │
                    └── enterprise_value = NPV(discount_rate, fcf_y1 .. fcf_y5)
```

## Expected Outputs

| Output | Type | Description |
|--------|------|-------------|
| `revenue_y1` .. `revenue_y5` | scalar | Projected annual revenue (compound growth) |
| `fcf_y1` .. `fcf_y5` | scalar | Free cash flow per year (revenue * margin) |
| `enterprise_value` | scalar | NPV of projected cash flows |

With default inputs: revenue grows from 1,080 (y1) to 1,469 (y5),
FCF from 270 to 367, enterprise value approximately 1,137.

## Why This Matters in fin123

This is the core lifecycle: parameters are explicit, formulas form a
dependency graph, the engine resolves them in topological order, and the
result is an immutable build with SHA-256 integrity verification. The
same inputs always produce the same outputs.

## Files

| File | Description |
|------|-------------|
| `README.md` | This file |
| `model_description.md` | Detailed financial logic and fin123 evaluation walkthrough |
| `example_inputs.json` | Sample parameter set |
