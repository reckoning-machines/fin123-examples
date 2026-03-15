# DCF Valuation — Model Description

## Overview

This is a simplified discounted cash flow (DCF) model. It projects revenue
and free cash flow over a five-year horizon, then computes the net present
value of those cash flows using an explicit discount rate.

The model is deliberately simple. Its purpose is to demonstrate how fin123
handles financial model logic — not to replicate a production valuation model.

## Financial Logic

### Revenue Projection

Starting from a prior-year revenue figure (`revenue_prev`), the model projects
five years of revenue using a constant annual growth rate (`revenue_growth`):

```
revenue_y1 = revenue_prev * (1 + revenue_growth)
revenue_y2 = revenue_y1 * (1 + revenue_growth)
...
revenue_y5 = revenue_y4 * (1 + revenue_growth)
```

This is a compound growth projection. Each year depends on the prior year,
forming a chain in the scalar dependency graph.

### Free Cash Flow

Each year's free cash flow is derived from revenue using a flat operating
margin:

```
fcf_y1 = revenue_y1 * margin
fcf_y2 = revenue_y2 * margin
...
fcf_y5 = revenue_y5 * margin
```

In a real model, margins would vary by year and account for COGS, opex,
capex, and working capital. This example uses a single margin parameter to
keep the dependency structure clear.

### Enterprise Value (NPV)

The enterprise value is the net present value of the projected free cash
flows, discounted at the model's discount rate:

```
enterprise_value = NPV(discount_rate, fcf_y1, fcf_y2, fcf_y3, fcf_y4, fcf_y5)
```

fin123 implements `NPV()` with Excel semantics: cash flows are discounted
starting at period 1 (not period 0). The implementation uses no external
numerical libraries — it is a pure Python loop with standard floating-point
arithmetic.

A production DCF would include a terminal value. This example omits it to
focus on the core mechanics.

## How fin123 Evaluates This

1. **Parameters are resolved.** `revenue_prev`, `revenue_growth`, `margin`,
   and `discount_rate` are loaded from the workbook spec (or overridden
   via `--set` flags or a named scenario).

2. **The scalar graph is built.** Each output scalar is a node. Dependencies
   (`$revenue_y1` referencing `$revenue_prev`) form edges.

3. **Topological evaluation.** The engine resolves scalars in dependency
   order. Each value is computed exactly once and cached.

4. **Assertions are checked.** Build-time assertions validate that
   outputs are reasonable (e.g., `$enterprise_value > 0`).

5. **Results are persisted.** An immutable run directory is created with
   `scalars.json` (all computed values) and `run_meta.json` (hashes,
   parameters, engine version).

6. **Verification.** `fin123 verify` recomputes all hashes and confirms
   nothing has changed since the build.

## Assertions

| Assertion | Expression | Severity |
|-----------|-----------|----------|
| `positive_ev` | `$enterprise_value > 0` | error |
| `margin_bounded` | `$margin > 0` | error |
| `growth_reasonable` | `$revenue_growth < 1.0` | warn |

`positive_ev` fails the build if enterprise value is zero or negative,
which can happen with extreme negative growth. The model rejects inputs
that produce nonsensical results.

## Scope

This example omits terminal value, varying margins, WACC, equity bridge,
and per-share metrics. These would be additional scalar formulas in a
production workbook.
