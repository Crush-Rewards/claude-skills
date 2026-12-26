---
name: data-modeling
description: Use when designing database schemas for scraped or ingested data — covers raw/staging/mart layering, naming conventions, slowly changing dimensions, source-of-truth discipline, and schema evolution
---

# Data Modeling

How to structure stored data for reliability and evolution.

## Principles

**Schema layering** — Separate raw from clean from consumption-ready:
- **Raw/Landing** — Exactly what the source gave you. Untransformed, append-only. This is your insurance policy — you can always reprocess from raw.
- **Staging/Clean** — Renamed, typed, deduplicated, one model per source at the source's own grain. Joins and business logic come after this layer.
- **Mart/Serving** — Shaped for the consumer (API, dashboard, export). Denormalized where it helps performance.

**Naming conventions** — The name tells you the layer and the domain. Raw and staging carry the source: `raw_apify_products`, `stg_apify__products`. Marts carry the business entity only: `product_prices`. Consistent prefixes make discovery trivial.

**Slowly Changing Dimensions** — When a value changes, decide per field:
- Type 1: Overwrite. Current state only. Simple, loses history.
- Type 2: Add row with valid_from/valid_to. Full history. More storage and query complexity. dbt snapshots build this, but see only the state at each run.
- Type 3: Add previous_value column. One level of history, no who or why. Rare: use it for one planned before-and-after comparison.

For values that are corrected or decided again and again, see `decisions-and-history.md`.

**Source-of-truth discipline** — Every field has one documented rule for which source wins. If two scrapers return the same field, set the order, the fallback, and store which source supplied the value.

**Schema evolution** — Adding columns is safe, except in dbt incremental models, which ignore new columns by default. Renaming or removing breaks downstream. Migration pattern: add new column → backfill → update consumers → drop old column. Never skip steps.

## Anti-patterns

| Pattern | Problem |
|---------|---------|
| Raw and transformed data in the same table | Can't reprocess, can't audit what the source sent |
| No historical record of changes | Can't answer "what was the price last week?" |
| Ambiguous names (`status`, `type`, `value`) | No one knows what they mean without reading code |
| Multiple sources writing without dedup | Conflicting data, no single source of truth |
