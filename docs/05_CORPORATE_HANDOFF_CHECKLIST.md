# Corporate Handoff Checklist

> **Accuracy note:** Rewritten against `SBS_TDS_Generator_GSheet_v100.html`
> ("Live Version 1.0"). The code file is authoritative; treat these docs as the
> up-to-date companion.

## Package Contents
1. `00_PROJECT_OVERVIEW.md` — architecture, sheet list, section building, known issues
2. `01_CASCADE_SYSTEM_GUIDE.md` — single- and multi-parent cascades
3. `02_EAV_DATA_GUIDE.md` — data structure and real column names
4. `03_CONTEXT_MEMORY.md` — gotchas, code navigation, cleanup targets
5. `04_QUICK_START_NEW_STANDARD.md` — adding a standard, step by step
6. `SBS_TDS_Generator_GSheet_v100.html` — the tool

External: the Google Sheets workbook and the live deployment at
`shop.specialtybolt.com/technical/master-tds-insp-generator`.

---

## ⚠️ Verify the data plumbing FIRST

The tool does **not** read from a normal spreadsheet edit URL. It reads ten
**publish-to-web** CSV endpoints built from the token
`2PACX-1vQ_0ZF64G4…` (see `SHEET_URLS` at the top of the script). Before the handoff
is meaningful, confirm all three:

1. **Which workbook is published?** Identify the exact Google Sheets workbook whose
   *File → Share → Publish to web* produced the `2PACX…` token. Sharing edit access
   to a *different* spreadsheet will let people edit rows that never reach the tool.
2. **Who owns the publish?** The publishing Google **account** controls the live data.
   That account (or ownership of the workbook + republish rights) must be part of the
   transfer, or edits by the corporate team won't take effect.
3. **Editor access.** Once the correct workbook is identified, share it (Editor) with
   the corporate account and confirm edits appear in the tool after a reload.

If the workbook or publishing account is tied to a personal Google account, migrate
ownership (or re-publish from a corporate-owned copy and update `SHEET_URLS`).

---

## Pre-Migration Checklist
- [ ] Correct source workbook identified and confirmed to feed the `2PACX…` token
- [ ] Publishing Google account ownership resolved
- [ ] All ten CSV endpoints return data (open each `SHEET_URLS` link in a browser)
- [ ] Aware of known issues (below)

### Known issues to acknowledge
- [ ] **Load hang** at "Loading 4 — Thread Data" — CSVs load sequentially; parallel
      loading is the likely fix. Blocking issue.
- [ ] **Dead `7b_FINISH_CODES` fetch** — loaded but unused; safe to remove.
- [ ] **Fuzzy finish name matching** — can mis-resolve near-duplicate finish names.
- [ ] **Debug `console.log`s** in validation evaluation — remove for production.
- [ ] Section routing is by **StandardID substring** — name new standards carefully.

---

## Migration Steps
1. **Create the corporate project.** Name it e.g. `SBS Fastener TDS Generator`.
2. **Upload the five markdown guides** (00–04) as project knowledge.
3. **Upload `SBS_TDS_Generator_GSheet_v100.html`.** Keep versioning: bump the header
   comment and filename on each change.
4. **Resolve the data plumbing** (see the ⚠️ section above) and share the workbook.
5. **Smoke test:** load the tool in a browser, watch the Network tab confirm the CSV
   fetches, pick a standard, verify data renders, print + download a PDF.

---

## Post-Migration First Tasks (priority order)
1. **Fix the load hang** — switch `loadAllData` to parallel fetches; measure the
   Thread sheet.
2. **Remove the dead 7b fetch** — drop `finishCodes` from `SHEET_URLS`, the `steps`
   array, and `DB`.
3. **Harden finish resolution** — resolve by `FinishCode` rather than display name.
4. **Strip debug logging** from `evaluateValidationRules`.
5. **Scale-test** across the intended families (bolt, screw, nut, ring, rivet,
   washer), confirming StandardID routing holds.

---

## FAQ

**Backend or database?** No. Client-side only; Google Sheets (published CSV) is the
data store.

**Host elsewhere?** Yes — it's a single static HTML file. Serve over HTTPS and make
sure the published CSV endpoints remain reachable (the corsproxy.io fallback is a
safety net, not a primary path).

**Add a standard?** Data entry in the sheet — see 04_QUICK_START_NEW_STANDARD.md. A
*new part family with a new layout* needs a code change (new `build…Sections()`).

**Version control?** Manual today (filename + header comment). The single file drops
cleanly into Git if desired.

**Test before deploy?** Edit the sheet → hard-refresh a local copy of the HTML →
verify → upload the new HTML to production.

---

## Success Criteria
- [ ] Corporate project created; guides + HTML uploaded
- [ ] Correct workbook shared, publishing ownership resolved, edits reach the tool
- [ ] Tool loads and renders; Print and PDF work
- [ ] Team can add a test standard and see it appear
- [ ] Known issues understood and prioritised

---

**Document reflects:** `SBS_TDS_Generator_GSheet_v100.html` ("Live Version 1.0").
Status: in development; known issues documented.
