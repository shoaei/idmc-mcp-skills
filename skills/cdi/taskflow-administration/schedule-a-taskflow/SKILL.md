---
name: schedule-a-taskflow
description: Use when the user wants a published Taskflow to run on a schedule, or wants to inspect, change, pause, move or remove the schedule of a Taskflow. Chains list_taskflows, identity resolution, get_taskflow_internal_url, create_schedule (or list_schedules to reuse one) and assign_taskflow_to_schedule, then verifies and manages the schedule. Triggers on "schedule this taskflow", "run my taskflow every day", "add a schedule", "change the schedule", "pause the schedule", "attach taskflow to existing schedule", "remove the schedule".
---

# Schedule a Taskflow - orchestration playbook

## Goal
End state: a published Taskflow is attached to a scheduler Schedule (new or existing) through a
Job that runs as the user, the attachment has been read back and confirmed, and the user knows
how to pause, change, detach or remove it.

## Tools this orchestrates
| Step | Tool | Key inputs | Key outputs used downstream |
|---|---|---|---|
| 1 | `list_taskflows` | name filter or location | Taskflow asset GUID, publish status |
| 2 | skill `resolve_session_identity_from_jwt` | session token | `user_id`, `org_id`, `deployment_group_id`, `user_name` |
| 3 | `get_taskflow_internal_url` | `deployment_group_id`, Taskflow GUID | service URL for the Job |
| 4a | `create_schedule` | schedule fields, `org_id` | new Schedule and its id (nothing runs yet) |
| 4b | `list_schedules` | name filter | existing Schedule id to reuse (instead of 4a) |
| 5 | `assign_taskflow_to_schedule` | schedule id from 4a or 4b, GUID, `org_id`, `user_id`, service URL | new Job attaching the Taskflow to the Schedule |
| 6 | `get_taskflow_schedules` | Taskflow GUID | schedules and jobs now attached |
| 7 | `update_taskflow_schedule` (also enables or disables), `unassign_taskflow_from_schedule`, `delete_schedule` | schedule or job id | changed state |
| 8 (optional) | `run_taskflow_with_guid` | Taskflow GUID | test run; `search_completed_jobs` shows run history (see below) |

## Inputs to collect first
- **Which Taskflow** (name or GUID). Resolve it; never guess a GUID.
- **When it should run**: start date-time, repeat unit (`intervalType`), frequency, weekdays when
  needed, optional end date, and **time zone**.
- **New schedule or existing one.** Ask whether the customer already has a schedule to reuse.
- **Names**: a schedule name (new schedule) and, if the tool asks for it, a job name.
- Everything else comes from the session; never ask the user for ids you can resolve.

## Procedure
1. **Resolve the Taskflow.** Call `list_taskflows`; match the user's name exactly, ask when several
   match. Take its asset GUID. Confirm the Taskflow is **published**; a scheduled run executes the
   published version. If it is unpublished, stop and tell the user to publish it first.
2. **Resolve identity** with `resolve_session_identity_from_jwt`. If the session token is not
   visible, that skill asks the user for it. Keep `user_id`, `org_id`, `deployment_group_id`.
3. **Get the service URL.** Call `get_taskflow_internal_url` with `deployment_group_id` (and the GUID
   if its input asks for it). Pass its result unchanged to the Job. Never construct this URL by hand.
4. **Get a schedule id.** Call `list_schedules` first (filter by name with `$filter` using only `eq`,
   `and`, `or`) and offer any match for reuse.
   - **Existing schedule:** show the matches (name, interval, next start, status) and let the user
     pick one. Warn that the Taskflow will then follow that schedule's timing and enabled state.
   - **New schedule:** validate the schedule fields against `reference/scheduler_validation_rules.md`,
     present the full request to the user, and on confirmation call `create_schedule` with
     `orgId = org_id`. It only creates the schedule; nothing runs yet. Keep the returned `id`.
5. **Assign the Taskflow.** On confirmation call `assign_taskflow_to_schedule` with that schedule id,
   `orgId = org_id`, `executeAs = user_id`, the Taskflow GUID and name, and the service URL from step 3.
6. **Verify.** Call `get_taskflow_schedules` for the Taskflow GUID. Check the schedule appears,
   its `status` is `enabled`, the job is not disabled, and the interval, start and time zone match
   what the user asked for. Report the schedule name, interval and start in the user's time zone.
7. **Offer follow-ups** (see Managing below), including a test run with `run_taskflow_with_guid`.
   Do not perform them unasked.

## Managing an existing schedule
- **Change timing or description:** `update_taskflow_schedule`. Always send the schedule's current
  `name` (from `list_schedules`) because the Scheduler rejects an update without it. Re-validate the
  combined values (for example changing `intervalType` to Weekly requires a weekday flag in the same
  request). Schedule `orgId` and `frsId` cannot be changed.
- **Pause or resume:** `update_taskflow_schedule` with `status` set to `disabled` or `enabled` (plus
  the current `name`). **Warning: disabling a schedule disables every Taskflow attached to it, not
  only this one; the assignments are kept but nothing runs.** Before disabling, call `get_taskflow_schedules`
  or `list_schedules` and tell the user which other Taskflows share the schedule. Prefer
  `unassign_taskflow_from_schedule` when only one Taskflow should stop.
- **Detach one Taskflow:** `unassign_taskflow_from_schedule` removes that Taskflow's Job; the
  schedule and its other jobs stay.
