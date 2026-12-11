# Scheduler validation rules (observed against the live scheduler service)

Use these to validate before calling a write tool. The scheduler rejects violations with the
error shown; fix the single field and re-confirm with the user.

## Schedule fields
| Field | Rule | Scheduler error |
|---|---|---|
| `orgId` | required; must be the caller's org; cannot be changed after create | missing: attribute orgId cannot be null |
| `name` | required, also on every update (PATCH, even when only the status changes); letters, digits and `+ - _ . ,` and space; no apostrophe; no `/`; at most 255 characters; unique in the org | invalid name; "already exists" on a duplicate |
| `start` | required UTC date-time with trailing `Z` | attribute start cannot be null |
| `end` | optional; must be after `start`; may be cleared | end date before start date |
| `intervalType` | required; `None`, `Minutely`, `Hourly`, `Daily`, `Weekly`, `Biweekly`, `Monthly` (Yearly is invalid) | not-valid-value error listing values |
| `frequency` | meaningful only for `Minutely` (minimum 5) and `Hourly`; for `Daily`/`Weekly`/`Monthly` send 1 or omit it (stored as 1 in testing; other values were not verified); `Biweekly` is stored as 2; `None` as 0 | "Frequency should be greater than or equal to 5" |
| `mon`..`sun` | booleans; for `Minutely`, `Hourly`, `Weekly`, `Biweekly` at least one must be true | "Select days of the week for the schedule to repeat on" |
| `timeZoneId` | required; valid IANA id from the scheduler's list | "Invalid TimeZone <value>" |
| `status` | `enabled` or `disabled`, lowercase, case sensitive; change it via PATCH (not on create) | status can only be "enabled" or "disabled" |
| `frsId`, `orgId`, `id` | read-only; cannot be patched | non-modifiable fields |

Time zone notes: abbreviations (`PST`) and `Etc/UTC` are rejected; `UTC`, `GMT`,
`America/Los_Angeles`, `America/New_York`, `Europe/London` and `Asia/Calcutta` were accepted;
`Asia/Kolkata` and `Asia/Tokyo` were rejected in testing. When a valid IANA id is rejected, try the
legacy alias (for example `Asia/Calcutta` for `Asia/Kolkata`) or ask the user to pick from the
accepted list the tool description gives. Do not retry more than twice.

## Job fields
| Field | Rule |
|---|---|
| `name` | required; none of slash, percent sign, hash, square brackets, pipe or caret; empty not allowed; no apostrophe (lookups by name break); at most about 245 characters (longer gives an internal error); unique per org |
| `executeAs` | required; **must be the session `user_id`** (the scheduler stores any string, so a wrong one fails only at run time) |
| `serviceUrl` | required; the value from `get_taskflow_internal_url`, unchanged |
| `orgId` | must equal the caller's org; cannot be changed |
| Schedule binding | a Job cannot exist without a Schedule |
| `disabled` | boolean; a disabled job is skipped even when its schedule is enabled |
| Immutable | `frsId`, `orgId` |

## Query options
- `$filter`: only `eq`, combined with `and` / `or`. `ne` and string functions are not implemented.
- `$expand` on Schedule is not implemented from the Schedules collection; read a Taskflow's
  schedules through `get_taskflow_schedules`.
- Encode spaces and quotes in the URL; a literal apostrophe inside a value must be doubled.

## Behavior facts
- Disabling a Schedule stops every Job attached to it.
- The scheduler has no run history; use `search_completed_jobs`.
- Deleting a Schedule fails while Jobs are attached.
