# Examples

## Reading Order

### 1. [dcf-valuation/](dcf-valuation/)

Discounted cash flow model. Demonstrates the core fin123 lifecycle:
explicit parameters, scalar formula DAG, `NPV()`, build-time assertions,
and named scenarios (base / bull / bear).

**Concept:** How fin123 evaluates a financial model deterministically.

### 2. [earnings-review/](earnings-review/)

Worksheet view of quarterly financial results. Demonstrates the worksheet
runtime: source columns, derived metrics (growth, margin, EPS surprise),
display formatting, row-level flags, and compiled JSON artifacts.

**Concept:** How build outputs become structured artifacts that applications render.

### 3. [sensitivity-sweep/](sensitivity-sweep/)

Batch model execution across a 9-scenario parameter matrix. Demonstrates
`fin123 batch build`, deterministic output comparison via `fin123 diff`,
and headless execution without a UI.

**Concept:** How fin123 runs the same model across many assumptions reproducibly.
