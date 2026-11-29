---
name: wemush-label-printing
description: Use when someone wants to design, copy or change a WeMush specimen label template, pick a thermal roll or Avery sheet size, or get a ready-to-print link for labels on specimens or grow bags. These are preview tools that not every account has yet.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) with specimens:read and specimens:write, on an account where the preview tools are enabled.
metadata:
  author: wemush
  version: "2.1.0"
  documentation: https://wemush.com/docs/mcp
---

# WeMush Label Printing

> **Preview.** Every tool in this skill is a preview tool. It is not enabled for every
> WeMush account yet, and it only appears in `tools/list` where it is. If a tool is not
> in the user's tool list, tell them it isn't available on their account yet instead of
> trying a workaround. Names and behaviour may change before general release.

This skill makes labels. To read, decode or verify a label that already exists, use
`wemush-wols-labels`.

## Building blocks

`get_label_design_options` lists the ids every other tool here uses: thermal roll
sizes (`thermalPresets`, including which suit bag labels), Avery sheet layouts
(`averyLayouts`), the field palette, QR positions, QR formats and labeling standards.
Call it first rather than guessing an id.

QR formats map to WOLS 1.5.0 label formats:

- `portal` (default): a tracking URL any phone camera opens.
- `compact`: a WOLS compact URL with the core fields in the query string.
- `embedded`: the full WOLS JSON in the code, readable offline.

## Templates

- `list_label_templates` lists system, personal and organization templates, filtered
  by `kind` or `organizationId`. `get_label_template` (`templateId`) returns the full
  layout.
- `create_label_template` needs a `name` and a size: `thermalPresetId` for a roll or
  `averyLayoutId` for a sheet. Add `fields` in print order, `qrPosition`, `qrFormat`,
  font, border, margin and an optional `standardId`. `scope` is PERSONAL by default or
  ORGANIZATION with `organizationId`. `setAsDefault` makes it the user's default (an
  organization default needs OWNER or ADMIN).
- `update_label_template` (`templateId`) changes only the keys given; `fields`
  replaces the whole list. System templates can't be edited.
- `duplicate_label_template` copies any template the user can read, such as a system
  one, into their personal or organization templates. Edit the copy afterwards.

All three writes take `dryRun`, which returns the normalized configuration and a layout
preview. Show the preview before saving.

## Print

`get_label_print_links` returns a link for the user to open and print. It is read-only.

- Source, exactly one of: specimens (`specimenIds` and/or `identificationCodes`, up to
  100), the grow bags spawned from a culture (`parentSpecimenId`), or a grow
  operation's bags (`growOperationId`, optional `bagIds`).
- `layout: "roll"` with `size` (a roll preset id; omit it to use the user's last
  choice or the organization default), or `layout: "sheet"` with `sheet` (an Avery
  layout id; bag sheets are always `avery-5160`). `copies` is 1 to 3.
- It returns the URL, the paper, the label count, and for each label the printed code
  and exactly what its QR encodes. Items the user can't access are listed in
  `notFound`.

Tell the user that the page opens the browser's print dialog, and to choose the
matching paper size, Margins None and Scale 100%.

## Example: labels for new jars

User: "Print labels for the jars I just made from WM-CP-250114-000001 on my 2x1 roll."

1. `get_label_design_options` to find the 2x1 inch roll preset id.
2. `get_label_print_links` with `parentSpecimenId` set to that code, `layout: "roll"`
   and that `size`.
3. Give the user the link, the label count and the print settings.
