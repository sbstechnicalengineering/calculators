# SBS Fastener TDS Generator — Project Overview

> **Accuracy note (rewritten to match code):** This guide describes the actual
> shipped file **`SBS_TDS_Generator_GSheet_v100.html`** ("Live Version 1.0").
> Earlier versions of these docs described a *manifest-driven* architecture that
> was never built in this file. Where this guide and the code disagree, the code
> is authoritative. Example data values (StandardIDs, option strings) are
> **illustrative**; the live Google Sheet is the source of truth for actual values.

## Purpose

A single-file HTML tool (embedded JavaScript + CSS) that generates Technical Data
Sheets (TDS) for industrial fasteners. All content pulls from Google Sheets
published as CSV endpoints, so adding or updating a standard is (mostly) a
data-entry task in the sheet rather than a code change. Adding a *new part family*
with a different section layout does currently require a code change (see
"Section building" below).

**Live deployment:** `shop.specialtybolt.com/technical/master-tds-insp-generator`

---

## Architecture at a Glance

### The Data Flow

1. **Google Sheets** (single source of truth for data)
   - Ten CSV endpoints, all published from one workbook via the *publish-to-web*
     token `2PACX-1vQ_0ZF64G4…` (see `SHEET_URLS` at the top of the `<script>`).
   - Each endpoint is a `gid`-addressed tab exported as CSV.

2. **HTML tool** (all logic in one file)
   - On load, `loadAllData()` fetches every CSV **sequentially** (one after
     another), with a `corsproxy.io` fallback if a direct fetch fails.
   - `buildIndexes()` parses the rows into in-memory lookup maps.
   - User picks Part Type → Standard → the tool renders input fields (Section 2).
   - User fills fields → the tool builds the TDS by looking up data by ConfigKey.
   - Tabs: **Main TDS**, **Compare** (two standards side by side), **SDS/Inspect**.

3. **Output**
   - Rendered HTML TDS, plus **Print** (`window.print()`) and **Download PDF**
     (jsPDF + html2canvas) — both are implemented.

### Section building (important — no manifest)

Data sections are produced by three **hardcoded** JavaScript functions:
`buildBoltSections()`, `buildWasherSections()`, `buildRivetSections()`. Which one
runs is decided by string-matching the `StandardID`:

```js
const isRivet  = stdId.includes('IFI') || stdId.includes('RIVET');
const isWasher = stdId.includes('WASHER') || stdId.includes('7089');
const isBolt   = !isRivet && !isWasher;   // default
```

**Consequence:** the StandardID string controls routing. A bolt standard whose ID
happens to contain `WASHER`, or a nut/screw that should render like a bolt, will
be routed by these substrings. Name StandardIDs with this in mind.

---

## Sheets Loaded (from `SHEET_URLS` / `loadAllData`)

| Load step | Key in code   | Tab (gid)                | Purpose |
|---|---|---|---|
| 1  | `standards`     | 1_STANDARDS_CATEGORIES (1859895872) | One row per standard: name, category, thread key, image, URLs |
| 3  | `partInputs`    | 3_PART_INPUTS (107019329)           | Section 2 input-field config (one row per field per standard) |
| 4  | `thread`        | 4_THREAD_DATA (813242915)           | Thread dimensions, keyed by `ThreadStandardID\|Size\|TPI` |
| 4b | `threadTooltips`| 4b_THREAD_TOOLTIPS (1327470550)     | Tooltip text keyed by thread property name |
| 5  | `dimensional`   | 5_DIMENSIONAL_DATA (1072264072)     | Dimensional rows (EAV, ConfigKey-addressed) |
| 6  | `mechanical`    | 6_MECHANICAL_PROPS (86934510)       | Mechanical rows (EAV, ConfigKey-addressed) |
| 7  | `finish`        | 7_FINISH_DATA (241102801)           | Finish rows, keyed by `FinishCode` — builds `FINISH_MAP` |
| 7b | `finishCodes`   | 7b_FINISH_CODES (301134754)         | **Fetched but unused** — see Known Issues |
| 8  | `chemical`      | 8_CHEMICAL_DATA (468507148)         | Chemical composition (EAV, ConfigKey-addressed) |
| 11 | `validation`    | 11_VALIDATION_RULES (1609865007)    | Per-standard validation banners |

There is **no Sheet 1b (manifest)** and **no Sheet 9 (patch)** in this build.
`patch` exists only as a Section-2 field value, not as its own data sheet.

---

## In-Memory Maps (built by `buildIndexes()` and `onTypeChange()`)

