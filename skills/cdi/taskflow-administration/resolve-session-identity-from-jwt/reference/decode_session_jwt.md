# Decoding the session token to read identity claims

The IDS session id (the `IDS-SESSION-ID` value) is a JWT signed with ES256:
`header.payload.signature`. Only the middle segment is needed. Decoding does not verify the
signature; the server verifies it.

## Shell with jq (macOS or Linux)
Keep the token in a variable that is not echoed, and print only the claims you need.
```
TOKEN='<session token>'
PAYLOAD=$(echo "$TOKEN" | cut -d. -f2 | tr '_-' '/+')
while [ $(( ${#PAYLOAD} / 4 * 4 )) -ne ${#PAYLOAD} ]; do PAYLOAD="${PAYLOAD}="; done
echo "$PAYLOAD" | base64 -d | jq '{user_id, org_id, deploymentGroupId, user_name, exp}'
```
Use `base64 -D` on older macOS if `-d` is rejected. Never print the whole payload: it contains
`unique_id`, a password-derived hash.

## Claims expected in the payload
| Claim | Meaning | Used for |
|---|---|---|
| `user_id` | 22-character id of the logged-in user | Job `executeAs` |
| `org_id` | Organization id | Schedule and Job `orgId` |
| `deploymentGroupId` | Deployment group of the organization. Not present in every token; if absent, ask the user | input of `get_taskflow_internal_url` |
| `user_name` | Login name | display only |
| `current_org_id`, `user_org_id`, `parent_org_id`, `org_name` | Org context | sanity check only |
| `effective_roles`, `effective_privileges_lw` | Roles and privileges | not needed |
| `exp`, `iat`, `jti` | Expiry, issued-at, token id | liveness check |
| `iss`, `aud`, `client_id` | Identity service, `idmc_app` | not needed |
| `unique_id` | Password-derived hash | never read, never log |

There is no `sub` claim. The `user_id` equals the `id` returned by the login response.

## Asking the user for the values
If the agent cannot see the token, suggest one of these:
1. Paste the session token (the agent decodes it and discards it).
2. Decode it yourself with the snippet above and paste only `user_id`, `org_id`,
   `deploymentGroupId`, `user_name`.
The browser developer tools also show it as the `IDS-SESSION-ID` request header or cookie on any
call to the platform.
