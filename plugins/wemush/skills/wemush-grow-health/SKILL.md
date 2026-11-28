---
name: wemush-grow-health
description: Use when someone asks what needs attention across their WeMush specimens (stale, overdue, inconsistent or missing data), or when a specimen is or may be contaminated and they need to know which related specimens are at risk.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) with specimens:read; applying fixes needs specimens:write.
metadata:
  author: wemush
  version: "2.1.0"
  documentation: https://wemush.com/docs/mcp
---

# WeMush Grow Health

Two read-only tools find problems, and hand back ready-made fixes as dry-run payloads.
Nothing changes until the user agrees and you send a fix yourself.

## Audit specimens

`audit_specimens` scans up to 2,000 of the user's most recent non-archived specimens
(own and active organizations) and groups findings by check, most severe first:

- `active_but_contaminated`, `contaminated_not_archived` (after
  `contaminatedGraceDays`, default 3)
- `past_colonization_window`
- `stale_no_recent_observation` (`staleDays`, default 14) and `stale_active` (no
  observation and no update for `staleActiveDays`, default 60)
- `implausible_dates`, `missing_strain`, `missing_inoculation_date`,
  `missing_location`
- `colonization_status_mismatch`, `spent_not_archived`, `orphaned_parent`

Narrow it with `checks`, `status`, `type` or `organizationId`, and cap the listing per
check with `limitPerCheck` (totals stay complete). Bulk fixes arrive as
`bulk_update_specimens` or `bulk_archive_specimens` arguments with `dryRun: true`.

When you report an audit, lead with the counts that need action, then offer the fixes
one check at a time. Do not archive in bulk without the user's yes.

## Contamination triage

`triage_contamination` takes one seed, by `specimenId` or `identificationCode`, whether
or not it is already marked CONTAMINATED. It returns a ranked `atRisk` list with a
risk score and the relation for each:

- ancestors (a possible source), siblings and descendants
- specimens on the same media recipe, or the same strain and location, created within
  `windowDays` of the seed (default 14, up to 90)
- specimens sharing a batch or lab run

Its `suggestedActions` are dry-run `bulk_update_specimens` (append a note) and
`bulk_record_observations` (an inspection note) payloads. It never suggests a status
change, because there is no quarantine status; marking specimens CONTAMINATED or
archiving them is the user's call.

## Digging into one specimen

- `get_specimen_history`: the specimen's observations over time, filterable by type and
  date.
- `get_specimen_lineage`: ancestors and descendants.
- `get_specimen_analytics`: the specimen's own metrics.
- `get_specimen_details` with `includeObservations`, `includeWorkflow` or
  `includeAnalytics`.
- `compare_specimens` to see whether one sibling is an outlier (see
  `wemush-harvests`).
- The `troubleshoot_cultivation` prompt walks through a symptom.

## Example: green spots on a jar

User: "WM-107 has green spots. What else should I check?"

1. `triage_contamination` with `identificationCode: "WM-107"`.
2. Summarize the top of the list by relation, e.g. "the parent plate, 3 siblings from
   the same transfer, and 2 jars on the same grain batch".
3. Offer the suggested inspection notes as a dry run. If the user wants to mark
   specimens CONTAMINATED or archive them, use `wemush-specimen-batches` with a dry
   run first.