- `STANDARD_MAP[standardID]` — metadata row (name, catName, threadKey, partImg, URLs…)
- `FIELDS_MAP[standardID]` — array of Section-2 field configs, sorted by `FieldOrder`
- `THREAD_MAP["stdID|size|tpi"]` — one flat thread row
- `DIM_MAP[configKey]` — `{ Dim_Name: Dim_Value, …, _rows:[…] }`
- `MECH_MAP[configKey]` — `{ Prop_Name: "Prop_Value Unit", … }`
- `FINISH_MAP[finishCode]` — finish row (name, standard, thickness, salt-spray, …)
- `CHEM_MAP[configKey]` — `{ Element_Name: Element_Value, … }`
- `VALID_MAP[standardID]` — array of rule objects (built inside `onTypeChange`)
- `THREAD_TOOLTIP_MAP[propertyName]` — tooltip string (built inside `onTypeChange`)

> Note: `VALID_MAP` and `THREAD_TOOLTIP_MAP` are (re)built each time the Part Type
> changes rather than once at load — a minor inefficiency, not a bug.

---

## Key Implementation Patterns

### 1. ConfigKey addressing
Dimensional, mechanical, and chemical data are looked up by a **ConfigKey** string.
In the sheet the ConfigKey appears only on the *first row* of each block; the code
**carries it forward** to the rows beneath it (`DIM_MAP` and `CHEM_MAP` both do this).
A row with a blank `Layout` column is treated as hidden and excluded from output.

### 2. Codes vs. display names
Machine codes and display names must not be mixed in the same key. Finishes are the
main place this matters: `FINISH_MAP` is keyed by `FinishCode` (e.g. `ZINC_CLEAR`),
but the current TDS renderer resolves the user's finish by **fuzzy matching the
display name** against `FINISH_MAP[*].name` (exact, `startsWith`, then a loose
compare). This works but is fragile; see 03_CONTEXT_MEMORY → Known Issues.

### 3. Cascading dependencies (single AND multi-parent)
`DependsOnField` may name one parent (`bodyMaterial`) or several
(`bodyMaterial,mandrelMaterial`). Multi-parent keys join parent values with `+`.
This is fully implemented in both the Main TDS and Compare tabs. See
**01_CASCADE_SYSTEM_GUIDE.md**.

### 4. Validation banners (Sheet 11)
`evaluateValidationRules()` reads simple `LHS op RHS` conditions (e.g.
`length > thread_length`), where RHS can be another field, a numeric literal, or a
fuzzy-matched dimensional value, times an optional `Threshold` multiplier. Triggered
rules render as info/warning/error banners on the TDS.

### 5. Print & PDF
`window.print()` (Print buttons) and a jsPDF + html2canvas path (Download PDF) are
both wired up. There is no server-side rendering.

---

## Known Issues & Roadmap

### Active issues
1. **Load performance / "Loading 4 — Thread Data" hang.** CSVs load one at a time
   in a `for … await` loop; a slow or large sheet (or a fall-through to the
   `corsproxy.io` fallback) stalls everything after it. Loading in **parallel**
   (`Promise.all`) and checking whether Thread Data is oversized are the first
   things to try.
2. **Dead 7b fetch.** `7b_FINISH_CODES` is loaded into `DB.finishCodes` and never
   used (`FINISH_MAP` is built from Sheet 7). It's a wasted sequential round-trip;
   safe to drop. *(Slated for cleanup.)*
3. **Fragile finish resolution.** Fuzzy display-name matching can mis-resolve if two
   finish names share a prefix. A code-based lookup would be more robust.
4. **Debug logging left in.** `evaluateValidationRules()` logs every rule to the
   console on each render — noise, and worth removing for production.

### Not built (despite older docs claiming otherwise)
- Manifest-driven sections / Sheet 1b.
- A consolidated single finish sheet that eliminates 7b (7b still exists, just unused).
- A `resolveFinish()` spec-specific dual index.

### Open product decisions
- **Head-marking symbols** — still unrepresented; Google Drive image embedding is the
  leading idea.
- **Scale testing** across the intended part families (bolt, screw, nut, ring, rivet,
  washer) once routing-by-StandardID is confirmed to hold up.

---

## Development Workflow (short version)

- **Add data to an existing part family:** edit the Google Sheet only (Sheets 1, 3,
  5, 6, 7, 8, 11 as needed). See **04_QUICK_START_NEW_STANDARD.md**.
- **Add a new part family with a different layout:** requires a new `build…Sections()`
  function and a routing branch — this is a code change.
- **Deploy:** single file; upload the updated `.html`. No build step.

---

## File Locations

- **HTML tool:** `SBS_TDS_Generator_GSheet_v100.html`
- **Data:** Google Sheets, published via token `2PACX-1vQ_0ZF64G4…` (see `SHEET_URLS`)
- **Live deployment:** `shop.specialtybolt.com/technical/master-tds-insp-generator`
