---
name: mdm-jobs
description: Find and inspect Business 360 job instances and diagnose their status or step results. Use for read-only job monitoring.
---

# Monitor MDM jobs

Use this skill to inspect existing MDM job instances. Do not start jobs or change job definitions.

## Workflow

1. Find candidate instances with `job_search_instances`. Narrow by job name, status, type, or a structured filter when the user gives those details.
2. Use the returned `jobInstanceId` with `job_get_summary` for status and job-level metrics.
3. Use `job_get_details` only when step-level diagnostics are needed. Set `compact: true` when a smaller response is sufficient.
4. If the user asks you to wait for completion, set `waitForCompletion: true` and a bounded `timeoutSeconds` from 1 to 120. Otherwise, make one read and report the observed state.
5. Report the job state and relevant metrics. Keep provider responses and identifiers in the current task only.

## Tool inputs

- `job_search_instances`: optional `search` (default `"*"`), `pageSize` (default 25, maximum 1000), `pageOffset` (default 0), `jobNames`, `jobStatuses`, `jobTypes`, and `filters`. Status values include `RUNNING`, `SUCCESS`, `FAILED`, `STOPPED`, `WARNING`, `SKIPPED`, and `QUEUED`.
- `job_get_summary`: required `jobInstanceId`; optional `waitForCompletion` (default false) and `timeoutSeconds` (default 60; range 1–120).
- `job_get_details`: required `jobInstanceId`; optional `waitForCompletion`, `timeoutSeconds`, and `compact` (default false).

Never call `job_run` from this skill. It starts an existing job definition. Do not create or alter job definitions. Do not save raw provider responses to files or logs.
