# SBS Fastener TDS Generator — Port-to-Claude-Code Handoff

> Single source of truth for moving this project from claude.ai chat/Cowork into
> **Claude Code** (the local CLI). Drop this in the repo root as the first thing a
> new Claude Code session reads, alongside `CLAUDE.md`.
>
> **Compiled:** 2026-12-01 · **Owner:** James Chivers (jchivers@specialtybolt.com)

---

## 1. What this project is

A **single-file HTML tool** (embedded JS + CSS, no build step) that generates
fastener **Technical Data Sheets (TDS)** and **Inspection Plans** for industrial
fasteners. All content is pulled at runtime from a **Google Sheets workbook**
published as ~13 CSV endpoints (publish-to-web token `2PACX-1vQ_0ZF64G4…`, see
`SHEET_URLS` at the top of the `<script>`).

- **Client-side only.** No backend, no database. Google Sheets (published CSV) is
  the data store.
- **Output:** rendered HTML TDS + Download PDF (jsPDF + html2canvas) + an Excel
  Inspection Plan (fflate zip-XML surgery on an embedded base64 template).
- **Live deployment:** embedded via `<iframe>` on
  `shop.specialtybolt.com/technical/master-tds-insp-generator`, served from
  **GitHub Pages**.
- **Adding/updating a standard is normally a data-entry task in the Google Sheet,
  not a code change.** Adding a *new part family with a new layout* is a code change.

---

## 2. Current build (authoritative)

- **Latest build:** `SBS_TDS_Generator_GSheet_V_D14.html` — **internal Live
  Version 1.21.0**.
- **File labels are user-chosen and NOT chronological.** The
  `<!-- … Live Version x.y.z -->` header comment inside each file is the
  authoritative ordering — trust it over the filename.
- **D13 caveat:** the file shipped as `V_D13` still carried a `V_D12` header
  (1.20.0) with no D13 changelog — i.e. "D13" was an unlogged rename of D12, not a
  code change. **D14 re-baselined from that file and corrected the header to
  1.21.0.** If you see a `V_D13`, treat it as functionally identical to D12.
- **The full D-series changelog lives in the HTML header comment** at the top of
  each build (search `changelog`).

### D14 batch (1.21.0) — what it delivered
Punch-list batch; verified with `node --check` + targeted node unit tests
(rivet ref-band 8/8, thread hard-filter 10/10, parsing/regression 10/10).
**Browser smoke-test still outstanding.**
- **#2** Step-1 toggles relabeled → "Look up by Standard" / "Look up by SBS Part #".
- **#3** Reverse-engineer admits single-value `(ref)`/`(nom)` rows via a ±0.5 mm
  synth band → **IFI 116 blind rivets now appear in Identify Part**.
- **#5** One-sided `(max)` → band `{0,v}`, `(min)` → `{v,∞}`; cards show ≤/≥.
- **BUGFIX (latent project-wide):** `reParseBand()`'s single-number regex captured
  only the integer before a decimal (`0.250`→`0`), collapsing synth bands to ≈0.
  Fixed by ordering the decimal regex branch before the bare-integer branch.
- **#4** Identify Part gains a **Thread Size** dropdown (first control) that
  **hard-filters** ranked results to standards carrying that `size·(TPI|pitch)`.
- **#6** Nav tab-bar phantom vertical scrollbar fixed (`overflow-y:hidden`).
- **#7** Section 3 gains the styled "BUILT PART" `.section-header` bar.
- **#8** Compare **input panels** forced equal width (results diff table NOT yet —
  see D15 open items).
- **#9/#10** New `buildSbsDocHeader()` prepended to SDS + Compare bodies so their
  PDF exports carry the TDS-style header.
- **#11** Global rename "Chemical Properties" → "Chemical and Material Properties".

---

## 3. Repos, folders & the stable-filename convention (READ THIS)

### Repos
- **`sbstechnicalengineering/calculators` — AUTHORITATIVE.** Served by GitHub Pages
  at `https://sbstechnicalengineering.github.io/calculators/`. The website iframe
  loads from here. The authoritative D14 lives here (526,415 bytes, committed
  2026-11-20, "Add files via upload").
