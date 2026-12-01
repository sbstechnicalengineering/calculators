# SBS Fastener TDS Generator

Single-file HTML tool that generates Technical Data Sheets (TDS) and inspection
sheets for industrial fasteners. Data is pulled live from a Google Sheets workbook
published as ten CSV endpoints; there is no backend. Output is a rendered HTML TDS
plus a Download-PDF path (jsPDF + html2canvas).

**Live deployment:** `shop.specialtybolt.com/technical/master-tds-insp-generator`

## Start here (for Claude Code)

1. `CLAUDE.md` — project memory; loaded automatically. Read first.
2. `STATUS.md` — agreements + outstanding issues.
3. `docs/HANDOFF_New_Chat.md` — live build state (vB9 / 1.5.2), pending task, open items.
4. `docs/` — the guide set (see note below).

## ⚠️ The tool source is not in this repo

Add the latest build to the repo root and delete `PLACE_HTML_HERE.md`:

```
SBS_TDS_Generator_GSheet_vB9.html      (internal Live Version 1.5.2)
```

Filenames are user-chosen and NOT chronological — the `<!-- Live Version x.y.z -->`
header comment inside each file is the authoritative ordering.

## ⚠️ The guides describe an older build

`docs/00_…`–`05_…` and `docs/INDEX.md` document **v100 / "Live Version 1.0"** and
predate several shipped engines. `docs/HANDOFF_New_Chat.md` reflects the current
**vB9 / 1.5.2** build. Where they conflict, the handoff and the HTML header win.
Re-syncing the guides is an open task (see `STATUS.md`).

## Repo layout

```
.
├── CLAUDE.md               Project memory (Claude Code loads this)
├── README.md               This file
├── STATUS.md               Agreements + outstanding issues
├── PLACE_HTML_HERE.md      Placeholder — replace with the real HTML build
├── .gitignore
└── docs/
    ├── INDEX.md
    ├── 00_PROJECT_OVERVIEW.md
    ├── 01_CASCADE_SYSTEM_GUIDE.md
    ├── 02_EAV_DATA_GUIDE.md
    ├── 03_CONTEXT_MEMORY.md
    ├── 04_QUICK_START_NEW_STANDARD.md
    ├── 05_CORPORATE_HANDOFF_CHECKLIST.md
    └── HANDOFF_New_Chat.md
```

## Also add before working on the tool

The workbook export (`.xlsx`), `Finish_Standards_Data_Pack.xlsx`, `make_hardcode.py`,
the hardcode POC HTML, and the 7 finish-standards PDFs — none are in this repo.
See `CLAUDE.md` → "Files you'll likely need to add."

## Deploy

Single static file. Serve over HTTPS; keep the published CSV endpoints reachable.
No build step — upload the updated `.html`.
