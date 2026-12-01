# Cascading Dependencies System — Implementation Guide

> **Accuracy note:** Verified against `SBS_TDS_Generator_GSheet_v100.html`. The
> cascade system in the code matches this guide, including multi-parent support.
> Function/line references point to that file.

## What Are Cascading Dependencies?

When a user selects a value in one field (parent), a dependent field (child) is
repopulated with only the valid options for that parent value. This keeps invalid
combinations off the screen.

The config lives in **Sheet 3 (`3_PART_INPUTS`)**, in the `DependsOnField` and
`DependsOnValue` columns.

---

## Single-Parent Dependencies

### Sheet 3 configuration

| Column | Example value |
|---|---|
| StandardID | `IFI_116_RIVET` |
| FieldKey | `mandrelMaterial` |
| FieldLabel | `Mandrel Material` |
| FieldType | `dropdown` |
| Options | (may be blank when the options come from the cascade) |
| **DependsOnField** | `bodyMaterial` |
| **DependsOnValue** | `Aluminum Alloy 5050:Aluminum Alloy\|Stainless Steel (300 Series):Carbon Steel,Stainless Steel (300 Series)` |

### How it works
1. `DependsOnField` = `bodyMaterial` → the code finds the parent select element.
2. `DependsOnValue` is parsed by `parseCascadeDepVal()` into a map:
   ```js
   {
     "Aluminum Alloy 5050": ["Aluminum Alloy"],
     "Stainless Steel (300 Series)": ["Carbon Steel", "Stainless Steel (300 Series)"]
   }
   ```
3. When the parent changes, the child's key is looked up and its `<option>`s rebuilt.

### DependsOnValue syntax

```
parentValue1:child1,child2|parentValue2:child3|parentValue3:child4,child5
```

- **Pipe (`|`)** separates parent blocks.
- **Colon (`:`)** separates a parent value from its child options —
  **or `=` may be used instead** (`parseCascadeDepVal` checks for `=` first, then
  falls back to the first `:`). Use `=` when a parent value itself contains a colon.
- **Comma (`,`)** separates child options.
- **`||LABEL||`** produces an `<optgroup>` header. Because a `||LABEL||` token
  contains `|`, the parser protects these before splitting, so inside a block that
  uses group markers the **items are comma-separated** (see `buildOptionsHtml` /
  `buildCascadeOptionsHtml`).

Example with a group header:
```
Aluminum Alloy 5050:||ALUMINUM MANDRELS||,Aluminum Alloy|Stainless Steel (300 Series):||STEEL MANDRELS||,Carbon Steel,Stainless Steel (300 Series)
```

---

## Multi-Parent Dependencies

### When to use
When a child is determined by **two or more** parents (e.g. Grade Designation from
Body Material **and** Mandrel Material).

### Sheet 3 configuration

| Column | Example value |
|---|---|
| FieldKey | `gradeDesignation` |
| FieldType | `text` (single deterministic result) or `dropdown` (multiple) |
| **DependsOnField** | `bodyMaterial,mandrelMaterial` |
| **DependsOnValue** | `Aluminum Alloy 5050+Aluminum Alloy:10\|Stainless Steel (300 Series)+Carbon Steel:50` |

### How it works
1. `DependsOnField` is split on commas → `["bodyMaterial","mandrelMaterial"]`.
2. `DependsOnValue` keys are the parent values joined with `+`, **in the same order
   as `DependsOnField`**.
3. When *any* listed parent changes, the code collects all parent values, joins them
   with `+` (`pvs.join('+')`), and looks the compound key up in the parsed map.
4. If any parent is unselected (or `__OTHER__`), the child stays disabled.

**Order matters:** `bodyMaterial+mandrelMaterial`, never the reverse.

---

## Special Cases

### The `__OTHER__` escape hatch
Cascade fields include a `__OTHER__` option. When a parent is `__OTHER__`, the child
is disabled so the user can type a value manually.

### Finish-chain auto-fire exclusion
On load, deterministic cascades auto-fire so children populate without a manual
click. The finish chain is deliberately **excluded** so the user picks the finish
family themselves:
```js
const finishChainFields = new Set(['finish_type','finish','finish_specification','k_factor','patch']);
```
To make a new field auto-fire, keep it out of this set; to require a manual pick,
add it. (The set appears twice — once in the auto-fire guard around line 1598 and
once around line 1611; keep them in sync.)

---

## Tooltips
Fields carry `FieldTooltip` (and `FieldTooltipOverride`) text. Multi-line tooltips
work: enter line breaks with `Ctrl/Cmd+Enter` in the sheet cell; the CSV parser is
RFC-4180 compliant and preserves the newline inside the quoted field.

---

## Backward Compatibility
Single-parent fields need no `+` and no comma in `DependsOnField`; the same code path
handles both (`.split(',')` yields a length-1 array). Existing single-parent configs
keep working unchanged.

---

## Debugging Cascades

**Child never populates:**
1. Confirm the parent select exists in the DOM.
2. Confirm the parent's selected value **exactly** matches a key in `DependsOnValue`
   (trailing spaces, capitalisation, and special characters all matter).
3. For multi-parent, confirm the compound key order matches `DependsOnField`.

**Inspect the parsed map:**
```js
console.log(Object.keys(parseCascadeDepVal(depVal)));
console.log(pvs.join('+'));   // the key the code is actually looking up
```
Compare character-by-character if needed (`charCodeAt`) to catch hidden whitespace.

**Multi-parent only fires on one parent change:** expected — the handler runs on each
parent's change event but keeps the child disabled until all parents are set.

---

## Code Locations (in `SBS_TDS_Generator_GSheet_v100.html`)

| What | Approx. location |
|---|---|
| `parseCascadeDepVal(depVal)` | ~1306 |
| `buildOptionsHtml` / `buildCascadeOptionsHtml` | ~1279 / ~1324 |
| Main-tab cascade wiring | ~1540–1620 |
| Compare-tab cascade wiring | ~2560–2580 |
| Finish-chain exclusion set | ~1598 and ~1611 |

---

## Adding a New Cascade Field
1. Identify parent(s) and child.
2. Build the lookup: single-parent uses `parent:child1,child2`; multi-parent uses
   `parentA+parentB:child`.
3. Match parent/child strings **exactly** to the dropdown Options.
4. Add a Sheet 3 row with `DependsOnField` and `DependsOnValue` set; pick `text` or
   `dropdown` for `FieldType`.
5. Test on both the Main TDS and Compare tabs.
