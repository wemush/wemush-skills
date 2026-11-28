# WeMush MCP tool reference

The 50 tools the public WeMush MCP server (`https://wemush.com/mcp`) offers every user.
Parameters are summarized; the live input schema from `tools/list` is authoritative.
Everything acts on the signed-in user's own data or their active organizations'.

Legend: **R** read-only, **W** writes. Dry run means the tool takes `dryRun`;
"default dry run" means it previews unless you pass `dryRun: false`.

## Research projects (`research:read`, `research:write`)

| Tool | | Key parameters |
| --- | --- | --- |
| `list_research_projects` | R | `search`, `status`, `type` (PLATFORM_OFFICIAL, COMMUNITY), `visibility`, `targetStrainId`, `targetSpeciesId`, `includeEnrolled`, `limit` ≤ 100, `offset` |
| `get_research_project` | R | `id`, `includeProtocol`, `includeStats` |
| `enroll_in_project` | W | `projectId`; optional `experimentGroupId` or `experimentGroupName`, `participationMode` (ANONYMOUS default, ATTRIBUTED), `specimenIds`, `specimenAssignments`, `notes`. RECRUITING projects only |
| `get_my_enrollments` | R | |
| `withdraw_from_project` | W | `projectId`, `reason` |

## Research observations (`research:read`, `research:write`)

| Tool | | Key parameters |
| --- | --- | --- |
| `create_observation` | W | `projectId`, `observationType` (required); `outcome` (SUCCESS, PARTIAL_SUCCESS, CONTAMINATION, FAILURE, INCONCLUSIVE), readings, `content`, `imageUrl`, `specimenId`, `observedAt` |
| `list_my_observations` | R | `projectId`, `specimenId`, `observationType`, `outcome`, `startDate`, `endDate`, paging |
| `get_observation` | R | `id` |
| `update_observation` | W | `id`; content and readings. Only before it is verified |
| `delete_observation` | W | `id` |

## Project management (`research:manage`, organizers)

| Tool | | Key parameters |
| --- | --- | --- |
| `create_research_project` | W | `title`, `hypothesis` (≥ 20 characters); `description`, `experimentGroups`, `protocol`, dates, `targetSampleSize`, `visibility`. Starts DRAFT |
| `update_research_project` | W | `id`; editable fields, `protocol`, `experimentGroups` `add`/`update`/`remove`. After publish some fields lock (`INVALID_STATE`) |
| `publish_research_project` | W | `id` |
| `close_research_project` | W | `id`, `status` (COMPLETED, ARCHIVED, CANCELED) |
| `verify_observation` | W | `observationId`, `verified`, `notes` |
| `get_project_participants` | R | `projectId`, `experimentGroup`, `status` (active, completed, withdrawn), paging. Anonymized |

## Project analytics (`analytics:read`, RESEARCH tier)

| Tool | | Key parameters |
| --- | --- | --- |
| `get_project_analytics` | R | `projectId`, `startDate`, `endDate`, `includeTimeSeries`, `timeSeriesInterval` (day, week, month) |
| `get_outcome_breakdown` | R | `projectId`, `groupBy` (strain, specimenType, equipment, week, month), dates |
| `get_equipment_analysis` | R | `projectId`, `equipmentType`, `metric` (successRate, contaminationRate, avgTime) |
| `get_group_comparison` | R | `projectId`, `compareBy` (experimentGroup, strain, technique, region), `metric` (successRate, avgYield, contaminationRate, timeToCompletion), `minSampleSize` (default 5). Returns `isAvailable: false` with a reason when there isn't enough data |
| `get_research_trends` | R | `projectId`, `metric` (enrollments, observations, outcomes, activity), `interval`, `periods` ≤ 52 |

PUBLIC projects need at least 5 participants before aggregates show.

## Specimens (`specimens:read`, `specimens:write`)

| Tool | | Key parameters |
| --- | --- | --- |
| `list_my_specimens` | R | filters `status`, `type`, `colonizationStatus`, `strainId`, `search`, `enrolledInProjectId`; `view` (summary, full), `fields`, `groupBy` (strain, status, type) for counts, `limit` ≤ 100, `offset` |
| `get_specimen_details` | R | `id` or `identificationCode`; `includeWorkflow`, `includeObservations`, `includeAnalytics` |
| `batch_get_specimens` | R | up to 50 `ids` / `identificationCodes`; `includeObservations` 0-10 (default 3), `includeMetadata` |
| `get_specimen_lineage` | R | `id`, `direction` (ancestors, descendants, both), `depth` ≤ 10 |
| `get_specimen_history` | R | `specimenId`; `observationType`, dates, paging |
| `get_specimen_analytics` | R | `id`, `includePredictions`, `includeQualityScore`, `includeComparisons` |
| `record_specimen_observation` | W | `specimenId`, `observationType`; readings, `content`, `imageUrl`, `status`, `colonizationStatus`, `linkToProjectId` |
| `bulk_record_observations` | W | up to 100 `ids` / `identificationCodes`, `observationType`, readings, `status`, `colonizationStatus`, `linkToProjectId`. Dry run; returns `operationId` |
| `bulk_update_specimens` | W | up to 100 by `ids` / `identificationCodes` or `filter`; one change set; `reason`. Dry run; filter writes need `confirmToken`; returns `operationId` |
| `bulk_archive_specimens` | W | as above, plus `reason`. Dry run; returns `operationId` |
| `derive_specimens` | W | `parentId` or `identificationCode`; `type` + `count` or `groups` (≤ 20 groups, ≤ 100 children); `parentStatusAfter`. Dry run; returns `operationId` |
| `undo_bulk_operation` | W | `operationId` within 24 hours. Default dry run |
| `move_specimen_observation` | W | `observationId`, `targetSpecimenId` or `targetIdentificationCode`, `photoIndexes`. Default dry run; returns `undoToken` |
| `delete_specimen_observation` | W | `observationId`, `photoIndex`. Default dry run; returns `undoToken` |
| `undo_observation_correction` | W | `undoToken` within 30 minutes. Default dry run |
| `audit_specimens` | R | `checks`, `status`, `type`, `organizationId`, `staleDays`, `staleActiveDays`, `contaminatedGraceDays`, `limitPerCheck` |
| `triage_contamination` | R | `specimenId` or `identificationCode`, `windowDays` ≤ 90, `limit` ≤ 100 |
| `compare_specimens` | R | exactly one of `ids` (2-30), `parentId`, `strainId` (+ `type`) |
| `log_harvest` | W | `weight` (g) and one of `growBagId`, `trackingId`, `specimenId`; `quality`, `flushNumber`, `harvestDate`, `finishBag`, `markSpecimenHarvested`, `notes`. Dry run |
| `bulk_log_harvests` | W | `entries` (1-100, each like `log_harvest`). Dry run |