- **Delete a schedule:** `delete_schedule` fails while jobs are attached. Unassign every attached
  Taskflow first, tell the user which ones will stop, then delete. Never delete as a shortcut to
  detach.

## Related questions
- **Run history:** the scheduler keeps none. Use `search_completed_jobs` for finished runs of the
  Taskflow.
- **Run now / test:** the scheduler has no reliable run-now. Use `run_taskflow_with_guid` with the
  Taskflow asset GUID from step 1. It only submits the run and returns no run id, so confirm the run
  with `list_running_jobs` or `search_completed_jobs`.
- **Who may run the Taskflow:** run permission is separate from the schedule and is not managed by
  this server's tools. A scheduled run executes as `executeAs`; that user must be allowed to run the Taskflow.

## Validation rules the agent must respect
Full list with the scheduler error codes is in `reference/scheduler_validation_rules.md`. Summary:
- `intervalType`: one of `None`, `Minutely`, `Hourly`, `Daily`, `Weekly`, `Biweekly`, `Monthly`.
- `frequency` applies only to `Minutely` (minimum 5) and `Hourly`; omit it otherwise.
- `Minutely`, `Hourly`, `Weekly`, `Biweekly` need **at least one** weekday flag (`mon`..`sun`) set true.
- `timeZoneId` must be a valid IANA id from the scheduler's accepted list; abbreviations such as
  `PST` and some valid IANA ids (for example `Asia/Tokyo`) are rejected.
- Schedule name: letters, digits and `+ - _ . ,` and space; no apostrophe, no `/`; at most 255 characters.
- Job name: none of slash, percent sign, hash, square brackets, pipe or caret; no apostrophe (it breaks later lookups by name); keep it short
  (well under 245 characters). Names are unique per organization.
- `status`: lowercase `enabled` or `disabled` only.
- `start` is a UTC date-time ending in `Z`; `end`, if given, must be after `start`.
- `$filter`: only `eq`, joined by `and` / `or`; no `ne`, `contains` or other functions; no `$expand` on Schedule.

## Guardrails
- **Confirm before every write.** `create_schedule`, `assign_taskflow_to_schedule`,
  `update_taskflow_schedule` (including enable or disable), `unassign_taskflow_from_schedule`
  and `delete_schedule` all change production behavior. Show the exact values first, wait for a
  clear yes. A user's request to schedule is not confirmation of the specific values you chose.
- `executeAs` is always the session `user_id` (see `resolve_session_identity_from_jwt`). Never take
  it from the user's text.
- Never fabricate a GUID, schedule id, service URL or time zone. Resolve each from a tool.
- Do not run `delete_schedule` or disable a schedule that other Taskflows share without listing
  them to the user first.
- One write per confirmation. No retry loops; at most one retry after fixing a validation error.

## Failure handling & recovery
- **Validation error from the scheduler:** read the code and message, fix the single field, show the
  corrected request, ask again. Do not loop on guesses. Typical: missing weekday flag, frequency
  below 5, invalid time zone, name with a forbidden character, end before start.
- **"Already exists" on a schedule name:** use `list_schedules` and offer to reuse that schedule
  or choose a new name. Do not silently modify the existing one.
- **Assign succeeded but verify (step 6) shows nothing:** wait briefly, call `get_taskflow_schedules`
  once more; if still missing report it and the ids returned by the calls. Do not create or assign again.
- **`assign_taskflow_to_schedule` fails after `create_schedule` succeeded:** the schedule already
  exists. Tell the user and retry only `assign_taskflow_to_schedule` with that schedule's id (use
  `list_schedules` to find it if it was lost) instead of creating a second schedule.
- **`delete_schedule` fails because jobs are attached:** list them, unassign (with confirmation),
  then delete.
- **401/403:** report; the user may lack scheduling rights. Do not retry as another user.
Idempotency: reads are repeatable. Creates are not (a second `create_schedule` makes another
schedule, a second assign with the same Taskflow name fails); do not repeat a create or assign
without checking `list_schedules` and `get_taskflow_schedules` first.

## Output on success
Return: Taskflow name, schedule name and id, interval and frequency, weekdays, start and end, time
zone, status, `executeAs` user name, and the one-line follow-up options. Never the session token.

## Worked example
> **Input:** "Run Taskflow `Nightly_Load` every weekday at 02:00 Pacific, starting tomorrow."
> 1. `list_taskflows` -> `Nightly_Load` GUID `8TBe...8OH`, published.
> 2. Identity from the session token: `user_id` aRfm..., `org_id` 9tyx..., deployment group resolved.
> 3. `get_taskflow_internal_url(deploymentGroupId, GUID)` -> service URL.
> 4. `list_schedules` shows nothing to reuse. Proposed: name `Nightly_Load_Weekdays`, `Weekly`,
>    `mon..fri` true, start 02:00 America/Los_Angeles converted to UTC, `timeZoneId`
>    `America/Los_Angeles`. User says yes. `create_schedule(...)` -> schedule id.
> 5. `assign_taskflow_to_schedule(scheduleId, GUID, ...)` -> job created.
> 6. `get_taskflow_schedules(GUID)` -> schedule `enabled`, job attached, matches request.
> **Returned:** summary plus "To stop only this Taskflow use unassign; disabling the schedule
> would stop every Taskflow on it."
