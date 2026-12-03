# Windows runbooks

The [root README](../README.md#windows) contains the complete dated Windows index.

## npm v12 installation-script restrictions

| Date | Runbook | Status |
| --- | --- | --- |
| 2026-12-03 | [npm v12 installation-script restrictions - UniGetUI global update incident (`@opencode/cli` 2.4.3→2.4.4; blocked `postinstall`; exit 0 vs lifecycle; `allowScripts`; npm v12.2.3; 22 globals; `npm audit -g` unsupported; OSV scan; security audit; rollback; PDPO)](2026-12-03-npm-v12-install-script-restrictions-unigetui-incident.md) | Fixed / Verified; follow-up items remain |

The 2026-12-03 runbook documents UniGetUI on Windows 11 updating global `@opencode/cli` 2.4.3→2.4.4 under **npm v12.2.3 default-deny installation scripts**: npm exit 0 + blocked `postinstall` vs script execution vs UniGetUI caution; root cause independently verified against installed npm source + shipped docs + upstream v12.2.3 + RFC#868; confirmed repair `npm install -g @opencode/cli@2.4.4 --allow-scripts=@opencode/cli`; final 10-package `allow-scripts` allowlist (unchanged); `ignore-scripts=false`, `dangerously-allow-all-scripts=false`, `strict-allow-scripts=false`; `.npmrc` backup + ACL + no-credential checks; `unix-dgram` intentionally blocked; `esbuild` authorised; `protobufjs@7.6.6` vs 8.8.1 not upgraded; Pi/`pi-mcp-extension@1.16.8` + nested `@earendil-works/*@1.7.0` preserved; Netlify `@27.22.1` deployment not tested; PM2 `7.1.3`/`7.1.2` deferred; `npm audit -g` unsupported + read-only OSV (22 pkgs/68 advisories, none applied); confirmed `invalid: react@19.2.8`, `openclaw` PATH-shadow, `.opencode-ai-BJmoLr0a` leftover; Brunei PDPO 2025 considerations; no mutation; not committed. Historical `EBUSY` under PM2 is separate (see below).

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
