# CLAUDE.md — SBS Fastener TDS Generator

> This file is loaded automatically by Claude Code as project context.
> Read it first, then `docs/HANDOFF_New_Chat.md` for the live state.

## What this project is

A **single-file HTML tool** (embedded JS + CSS) that generates Technical Data
Sheets (TDS) and inspection sheets for industrial fasteners. All content is pulled
from a Google Sheets workbook published as **ten CSV endpoints** (publish-to-web
token `2PACX-1vQ_0ZF64G4…`, see `SHEET_URLS` at the top of the `<script>`). Adding
or updating a standard is normally a **data-entry task in the sheet**, not a code
change. Adding a *new part family with a new layout* is a code change.

- **Live deployment:** `shop.specialtybolt.com/technical/master-tds-insp-generator`
- **Data store:** Google Sheets (published CSV). No backend, no database. Client-side only.
- **Output:** rendered HTML TDS + Download PDF (jsPDF + html2canvas).

## ⚠️ The HTML file is not in this repo yet

The actual tool source is **not present**. Drop the latest build in the repo root
and delete `PLACE_HTML_HERE.md`. Per the handoff the latest build is:

```
SBS_TDS_Generator_GSheet_vB9.html      (internal Live Version 1.5.2)
```

File labels are **user-chosen and NOT chronological** (vB9 > vB7 > vB8 > v121 > v120…).
The `<!-- … Live Version x.y.z -->` header comment inside each file is the
authoritative ordering — trust it over the filename.

## ⚠️ The guide docs are stale relative to the code

`docs/00_…` through `docs/05_…` and `docs/INDEX.md` describe **v100 / "Live Version
1.0"** and explicitly say a manifest engine, validation-engine-v2, and parallel
loading were "never built." That is **out of date.** `docs/HANDOFF_New_Chat.md`
describes **vB9 / 1.5.2**, in which those things *were* built. Where they conflict,
the handoff + the actual HTML header win. Re-syncing the guides to vB9 is an open
task (see `STATUS.md`).

## Standing rules (apply from message one)

1. **NO edits to the HTML without explicit user approval.** Diagnose and propose
   first; only edit on an explicit "proceed."
2. Every shipped build: bump the header version comment + add a changelog entry.
   The **user chooses the label.**
3. Per-version workflow: `cp` previous → `str_replace`/python edits → extract all
   inline non-`src` `<script>` blocks → `node --check` → targeted node/jsdom unit
   tests → changelog → copy to outputs → present → smoke-test steps.
4. **Data bugs** are diagnosed from the user's uploaded workbook exports (pandas)
   and reported as **exact cell fixes — never guessed.**
5. **Engineering values** (K factors, salt-spray hours, thickness, proof loads) are
   **never presented as fact** — flag `VERIFY` unless a spec citation is given.

## Engine facts that bite

- **Section routing** is by `StandardID` substring: `IFI`/`RIVET` → rivet builder,
  `WASHER`/`7089` → washer builder, else bolt builder. Name StandardIDs carefully.
  (Note: per the handoff, v113 added a SectionOrder/manifest engine on top of this —
  confirm against the actual header before relying on either description.)
- **Cascades:** `DependsOnField` comma-split = N parents; parent values joined with
  `+` in field order; `parseCascadeDepVal` uses `=` or the first `:` as key/value
  separator; `||GROUP||` switches items to comma-separated. Finish-chain manual set
  (2 synced copies + 1 compare copy): `finish_type, finish, finish_specification,
  k_factor, patch` (Color removed in vB9).
- **Finish resolution:** dropdown value → Sheet 7 block by UPPERCASE_UNDERSCORE code
  match or `FinishName` prefix. RULE: a block's `FinishName` must **exactly** equal
  the dropdown string. `FINISH_MAP[code]` is an array of spec-blocks; block chosen by
  `.spec` vs the user's `finish_specification`, else conditions, else first.
- **ConfigKey addressing** (Sheets 5/6/8): ConfigKey appears on the first row of a
  block and is **carried forward**; blank `Layout` hides a Sheet-5 row. Lookup order
  (Mech/Chem): per-StandardID block → ManifestScope umbrella.
- **Validation (Sheet 11):** `LHS op RHS` with ops `> < >= <= = == != <> in contains`;
  multi-gate via Field2/Condition2/Threshold2 (and 3) ANDed; rules keyed by
  StandardID OR ManifestScope.
- `corsproxy.io` needs the `?url=` form (bare `?` returns HTML error pages).
- Validation rules referencing thread properties need matching Sheet 4 PropKeys
  (post-v118 EAV thread rewrite).

## Sheets loaded (ten CSV endpoints)

`standards`(1) · `partInputs`(3) · `thread`(4) · `threadTooltips`(4b) ·
`dimensional`(5) · `mechanical`(6) · `finish`(7) · `finishCodes`(7b, **unused**) ·
`chemical`(8) · `validation`(11). No Sheet 1b and no Sheet 9 data tab exist.

## Files you'll likely need to add to this repo

Only the docs are here now. To actually work on the tool, also add:
- `SBS_TDS_Generator_GSheet_vB9.html` — the latest build (root)
- Freshest workbook export `.xlsx` (for data-bug diagnosis)
- `Finish_Standards_Data_Pack.xlsx` (v1)
- `make_hardcode.py` — hardcode-POC converter
- `SBS_TDS_Generator_HardCode_V001.html` — only if iterating the POC
- The 7 finish-standards PDFs (for the pending Data Pack v2 study)

## Where to read next

`docs/HANDOFF_New_Chat.md` (live state, pending task, open items) →
`docs/00_PROJECT_OVERVIEW.md` → `docs/03_CONTEXT_MEMORY.md` → cascade/data guides
as needed. `STATUS.md` summarizes agreements and outstanding issues.
