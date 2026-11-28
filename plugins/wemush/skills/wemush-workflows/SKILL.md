---
name: wemush-workflows
description: Use when someone wants to run, author or reschedule a WeMush cultivation workflow, set up or complete check-in schedules on specimens, or apply a tracking template. These are preview tools that not every account has yet.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) with specimens:read and specimens:write, on an account where the preview tools are enabled.
metadata:
  author: wemush
  version: "2.1.0"
  documentation: https://wemush.com/docs/mcp
---

# WeMush Workflows and Check-ins

> **Preview.** Every tool in this skill is a preview tool. It is not enabled for every
> WeMush account yet, and it only appears in `tools/list` where it is. If a tool is not
> in the user's tool list, tell them it isn't available on their account yet instead of
> trying a workaround. Names and behaviour may change before general release.

Workflows are step-by-step cultivation procedures (agar to grain to bulk, for example)
that can run on a specimen. Check-ins are scheduled reminders to look at a specimen.
Tracking templates bundle forecast rules, check-in schedules and timelapse settings.

Most writes here take `dryRun`; some default to a dry run. Preview, show the user
what will happen, and commit only after they agree.

## Find and run a workflow

1. `list_workflow_templates` lists system, public, personal and organization
   templates (latest version), with `category`, `search`, `limit` and `offset`.
2. `get_workflow_template` (`templateId`) shows the ordered steps with estimated
   durations, step actions, tutorial titles and the checklist that starting creates.
3. `start_workflow` (`templateId`, optional `specimenId`, optional `anchorDate`)
   creates an IN_PROGRESS instance at step 0. Due dates are the anchor (the given
   date, else the specimen's `inoculatedAt`, else now) plus the cumulative step
   durations. Missing equipment shows in the dry run but does not block. Each
   committed call creates a new instance, so never resend it.
4. `list_my_workflow_instances` filters by `status` and `specimenId`; `due:
   "overdue" | "today" | "overdue_or_today"` lists running instances by the current
   step's due date, and `includeSteps` adds every step's due date and state.

## Move a workflow along

- `advance_workflow_step` (`workflowInstanceId`, optional `notes`, `action` complete
  or skip) finishes the current step and moves to the next, or completes the
  workflow after the last one. Pass `expectedStepIndex` so a retry can't advance twice.
- `reschedule_workflow_instance` moves the anchor (for example after correcting the
  inoculation date) and recomputes every due date. Omit `anchorDate` to re-derive it
  from the specimen.
- `cancel_workflow_instance` sets CANCELLED and notifies the owner. It defaults to
  `dryRun: true`; pass `dryRun: false` only after the user confirms.

## Author templates

- `create_workflow_template` builds a private template from 1 to 50 ordered steps
  (each with optional `estimatedDurationDays` and up to 20 action codes such as
  `INOCULATE_AGAR`), or forks one the user can read with `forkFromTemplateId`. Fork
  a system template to customize it. Optional `organizationId` shares it with an
  organization. Templates are never public. Template-level checklist actions are not
  copied on fork.
- `revise_workflow_template` makes a new, unpublished version on top of the latest
  one. Running workflows keep the version they started on. Omit `steps` to carry the
  current steps over.
- `publish_workflow_template_version` with `action: "publish"` marks a version
  released; `action: "revert"` makes a new latest version from an older one
  (`targetVersionId`). It defaults to `dryRun: true`.

## Check-ins

- `manage_checkin_schedule` creates, bulk-creates, updates or disables schedules on
  specimens the user can write.
  - `create` needs `specimenId`, `observationType` and `frequency` (DAILY, WEEKLY or
    CUSTOM with `customIntervalHours`), unless `oneOff: true` makes a single check-in.
  - `startOffsetHours` / `endOffsetHours` anchor to the specimen's `inoculatedAt`,
    for example a read 48 hours after inoculation. That needs an inoculation date.
  - `bulkCreate` takes up to 100 `specimenIds` and up to 10 schedule specs, 200
    schedules per call, and reports created, skipped (with reason) and not found.
  - `update` and `disable` take `scheduleId`.
  - CONTAMINATED, EXHAUSTED and ARCHIVED specimens can't get new schedules.
- `list_my_checkin_tasks` lists pending (including overdue) or overdue tasks, soonest
  first, up to 100.
- `complete_checkin_task` (`taskId`) completes a task by recording an observation on
  the specimen, with optional content, a measurement and an https image URL, or skips
  it with `action: "skip"`.

## Tracking templates

- `list_tracking_templates` lists organization templates and the system defaults
  (agar plate, grain bag).
- `apply_tracking_template` (`templateId`, `specimenId`) generates the template's
  forecasts and check-in schedules, and **replaces** the specimen's timelapse
  settings if the template has any. Say that plainly before committing. A template
  already applied to the specimen is refused.

## Example: schedule a week of checks

User: "Remind me to check jars WM-GS-251102-000014 to 000018 every day for a week."

1. `batch_get_specimens` with those codes to get their ids and confirm they are
   active.
2. `manage_checkin_schedule` with `action: "bulkCreate"`, the five `specimenIds`, one
   schedule spec with `observationType`, `frequency: "DAILY"` and an `endDate` seven
   days out, and `dryRun: true`.
3. Show what would be created or skipped, then commit after the user agrees.
