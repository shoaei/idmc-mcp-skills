---
name: unpublish-taskflow-by-name
description: Use when the user asks to unpublish a Taskflow given only its name, e.g. "unpublish Taskflow1". Orchestrates list_taskflows, get_asset_path, unpublish_assets, get_unpublish_status. Triggers on "unpublish taskflow", "unpublish <name>".
---

# Unpublish a Taskflow by name

## Goal
The named Taskflow is `unpublished` in the org, confirmed by the final job state and by `list_taskflows`.

## Tools
`list_taskflows` -> `get_asset_path` -> `unpublish_assets` -> `get_unpublish_status` (poll) -> `list_taskflows` (confirm).

## Procedure
1. Call `list_taskflows`. Keep rows whose `DisplayName` matches the user's name (case-insensitive). If several match, list them (DisplayName, GUID, PublicationStatus) and ask the user which one. If none match, stop and say so.
2. Call `get_asset_path` with the chosen `GUID`. Read Project and optional Folder from `parentInfo`, plus the asset name and `documentType`.
3. Build `Explore/{Project}/{Folder}/{name}.TASKFLOW.xml`; omit the `{Folder}/` segment when there is no folder; use `documentType` for the type segment.
4. Call `unpublish_assets` with that single path in `assetPaths`. Keep the returned `jobId`.
5. Poll `get_unpublish_status` with `jobId` = that id (every few seconds) until `jobState` is `SUCCESS` or `FAILED`. Do not stop while it is `NOT_STARTED` or `IN_PROGRESS`.
6. Confirm: call `list_taskflows` and check the row's `PublicationStatus` is `unpublished`.
7. Report the final job state, each asset's `state`, and the confirmed `PublicationStatus`.

## Pitfalls
- `Name` is not `DisplayName`: duplicates get a suffix (e.g. `Taskflow1-1`); match the user's wording on `DisplayName`, then use the asset name from `get_asset_path` in the path.
- Names must not contain dots; nested folders are unsupported (path has one Project and at most one Folder).
- Never guess or reuse a Project/Folder: always take them from `get_asset_path` for that exact GUID, because the same name can exist in several projects.
- `list_taskflows` has no project/folder and no name filter; filter client-side.
- The tool sets the `Accept` header and the body type itself; do not pass them. The status tool's id parameter is `jobId`.
- Job states: `NOT_STARTED` and `IN_PROGRESS` are not final; `SUCCESS` and `FAILED` are final. Per-asset states: `SUCCESS`, `FAILED`.

## Failure handling
- Job `FAILED`: report each asset's `state` and any error text verbatim; do not retry blindly or alter the path.
- Asset not found / bad request on submit: the path is wrong; re-run `get_asset_path`, show the user the path used.
- Status still not final after a reasonable wait: report the last state and the job id so the user can check later.