- **`sbstechnicalengineering/HTMLs` — divergent, do not confuse.** The local folder
  `C:\Users\jchivers\OneDrive - Specialty Bolt and Screw, Inc\CLAUDE\GitHub\` is a
  clone of THIS repo (not calculators). Its `..._V_D14.html` is **534,247 bytes** —
  ~8 KB larger than the authoritative one. **Open item:** decide whether to
  overwrite this local/HTMLs copy to match calculators (user said calculators is
  authoritative) or leave it.

### Local folders on `a-laptop101` (Windows)
- `…\CLAUDE\TDS\` — the project folder (has `CLAUDE.md`, `docs/`, `STATUS.md`,
  `PLACE_HTML_HERE.md`, `README.md`, and the authoritative-matching D14). **This is
  the folder to open in Claude Code.** It is NOT currently a git clone of
  calculators — point it at the right remote (see §7).
- `…\CLAUDE\GitHub\` — the `HTMLs` clone (divergent). Not the project of record.

### Stable-filename convention (set 2026-12-01) — the key decision
The website iframe must ALWAYS point to a fixed filename so the embed never needs
editing again:

- **`SBS_TDS_Generator_BETA.html`** = a copy of the CURRENT live build. The website
  iframe loads only this file.
- Each revision is ALSO kept as a numbered archive:
  `..._V_D14.html`, `..._V_D15.html`, `..._V_D16.html`, …

**On every new revision:**
1. Save the new build as the next archive `..._V_D{N}.html` (D15, D16, …).
2. Overwrite `SBS_TDS_Generator_BETA.html` with that same new build.
3. Commit/push both to the `calculators` repo root.

Result: history preserved under the D-numbers; the website always shows the latest
via BETA; the iframe `src` never changes again.

**Status:** `SBS_TDS_Generator_BETA.html` (= copy of D14) has been generated but
**not yet uploaded to `calculators`** as of this writing. First Claude Code task:
get BETA.html into the repo and flip the website iframe.

---

## 4. Website embed (ContentBuilder CMS)

Live page uses a ContentBuilder "code" module wrapping an `<iframe>`. Target state:

```html
<div class="cb-snip cb-snip-code">
    <div class="row" data-module="code" data-dialog-width="80%">
        <iframe src="https://sbstechnicalengineering.github.io/calculators/SBS_TDS_Generator_BETA.html"
                width="100%" height="1100" frameborder="0" style="border:none;display:block;">
        </iframe>
    </div>
</div>
```

- Below it sits an `ABOUT THIS TOOL` `<details>` block (SEO copy covering 200+
  standards) — leave as-is.
- **Gotcha:** the current block's `data-html="…"` attribute is a stale URL-encoded
  snapshot that points to a *different* file (`sbs_product_guide.html`).
  ContentBuilder regenerates `data-html` on save, so edit the visible iframe `src`
  (what actually renders) and re-save.
- CMS edits are manual (the "EDIT THIS TOOL" button links to the SharePoint source
  folder). Claude Code cannot push to the website; it only controls the GitHub repo
  the iframe loads from.

---

## 5. GitHub push — why Code is better, and the constraints

- **From claude.ai cloud (Cowork): pushes are BLOCKED.** The egress proxy only
  injects credentials for repos in the session's authorized source set, and it
  strips any pasted PAT. `calculators` is not in that set → `403, "not in this
  session's authorized repository set."` A token alone does NOT enable a cloud push.
- **The Windows laptop has no shell (`device_bash`) exposed to the cloud session**,
  so git can't be run on the laptop from chat either.
- **Current working method from chat:** Claude generates the HTML file; the user
  uploads it to `calculators` via the GitHub web UI ("Add files via upload").
- **Why Claude Code fixes this:** Claude Code runs locally where your git
  credentials already live, so it commits and pushes `calculators` directly — no
  proxy, no manual upload. **This is the single biggest reason to move to Code.**

### Token security
A GitHub PAT currently lives in `…\CLAUDE\TDS\GITHUB TOKEN.txt` (and passed through
a chat). It is OneDrive-synced and exposed. **Revoke/regenerate it.** For Code, rely
on your machine's existing git credential helper / GitHub CLI auth instead of a
plaintext token file. If a PAT is used, make it fine-grained, scoped to
`calculators` only, Contents: read/write.

---

## 6. Standing rules (apply from message one)

1. **NO edits to the HTML without explicit user approval.** Diagnose and propose
   first; only edit on an explicit "proceed."
2. Every shipped build: bump the header version comment + add a changelog entry.
   **The user chooses the label.**