## Experiment groups (`research:write`)

| Tool | | Key parameters |
| --- | --- | --- |
| `assign_specimens_to_group` | W | `projectId`, `assignments` (≤ 100: `specimenId` + `experimentGroupId` or `experimentGroupName`, or `remove: true`). Dry run. RECRUITING or IN_PROGRESS projects only |

## Catalog (`catalog:read`)

| Tool | | Key parameters |
| --- | --- | --- |
| `search_strains` | R | `query` (required), `speciesId`, `limit` ≤ 50 |
| `search_species` | R | `query` (required), `limit` ≤ 50 |
| `get_strain_details` | R | `id`, `includeGrowthParameters`, `includeSpecies` |
| `get_species_details` | R | `id`, `includeGenus`, `includeStrains` |
| `recommend_strains_for_skill_level` | R | PROFESSIONAL tier. `preferredDifficulty`, `goals`, `availableEquipment`, `speciesFilter`, `excludeStrainIds`, `includeWorkedWith`, `limit` ≤ 20 |

## Profile and activity

| Tool | | Key parameters |
| --- | --- | --- |
| `get_user_skill_profile` | R | `profile:read` |
| `get_my_research_profile` | R | `profile:read` |
| `get_research_activity_feed` | R | `research:read`. `projectId`, `activityTypes` (observation, enrollment, milestone, announcement), paging |

## Shared values

- `observationType`: NOTE, PHOTO, STATUS_CHANGE, MEASUREMENT, LOCATION_UPDATE,
  ENVIRONMENTAL, GENERAL, CONTAMINATION, INSPECTION.
- Specimen `status`: PLANNED, ACTIVE, CONTAMINATED, EXHAUSTED, ARCHIVED, TRANSFERRED.
- `colonizationStatus`: UNINOCULATED, COLONIZING (INOCULATED is an alias),
  FULLY_COLONIZED, FRUITING, HARVESTED, CONTAMINATED.
- Specimen `type`: CULTURE_PLATE, SLANT, TISSUE_CULTURE, SPORE_SYRINGE, SPORE_PRINT,
  SPORE_SWAB, LIQUID_CULTURE, LIQUID_CULTURE_BROTH, GRAIN_MASTER, GRAIN_SPAWN,
  GRAIN_BAG, FRUITING_BLOCK, FRUITING_BAG, SUBSTRATE_BLOCK, BULK_SUBSTRATE,
  LIVE_SAMPLE, DRIED_SAMPLE, OTHER.
- Project `status`: DRAFT, RECRUITING, IN_PROGRESS, COMPLETED, ARCHIVED, CANCELED.
- Harvest `quality`: A_GRADE, B_GRADE, C_GRADE, REJECT, CONTAMINATED, UNKNOWN.

## Prompts

| Prompt | Arguments |
| --- | --- |
| `analyze_cultivation` | `specimenId` |
| `research_project_overview` | `projectId` |
| `strain_comparison` | `strainIds` (comma-separated) |
| `troubleshoot_cultivation` | `symptom`; optional `specimenType`, `species` |
| `summarize_research_activity` | optional `timeframeDays` (default 30) |

## Resources

| URI | Content |
| --- | --- |
| `wemush://guides/cultivation-best-practices` | Cultivation guide (Markdown) |
| `wemush://guides/research-glossary` | Mycology and research terms (Markdown) |
| `wemush://user/research-profile` | The user's research profile (JSON) |

## Results and errors

Success: `{ "success": true, "data": … }`. Failure:
`{ "success": false, "error": { "code", "message", "details" } }`.

| Code | Meaning |
| --- | --- |
| `UNAUTHORIZED` | Not signed in, or the token expired |
| `FORBIDDEN` | Missing scope, no access, or `details.errorType: "TIER_REQUIRED"` with the needed tier |
| `NOT_FOUND` | No such record the user can see |
| `VALIDATION_ERROR` | Input failed the schema or a business rule |
| `CONFLICT` | The record changed in a way that blocks the write |
| `INVALID_STATE` | The record's state doesn't allow this, e.g. a DRAFT or locked project |

Over 120 requests a minute per user, the server answers HTTP 429.
