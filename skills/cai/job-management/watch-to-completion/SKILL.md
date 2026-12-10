---
name: watch-to-completion
description: Poll a known Informatica CAI process instance for completion. Report its last confirmed state and summarize fault evidence when available. Use when the user asks to watch, wait for, or diagnose an existing CAI process instance.
---

# Watch a CAI process to completion

Use this read-only workflow on the CAI Job Management MCP. Monitor one process instance by its exact `processId` in the active IDMC account.

## Check the inputs

- Ask for the exact `processId` if you do not have it. A process name or the newest run is insufficient to identify an instance.
- If the user names an account, verify the active account before polling. Pass `expectedAccount` when the tool supports it.
- Use the tool names and input fields advertised by the connected CAI MCP. The tool names can include a provider prefix.

## Poll the instance

1. Call `get_process_detail` with `processId`. Read `processState` and `processStateReason` if the result includes them.
2. If the state is `RUNNING`, wait 5 seconds and check again. Double the wait after each check, up to 30 seconds.
3. Stop when you observe a state other than `RUNNING`. Report the state as returned. If the state is missing, report that you could not verify it.
4. Stop after 60 calls or 30 minutes, whichever comes first. If you cannot wait or call again, report the last confirmed state and stop.
5. For a transient read error, wait and retry within the same limits. Stop after three consecutive read errors. Report an access error immediately.

## Report the result

- Give the instance ID, last verified state, and state reason if available. Include elapsed time or the number of checks when known.
- For a fault, call `get_process_log` with `id` set to the same instance ID. Use `list_alarms` with `processId` only if a timer is relevant. Summarize the observed evidence and identify any unavailable details.
- If the state reason indicates an intentional termination, report the termination. For a suspended instance, report the suspension.
- If the time or call limit expires, state that completion remains unverified. Include the last verified state and when you checked it.

Use read-only tools throughout this skill. Process execution, retry, skip, resume, and termination are outside this workflow.