3. **Per-version workflow:** `cp` previous → `str_replace`/python edits → extract
   all inline non-`src` `<script>` blocks (drop the vendored fflate block) →
   `node --check` → targeted node/jsdom unit tests (drive `window.__RE` with
   fixtures) → changelog → copy to output → present → smoke-test steps.
4. **Data bugs** are diagnosed from the user's uploaded workbook exports (pandas)
   and reported as **exact cell fixes — never guessed.**
5. **Engineering values** (K factors, salt-spray hours, thickness, proof loads) are
   **never presented as fact** — flag `VERIFY` unless a spec citation is given.
6. **Running punch lists** track modifications per target build
   (`D14_PUNCH_LIST.md`, `D15_PUNCH_LIST.md`). Items move
   OPEN → PROPOSED → APPROVED → DONE; completed items roll into that build's
   changelog.

---

## 7. Engine facts that bite

- **Reverse-engineer (Identify Part):** `buildReverseSignatures()` reads `DIM_MAP`
  (Sheet 5) only. Signatures from min–max bands; as of D14, single values admitted
  when `Dim_Name` is `(ref)`/`(nom)` (±0.5 mm synth) or `(max)`/`(min)` (one-sided).
  A standard with NO dimensional band won't appear even if its thread matches.
  Keep the decimal regex branch ahead of the bare-integer branch in any band parser.
- **Section routing** is by `StandardID` substring: `IFI`/`RIVET` → rivet,
  `WASHER`/`7089` → washer, else bolt. v113 added a SectionOrder/manifest engine on
  top — confirm against the actual header before relying on either description.
- **Cascades:** `DependsOnField` comma-split = N parents; parent values joined with
  `+` in field order; `parseCascadeDepVal` uses `=` or first `:` as key/value sep;
  `||GROUP||` switches items to comma-separated. Finish-chain manual set (2 synced +
  1 compare copy): `finish_type, finish, finish_specification, k_factor, patch`
  (Color removed in vB9).
- **Finish resolution:** dropdown value → Sheet 7 block by UPPERCASE_UNDERSCORE code
  match or `FinishName` prefix. RULE: a block's `FinishName` must EXACTLY equal the
  dropdown string. `FINISH_MAP[code]` is an array of spec-blocks; block chosen by
  `.spec` vs the user's `finish_specification`, else conditions, else first.
- **ConfigKey addressing** (Sheets 5/6/8): ConfigKey appears on the first row of a
  block and is carried forward; blank `Layout` hides a Sheet-5 row. Lookup order
  (Mech/Chem): per-StandardID block → ManifestScope umbrella.
- **Validation (Sheet 11 / Z_VALIDATION_RULES):** `LHS op RHS` with ops
  `> < >= <= = == != <> in contains`; multi-gate via Field2/Condition2/Threshold2
  (and 3) ANDed; rules keyed by StandardID OR ManifestScope.
- **PDF exports screenshot the target DOM** (html2canvas) — to change a PDF header
  you change the rendered HTML, not the PDF code. Anchors in the captured DOM become
  PDF links.
- `corsproxy.io` needs the `?url=` form (bare `?` returns HTML error pages).
- Validation rules referencing thread properties need matching Sheet 4 PropKeys
  (post-v118 EAV thread rewrite).

### ⚠️ Stale guide docs
`docs/00_…`–`docs/05_…` and `docs/INDEX.md` describe **v100 / "Live Version 1.0"**
and claim a manifest engine, validation-engine-v2, and parallel loading were "never
built." That is **out of date** — those WERE built (vB-era / D-series). Where they
conflict, **the handoff + the actual HTML header win.** Re-syncing the guides is an
open task.

---

## 8. Data model — sheets loaded

Google Sheets published-CSV endpoints keyed in `SHEET_URLS`:
`standards`(1) · `partInputs`(3) · `thread`(4) · `threadTooltips`(4b) ·
`dimensional`(5) · `mechanical`(6) · `finish`(7) · `chemical`(8) · `patch`(9) ·
`validation`(11) · `sbsPart`(2) · `dimLabels`(C_DIMENSIONAL_LABELS).
(Older docs mention a dead `finishCodes`(7b) fetch and claim Sheet 9 doesn't exist —
the D-series code loads Sheet 9 Patch data and the EAV thread rewrite; trust the
header/code.)

---

## 9. Open items & pending work

