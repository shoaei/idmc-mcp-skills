---
name: plan-taskflow-schedule
description: Plan a CDI taskflow schedule, inspect existing assignments, or check the linked account and Taskflow identity. This skill uses read-only tools.
---

# Plan a taskflow schedule

## Check the linked account and Taskflow identity

1. Call `idmc_list_accounts`. Confirm that the active alias matches the account the user intends to use.
2. Report the active alias and environment tier. Use the account alias to scope subsequent calls with `expectedAccount`.
3. If the user needs Taskflow identity verification, check whether `cdi_taskflow_admin__get_taskflow_internal_url` supports automatic verification.
4. If it does, call it with only `expectedAccount`. Report whether the result has `lookupVerified: true`.

A successful lookup verifies the Taskflow service for the linked account. It does not disclose tenant, user, or deployment group IDs. If a separate workflow requires an ID, stop unless an authorized tool provides that ID. Do not use the account alias as an ID. Keep credentials inside the connector. Do not read request headers or token caches, decode tokens, or request credentials.

## Inspect and plan a schedule

1. Confirm the linked account with `idmc_list_accounts`. Stop if it does not match the user's intended account.
2. Use `cdi_taskflow_asset_mgmt__list_taskflows`. Set `expectedAccount` to that alias on this and every subsequent call.
3. Match the exact taskflow display name, ignoring case. Ask the user to select when several names match. Continue only when the response confirms the selected taskflow is published and supplies its GUID.
4. Pass the selected GUID as `taskflowGuid` to `cdi_taskflow_admin__get_taskflow_schedules`. Report the current assignments and any recurrence, time zone, or enabled state in the response.
5. To find a named schedule, use `cdi_taskflow_admin__list_schedules` with `top: 25` and `skip: 0`. Check up to four pages, increasing `skip` by 25 on each request. Report if the search is incomplete. Ask the user to choose if several names match.
6. Summarize the taskflow, current assignments, requested schedule name, start time, recurrence, and time zone. List any missing inputs.

Stop if a required read fails or the linked account changes. This skill only plans a schedule. Report that it made no changes.
