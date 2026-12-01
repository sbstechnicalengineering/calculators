# ⚠️ The tool's HTML source belongs here

This repo was scaffolded from the project's markdown docs only. The actual
application file was **not** included, so it could not be recreated (it is a large
working build and reconstructing it from docs would produce a non-working fake).

## What to do

1. Copy the latest build into the repo **root**, next to `README.md`:

   ```
   SBS_TDS_Generator_GSheet_vB9.html      (internal Live Version 1.5.2)
   ```

2. Confirm the header comment reads the expected version:

   ```
   <!-- … Live Version 1.5.2 -->
   ```

   Filenames are user-chosen and non-chronological (vB9 > vB7 > vB8 > v121 …).
   The header comment is the authoritative ordering — trust it over the filename.

3. Delete this file.

## Also consider adding

- Freshest workbook export `.xlsx` (needed for data-bug diagnosis)
- `Finish_Standards_Data_Pack.xlsx` (v1)
- `make_hardcode.py` (hardcode-POC converter)
- `SBS_TDS_Generator_HardCode_V001.html` (only if iterating the POC)
- The 7 finish-standards PDFs (for the pending Data Pack v2 study)
