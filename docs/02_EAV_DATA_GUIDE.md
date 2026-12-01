# Data Structure & Maintenance Guide (filename retains the legacy "EAV" name)

> **Accuracy note:** Verified against `SBS_TDS_Generator_GSheet_v100.html`. Column
> names below are the ones the code actually reads. Earlier docs referenced a
> generic `StandardID/FieldKey/DisplayName/Value/ConditionFieldKey/ConditionValue`
> schema and a "Sheet 1b manifest"/"MANIFEST_BLOCK" two-tier system — **none of that
> exists in this build.** Data values shown are illustrative.

## Two data shapes in this project

1. **Wide/relational rows** — Sheet 1 (standards) and Sheet 3 (input fields): one
   row per entity/field, columns are the properties.
2. **ConfigKey-addressed rows** — Sheets 5, 6, 8 (dimensional / mechanical /
   chemical): a `ConfigKey` string identifies a block, and each row underneath adds
   one named property to that block.

There is no conditional-row / `ConditionFieldKey` mechanism in this file. Variation
by size/material is handled by giving each variant its **own ConfigKey** and having
Section 2 selections compose the ConfigKey that gets looked up.

---

## Sheet-by-sheet columns (as read by the code)

### Sheet 1 — `1_STANDARDS_CATEGORIES`  → `STANDARD_MAP`
Keyed by `StandardID`. Columns the code reads:
`StandardID`, `StandardName`, `ThreadDataKey`, `MeasurementSystem` (UOM),
`StandardURL`, `Search Keywords`, `CategoryID`, `CatName`,
`SBSShopURL / QR Code`, `PartImg`, `SectionOrder`.

- The Part Type dropdown is built from **`CatName`**; the Standard dropdown shows
  **`StandardName`**. Selections are matched back by name, so names must be unique
  and stable.
- `ThreadDataKey` links a standard to its thread rows in Sheet 4.
- `PartImg` is a Google Drive image URL/ID (resolved by `resolveImgUrl`).

### Sheet 3 — `3_PART_INPUTS`  → `FIELDS_MAP`
One row per Section-2 input field per standard. Columns:
`StandardID`, `FieldOrder`, `DisplayRow`, `FieldKey`, `FieldLabel`, `FieldType`
(`dropdown` / `text` / `checkbox`), `Options`, `FieldTooltip`,
`FieldTooltipOverride`, `DependsOnField`, `DependsOnValue`.

- Fields render sorted by `FieldOrder`.
- `Options` is **pipe-separated** (`1/4|5/16|3/8`), or **comma-separated when it
  contains `||GROUP||` markers**.
- See **01_CASCADE_SYSTEM_GUIDE.md** for `DependsOnField` / `DependsOnValue`.

### Sheet 4 — `4_THREAD_DATA`  → `THREAD_MAP`
Flat rows keyed by **`ThreadStandardID | Size | TPI`**. Columns:
`ThreadStandardID`, `Size`, `TPI`, `SeriesDesignation`, `ThreadClass`,
`MajorDiaMax`, `MajorDiaMin`, `PitchDiaMax`, `PitchDiaMin`, `MinorDia`,
`TensileStressArea`, `ThreadStandard`, `StandardURL`, `Notes`.

### Sheet 4b — `4b_THREAD_TOOLTIPS`  → `THREAD_TOOLTIP_MAP`
`PropertyName` → `Tooltip`. Adds hover text to thread properties.

### Sheet 5 — `5_DIMENSIONAL_DATA`  → `DIM_MAP`  (ConfigKey-addressed)
Columns: `ConfigKey`, `StdRef` / `StandardID`, `Dim_Name`, `Dim_Value`,
`Row_Group`, `AttributeTooltip`, `DimTooltipOverride`, `Layout`.

- **ConfigKey carry-forward:** `ConfigKey` is only on the first row of a block; the
  code carries the last-seen ConfigKey down to the rows below it.
- **Blank `Layout` = hidden.** A row with no `Layout` value is dropped from output
  (used to keep helper/notes rows out of the rendered table).
- Each kept row contributes `DIM_MAP[configKey][Dim_Name] = Dim_Value` plus an
  ordered entry in `_rows` (with tooltip + layout) for rendering.

### Sheet 6 — `6_MECHANICAL_PROPS`  → `MECH_MAP`  (ConfigKey-addressed)
Columns: `ConfigKey`, `StandardURL`, `Prop_Name`, `Prop_Value`, `Unit`.
Stored as `MECH_MAP[configKey][Prop_Name] = "Prop_Value Unit"`.

