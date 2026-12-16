# Codex UserPromptSubmit hook review notice and Honcho diagnosis

**Date:** 2026-12-17

**Status:** Partial / User reports notice cleared; live hook recheck pending

**Platform:** Windows

**Authored with:** Codex, GPT-6

## 1. Summary

After prompt submission, Codex displayed a review notice for a `UserPromptSubmit` hook configured in the user's Codex settings. The configured command invokes a diagnostic wrapper, which dispatches the Honcho prompt hook. Inspection found earlier Honcho runs in the diagnostic log with exit code `0`. The user later reported that the failed-hook notice no longer appears. No hook configuration or script was changed during this investigation, and a new runtime invocation was not captured, so the recovery is reported as partial.

## 2. Environment

- Operating system: Windows
- Shell: PowerShell
- Tool: Codex
- Runtime: Node.js v26.15.0
- Configuration: `%USERPROFILE%\.codex\hooks.json`
- Wrapper: `%USERPROFILE%\.codex\hook-diagnostic.mjs`
- Diagnostic log: `%USERPROFILE%\.codex\hook-diagnostic.jsonl`
- Dispatched hook: `%USERPROFILE%\.codex\honcho\codex-honcho.mjs`

## 3. Symptoms

Codex showed this notice:

```text
UserPromptSubmit hooks
1 hook needs review before it can run

Source: User config - ~\.codex\hooks.json
Command: node "%USERPROFILE%\.codex\hook-diagnostic.mjs" UserPromptSubmit honcho
```

The user associated the notice with a recurring failed-hooks message after prompt submission, then reported that the failed-hook notice had stopped appearing.

## 4. Root Cause

The hook configuration registers `hook-diagnostic.mjs` for `UserPromptSubmit`; the wrapper dispatches `node ...\codex-honcho.mjs prompt`. The notice explicitly says the hook needs review before it can run. That notice is a review gate and does not itself establish that the hook execution failed.

The reason Codex requested review, and whether the user's report reflects a persistent configuration or runtime change, were not established in this investigation.

## 5. What Did Not Work

- Treating the review notice alone as proof that the Honcho hook failed.
- Inferring that successful historical log entries prove that the hook is currently running on every prompt.

## 6. Final Fix

No configuration or script fix was applied. The user reported that the failed-hook notice no longer appeared. This is recorded as a user-reported recovery, not a verified runtime fix; a fresh prompt submission and corresponding diagnostic entry are still needed to confirm current behavior.

## 7. Commands

The following read-only checks were run in PowerShell. Replace `<USER>` with the Windows profile directory name if using the commands outside the original host.

```powershell
$null = Get-Content -LiteralPath "$env:USERPROFILE\.codex\hooks.json" -Raw | ConvertFrom-Json -ErrorAction Stop
```

```powershell
node --check "$env:USERPROFILE\.codex\hook-diagnostic.mjs"
```

```powershell
Get-Content -LiteralPath "$env:USERPROFILE\.codex\hook-diagnostic.jsonl" -Tail 30
```

The hook itself was not manually invoked because that would run the Honcho prompt hook outside the normal prompt lifecycle.

## 8. Verification

Verified during inspection:

- `hooks.json` parsed as JSON without error.
- `node --check` returned without an error for `hook-diagnostic.mjs`.
- Existing diagnostic entries showed Honcho `UserPromptSubmit` executions with `exit_code: 0` and `spawn_error: false`.
- The latest observed Honcho entry was dated 2026-12-16; no newer Honcho entry was present in the inspected log.
- The user reported that the failed-hook notice no longer appeared. This report was not independently reproduced in a new prompt submission.

Expected confirmation for a fresh runtime check: the review notice stays absent and the diagnostic log receives a new `UserPromptSubmit` entry for `honcho` with `exit_code: 0` and `spawn_error: false`.

## 9. Final Working State

At the end of inspection, the hook configuration and wrapper remained unchanged. The user reported that the notice was gone. The latest saved successful Honcho execution was older than that report, so current runtime behavior remains unverified.

## 10. Optional Cleanup

The diagnostic log can be retained to track future hook results. No cleanup was performed or is required for the reported recovery.

## 11. If This Happens Again

First inspect the latest records without manually running the hook:

```powershell
Get-Content -LiteralPath "$env:USERPROFILE\.codex\hook-diagnostic.jsonl" -Tail 10
```

Check whether the newest `honcho` record has `exit_code: 0` and `spawn_error: false`. If there is no new entry after a prompt, the hook may not have run; review the Codex notice and hook configuration. If a new entry has a nonzero exit code, investigate that specific Honcho invocation before changing the configuration.

---

## 12. Credits

Diagnosis and this runbook were produced with **Codex** (Codex workspace), model **GPT-6**, working from a read-only inspection of the host configuration, wrapper, and diagnostic log, plus the user's report.

The agent ran the read-only inspection commands listed in section 7.

Role: diagnosis, runbook authoring.
