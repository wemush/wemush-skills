---
name: wemush-wols-labels
description: Use when someone shares or asks about a WOLS specimen label, a scanned wemush:// QR code or a WeMush tracking link, wants it decoded, explained, checked against the WOLS 1.5.0 rules or its signature status, or wants the matching WeMush specimen looked up.
license: Apache-2.0
compatibility: Decoding needs no connection. Looking up the specimen needs the WeMush MCP server (https://wemush.com/mcp) with specimens:read.
metadata:
  author: wemush
  version: "2.1.0"
  documentation: https://github.com/wemush/open-standard/blob/main/SPECIFICATION.md
---

# WOLS Specimen Labels

The WeMush Open Labeling Standard (WOLS) is an open format for specimen labels and
their QR codes (spec under CC BY 4.0, libraries under Apache 2.0). The current release
is **WOLS 1.5.0**. Labels written under 1.4.x and earlier still decode under 1.5.0 and
nearly all still validate, so never call an older label invalid just because of its
`version`. The few 1.4 labels that 1.5.0 rejects are listed in the reference.

Spec: <https://github.com/wemush/open-standard/blob/main/SPECIFICATION.md>. Rules in
detail: [references/wols-1.5.md](references/wols-1.5.md).

To design label templates or print new labels, use `wemush-label-printing`.

## 1. Tell the format apart

| Scanned text starts with | Format |
| --- | --- |
| `{` | Embedded label: JSON-LD with `"@context": "https://wemush.com/wols/v1"` |
| `wemush://v1/encrypted/` | Encrypted label (AES-256-GCM); needs the shared key or passphrase |
| `wemush://v1/` or `web+wemush://v1/` | Compact URL: a reference with a few printed fields |
| `https://wemush.com/p/track/` | A WeMush portal tracking link; the last path segment is the specimen code |

Anything else is not a WOLS label. Say so rather than guessing.

## 2. Decode it

- **Embedded:** read the members. Required: `@context`, `@type`, `id` (starts with
  `wemush:`), `version`, `type` and `species`. `type` is CULTURE, SPAWN, SUBSTRATE,
  FRUITING or HARVEST; `stage` is INOCULATION, INCUBATION, COLONIZATION, PRIMORDIA,
  FRUITING, SENESCENCE or HARVEST.
- **Compact:** the ID is `wemush:` plus the path segment. Map the query with the table
  in the reference: `s` species (a 4 to 8 letter code such as `POSTR`, a legacy
  2-letter code, or a full name), `ty` type, `st` stage (full name or `INO`, `INC`,
  `COL`, `PRI`, `FRU`, `SEN`, `HAR`), `t` Unix seconds, `b` batch, `sn` strain name,
  `sg` filial generation, `td` transfer depth, `sig` a signature, `x-…` custom.
- **Encrypted:** only the ID is readable. Do not ask the user to paste a passphrase or
  key into the chat; point them to the libraries or <https://labels.wemush.com>, which
  decrypt locally.

Report what the label says in plain words: species, stage, strain, generation and
transfer depth, batch, when it was made. Convert `t` to a date in the user's time
zone.

## 3. Check it against 1.5.0

Common problems worth flagging, from the reference:

- A `created` date without a time, or a `version` that isn't `MAJOR.MINOR.PATCH`.
- A compact URL with a `#`, a repeated registered parameter, a malformed escape, or a
  missing or empty `s`.
- `strain.lineage` that differs from `derivedFrom[0].id`.
- Contamination written as a stage; 1.5.0 puts it in `condition`.
- A generator writing a legacy 2-letter species code; readers must accept them, but
  1.5.0 generators write the registered code.

## 4. Signatures

A label may carry `signature` (embedded) or a final `&sig={kid}.{86 characters}`
(encrypted and, from 1.5.0, compact URLs). Signatures are Ed25519 and are checked
offline against a trust store the verifier chooses, optionally loaded from an issuer's
`/.well-known/wols-keys.json` on a host chosen independently of the label.

- You cannot verify a signature by reading it. Never call a label signed, authentic or
  unmodified unless a WOLS library returned `valid`, and name the kid it reported.
- The statuses are `valid`, `invalid`, `unknown-kid`, `malformed` and `unsigned`. Only
  `valid` is authentic. `unknown-kid` means "signed by a key this verifier doesn't
  know".
- A valid signature proves who issued the bytes, not that the label belongs on this
  item, that it is current, or that the content is true.
- For a compact URL, data looked up by ID (including through WeMush tools) is not
  covered by the signature. Keep the printed, verified fields and the looked-up record
  visibly separate.

To verify, use `verifySpecimen(label, trustStore)` from `@wemush/wols`
(`npm install @wemush/wols`) or the Python `wols` package (`pip install "wols[crypto]"`).
`unwrapWolsUrl` turns a `web+wemush://` or `https://{host}/wols/…` wrapper into the
`wemush://v1/` form first.

## 5. Find the specimen in WeMush

WeMush writes label IDs as `wemush:` plus the specimen's identification code (for
example `wemush:WM-LC-250114-000001`), falling back to the internal ID when a specimen
had no code. Portal links end in the same code.

1. Strip `wemush:`.
2. Call `get_specimen_details` with `identificationCode`. If that is not found, try it
   as `id`. For many labels at once, use `batch_get_specimens`.
3. Compare the record with the label: species, stage and transfer depth. A difference
   usually means the label was printed earlier; say which fields differ, and use
   `get_specimen_history` to show what has been logged since.

Only the signed-in user's own specimens and those in their organizations resolve. A
`NOT_FOUND` means the label belongs to someone else or another issuer; do not try other
ways to look it up.

## Example

User: "What is `wemush://v1/WM-GS-251102-000014?s=HERIN&st=COL&t=1762041600&td=2`?"

- Species *Hericium erinaceus* (`HERIN`), stage COLONIZATION, transfer depth 2,
  created 2025-11-02 00:00 UTC. It is unsigned.
- `get_specimen_details` with `identificationCode: "WM-GS-251102-000014"` to show the
  current record, labelled as "from your WeMush account, not from the label".
