---
name: data-engineering
description: Use when designing, reviewing, or debugging data pipelines, schemas, data quality checks, or making architecture decisions about data infrastructure, or when storing corrections, labels or model decisions and their history — principles-first, with a BigQuery and dbt file
---

# Data Engineering

Principles-first guidance for building reliable data systems. Most files are tool-agnostic. `bigquery-dbt.md` covers the stack we run: dbt on BigQuery, orchestrated by Dagster, served from Postgres.

## Which sub-skill?

- **Pipeline reliability** (idempotency, failure handling, backfill, retries, observability) → Read `pipeline-design.md`
- **Schema & modeling** (layering raw/staging/mart, naming, SCDs, evolution) → Read `data-modeling.md`
- **Changing decisions & history** (corrections, labels, model outputs, precedence, snapshots, seeds) → Read `decisions-and-history.md`
- **BigQuery + dbt** (layers, incremental models, CI gaps, partitioning, query cost) → Read `bigquery-dbt.md`
- **Data quality** (validation, contracts, freshness, anomaly detection, quarantine) → Read `data-quality.md`
- **Architecture decisions** (tool selection, batch vs. stream, scaling signals) → Read `data-architecture.md`
- **Performance & indexing** (query optimization, EXPLAIN, indexes, partitioning, maintenance) → Read `performance-indexing.md`

If the question spans multiple areas, start with the most relevant and cross-reference.

## Core stance

Start simple. Graduate deliberately. Every principle here applies at any scale — the implementation changes, the thinking doesn't.
