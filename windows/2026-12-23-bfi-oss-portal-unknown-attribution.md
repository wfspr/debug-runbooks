# BFI OSS Portal PWA: "Unknown on Unknown" release attribution (2026.12.3.7)

**Date:** 2026-12-23

**Status:** Fixed / Verified; follow-up items remain

**Platform:** Windows

**Authored with:** OpenCode CLI, Hy4 flash

---

## 1. Summary

The BFI OSS Portal PWA (data version `2026.12.3.7`, 18,467 CARe Cards and 5,261 Walkabouts) rendered its Release Notes version heading as `Version 2026.12.3.7 via Unknown on Unknown` instead of the generating model and harness. The "via X on Y" attribution comes from the `window.releaseNotes` array embedded in `data.js` (compiled from `release-notes.json`), not from `data.meta.js`, which only carries the freshness/version check. The 21/12/2026 scheduled automated refresh called `generate-data.ps1` without `-AIModel` and `-Harness`, so the generator's `"Unknown"` defaults were written into the new entry.

The fix corrected `aiModel` to `Nemotron 3.5 Lightning (OpenRouter)` and `harness` to `OpenCode CLI` in both `release-notes.json` and the embedded `window.releaseNotes` of `data.js`, and added a render-time `PROVENANCE_OVERRIDES` entry for `2026.12.3.7` in `index.html` so a future automated regeneration cannot silently reintroduce `Unknown`. Commit `ed0ebe7` records the change on `main` for `wbt-cc`.

---

## 2. Environment

- Operating system: Windows 11
- Hardware: shared work PC
- Shell: PowerShell 7 (`pwsh`); Git Bash available for shell scripts
- Runtime: Node.js v22.22.0; Git 2.55.0.windows.3
- Application/tool: BFI OSS Portal PWA (`wbt-cc`), static site + PowerShell data pipeline; OpenCode CLI sessions
- Version: data version `2026.12.3.7`; production `8123`, redesign sandbox `8214`; fixed in commit `ed0ebe7`
- Relevant paths: `<USER>\OneDrive - Brunei Fertilizer Industries Sdn Bhd\Documents\GitHub-OneDrive\wbt-cc_main` (`index.html`, `data.js`, `data.meta.js`, `release-notes.json`, `generate-data.ps1`), `<USER>\Documents\GitHub-Local\rev02.01-redesign-backup-2026-12-17` (sandbox copy)
- Relevant ports: `8123` (production), `8214` (REV02.01 sandbox); both served on `127.0.0.1` (loopback)
- Other dependencies: Node.js for JSON parsing; live production origin `https://bfiossportal.vercel.app/`

---

## 3. Symptoms

The version line in Release Notes displayed `Unknown` for both the model and the harness after the 21/12/2026 automated data refresh:

```text
Version 2026.12.3.7 via Unknown on Unknown — 21/12/2026
```

The expected line for that entry is:

```text
Version 2026.12.3.7 via Nemotron 3.5 Lightning (OpenRouter) on OpenCode CLI — 21/12/2026
```

The commit that introduced the bad values is `75768b2` ("Generate data: version 2026.12.3.7; scheduled automated refresh (18467 CARE Cards, 5261 Walkabouts)"), where the first entry of `release-notes.json` records `"aiModel": "Unknown"` and `"harness": "Unknown"`.

---

## 4. Root Cause

1. **Generator defaults fed the missing parameters into the release-note entry.** `generate-data.ps1` declares `[string]$AIModel = "Unknown"` and `[string]$Harness = "Unknown"` at the top of the script and writes those parameters into the new templateVersion 2 entry (`aiModel = $AIModel`, `harness = $Harness`). When the scheduled automated refresh ran without explicit provenance arguments, `"Unknown"` became the stored attribution.
2. **The renderer reads the embedded notes, not `data.meta.js`.** `generate-data.ps1` serialises `release-notes.json` into `window.releaseNotes = <compact JSON>;` in `data.js`. `index.html` builds the `Version <v> via <prov.aiModel> on <prov.harness> — <date>` heading from `provenanceFor(n)`, falling back to `n.aiModel || 'Unknown'` and `n.harness || 'Unknown'`. `data.meta.js` holds only `window.__DATA_VERSION__ = '2026.12.3.7';` and cannot supply model or harness credits.
3. **No render-time pin existed for `2026.12.3.7`.** `PROVENANCE_OVERRIDES` in `index.html` pinned only `2026.12.1.4` and `2026.12.2.2`, so the corrupted `2026.12.3.7` fields rendered verbatim as `Unknown on Unknown`.

