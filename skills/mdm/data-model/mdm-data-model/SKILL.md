---
name: mdm-data-model
description: Inspect the Business 360 tenant data model, including entities, relationships, hierarchies, and source systems. Use for read-only model discovery.
---

# Inspect the MDM data model

Use this skill when you need to discover or inspect Business 360 model definitions. Use only read tools. Do not configure or change model assets.

## Workflow

1. Start with `be_list_entities`. It returns normalized entity summaries. It excludes system entities by default.
2. Use `nameContains`, `idPrefix`, `limit`, or `skip` only when they help narrow the list. Use an exact returned `businessEntity` with `be_get_entity_details` to inspect one entity.
3. For a broad snapshot, use `mdm_get_tenant_datamodel` with `detail: "summary"`. Use `detail: "full"` only for a focused set of exact entity identifiers returned by `be_list_entities`. The full view is bounded and accepts up to 50 unique entities.
4. Use `mdm_get_entity_metadata` only when the normalized entity view omits a detail you need. It returns raw UI metadata.
5. For related model definitions, use `rel_list_relationships` then `rel_get_relationship_details`; `hier_list_hierarchies` then `hier_get_hierarchy_details`; or `src_list_source_systems` then `src_get_source_system_details`.
6. Each detail call needs an identifier from its matching list tool. Relationship and hierarchy details accept `guid`, `id`, or `name`. Source-system details accept the same fields. Supply at least one field.

## Tool inputs

- `be_list_entities`: optional `includeSystemEntities`, `idPrefix`, `nameContains`, `limit`, and `skip`.
- `be_get_entity_details`: required `businessEntity`.
- `mdm_get_tenant_datamodel`: optional `detail` (`summary` or `full`) and `entities` (exact entity identifiers; maximum 50 unique values).
- `mdm_get_entity_metadata`: required `businessEntity`.
- `rel_list_relationships`: optional `includeSystemAssets`.
- `rel_get_relationship_details`: at least one of `guid`, `id`, or `name`.
- `hier_list_hierarchies`: no input.
- `hier_get_hierarchy_details`: at least one of `guid`, `id`, or `name`.
- `src_list_source_systems`: optional `idPrefix`, `nameContains`, `limit`, and `skip`.
- `src_get_source_system_details`: at least one of `guid`, `id`, or `name`.

Use the returned internal identifiers as supplied. Do not infer identifiers from display labels. Do not treat relationship type definitions as runtime links.

Keep tenant metadata in the current task only. Do not copy it to files, logs, examples, or external services.
