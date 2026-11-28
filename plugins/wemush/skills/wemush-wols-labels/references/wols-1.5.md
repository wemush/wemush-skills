# WOLS 1.5.0 quick reference

A working summary for agents. The specification and `schema/1.5/label.schema.json`
are normative; where this file and the spec differ, the spec wins.

- Spec: https://github.com/wemush/open-standard/blob/main/SPECIFICATION.md
- Libraries: `@wemush/wols` on npm and `wols` on PyPI, both 1.5.0, Apache 2.0
- Playground: https://labels.wemush.com

## Formats

| Format | Use | Limit |
| --- | --- | --- |
| Compact URL | Small labels: plates, tubes, small bags | 500 bytes |
| Embedded JSON-LD | Most labels | 2,000 bytes |
| Encrypted URL | Proprietary strains, sensitive research | as compact or embedded |

A **Records Bundle** (`"@type": "Bundle"`) carries labels plus strains, recipes,
observations and harvests between systems. It is never printed in a QR code.

## Embedded label

Required members: `@context` (`https://wemush.com/wols/v1`), `@type`, `id`
(`wemush:` prefix), `version`, `type`, `species`.

- `version`: `MAJOR.MINOR.PATCH`, optionally with a pre-release suffix such as
  `-rc.1`.
- `created`: optional, but when present an RFC 3339 date-time with an offset
  (`2026-11-10T08:00:00Z`). A date alone is invalid from 1.5.0.
- `stage` and `created` are optional; generators should write both.
- `type`: CULTURE, SPAWN, SUBSTRATE, FRUITING, HARVEST. Aliases such as
  `GRAIN_SPAWN`, `LC`, `BLOCK` resolve to these; `PRIMORDIA` as a type resolves to
  FRUITING with stage PRIMORDIA.
- `stage`: INOCULATION, INCUBATION, COLONIZATION, PRIMORDIA, FRUITING, SENESCENCE,
  HARVEST.
- `strain`: `name` (optional), `generation` (filial, e.g. `F2`), `clonalGeneration`,
  `transferDepth`, `lineage`, and from 1.5.0 `accession`.

New optional members in 1.5.0:

| Member | Shape |
| --- | --- |
| `taxon` | `{scientificName, authorship?, rank?, identifiers?, hybridOf?}`; identifier schemes `mycobank`, `indexfungorum`, `gbif`, `col`, `inaturalist`, `ncbi`. Keep `species` equal to `scientificName`. |
| `form` | The specific form within `type`, e.g. `AGAR_PLATE`, `GRAIN_SPAWN`, `FRUITING_BAG`, `DRIED`; custom values start with `x-` |
| `derivedFrom` | `[{id, relation?, quantity?}]`; relations `SUBCULTURE`, `EXPANSION`, `SPAWN_TO_BULK`, `COMBINED`, `CLONE`, `SPORE_ISOLATE`, `CROSS`, `REPACK` |
| `condition` | `ACTIVE` (default), `CONTAMINATED`, `EXHAUSTED`, `DISPOSED`, `ARCHIVED`. Contamination is never a stage. |
| `container` | `{format, capacity?}`; formats `PETRI_DISH`, `SLANT_TUBE`, `JAR`, `BOTTLE`, `CARBOY`, `SYRINGE`, `BAG`, `MONOTUB`, `BUCKET`, `COMPRESSED_BLOCK`, `TRAY`, `OTHER`, or `x-…` |
| `lot` | A traceability lot code for sellable product (distinct from `batch`) |

Rules worth checking:

- With both `strain.lineage` and `derivedFrom`, `strain.lineage` must equal
  `derivedFrom[0].id`.
- `SUBCULTURE` increments `clonalGeneration` and `transferDepth`; `EXPANSION` and
  `SPAWN_TO_BULK` increment `transferDepth` only; `CROSS` starts a new filial
  generation.
- Quantities are `{value, unit}` with a case-sensitive UCUM unit (`g`, `kg`, `mL`,
  `Cel`, `[degF]`, `%`). Legacy `C` and `F` are accepted.
- Decoders keep unknown members and write them back unchanged.
- `_meta` keys are camelCase (`sourceId`, `sourceSystem`, `importedAt`,
  `schemaVersion`); readers also accept the snake_case keys Python 1.4.0 wrote.
- `@context`, `@type`, `id`, `version`, `type`, `species` and `signature` can never be
  field-encrypted.

