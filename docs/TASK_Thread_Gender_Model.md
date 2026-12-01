# TASK — Thread Class / Gender (External vs. Internal) Data Model

_Scoping document. Not yet started — no Sheet or HTML edits made. Mirrors the
locked-decisions format used for the Finish Standards Data Pack task._

## 1. Problem statement

`4_THREAD_DATA` stores exactly one `ThreadClass`/`MajorDia`/`PitchDia`/
`MinorDia` value set per `ConfigKey` (`ThreadStandardID|size:X|second:Y`).
Confirmed by direct review of **ASME B1.1-2002** (IFI abstract) and
**ISO 965-1:1980 / ISO 965-2:1998** (source PDFs in
`Standards (not password protected)/`) that this is structurally wrong:
external (bolt) and internal (nut) threads have **separate tolerance
tables with different formulas**, not just a different class letter.

Evidence:
- ASME B1.1 Table 4 — separate External/Internal column blocks; internal
  major diameter is "for reference only" (§5.5) and has its own tolerance
  formula (§5.8.2) distinct from external's (§5.8.1).
- ISO 965-1 — Table 3 (nut minor dia, grades 4-8) vs. Table 4 (bolt major
  dia, grades 4/6/8 only — 5 and 7 don't exist for bolts) vs. Table 5 (nut
  pitch dia) vs. Table 6 (bolt pitch dia, grades 3-9). Fundamental
  deviation formulas have opposite sign: `EI_G = +(15+11P)` (nut, positive)
  vs. `es_g = -(15+11P)` (bolt, negative).
- ISO 965-2 Tables 1-4 give non-overlapping numeric ranges for the same
  nominal size, e.g. M8 coarse: internal pitch dia 7.188–7.348mm vs.
  external pitch dia 7.042–7.160mm.

**Live impact confirmed**: `THREAD_INCH_B1_1` (one `ThreadDataKey`) is
referenced by both `ASME_B182_FLBOLT` (external) and multiple nut
standards (`ASME_B1822_NUT`, `ASME_B18.2.2_HeavyHexNut`, the lock-nut
standards). Every nut standard sharing this key is drawing from a single
data block that cannot be correct for an internal thread.

**Additional finding**: the sheet's *current* M8 metric-coarse `PitchDia`
value (`7.160 / 7.188`) doesn't even cleanly match one gender — `7.160`
equals ISO 965-2's external max, `7.188` equals its internal min. The
existing data reads like a hybrid/clearance-envelope number, not either
thread's true tolerance band. This is not a simple "wrong for nuts" fix;
the values need to be resourced fresh, not re-split from what's there.

**Left-hand threads are a separate, much simpler problem**: ASME B1.1
§6.3 confirms LH is a pure designation suffix (`1/4-20 UNC-3A-LH`) with no
separate dimensional table. No Sheet 4 changes needed for this piece.

## 2. Decisions to lock before starting

| # | Decision | Recommendation | Status |
|---|---|---|---|
| 1 | Which `ThreadStandardID`s get gender-split first? | `THREAD_INCH_B1_1` (highest collision risk — confirmed shared bolt+nut) and `THREAD_METRIC_ISO724` (need to confirm same sharing pattern) first; `THREAD_INCH_UNJ` and pipe threads phased later or excluded | OPEN |
| 2 | Values policy | Spec minimums/maximums only, every number cites table + standard (same policy as the Finish Standards Data Pack) | Proposed, matches existing project convention |
| 3 | Default gender fallback | Blank `ThreadGender` on Sheet 1 = `External` (preserves all current bolt/screw standards untouched) | Proposed |
| 4 | Regenerate scope | Phase 1: `THREAD_INCH_B1_1` + `THREAD_METRIC_ISO724` only, since these are the shared/colliding keys. Defer `THREAD_INCH_UNJ` and pipe threads. | OPEN — confirm with user |
| 5 | LH field — same task or separate? | Separate, smaller task (Sheet 3 field + display-layer callout change only, no Sheet 4 involvement) | Proposed split |
| 6 | Pipe threads (NPT/NPTF) | Out of scope here — NPT/NPTF use a single tapered-fit system, no A/B external/internal split; the [pending pipe-size data gap](../SBS_Thread_ConfigKey_Fixes_2026-08-20.xlsx "NPT_NPTF_UNRESOLVED" tab) is a separate, already-flagged issue | Confirmed out of scope |

