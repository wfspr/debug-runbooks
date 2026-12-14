# GitHub startup clone task: expired `gh` token, not the renamed username

**Date:** 2026-12-14

**Status:** Fixed / Verified; follow-up items remain

**Platform:** Windows

**Authored with:** Anthropic Claude app (cloud session linked to the Claude desktop app), Claude Opus 5.5

*EDIT*
Date: - 2026-12-14
Edited what: - Added a Credits section so the site shows the AI tools used; the header line alone is not read as provenance.
Edited by: - Claude Opus 5.5 (Claude desktop app) at the repository owner's request.

---

## 1. Summary

After every restart, a PowerShell window opened to clone GitHub repositories. Because the GitHub account had been renamed from `wafisupri` to `wfspr`, the window was assumed to be using the old username.

That assumption was wrong. The scheduled scripts already used `wfspr`, and every local `origin` remote already pointed at `wfspr`. The fault that was found was an invalid GitHub CLI token. `gh auth status` reported `HTTP 401: Bad credentials`, and the scripts depend on `gh` as Git's credential helper. After re-authenticating with `gh auth login`, the startup task completed with result `0`.

The same session also removed a duplicate local clone (`ws321bcb`, which tracked the `onboard-offboard` repository) and added a daily scheduled `robocopy` of the GitHub folder to OneDrive.

---

## 2. Environment