### D15 punch list (next build)
- **Compare results-table columns** — D14 #8 equalized only the input panels; the
  output `.compare-diff-table` still auto-sizes (Part A wider). Fix is CSS-only:
  `table-layout:fixed` + ~24/38/38% column widths + `overflow-wrap:break-word` on
  `td`.

### Needs a browser smoke-test on D14 (before trusting in production)
- Identify Part on a rivet category → IFI 116 shows measurable features + ranks.
- Thread Size dropdown appears + hard-filters on a threaded category (e.g. Flange
  Bolts).
- Section 3 "BUILT PART" header + equal Compare input panels.
- SDS + Compare PDF downloads show the SBS header.

### Data-side (sheet owner, NOT code)
- Set `ReverseEngineer=No` on fillet-radius rows in `C_DIMENSIONAL_LABELS`, or
  "Radius of Fillet (max)" shows up as an Identify Part measure.
- Populate Sheet 4 PropKeys (`size_designation` / `tensile_area` /
  `thread_standard`) — Installation Guidance proof-load needs `tensile_area`.

### Pending task — Finish Standards Complete Study (Data Pack v2)
Delivered: `Finish_Standards_Data_Pack.xlsx` (v1). User to upload 7 standards PDFs.
**Locked decisions:** ASTM F1941 = electroplating, audit-only the existing 59
`finish_specification` keys (don't regenerate); Hot dip = ASTM F2329 (not A153);
Zinc Flake (ASTM F1136) = new finish_type (`Zinc Flake Silver`/`Black`, codes
ZINC_FLAKE_SILVER/BLACK); spec-minimum values only, every number cited; K factors
OUT of scope (stay VERIFY/vendor). Standards: F1941, F2329, B695, F1136,
MIL-DTL-13924D, A967, GM6046M.

### Carryover / lower priority
- RULE-1 validation (HDG + Steel + Grade-8 embrittlement warning) — in pack v1, not
  yet in sheet. RULE-2: normalize inconsistent Sheet 7 Prop_Name vocabularies across
  zinc blocks.
- Re-sync the `docs/` guides to the D-series (§7).
- Decide fate of the divergent `HTMLs` D14 (§3).
- Hardcode POC (`SBS_TDS_Generator_HardCode_V001.html`, built by `make_hardcode.py`)
  — sub-second load option if ever needed; A/B was 5.16 s (sequential, pre-vB8) vs
  0.16 s hardcoded. Parallel fetch already landed in vB8/1.5.0.

---

## 10. Files to have in the Claude Code repo

- `SBS_TDS_Generator_GSheet_V_D14.html` — current archive build (root)
- `SBS_TDS_Generator_BETA.html` — rolling-latest copy (root; generate if absent)
- Freshest workbook export `.xlsx` (for data-bug diagnosis via pandas)
- `Finish_Standards_Data_Pack.xlsx` (v1) + the 7 finish-standards PDFs (pending task)
- `make_hardcode.py` + `SBS_TDS_Generator_HardCode_V001.html` (POC only, optional)
- `CLAUDE.md`, `docs/`, `STATUS.md`, this file — project context

---

## 11. Claude Code setup checklist

1. Install the Claude Code CLI; confirm local `node` and `git` work.
2. Revoke the exposed PAT; set up git auth via your credential helper / GitHub CLI
   (`gh auth login`) so pushes to `calculators` use your real account.
3. Decide the working directory. Cleanest: clone `calculators` fresh
   (`git clone https://github.com/sbstechnicalengineering/calculators.git`) and work
   there, OR point the existing `…\CLAUDE\TDS\` folder's git remote at `calculators`.
   (Note `…\CLAUDE\GitHub\` is the divergent `HTMLs` clone — don't work there by
   mistake.)
4. Drop `SBS_TDS_Generator_GSheet_V_D14.html` + `SBS_TDS_Generator_BETA.html` in the
   root; delete `PLACE_HTML_HERE.md`.
5. Copy this file + `CLAUDE.md` into the repo root so the first Code session has full
   context.
6. First tasks: (a) commit/push `BETA.html` to `calculators`, (b) flip the website
   iframe `src` to `BETA.html` and re-save in ContentBuilder, (c) run the D14 browser
   smoke-test, (d) start D15 (Compare results-table CSS fix) following the §6
   per-version workflow.
7. Keep this claude.ai Project for cross-surface docs; mirror major decisions here
   and into `docs/` so both stay in sync.
