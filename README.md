# IDMC MCP skills

This private repository supplies Agent Skills to the IDMC MCP platform.

## Where to upload

| MCP endpoint | Upload folder |
| --- | --- |
| `/mcp/mdm` | [MDM](skills/mdm), including [Reference 360](skills/mdm/reference-360) |
| `/mcp/adm` | [Administration](skills/adm) |
| `/mcp/cdg` | [Catalog](skills/cdg/catalog), [Marketplace](skills/cdg/marketplace), or [Access Control](skills/cdg/access-control) |
| `/mcp/cai` | [Application Integration](skills/cai) |
| `/mcp/cdi` | [Data Integration](skills/cdi) |
| `/mcp/clr` | [CLAIRE](skills/clr) |
| `/mcp/core` | [Core operator skills](skills/core). Keep these in the operator-only lane. |

## Add a skill

Create a skill folder under its lane or service. Put `SKILL.md` at the root of that folder. Match the directory name to `name` in `SKILL.md`.

Example: `skills/cdg/catalog/catalog-search/SKILL.md`.

For a managed provider, use one folder for that provider's skills. Point the provider's source URL at that folder. Add a provider subfolder if several providers share a service.

Keep each skill's Markdown references inside its folder. Keep credentials, tenant data, and executable files out of skill folders. Empty `.keep` files reserve upload folders in Git.

The repository already includes MDM skills for [model discovery](skills/mdm/data-model/mdm-data-model), [record lookup](skills/mdm/records/mdm-records), and [job monitoring](skills/mdm/jobs/mdm-jobs).
