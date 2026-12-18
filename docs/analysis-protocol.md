# Analysis protocol

## Cohort

The cohort includes all [GH-AWTrace](../data/release-files.json) runs created from `2026-06-23T20:38:22Z` through `2026-09-21T20:38:22Z` (inclusive).

Identify runs by `(repo_id, run_id)` and workflows by `(repo_id, workflow_path)`. Keep workflows with at least two decisive runs, ordered by `created_at` then `run_id`. A decisive run ends in `success`, `failure` or `startup_failure`. The latter two count as failures.

## Consecutive workflow failures (RQ1)

A streak is a maximal sequence of at least two consecutive failures among decisive runs. `block` counts preceding successes.

**Length** counts failures. **Observed span** is the difference in `created_at` between the first and last failures. Successes on both sides mark a `complete` streak. For truncated streaks (`left`, `right`, `both_edges`), the observed length and span are lower bounds.

**Prevalence** is the share of eligible workflows with a streak. **Failure concentration** is the share of failed runs in the cohort that belong to streaks.

## Sensitivity analyses

- **Workflow weighting.** Following *Stuck on Red?*, select [one streak per affected workflow](../scripts/rq1.py#L164-L172) by a fixed hash and recompute persistence.
- **Repository popularity.** Recompute prevalence and failure concentration for repositories with at least 100 stars in the release snapshot.
- **Rerun granularity.** Compare run-level and attempt-level prevalence for workflows with [complete attempt histories](../scripts/screening.py#L76-L149). Sort decisive attempts that started within the window by start time, run ID and attempt number.
