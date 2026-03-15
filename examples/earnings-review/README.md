# Earnings Review

A worksheet view of quarterly financial results with derived metrics and
row-level flags.

> **Status:** Documentation only. Runnable `workbook.yaml`, input data,
> and worksheet spec to be added.

## What This Demonstrates

- **Worksheet spec** — declarative YAML defining a structured view over build outputs
- **Source columns** — pulled directly from a build output table
- **Derived columns** — row-local expressions evaluated at compile time (growth %, margin %, EPS surprise)
- **Display formatting** — currency, percent, and decimal annotations
- **Row-level flags** — boolean expressions that tag rows with warnings
- **Compiled artifact** — immutable JSON with content hash and provenance

## Inputs

The underlying workbook produces a `quarterly_results` table:

| Column | Type | Description |
|--------|------|-------------|
| `ticker` | string | Company identifier |
| `quarter` | string | Reporting quarter (e.g., "2025Q4") |
| `revenue` | float | Quarterly revenue |
| `revenue_prev` | float | Prior-quarter revenue |
| `net_income` | float | Quarterly net income |
| `eps` | float | Earnings per share |
| `eps_estimate` | float | Consensus EPS estimate |

## Expected Outputs

The compiled worksheet artifact contains each row enriched with:

| Derived Column | Expression | Format |
|----------------|-----------|--------|
| `revenue_growth` | `(revenue - revenue_prev) / ABS(revenue_prev)` | percent |
| `net_margin` | `net_income / revenue` | percent |
| `eps_surprise` | `(eps - eps_estimate) / ABS(eps_estimate)` | percent |

Row-level flags:

| Flag | Triggers When | Severity |
|------|--------------|----------|
| `negative_growth` | `revenue_growth < 0` | warning |
| `margin_low` | `net_margin < 0.05` | warning |
| `eps_miss` | `eps < eps_estimate` | warning |

## Why This Matters in fin123

This is the worksheet runtime pattern. Instead of rebuilding presentation
logic in application code (derived columns in Python, conditional formatting
in JavaScript), the analyst defines a worksheet spec. fin123 compiles it
into a structured artifact. The application renders the result without
reimplementing the calculations.

```
Worksheet spec (YAML)  →  fin123 worksheet compile  →  Compiled artifact (JSON)  →  Application
```

## Files

| File | Description |
|------|-------------|
| `README.md` | This file |
| `model_description.md` | Workbook structure, worksheet spec detail, compilation process |
