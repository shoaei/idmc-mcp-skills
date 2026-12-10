---
name: run-a-cai-process
description: Use when the user wants to run, invoke, or call a published CAI process by its API name and needs to know what input it expects. Orchestrates list_assets, get_process_openapi_spec, get_anonymous_process_openapi_spec, run_process, run_anonymous_process. Triggers on "run this process", "invoke Process1", "call my CAI API", "what inputs does this process take", "what does this process expect", "trigger the process with this data".
---

# Run a CAI process — orchestration playbook

## Goal
End state: a published CAI process has been started with an input payload that matches the
process's own OpenAPI contract, the caller has seen the process's reply, and the caller knows
whether the call used the user-scoped or the anonymous route. The process is never run before the
caller has confirmed the exact payload.

## Tools this orchestrates
| Step | Tool | Key inputs | Key outputs used downstream |
|---|---|---|---|
| 1 | `list_assets` | `$filter` on the display name | Guid, display name, **API Name**, project/folder, publication status |
| 2 | `get_process_openapi_spec` | `processName` | OpenAPI 3.0 document → request schema |
| 2' | `get_anonymous_process_openapi_spec` | `orgId`, `processName` | same, for anonymous processes |
| 3 | `run_process` | `processName`, optional `payload` | the process reply |
| 3' | `run_anonymous_process` | `orgId`, `processName`, optional `payload` | the process reply |
| 4 | `list_processes` / `get_process_state` / `watch-to-completion` | process id | optional follow-up for long-running processes |

All of these already exist. This skill only sequences and gates them.

## Inputs to collect first
- **Process API name** — the name the process is published under (for example `Process1`). It can
  differ from the display name the user sees in the designer. If the user only gave a display name
  or fragment, resolve it with `list_assets`.
- **Business input values** — collected after the spec is read, not before.
- **`orgId`** — only needed for anonymous processes. Ask for it only if the anonymous route is used.

## Procedure
1. **Resolve the name.** If the user gave an exact API name, skip to step 2. Otherwise call
   `list_assets` with `$filter=contains(name,'<what the user said>')` (add
   `startswith(documentType,'PROCESS')` to narrow to processes) and match the display name.
   - Use the asset's **API Name** as `processName`, never the display name.
   - Check the publication status; if the asset is not published, stop and say so.
   - If more than one asset matches (two processes can share a display name), show each with its
     project/folder, API Name and publication status, and ask which one. Never pick for the user.
   - If `list_assets` finds nothing, fall back to `search_deployed_processes`; it returns names as
     `{urn:screenflow:process:X}X`, so strip the `{urn:…}` prefix and use `X`.
   - Verify the resolved name in step 2: a successful spec call confirms it is a live process.
2. **Fetch the contract and decide the route.** Call BOTH spec tools, because the asset metadata
   does not say whether a process is anonymous and a scoped spec can succeed for an anonymous
   process:
   - `get_process_openapi_spec({ processName })` (user-scoped)
   - `get_anonymous_process_openapi_spec({ orgId, processName })` (anonymous)
   The `orgId` is the caller's own org id; if it is not known, ask for it.
   Classify with the **Route decision** table below, then read the request body schema from the
   spec of the chosen route: required fields, types, enums, nested objects, and whether the
   operation declares a request body at all.
3. **Build the payload.** Map the user's values onto the schema. Ask for every required field that
   is missing. Do not invent values and do not send fields the schema does not declare.
   If the operation takes no request body, run with no `payload`.
4. **Confirm before running.** Show the process name, the route (user-scoped or anonymous), and the
   exact payload. Running is not idempotent: a repeat starts another instance. Wait for an
   explicit yes.
5. **Run.** Call `run_process({ processName, payload })`, or for an anonymous process
   `run_anonymous_process({ orgId, processName, payload })`.
6. **Report.** Return the reply as is, then interpret errors per **Failure handling**.
   The reply carries no process instance id. If the user wants to track a long-running instance,
   find it with `list_processes` (filter by process name, newest first) and hand the id to
   `watch-to-completion`.

## Route decision
| Scoped spec | Anonymous spec | Route | Notes |
|---|---|---|---|
| OK | 403 | user-scoped (`run_process`) | The anonymous spec call returns an HTML 403 page. |
| OK | OK | anonymous (`run_anonymous_process`) | Seen live: the scoped spec also succeeds for an anonymous process, but a scoped run is refused. The anonymous spec's `servers` URL contains `/public/rt/<orgId>`. |
| 403 "Authentication is not enabled…" | OK | anonymous | |
| 404 on both | 404 on both | none | The name is wrong (often a display name used as the API name) or the process is not published. Go back to step 1. |
| 403 on both | 403 on both | none | The caller has no access. Tell the user. |

State the chosen route and the evidence (which spec calls succeeded) when asking for payload
confirmation.

## Decision points
- Run on the chosen route returns 403 "Authentication is not enabled for the SPI service" → the
  process is anonymous-only. Re-check the Route decision table; if the anonymous spec succeeded,
  use `run_anonymous_process`.
- Run returns 403 "User … not authorized to access service …" → the process is user-scoped and the
  current user has no run access. Do not retry on the anonymous route; tell the user to get access.
  A successful spec fetch does not prove run access.
- 404 on both routes → the name is wrong (often a display name used as the API name) or the process is not published. Go back to step 1.
- Spec declares no request body → run with no `payload`.
- Spec declares a body but the user supplies nothing → ask; never send an empty object to satisfy it.

## Guardrails
- Never run a process before the user has confirmed the payload.
- Never run the same process twice to "test" it; each call starts a real instance.
- Choose the route from the two spec calls, never to get around an authorization error: a "User …
  not authorized" 403 on a user-scoped process is never answered by trying the anonymous route.
- Do not put credentials or session ids in the payload.
- Do not guess field names; the spec is the only source for the input shape.

## Failure handling & recovery
- 400 from `run_*` → the payload does not match the schema. Re-read the spec, fix the offending
  field, confirm again, then retry once.
- 403 from `run_process` → the process is anonymous-only or the user lacks access. Apply the same
  split as in Decision points. Because step 2 already probed both routes, an anonymous-only 403
  here means the route decision was wrong: redo it.
- 5xx or timeout → do not blindly retry: the instance may already have started. Check
  `list_processes` for a recent instance before running again.
- Process replies but its state is faulted → hand off to `watch-to-completion` for triage.

## Output on success
- Process name and route used.
- The payload that was sent.
- The process reply.
- If applicable, the instance id found via `list_processes` and a note that `watch-to-completion`
  can follow it.

## Worked example
User: "Run Process10 with customer id 42."
1. `get_process_openapi_spec({ processName: "Process10" })` → schema requires `customerId` (integer).
2. Payload `{ "customerId": 42 }`; show it and ask to confirm.
3. User says yes → `run_process({ processName: "Process10", payload: { "customerId": 42 } })`.
4. Report the reply; offer to locate the instance via `list_processes`.