An earlier session summary also reported that `release-notes.json` had been temporarily invalid JSON due to a missing comma. That defect is **not visible in the committed history**: `75768b2`, `ec8c953`, and `ed0ebe7` each contain valid 60-entry JSON. Treat the missing-comma state as a historical working-copy observation, not a confirmed committed syntax error.

---

## 5. What Did Not Work

- **Checking `data.meta.js` for provenance:** misleading, because it only stores the data version used for freshness polling; it has no `aiModel` or `harness` fields.
- **Relying on generator defaults alone:** the scheduled `BFI-OSS-Portal-AutoUpdate` refresh does not pass `-AIModel`/`-Harness`, so any regenerated entry reverts to `Unknown` unless the invocation supplies real values.
- **Correcting only `release-notes.json`:** `data.js` carries its own embedded `window.releaseNotes` copy written by `generate-data.ps1`; both must carry the corrected entry, and `index.html` needs the render-time pin to survive the next refresh.
- **Guessing a single AI credit for the whole incident:** the fix spanned multiple OpenCode CLI sessions with different models, so credit must follow commit/message/release-note evidence rather than assuming one model did all the work.

---

## 6. Final Fix

Three files were changed in commit `ed0ebe7` (`Generate data: version 2026.12.3.7; correct AI model & harness attribution`):

1. `release-notes.json`: entry `2026.12.3.7` now has `"aiModel": "Nemotron 3.5 Lightning (OpenRouter)"`, `"harness": "OpenCode CLI"`, plus a `changes` bullet under `Release Notes` credited to `BFI321` describing the correction.
2. `data.js`: the embedded `window.releaseNotes` array was regenerated so it matches `release-notes.json` (60 entries; entry `2026.12.3.7` carries the same corrected model, harness, 18,467 CARe Cards and 5,261 Walkabouts).
3. `index.html`: `PROVENANCE_OVERRIDES` gained a third mapping:

```text
'2026.12.3.7': { aiModel: 'Nemotron 3.5 Lightning (OpenRouter)', harness: 'OpenCode CLI' }
```

`provenanceFor(n)` checks `PROVENANCE_OVERRIDES[n.version]` before falling back to `normalizeAiModelName(n.aiModel || 'Unknown')` and `normalizeHarnessName(n.harness || 'Unknown')`. This fixes both the stored data and the render layer: the pin enforces the correct credit at render time even if a later automated regeneration writes `Unknown` again, while the generator parameters prevent that regression at the source when supplied.

**REV02.01 sandbox parity (2026-12-23):** the `8214` redesign environment (`<USER>\Documents\GitHub-Local\rev02.01-redesign-backup-2026-12-17`) was later aligned with production. Its `index.html` received the same `PROVENANCE_OVERRIDES` pin, and its `release-notes.json` plus the embedded `window.releaseNotes` in `data.js` were corrected from the truncated `Nemotron 3.5 Lightning` to `Nemotron 3.5 Lightning (OpenRouter)` so the stored `aiModel` and `harness` strings match `8123` and production exactly. Backups of the two data files were taken before editing, and only one occurrence per file was changed.

---

## 7. Commands

Shell: PowerShell 7 (`pwsh`). Working directory: the `wbt-cc_main` checkout under `<USER>\OneDrive - Brunei Fertilizer Industries Sdn Bhd\Documents\GitHub-OneDrive\wbt-cc_main`. Prerequisites: Node.js v22.22.0, Git, and a clean working tree. Back up `index.html`, `data.js`, and `release-notes.json` before editing; rollback is `git checkout -- index.html data.js release-notes.json` while the previous commit (`75768b2` or `ed0ebe7` as applicable) remains available.

