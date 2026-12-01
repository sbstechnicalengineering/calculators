# Quick-Start: Adding a Fastener Standard

> **Accuracy note:** Rewritten against `SBS_TDS_Generator_GSheet_v100.html`. There
> is **no Sheet 1b manifest step** (the older guide's Step 2). Column names below are
> the ones the code reads. Example values are illustrative — copy the shape, not the
> numbers.

## Two cases

- **A. New standard in an existing part family** (bolt, washer, or rivet) → **data
  only**, no code. This is the common case and the rest of this guide covers it.
- **B. New part family with a different section layout** → also needs a code change:
  a new `build…Sections()` function and a routing branch. See
  00_PROJECT_OVERVIEW → "Section building".

## Before you start
Collect the spec: dimensions, mechanical properties, finishes, thread data,
material/grade options, and a part image (Google Drive URL).

---

## Step 1 — Sheet 1 (`1_STANDARDS_CATEGORIES`)
Add one row. Columns the code reads:

| Column | Example | Notes |
|---|---|---|
| `StandardID` | `ASME_B18.3_SHCS` | Underscores, no spaces. **Routing depends on this string** — see below. |
| `StandardName` | `ASME B18.3 Socket Head Cap Screw` | Shown in the Standard dropdown; must be unique |
| `CatName` | `Socket Screw` | Shown in the Part Type dropdown |
| `CategoryID` | `SHCS` | Optional grouping id |
| `MeasurementSystem` | `Inch` / `Metric` / `Both` | Controls the UOM filter |
| `ThreadDataKey` | `ASME_B1.1_UNC` | Links to Sheet 4 thread rows (if threaded) |
| `PartImg` | (Drive URL/ID) | Optional; shows the drawing |
| `StandardURL`, `Search Keywords`, `SBSShopURL / QR Code`, `SectionOrder` | | Optional |

**Routing reminder:** the TDS layout is chosen by substring of `StandardID` —
`IFI`/`RIVET` → rivet builder, `WASHER`/`7089` → washer builder, everything else →
bolt builder. A socket screw or nut should simply avoid those substrings so it uses
the bolt builder.

---

## Step 2 — Sheet 3 (`3_PART_INPUTS`)
One row per Section-2 input field. Columns:
`StandardID`, `FieldOrder`, `DisplayRow`, `FieldKey`, `FieldLabel`, `FieldType`,
`Options`, `FieldTooltip`, `FieldTooltipOverride`, `DependsOnField`, `DependsOnValue`.

```
StandardID: ASME_B18.3_SHCS
FieldOrder: 1
FieldKey:   size
FieldLabel: Size
FieldType:  dropdown
Options:    #10|1/4|5/16|3/8|1/2         ← pipe-separated
FieldTooltip: Select nominal size

StandardID: ASME_B18.3_SHCS
FieldOrder: 2
FieldKey:   material
FieldLabel: Material
FieldType:  dropdown
Options:    Alloy Steel|Stainless Steel (300 Series)
```

- Use **pipe** `|` to separate options; switch to **commas** only inside a block that
  uses `||GROUP||` headers.
- For dependent fields, set `DependsOnField` / `DependsOnValue` — see
  **01_CASCADE_SYSTEM_GUIDE.md**.

---

## Step 3 — Sheet 5 (`5_DIMENSIONAL_DATA`)
ConfigKey-addressed. Put the `ConfigKey` on the **first** row of a block; leave it
blank on the property rows beneath (it carries forward). Every row you want shown
must have a non-blank `Layout`.

```
ConfigKey   | Dim_Name            | Dim_Value | Row_Group | Layout   | AttributeTooltip
ASME_B18.3_SHCS|size:3/8 | Body Diameter, D    | 0.375     | Body      | full     | ...
            | Head Diameter, A    | 0.562     | Head      | full     |
            | Head Height, H      | 0.375     | Head      | full     |
```

*(The exact ConfigKey format is whatever Section 2 composes at render time — mirror
an existing working standard in the same family.)*

---

## Step 4 — Sheet 6 (`6_MECHANICAL_PROPS`)
ConfigKey-addressed. Columns: `ConfigKey`, `StandardURL`, `Prop_Name`, `Prop_Value`,
`Unit`. Stored as `"Prop_Value Unit"`.

```
ConfigKey             | Prop_Name          | Prop_Value | Unit
ASME_B18.3_SHCS|material:Alloy Steel | Tensile Strength   | 180,000    | psi
                      | Hardness           | C37–C45    |
```

---

## Step 5 — Sheet 7 (`7_FINISH_DATA`)  *(only if a new finish is needed)*
Most finishes already exist. To add one, append a row keyed by a unique `FinishCode`
with a **distinct `FinishName`** (the renderer matches finishes by display name).
Columns include `FinishCode`, `FinishName`, `FinishStandard`, `KFactor`,
`ThicknessMin_um`/`ThicknessMax_um`, `RoHSCompliant`, `HE_Risk`,
`CompatibleMaterials`, `SaltSpray_White_hr`/`SaltSpray_Red_hr`, `ApplicationNotes`.

---

## Step 6 — Sheet 8 (`8_CHEMICAL_DATA`)  *(optional)*
ConfigKey-addressed. Columns: `ConfigKey`, `StandardURL`, `Element_Name`,
`Element_Value`. Same carry-forward rule as Sheet 5.

---

## Step 7 — Sheet 4 (`4_THREAD_DATA`)  *(if threaded)*
Ensure the standard's `ThreadDataKey` (Sheet 1) matches a `ThreadStandardID` here.
Thread rows are keyed by `ThreadStandardID | Size | TPI` with columns
`SeriesDesignation`, `ThreadClass`, `MajorDiaMax/Min`, `PitchDiaMax/Min`, `MinorDia`,
`TensileStressArea`, etc. Add tooltips in Sheet 4b (`PropertyName` → `Tooltip`).

---

## Step 8 — Sheet 11 (`11_VALIDATION_RULES`)  *(optional)*
Add engineering-sanity banners. Columns: `StandardID`, `RuleID`, `Field`,
`Condition`, `Threshold`, `SeverityLevel` (`info`/`warning`/`error`), `Message`.

```
StandardID: ASME_B18.3_SHCS
RuleID:     LEN_GT_THREAD
Condition:  length > thread_length
Threshold:  (blank = ×1)
SeverityLevel: warning
Message:    Ordered length exceeds standard thread length — verify.
```
`Condition` is `LHS op RHS`; LHS is a user field, RHS is a field, a number, or a
fuzzy-matched dimensional name; `Threshold` multiplies the RHS.

---

## Step 9 — Test
1. Reload the tool (hard-refresh to bypass CSV cache).
2. Select the new Part Type and Standard.
3. Check: all Section-2 fields appear; cascades populate; every TDS section renders
   with correct values; validation banners behave; Compare tab works; no console
   errors.

---

## Troubleshooting

**Fields don't appear:** `StandardID` in Sheet 3 must exactly match Sheet 1;
`FieldType` non-blank; `FieldKey` has no spaces.

**Wrong section layout (e.g. shows rivet sections):** check the `StandardID`
substrings — `IFI`/`RIVET`/`WASHER`/`7089` route away from the bolt builder.

**A dimensional/mechanical value is blank:** the composed ConfigKey doesn't match the
sheet block (spaces/caps/punctuation), or the Sheet-5 row has a blank `Layout`.
`console.log(Object.keys(DIM_MAP))` to see what loaded.

**Cascade doesn't populate:** parent value must exactly match a `DependsOnValue` key;
multi-parent keys must be in `DependsOnField` order joined by `+`.

---

## Completion checklist
- [ ] Sheet 1 row (correct `CatName`, unique `StandardName`, routing-safe `StandardID`)
- [ ] Sheet 3 fields + cascades
- [ ] Sheet 5 dimensional blocks (ConfigKeys, non-blank `Layout`)
- [ ] Sheet 6 mechanical blocks
- [ ] Sheet 7 finishes (only if new)
- [ ] Sheet 8 chemical (optional)
- [ ] Sheet 4 / 4b thread data + tooltips (if threaded)
- [ ] Sheet 11 validation rules (optional)
- [ ] Tested: fields, cascades, sections, validation, Compare, no console errors
