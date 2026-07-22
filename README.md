# Workload Architect AI

Dell PowerEdge / PowerStore pre-sales sizing engine — a single-page HTML app that turns a plain-language workload profile into a sized, racked, and cost-modeled Dell infrastructure recommendation.

## What it does

Enter a few facts about a workload (VM count, concurrent users, data volume, growth rate, AI/ML ambitions, database intensity, resiliency needs) and the app:

- **Recommends a hardware stack** — PowerEdge compute nodes (general purpose, AI inference/training, or GPU-heavy XE9680), PowerStore storage, and PowerSwitch networking — sized from configurable vCPU/RAM/storage ratios.
- **Visualizes the build** as a 42U rack elevation with per-item U-height, power draw, and weight.
- **Lets you configure the build** — CPU, memory, OS, NIC, and local storage per node, plus optional inclusion of storage/network gear (e.g. if you're reusing an existing SAN or fabric) — with live re-pricing.
- **Runs a mechanical reality check** — power/circuit headroom, rack capacity, and other physical constraints — so proposals stay deployable.
- **Projects performance** and compares the proposed Dell stack against a modeled status quo (power draw, break/fix burden, refresh cycle).
- **Models 4-year TCO**, including support, power, and PUE-adjusted energy costs.
- **Generates a quote request**, a shareable link (state encoded in the URL), and a PDF export.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire application — markup, styles, and UI logic in one file. |
| `engine.js` | Pure sizing/pricing/TCO engine (no DOM dependencies): hardware catalogs, editable assumptions with validation bounds, and the `recommend()` / `tco()` functions. Loaded as a page `<script>` and also required as a CommonJS module by the test suite. |
| `engine.test.js` | Unit tests for the engine, run with Node's built-in test runner. |
| `package.json` | Project metadata and the `test` script. |

## Running the app

No build step or server required — open `index.html` directly in a browser.

## Running the tests

```bash
npm test
```

This runs `engine.test.js` via `node --test` against the sizing logic in `engine.js`.

## Editing assumptions & pricing

All sizing ratios (vCPU/RAM per VM or seat, dedup ratio, usable-capacity factor), operating assumptions (power rate, PUE, support %, education discount), status-quo modeling multipliers, and list pricing live in the `DEFAULTS` object at the top of `engine.js`. Each is also exposed and editable live in the app's "Assumptions" panel, with bounds enforced via `ASSUMP_BOUNDS` / `PRICE_BOUNDS` to prevent invalid input (e.g. division by zero) from breaking the engine.

Hardware facts (model, rack units, power draw, weight) are in the `HW` and `STORE` catalogs; customer-selectable components (CPUs, RAM, OS, NICs, local storage) are in `CPUS`, `RAMS`, `OSES`, etc.

## Disclaimer

Pricing is list-price estimates anchored to Dell.com and public sources as of the date noted in `engine.js` — it is a pre-sales sizing aid, not a formal Dell quote.
