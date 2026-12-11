---
name: resolve-tenant-id-from-jwt
description: Use when any tool on this server needs a tenant id (a `tenantId` or `tenant_id` input) and the user did not supply one. Reads the `org_id` claim from the OAuth access token and uses it as the tenant id. Triggers on "tenantId", "tenant_id", "which tenant", "my organization", "URN definitions for my org".
---

# Resolve tenant id from the OAuth JWT — orchestration playbook

## Goal
Whenever a tool needs a tenant id as input, fill it automatically from the `org_id` claim of the
caller's OAuth access token, so the user never has to look up or type it. In this platform the
token's `org_id` **is** the tenant id; the token carries no separate `tenant_id` claim.

## Tools this orchestrates
| Step | Tool | Key inputs | Key outputs used downstream |
|---|---|---|---|
| 1 | (none: read the access token's claims) | access token JWT | `org_id` claim → `tenant_id` |
| 2 | any tool on this server with a `tenantId` / `tenant_id` / `orgId` input | that input = `tenant_id` from step 1 | tool result returned to user |

Step 1 is a local decode, not a tool call. Step 2 uses a tool that already exists on the server.
This skill only supplies the input value; it adds no new capability.

## Inputs to collect first
- **The OAuth access token or its decoded claims.** If the client exposes the token (for example in
  the `Authorization: Bearer` header it sends, or a token cache), decode it. If the agent cannot
  see the token, ask the user for the decoded claims or the `org_id` value. Do not guess.
- **`tenantId` supplied by the user.** If the user gave one explicitly, use theirs and skip this skill.
- Precondition: the session is authenticated with OAuth (not a SESSION-id login) so a JWT exists.

## Procedure
1. **Locate the JWT.** Get the access token string: three base64url segments separated by `.`.
   If it is not three segments it is opaque and cannot be decoded; go to Failure handling.
2. **Decode the payload.** Base64url-decode the **middle** segment (add `=` padding to a multiple
   of 4) and parse it as JSON. Decoding only reads claims; it does not verify the signature, which
   the server does. See `reference/decode_jwt.md` for shell and jq one-liners.
3. **Read `org_id`.** Bind it as `tenant_id`. It must be a non-empty string.
4. **Check the token is live.** If `exp` is in the past, the token is expired; stop and ask the
   user to re-authenticate. Do not use an `org_id` from an expired token.
5. **Fill the input.** Pass `tenant_id` as the tool's `tenantId` / `tenant_id` input and call the tool.

## Decision points
- User supplied a tenant id → use theirs; do not decode.
- Payload has `org_id` → use it as `tenant_id`.
- Payload has `tenant_id` but no `org_id` → use `tenant_id` as is. (Not seen on this platform;
  handled for forward compatibility.)
- Payload has both and they differ → stop and ask the user which to use.
- Payload has neither → stop; see Failure handling.
- Tool input is named `orgId` (for example IPU, user or connection tools) → same value; pass `org_id`.
- Tool input is `parentOrgId` or `selectedOrgId` → **not** this skill's value. Do not fill these
  from the token; ask the user.

## Guardrails
- Never fabricate or reuse a remembered tenant id. Always derive it from the current token.
- Never print the full token, signature or refresh token to the user. Echo only `org_id`.
- Do not send the token anywhere except in the normal `Authorization` header the client uses.
- A mismatch between a user-supplied tenant id and the token's `org_id` is a stop-and-ask, since the
  server will scope access to the caller's own organization anyway.
- No loops in this playbook; there is nothing to poll or paginate.

## Failure handling & recovery
- **Token is opaque or not visible to the agent:** ask the user for the `org_id` and say why. Do not
  guess or borrow a value from another session.
- **Claims have no `org_id` / `tenant_id`:** stop and report that the token lacks a tenant claim.
- **Token expired:** ask the user to re-authenticate, then retry from step 1.
- **Tool returns 401/403 after a correct `org_id`:** report it; the caller may lack access to that
  organization. Do not retry with a different id.
Idempotency: decoding is side-effect free and safe to repeat. Whether the downstream call is safe
to re-run depends on that tool (for example `list_processes` is read-only, `terminate_process` is not).

## Output on success
Return the downstream tool's result, and state in one line which tenant it was run for, as
`org_id` (for example "Ran for organization 9tyx…G4g"). Do not return the token.

## Worked example
> **Input:** a tool on this server needs `tenantId` and the user gave none
> 1. Access token payload decodes to `{"org_id": "9tyxiMGElSignQJA8VsG4g", "aud": ".../caijobmanagement", "exp": 1791543400, ...}`
> 2. `exp` is in the future → bind `tenant_id = "9tyxiMGElSignQJA8VsG4g"`
> 3. `<tool>({ tenantId: "9tyxiMGElSignQJA8VsG4g", ... })` → tool result
> **Returned:** the tool result, prefixed "Ran for organization 9tyxiMGElSignQJA8VsG4g."
