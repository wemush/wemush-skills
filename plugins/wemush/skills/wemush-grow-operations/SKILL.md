---
name: wemush-grow-operations
description: Use when someone asks for their WeMush dashboard, upcoming harvests or forecasts, production goals, a lab scoreboard, organization contamination analytics, grow operations and grow bags, grow room conditions, environmental alerts or their notifications. These are preview tools that not every account has yet.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) with specimens:read, analytics:read and profile:read, on an account where the preview tools are enabled.
metadata:
  author: wemush
  version: "2.1.0"
  documentation: https://wemush.com/docs/mcp
---

# WeMush Grow Operations

> **Preview.** Every tool in this skill is a preview tool. It is not enabled for every
> WeMush account yet, and it only appears in `tools/list` where it is. If a tool is not
> in the user's tool list, tell them it isn't available on their account yet instead of
> trying a workaround. Names and behaviour may change before general release.

Everything in this skill is read-only. It answers "what needs me today?" and "how is
the farm doing?" questions for a grower or a lab.

## Today and what's next

- `get_my_dashboard` (`analytics:read`): active specimens, pending and overdue
  check-ins, active batches, specimens by status and the last 7 days of activity, plus
  up to `taskLimit` (default 10) upcoming check-in tasks. `organizationId` narrows the
  counts to one organization.
- `get_upcoming_harvests` (`specimens:read`): pending forecasted actions over the next
  `daysAhead` days (1 to 90, default 14). It covers every forecast type; pass
  `actionType: "harvest_ready"` for harvests only. Each forecast has a predicted date
  and a confidence from 0 to 100.
- `get_specimen_forecasts` (`specimens:read`): all forecasts for one specimen, by
  `specimenId` or `identificationCode`, with status and completion.
- `list_my_notifications` (`profile:read`): the user's in-app notifications, newest
  first, with filters for unread, category, priority, type and `sinceDays`. It never
  marks anything read.

Forecasts are predictions. Give the confidence with the date, and don't present a
forecast as a fact.

## Organization metrics

These need the user to be an active member of the organization. `organizationId` is
optional when they belong to exactly one.

- `get_production_goals` (PROFESSIONAL tier): goals with target, strain and
  harvest-linked progress. Only fresh-mushroom goals in weight units track progress;
  the others say why not.
- `get_lab_scoreboard`: order, specimen and observation metrics, status and priority
  mixes, location comparison and workflow efficiency over the last `days` (default 30).
- `get_contamination_analytics` (PROFESSIONAL tier): contamination totals and rate,
  by type, by month and top strains, with detected patterns and recommendations when
  `includePatterns` is on (default). It covers the user's oldest active organization.
  For one contaminated specimen and what else is at risk, use
  `triage_contamination` in `wemush-grow-health` instead.

## Grow operations and bags

- `list_my_grow_operations`: the user's operations and their organizations' shared
  ones, with status, dates, default grow room, bag count and strains.
- `get_grow_operation_forecast` (`analytics:read`; `operationId` is the grow
  operation's id here, not a bulk-change id): per-flush yield predictions, a
  per-bag harvest timeline, the yield trend, an estimated completion date and actual
  versus estimated grams by strain and bag. `yieldEstimate` can be null.
- `get_grow_bag_timeline` (`growBagId` or `trackingId`): current phase, per-phase
  dates and progress, timing alerts, the next flush number and recent harvests.

## Grow rooms and sensors

- `get_grow_room_environment` (`growRoomId`): current, average, minimum and maximum
  temperature, humidity and CO2 over the last `hours` (default 24), the last reading
  time and the count of active alerts. Metrics are null when there were no readings.
- `list_environmental_alerts`: `mode: "active"` (default) lists active alerts, most
  severe first; `mode: "history"` lists alerts from the last `days` (default 7).

When readings are missing or a sensor is offline, say so; don't fill the gap with a
typical value.

## Example: morning check

User: "What do I need to do today?"

1. `get_my_dashboard` for the counts and the overdue and due check-ins.
2. `get_upcoming_harvests` with `daysAhead: 2` for anything about to be ready.
3. `list_environmental_alerts` if the user has an organization with sensors.
4. Answer with the overdue items first, then today's, then what's coming, and offer
   to complete check-ins with `complete_checkin_task` (see `wemush-workflows`).
