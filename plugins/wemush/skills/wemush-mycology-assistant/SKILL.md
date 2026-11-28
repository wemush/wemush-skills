---
name: wemush-mycology-assistant
description: Use when someone asks about their WeMush account in general, citizen-science research projects, project analytics, the strain and species catalog, or their research profile, and to route grow logging, bulk specimen work, contamination, harvests or WOLS labels to the matching WeMush skill.
license: Apache-2.0
compatibility: Needs the WeMush MCP server (https://wemush.com/mcp) connected with OAuth 2.0.
metadata:
  author: wemush
  version: "2.0.0"
  website: https://wemush.com
  documentation: https://wemush.com/docs/mcp
---

# WeMush Mycology Assistant

WeMush is a mushroom cultivation and mycology research platform. Its MCP server lets an
agent read and update the signed-in user's specimens, observations, harvests and
research projects, and search the WeMush strain and species catalog. Every tool works
on the authenticated user's own data, or data in organizations they actively belong to.

This is the entry skill. It covers research projects, analytics, the catalog and the
user's profile, and points to the narrower skills for day-to-day grow work.

## Which skill to use

| The user wants to | Use |
| --- | --- |
| Log a check, a reading, a photo or a stage change on one or many specimens; fix an observation logged on the wrong specimen | `wemush-grow-logging` |
| Make child specimens from a parent, change or archive many specimens, put specimens in experiment groups, or undo a bulk change | `wemush-specimen-batches` |
| Find stale, inconsistent or contaminated specimens, or map what else is at risk from a contamination | `wemush-grow-health` |
| Record harvest weights or compare yield and biological efficiency | `wemush-harvests` |
| Read, check or explain a WOLS specimen label or its QR code | `wemush-wols-labels` |
| Anything else in this file | this skill |

## Connecting

1. The user needs a WeMush account at <https://wemush.com>.
2. Connect the MCP server at `https://wemush.com/mcp` (Streamable HTTP). The client
   discovers OAuth from `https://wemush.com/.well-known/oauth-protected-resource/mcp`.
   The legacy `/api/mcp/research/mcp` path still works; the old SSE endpoint is gone.
3. Approve the scopes the work needs. Access tokens last 1 hour and refresh tokens
   30 days. The server allows 120 requests a minute per user.

### Scopes

| Scope | Lets the agent |
| --- | --- |
| `profile:read` | Read the user's profile and skill profile |
| `research:read` | List and read projects, enrollments, research observations and the activity feed |
| `research:write` | Enroll, withdraw, submit and edit research observations, assign specimens to experiment groups |
| `research:manage` | Create, edit, publish and close projects the user organizes; verify observations; list participants |
| `specimens:read` | Read specimens, lineage, history, analytics, audits, comparisons and contamination triage |
| `specimens:write` | Record specimen observations, log harvests, derive, bulk update, archive and undo |
| `analytics:read` | Read aggregated project analytics |
| `catalog:read` | Search and read strains and species |

`observations:*`, `analytics:write`, `catalog:write` and `profile:write` exist but no
public tool needs them today.

### Subscription tiers

Tiers are HOBBYIST, GROWER, PROFESSIONAL, RESEARCH and ENTERPRISE. Most tools work on
any tier. The five project analytics tools need RESEARCH or higher, and
`recommend_strains_for_skill_level` needs PROFESSIONAL or higher. A tier failure comes
back as a `FORBIDDEN` error with `details.errorType: "TIER_REQUIRED"`; tell the user
which tier the tool needs instead of retrying.

## How to work safely

- Read before you write. Resolve specimens with `list_my_specimens`,
  `batch_get_specimens` or `get_specimen_details` so you act on the right records.
- Most write tools take `dryRun`. Preview first, show the user what will change, and
  commit only after they agree. Tools that default to `dryRun: true` say so.
- Many writes are not idempotent. Never retry a committed write just because a reply
  was slow; read the data back instead.
- Keep `operationId` and `undoToken` values from committed results and tell the user
  how long they can undo (24 hours for bulk operations, 30 minutes for observation
  corrections).
- Results come as `{ "success": true, "data": ... }` or
  `{ "success": false, "error": { "code", "message", "details" } }`. Error codes
  include `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`, `CONFLICT` and
  `INVALID_STATE` (for example, enrolling in a DRAFT project).
  Going over the rate limit returns HTTP 429; wait before trying again.

## Research projects

- **Find projects:** `list_research_projects`, then `get_research_project` for the
  protocol, experiment groups and status.
- **Join or leave:** `enroll_in_project` on a RECRUITING project, optionally with an
  experiment group, `specimenIds` taking part and per-specimen `specimenAssignments`;
  `participationMode` is ANONYMOUS by default. `withdraw_from_project` leaves; check
  with `get_my_enrollments`.
- **Submit data:** `create_observation` needs `projectId` and `observationType`, plus
  an `outcome` where the protocol asks for one. `list_my_observations`,
  `get_observation`, `update_observation` and `delete_observation` manage the user's
  own research observations.
- **Run a project (organizers, `research:manage`):** `create_research_project` needs a
  `title` and a `hypothesis` of at least 20 characters and can take `experimentGroups`
  and a `protocol`; it starts as DRAFT. Then `update_research_project`,
  `publish_research_project`, `get_project_participants`, `verify_observation`, and
  `close_research_project` with status COMPLETED, ARCHIVED or CANCELED.
- Specimen-level experiment groups are set with `assign_specimens_to_group`; see
  `wemush-specimen-batches`.

## Project analytics (RESEARCH tier, `analytics:read`)

- `get_project_analytics`: participation, observation and completion stats.
- `get_outcome_breakdown`: outcome rates, grouped by strain, specimen type, equipment,
  week or month.
- `get_equipment_analysis`: how equipment relates to success, contamination or time.
- `get_group_comparison`: compare by `experimentGroup`, `strain`, `technique` or
  `region` on `successRate`, `avgYield`, `contaminationRate` or `timeToCompletion`.
- `get_research_trends`: enrollments, observations, outcomes or activity per day, week
  or month.

For PUBLIC projects, aggregates are only shown once at least 5 participants contribute
(k-anonymity). Organizers and active organization members see their own PRIVATE or
ORGANIZATION project data without that threshold. When a group is too small, say so
rather than guessing a number.

## Catalog

- `search_strains` and `search_species` need a `query` and return up to 50 matches.
- `get_strain_details` and `get_species_details` give cultivation and taxonomy detail.
- `recommend_strains_for_skill_level` (PROFESSIONAL tier) suggests strains for the
  user's experience.

## Profile and activity

`get_user_skill_profile`, `get_my_research_profile` and `get_research_activity_feed`.

## Prompts and resources

Prompts: `analyze_cultivation` (`specimenId`), `research_project_overview`
(`projectId`), `strain_comparison` (`strainIds`, comma-separated),
`troubleshoot_cultivation` (`symptom`, optional `specimenType`, `species`) and
`summarize_research_activity` (optional `timeframeDays`, default 30).

Resources: `wemush://guides/cultivation-best-practices`,
`wemush://guides/research-glossary` and `wemush://user/research-profile`.

## Example: starting a study

User: "I want to compare Lion's Mane on two substrates."

1. `search_strains` with `query: "Lion's Mane"` to pick strains.
2. `create_research_project` with a title, a hypothesis such as "Hardwood plus soy
   hull yields more fresh weight per block than hardwood alone", two
   `experimentGroups`, and a protocol describing what to record.
3. Review the DRAFT with the user, then `publish_research_project` once they agree.

## Out of scope

Do not give medical, foraging-safety or consumption advice, and do not identify wild
mushrooms for eating. Tools that are not in the reference list are not public yet; do
not promise them.

## Support

- Docs: <https://wemush.com/docs/mcp> and <https://wemush.com/docs/claude-connector>
- Status: <https://wemush.com/status>
- Email: <support@wemush.com>

Full tool list: [references/REFERENCE.md](references/REFERENCE.md).
