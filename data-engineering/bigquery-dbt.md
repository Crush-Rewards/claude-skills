---
name: bigquery-dbt
description: Use when writing or reviewing dbt models on BigQuery, or Dagster jobs that run them — covers layers and names, incremental models, tests and CI gaps, partitioning, clustering, query cost, and safe publishing
---

# BigQuery + dbt

Defaults that differ from what the generic advice, or Postgres habits, would suggest.

## dbt

**Layers** — [Staging](https://docs.getdbt.com/best-practices/how-we-structure/2-staging) renames, casts and buckets one source at its own grain: no joins, no aggregations. Business logic goes in intermediate models. Names: `stg_[source]__[entity]s`; marts are named for the business entity, not the source.

**Incremental models** — [`on_schema_change`](https://docs.getdbt.com/docs/build/incremental-models) defaults to `ignore`: a new column is left out without an error. Set it, or full-refresh. Filter on load time, or re-read a few days, so late rows are not missed.

**Tests** — Unit tests use fixed inputs: run them in [development and CI](https://docs.getdbt.com/docs/build/unit-tests). Data tests check real rows on every build. BigQuery does not enforce primary or foreign keys, so keep the uniqueness tests. `dbt build` [does not check source freshness](https://docs.getdbt.com/docs/deploy/source-freshness): schedule that separately.

**CI** — `state:modified` misses content changes in seeds over 1 MiB. Test those files directly.

**Dagster** — A failed asset check stops downstream assets only with [`blocking=True`](https://docs.dagster.io/guides/test/asset-checks).

## BigQuery

**There are no indexes to tune** — Cost is bytes read. [Partition](https://docs.cloud.google.com/bigquery/docs/partitioned-tables) on the date you filter by; if partitions would be under about 10 GB, [cluster](https://docs.cloud.google.com/bigquery/docs/clustered-tables) instead (up to four columns, most filtered first).

**[Control cost](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)** — Name the columns you need. `LIMIT` does not lower the bill on a table that isn't clustered. Set maximum bytes billed, and require a partition filter on large tables.

**MERGE** — With an update or delete clause on an unpartitioned table, it [bills the whole target table](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax) as well as what it reads. Insert-only does not.

**Old data** — A table or partition unchanged for 90 days costs about half to store. Check that before exporting it elsewhere.
