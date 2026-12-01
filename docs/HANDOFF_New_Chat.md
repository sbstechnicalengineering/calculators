# HANDOFF — SBS TDS Generator (paste or upload this into the new chat)

## 1. CURRENT STATE

**Latest build: `SBS_TDS_Generator_GSheet_vB9.html` — internal version 1.5.2.**
⚠️ File labels are NON-chronological (user-chosen): vB9 > vB7 > vB8 > v121 > v120… The
`<!-- … Live Version x.y.z -->` header comment in each file is the authoritative ordering.

Version lineage (all changes verified with node/jsdom tests before delivery):
- v113 (1.2.0) universal section engine — SectionOrder (Sheet 1) is the manifest; tokens
  Thread, Dimensional, Mechanical, Finish, Chemical, Retention, Installation; `Key=Title`
  renames; ManifestScope umbrella resolution for Mech/Chem.
- v115 (1.3.0) validation engine v2 — ops `> < >= <= = == != <> in contains`; multi-word
  RHS; LHS = user field → thread-row property → dim value; Field2/Condition2/Threshold2
  (and 3) evaluated as ANDed gates; rules keyed by StandardID OR ManifestScope
  (per-standard overrides umbrella by RuleID). PDF: JPEG @0.9 + compress (~33 MB → 1–2 MB),
  link annotations (logo/badges/guide buttons/QRs), Get Quote QR →
  https://shop.specialtybolt.com/sourcing/rfq, Shop QR → Sheet 1 SBSShopURL.
- v116/v117 watermark; v117 image proxy chain (weserv → corsproxy ?url= → legacy → allorigins,
  content-type validated) fixing blank PartImg in PDF.
- v118 (1.4.0) THREAD_MAP EAV rewrite — Sheet 4 is EAV (ConfigKey carry-forward,
  Prop_Name/Prop_Value/PropKey/Unit/Layout); internal keys `<threadStd>|<size>|<second>`;
  `tpi:`/`pitch:` token-agnostic; reserved PropKeys: size_designation, tensile_area,
  thread_standard. Chemical echoes fallback-only. Sheet tooltips (4/6/7/8 tooltip columns)
  render in TDS sections, Compare, SDS headers.
- v119 (1.4.1) cascade propagation wrapper — ANY child value change (reset/auto-pick/__OTHER__)
  dispatches downstream (change-only, DAG-safe); print buttons removed everywhere (Download
  PDF only; SDS got downloadSdsPDF()); PDF tooltip annotations removed (not subtle).
- v120 (1.4.2) watermark root cause — logo data URL labeled image/png but JPEG bytes; now
  canvas-re-encoded to true PNG, centered, unrotated, 10% opacity.
- v121 (1.4.3) ⏱ PERF badge — ms-to-ready split fetch vs index.
- vB8 (1.5.0) PARALLEL fetch (Promise.all) — measured baseline was 5.16 s sequential
  (fetch 5.13 s); hardcode POC measured 0.16 s.
- vB7 (1.5.1) phantom-selection fix — options moved through a temp <select> each got stamped
  "selected", last one won (cascades landed on last item, e.g. Finish Type "None");
  fixed with selectedIndex=0 after insertion.
- vB9 (1.5.2) Color is optional — removed from all 3 finishChain sets; auto-picks first
  option; pair with "Not Specified" sentinel first in Color's DependsOnValue + union keys
  in finish's DependsOnValue (user has the paste strings; may not be pasted yet).

**Hardcode POC:** `SBS_TDS_Generator_HardCode_V001.html` (3 standards embedded, 963 KB) built
by `make_hardcode.py` (re-upload it; usage:
`python3 make_hardcode.py <workbook.xlsx> <base_html> <out.html>`). A/B result: 5.16 s vs
0.16 s; fetch is 99.4% of load. Hybrid snapshot (sheet-authored, converter at deploy) is the
recommended end-state if sub-second matters after parallel fetch.

## 2. STANDING RULES (apply from message one)

1. **NO HTML edits without explicit user approval.** Diagnose/propose first; edit on "proceed".
2. Every shipped build: bump header version comment + changelog entry; user chooses the label.
3. Workflow per version: `cp` previous → `str_replace`/python edits → extract inline JS
   (regex all non-src <script> blocks) → `node --check` → targeted node/jsdom unit tests →
   changelog → copy to /mnt/user-data/outputs → present_files → smoke-test steps.