Historical command that produced the bad entry (do **not** repeat without provenance arguments):

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\generate-data.ps1
```

To regenerate with explicit provenance instead of the `"Unknown"` defaults (the generator is the only writer of `data.js`, `data.meta.js`, and `release-notes.json` — never hand-edit `data.js`):

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\generate-data.ps1 -AIModel "<MODEL>" -Harness "OpenCode CLI" -ReleaseCommit "<COMMIT>" -DataCut "<DATE>"
```

Check the generator's parameter block and `AGENTS.md` before running, because every run appends a new release-note entry and bumps the version; prefer `-OutputDir <TEMP>` for a trial run. After editing `index.html` to add or update a `PROVENANCE_OVERRIDES` entry, check syntax and whitespace:

```bash
git diff --check
```

```bash
node --check data.js
```

---

## 8. Verification

### Verified on 2026-12-23 (read-only checks in this session)

Working tree of `wbt-cc_main` at `ed0ebe7`, plus served copies on `8123`, `8214`, and the live production origin:

```bash
node -e "const fs=require('fs'); const a=JSON.parse(fs.readFileSync('release-notes.json','utf8')); console.log(a.length, a[0].version, a[0].aiModel, a[0].harness, a[0].careCards, a[0].walkabouts);"
```

```text
60 2026.12.3.7 Nemotron 3.5 Lightning (OpenRouter) OpenCode CLI 18467 5261
```

The `window.releaseNotes` array embedded in `data.js` parses as valid JSON with 60 entries and is structurally identical to `release-notes.json`. The same check on committed history (`75768b2`, `ec8c953`, `ed0ebe7`) returned valid 60-entry JSON in all three commits; `75768b2` had `Unknown` / `Unknown`, `ec8c953` had `MiniMax M3.1 Flash` / `OpenCode CLI` at `2026.12.3.6`, and `ed0ebe7` had the corrected `2026.12.3.7` entry.

Served-file checks (HTTP 200 for `index.html`, `data.js`, and `data.meta.js` at all three origins):

| Origin | `2026.12.3.7` pin in `PROVENANCE_OVERRIDES` | Stored `aiModel` / `harness` (`release-notes.json` and `data.js`) | `data.meta.js` |
| --- | --- | --- | --- |
| `http://localhost:8123/` (current design preview, PROD source) | present | `Nemotron 3.5 Lightning (OpenRouter)` / `OpenCode CLI` | `2026.12.3.7` |
| `http://localhost:8214/` (REV02.01 redesign staging) | present | `Nemotron 3.5 Lightning (OpenRouter)` / `OpenCode CLI` | `2026.12.3.7` |
| `https://bfiossportal.vercel.app/` (live PROD) | present | `Nemotron 3.5 Lightning (OpenRouter)` / `OpenCode CLI` | `2026.12.3.7` |

After the `8214` parity edit, all three origins were re-checked and returned the same pin values and the same stored attribution (60 notes each). In `8214`, `release-notes.json` and the embedded `window.releaseNotes` in `data.js` were confirmed structurally identical with 60 entries; the edit changed exactly one occurrence of the `aiModel` string in each file.

### Recorded historically, not re-run today

The earlier session record states that the rendered line `Version 2026.12.3.7 via Nemotron 3.5 Lightning (OpenRouter) on OpenCode CLI — 21/12/2026 CURRENT` was seen on `localhost:8123`, `localhost:8214`, and the live production site. A live browser render was **not** re-run on 2026-12-23; verification today inspected served HTML/JS only, so rendered-line parity across all three origins is inferred from identical pin and stored values rather than a fresh screenshot.

### Unrun or not confirmable today

- The reported transient missing-comma / invalid-JSON state of `release-notes.json` is not present in any inspected commit; it could not be reproduced from git history.

---

## 9. Final Working State

