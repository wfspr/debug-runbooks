# OpenCode Orchestrator AUTO-FREE billing guard repair on Windows 11

**Date:** 2026-12-04

**Status:** Partial

**Platform:** Windows

*EDIT*
Date: - 2026-12-06
Edited what: - Clarified verified recovery, removed an incomplete plugin example, and separated observed results from unverified guard behavior.
Edited by: - Dozz at the repository owner's request.

---

## 1. Summary

On this workstation the OpenCode Orchestrator had been configured for a zero-metered **AUTO-FREE** profile, but an active session still carried a different, ineligible model override. A billing guard was present, yet it was written against the older V1 plugin API and did not load under OpenCode 2.4.4. The combination allowed a real risk of chargeable routing despite apparently safe static agent assignments.

The repair retained the existing LEGACY configuration, kept AUTO-FREE as the strict default, replaced the legacy reroll script with a billing-aware fail-closed version, ported the guard to the V2 plugin API, validated the **effective session model** rather than only agent frontmatter, restarted the background service in a controlled way, and then applied a scoped V2 permission rule denying hosted `websearch` on the eight Orchestrator-scoped agents only.

The V2 plugin loaded and blocked the specific ineligible session model in the recorded runtime check. That result does not establish complete billing enforcement. A prior review raised four cases that need evidence tied to the final guard hash: missing or corrupt state, billing-risk fields, registration failure, and conflicts between a pinned session model and a payload model. See section 8 for the recorded results and the evidence still missing.

This is an incident record and a recovery reference for a host with a verified post-fix backup. It is not a standalone installation or repair recipe.

---

## 2. Environment

Recorded on Windows 11 Pro x64 with PowerShell 7.

| Item | Recorded value |
| --- | --- |
| OpenCode CLI / background service | 2.4.4 |
| Background service endpoint | `<LOCAL_ENDPOINT>` (loopback; port redacted in public copy) |
| Final service PID after controlled restart | `<PID>` (redacted in public copy) |
| Config root | `C:\Users\<USER>\.config\opencode` |
| Orchestrator root | `C:\Users\<USER>\.config\opencode\orchestrator` |
| Canonical guard | `C:\Users\<USER>\.config\opencode\plugins\billing-guard.ts` |
| Guard mirror | `C:\Users\<USER>\.config\opencode\orchestrator\billing-guard-plugin.mjs` |
| Guard SHA-256 (both files) | `386A2AAD85A3BB7F48F775A85F481AE57732232B04C8736852CE01B24838C82C` |
| Active profile | `AUTO-FREE` |
| Enforcement | `strict` |
| `runtime_paid_approved` | `false` |
| Verified free pool | `openrouter/baidu/ernie-5.5-flash-preview:free`, `openrouter/openrouter/free` |
| Evidence revalidation deadline | `2026-12-05T10:42:48Z` (per-model evidence, expires daily; revalidate before expiry) |

The public copy uses `<USER>` for the local account name. Session IDs, provider account identifiers, organisation identifiers, and private authenticated URLs are omitted.

---

## 3. Symptoms

The incident had several distinct symptoms that were easy to conflate:

1. An earlier HTTP 402 / insufficient-balance class event showed that a paid or ambiguous route could still be reached.
2. Static agent frontmatter said `opencode/big-pickle`, but one active session persisted an ineligible ERNIE model override: `openrouter/baidu/ernie-5.5-flash-preview:free`.
3. The installed billing guard did **not** actually load under OpenCode 2.4.4. Discovery and syntax checks looked acceptable, but the real loader rejected the old V1 export shape.
4. `opencode models` still listed the ineligible model even after enforcement was added; catalog appearance was not an enforcement signal.
5. Hosted `websearch` remained available as a separate tool. It was orthogonal to billing policy but relevant to operational scope.

Representative loader error:

```text
PluginModule.LoadError: Plugin must export a default definition with an id and an effect or setup function.
```

Representative blocked-model error after the V2 repair:

```text
Error: UnexpectedStatus: 500
OrchestratorBillingGuardError: Billing guard: missing or expired billing evidence
```

---

## 4. Root cause

There was no single root cause.