1.4 labels that 1.5.0 rejects: a `created` without a time, a `version` that isn't
`MAJOR.MINOR.PATCH`, an encrypted identifying member, or a 1.5 member name used with a
value 1.5 doesn't allow. Every other 1.4 label keeps its verdict.

## Compact URL

```
wemush://v1/{id}?s={species}[&ty=][&st=][&t=][&b=][&sn=][&sg=][&td=][&sig={kid}.{token}]
```

| Parameter | Meaning | Notes |
| --- | --- | --- |
| `s` | species | Required. Registered code, legacy 2-letter code (read only), or full name |
| `ty` | type | A canonical type; anything else is rejected |
| `st` | stage | Full name or `INO`, `INC`, `COL`, `PRI`, `FRU`, `SEN`, `HAR` |
| `t` | created | Unix seconds UTC, digits only, at most `253402300799` |
| `b` | batch | |
| `sn` | strain name | |
| `sg` | filial generation | Generation notation; invalid values are rejected |
| `td` | transfer depth | Digits; a malformed value is ignored with a warning |
| `sig` | signature | Must be last; never treated as verified by decoding |
| `x-…` | custom | Unregistered parameters must use `x-`; decoders keep unknown ones |

Decoders accept `wemush://v1/` and `web+wemush://v1/`, reject any other version
segment, reject a `#`, reject a malformed escape or a registered parameter given twice,
and ignore empty segments. In values `+` is a space; in the ID path it is literal.

### Species codes (append-only registry)

`POSTR` *Pleurotus ostreatus*, `PCITRI` *P. citrinopileatus*, `PDJAR` *P. djamor*,
`PERYN` *P. eryngii*, `PPULM` *P. pulmonarius*, `HERIN` *Hericium erinaceus*,
`HCORA` *H. coralloides*, `GLUCI` *Ganoderma lucidum*, `GAPPL` *G. applanatum*,
`LLENC` *Lentinula edodes*, `LPUDE` *Laetiporus pudens*, `LSULP` *L. sulphureus*,
`APOLY` *Agrocybe polyphylla*, `STRUG` *Stropharia rugosoannulata*, `FVELU`
*Flammulina velutipes*, `ABISP` *Agaricus bisporus*, `AARVE` *A. arvensis*, `PCUBE`
*Psilocybe cubensis*, `CMILI` *Cordyceps militaris*, `TVERS` *Trametes versicolor*,
`GFRON` *Grifola frondosa*, `CAEGE` *Cyclocybe aegerita*, `PNAME` *Pholiota nameko*,
`HTESS` *Hypsizygus tessellatus*, `CCOMA` *Coprinus comatus*, `AMELL` *Armillaria
mellea*, `MESCU` *Morchella esculenta*.

The live list is `registries/species-codes.json` in the open-standard repository; check
it for codes added after this file.

Legacy 2-letter codes (read, never written): `PO`, `PE`, `PC`, `PP`, `GL`, `GA`, `LE`,
`HE`, `HC`, `FL`, `AB`, `AA`, `PS`, `CA`, `TA`, `GF`, `LP`, `CM`, `ST`, `PH`, `HY`,
`CO`, `AM`, `MO`. Readers should warn when they see one.

## Signatures

- Ed25519 only. Token `{kid}.{86 base64url characters}`; kid matches
  `[A-Za-z0-9_-]{1,64}`, and compact labels should use short kids such as `w1`.
- Forms: embedded (`signature` member), encrypted URL and, from 1.5.0, compact URL
  (`&sig=` last). A signed compact URL adds about 94 bytes with a 2-character kid.
- The verifier is offline and uses a caller-supplied trust store. Keys inside a label
  are never used.
- Statuses, checked in this order: `malformed`, `unsigned`, `malformed` token,
  `unknown-kid`, then `invalid` or `valid`. Only `valid` is authentic.
- A signature proves who issued the bytes. It does not prove freshness, that the label
  belongs on this item, or that the content is true. Resolved data for a compact URL is
  not covered.
- Re-emitting a signed label must keep `signature` and `sig` exactly; reordering or
  re-encoding a signed URL breaks it.

Library functions (TypeScript names; Python offers the same operations):
`parseSpecimen`, `parseCompactUrl`, `validateSpecimen`, `toCompactUrl`, `signSpecimen`,
`signEncryptedUrl`, `signCompactUrl`, `verifySpecimen`, `unwrapWolsUrl`,
`trustStoreFromKeySet`.
