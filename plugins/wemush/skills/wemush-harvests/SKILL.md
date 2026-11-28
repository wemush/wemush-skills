---
name: wemush-harvests
description: Use when someone wants to record harvest weights on WeMush grow bags or specimens, finish a bag after its last flush, or compare yield, biological efficiency and timing across related specimens or a strain.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) with specimens:write for harvests and specimens:read for comparisons.
metadata:
  author: wemush
  version: "2.0.0"
  documentation: https://wemush.com/docs/mcp
---

# WeMush Harvests

## Log one harvest

`log_harvest` records a fresh weight in grams (`weight`, above 0) on a grow bag so it
counts toward yield. Target exactly one of:

- `growBagId`
- `trackingId`, the label on the bag
- `specimenId`, which resolves to the specimen's single active grow bag; the error
  lists tracking IDs when there are several

Only FRUITING or HARVESTED bags accept harvests.

- `flushNumber` defaults to the next flush; `harvestDate` defaults to now and cannot
  be in the future.
- `quality` is A_GRADE, B_GRADE, C_GRADE, REJECT, CONTAMINATED or UNKNOWN. It defaults
  to UNKNOWN; never guess a grade the user did not give.
- `finishBag: true` marks a FRUITING bag HARVESTED after this harvest. Ask before
  setting it, because it ends the bag.
- `markSpecimenHarvested` sets the linked specimen's harvest date if it is empty.
- Each committed call logs a new harvest. Preview with `dryRun: true` and never resend
  a committed call to be safe; read the bag back instead.

## Log a harvest day

`bulk_log_harvests` takes up to 100 `entries`, each shaped like `log_harvest`. Entries
run in order, each on its own. Results come back as `logged`, `notFound` and `failed`
(for example, a bag that is not fruiting). Several entries on the same bag without
`flushNumber` become successive flushes, so set the flush when the user means one
flush split across weigh-ins.

## Compare specimens

`compare_specimens` takes exactly one of:

- `ids`: 2 to 30 specimens
- `parentId`: the children of one parent
- `strainId`: the user's 30 most recent specimens of that strain, optionally one `type`

It returns, per specimen, age, days since inoculation, observation count, days to full
colonization, contamination, terminal status and harvest, fresh yield in grams, and
biological efficiency (yield divided by `substrateDryWeightG`, as a percent) when both
are known. It adds group median, min and max, outlier flags with a reason, and the
metrics it could not compute.

Biological efficiency needs the dry substrate weight. If it is missing, say so and
offer to set it with `bulk_update_specimens` (`substrateDryWeightG`) in a dry run.

## Example: weighing a shelf

User: "Shelf B today: bag LM-04 410 g, LM-05 385 g, LM-06 520 g, all A grade. LM-06 is
done."

1. `bulk_log_harvests` with three entries by `trackingId`, `quality: "A_GRADE"`, and
   `finishBag: true` on LM-06 only, `dryRun: true`.
2. Show the preview with the flush numbers, then commit once the user agrees.
3. Offer `compare_specimens` on the shelf's specimens to show which bag led.
