---
name: resolve-session-identity-from-jwt
description: Use when a tool on this server needs the calling user's identity and the user did not supply it - the Job `executeAs` user id, the Schedule or Job `orgId`, the `deploymentGroupId` input of get_taskflow_internal_url, or the user name. Reads the user_id, org_id, deploymentGroupId and user_name claims from the session token (IDS-SESSION-ID, itself a JWT). Triggers on "executeAs", "run as", "orgId", "deploymentGroupId", "my user id", "who am I", "schedule a taskflow".
---

# Resolve the session user identity from the session JWT - orchestration playbook

## Goal
Whenever a scheduling tool needs the caller's own identity, fill it from the claims of the
caller's session token so the user never has to look up or type 22-character ids. End state: the
agent holds a verified `user_id`, `org_id`, `deployment_group_id` and `user_name` for this session.

## Which skill to use
| Situation | Skill |
|---|---|
| Session is an IDS session login (IDS-SESSION-ID header), and you need a user id, org id, deployment group or user name | this skill |
| Session is an OAuth 2.1 login (bearer access token) and you only need the tenant id | `resolve_tenant_id_from_jwt` (reads `org_id`; the OAuth token has `sub`, not `user_id`) |
| You need `executeAs` for a Job | this skill, always. `sub` from an OAuth token is not a substitute |

Both tokens are JWTs and both carry `org_id`. Only the session token carries `user_id`,
`user_name` and `deploymentGroupId`.

## Tools this orchestrates
| Step | Tool | Key inputs | Key outputs used downstream |
|---|---|---|---|
| 1 | (none: read the session token's claims) | session token JWT | `user_id`, `org_id`, `deploymentGroupId`, `user_name` |
| 2 | `get_taskflow_internal_url` | `deploymentGroupId` from step 1 | service URL used when creating a Job |
| 3 | `create_schedule` / `assign_taskflow_to_schedule` | `org_id` as `orgId` (both), `user_id` as `executeAs` (assign only) | created schedule / job attaching the Taskflow |

Step 1 is a local decode, not a tool call. This skill only supplies input values; it adds no
capability. The playbook that consumes them is `schedule_a_taskflow`.

## Inputs to collect first
- **The session token**, if the client exposes it (for example the `IDS-SESSION-ID` header the
  client sends). It is three base64url segments separated by `.`.
- **If the agent cannot see the token** (typical in an a2e MCP session, where the platform adds the
  header and never shows it to the model): ask the user to paste either the session token or, safer,
  just the four decoded values (`user_id`, `org_id`, `deploymentGroupId`, `user_name`). Tell the user
  how to get them (see `reference/decode_session_jwt.md`). Do not guess and do not borrow values
  from another session or from a previous job.
- **Values supplied by the user** take precedence over decoding, except for `executeAs`; see Guardrails.

## Procedure
1. **Locate the token.** Look for the session token string. If it is not three dot-separated
   segments it is opaque; go to Failure handling.
2. **Decode the payload.** Base64url-decode the **middle** segment (convert `-_` to `+/`, pad with
   `=` to a multiple of 4) and parse it as JSON. This only reads claims; it does not verify the
   signature (ES256), which the server does. Recipe in `reference/decode_session_jwt.md`.
3. **Read the claims** and bind:
   - `user_id` (22 characters) -> `user_id`. This is the value used as Job `executeAs`.
   - `org_id` -> `org_id`. Used as the Schedule and Job `orgId`.
   - `deploymentGroupId` -> `deployment_group_id`. Input of `get_taskflow_internal_url`.
   - `user_name` -> `user_name`. Display only; the scheduler stamps it as `createdBy` itself.
4. **Check the token is live.** If `exp` (epoch seconds) is in the past, stop and ask the user to
   log in again. Session tokens last about 30 minutes.
5. **Sanity-check shapes.** `user_id` and `org_id` must be non-empty strings. If the token also has
   `current_org_id` or `user_org_id` and they differ from `org_id`, stop and ask which organization
   the schedule belongs to.
6. **Hand over** the four values to the calling playbook. Echo only `org_id`, `user_name` and the
   fact that `user_id` was resolved (shortened form such as the first 4 characters).

## Decision points
- Token visible and decodes -> use its claims.
- Token not visible -> ask the user for the token or the decoded values.
- `deploymentGroupId` claim absent but the user knows it -> ask the user for it; do not invent one.
- `deploymentGroupId` absent and unknown -> `get_taskflow_internal_url` cannot be called; stop and
  report, do not hand-build a service URL.
- User asks to run the job as someone else -> refuse this skill's value substitution; see Guardrails.
- Tool input named `parentOrgId` or `selectedOrgId` -> not this skill's value; ask the user.

## Guardrails
- **`executeAs` must always be the session `user_id`.** Never pass a login name, a display name,
  another user's id or an OAuth `sub`. The scheduler accepts any non-empty string here and will
  happily store a wrong one, so a bad value fails silently later when the job runs under the wrong
  or a non-existent user.
- **Never print, log or echo the full token or the `unique_id` claim** (a password-derived hash).
  Do not copy the token into tool arguments, notes, files or summaries. Redact it in any error
  you report.
- Never fabricate, reuse a remembered id, or carry an id between sessions or users.
- Do not send the token anywhere except in the header the client already uses.
- Decoding is read-only and offline. No loops, nothing to poll.

## Failure handling & recovery
- **Token opaque or not visible:** ask the user as described above. Say why: the platform keeps the
  session token out of the model's view.
- **Claims lack `user_id` or `org_id`:** the token is not an IDS session token (perhaps an OAuth
  token). Tell the user and, if only the tenant id is needed, use `resolve_tenant_id_from_jwt`;
  otherwise ask for the user id.
- **Token expired:** ask the user to log in again, then retry from step 1.
- **A later call returns 401/403:** report it; do not retry with a different id.
Idempotency: fully repeatable and side-effect free.

## Output on success
One line in the form "Identity resolved for user `<user_name>` in organization `<org_id>`
(deployment group resolved)." Never return the token or `unique_id`.

## Worked example
> **Input:** the user says "schedule my taskflow daily"; the agent needs `executeAs` and `orgId`
> 1. The client does not show the session header, so the agent asks: "Please paste your session
>    token, or only these four values from it: user_id, org_id, deploymentGroupId, user_name."
> 2. The user pastes a token. Payload decodes to
>    `{"user_id": "aRfm...XE5", "org_id": "9tyx...G4g", "user_name": "jdoe", "deploymentGroupId": "...", "exp": 1791543400, ...}`
> 3. `exp` is in the future. Bind `user_id`, `org_id`, `deployment_group_id`, `user_name`.
> 4. Reply to the user: "Identity resolved for user jdoe in organization 9tyx...G4g." The token is
>    not repeated.
> 5. Continue with `schedule_a_taskflow` step 3 using these values.