- **Legacy architecture:** The retained LEGACY profile still described historically paid assignments. It was never a safe default, but its presence meant a profile switch or session override could reintroduce chargeable models.
- **HTTP 402 handling:** A billing failure needed to be represented as a cooldown/billing-class condition, not as a reason to silently try a more expensive fallback.
- **Plugin API mismatch:** OpenCode 2.4.4 requires a V2 default export with an `id` and a `setup` or `effect` function. The previous guard exported a V1 async factory, so every real server load failed.
- **Effective-model override:** OpenCode reuses a persisted session model on resume. Checking only static `agents/*.md` frontmatter was insufficient.
- **Misleading catalog registration:** In 2.4.4, `ctx.model` exposes a `transform` property but no usable hook registration method for this guard. `model.transform` / `agent.transform` registration was a silent no-op; listing filters were not proof of enforcement.
- **Tool-layer search distinction:** Hosted search is a separate permission/tool surface. V2.4.4 supports `websearch` as a `permissions` action; `codesearch` is absent from this build. There was no profile-specific permission scope, only global and per-agent scope.

---

## 5. What did not work

- Relying on static agent model assignments to prove the model used by an existing session.
- Treating `node --check`, plugin discovery, or `opencode plugin list` as proof that a plugin loaded in the real runtime.
- Treating `opencode models` output as proof that an ineligible model was blocked.
- The original V1-shaped guard: it passed static checks but failed at V2 loader time.
- Assuming the guard’s old tool hooks covered hosted `websearch` / `codesearch`; in V2.4.4 tool hooks require registered tool IDs, and `codesearch` was not present at all.
- Hand-editing the session database to remove the override. This was deliberately avoided; enforcement was added at the effective-model boundary instead.
- Any fallback from an unavailable free model to a paid or ambiguous model. With a single eligible model, AUTO-FREE is allowed to block rather than degrade safely into a paid path.

---

## 6. Final fix

### 6.1 LEGACY architecture preserved, not used as fallback

The five-profile design was retained:

| Profile | Intended billing | Activation rule |
| --- | --- | --- |
| `AUTO-FREE` | Verified zero-metered/no-overage only | Active default; fails closed on empty or stale pool |
| `BALANCED` | Potentially paid or ambiguous | Explicit approval artifact required |
| `PERFORMANCE` | Potentially paid or ambiguous | Explicit approval artifact required |
| `SUBSCRIPTION` | Subscription-backed / possible overage | Explicit approval artifact required |
| `LEGACY` | Historical premium assignments | Preserved; explicit approval required, never silent fallback |

The preserved LEGACY assignments and profile seed were backed up and left intact. The original backup manifests were previously verified with SHA-256 (`<LEGACY_BACKUP_NAME>`: 36/36 OK; `<PRE_AUTOFREE_BACKUP_NAME>`: 14/14 OK). Revalidation of those hashes is recommended before restoring from them on a different host.

### 6.2 HTTP 402 / billing-insufficient-balance handling

The failure ledger records billing-insufficient-balance as its own class while preserving the original category for audit history. The guard and reroll logic both refuse models with an active billing cooldown. A mocked failover test confirmed that an eligible alternative can be selected when one exists; with a single-model pool, the correct result is a blocker, not a paid retry.

### 6.3 AUTO-FREE implementation

`profile-state.json` records `AUTO-FREE` as both active and default, with `enforcement=strict` and `runtime_paid_approved=false`. All eight Orchestrator agents are assigned to eligible models from the verified pool: `openrouter/baidu/ernie-5.5-flash-preview:free` and `openrouter/openrouter/free`.

The evidence basis is the OpenRouter official free-model policy and public pricing API, captured in `model-registry.json` for each model, with `revalidate_by` set to `2026-12-05T10:42:48Z`. Because these are rate-limited free routes, expiry or missing evidence must fail closed. Ninety-seven other candidates were not promoted because their pricing, overage risk, or gateway behaviour was not verified.

`opencode/big-pickle` was removed from the AUTO-FREE pool after its daily free allowance was exhausted on this host. Its historical evidence remains in `billing_evidence[0]` but it is no longer eligible for AUTO-FREE assignment.

### 6.4 Billing-aware reroll

`reroll-specialists.ps1` was replaced with a fail-closed implementation that:

- honours the active profile and defaults to AUTO-FREE;
- selects only verified pool entries with fresh billing evidence and no cooldown;
- rejects paid, subscription, unknown, expired, metered, overage, and ambiguous-gateway candidates;
- writes atomically through temp-file copy and replace, with no partial overwrite on failure;
- supports `-WhatIf` without writes and `-OrchestratorRoot` for isolated tests.

Capability nuance: in AUTO-FREE the available pool is driven by a single `tool_capable` flag from which both read and write capability are derived. The script does not prove separate real-world read and write ability for each role.

### 6.5 Benchmark recommendation workflow

