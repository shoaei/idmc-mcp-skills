---
name: plan-taskflow-schedule
description: Plan a CDI taskflow schedule and inspect existing assignments. This skill uses read-only tools.
---

# Plan a taskflow schedule

1. Confirm the linked account with `idmc_list_accounts`. Stop if it does not match the user's intended account.
2. Use `cdi_taskflow_asset_mgmt__list_taskflows`. Set `expectedAccount` to that alias on this and every subsequent call.
3. Match the exact taskflow display name, ignoring case. Ask the user to select when several names match. Continue only when the response confirms the selected taskflow is published and supplies its GUID.
4. Pass the selected GUID as `taskflowGuid` to `cdi_taskflow_admin__get_taskflow_schedules`. Report the current assignments and any recurrence, time zone, or enabled state in the response.
5. To find a named schedule, use `cdi_taskflow_admin__list_schedules` with `top: 25` and `skip: 0`. Check up to four pages, increasing `skip` by 25 on each request. Report if the search is incomplete. Ask the user to choose if several names match.
6. Summarize the taskflow, current assignments, requested schedule name, start time, recurrence, and time zone. List any missing inputs.

If the user asks to verify identity, check whether `cdi_taskflow_admin__get_taskflow_internal_url` advertises automatic verification. If available, call it with only the same `expectedAccount`. Report whether `lookupVerified` is true. Keep authentication in the server. Do not request credentials, a deployment group ID, or an internal URL.

Stop if a required read fails or the linked account changes. Identity verification covers the Taskflow service lookup. This skill only plans a schedule. Report that it made no changes.
