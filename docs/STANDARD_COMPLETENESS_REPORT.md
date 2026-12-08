# Standard Completeness Audit — Full Sweep

**Date:** 2026-12-08
**Scope:** Every `StandardID` in the live `DB.standards` catalog (338 deduplicated entries), driven through the real production UI at `http://localhost:8743/SBS_TDS_Generator_BETA.html` (dev copy of `SBS_TDS_Generator_BETA.html`).

**Definition of "complete" used for this audit** (user's own words, verbatim):
> "COMPLETE means part inputs are correct for standard and each input correctly fires a TDS."

**Depth:** Full sweep — every Thread Size option tested exhaustively for every standard that has one. See **Scoping Note on Length sampling** below for the one deliberate exception.

---

## Summary

| Category | Count | Meaning |
|---|---|---|
| **Total StandardIDs in catalog** | 338 | Deduplicated `DB.standards` |
| **Not yet built** | 316 | Catalog placeholder — UI shows "This standard has not yet been built in the database." Not a bug; just unimplemented. |
| **Untestable** | 2 | Harness could not select the standard in the dropdown (likely data-hygiene issue, see below) |
| **No size field** | 0 | N/A this sweep — every testable standard had a Thread Size axis |
| **Testable (actually implemented)** | 20 | Standards with real `FIELDS_MAP`/`STANDARD_MAP` logic |
| → **Complete** | 6 | Every Thread Size × sampled Length combo rendered full data, no gaps |
| → **Incomplete** | 14 | At least one combo failed to resolve one or more sections |
| **Total combos tested** (testable standards only) | 935 | Thread Size × Length(×3 sample) combinations |
| **Total failing combos** | 235 | ~25% of tested combos on the 20 implemented standards |

**Headline takeaway:** Of the 338 StandardIDs in the catalog, only 20 (~6%) are actually implemented with data logic at all — the other 316 are intentional placeholders ("not yet built"), not data bugs. **Of those 20 implemented standards, 14 (70%) have at least one dropdown-selectable combination that fails to produce a complete TDS** — almost always missing DIMENSIONAL DATA for the smallest (and occasionally largest) size in the standard's range. This is a systemic small/oversize-exclusion gap, not scattered one-off typos.

---

## INCOMPLETE Standards (14) — full detail

Sorted by failure count, worst first. Up to 5 example failing combos shown per standard (full list captured in the raw sweep data, available on request).

### 1. `ISO_4162_HexagonFlangeBoltSmallSeries` — ISO 4162 - Hex Flange Bolt
**69 / 90 combos failing.** DIMENSIONAL DATA section missing entirely for every length sampled at **M1.6, M2, M2.5** (and most of M3). Matches the same small-metric-size exclusion pattern seen in DIN_6921 and DIN961 below — likely a shared Sheet 5 data gap across small ISO/DIN metric flange-bolt families.
- `threadSize=M1.6, length=12` — DIMENSIONAL DATA section missing entirely
- `threadSize=M1.6, length=140` — DIMENSIONAL DATA section missing entirely
- `threadSize=M1.6, length=500` — DIMENSIONAL DATA section missing entirely
- `threadSize=M2, length=12` — DIMENSIONAL DATA section missing entirely
- `threadSize=M2, length=140` — DIMENSIONAL DATA section missing entirely

### 2. `DIN_6921_FLBOLT` — DIN 6921 - Hex Flange Bolt
**67 / 90 combos failing.** This is the standard fixed earlier this session (IFI-111/DIN_6921 Layout+threadSize token + lg/ls restructuring). Under the user's stricter "every input must fire a TDS" definition, the **small manufactured-size gaps (M1.6, M2, M2.5...) are correctly flagged as incomplete** rather than silently excused as "not manufactured at that size" — that judgment call from earlier in this project is superseded by today's audit scope. Also has a standing non-size-specific **Thread section missing/empty** issue.
- `(general)` — Thread section missing/empty
- `threadSize=M1.6, length=12` — no size-specific DIMENSIONAL DATA (bare=1, rendered=1)
- `threadSize=M1.6, length=140` — no size-specific DIMENSIONAL DATA (bare=1, rendered=1)
- `threadSize=M1.6, length=500` — no size-specific DIMENSIONAL DATA (bare=1, rendered=1)
- `threadSize=M2, length=12` — no size-specific DIMENSIONAL DATA (bare=1, rendered=1)

### 3. `DIN961` — DIN 961 - Hex Head Cap Bolts Fine Pitch Thread (Fully Threaded)
**36 / 90 combos failing.** Same small-size (M1.6, M2, M2.5...) DIMENSIONAL DATA gap pattern as #1 and #2.
- `threadSize=M1.6, length=12` — DIMENSIONAL DATA section missing entirely
- `threadSize=M1.6, length=140` — DIMENSIONAL DATA section missing entirely
- `threadSize=M1.6, length=500` — DIMENSIONAL DATA section missing entirely
- `threadSize=M2, length=12` — DIMENSIONAL DATA section missing entirely
- `threadSize=M2, length=140` — DIMENSIONAL DATA section missing entirely

### 4. `ASME_B182_ASKEWHEADBOLT` — ASME B18.2.1 - Askew Head Bolt
**14 / 24 combos failing.** Small-size gap at the inch-fractional end (1/4", 5/16"). Also has a general **Thread section missing/empty** issue.
- `(general)` — Thread section missing/empty
- `threadSize=1/4, length=0.25` — DIMENSIONAL DATA section missing entirely
- `threadSize=1/4, length=4.375` — DIMENSIONAL DATA section missing entirely
- `threadSize=1/4, length=12.00` — DIMENSIONAL DATA section missing entirely
- `threadSize=5/16, length=0.25` — DIMENSIONAL DATA section missing entirely

### 5. `ASME_B182_HEAVYHEXCAPBOLT` — ASME B18.2.1 - Heavy Hex Bolt
**13 / 24 combos failing.** Same small-fractional-size gap (1/4", 5/16").
- `threadSize=1/4, length=0.25` / `4.375` / `12.00` — DIMENSIONAL DATA section missing entirely
- `threadSize=5/16, length=0.25` / `4.375` — DIMENSIONAL DATA section missing entirely

### 6. `ASME_B182_HEAVYHEXCAPSCREW` — ASME B18.2.1 - Heavy Hex Cap Screw
**13 / 24 combos failing.** Identical pattern to #5.
- `threadSize=1/4, length=0.25` / `4.375` / `12.00` — DIMENSIONAL DATA section missing entirely
- `threadSize=5/16, length=0.25` / `4.375` — DIMENSIONAL DATA section missing entirely

### 7. `DIN_933_HEXSCREW` — DIN 933 - Hex Head Cap Bolts
**8 / 90 combos failing.** Different pattern from the above — this is an **oversize** gap, not an undersize one: M56 and M60 (the largest sizes) have a bare-row fallback (4 generic rows) but no size-specific detail rows render, at the longer lengths.
- `threadSize=M56, length=140` / `500` — no size-specific DIMENSIONAL DATA (bare=4, rendered=0)
- `threadSize=M60, length=12` / `140` / `500` — no size-specific DIMENSIONAL DATA (bare=4, rendered=0)

### 8. `ISO_4017_HEXSCREW` — ISO 4017 - Hex Head Cap Bolts (Fully Threaded)
**3 / 90 combos failing.** Narrow gap: M7 (longer lengths) and M8 (shortest length) only.
- `threadSize=M7, length=140` / `500` — DIMENSIONAL DATA section missing entirely
- `threadSize=M8, length=12` — DIMENSIONAL DATA section missing entirely

### 9. `ISO_4014_HEXBOLT` — ISO 4014 - Hex Head Cap Bolts (Partially Threaded)
**3 / 90 combos failing.** Identical narrow gap to #8 (M7/M8 boundary) — the earlier session's IFI-111/ISO fixes did not touch this standard; worth checking if it shares the same Sheet 5 data boundary issue.
- `threadSize=M7, length=140` / `500` — DIMENSIONAL DATA section missing entirely
- `threadSize=M8, length=12` — DIMENSIONAL DATA section missing entirely

### 10. `ASME_B182_HEXCAPSCREW` — ASME B18.2.1 - Hex Cap Screw / Hex Bolt
**3 / 22 combos failing.** Narrow gap at the large end (5/8", 3/4").
- `threadSize=5/8, length=4.375` / `12.00` — DIMENSIONAL DATA section missing entirely
- `threadSize=3/4` — DIMENSIONAL DATA section missing entirely

### 11. `ASME_B182_SQHEADBOLT` — ASME B18.2.1 - Square Head Bolt
**3 / 24 combos failing.** Narrow gap, mid-range (9/16", 5/8").
- `threadSize=9/16, length=4.375` / `12.00` — DIMENSIONAL DATA section missing entirely
- `threadSize=5/8, length=0.25` — DIMENSIONAL DATA section missing entirely

### 12. `ISO_7089_WASHER` — ISO 7089 - PLAIN WASHER - GRADE A
**1 / 29 combos failing.** Not a size gap — a standing, non-size-specific **Finish section missing/empty** issue (affects the standard as a whole, not one size).

### 13. `IFI_111_HEXFLANGESCREWS` — IFI-111 - Hex Flange Screw
**1 / 24 combos failing.** The standard fixed earlier this session. Holding up well under the stricter audit — only remaining issue is a standing, non-size-specific **Retention (patch data) section missing/empty**, unrelated to today's earlier ConfigKey fix.

### 14. `ASME_B182_6LOBEHEADSCREW` — ASME B18.2.1 - Lobe Head Screw
**1 / 24 combos failing** (general, not size-specific) — but this one general failure is actually **four sections at once**: Thread, Mechanical, Finish, and Chemical all missing/empty. This looks more like a wholesale missing data block for this StandardID than a partial gap — **recommend checking this one first**, it's likely the cheapest full fix in this list.

---

## Data-hygiene note: 2 standards could not be tested (`untestable`)

- `ASME_B18.16.4_SERRFLGLOCKNUT` — ASME B18.16.4 - Serrated Flange Lock Nut
- `ASME_B18.16.6_PREVTORQLOCKNUT` — ASME B18.16.6 - Nylon Insert Locknuts

Both failed at the harness's dropdown-selection step ("standard option not found"). The likely cause: **Sheet 1 (`standards`) has a duplicate StandardID row** for each of these — the harness's dedup logic keeps the first-seen `StandardName` string, which apparently does not exactly match the text currently shown in the live dropdown (dropdown option text must match `StandardName` verbatim for the harness, and likely for the real app's own lookups too, per `FinishName` exact-match precedent elsewhere in the engine). **Not yet manually root-caused** — recommend a direct check of Sheet 1 for duplicate rows under these two StandardIDs before assuming this is a cosmetic harness artifact; it may be a genuine live dropdown issue affecting real users.

---

## COMPLETE Standards (6)

These 6 implemented standards passed every Thread Size × sampled-Length combo with no missing sections:

| StandardID | Name | Combos tested |
|---|---|---|
| `ASME_B182_FLBOLT` | ASME B18.2.1 - HEX FLANGE BOLT | 24 |
| `IFI_116_RIVET` | IFI-116 - MULTI-GRIP BLIND RIVET | 4 |
| `ASME_B182_TBOLT` | ASME B18.2.1 - Tap Bolt | 24 |
| `DIN_126_WASHER` | DIN 126 - Flat Washer | 29 |
| `DIN_433-1_WASHER` | DIN 433 - Flat Washer-1 | 29 |
| `DIN_931_HEXBOLT` | DIN 931 - Hex Head Cap Bolts | 90 |

---

## NOT YET BUILT (316)

The overwhelming majority of the catalog. These StandardIDs exist in Sheet 1 but have no `FIELDS_MAP`/`STANDARD_MAP` entry — selecting them in the UI shows the literal message **"This standard has not yet been built in the database"** instead of Step-2 input fields. This is intentional, documented product behavior (a placeholder state), not a bug. Full list of 316 IDs is in the raw sweep checkpoint data (available on request) — it spans the bulk of the MS-series, NAS-series, many ISO/JIS/DIN variants, and most SAE entries.

---

## Scoping note: Length was sampled, not swept exhaustively

Thread Size was tested **exhaustively** — every dropdown-offered value, for every standard. **Length was not** — `#f_length` is a generic, non-cascading dropdown (confirmed empirically: on ASME B18.2.1, all 8 Thread Size values produced the identical 55-entry Length list). Exhaustively crossing Thread Size × Length would have meant 10,000+ combos across the 20 implemented standards alone, for no additional signal beyond what Thread Size already drives.

**Deliberate tradeoff made:** for each Thread Size, only 3 Length values were sampled — the first, middle, and last entries in that field's option list at the time of testing. This is disclosed, not hidden: it means a length-specific gap that falls strictly between two sampled values (e.g., a bug only at length=200 when 12/140/500 were sampled) could exist undetected. Given Length's confirmed non-cascading behavior, this risk is believed to be low, but it is a real gap in sweep exhaustiveness and should be stated as such if this report is relied on for a compliance/audit purpose.

---

## Systemic gap (not counted against individual standards): INSTALLATION GUIDANCE section

7 standards **declare** themselves eligible for the Installation Guidance section (inch-thread, proof-load-capable) but it **never renders** for any of them:

`ASME_B182_FLBOLT`, `DIN_6921_FLBOLT`, `DIN_7964_ReducedShankBolt`, `IFI_111_HEXFLANGESCREWS`, `ISO_4014_HEXBOLT`, `ISO_4017_HEXSCREW`, `ISO_4162_HexagonFlangeBoltSmallSeries`

Per the engine source, this section only renders when `isInchThread && !isNaN(kf) && !isNaN(dInch) && proofLoadForceCalc > 0` — gated on `tensile_area` (a Sheet 4 thread PropKey) being populated. This is a **known, pre-existing, already-documented systemic gap** (per `STATUS.md`: "Installation Guidance proof-load needs tensile_area") — **not** counted against the individual standards above in the INCOMPLETE list, to avoid flooding every affected standard's fail list with the same known root cause. **Recommended fix:** populate `tensile_area` in Sheet 4 for the relevant thread sizes once, which should resolve Installation Guidance across all 7 (and likely more, once those standards graduate out of "not yet built").

---

## Recommended priority order for fixes

1. **`ASME_B182_6LOBEHEADSCREW`** — 4 sections missing at once on a single general failure; looks like one missing data block, likely the cheapest full fix.
2. **Small-metric-size DIMENSIONAL DATA gap** (`ISO_4162_HexagonFlangeBoltSmallSeries`, `DIN_6921_FLBOLT`, `DIN961`) — same M1.6/M2/M2.5 pattern across 3 standards; likely one shared Sheet 5 data gap, worth investigating together.
3. **Small-fractional-size DIMENSIONAL DATA gap** (`ASME_B182_ASKEWHEADBOLT`, `ASME_B182_HEAVYHEXCAPBOLT`, `ASME_B182_HEAVYHEXCAPSCREW`) — same 1/4"-5/16" pattern across 3 ASME B18.2.1 variants; also likely a shared data gap.
4. **2 untestable duplicate-StandardID standards** — verify/fix Sheet 1 data hygiene.
5. Narrow single/few-combo gaps (`ISO_4017_HEXSCREW`, `ISO_4014_HEXBOLT`, `ASME_B182_HEXCAPSCREW`, `ASME_B182_SQHEADBOLT`, `DIN_933_HEXSCREW`) — low-volume, standard-specific.
6. Standing non-size-specific section gaps (`ISO_7089_WASHER` Finish, `IFI_111_HEXFLANGESCREWS` Retention) — isolated, one section each.
7. Installation Guidance `tensile_area` gap — one shared root cause, 7+ standards benefit.

All of the above are **diagnosis only** — per project standing rules, no HTML or Google Sheet edits were made during this audit. Any fix requires either an exact-cell Sheet data fix (once diagnosed from the workbook export) or explicit user approval for an HTML/JS change.