- Operating system: Windows (build not recorded)
- Shell: PowerShell 7.7.1, run as administrator
- Application/tool: Git for Windows, GitHub CLI (`gh`) as the Git credential helper for `github.com` and `gist.github.com`
- Version: `gh` and Git versions not recorded
- Relevant paths:
  - Repositories: `C:\Users\<USER>\Documents\GitHub\`
  - OneDrive copy: `C:\Users\<USER>\OneDrive\Documents\GitHub\`
  - Scripts: `...\GitHub\Scripts\Clone-NewRepos.ps1`, `...\GitHub\Scripts\Update-GitHubRepos.ps1`, `...\GitHub\Sync-GitHubRepos.ps1`
- Scheduled tasks: `GitHub Clone New Repos`, `GitHub Pull Repos`, `GitHubSync`
- Other dependencies: GitHub account renamed from `wafisupri` to `wfspr` before this incident

---

## 3. Symptoms

- A PowerShell window appeared at every login and attempted to clone repositories.
- The user believed it was still using the old GitHub username.

`gh auth status` before the fix:

```text
github.com
  X Failed to log in to github.com account wfspr (default)
  - Active account: true
  - The token in default is invalid.
  - Error: HTTP 401: Bad credentials (https://api.github.com/)
```

The task's `LastTaskResult` was not captured before the fix, so the exact failure message shown in the startup window is not recorded.

---

## 4. Root Cause

The GitHub CLI token stored for `wfspr` was invalid. Git is configured to use `gh auth git-credential` for `github.com`, so any script that calls the GitHub API through `gh`, or fetches through Git, fails to authenticate.

The old username was not the cause:

- `Sync-GitHubRepos.ps1` line 1 already sets `$Owner="wfspr"`.
- `Clone-NewRepos.ps1` and `Update-GitHubRepos.ps1` contain no username. They only set `$root`.
- All 15 local `origin` remotes already pointed at `https://github.com/wfspr/...`.

The remaining `wafisupri` references are plain text in documentation and HTML files (see section 10). They do not run.

---

## 5. What Did Not Work

- **Searching all of `$HOME` for `wafisupri` in `.ps1`, `.bat` and `.cmd` files.** It took about 10 minutes and returned nothing, because the scripts never contained the old name.
- **`git remote set-url origin https://github.com/wfspr/<repo>.git` run in `C:\Windows\System32`.** This failed with `fatal: not a git repository`. The placeholder was not replaced and the command was not run inside a repository. Historical, do not repeat.
- **Running the remote-fix loop against each repository folder.** The loop enumerates *subfolders* of the path it is given, so pointing it at each repository checked nothing. It must be pointed at the parent `GitHub` folder.
- **Searching each repository for `wafisupri`.** This found only documentation text, not the scripts. The scheduled task arguments pointed to the real script locations.
- **`gh auth logout -h github.com -u wfspr`** returned `no token found for 'wfspr'` and kept local credentials. It was not needed. `gh auth login` replaced the token directly.

---

## 6. Final Fix

Re-authenticate the GitHub CLI with the browser device flow. This replaces the invalid token that Git's credential helper hands to every clone, pull and API call made by the scheduled scripts.

Separately, as cleanup found during diagnosis:

- `ws321bcb` was a second clone of the `onboard-offboard` repository. It was deleted from both the local folder and the OneDrive copy, after checking for uncommitted changes and unpushed commits.
- A daily scheduled task now copies the GitHub folder to OneDrive.

---

## 7. Commands

Shell: PowerShell 7, as administrator.

Find which scheduled tasks run PowerShell or Git, and the script each one calls:

```powershell
Get-ScheduledTask 'GitHub*' | % { $_.TaskName; $_.Actions.Arguments; '' }
```

Check the scripts for a hard-coded owner or username:

```powershell
gci "C:\Users\<USER>\Documents\GitHub\Scripts","C:\Users\<USER>\Documents\GitHub\Sync-GitHubRepos.ps1" -Recurse -File |
  Select-String 'wafisupri|user|owner|github\.com' | select Path, LineNumber, Line
```

Check the GitHub CLI login:

```powershell
gh auth status
```

Re-authenticate (browser device flow, HTTPS protocol):

```powershell
gh auth login -h github.com
```

List every repository remote under the parent folder, and fix any that still use the old owner:

```powershell
gci "C:\Users\<USER>\Documents\GitHub" -Directory | % {
  if (Test-Path "$($_.FullName)\.git") {
    $u = git -C $_.FullName remote get-url origin
    "$($_.Name): $u"
    if ($u -match 'wafisupri') {
      git -C $_.FullName remote set-url origin ($u -replace 'wafisupri','wfspr')
      "  -> fixed"
    }
  }
}
```

Delete the duplicate clone only if it has no uncommitted or unpushed work. The local copy is removed permanently. The OneDrive copy goes to the OneDrive recycle bin:

```powershell
$local = "C:\Users\<USER>\Documents\GitHub\ws321bcb"
$cloud = "C:\Users\<USER>\OneDrive\Documents\GitHub\ws321bcb"
$dirty    = git -C $local status --short
$unpushed = git -C $local log origin/main..HEAD --oneline 2>$null
if ($dirty -or $unpushed) {
  "STOPPED: ws321bcb has unsaved work:"; $dirty; $unpushed
} else {
  Set-Location C:\Users\<USER>\Documents\GitHub
  foreach ($p in $local, $cloud) {
    if (Test-Path $p) { Remove-Item $p -Recurse -Force; "Deleted: $p" }
    else { "Not found: $p" }
  }
}
```

Register a daily copy to OneDrive at 10:00 PM. It adds and updates files only, never deletes, and skips `node_modules`:

```powershell
$a = New-ScheduledTaskAction -Execute "robocopy.exe" -Argument '"C:\Users\<USER>\Documents\GitHub" "C:\Users\<USER>\OneDrive\Documents\GitHub" /E /XO /XD node_modules /R:1 /W:1 /MT:16 /NP /LOG:"C:\Users\<USER>\Documents\robocopy-github.log"'
$t = New-ScheduledTaskTrigger -Daily -At 10:00PM
$s = New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
Register-ScheduledTask -TaskName "GitHub to OneDrive Copy" -Action $a -Trigger $t -Settings $s -Description "Daily copy of GitHub folder to OneDrive"
```

---

## 8. Verification

Recorded results:

`gh auth login` completed:

```text
✓ Authentication complete.
✓ Configured git protocol
✓ Logged in as wfspr
```

The startup task, run on demand after re-authentication:

```powershell
Start-ScheduledTask "GitHub Clone New Repos"
Get-ScheduledTaskInfo "GitHub Clone New Repos" | select LastRunTime, LastTaskResult
```

```text
LastRunTime           LastTaskResult
-----------           --------------
12/14/2026 5:24:33 PM              0
```

The remote listing showed every `origin` on `https://github.com/wfspr/...`, and none needed changing.

The duplicate-clone script printed `Deleted:` for both paths after the safety check returned no changes.

The first manual `robocopy` copied 113 files with 0 failed. The scheduled copy, run on demand, copied 0 files and skipped 2,627 because they were already current, with 0 failed. Robocopy exit codes 0 to 7 mean success. A PowerShell prompt that flags any non-zero exit code as an error can be ignored after `robocopy`.

Not verified:

- A full reboot with the startup window observed directly.
- `GitHub Pull Repos` and `GitHubSync` results after re-authentication.
- The scheduled 10:00 PM run of `GitHub to OneDrive Copy`.

---

## 9. Final Working State

- `gh` logged in as `wfspr` with a valid token, Git protocol HTTPS.
- Git credential helper for `github.com`: `gh auth git-credential`.
- All local repositories use `origin` URLs under `https://github.com/wfspr/`.
- `ws321bcb` duplicate removed. `onboard-offboard` is the only clone of that repository.
- `GitHub Clone New Repos`: last result `0`.
- `GitHub to OneDrive Copy`: registered, daily at 10:00 PM, `StartWhenAvailable` enabled, log at `Documents\robocopy-github.log` (overwritten each run).

---

## 10. Optional Cleanup

- **Old username in text files.** `wafisupri` still appears in documentation and HTML, for example `tutorial01` clone instructions, `ocr-wbt` handover docs, `onboard-offboard\AGENTS.md`, and the `whoami` GitHub link and stats badges. These do not run, but published links depend on GitHub's rename redirect, which stops working if anyone registers the old name. LinkedIn URLs are a separate account and may still be correct.
- **OneDrive and `.git`.** Syncing `.git` folders through OneDrive can produce conflict copies or a damaged repository. If that happens, add `.git` to the `/XD` list so only working files are copied. GitHub remains the authoritative backup.
- **Copy is not a mirror.** Files deleted locally stay in OneDrive. Switching `/E` to `/MIR` would make OneDrive an exact copy, but would also delete anything that only exists in OneDrive.
- **Script paths.** All three scripts set `$root` to `Documents\GitHub`. If work moves to the OneDrive folder, update line 1 of each script.

---

## 11. If This Happens Again

Shortest diagnosis:

```powershell
gh auth status
Get-ScheduledTask 'GitHub*' | % { $_.TaskName; $_.Actions.Arguments; '' }
Get-ScheduledTaskInfo "GitHub Clone New Repos" | select LastRunTime, LastTaskResult
```

If `gh auth status` shows an invalid token or `HTTP 401`:

```powershell
gh auth login -h github.com
Start-ScheduledTask "GitHub Clone New Repos"
Get-ScheduledTaskInfo "GitHub Clone New Repos" | select LastRunTime, LastTaskResult
```

Check the script arguments and the `origin` remotes for an old username only after authentication is confirmed good.

---

## 12. Credits

Diagnosis, the fix commands and this runbook were produced with **Claude** (Anthropic Claude desktop app, cloud session linked to the operator's PC), model **Claude Opus 5.5**, working from command output the operator pasted into the chat.

Every command was run by the operator on the host. The assistant did not have shell access to the PC during the fix.

Role: diagnosis, runbook authoring.
