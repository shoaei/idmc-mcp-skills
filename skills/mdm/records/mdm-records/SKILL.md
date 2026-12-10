---
name: mdm-records
description: Search and read Business 360 master records, inspect source members, and create UI links. Use for read-only record lookup.
---

# Search and read master records

Use this skill to find and inspect records. Use only read tools. Do not create, update, merge, delete, restore, or purge records.

## Workflow

1. Use `ent_search_records` for a paged search. Start with the exact `businessEntity` identifier. The default query is `"*"`; the default page is 25 rows at offset 0.
2. Use `query` for full-text search, or `fields` for field-scoped search. The Search API accepts either `query` or `fields`, not both.
3. Use filters and sort paths that match the Search API field names. Only searchable, facetable, or filterable attributes are indexed. An unindexed field can return no hits or a filter error.
4. Read one result with `ent_get_record` using `businessEntity` and `businessId`. If you have source identifiers instead, use `ent_get_by_source_key` with `businessEntity`, `sourceSystem`, and `sourcePKey`.
5. Use `ent_list_source_members` with `businessEntity` and `businessId` when you need the contributing source keys and systems.
6. If the user needs a Business 360 link, use `mdm_open_record`. Use `mdm_open_list` for a list link. For list links, use the same structured `filters`, `sort`, and `limit` used for the search.

## Tool inputs

- `ent_search_records`: required `businessEntity`; optional `query`, `limit` (maximum 1000), `offset`, `filters`, `sort`, `fields`, and `searchLocale`. Each filter has `comparator` and `fieldName`, with optional `fieldValue`, `fieldValueGroups`, and `operator`. Each sort has `fieldName` and optional `order` (`ASC`, `DESC`, `ASCENDING`, or `DESCENDING`).
- `ent_get_record`: required `businessEntity` and `businessId`; optional `showContentMeta`, `showPending`, and `skipLookup`. Keep `showPending` false for normal reads.
- `ent_get_by_source_key`: required `businessEntity`, `sourceSystem`, and `sourcePKey`; optional `showContentMeta`, `showPending`, and `skipLookup`. Keep `showPending` false for normal reads.
- `ent_list_source_members`: required `businessEntity` and `businessId`; optional `skipLookup`.
- `mdm_open_record`: required `businessEntity`, plus `businessId` or the pair `sourceSystem` and `sourcePKey`. Optional fields are `businessApplication` and `autoResolveApp`.
- `mdm_open_list`: required `businessEntity`; optional `businessApplication`, `autoResolveApp`, `filters`, `sort`, and `limit`.

An empty search does not prove that a record is absent. The queried field may not be indexed. Ask for a business ID or source key, or use a full read when available. Keep record payloads and identifiers in the current task only. Do not copy them to files, logs, examples, or external services.
