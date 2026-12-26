---
name: decisions-and-history
description: Use when storing values that get corrected or decided again (categories, labels, matches, model outputs), choosing how to keep history (snapshots, SCD types, previous-value columns, seeds), or measuring how accurate labels are
---

# Decisions & History

How to change a value many times and still know what it was, who changed it and why.

## Principles

**Log decisions, derive the current value** — Append one row per decision and never edit it: key, action (set or retract), new value, the value it replaced, who or what decided, when, why, batch, source. The current value is a query over the log, so a bad batch is undone by retracting it.

**One precedence rule, in one model** — For example: person, then reviewed batch, then model; newest first within each. Store which decision won next to the value. Don't repeat the rule in each consumer.

**Decide what happens when the ground moves** — A correction was made against a value someone saw. If the model later says something else, either keep the correction and flag it, or let it lapse. Pick one and write it down.

**Save every model output** — Model ID, prompt version, parameters, input hash, output, time, cost. Reuse it when the inputs match. Running the model again is not a rebuild: outputs vary and models are retired.

**Pick history by the question:**

| Question | Use |
|---|---|
| What is it now? | Rebuild the table each run |
| Who changed it, and why? Undo it? | Decision log |
| What was live on 3 March? | One date partition per day: key, value, decision ID |
| What did a source say before it overwrote itself? | dbt snapshot of the source |
| "As of" joins on a table too big to copy daily | Type 2 rows (valid_from, valid_to) |
| One planned before-and-after comparison | Type 3 (previous_value column) |

Snapshots see only the state at each run and [can't be rebuilt](https://docs.getdbt.com/docs/build/snapshots), so keep them in their own dataset. Never backfill a past date with today's values. BigQuery time travel lasts 7 days at most: it is for recovery, not history.

**Seeds are for small, static lookups** — Not for a growing list of corrections. Above 1 MiB, dbt's `state:modified` [can't see content changes](https://docs.getdbt.com/reference/node-selection/state-comparison-caveats), so CI skips them without failing.

**Measure accuracy on a random sample** — Keep a fixed, human-checked set to compare models and prompts, and check a fresh random sample of live rows for the real rate. Rows picked because they looked wrong don't give you a rate.

**Cap paid steps** — A limit per run in code and a limit at the provider. A spent limit means stop and alert, not retry. Save after each batch so the next run carries on.

## Anti-patterns

| Pattern | Problem |
|---------|---------|
| previous_value column as the history | Holds one step; no who, when or why |
| Editing the final table by hand | The next rebuild erases it |
| Model re-run as the backfill | Different answers, paid twice |
