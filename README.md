# Debug Runbooks
---

Real-world debugging sessions converted into concise, verified recovery guides.

**Live site:** [debug-runbooks.wafi-supri.workers.dev](https://debug-runbooks.wafi-supri.workers.dev) — Debug Runbooks: engineering incidents, documented.

These are not raw chat transcripts. Each runbook records what failed, why it failed, what troubleshooting approaches did not help, the final working solution, and how the fix was verified.

The goal is to preserve practical debugging knowledge so the same problem can be solved faster the next time it appears.

## Using and contributing to the runbooks

Runbooks describe the versions and machines recorded in each incident. Read their prerequisites, warnings, and verification limits before adapting commands to another system. Preserve local configuration and identify the affected service before changing it.

See [CONTRIBUTING.md](CONTRIBUTING.md) for authoring, command safety, credential handling, and local validation, and [docs/deployment.md](docs/deployment.md) for the website workflow. The [documentation review](docs/documentation-review.md) records the current audit's corrections and outstanding work. Website-only redactions do not remove information from the public GitHub sources.

## Runbook Structure
---

Every runbook follows a common structure:

### Summary
---

A concise description of the problem and the final outcome.

### Environment
---

The operating system, software versions, paths, shells, runtimes, hardware, and other relevant context.

### Symptoms
---

The errors, unexpected behavior, logs, or other observations that originally exposed the problem.

### Root Cause
---

The underlying technical reason the problem occurred.

### What Did Not Work
---

Troubleshooting attempts, incorrect assumptions, misleading fixes, or repetitive actions that should not be repeated.

### Final Fix
---

The working solution and why it resolves the underlying problem.

### Commands
---

The important commands consolidated into a clean sequence.

### Verification
---

The checks used to prove that the solution actually works.

### Final Working State
---

The known-good configuration after troubleshooting was completed.

### Optional Cleanup
---

Old files, packages, services, configurations, or other remnants that are safe to remove but are not required for the fix.

### If This Happens Again
---

The shortest reliable diagnostic and recovery procedure.

## macOS
---

<table>
  <thead>
    <tr>
      <th style="white-space: nowrap; width: 1%;">Date</th>
      <th style="width: 100%;">Runbook</th>
      <th style="white-space: nowrap; width: 1%;">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="white-space: nowrap;">2026-11-02</td>
      <td><a href="macos/openclaw-openrouter-401-launchagent-keychain-2026-11-02.md">OpenClaw OpenRouter 401 under a LaunchAgent — gateway ignored the renewed key (no ~/.zshrc, CLI vs gateway key mismatch), negative OpenRouter balance, stale Telegram session model, and agent model object without fallbacks; fixed via Keychain, launchctl unsetenv/kickstart, /new + /model openrouter/free, then OpenRouter key SecretRef migration</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; plaintext-credential cleanup partial</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-10-22</td>
      <td><a href="macos/openclaw-telegram-gh-cli-exec-allowlist-2026-10-22.md">OpenClaw × Telegram × GitHub CLI execution allowlist recovery</a></td>
      <td style="white-space: nowrap;">Fixed / Verified</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-10-18</td>
      <td><a href="macos/hermes-whatsapp-invalid-model-override-reset-recovery-2026-10-18.md">Hermes WhatsApp invalid model override recovery — `/new` persisted as an invalid model override, extended Desktop/CLI/TUI and SQLite/JSON investigation did not resolve it, and the user-confirmed fix was sending `/reset` directly in WhatsApp</a></td>
      <td style="white-space: nowrap;">Fixed / Verified</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-10-03</td>
      <td><a href="macos/9router-v0.5.95-launchagent-policy-guard-port-hijack-2026-10-03.md">9Router v0.5.95 LaunchAgent Recovery — Policy Guard Port Hijack on 20138 — stale <code>ai.f0d.policyguard</code> launchd job held <code>127.0.0.1:20138</code> and respawned on kill, blocking the new 9Router build; recovered with a clean single-owner <code>ai.9router.local</code> LaunchAgent and verified <code>/dashboard</code> 307 → <code>/login</code></a></td>
      <td style="white-space: nowrap;">Fixed / Verified</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-10-03</td>
      <td><a href="macos/fcc-messaging-gateway-integration-2026-10-03.md">FreeClaudeCode (FCC) Messaging Gateway Integration — Telegram → OpenClaw and WhatsApp → Hermes — routed two persistent messaging gateways through FCC on <code>127.0.0.1:8082</code>: FCC registered in OpenClaw as an <code>anthropic-messages</code> provider and added to the model allowlist, the Hermes Gateway model section repointed with <code>api_mode: anthropic_messages</code>, both gateways restarted, and both paths confirmed working. Records the wrapper-vs-launchd-Gateway distinction, the rendered-Markdown URL pitfall, the <code>curl | python3 - &lt;&lt;'PY'</code> stdin conflict, timestamped rollback, and the verified results <code>Telegram → OpenClaw → FCC ✅</code> and <code>WhatsApp → Hermes → FCC ✅</code></a></td>
      <td style="white-space: nowrap;">Fixed / Verified</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-10-03</td>
      <td><a href="macos/omp-fcc-provider-404-transport-mismatch-2026-10-03.md">OhMyPi (OMP) → FreeClaudeCode (FCC) <code>404</code> Transport Mismatch — OhMyPi discovers FCC models through <code>/v1/models</code> but every request fails with <code>404 {"detail":"Not Found"}</code> because its FCC provider is declared as <code>api: openai-completions</code> while FCC serves the Anthropic Messages shape (<code>POST /v1/messages</code> 200, <code>POST /v1/chat/completions</code> 404). Unresolved; documented separately from the verified integrations. Also covers <code>fcc-pi != fcc-omp</code></a></td>
      <td style="white-space: nowrap;">Partial / Investigating</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-30</td>
      <td><a href="macos/hermes-resend-plugin-integration-2026-09-30.md">Hermes Agent Resend Plugin Integration — installed/enabled resend/resend-skills plugin, 5 skills exposed, no core pyproject.toml dependency, live email test via REST API, recipient confirmed delivery</a></td>
      <td style="white-space: nowrap;">Completed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-30</td>
      <td><a href="macos/openclaw-update-recovery-2026-09-30.md">OpenClaw Update Recovery — 2026.9.6 rollout, stale triage process, and shell PATH cleanup — a routine update surfaced errors on the CLI, dashboard, Desktop app, and Telegram; a shadowing <code>~/.local/bin/node</code> forced an OpenClaw runtime-fallback, a stale <code>openclaw triage</code> process still reasoned against 2026.9.4 context, Telegram error spam was separated from the expected 4-hour heartbeat, and provider probe timeouts plus non-blocking warnings were deferred. Recovery reinstalled the Gateway LaunchAgent, terminated the stale process, reordered <code>PATH</code> rather than deleting tooling, and re-verified versions, loopback bind, connectivity, and update state</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; provider-model, secrets, and dead-letter cleanup remain follow-up</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-27</td>
      <td><a href="macos/hermes-agent-partial-clone-autostash-whatsapp-recovery-2026-09-27.md">Hermes Agent partial-clone updater and WhatsApp autostash recovery — guarded promisor/lazy-fetch diagnostics, successful update to 60e531cb, safe autostash triage, WhatsApp inbound dedup/stale-append port, regression tests, and clean local commit</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-27</td>
      <td><a href="macos/openclaude-plugin-mcp-cleanup-2026-09-27.md">OpenClaude Plugin/MCP Cleanup — 310+ installed plugins reduced to 44 enabled, 22 functional MCP servers, process cleanup, credential hygiene, cold-start verification</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-29</td>
      <td><a href="macos/hermes-update-stale-warning-2026-09-29.md">Hermes Agent "4 commits behind" Update Warning — stale-ref and cache recovery; includes base/head compare semantics, installation-specific cache checks, and a CLI-only restart</a></td>
      <td style="white-space: nowrap;">Reported resolved; Git comparison evidence remains inconsistent</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-26</td>
      <td><a href="macos/hermes-you-mcp-oauth-portable-plugin-conflict-2026-09-26.md">Hermes Agent v0.20 You.com MCP OAuth and Portable/Plugin Resolution — resolved portable vs native config precedence, 401 Unauthorized OAuth authentication, disabled server flag resolution, misleading /reload-mcp status, and registered 27 tools across 4 MCP servers</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-19</td>
      <td><a href="macos/openclaw-2026.9.4-gateway-node-omniroute-recovery-2026-09-19.md">OpenClaw 2026.9.4 Gateway, Node runtime, and OmniRoute credential recovery — Desktop/CLI/Gateway version skew, managed Gateway on too-old Hermes Node.js v22.23.2, LaunchAgent reinstall and official plugin alignment, <code>gateway.mode</code> restored from <code>remote</code> to <code>local</code>, and OmniRoute credential routing corrected through the supported secrets migration with a clean audit</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-10</td>
      <td><a href="macos/localhost-ai-service-hardening-security-cleanup-macos-2026-09-10.md">macOS Localhost AI-Service Hardening and Security Cleanup — loopback binding for FreeLLM, FCC, and OmniRoute; persistent-owner inventory; OpenClaw shared-store SecretRefs; clean audit; and credential follow-up</a></td>
      <td style="white-space: nowrap;">Completed; follow-up remains</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-10</td>
      <td><a href="macos/openclaw-secretref-migration-macos-2026-09-10.md">OpenClaw 2026.9.1 SecretRef Migration and Gateway Recovery - env-backed provider workaround, Keychain/login-shell loading, dotenv overwrite and token recovery, clean audit, protected backups, and JSON/SQLite rollback</a></td>
      <td style="white-space: nowrap;">Reported resolved; diagnostic debt remains</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-09</td>
      <td><a href="macos/openclaw-provider-auth-routing-hardening-macos-2026-09-09.md">OpenClaw Provider Authentication, Model Routing, and Security Hardening — resolved provider auth failures, SecretRef mismatches, gateway cleanup, browser hardening, Telegram tool-policy fix, duplicate skill cleanup, and validated final routing policy</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-07</td>
      <td><a href="macos/macos-free-claude-code-fcc-multi-cli-routing.md">macOS Free Claude Code (FCC) — Multi-CLI Routing Runbook — final known-good state with native Claude and OpenClaude isolated, FCC on <code>ai.fcc.server</code> at 127.0.0.1:8082, explicit free-only TokenRouter/OpenRouter routing, corrected client compatibility, and the OpenRouter paid-credit incident documented</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-07</td>
      <td><a href="macos/macos-localhost-ai-service-hardening-2026-09-07.md">macOS Localhost AI Service Hardening — persistent owner inventory, port 3002 source-patch debt, and credential-inheritance follow-up</a></td>
      <td style="white-space: nowrap;">Fixed / Verified</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-06</td>
      <td><a href="macos/localhost-hardening-20260906.md">macOS Persistent Localhost AI Service Hardening — initial listener audit with later follow-ups</a></td>
      <td style="white-space: nowrap;">Partial — listener audit recorded; reboot verification pending</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-06</td>
      <td><a href="macos/openclaw-2026.9.1-skills-dependency-hardening-2026-09-06.md">OpenClaw 2026.9.1 Skills Dependency Hardening — resolved macOS/Homebrew/Go/npm/uv/LaunchAgent PATH dependencies, removed unwanted ClawHub tracking, retained 97 ready skills, intentionally disabled 5 unused/billing-dependent skills, and reached zero missing requirements</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-05</td>
      <td><a href="macos/9router-v0.5.65-policy-guard-persistence-hardening-2026-09-05.md">9Router v0.5.65 Policy Guard Persistence Hardening — Universal AI Launcher v0.5.2</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-03</td>
      <td><a href="macos/bai-free-models-cli-configuration-2026-09-03.md">B.AI Free Models — macOS CLI Configuration Runbook</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-02</td>
      <td><a href="macos/chatgpt-desktop-omniroute-launchd-auth-recovery-2026-09-02.md">ChatGPT Desktop + OmniRoute launchd Authentication Recovery</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-01</td>
      <td><a href="macos/cli-environment-keychain-hardening-2026-09-01.md">CLI Environment and Keychain Hardening — read-only audit and accepted exceptions</a></td>
      <td style="white-space: nowrap;">PASS WITH ACCEPTED EXCEPTIONS</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-31</td>
      <td><a href="macos/omniroute-3.8.50-launchd-pm2-upgrade-recovery-2026-08-31.md">OmniRoute 3.8.50 Upgrade &amp; LaunchAgent/PM2 Recovery</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-31</td>
      <td><a href="macos/claude-freefirst-openrouter-routing-2026-08-31.md">Claude Code Free-First / OpenRouter Routing — validated 3-stage free-first → paid fallback with SSE streaming, 8s/15s/90s timeout tuning, controlled paid-fallback verification, and intentional post-validation disablement</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-31</td>
      <td><a href="macos/kimi-cross-provider-payload-compatibility-repair-2026-08-31.md">Kimi Code Cross-Provider Payload Compatibility &amp; Model Catalogue Repair</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-30</td>
      <td><a href="macos/openclaude-9router-silvermbn-auth-recovery-2026-08-30.md">OpenClaude → 9Router silverMBN Authentication &amp; Persistent Wrapper Recovery</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-30</td>
      <td><a href="macos/kimi-freellm-ingress-compatibility-recovery-2026-08-30.md">Kimi Code → FreeLLM Ingress Compatibility Recovery</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-30</td>
      <td><a href="macos/openclaude-omniroute-model-catalogue-repair-2026-08-30.md">OpenClaude / OmniRoute Model Catalogue Repair — Stray 9Router Node Removal &amp; FREE-FIRST Verification</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-29</td>
      <td><a href="macos/tokenrouter-glm53-claude-launcher-recovery-2026-08-29.md">TokenRouter GLM 5.3 Free + Claude/OpenClaude Launcher Recovery</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-29</td>
      <td><a href="macos/tokenrouter-credential-rotation-post-verification-2026-08-29.md">TokenRouter Credential Rotation — Post-Rotation Verification &amp; Credential Hygiene</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-29</td>
      <td><a href="macos/omniroute-asymmetric-timeout-hardening-2026-08-29.md">OmniRoute Asymmetric Timeout Hardening — closure/hardening follow-on to the asymmetric-combo-timeouts runbook: broad paid-family substring matcher replaced with an exact <code>openrouter-paid</code> whitelist, negative-case validation matrix, and post-restart health verification</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-29</td>
      <td><a href="macos/omniroute-asymmetric-combo-timeouts-2026-08-29.md">OmniRoute Asymmetric Combo Timeout Optimisation</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-28</td>
      <td><a href="macos/stage-f0d-launchd-gateway-optimization-2026-08-28.md">Stage F0D launchd Gateway Optimization &amp; DFlash 2 Caching</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-26</td>
      <td><a href="macos/9router-apple-silicon-headless-openclaude-recovery-2026-08-26.md">9Router Apple Silicon Headless Recovery &amp; OpenClaude Integration</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-25</td>
      <td><a href="macos/kimi-code-0.38-provider-recovery-2026-08-25.md">Kimi Code 0.38 Provider Recovery &amp; Verified 9Router Gemini Default</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-22</td>
      <td><a href="macos/freellm-multi-cli-free-models-setup-2026-08-22.md">FreeLLM Multi-CLI Free-Tier Model Aggregation &amp; Failover Setup</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-22</td>
      <td><a href="macos/opencode-vercel-ai-gateway-setup-2026-08-22.md">OpenCode + Vercel AI Gateway Setup — historical model labels, access-probe limitations, and safe Keychain checks</a></td>
      <td style="white-space: nowrap;">Connection verified; model eligibility labels remain provisional</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-22</td>
      <td><a href="macos/tokenrouter-multi-cli-setup-2026-08-22.md">TokenRouter Multi-CLI Integration &amp; Claude Code Bridge Setup</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-22</td>
      <td><a href="macos/claude-code-permissions-setup-2026-08-22.md">Claude Code Permissions Setup (Global) — historical broad allow rules, risk warning, and configuration-preserving recovery</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-21</td>
      <td><a href="macos/claude-code-omniroute-env-setup-2026-08-21.md">Claude Code + OmniRoute Environment Setup</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-07</td>
      <td><a href="macos/hermes-composio-github-session-2026-08-07.md">Hermes + Composio + GitHub Fix</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-07</td>
      <td><a href="macos/terminal-crash-recovery-runbook.md">FreeLLM + OmniRoute + OpenCode Terminal Recovery</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
  </tbody>
</table>

## Windows
---

<table>
  <thead>
    <tr>
      <th style="white-space: nowrap; width: 1%;">Date</th>
      <th style="width: 100%;">Runbook</th>
      <th style="white-space: nowrap; width: 1%;">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="white-space: nowrap;">2026-12-30</td>
      <td><a href="windows/2026-12-30-opencode-cli-windows-placeholder.md">OpenCode CLI 2.7.0: Windows executable placeholder after npm update - blocked postinstall left a 229-byte placeholder; restored the verified platform executable without weakening AUTO-FREE</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-12-23</td>
      <td><a href="windows/2026-12-23-bfi-oss-portal-unknown-attribution.md">BFI OSS Portal PWA: "Unknown on Unknown" release attribution (2026.12.3.7) — scheduled refresh used <code>generate-data.ps1</code>'s <code>Unknown</code> defaults for <code>-AIModel</code>/<code>-Harness</code>; <code>window.releaseNotes</code> in <code>data.js</code> (not <code>data.meta.js</code>) fed the "via X on Y" line; commit <code>ed0ebe7</code> corrected both JSON copies and pinned the render-time credit in <code>index.html</code> via <code>PROVENANCE_OVERRIDES</code> to Nemotron 3.5 Lightning (OpenRouter) on OpenCode CLI</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-12-17</td>
      <td><a href="windows/2026-12-17-codex-userpromptsubmit-hook-review.md">Codex UserPromptSubmit hook review notice and Honcho diagnosis — earlier logged hook runs exited successfully; Codex's review gate was not proof of failure; user reports notice cleared, fresh runtime confirmation pending</a></td>
      <td style="white-space: nowrap;">Partial / User reports notice cleared; live hook recheck pending</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-12-14</td>
      <td><a href="windows/2026-12-14-github-startup-clone-expired-gh-token.md">GitHub startup clone task: expired <code>gh</code> token, not the renamed username — scripts and remotes already used the new owner; <code>gh auth status</code> showed HTTP 401; re-login fixed the task (result 0); duplicate clone removed; daily <code>robocopy</code> to OneDrive added</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-12-04</td>
      <td><a href="windows/2026-12-04-opencode-orchestrator-auto-free-billing-guard-repair.md">OpenCode Orchestrator AUTO-FREE billing guard repair — V1 plugin load failure under 2.4.4, persisted ERNIE session override, HTTP 402/cooldown handling, billing-aware reroll, V2 domain-hook repair, controlled background-service restart, scoped <code>websearch</code> deny, runtime tests, rollback and Brunei PDPO notes</a></td>
      <td style="white-space: nowrap;">Partial / Incident record; observed path verified, standalone repair not included</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-11-23</td>
      <td><a href="windows/2026-11-23-9router-ebusy-lessons-beyond-pm2-stop.md">9Router npm <code>EBUSY</code> update: lessons beyond stopping PM2 — <code>pm2 stop all</code> was not enough; installing only after a <code>node.exe</code> scan showed no 9Router process fixed it; blocked <code>postinstall</code> reviewed and left blocked; <code>EADDRINUSE</code> on 20128 traced to OmniRoute</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-11-01</td>
      <td><a href="windows/2026-11-01-hermes-multiprofile-telegram-recovery.md">Hermes multi-profile Telegram recovery after v0.22.5 update — one Telegram bot per profile, shared Photon credentials removed, multiplexing enabled, WhatsApp and Email disabled; all three bots verified replying</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-10-21</td>
      <td><a href="windows/2026-10-21-codex-desktop-ollama-restore-openai-catalog.md">Codex desktop and Ollama restoration recovered native OpenAI models — removed an unsupported legacy profile, then restored the native model selector with <code>ollama launch codex-app --restore</code> after closing both desktop apps; service health and request routing remain unverified</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-10-21</td>
      <td><a href="windows/2026-10-21-omniroute-npm-ebusy-pm2-update-recovery.md">OmniRoute npm <code>EBUSY</code> upgrade failure under PM2 — <code>npm install -g omniroute@3.8.52</code> could not rename the install directory while OmniRoute was running as a PM2-managed process; fixed by stopping the managed process before the upgrade, then restarting and saving the process list</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-23</td>
      <td><a href="windows/2026-08-23-pm2-windows-dual-router-setup.md">PM2 Windows Dual-Router Setup — targeted service updates, dotenv argument handling, and listener/login-startup verification</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-23</td>
      <td><a href="windows/2026-08-23-windows-multi-cli-free-model-setup.md">Windows Multi-CLI Free-Tier Model Setup (OmniRoute + OpenClaw + Hermes)</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-23</td>
      <td><a href="windows/2026-08-23-windows-multi-provider-kimi-deepseek-setup.md">Windows Multi-Provider Kimi/DeepSeek Setup (PWA + OpenCode + Pi + OpenClaude + Kimi Code)</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
  </tbody>
</table>

## Linux
---

<table>
  <thead>
    <tr>
      <th style="white-space: nowrap; width: 1%;">Date</th>
      <th style="width: 100%;">Runbook</th>
      <th style="white-space: nowrap; width: 1%;">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="white-space: nowrap;">—</td>
      <td><em>No runbooks yet.</em></td>
      <td style="white-space: nowrap;">—</td>
    </tr>
  </tbody>
</table>

## Cross-platform
---

<table>
  <thead>
    <tr>
      <th style="white-space: nowrap; width: 1%;">Date</th>
      <th style="width: 100%;">Runbook</th>
      <th style="white-space: nowrap; width: 1%;">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="white-space: nowrap;">2026-11-01</td>
      <td><a href="cross-platform/2026-11-01-post-push-exposure-audit-redaction.md">Post-push exposure audit and redaction with an EDIT record — tree and commit audit found no credentials, a personal email was replaced with a placeholder and recorded, and history rewrite is deferred for owner approval</a></td>
      <td style="white-space: nowrap;">Fixed / Verified; follow-up items remain</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-09-04</td>
      <td><a href="cross-platform/universal-ai-cli-gateway-launcher-2026-09-04.md">Universal AI CLI Gateway Launcher — CLI × gateway selection with native /model control</a></td>
      <td style="white-space: nowrap;">Partial / v0.5.2 hardening verified</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">2026-08-23</td>
      <td><a href="cross-platform/local-memory-mcp-setup-runbook.md">Agent Amnesia Across the CLI Fleet (Local Memory MCP Servers)</a></td>
      <td style="white-space: nowrap;">Fixed</td>
    </tr>
  </tbody>
</table>

## Philosophy
---

A useful runbook should answer four questions:

1. What actually broke?

2. Why did it break?

3. What fixed it?

4. How do I prove it is fixed?

The emphasis is on verified solutions rather than reproducing every troubleshooting step.
## License
---

The original documentation in this repository is licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to share and adapt these runbooks, including for commercial purposes, provided appropriate credit is given.

Third-party software, command output, logs, trademarks, screenshots, code snippets, and other referenced material remain subject to their respective licenses and rights.