### Sheet 7 — `7_FINISH_DATA`  → `FINISH_MAP`
Keyed by **`FinishCode`**. Columns read: `FinishCode`, `FinishName`,
`FinishSubtitle`, `FinishStandard`, `StandardURL`, `KFactor`, `ThicknessMin_um`,
`ThicknessMax_um`, `RoHSCompliant`, `HE_Risk`, `CompatibleMaterials`,
`SaltSpray_White_hr`, `SaltSpray_Red_hr`, `BestCode`, `ApplicationNotes`.
Rows whose `FinishCode` is missing or > 60 chars are skipped (instruction rows).

> **This sheet is the source of finish data.** The renderer resolves the user's
> chosen finish by matching the *display name* against `FINISH_MAP[*].name`
> (exact → `startsWith` → loose). Keep `FinishName` values distinct to avoid
> mis-resolution.

### Sheet 7b — `7b_FINISH_CODES`  → `DB.finishCodes` (UNUSED)
Fetched on load but not read by any map. Dead weight; scheduled for removal.

### Sheet 8 — `8_CHEMICAL_DATA`  → `CHEM_MAP`  (ConfigKey-addressed)
Columns: `ConfigKey`, `StandardURL`, `Element_Name`, `Element_Value`.
Same ConfigKey carry-forward behaviour as Sheet 5.

### Sheet 11 — `11_VALIDATION_RULES`  → `VALID_MAP`
Keyed by `StandardID`. Columns: `RuleID`, `Field`, `Condition`, `Threshold`,
`SeverityLevel` (`info` / `warning` / `error`), `Message`. See
"Validation rules" below.

---

## How ConfigKeys get built and looked up

The ConfigKey is a string that encodes the standard plus the user selections that
determine the data (size, material, finish, etc.). At render time the builder
composes the same string and looks it up in `DIM_MAP` / `MECH_MAP` / `CHEM_MAP`.

Because there is no conditional-row engine, **every distinct combination needs its
own ConfigKey block** in the sheet. If a value doesn't appear, the usual cause is a
ConfigKey mismatch between what Section 2 composes and what the sheet contains
(spaces, capitalisation, punctuation).

To inspect what got parsed:
```js
console.log(Object.keys(DIM_MAP));   // every dimensional block that loaded
console.log(DIM_MAP['<the key you expect>']);
```

---

## Validation rules (Sheet 11)

`evaluateValidationRules(stdId, vals, dimKey)` runs each rule for the standard:

- **Condition** is parsed as `LHS op RHS`, where `op` ∈ `>  <  >=  <=  ==/=  !=/<>`.
- **LHS** is always a user-input field value (fractions like `3/8` are converted to
  decimal).
- **RHS** is, in order of preference: a numeric literal, another user field, or a
  fuzzy-matched `Dim_Name` from the current `DIM_MAP` block.
- **Threshold** (if present and not `—`/`-`) multiplies the RHS.
- If the condition is true, a banner renders with the rule's `Message` and severity.

Example intent: "warn if the ordered length exceeds the standard's max thread
length" → `Condition: length > thread_length`, `SeverityLevel: warning`.

---

## Maintenance Checklists

### Adding data to an existing part family
- [ ] Sheet 1: standard row exists with correct `CatName`, `StandardName`,
      `ThreadDataKey`, `PartImg`.
- [ ] Sheet 3: input fields present, correct `FieldOrder`, `Options`, and any
      cascades.
- [ ] Sheets 5/6/8: one ConfigKey block per selectable combination; every visible
      row has a non-blank `Layout` (Sheet 5).
- [ ] Sheet 7: finish rows exist with distinct `FinishName`s.
- [ ] Sheet 11: any validation rules use field keys that actually exist in Sheet 3.
- [ ] Reload the tool and confirm the sections render with correct values.

### Debugging missing data
1. `StandardID` matches across sheets (case-sensitive).
2. The composed ConfigKey exactly matches a block key in the relevant map.
3. Sheet 5 rows aren't hidden by a blank `Layout`.
4. `console.log(Object.keys(<MAP>))` to see what actually parsed.

---

## Performance notes
- Map building is O(rows) and runs once at load (`buildIndexes`), except
  `VALID_MAP` / `THREAD_TOOLTIP_MAP`, which rebuild on each Part-Type change.
- The bottleneck is **loading**, not indexing: CSVs are fetched sequentially. See
  00_PROJECT_OVERVIEW → Known Issues.