`orchestrator-profile.ps1` supports `benchmark-import`, `benchmark-preview`, and `benchmark-apply -Force`. Validation requires a schema-conforming artifact and human review; AUTO-FREE rejects billing-class recommendations. Apply writes a rollback JSON. The workflow enforces validation and non-auto-apply, but it cannot prove that an author did not fabricate benchmark data; that remains a review responsibility.

### 6.6 V2 billing guard repair

The original repair replaced the V1 factory with a V2 plugin. The diagnostic trace recorded five registrations: `session.prompt`, `session.switchModel`, `session.resume`, `aisdk.language`, and `aisdk.sdk`. The test in section 8 recorded one ineligible-model block. It did not independently verify that no upstream request was sent.

The complete V2 plugin and companion scripts are not included in this public record. Recovery requires the verified post-fix canonical and mirror files from section 9, plus the matching local Orchestrator scripts, profile state, registry with freshly verified billing evidence, and the cooldown ledger. Do not recreate the plugin from the hook names or substitute another version. On a fresh host without a trusted copy, stop and obtain the complete, versioned implementation and prerequisites from the maintainer before enabling inference.

`model.transform` and `agent.transform` were inert in this build. They are not enforcement evidence. The `codesearch` action was unavailable.

### 6.7 Controlled background-service restart

The V2 guard was loaded into the background service with `opencode service restart`. A pre-restart snapshot recorded the old service PID and the final `/api/info` check confirmed the new service on the same loopback port with version 2.4.4. The desktop standalone process and its child server were recorded as untouched in the pre/post evidence; those PID observations were captured at the time and are not re-derivable from retained logs alone.

The active session history survived the restart. Diagnostic `OPENCODE_GUARD_TRACE` was enabled only for one pass and removed for the final restart; archived trace files remain, and the live trace file was not recreated by later blocked prompts. `opencode service restart` restarts the shared background service for **all** clients, not just one session: check every in-flight task before restarting, and expect interruptions to tool shells and sessions using that service.

### 6.8 Scoped hosted `websearch` deny

After the guard work, a supported V2 permission rule was applied to the **eight Orchestrator-scoped agent files only**:

```yaml
permissions:
  - action: websearch
    resource: "*"
    effect: deny
```

This is agent-scoped; no global config and no built-in agents were changed. OpenCode 2.4.4 did not expose a profile-scoped permission mechanism, so a per-profile deny was not possible. `webfetch`, `read`, `glob`, and `grep` remain available. The change reduces research capability and is an operational policy choice, not a billing-guard requirement. The older final-verification artifact still records `websearch.applied=false` because it captures the state before this later change.

---

## 7. Commands

These commands are retained for the original PowerShell 7 environment and assume the verified local scripts are already installed. They do not install or repair the guard. Replace `<USER>` with the local account name. Commands that change state are marked.

```powershell
# Read-only: active profile, assignments, model evidence
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\orchestrator-profile.ps1 -Action status
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\orchestrator-profile.ps1 -Action profiles
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\orchestrator-profile.ps1 -Action models
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\orchestrator-profile.ps1 -Action evidence-status

# Read-only: confirm resolved agent permissions in the installed runtime
opencode debug agents

# Launcher version check only; not evidence of billing enforcement
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\orchestrator-safe-launch.ps1 --version

# Deterministic local suites; no real provider calls in the mocked suite
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\tests\run-mocked-tests.ps1
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\tests\runtime-guard-test.ps1

# STATE CHANGE / DISRUPTIVE: only when sessions are idle
opencode service restart
opencode api GET /api/info

# Read-only integrity check
Get-FileHash C:\Users\<USER>\.config\opencode\plugins\billing-guard.ts -Algorithm SHA256
```