- `wbt-cc` `main` at commit `ed0ebe7`, synced with `origin/main`; working tree clean.
- `release-notes.json` and `data.js` embedded `window.releaseNotes` are valid 60-entry JSON with identical content; entry `2026.12.3.7` records `18467` CARe Cards and `5261` Walkabouts, `aiModel` `Nemotron 3.5 Lightning (OpenRouter)`, `harness` `OpenCode CLI`, credit `BFI321`.
- `data.meta.js` holds `window.__DATA_VERSION__ = '2026.12.3.7';`.
- `index.html` pins three historical provenance overrides (`2026.12.1.4`, `2026.12.2.2`, `2026.12.3.7`) and normalises `OpenCode` to `OpenCode CLI` and `Hy4 flash Free` to `Hy4 Flash`.
- `8123` (current-design preview), `8214` (REV02.01 redesign staging), and `https://bfiossportal.vercel.app/` (live PROD) all serve the `2026.12.3.7` `PROVENANCE_OVERRIDES` pin and the full `Nemotron 3.5 Lightning (OpenRouter)` / `OpenCode CLI` attribution in `release-notes.json` and `data.js`, with `data.meta.js` at `2026.12.3.7`.

---

## 10. Optional Cleanup

- Once the parity checks are no longer needed, remove the dated backups of the two `8214` data files in `<TEMP>\8214-attribution-backup-2026-12-23` and the temporary `rn-<commit>.json` snapshots and `fix-8214-attribution.js` helper in `<TEMP>`. Keep them until verification is complete; they contain no credentials and are outside both repositories.
- Do not delete checkpoints, backups, or diagnostic logs before verification is complete.

---

## 11. If This Happens Again

Shortest diagnostic sequence on Windows in `wbt-cc_main`:

```powershell
Select-String -Path .\data.meta.js, .\release-notes.json -Pattern '2026\.12\.3\.7|Unknown|aiModel|harness'
```

```powershell
node -e "const fs=require('fs'); const a=JSON.parse(fs.readFileSync('release-notes.json','utf8')); console.log(a.length, a[0].version, a[0].aiModel, a[0].harness);"
```

```powershell
Select-String -Path .\index.html -Pattern 'PROVENANCE_OVERRIDES|provenanceFor|via '
```

Shortest recovery: back up the three files, add or correct the version's entry in `PROVENANCE_OVERRIDES` in `index.html`, regenerate `data.js`/`release-notes.json` via `generate-data.ps1` with explicit `-AIModel` and `-Harness`, re-run the JSON count and `git diff --check`, then commit and let the production deploy refresh. If `PROVENANCE_OVERRIDES` already pins the version but `Unknown` still renders, check that the deployed `index.html` and `data.js` match `main` (including sandbox/loopback origins) before editing data again.

---

## 12. Credits

Diagnosis, the verification commands and this runbook were produced with **OpenCode** (OpenCode CLI harness), model **Hy4 flash** (house attribution style: "Free" suffix omitted), working from a read-only audit of the `wbt-cc` repository at commit `ed0ebe7`, the served `8123`/`8214`/production files, and the operator's incident context. The agent ran the read-only verification commands listed in sections 7 and 8 and the two-file `8214` stored-attribution correction with dated backups; the original `ed0ebe7` attribution fix and the `8214` `PROVENANCE_OVERRIDES` pin injection were performed by the operator in earlier OpenCode CLI sessions on the host.

**Nemotron 3.5 Lightning (OpenRouter)** (OpenCode CLI) is the credited model for release `2026.12.3.7` and a contributing session in the attribution correction, supported by `release-notes.json`, commit `ed0ebe7` (`Assisted-by: OpenCode CLI (OpenRouter routed model)`), and owner confirmation. Other OpenCode CLI sessions contributed to the fix using different models; their exact model names are not evidenced in the commits or release notes and are not guessed here. The `2026.12.3.7` release-note credit remains `Nemotron 3.5 Lightning (OpenRouter)` / `OpenCode CLI` regardless of runbook authorship.

Role: read-only forensic verification, `8214` stored-attribution parity edit, and runbook authoring (Hy4 flash); original release attribution and contributing attribution-correction session (Nemotron 3.5 Lightning (OpenRouter)).
