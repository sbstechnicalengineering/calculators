# 📦 SBS TDS Generator — Handoff Package (v100)

**Reflects:** `SBS_TDS_Generator_GSheet_v100.html` ("Live Version 1.0")
**Status:** In development; known issues documented; docs re-synced to the code.

> These guides were rewritten to match the actual shipped code. If you have older
> copies mentioning a "manifest" / "Sheet 1b" / `buildSections()` / `resolveFinish()`,
> discard them — that architecture is not in this build.

---

## Contents

| File | Purpose | Audience |
|---|---|---|
| `00_PROJECT_OVERVIEW.md` | Architecture, sheet list, section building, known issues | Everyone |
| `01_CASCADE_SYSTEM_GUIDE.md` | Single- and multi-parent cascades | Developers |
| `02_EAV_DATA_GUIDE.md` | Data structure + real column names (filename keeps the legacy "EAV" name) | Developers, data analysts |
| `03_CONTEXT_MEMORY.md` | Gotchas, code navigation, cleanup targets | Developers |
| `04_QUICK_START_NEW_STANDARD.md` | Adding a standard, step by step | Data analysts |
| `05_CORPORATE_HANDOFF_CHECKLIST.md` | Migration + data-plumbing verification | Project manager |
| `SBS_TDS_Generator_GSheet_v100.html` | The tool | — |

---

## Read in this order
1. `00_PROJECT_OVERVIEW.md` (the big picture — start here)
2. `03_CONTEXT_MEMORY.md` (gotchas before you touch anything)
3. `01_CASCADE_SYSTEM_GUIDE.md` and `02_EAV_DATA_GUIDE.md` (as needed)
4. `04_QUICK_START_NEW_STANDARD.md` (when adding standards)
5. `05_CORPORATE_HANDOFF_CHECKLIST.md` (for the migration)

---

## The 60-second mental model
- One HTML file. On load it fetches **ten published-CSV sheets sequentially**, builds
  in-memory maps, and renders TDS/Compare/Inspect tabs.
- **Sections come from three hardcoded builders** (bolt / washer / rivet), chosen by
  matching substrings in the `StandardID` (`IFI`/`RIVET`, `WASHER`/`7089`, else bolt).
- Dimensional / mechanical / chemical data is **ConfigKey-addressed** (ConfigKey
  carried forward down a block; blank `Layout` hides a Sheet-5 row).
- **Cascades** support one or many parents (`+`-joined compound keys).
- **Finishes** live in Sheet 7 (keyed by `FinishCode`) but are resolved by fuzzy
  display-name match at render time.
- **Validation banners** come from Sheet 11. **Print + PDF export** both work.

---

## Sheets at a glance

| Tab | Loaded as | Role |
|---|---|---|
| 1_STANDARDS_CATEGORIES | `standards` | Standard metadata; drives the dropdowns |
| 3_PART_INPUTS | `partInputs` | Section-2 field config + cascades |
| 4_THREAD_DATA / 4b_THREAD_TOOLTIPS | `thread` / `threadTooltips` | Thread dims + tooltips |
| 5_DIMENSIONAL_DATA | `dimensional` | Dimensional (ConfigKey) |
| 6_MECHANICAL_PROPS | `mechanical` | Mechanical (ConfigKey) |
| 7_FINISH_DATA | `finish` | Finish rows (FINISH_MAP) |
| 7b_FINISH_CODES | `finishCodes` | **Fetched but unused — remove** |
| 8_CHEMICAL_DATA | `chemical` | Chemical (ConfigKey) |
| 11_VALIDATION_RULES | `validation` | Validation banners |

No Sheet 1b (manifest) and no Sheet 9 (patch) exist in this build.

---

## Top open items
1. **Load-time hang** ("Loading 4 — Thread Data") → parallelise the fetches.
2. **Remove the dead 7b fetch.**
3. **Harden finish resolution** (match by code, not name).
4. **Strip debug `console.log`s** from validation.
5. **Resolve the data plumbing for handoff** — see `05_CORPORATE_HANDOFF_CHECKLIST.md`
   (which workbook feeds the `2PACX…` publish token, and who owns it).