Returning to the safe profile is an explicit state change:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\orchestrator-profile.ps1 -Action set -Profile AUTO-FREE
```

Paid-profile activation requires an approved artifact and `-Force`; it is not part of normal recovery.

---

## 8. Verification

### 8.1 Recorded runtime results

| Check | Recorded result | What it does not prove |
| --- | --- | --- |
| Cold-start guard load after restart | A recorded run ID (redacted in public copy) loaded `plugins\billing-guard.ts`; zero `PluginModule.LoadError` / billing-guard load failures after the corrected restart | Plugin load alone does not prove hooks registered or policy evaluated |
| Hook registration trace | `SHAPE` plus `REGISTERED` lines for all five domain hooks in the diagnostic pass | Successful registrations do not establish behavior when a required registration fails; `model.transform` and `agent.transform` were inert in 2.4.4 |
| Ineligible-model block | Session pinned to ERNIE returned HTTP 500 with `OrchestratorBillingGuardError: missing or expired billing evidence`; session model unchanged | The runtime test asserts non-`ok` output plus a `decision=block` trace line; it does not independently prove absence of an upstream call |
| Mocked suite | `PASS=31`, fail 0 (17 static, 13 mocked, 1 controlled-runtime) | Mocked risk-field results are not evidence of live checks on the final guard hash |
| Logic harness (billing-guard-logic-harness.mjs) | `17/17` pass | Logic-only verification; does not prove actual OpenCode hook execution |
| Runtime suite | `RUNTIME_PASS=4` (load, hook registration, ineligible blocked, eligible allowed) | The allow-path trace was in a temporary root deleted by the test, so that evidence is not retained post-hoc |
| Delegation smoke | One `research` child on an eligible AUTO-FREE free model; `cost=0` | One free-model delegation does not prove every nested dispatch path |
| Trace hygiene | Live `guard-runtime.log` absent after blocked prompts; only archived diagnostic copies remain | Archived traces contain model/decision/reason and context key names; an unresolved session lookup logs a session identifier |
| Safe launcher | `--version` exited 0 | The launcher checks load-error strings only; it does not assert hook registration or guard hash |

### 8.2 Evidence still needed

The records above do not tie live negative tests for missing/corrupt state, all documented billing-risk fields, failed hook registration, or a pinned-model/payload conflict to the exact SHA-256 in section 2. Treat these cases as unverified for that revision, not as resolved. A follow-up should record the guard hash, OpenCode version, test case and observed outcome for each control. Do not use paid inference as a verification method.

### 8.3 Scoped `websearch` verification after the final change

The verification was local and non-chargeable:

- `opencode debug agents` resolved exactly one `websearch` rule with `effect=deny` on each of the eight Orchestrator agents.
- The same resolution showed no `webfetch` deny rule; `read`, `glob`, and `grep` remained available.
- Built-in agents such as `build`, `plan`, `general`, and `explore` had no added `websearch` deny rule.
- A single free-model `research` probe reported that no `websearch` tool was exposed; the session recorded `cost=0`.
- No paid inference, no hosted search call, no provider credential use, and no unrelated service restart were used for this check.

Expected `opencode debug agents` result for the eight scoped agents:

```text
websearchRules=1 websearchDeny=1 webfetchDeny=0
```

### 8.4 Repository validation

The Markdown draft and indexes were checked locally with the repository's own pipeline. Run these from `site/` before any commit:

```bash
npm run check:docs
npm run check:content
npm test
npm run check
npm run build
```

Recorded results for this draft:

```text
check:docs    73 source files checked; 0 issues
check:content 56 published; new status normalised as "Resolved · follow-up" (draft before security downgrade)
npm test      7 files / 109 tests passed
astro check   0 errors, 0 warnings, 0 hints
build         61 pages built; output scan: no known-format secrets or unredacted private paths
git diff --check  0 (with new file as intent-to-add, then reset)
exposure audit    CLEAN no rule matched (staged)
```

Then from the repository root:

```bash
git diff --check
git status --short
```

The results above describe an earlier draft; they are not validation results for the current PR revision.

---

## 9. Recorded working state

- `AUTO-FREE` is active and default; enforcement is strict; `runtime_paid_approved=false`.
- All eight Orchestrator agents use models from the verified AUTO-FREE pool: `openrouter/openrouter/free`, `openrouter/baidu/ernie-5.5-flash-preview:free`; `opencode/big-pickle` is no longer in the pool (daily allowance exhausted on this host).
- The V2 guard and its mirror share SHA-256 `386A2AAD85A3BB7F48F775A85F481AE57732232B04C8736852CE01B24838C82C`.
- The background service is version 2.4.4 on a redacted loopback endpoint; diagnostic tracing is off.
- Hosted `websearch` is denied only for the eight Orchestrator-scoped agents; `webfetch` and local research tools are unaffected. The billing guard itself is not agent-scoped.
- This snapshot reflects the incident date, not current pricing, service state, or proof of every billing control.

### Rollback target

The rollback target is the verified, byte-identical post-fix V2 guard copy, not the corrective checkpoint (which contains the broken V1 guard). The verified current guard files are:

- `C:\Users\<USER>\.config\opencode\plugins\billing-guard.ts`
- `C:\Users\<USER>\.config\opencode\orchestrator\billing-guard-plugin.mjs`

Both are byte-identical with SHA-256 `386A2AAD85A3BB7F48F775A85F481AE57732232B04C8736852CE01B24838C82C`. Do not restore from `checkpoint-corrective-guard-20261204-044439`; that checkpoint contains the broken V1 guard. A full post-fix backup of the guard files exists under the checkpoint directories; verify hashes before use.

### Privacy and Brunei PDPO assessment

The incident and this runbook were handled as local operational data. No prompts, model outputs, credentials, provider account identifiers, organisation identifiers, or authenticated URLs were copied into the ledger or public draft. Only public documentation evidence URLs and redacted local paths remain.

Under Brunei’s Personal Data Protection Order considerations, the publication draft minimises identifiable information: `<USER>` replaces the local account path, session and account IDs are omitted or reduced to placeholders, and machine-specific PIDs and endpoints are redacted in the public copy. No new cross-border transfer is introduced by the local guard logic; hosted documentation fetches and any future cloud logging or research export should be reviewed separately against purpose limitation, retention, and disclosure obligations.

---

## 10. Optional cleanup

- Archived guard trace files can remain as evidence; do not delete them until publication review is complete.
- The temporary free-model permission probe output can be deleted; it contains no credentials.
- Do not delete profile backups, ledger history, evidence history, or the LEGACY profile.
- Removing the guard would remove enforcement and requires explicit approval. The safer rollback path is to restore only the canonical/mirror guard files from a verified post-fix copy with SHA-256 `386A2AAD85A3BB7F48F775A85F481AE57732232B04C8736852CE01B24838C82C`. The corrective checkpoint (`checkpoint-corrective-guard-20261204-044439`) contains the broken V1 guard and must not be used as a rollback target.

---

## 11. If this happens again

Minimal diagnostics:

```powershell
opencode api GET /api/info
opencode debug agents
Get-FileHash C:\Users\<USER>\.config\opencode\plugins\billing-guard.ts -Algorithm SHA256
pwsh -NoProfile -ExecutionPolicy Bypass -File C:\Users\<USER>\.config\opencode\orchestrator\tests\runtime-guard-test.ps1
```

Recovery on the original host or from an equivalent trusted backup:

1. Pause inference and keep `AUTO-FREE` selected. Do not switch to a paid profile to clear a block.
2. If restoration is needed, preserve the current files first. Verify **both** backup files against the SHA-256 in section 2 before copying anything. Replace only the canonical and mirror files with the matching verified V2 copies. Never use `checkpoint-corrective-guard-20261204-044439` or choose a backup by timestamp alone. If either file is missing or does not match, stop and obtain the verified copy; keep inference paused.
3. Recheck both installed hashes. Confirm the local state, registry, and cooldown ledger are present, and check each model's `revalidate_by`. If evidence is missing, stale, or ambiguous, leave the pool unavailable rather than permitting paid fallback.
4. Restart the affected OpenCode background service only when its sessions are idle. Check that the expected V2 plugin loads and the five observed hooks register. Confirm the intended agent-scoped `websearch` deny with `opencode debug agents`.
5. Before resuming normal use, repeat the isolated block check with a verified local test harness that cannot make a paid upstream request. If the harness or required records are unavailable, leave inference paused. A successful block does not demonstrate coverage of other dispatch paths.

Known limitations to keep visible:

- At the time of the incident, two verified free models were in the AUTO-FREE pool: `openrouter/baidu/ernie-5.5-flash-preview:free` and `openrouter/openrouter/free`; a block with fewer models is expected if the pool empties.
- The recorded evidence expired at `2026-12-05T10:42:48Z`. Verify fresh per-model pricing before relying on either route.
- V2 hook coverage is best-effort where OpenCode actually invokes the registered domains; it is not proof of every internal or nested dispatch path.
- `model.transform` / `agent.transform` are no-ops in 2.4.4 despite appearing in the runtime object shape.
- `codesearch` does not exist in this build.
- Profile-scoped permissions are unsupported; the `websearch` deny is agent-scoped.
- Benchmark validation cannot detect fabricated benchmark data; reviewer judgement remains required.
- The billing guard is service-wide, not limited to `scope_agents`.
- A verified post-fix guard copy exists: `plugins/billing-guard.ts` and `orchestrator/billing-guard-plugin.mjs` are byte-identical with SHA-256 `386A2AAD85A3BB7F48F775A85F481AE57732232B04C8736852CE01B24838C82C`. The corrective checkpoint (`checkpoint-corrective-guard-20261204-044439`) contains the broken V1 guard and must not be used as a rollback target.
