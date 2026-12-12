---
name: captureall-pack
description: Package a capture - inventory workbook (Pages, Sections, Captures, Code, CSS Animations, Keyframes, Transitions, Tokens, Fonts, A11y, IA, States, Console Errors, Errors), zip packs per section with frames and GIFs, raw JSON zips - and publish to Enrico's ClaudeChrome Google Drive folder with session subfolders, revision numbers and the revision register. Use when a crawl or capture needs its deliverables built, uploaded or revised.
---

# Captureall pack

Scripts in `scripts/`: `build_outputs.py` (workbook + packs, needs `pip install openpyxl pillow`) and `drive_drop.js` (Drive upload helper for a browser tab). Both descend from Robo Capture (Jay / RoboLabs, CC BY 4.0).

## Build

1. `python build_outputs.py <crawl_out_dir> <dest_dir> <Doc-Base> R00 9` (last value: max zip size in MB).
2. Outputs: `<Doc-Base>_Inventory_R00.xlsx`, `<Doc-Base>_Pack_R00_<Section>[_partN].zip` (per page: `capture_<variant>.json`, `web-capture_<variant>.txt`, `code/`, `frames/`, `anim_<variant>.gif`), `<Doc-Base>_Captures_R00_<Section>.zip` (raw JSON).
3. Run the xlsx skill's `recalc.py` on the workbook and confirm 0 errors (summary sheets use formulas).
4. Open the README sheet: source, scope, schema, code policy, attribution are right.

The Tokens, Fonts, A11y, IA, States and Console Errors sheets fill only when crawl.js ran with `pageData` (default on) and `states`.

## Standard for all Claude-in-Chrome work (account-wide, from robo-capture)

Every deliverable produced from Claude in Chrome work (captures or anything else) is saved to Google Drive. Ask Enrico before the first upload of a session.

| Item | Value |
|---|---|
| Root folder | **ClaudeChrome** — id `1h4bB2brpAj1YKN01JCncWHl4RpMEPOXo` |
| Session subfolder | `YYYY-MM-DD_HHMM_<Session-Name>` (WIB / Asia/Jakarta time of session start; Session-Name = short Title-Case-With-Hyphens of the task) — create with Drive `create_file` mimeType `application/vnd.google-apps.folder`, parent = root. Inside it, also create `_superseded`. |
| File names | `<Doc-Base>_R00.ext` for first issue; each revision increments `R01, R02 …` (two digits). Multi-part: `<Doc-Base>_R00_<part>.ext`. Never overwrite a rev. |
| Revision rule | Upload new `_R(n+1)` to the session folder → move older rev into `_superseded` (Drive `update_file` parentId) → in the register set old row Status `SUPERSEDED`, append new row `LATEST`. The session folder top level therefore always holds only the latest files. |
| Register | Google Sheet **_REVISION_REGISTER** in root — id `10LvJPdBikBFjVD4HzAgA6-iO5ldkpPPvcQTlQqJQFt4`. Tabs: `LATEST` (QUERY view, don't edit), `Register` (A–L: Logged (WIB), Session, Session Folder URL, Document, Rev, File Name, File URL, Status, Supersedes, Change / Note, Size (MB), Tool / Source), `Sessions` (Started, Session, Folder URL, Scope, Status, Last Rev). Append with `Google_Sheets__append_values`; find rows with `get_values` before marking SUPERSEDED. |
| Revisiting a session | If the user continues/revises earlier work, reuse that session folder (look it up in `Sessions`) instead of creating a new one. |
| Tools copy | `_TOOLS/robo-capture/` in root (id `1sKGqxrtjGYIEylI9d5EFkdc2Zfqcopj2`) holds the scripts. |
| Boss copies | Boss in China can't open Claude artifacts → deliver Excel/PDF files, never artifact links. |

**Uploading binaries to Drive** (tested 2026-10-27, 23 files / 130 MB OK; Drive MCP `create_file` is only practical for small text): use Claude in Chrome on a tab at `https://drive.google.com/drive/folders/<sessionFolderId>` and `scripts/drive_drop.js`. Rules: ≤10 MB per `file_upload` call (split zips to ≤9 MB), source paths must be inside the working directory. After upload, `search_files` with `parentId = '<folder>'` to get file ids/URLs for the register. Also deliver key files in chat (SendUserFile).

### Drive drop sequence (Claude in Chrome)

1. Tab on the target Drive folder → `javascript_tool` with the `DRIVE_DROP_PREP` IIFE from `scripts/drive_drop.js` (defines `window.__rcFire`).
2. `find` "file input element" → ref → `file_upload(ref, paths)` (≤10 MB total per call).
3. `javascript_tool`: `window.__rcFire()` — do NOT await or poll inside the tool (long waits make the tool fail); repeat 2–3 per batch with the same ref.
4. Wait ~60 s, `search_files` `parentId = '<folder>'` (paginate with pageToken) → check names and fileSize against local → ids/URLs → register rows.

### Revision procedure

1. Upload `<Doc>_R01.ext` to the same folder.
2. `update_file(fileId=<R00 id>, parentId=<_superseded id>)`.
3. Register: `get_values Register!A:L` → find the R00 row → `update_values Register!H<row>` = `SUPERSEDED`; append the R01 row with Status `LATEST`, Supersedes `R00`, Change / Note = what changed.
4. Update `Sessions` Last Rev / Status.

## QA

Workbook recalculated with 0 errors; captures count in README matches `captures.json`; zips ≤ the size limit and open; every uploaded file found in Drive with the same size; register rows match the folder.
