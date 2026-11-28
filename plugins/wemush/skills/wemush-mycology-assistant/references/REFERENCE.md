# WeMush MCP tool reference

The 50 tools the public WeMush MCP server (`https://wemush.com/mcp`) offers every user,
then 37 preview tools that are only enabled for some accounts so far.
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

## Preview tools

These 37 tools are in preview. They are not enabled for every account yet and only
appear in `tools/list` where they are. Names and behaviour may change before general
release. If one is missing, tell the user it isn't available on their account yet.

### Dashboard, forecasts and notifications (`wemush-grow-operations`)

| Tool | | Scope | Key parameters |
| --- | --- | --- | --- |
| `get_my_dashboard` | R | `analytics:read` | `organizationId`, `taskLimit` ≤ 50 |
| `get_upcoming_harvests` | R | `specimens:read` | `daysAhead` 1-90 (default 14), `actionType` |
| `get_specimen_forecasts` | R | `specimens:read` | `specimenId` or `identificationCode` |
| `list_my_notifications` | R | `profile:read` | `unreadOnly`, `category`, `priority`, `type`, `sinceDays`, `includeArchived`, paging |

### Organization metrics (`wemush-grow-operations`)

| Tool | | Scope | Key parameters |
| --- | --- | --- | --- |
| `get_production_goals` | R | `analytics:read`, PROFESSIONAL tier | `organizationId`, `status`, `limit` |
| `get_lab_scoreboard` | R | `analytics:read` | `organizationId`, `days` (default 30) |
| `get_contamination_analytics` | R | `analytics:read`, PROFESSIONAL tier | `days` (default 90), `includePatterns` |

### Grow operations and environment (`wemush-grow-operations`)

| Tool | | Scope | Key parameters |
| --- | --- | --- | --- |
| `list_my_grow_operations` | R | `specimens:read` | `status`, `limit` |
| `get_grow_operation_forecast` | R | `analytics:read` | `operationId` |
| `get_grow_bag_timeline` | R | `specimens:read` | `growBagId` or `trackingId` |
| `get_grow_room_environment` | R | `specimens:read` | `growRoomId`, `hours` (default 24) |
| `list_environmental_alerts` | R | `specimens:read` | `organizationId`, `mode` (active, history), `days`, `limit` |

### Workflows (`wemush-workflows`, `specimens:read` / `specimens:write`)

| Tool | | Key parameters |
| --- | --- | --- |
| `list_workflow_templates` | R | `category`, `search`, `limit`, `offset` |
| `get_workflow_template` | R | `templateId` |
| `list_my_workflow_instances` | R | `status`, `specimenId`, `due`, `includeSteps`, paging |
| `start_workflow` | W | `templateId`; `specimenId`, `anchorDate`. Dry run |
| `advance_workflow_step` | W | `workflowInstanceId`; `action` (complete, skip), `notes`, `expectedStepIndex`. Dry run |
| `cancel_workflow_instance` | W | `workflowInstanceId`. Default dry run |
| `reschedule_workflow_instance` | W | `workflowInstanceId`; `anchorDate`. Dry run |
| `create_workflow_template` | W | `name`, `steps` (1-50) or `forkFromTemplateId`; `organizationId`. Dry run |
| `revise_workflow_template` | W | `templateId`; `name`, `description`, `changeNotes`, `steps`. Dry run |
| `publish_workflow_template_version` | W | `templateId` (a version id), `action` (publish, revert), `targetVersionId` for revert. Default dry run |

### Check-ins and tracking templates (`wemush-workflows`)

| Tool | | Key parameters |
| --- | --- | --- |
| `manage_checkin_schedule` | W | `action` (create, bulkCreate, update, disable); `specimenId` or `specimenIds` ≤ 100, `observationType`, `frequency`, `schedules` ≤ 10, `scheduleId`. Dry run |
| `list_my_checkin_tasks` | R | `status` (pending, overdue), `limit` ≤ 100 |
| `complete_checkin_task` | W | `taskId`; `action` (complete, skip), content, measurement, `imageUrl`. Dry run |
| `list_tracking_templates` | R | `organizationId` |
| `apply_tracking_template` | W | `templateId`, `specimenId`; `startOffsetHours`. Replaces timelapse settings. Dry run |

### Creating specimens and catalog entries

| Tool | | Key parameters |
| --- | --- | --- |
| `create_specimen` | W | `type`, `strainId`; `count` 1-25, `organizationId`, `visibility`, `status` (ACTIVE, PLANNED), name, dates, container, quantities. Dry run |
| `create_strain` | W | `speciesId`, `name`; `visibility`, `organizationId`, `isHybrid`, `parentSpecies`, details. Dry run |
| `propose_species` | W | `genusId`, `name` (epithet); details. Dry run |

### Labels (`wemush-label-printing`, `specimens:read` / `specimens:write`)

| Tool | | Key parameters |
| --- | --- | --- |
| `get_label_design_options` | R | |
| `list_label_templates` | R | `kind` (system, personal, organization), `organizationId`, paging |
| `get_label_template` | R | `templateId` |
| `create_label_template` | W | `name`, `thermalPresetId` or `averyLayoutId`; `fields`, `qrPosition`, `qrFormat` (portal, compact, embedded), style, `standardId`, `scope`, `setAsDefault`. Dry run |
| `update_label_template` | W | `templateId`; any of the create keys. Dry run |
| `duplicate_label_template` | W | `templateId`; `name`, `scope`, `organizationId`. Dry run |
| `get_label_print_links` | R | specimens, `parentSpecimenId` or `growOperationId` (+ `bagIds`); `layout` (roll, sheet), `size` or `sheet`, `copies` 1-3 |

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
