---
name: wemush-specimen-batches
description: Use when someone wants to register new root specimens (preview), create child specimens from a WeMush parent (plate to jars, jars to bags), change or archive many specimens at once, put specimens into research experiment groups, or undo a bulk specimen change from the last 24 hours.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) with specimens:read and specimens:write; experiment groups also need research:write.
metadata:
  author: wemush
  version: "2.1.0"
  documentation: https://wemush.com/docs/mcp
---

# WeMush Specimen Batches

Changes that touch many specimens in one call. Every tool here supports a dry run.
Always preview, show the user the counts and any rejected specimens, and commit only
after they agree. Keep the `operationId` from a committed call; it is the way back.

## New root specimens (preview)

> **Preview.** `create_specimen` is not enabled for every WeMush account yet and only
> appears in `tools/list` where it is. If it is missing, tell the user it isn't
> available on their account yet.

`create_specimen` registers 1 to 25 new ROOT specimens with no parent: a spore print,
a syringe, a purchased culture or a wild clone. For children of an existing specimen
use `derive_specimens` instead.

- Needs `type` and `strainId` (a catalog strain, the user's own, or one of their
  organizations'). Find it with `search_strains`.
- Optional `organizationId` (default: the user's first active organization, else
  personal), `visibility` (PRIVATE by default), `name` (suffixed -001, -002 when
  `count` is over 1), location, notes, dates, media recipe, container and quantities.
- `status: "PLANNED"` pre-registers stock that hasn't arrived; move it to ACTIVE when
  it does.
- New specimens count against the user's tier limit. A dry run consumes no codes; each
  committed call creates new specimens, so never resend it.

## Derive children from a parent

`derive_specimens` creates children from one parent, chosen by `parentId` or
`identificationCode`.

- One group: `type` and `count` (1 to 50), plus optional container, location, notes,
  media recipe, quantities and `namePrefix`.
- A plan: `groups` with up to 20 groups and 100 children in total, created in one
  transaction. Each group has its own `type`, `count` and options.
- The parent must be ACTIVE, or PLANNED to plan a round before the stock arrives
  (children are then PLANNED and uninoculated).
- Children inherit the parent's strain, organization and visibility (capped at
  ORGANIZATION unless a group sets PUBLIC), are one generation deeper, start
  COLONIZING unless a group says otherwise, and get new identification codes.
- `parentStatusAfter` (EXHAUSTED, TRANSFERRED or ARCHIVED) moves the parent. Use it
  only when the user says the parent is used up.
- `orderRef` tags children with a store order number. It is a tracking tag only.
- Each committed call creates new specimens, so never resend it.

## Change many specimens

`bulk_update_specimens` applies one change to up to 100 specimens: status, location,
colonization status, container, visibility, media recipe, inoculation date,
quantities, a store order tag or an appended note.

- Select by `ids` and/or `identificationCodes`, or by a `filter` (status, type,
  strain, colonization status, location, container, organization, created dates).
- A filter write is two steps: the dry run returns a `confirmToken` valid about 10
  minutes; repeat the same filter and fields with it to commit. More than 100 matches,
  an expired token or a changed match set is refused with a fresh preview.
- Illegal status moves, inaccessible specimens and no-ops are reported per specimen.
- Visibility changes only apply to specimens the user owns, at most 25 per call.
  Leaving PUBLIC revokes share links; moving to PUBLIC publishes the specimen. Say
  this plainly before committing.
- Pass `reason` with status changes; it is kept in specimen history.

`bulk_archive_specimens` archives up to 100 specimens with an optional `reason`, by
the same selectors and the same two-step filter flow.

## Experiment groups

`assign_specimens_to_group` puts up to 100 specimens into groups of a project the user
is actively enrolled in, by `experimentGroupId` or `experimentGroupName`, or removes
them with `remove: true`. Per-specimen groups override the enrollment group, so one
grower can run control and treatment. It only works while the project is RECRUITING
or IN_PROGRESS. `get_group_comparison` then groups results by these assignments.

## Undo

`undo_bulk_operation` reverts a committed `bulk_update_specimens`,
`bulk_archive_specimens`, `derive_specimens` or `bulk_record_observations` call within
24 hours, once. It defaults to `dryRun: true`.

- A specimen is reverted only if every field the operation changed still holds the
  value it wrote; otherwise it is reported as conflicted and left alone.
- Undoing a derive restores the parent's status and archives (never deletes) children
  with no activity since.
- Recorded observations are not removed, colonization stages advanced by percent
  readings are not reverted, and revoked share links are not restored.

## Example: plate to grain

User: "Split plate WM-CP-250114-000001 into 8 quart jars and 2 LC syringes. The plate
is done."

1. `get_specimen_details` with that `identificationCode` to confirm it is ACTIVE.
2. `derive_specimens` with `groups: [{ type: "GRAIN_SPAWN", count: 8, containerFormat:
   "JAR", containerSize: "SIZE_QUART" }, { type: "LIQUID_CULTURE", count: 2,
   containerFormat: "SYRINGE" }]`, `parentStatusAfter: "EXHAUSTED"`, `dryRun: true`.
3. Show the 10 children and the parent change, commit after the user agrees, and give
   them the new codes and the `operationId` for a 24-hour undo.
