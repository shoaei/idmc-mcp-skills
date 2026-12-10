---
name: watch-to-completion
description: Use when the user wants to poll a running CAI process instance until it finishes and, if it faults, get a process-level triage and (only with explicit confirmation) retry or skip the fault. Orchestrates get_process_state, get_process_detail, get_process_log, list_alarms, resume_process_with_fault_retry, resume_process_with_fault_skip. Triggers on "watch this process", "wait for it to finish", "poll until done", "is my process still running", "why did my process fault", "retry/skip the faulted step".
---

# Watch to completion — orchestration playbook

## Goal
End state: a process instance the caller is watching has reached a terminal state — completed,
faulted, suspended, or compensatable — and the caller has been told exactly which state it reached.
If it faulted, the caller has received a process-level triage (instance detail, condensed log, and
any pending alarms), and — only after they explicitly say to — the faulted activity has been
retried or skipped, with the resulting state confirmed. This skill never decides on its own to
mutate a faulted instance.

## Tools this orchestrates
| Step | Tool | Key inputs | Key outputs used downstream |
|---|---|---|---|
| 1 | `get_process_state` | `id` (path) = processId | `state.any` (escaped XML) → change-detection signal only |
| 2 | `get_process_detail` | `processId` (query) = same value | `processState`, `processStateReason` → drives every branch below |
| 3 | `get_process_log` | `id` (path) = processId | `log` (condensed log string) → triage summary |
| 4 | `list_alarms` | `processId` (query, optional filter) = processId | `alarm[]` → pending-timer check in triage |
| 5 | `resume_process_with_fault_retry` | `id` (path) = processId | 204 → re-poll `get_process_detail` to confirm outcome |
| 5' | `resume_process_with_fault_skip` | `id` (path) = processId | 204 → re-poll `get_process_detail` to confirm outcome |

All six already exist on the server. This skill only sequences and gates them; it adds no new
capability — in particular it adds no faulted-*step* drill-down that the server itself doesn't have
(see Guardrails).

## Inputs to collect first
- **`processId`** — the process instance (run) id to watch, e.g. `<process-id>`. Get this from
  the user or from a prior `list_processes`/publish call; this skill does not resolve a process name
  to an id (no name-lookup tool is in scope here).
- Preconditions that must already be true: the caller's session/tenant context has visibility into
  this process instance (same org that owns it).
- If the user wants retry/skip available in advance, note that up front — but never act on it until
  the fault actually occurs and they confirm at that point (see Guardrails).

## Procedure
1. **Poll tick** — call `get_process_state({ id: processId })`. Its `state.any` is an *escaped BPEL
   state XML fragment* (numeric `processState`: 0=Inactive, 1=Executing, 4=Faulted, plus a
   human-readable `currentState`). Use it **only** to notice that something changed since the last
   tick — never to decide success or fault; its numeric codes are coarser than the real enum and are
   not a substitute for the next step.
2. **Confirm** — call `get_process_detail({ processId: processId })` (note: query param
   `processId`, not `id`). This is the authoritative source: its `processState` is one of `RUNNING`,
   `COMPLETED`, `SUSPENDED`, `COMPENSATABLE`, `FAULTED`, `TERMINATED`, with `processStateReason`
   alongside it. Branch off this value, never off step 1's raw XML.
3. **Loop or exit**:
   - If `processState == RUNNING` → wait, then repeat from step 1.
   - **Ceiling:** at most 60 attempts and 30 minutes total wall-clock. **Backoff:** start at 5s,
     double each miss (5s → 10s → 20s → 30s), capping at 30s between attempts. If still `RUNNING`
     when the ceiling is hit → stop and report "not yet complete" with the `processId`; do **not**
     loop forever.
   - Any other `processState` → exit the loop and go to **Decision points**.