## 3. Deliverable spec

1. **Sheet 1 (`1_STANDARDS_CATEGORIES`)**: new column `ThreadGender` ∈
   `External` / `Internal`, blank = `External`. Populate explicitly only
   for nut/tapped-hole StandardIDs (one-time tagging pass).
2. **Sheet 4 (`4_THREAD_DATA`)**: add `ConditionFieldKey` /
   `ConditionOperator` / `ConditionValue` (slot 1 only — same 3 columns
   already used on Sheets 5-9). For every size block in the Phase-1
   standards, split `ThreadClass`, `MajorDia`, `PitchDia`, `MinorDia` into
   two condition-gated rows (`thread_gender == External` /
   `thread_gender == Internal`), sourced fresh from the cited tables —
   **not** derived from the current hybrid values. `Size_TPI`,
   `SeriesDesignation`, `ThreadStandard` stay single-row (gender-invariant).
3. **Resolver change (code — needs explicit HTML-edit approval per
   standing rule 1, separate from this data-scoping doc)**: when building
   the Thread section, read the current StandardID's `ThreadGender` from
   `STANDARD_MAP` (default `External`), inject it as `thread_gender` into
   the same value-bag `extractConditions()` already reads for Sheets 5-9.
   No new evaluator logic — one injected key. Every existing Sheet-4 row
   without conditions is unaffected (backward compatible).
4. **Sheet 3 (`3_PART_INPUTS`) — separate, smaller item**: new
   `thread_hand` field (RH default / LH), gated the normal
   `DependsOnField`/`ManifestScope` way. Display-only: append `-LH` to the
   assembled thread designation string. No Sheet 4 rows, no resolver
   change.

## 4. Data sourcing plan (citations)

| Source | Covers | Gaps found |
|---|---|---|
| ASME B1.1-2002 (IFI abstract), Table 4 | Inch UNC/UNF/8UN, external + internal, up to 4.000" | Sheet's `THREAD_INCH_B1_1` sizes appear to stay ≤4" — needs a quick confirmation pass, not expected to be an issue |
| ISO 965-2:1998, Tables 1-4 | Metric coarse + fine, external + internal, up to M64 | **Sheet has M68**, which is past ISO 965-2's table ceiling — needs computing from the ISO 965-1 formulas (§13) directly, cited as "calculated per ISO 965-1 formula," not a table lookup |
| — | `THREAD_INCH_UNJ` | Not covered by ASME B1.1 at all (UNJ is a MIL-S-8879/AS8879 controlled-root-radius thread) — needs that standard before Phase 2 |
| — | `THREAD_PIPE_NPT`/`NPTF` | Out of scope (see decision #6) |

Note: ISO's "Fine" pitch table (965-2 Table 3/4) is per-pitch, so it
directly covers what the sheet informally splits into "Fine" and "Extra
Fine" for M10/M12 (e.g. `M10 × 1` and `M10 × 1,25` are both present as
distinct rows) — no additional gap there, just a labeling difference.

## 5. Verification plan

- Before regenerating: spot-check 2-3 newly sourced pairs against today's
  values to confirm the hybrid-value theory (Section 1) on more than just
  M8, so the "why we're replacing this" rationale is solid before bulk
  edits.
- Once Sheet edits are drafted: standard project workflow — `node --check`
  + targeted node/jsdom unit test for the resolver's `thread_gender`
  injection, per CLAUDE.md's verified-build workflow, before any HTML
  changes ship.

## 6. Explicitly out of scope for this task

- The actual resolver code change (spec'd in §3.3, not implemented here —
  needs a separate explicit "proceed" per standing rule 1).
- Full re-population of all 1135 Sheet 4 rows — Phase 1 is
  `THREAD_INCH_B1_1` + `THREAD_METRIC_ISO724` only.
- Mechanical properties (Sheet 6) may have the same bolt/nut blind spot
  (proof load differs by gender) — flagged for a future audit, not sized
  or scoped here.
- Pipe thread size/data gaps — tracked separately in
  `SBS_Thread_ConfigKey_Fixes_2026-08-20.xlsx`.