4. Data bugs get diagnosed from the user's uploaded workbook exports (pandas), reported as
   exact cell fixes — never guessed.
5. Engineering values (K factors, salt spray, thickness) are NEVER presented as fact —
   flagged VERIFY unless spec-cited.

## 3. ENGINE FACTS THAT BITE

- Cascades: `DependsOnField` comma-split (N parents), values joined `+` in field order;
  `parseCascadeDepVal` trims; `=` or first `:` separates key/values; `||GROUP||` switches
  items to comma-separated. Finish chain manual set (2 sync'd copies + 1 compare copy):
  `finish_type, finish, finish_specification, k_factor, patch` (Color removed in vB9).
- Finish resolution: dropdown value → Sheet 7 block via UPPERCASE_UNDERSCORE code match or
  FinishName prefix — RULE: block FinishName must EXACTLY equal the dropdown string.
  FINISH_MAP[code] = array of spec-blocks (`FINISH|finish:CODE|finish_specification:<callout>`),
  block picked by .spec match vs user's finish_specification, else conditions, else first.
- Sheets 5/6/8/9 + 7 support per-row condition triples (ConditionFieldKey/Operator/Value ×3).
- ConfigKey lookup order (Mech/Chem): per-StandardID block → ManifestScope umbrella; dual
  convention (composed keys `X|grade:8` and bare + conditions) both work.
- Validation rules referencing thread properties need matching Sheet 4 PropKeys (post-v118).
- corsproxy.io requires `?url=` form (legacy bare-? returns HTML error pages).

## 4. IMMEDIATE PENDING TASK — Finish Standards Complete Study (Data Pack v2)

Delivered: `Finish_Standards_Data_Pack.xlsx` (v1) — Sheet3 paste cells (incl. sealer →
2-parent `finish_type,chromate`), Sheet7 blocks, Verify/Decide tab. User will upload the
7 standards PDFs for a complete study. **Decisions already locked:**
- ASTM F1941 = electroplating (user typo); **audit-only** the existing 59 finish_specification
  keys against the spec matrix — fix gaps, don't regenerate.
- Hot dip = **ASTM F2329** (not A153).
- Zinc Flake (ASTM F1136) = **new finish_type**, dropdown names `Zinc Flake Silver` /
  `Zinc Flake Black`, new codes ZINC_FLAKE_SILVER/BLACK.
- Values policy: **spec minimums only**, every number carries table/section citation.
- K factors are OUT of scope for the spec study (specs don't define torque coefficients) —
  stay VERIFY/vendor.
- Deliverable spec: callout matrix per standard (+ commercial-subset marker column), F1941
  audit tab, regenerated Sheet 3 cells (finish_specification with ||GROUP|| per standard,
  k_factor, sst), spec-level Sheet 7 blocks (one per callout), citations tab.
- Standards expected: F1941, F2329, B695, F1136, MIL-DTL-13924D, A967, GM6046M (proprietary
  GM — all its values TBD from the document).

## 5. OTHER OPEN ITEMS

- User may not yet have pasted: vB9's Color-sentinel cells; Data Pack v1 cells/blocks.
- RULE-1 validation row (HDG + Steel + Grade-8 embrittlement warning) — in pack v1, not yet in sheet.
- RULE-2: normalize inconsistent Sheet 7 Prop_Name vocabularies across zinc blocks.
- Sheet 4 PropKey population (size_designation/tensile_area/thread_standard) — sheet-owner task
  from the v118 spec; Thread section works display-only without it, Installation Guidance
  proof-load needs tensile_area.
- Compare thread rows align by display name (PropKey alignment = possible future enhancement).
- k_factor still keyed by finish_specification (redesign doc wanted by-finish; works as-is).
- vB8 parallel-fetch ⏱ reading never reported — worth capturing.

## 6. FILES TO UPLOAD TO THE NEW CHAT

Required for the pending task:
1. `SBS_TDS_Generator_GSheet_vB9.html` (latest build)
2. Freshest workbook export (.xlsx) — newer than MASTER (8) if edits were made
3. `Finish_Standards_Data_Pack.xlsx` (v1)
4. The 7 standards PDFs
Optional/as-needed:
5. `make_hardcode.py` (POC converter — only copy is in outputs)
6. `SBS_TDS_Generator_HardCode_V001.html` (only if iterating the POC)