4. **If FAULTED and it's a genuine fault** (see Decision points for how to tell it apart from a
   deliberate termination) — triage, process-level only:
   - Call `get_process_log({ id: processId })` for the condensed execution log.
   - Optionally call `list_alarms({ processId: processId })` if a stuck timer/deadline is a plausible
     cause (e.g. the log shows a wait/deadline activity near the fault point).
   - Compose a triage summary from `get_process_detail` + the log (+ alarms if fetched). Present it,
     then **stop and ask** the user whether to retry or skip the faulted activity. Do not proceed to
     step 5 without an explicit yes naming which action.
5. **Only on explicit user confirmation** — call exactly one of `resume_process_with_fault_retry({ id:
   processId })` or `resume_process_with_fault_skip({ id: processId })`, matching what the user asked
   for. Then re-call `get_process_detail({ processId: processId })` once to confirm the resulting
   state (it may itself now be `RUNNING` again, `COMPLETED`, or re-`FAULTED` if the same activity
   fails again) and report that back — this skill does not re-enter the poll loop automatically after
   a resume; if the user wants it watched further, that is a new invocation of this same playbook.

## Decision points
- `processState == COMPLETED` → success terminal. Report and stop.
- `processState == COMPENSATABLE` → business terminal (finished, compensation still available).
  Report and stop. Not a fault — never offer retry/skip.
- `processState == SUSPENDED` → paused, not itself a fault. Report `processStateReason` (documented
  codes: 0=suspended manually, 1=suspended due to an uncaught fault, 2=suspended at a BPEL suspend
  activity, 7=migration error, 8=migration warning, 20=pre-migration copy) and stop. A plain
  `resume_process` call is a separate action outside this composite's tool set — tell the user that,
  do not attempt it here.
- `processState == FAULTED` **and** `processStateReason` indicates a deliberate termination (a
  `processTerminated` fault, the way `terminate_process` surfaces) → report this as an **intentional
  termination**, not an execution failure. Stop. Do **not** offer retry/skip — there is no faulted
  *activity* to retry or skip; the instance was cancelled outright.
- `processState == FAULTED` for any other reason → genuine fault. Go to Procedure step 4 (triage),
  then step 5 (gated retry/skip).
- `processState == TERMINATED` → the enum lists this value, but in observed behavior a terminated
  instance surfaces as `FAULTED` + `processTerminated` instead (see above), so this branch should not
  actually occur. If it ever does, treat it exactly like the deliberate-termination branch: report,
  stop, no retry/skip.
- Poll ceiling reached while still `RUNNING` → report "not yet complete" with the `processId`; stop.

## Guardrails
- `resume_process_with_fault_retry` and `resume_process_with_fault_skip` are **mutating** — they
  change the running state of a live process instance. Never call either from inside the poll loop,
  never call either automatically after triage. Call one only after the user explicitly confirms,
  and only the one they asked for.
- **Known limitation — no faulted-step drill-down on this server.** There is no tool here that
  returns *which specific BPEL activity/fault detail* caused a fault beyond what
  `get_process_detail` + the condensed `get_process_log` show; that finer-grained drill-down exists
  only on the newer `/runtime/v1` execution engine, which this server does not expose. Say this
  plainly in the triage summary — do not imply a deeper root-cause lookup happened when it didn't.
- **Param-name mismatch — same value, different field name.** `get_process_state`,
  `get_process_log`, `resume_process_with_fault_retry`, and `resume_process_with_fault_skip` all take
  the process instance id as the **path** parameter `id`. `get_process_detail` and `list_alarms`
  take the identical value as the **query** parameter `processId`. Always bind the one `processId`
  the user gave you, but under the field name each tool actually declares — sending `id` to
  `get_process_detail` or `processId` to `get_process_state` is a misbinding, not a valid variant.
- Never fabricate a `processState`, `processStateReason`, or log line. If a call fails, say so and
  stop rather than guessing what it would have returned.
- The poll loop is hard-bounded at 60 attempts / 30 minutes wall-clock. Never exceed it.

## Failure handling & recovery
- **`get_process_state` fails** (transient/network): treat as one missed poll tick, not an abort —
  wait for the next backoff interval and try again. If it fails on 3 consecutive ticks, stop and
  report the failure rather than continuing to spin.
