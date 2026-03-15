# Earnings Review — Model Description

## Overview

A quarterly earnings review worksheet. A workbook produces financial data;
a worksheet spec projects it into a structured, annotated view with derived
metrics, flags, and groupings.

## Underlying Workbook

The workbook defines:

**Input table:** `quarterly_data` — a CSV file with quarterly financial
metrics per company.

**Table plan:** `quarterly_results` — the input table sorted by ticker
and quarter. In a more complex model, this plan might join multiple
source tables, filter by date range, or aggregate across segments.

**Scalar outputs:** None. This model is table-driven.

**Assertions:**
- At least one row in the output table
- No null values in the `revenue` column

## Worksheet Spec

The worksheet spec (`worksheets/earnings_review.yaml`) defines a view
over the `quarterly_results` build output.

### Source Columns

These columns are pulled directly from the build output table. The spec
assigns display labels and formatting but does not modify the values.

| Column | Label | Format |
|--------|-------|--------|
| `ticker` | Ticker | text |
| `quarter` | Quarter | text |
| `revenue` | Revenue | currency ($, 0 places) |
| `net_income` | Net Income | currency ($, 0 places) |
| `eps` | EPS | decimal (2 places) |

### Derived Columns

These columns are computed at compile time using row-local expressions.
Each expression can reference source columns and other derived columns
from the same row.

| Column | Expression | Format |
|--------|-----------|--------|
| `revenue_growth` | `(revenue - revenue_prev) / ABS(revenue_prev)` | percent (1 place) |
| `net_margin` | `net_income / revenue` | percent (1 place) |
| `eps_surprise` | `(eps - eps_estimate) / ABS(eps_estimate)` | percent (1 place) |

Derived expressions use a restricted subset of the fin123 formula engine.
Only row-local functions are allowed: `IF`, `IFERROR`, `ABS`, `ROUND`,
arithmetic operators, and comparisons. Cross-row references (running
totals, lag/lead) are not supported — this is by design, to keep
worksheet evaluation deterministic and parallelizable.

### Flags

| Flag | Expression | Severity | Message |
|------|-----------|----------|---------|
| `negative_growth` | `revenue_growth < 0` | warning | Revenue declined QoQ |
| `margin_low` | `net_margin < 0.05` | warning | Net margin below 5% |
| `eps_miss` | `eps < eps_estimate` | warning | EPS missed consensus |

Flags are informational — they annotate rows in the compiled artifact
but do not prevent compilation.

### Sort and Grouping

Sort: `ticker` ascending, `quarter` descending (applied at compile time, deterministic).

Header groups: Financials (`revenue`, `net_income`), Per Share (`eps`, `eps_surprise`), Derived (`revenue_growth`, `net_margin`).

## Compilation

The worksheet compiler:

1. Loads the build output table (`quarterly_results` as a Polars DataFrame)
2. Wraps it in a ViewTable with an explicit schema
3. Parses the worksheet spec
4. Builds a dependency graph of derived columns
5. Evaluates derived columns in topological order (row by row)
6. Evaluates flag expressions per row
7. Applies sort order
8. Produces an immutable JSON artifact with structured provenance

The artifact includes per-column lineage: each column records whether it
is a source column (and which table column it maps to) or a derived
column (and its expression).

## Error Handling

If a derived expression fails for a specific row (e.g., division by zero
when `revenue_prev` is 0), the cell contains an inline error object:

```json
{"error": "#DIV/0!"}
```

The artifact compiles successfully. The error is captured, not propagated.
An `error_summary` field aggregates error counts by column.

The `IFERROR()` function can be used in expressions to provide fallback
values for expected error conditions.
