# STATUS — Agreements & Outstanding Issues

_Synthesized from `docs/HANDOFF_New_Chat.md` (build vB9 / internal 1.5.2) and the
guide set. Where the guides (v100) and the handoff (vB9) disagree, the handoff wins._

## Current build

- **Latest:** `SBS_TDS_Generator_GSheet_vB9.html` — internal **Live Version 1.5.2**.
- Filenames are non-chronological; the `<!-- Live Version x.y.z -->` header comment
  is the authoritative order.
- **Not in this repo yet** — must be added (see `PLACE_HTML_HERE.md`).

## Agreements / decisions locked

### Working agreements
- **No HTML edits without explicit approval** — diagnose and propose first, edit
  only on "proceed."
- **Version discipline:** every shipped build bumps the header version comment and
  adds a changelog entry; the user picks the label.
- **Verified-build workflow:** copy previous → edit → extract inline JS →
  `node --check` → node/jsdom unit tests → changelog → deliver → smoke test.
- **Data bugs** are diagnosed from the uploaded workbook (pandas) and reported as
  **exact cell edits, never guessed.**
- **Engineering values are never asserted as fact** — flagged `VERIFY` unless a
  spec citation is supplied.

### Finish Standards Study (Data Pack v2) — decisions locked
- **ASTM F1941 = electroplating** (previous "typo"): **audit-only** the existing 59
  `finish_specification` keys against the spec matrix — fix gaps, don't regenerate.
- **Hot dip = ASTM F2329** (not A153).
- **Zinc Flake (ASTM F1136) = new `finish_type`**, dropdown names `Zinc Flake Silver`
  / `Zinc Flake Black`, new codes `ZINC_FLAKE_SILVER` / `ZINC_FLAKE_BLACK`.
- **Values policy: spec minimums only**, every number carries a table/section citation.
- **K factors are out of scope** for the spec study (specs don't define torque
  coefficients) — stay `VERIFY`/vendor.
- Deliverable shape: callout matrix per standard (+ commercial-subset marker), F1941
  audit tab, regenerated Sheet 3 cells (`finish_specification` with `||GROUP||` per
  standard, `k_factor`, `sst`), spec-level Sheet 7 blocks (one per callout), citations tab.
- Standards in scope: F1941, F2329, B695, F1136, MIL-DTL-13924D, A967, GM6046M
  (proprietary GM — all its values TBD from the document).

## Outstanding issues

### Pending task (immediate)
- **Finish Standards Complete Study — Data Pack v2.** v1 shipped
  (`Finish_Standards_Data_Pack.xlsx`). Awaiting the 7 standards PDFs to produce the
  complete study per the locked decisions above.

### Pending task — Thread class / gender data model
- **`4_THREAD_DATA` cannot correctly represent external (bolt) vs. internal
  (nut) thread tolerances** — confirmed against ASME B1.1 and ISO 965-1/965-2
  that `ThreadClass`/`MajorDia`/`PitchDia`/`MinorDia` are genuinely different
  numeric tables per side, not a label swap. Live impact: `THREAD_INCH_B1_1`
  is shared by both bolt and nut standards today. Full scoping, decisions,
  and data-sourcing plan in `docs/TASK_Thread_Gender_Model.md`.
  **Phase 1a (metric, THREAD_METRIC_ISO724) generated and delivered**
  2026-08-20 as `SBS_Thread_Gender_Split_METRIC_Phase1a_2026-08-20.xlsx`
  (392 cited rows + 34 Sheet-1 gender tags; M68 flagged TBD, needs an
  ISO 965-1 formula calc) — **not yet pasted into the live Sheet.**
  **Phase 1b (inch, THREAD_INCH_B1_1) generated and delivered** 2026-08-20
  as `SBS_Thread_Gender_Split_INCH_Phase1b_2026-08-20.xlsx` (544 rows
  covering all 68 real size/tpi blocks + 29 Sheet-1 gender tags). Values
  are *calculated* from ASME B1.1 §5.8.1/5.8.2 formulas (not transcribed
  from Table 4) — the published table's stacked-class layout proved
  unreliable to parse from PDF text (caught via cross-check against the
  sheet's own existing values before any data was trusted); the formula
  method was validated against Table 4 on two sizes before being used for
  all 68. Also flagged (not fixed): row ~478
  (`THREAD_INCH_B1_1|size:|tpi:1.0`) has a blank size segment, same
  missing-size-prefix pattern as the NPT/NPTF pipe threads. **Not yet
  pasted into the live Sheet.**
  Resolver code change (reading Sheet 1's `ThreadGender`) still needs
  separate explicit approval before any HTML edit.

### Data not yet pasted into the workbook
- vB9's **Color-sentinel cells** ("Not Specified" first in Color's `DependsOnValue`
  + union keys in finish's `DependsOnValue`).
- **Data Pack v1 cells/blocks.**
- **RULE-1** validation row (HDG + Steel + Grade-8 hydrogen-embrittlement warning) —
  in pack v1, not yet in the sheet.

### Data hygiene
- **RULE-2:** normalize inconsistent Sheet 7 `Prop_Name` vocabularies across zinc blocks.
- **Sheet 4 PropKey population** (`size_designation`, `tensile_area`, `thread_standard`)
  — sheet-owner task from the v118 spec. Thread section works display-only without it;
  **Installation Guidance proof-load needs `tensile_area`.**

### Engineering / product decisions still open
- **Compare thread rows align by display name** — PropKey alignment is a possible
  future enhancement.
- **`k_factor` still keyed by `finish_specification`** — a redesign doc wanted it
  by-finish; works as-is.
- **vB8 parallel-fetch timing** (the ⏱ PERF badge reading) was never captured/reported
  — worth measuring. Baseline was 5.16 s sequential; hardcode POC hit 0.16 s (fetch is
  ~99% of load), so a sheet-authored **hybrid snapshot** is the recommended end-state
  if sub-second load matters after parallel fetch.

## Doc-sync issue (introduced by the move)

The guide docs (`00–05`, `INDEX`) describe **v100** and deny the existence of the
manifest/SectionOrder engine, validation-engine-v2, EAV thread rewrite, and parallel
loading — all of which the handoff says were built (v113 / v115 / v118 / vB8). The
guides therefore also **list already-fixed items as "top issues"** (e.g. the
sequential-load hang, fixed in vB8). **Re-syncing the guides to the vB9 code is an
open documentation task.** Until then, treat `HANDOFF_New_Chat.md` + the HTML header
as authoritative.
