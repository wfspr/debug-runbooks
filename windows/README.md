# Windows runbooks

The [root README](../README.md#windows) contains the complete dated Windows index.

## OpenCode CLI 2.7.0: Windows executable placeholder after npm update

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-12-30 | [OpenCode CLI 2.7.0: Windows executable placeholder after npm update](2026-12-30-opencode-cli-windows-placeholder.md) | Fixed / Verified; follow-up items remain |

The npm install succeeded but left a 229-byte executable placeholder after postinstall was blocked. Copying the matching Windows x64 dependency executable restored both version checks; the AUTO-FREE authorization guard remained fail-closed. Inference, authentication and reboot persistence were not tested.

## BFI OSS Portal PWA: "Unknown on Unknown" release attribution

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-12-23 | [BFI OSS Portal PWA: "Unknown on Unknown" release attribution (2026.12.3.7)](2026-12-23-bfi-oss-portal-unknown-attribution.md) | Fixed / Verified; follow-up items remain |

The 2026-12-23 runbook traces `Version 2026.12.3.7 via Unknown on Unknown` to `generate-data.ps1`'s `-AIModel`/`-Harness` defaults (`"Unknown"`) during a scheduled refresh, the embedded `window.releaseNotes` in `data.js` (not `data.meta.js`), and the absence of a `2026.12.3.7` entry in `index.html`'s `PROVENANCE_OVERRIDES`. Commit `ed0ebe7` corrected both data copies and pinned the render-time credit to `Nemotron 3.5 Lightning (OpenRouter)` on `OpenCode CLI`. Today's checks confirmed valid 60-entry JSON and served files on `8123` and production; the `8214` sandbox copy still lacks the render-time pin, and the reported missing-comma JSON state is not visible in committed history.

## Codex UserPromptSubmit hook review notice

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-12-17 | [Codex UserPromptSubmit hook review notice and Honcho diagnosis](2026-12-17-codex-userpromptsubmit-hook-review.md) | Partial / User reports notice cleared; live hook recheck pending |

The investigation found that the Codex review notice referred to a configured command that wraps the Honcho prompt hook. Prior saved executions exited successfully, and Codex's review notice alone did not prove a hook failure. The user later reported that the notice stopped appearing; a fresh runtime log entry was not available to confirm the current state.

## GitHub startup clone task

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-12-14 | [GitHub startup clone task: expired `gh` token, not the renamed username](2026-12-14-github-startup-clone-expired-gh-token.md) | Fixed / Verified; follow-up items remain |

The 2026-12-14 runbook covers a PowerShell window that ran a repository-cloning scheduled task at every login after the GitHub account was renamed. The scheduled scripts and all local remotes already used the new owner; the fault found was an invalid GitHub CLI token (`HTTP 401`), and re-authenticating made the task finish with result `0`. It also records removing a duplicate clone after an uncommitted/unpushed safety check, and a daily `robocopy` scheduled task copying the GitHub folder to OneDrive. A full reboot, the other two GitHub tasks, and the scheduled 10:00 PM copy remain unverified.

## OpenCode Orchestrator AUTO-FREE billing guard repair

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-12-04 | [OpenCode Orchestrator AUTO-FREE billing guard repair on Windows 11](2026-12-04-opencode-orchestrator-auto-free-billing-guard-repair.md) | Partial / Incident record; observed path verified, standalone repair not included |

The 2026-12-04 runbook records a static-vs-effective model mismatch: agent frontmatter pointed to the verified free model, but an active session persisted an excluded ERNIE override, while the installed guard was still a V1 export that OpenCode 2.4.4 could not load. It preserves the LEGACY architecture and five-profile design, documents the HTTP 402/cooldown classification, AUTO-FREE strict activation with one time-limited verified model, billing-aware reroll, benchmark recommendation validation, the V1 loader failure, the V2 `{ id, setup }` repair with five domain hooks, session-level enforcement, and the controlled `opencode service restart` that activated the guard in the background service. It also records the later supported `websearch=deny` permission applied only to the eight Orchestrator agents, with `webfetch` and local research tools left intact, profile-scoped limitation stated, and non-chargeable local verification. Final recorded results are mocked `PASS=31`, runtime `RUNTIME_PASS=4`, a zero-cost free-model delegation smoke, and a zero-cost permission probe; catalog registration, `codesearch`, and unlimited hook coverage are explicitly not claimed. Brunei PDPO considerations, rollback checkpoints, and publication limits are included.

## OmniRoute update recovery

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-11-23 | [9Router npm `EBUSY` update: lessons beyond stopping PM2](2026-11-23-9router-ebusy-lessons-beyond-pm2-stop.md) | Fixed / Verified; follow-up items remain |
| 2026-10-21 | [Codex desktop and Ollama restoration recovered native OpenAI models](2026-10-21-codex-desktop-ollama-restore-openai-catalog.md) | Fixed / Verified; follow-up items remain |
| 2026-10-21 | [OmniRoute npm `EBUSY` upgrade failure under PM2](2026-10-21-omniroute-npm-ebusy-pm2-update-recovery.md) | Fixed / Verified; follow-up items remain |

The 2026-11-23 runbook is lessons-only and builds on the OmniRoute `EBUSY` runbook: `pm2 stop all` reported every app stopped but npm still hit `EBUSY` on `9router\app`; the install succeeded once a `node.exe` scan confirmed no 9Router process remained. It also records the npm-blocked `postinstall` script (reviewed, left blocked) and an `EADDRINUSE` log on `20128` traced by PID to OmniRoute. Routed requests, the `20138` listener visibility and the helper scripts remain unverified.

The Codex/Ollama runbook documents an unsupported legacy profile during desktop migration, model-catalog troubleshooting that did not resolve the Ollama-only selector, successful `ollama launch codex-app --restore` recovery after closing both desktop apps, and a separate missing-description warning for a subagent. Service health, request routing, MCP, and custom subagent execution remain unverified.

The 2026-10-21 runbook covers the OmniRoute 3.8.49 to 3.8.52 global npm upgrade that failed on Windows 11 with `EBUSY` / `errno -4082` because npm could not rename the install directory while OmniRoute was still running as a PM2-managed process. It records the failed elevation retry, the reason a Windows file lock survives elevation, the stop-install-restart-save recovery, the read-only npm configuration, package origin, install-script, secret-exposure and least-privilege audit, and the open follow-up items: unreproduced peer-dependency warnings, unidentified blocked install scripts, a malformed `allow-scripts` allowlist, untested provider request functionality, plaintext credentials and `0.0.0.0` dashboard bindings.

## Hermes multi-profile recovery

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-11-01 | [Hermes multi-profile Telegram recovery after v0.22.5 update](2026-11-01-hermes-multiprofile-telegram-recovery.md) | Fixed / Verified; follow-up items remain |

The runbook covers an interrupted Hermes update that stopped the gateway, Telegram and Photon credentials shared across `default`, `coder`, and `news`, and enabling `gateway.multiplex_profiles`. Each profile now has its own Telegram bot and all three were verified replying. WhatsApp and Email were disabled; Email basic authentication remains unresolved.

## PM2 dual-router setup

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-08-23 | [PM2 Windows Dual-Router Setup (OmniRoute + 9Router Port Mapping & Daemonization)](2026-08-23-pm2-windows-dual-router-setup.md) | Fixed |
| 2026-08-23 | [Windows Multi-CLI Free-Tier Model Setup (OmniRoute + OpenClaw + Hermes)](2026-08-23-windows-multi-cli-free-model-setup.md) | Fixed |
| 2026-08-23 | [Windows Multi-Provider Kimi/DeepSeek Setup (PWA + OpenCode + Pi + OpenClaude + Kimi Code)](2026-08-23-windows-multi-provider-kimi-deepseek-setup.md) | Fixed |

The 2026-08-23 PM2 runbook configures OmniRoute on port 20128 and 9Router on port 20138 as detached PM2 services on Windows, including the ecosystem file, single-argument `--env-file` credential injection, console suppression and user startup registration. Updated guidance targets only these two app names, preserves existing ecosystem files, and requires listener and login-persistence checks. The historical `0.0.0.0` bindings remain explicitly flagged; unattended pre-login startup was not verified. The 2026-10-21 runbook above builds on that topology: it is the same OmniRoute install, supervised by the same PM2 daemon, that produced the `EBUSY` lock during the npm upgrade.
