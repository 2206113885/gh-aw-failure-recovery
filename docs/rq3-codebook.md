# RQ3 · Streak endings

Join the [28 endings](../data/rq3_endings.csv) to the [RQ2 pairs](rq2-codebook.md) by `sample_id`. Compare the final attempts of the last failure (`late`) and the next decisive success.

Record workflow status, agent execution and operation state separately. A normal exit alone cannot establish task completion or output quality. In `process_exit`, `not_started` means the agent job was skipped and `unknown` means the exit code was unavailable.

[Case records](../evidence/auxiliary_records.json) give per-object states, M1 comparison scope, evidence for pre-agent filtering and task outcomes. [Log references](../evidence/rq3_log_locations.csv) group 1-based lines and inclusive ranges by case, role and file.

## Ending modes

| Code | Required evidence |
| --- | --- |
| M1 | The original operation ran again and passed its previous failure point under comparable conditions. |
| M2 | Execution replaced or bypassed the original path. |
| M3 | A documented condition or control path explains why the main agent did not start. |
| M4 | An observed error was contained before it could fail the run. Trace the tool, process, harness, job and run outcomes. |

Count each case once per applicable mode. Semicolons separate overlapping codes. `UNDETERMINED` means no mode could be confirmed. The sensitivity analysis excludes cases flagged by `failure_after_window` or `success_after_window`.

**M1.** Match the operation, target and mechanism in the logs. For a matching gateway and model, record recovery at that observable level only. Upstream identity and cause may be unknown.

**M2.** Code component replacement (M2a), use of another authentication route (M2b), confirmed removal of a call or constraint (M2c), or a retained but untriggered branch (M2d). M2c requires evidence of removal beyond a missing log entry. A no-op after agent execution can qualify for M2d. Assign multiple subtypes only for distinct changes.

**M4.** Require evidence of containment beyond a warning or zero exit code. M4a requires persistence of the original failure ([S044](../evidence/cases.md#s044)). M4b concerns another object, component instance or mechanism ([S016](../evidence/cases.md#s016)). Leave the subtype open if unclear.