- **`get_process_detail` fails**: this is the authoritative call — do not fall back to classifying
  off `get_process_state`'s raw XML instead. Retry once immediately; if it fails again, stop and
  report the failure (do not report any `processState`, confirmed or guessed).
- **`get_process_log` fails during triage**: report the fault using `get_process_detail` alone
  (`processState` + `processStateReason`) and note the log could not be retrieved. Still proceed to
  ask about retry/skip — that decision does not depend on having the log.
- **`list_alarms` fails during triage**: non-essential; skip it and continue with whatever
  `get_process_detail`/`get_process_log` already returned.
- **`resume_process_with_fault_retry`/`resume_process_with_fault_skip` fails**: report the failure
  verbatim. The instance is left `FAULTED`, unchanged — this is safe to leave as-is. Do not
  auto-retry the mutating call; ask the user whether to try again or investigate further first.
- **Terminal fault, non-terminated**: report `processState=FAULTED`, `processStateReason`, and the
  triage summary; do not proceed to retry/skip without confirmation.

Idempotency: `get_process_state`, `get_process_detail`, `get_process_log`, and `list_alarms` are
read-only — safe to call any number of times. `resume_process_with_fault_retry` and
`resume_process_with_fault_skip` are **not** idempotent in effect (each call attempts to advance the
faulted instance again) — never re-issue one automatically after a success or an ambiguous result;
instead re-poll `get_process_detail` to observe the resulting state before deciding whether another
action is needed.

## Output on success
Return to the user: the `processId`, the terminal `processState` reached, `processStateReason` (if
any), and how many poll attempts / how long it took. Then, depending on which state it was:
- **COMPLETED** — confirmation the process finished.
- **COMPENSATABLE** — confirmation it finished and compensation is still available.
- **SUSPENDED** — the reason code and that resuming it is a separate action outside this skill.
- **FAULTED, deliberate termination** — confirmation it was intentionally terminated, not a failure.
- **FAULTED, genuine fault** — the triage summary (`get_process_detail` fields + condensed log
  excerpt + any pending alarms found) and, if the user confirmed an action, which of retry/skip was
  invoked and the post-action `processState` observed from the follow-up `get_process_detail` call.
- **Ceiling reached, still RUNNING** — "not yet complete" plus the `processId`, so the user can
  re-invoke this same playbook later.

## Worked example
> **Input:** `processId = "<process-id>"`
> 1. `get_process_state({ id: "<process-id>" })` → `state.any` shows `currentState=Executing`
>    (change-detection only — kept polling).
> 2. `get_process_detail({ processId: "<process-id>" })` → `processState = "RUNNING"` → loop,
>    wait 5s.
> 3. Tick 2: `get_process_state` → still `Executing`; `get_process_detail` → still `RUNNING` → wait
>    10s.
> 4. Tick 3: `get_process_state` → `currentState=Faulted`; `get_process_detail` →
>    `processState = "FAULTED"`, `processStateReason` does **not** indicate `processTerminated` →
>    genuine fault → exit loop, go to triage.
> 5. `get_process_log({ id: "<process-id>" })` → log shows the invoke activity `CallPricingAPI`
>    timed out.
> 6. `list_alarms({ processId: "<process-id>" })` → no pending alarms for this instance (rules
>    out a stuck timer).
> 7. Report triage: "Process <process-id> faulted at `CallPricingAPI` (timeout); no pending
>    alarms. Retry the call, or skip it and continue?" User replies: "retry it."
> 8. `resume_process_with_fault_retry({ id: "<process-id>" })` → 204.
> 9. `get_process_detail({ processId: "<process-id>" })` → `processState = "RUNNING"` again.
> **Returned:** "Process <process-id> faulted at CallPricingAPI after ~15s of polling; on your
> confirmation the fault was retried and the instance is running again. Re-run this playbook if you
> want it watched through to completion."
