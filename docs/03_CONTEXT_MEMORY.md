# Project Context & Memory Guide

> **Accuracy note:** Rewritten against `SBS_TDS_Generator_GSheet_v100.html`
> ("Live Version 1.0"). Prior versions of this file described a manifest
> architecture, a consolidated finish sheet, and a `resolveFinish()` spec index —
> **none of which exist in this build.** Trust the code.

This document captures the non-obvious knowledge needed to work on the tool.

---

## Core Design Facts

### 1. Data-driven, but not fully code-free
Adding **data** to an existing part family is a Google-Sheets-only task. Adding a
**new part family with a new layout** is a code change: sections are produced by
three hardcoded builders, not by a manifest.

### 2. Section routing is by StandardID substring
```js
const isRivet  = stdId.includes('IFI') || stdId.includes('RIVET');
const isWasher = stdId.includes('WASHER') || stdId.includes('7089');
const isBolt   = !isRivet && !isWasher;   // default → buildBoltSections
```
Name StandardIDs deliberately: the substrings above decide which builder runs.
A screw or nut that should render like a bolt just needs to *avoid* the rivet/washer
substrings (it falls through to the bolt builder).

### 3. ConfigKey addressing with carry-forward
Sheets 5/6/8 are addressed by a `ConfigKey`. It appears only on the first row of a
block and is carried forward. Sheet 5 rows with a blank `Layout` are hidden. The
most common "missing data" bug is a ConfigKey string mismatch (spaces / caps /
punctuation) between what Section 2 composes and what the sheet stores.

### 4. Finishes: keyed by code, resolved by name
`FINISH_MAP` is keyed by `FinishCode`, but the renderer resolves the user's choice
by matching the **display name** (`FINISH_MAP[*].name`) with exact → `startsWith` →
loose comparison. Keep `FinishName`s distinct or two finishes can collide.

### 5. Cascades support one or many parents
Comma-separated `DependsOnField` + `+`-joined compound keys. Implemented on both the
Main TDS and Compare tabs. See 01_CASCADE_SYSTEM_GUIDE.md.

---

## Loading Pipeline (and the perf issue)

`loadAllData()` walks a `steps` array and fetches each CSV **sequentially**
(`for … await`), updating the progress bar per step. Each `fetchCSV()` tries the
direct published URL and, on failure, falls back to `https://corsproxy.io/?…`.

- The reported **"Loading 4 — Thread Data" hang** is consistent with sequential
  loading: any slow/large sheet (or a fall-through to the proxy) blocks every step
  after it. First remedies to try: fetch in **parallel** (`Promise.all`), and check
  the size/response time of the Thread sheet specifically.
- `VALID_MAP` and `THREAD_TOOLTIP_MAP` are rebuilt inside `onTypeChange()` (every
  Part-Type change), not once at load — cheap, but worth knowing.

---

## Common Gotchas

1. **CSV newlines / multi-line cells.** The parser is RFC-4180 compliant and keeps
   newlines inside quoted fields, so multi-line tooltips survive. Don't use `|` or
   `,` as literal content inside a field that the code splits on those characters.
2. **`||LABEL||` group markers switch the delimiter.** When `Options` (or a
   `DependsOnValue` block) contains `||GROUP||`, items in that block are
   **comma-separated**, not pipe-separated.
3. **`:` vs `=` in DependsOnValue.** `parseCascadeDepVal` uses `=` as the key/value
   separator if present, else the first `:`. Use `=` when a parent value contains a
   colon.
4. **StandardID substrings route the whole TDS** (see Core Design Fact 2).
5. **Blank `Layout` hides a Sheet-5 row** — intentional, but surprising if you
   expect every row to show.
6. **7b is fetched but unused** — see Known Issues.

---

## Known Issues / Cleanup Targets

- **Sequential loading** → the load-time hang (highest priority).
- **Dead `7b_FINISH_CODES` fetch** → remove the `finishCodes` entry from `SHEET_URLS`,
  the `steps` array, and the `DB.finishCodes` slot.
- **Fragile fuzzy finish matching** → consider resolving by `FinishCode` instead of
  display name.
- **Console logging in `evaluateValidationRules()`** → remove the per-rule
  `console.log` before production.

---

## Code Navigation Quick Reference

| Function / block | Purpose | Approx. line |
|---|---|---|
| `SHEET_URLS` | The ten CSV endpoints | ~782 |
| `parseCSV` / `csvToObjects` | RFC-4180 CSV → row objects | ~827 / ~868 |
| `fetchCSV` | Fetch with corsproxy fallback | ~893 |
| `loadAllData` | Sequential fetch loop + progress | ~915 |
| `buildIndexes` | Builds STANDARD/FIELDS/THREAD/DIM/MECH/FINISH/CHEM maps | ~946 |
| `evaluateValidationRules` | Sheet 11 banners | ~1207 |
| `parseCascadeDepVal` | DependsOnValue → map | ~1306 |
| `buildOptionsHtml` / `buildCascadeOptionsHtml` | `<option>`/`<optgroup>` HTML | ~1279 / ~1324 |
| `onTypeChange` | Repopulate standards; builds VALID_MAP & THREAD_TOOLTIP_MAP | ~1390 |
| Main-tab cascade wiring | Section 2 change listeners | ~1540–1620 |
| Section dispatch (`isBolt`/`isWasher`/`isRivet`) | Chooses builder | ~1700 |
| `buildBoltSections` | Bolt/screw/nut TDS sections | ~2143 |
| `buildWasherSections` | Washer TDS sections | ~2423 |
| `buildRivetSections` | Rivet TDS sections | ~2454 |
| Finish resolution (fuzzy name match) | Chosen finish → FINISH_MAP row | ~2225 |
| Download PDF (jsPDF + html2canvas) | PDF export | ~2076 |
| Compare-tab wiring | `cmpA_`/`cmpB_` fields + cascades | ~2560 |

(Line numbers are approximate; search by function name for exact positions.)

---

## Starting a New Session — Checklist
- [ ] Confirm you're on `SBS_TDS_Generator_GSheet_v100.html`.
- [ ] Reproduce the current state (does it still hang on load? which sheet?).
- [ ] Verify the published CSV endpoints still return data (Network tab).
- [ ] Test one single-parent and one multi-parent cascade.
- [ ] Only then start changing things — and bump the version in the header comment
      when you ship.

---

## How to Ask for Help Effectively
Give (1) the exact symptom, (2) the StandardID and the field values selected,
(3) what you expected, and (4) the relevant sheet rows or a `console.log` of the
built map. Point the assistant at this file plus the specific guide (cascade → 01,
data → 02).
