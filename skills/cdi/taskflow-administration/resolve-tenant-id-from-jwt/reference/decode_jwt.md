# Decoding a JWT payload to read `org_id`

A JWT is `header.payload.signature`. Only the middle segment is needed. Decoding does not verify
the signature; the server verifies it.

## Shell with jq (macOS or Linux)
```
TOKEN='<access token>'
PAYLOAD=$(echo "$TOKEN" | cut -d. -f2 | tr '_-' '/+')
# pad to a multiple of 4
while [ $(( ${#PAYLOAD} / 4 * 4 )) -ne ${#PAYLOAD} ]; do PAYLOAD="${PAYLOAD}="; done
echo "$PAYLOAD" | base64 -d | jq -r '.org_id'
```
Use `base64 -D` on older macOS if `-d` is rejected.

## Fields expected in the payload
| Claim | Meaning |
|---|---|
| `org_id` | Organization id. Use as the tenant id. |
| `sub` | Opaque subject id of the user. |
| `aud` | The MCP server URL the token was issued for. |
| `iss` | Issuer, the authz-service. |
| `scope` | Granted scopes, for example `mcp:tools:read`. |
| `exp` / `iat` / `nbf` | Expiry, issued-at, not-before, in epoch seconds. |
| `client_id` | OAuth client that obtained the token. |

There is no `tenant_id` claim on the QA authz-service tokens; `org_id` fills that role.
