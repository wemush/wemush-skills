---
name: wemush-grow-logging
description: Use when someone wants to log a check, reading, photo, contamination note or grow-stage change on one or many WeMush specimens, or to move, delete or restore a specimen observation that was logged on the wrong specimen.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) with specimens:read and specimens:write.
metadata:
  author: wemush
  version: "2.1.0"
  documentation: https://wemush.com/docs/mcp
---

# WeMush Grow Logging

Day-to-day logging on specimens: the daily walk through the grow room, a colonization
estimate, a temperature reading, a photo, a contamination note. These are specimen
observations. Research-project observations are separate (`create_observation`, see
`wemush-mycology-assistant`), though a specimen observation can also feed a project.

## Find the specimens first

- By label or code: `batch_get_specimens` with `identificationCodes` (up to 50) or
  `get_specimen_details` with `identificationCode`.
- By what they are: `list_my_specimens` filtered by `status`, `type`,
  `colonizationStatus`, `strainId`, `search` or `enrolledInProjectId`, with
  `groupBy` strain, status or type.

Confirm the set with the user when their words could match more than they mean.

## One specimen

`record_specimen_observation` needs `specimenId` and `observationType`, one of NOTE,
PHOTO, STATUS_CHANGE, MEASUREMENT, LOCATION_UPDATE, ENVIRONMENTAL, GENERAL,
CONTAMINATION or INSPECTION. Optional: `content`, `temperature`, `humidity`, `ph`,
`measurementValue` with `measurementUnit`, `imageUrl`, `metadata`, a lifecycle
`status`, a `colonizationStatus`, and `linkToProjectId` to also count it in a project
the user is enrolled in. Any observation completes the specimen's due growth checks.

## Many specimens at once

`bulk_record_observations` records the same observation on up to 100 specimens chosen
by `ids` and/or `identificationCodes`, e.g. "all 12 jars clean, 60% colonized". Use
`dryRun: true` to preview. Specimens whose status change is illegal are skipped with
their allowed transitions listed. Each committed call records new observations, so
never resend it to "make sure".

## How grow stages move

Grow stage (`colonizationStatus`) is UNINOCULATED, COLONIZING, FULLY_COLONIZED,
FRUITING, HARVESTED or CONTAMINATED. INOCULATED is accepted and stored as COLONIZING.

If you do not set a stage, a MEASUREMENT with `measurementUnit: "percent"` is read as a
colonization estimate: any value above 0 moves a never-staged or inoculated specimen
to COLONIZING, and 100 moves a colonizing one to FULLY_COLONIZED. A specimen
explicitly marked UNINOCULATED (prepared) is not moved. Other measurements never
change the stage.

- Use a different unit, such as `"percent_moisture"`, for percentages that are not
  colonization.
- Dry runs of `bulk_record_observations` do not preview these stage moves, and
  `undo_bulk_operation` does not revert them; the result lists them in
  `stageAdvanced`. Tell the user before committing a percent reading in bulk.

Lifecycle `status` is separate: PLANNED, ACTIVE, CONTAMINATED, EXHAUSTED, ARCHIVED or
TRANSFERRED. Nothing moves back to PLANNED. Receive pre-registered PLANNED stock by
setting ACTIVE.

## Fixing a mistake

- **Wrong specimen:** `move_specimen_observation` with `observationId` and
  `targetSpecimenId` or `targetIdentificationCode`. It moves the whole observation, or
  only some photos with `photoIndexes` (as a new PHOTO observation). Culture-check
  records and research-dataset observations can only have their photos moved.
- **Should not exist:** `delete_specimen_observation`, or remove one photo with
  `photoIndex`. Culture-check records stay; their photos can be removed.
- **Undo either:** `undo_observation_correction` with the `undoToken` from a committed
  whole move or delete, within 30 minutes. A photo-only move has no token; move the
  photos back instead.

All three default to `dryRun: true`. Show the preview, then repeat with
`dryRun: false` once the user agrees.

## Example: the morning check

User: "Jars WM-101 to WM-112 look clean, about 60 percent. WM-107 has green spots."

1. `batch_get_specimens` with the 12 codes to confirm they exist and see their stage.
2. `bulk_record_observations` for the 11 clean jars with `observationType:
   "MEASUREMENT"`, `measurementValue: 60`, `measurementUnit: "percent"`,
   `content: "Clean, about 60% colonized"`, `dryRun: true`; show the preview, then
   commit.
3. `record_specimen_observation` on WM-107 with `observationType: "CONTAMINATION"`
   and the user's description. Do not set a status unless they ask.
4. Offer `triage_contamination` on WM-107 (see `wemush-grow-health`).
