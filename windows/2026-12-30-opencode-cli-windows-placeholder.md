# OpenCode CLI 2.7.0: Windows executable placeholder after npm update

**Date:** 2026-12-30

**Status:** Fixed / Verified; follow-up items remain

**Platform:** Windows

**Authored with:** ChatGPT Dot (Dozz), model not disclosed

---

## 1. Summary

The global npm update of OpenCode CLI to 2.7.0 reported success, but direct execution failed. The package's launcher executable was a 229-byte placeholder rather than a Windows binary. The matching installed Windows x64 dependency contained the actual executable. Replacing the placeholder with that binary restored version checks from both PowerShell and the Agents HQ launcher without changing the npm script allowlist or AUTO-FREE guard.

## 2. Environment

- Windows 11 x64; AMD Ryzen 7 7800X3D.
- PowerShell 7; npm global installation.
- OpenCode CLI package: `@opencode/cli@2.7.0`.
- Matching platform package: `@opencode/cli-windows-x64@2.7.0`.
- Affected launcher: `%APPDATA%\npm\node_modules\@opencode\cli\bin\opencode.exe`.
- Working platform executable: `%APPDATA%\npm\node_modules\@opencode\cli\node_modules\@opencode\cli-windows-x64\bin\opencode.exe`.
- Agents HQ uses `hq opencode` with AUTO-FREE authorization enforcement.

## 3. Symptoms

The global npm installation exited successfully. The blocked lifecycle script warning was followed by a real launch failure when running `opencode --version`:

```text
The specified executable is not a valid application for this OS platform.
```

The launcher executable measured 229 bytes. A valid Windows x64 executable in the installed platform dependency measured 276,827,016 bytes.

## 4. Root Cause

The blocked OpenCode postinstall script left the placeholder in the main package's bin directory. The installed package's `postinstall.mjs` resolves the platform dependency, copies or links its native executable to the launcher path, and verifies the version. The npm package version alone did not establish that the actual launcher was executable. The correct platform package was already present; the failure was incomplete launcher materialization, not a missing model or a provider outage.

## 5. What Did Not Work

The initial npm update reported exit zero but did not complete the binary installation. A version check of the npm package metadata alone would have missed the problem. Broadly allowing lifecycle scripts or relaxing AUTO-FREE would be unnecessary and unrelated to the executable recovery. Neither change was made.

## 6. Final Fix

Inspect the installed official package's postinstall implementation and confirm the native dependency matches the package version and OS architecture. Verify the dependency's executable can run before making changes. Back up only the affected placeholder, then copy the matching native executable to the main package's expected bin path. Compare SHA-256 hashes and test both launch routes. The existing npm lifecycle-script policy and AUTO-FREE authorization guard remain unchanged.

## 7. Commands

Use PowerShell under the same Windows user account that owns the npm global installation. Run from any directory. The following is a consolidated recovery sequence based on the performed repair. It is scoped to the observed package layout and version; stop if a later release differs. Do not replace any running executable.

```powershell
$r = Join-Path $env:APPDATA 'npm\node_modules\@opencode\cli'
```

```powershell
Get-Content -LiteralPath (Join-Path $r 'postinstall.mjs')
```

```powershell
$platform = Join-Path $r 'node_modules\@opencode\cli-windows-x64'
```

```powershell
$src = Join-Path $platform 'bin\opencode.exe'
```

```powershell
$dst = Join-Path $r 'bin\opencode.exe'
```

```powershell
(Get-Content -LiteralPath (Join-Path $r 'package.json') -Raw | ConvertFrom-Json).version
```

```powershell
(Get-Content -LiteralPath (Join-Path $platform 'package.json') -Raw | ConvertFrom-Json).version
```

```powershell
Get-Item -LiteralPath $src,$dst | Select-Object Name,Length
```

Confirm both package versions are 2.7.0, the platform matches Windows x64, the native binary comes from the verified npm installation, the destination is the observed placeholder, and no affected executable is running. The version probe must succeed before proceeding.

```powershell
& $src --version
```

```powershell
$backup = "$dst.placeholder-$(Get-Date -Format yyyyMMdd-HHmmss)"
```

```powershell
Copy-Item -LiteralPath $dst -Destination $backup -ErrorAction Stop
```

```powershell
Copy-Item -LiteralPath $src -Destination $dst -Force -ErrorAction Stop
```

```powershell
Get-FileHash -LiteralPath $src,$dst -Algorithm SHA256
```

If the hashes differ or the launch checks fail, stop and investigate. Restoring the exact backup would restore the original broken placeholder, not a functioning older release; recover a known-good release using the official package manager if necessary.

## 8. Verification

Recorded on the incident date and repeated after the repair:

```powershell
opencode --version
```

```text
opencode v2.7.0
```

```powershell
hq opencode --version
```

```text
WARNING: AUTO-FREE authorization is blocked: the interface opens, inference is blocked.
opencode v2.7.0
```

Both source and destination measured 276,827,016 bytes on the host and their SHA-256 hashes matched. A 229-byte placeholder backup remained available. The version probes exited successfully. Inference, provider authentication, desktop UI behavior and reboot persistence were not tested. The guard warning is a confirmed fail-closed condition, not evidence that a free model is available.

## 9. Final Working State

- OpenCode CLI 2.7.0 launches for version checks from PowerShell and the Agents HQ wrapper.
- The actual native executable occupies the expected package bin path; it matches the installed platform dependency.
- The npm script allowlist remains unchanged.
- AUTO-FREE remains blocked until authorization evidence supports an eligible route. No billable prompt was sent.

## 10. Optional Cleanup

Retain the timestamped placeholder backup until verification is complete. It is not a known-good executable. No cleanup, reinstall, or security-policy adjustment is required for the verified launch repair.

## 11. If This Happens Again

First check the executable rather than trusting the package manager's success status:

```powershell
opencode --version
```

```powershell
Get-Item -LiteralPath (Join-Path $env:APPDATA 'npm\node_modules\@opencode\cli\bin\opencode.exe') | Select-Object Name,Length
```

If the launcher is a placeholder after a later upgrade, inspect the installed version's postinstall logic and matching platform package again. Do not assume that version 2.7.0's layout or binary applies to future versions. Verify the source, back up the placeholder, restore the native executable, verify hashes and version checks, and preserve the free-model guard.

---

## 12. Credits

Diagnosis, fix commands and this runbook were produced with **ChatGPT** (ChatGPT Dot, Dozz), model **not disclosed**, working from direct command output and a local inspection of the installed package. The agent ran the repair and verification commands on the Windows host.

Role: diagnosis, executed fix, runbook authoring.
