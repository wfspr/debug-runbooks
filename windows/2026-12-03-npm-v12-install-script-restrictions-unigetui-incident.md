# npm v12 installation-script restrictions - UniGetUI global update incident (Windows 11)

**Date:** 2026-12-03

**Status:** Fixed / Verified; follow-up items remain

**Platform:** Windows

---

## 1. Summary

**Executive summary.** On 3 December 2026 (Asia/Brunei, UTC+08:00), UniGetUI 2026.3.6 attempted to update the global npm package `@opencode/cli` from v2.4.3 to v2.4.4 on **White Ghost Rig** (Windows 11 Pro x64; PowerShell 7; Node.js v26.14.0; **npm v12.2.3**). npm v12 **blocks dependency installation lifecycle scripts by default** unless the package is covered by an `allowScripts` / `allow-scripts` policy. The update itself **succeeded and npm returned exit code 0**; the blocked `postinstall` (`node ./postinstall.mjs`) was reported as a **warning**, and UniGetUI surfaced *"the CLI had been installed but might not work because its installation script has not executed."* The three things must not be conflated:

1. **npm installation success** - package files extracted, `node_modules` laid out, bin shims written; exit code 0.
2. **lifecycle-script execution** - whether `preinstall` / `install` / `postinstall` (and `prepare` for non-registry sources) actually ran; blocked-by-default in npm v12 unless allowlisted; orthogonal to install success.
3. **UniGetUI's interpretation** - UniGetUI is a front end; it maps npm exit code + output to its own status and shows a caution that the CLI *might not work*; it does not re-run or verify the package itself.

**Confirmed root cause.** npm v12 installation-script restriction (default-deny install scripts; `allowScripts` opt-in), not a network, integrity, registry, permission, or UniGetUI defect, and **not** proof of package malware. Independently verified against the **installed npm v12.2.3 source** (`C:\Users\USERNAME\AppData\Roaming\npm\node_modules\npm`), npm's **shipped docs**, live **docs.npmjs.com (CLI v12.2.3)**, upstream **npm/cli `v12.2.3` changelog**, and **RFC npm/rfcs#868**. Historical UniGetUI failures on `protobufjs` and `@qwen-code/audio-capture` are a *separate* signal (those packages also declare install scripts) and are **not** assumed to share this root cause without evidence.

**Final repair (recorded; performed by owner, not re-run here).** `npm install -g @opencode/cli@2.4.4 --allow-scripts=@opencode/cli`, verified `@opencode/cli@2.4.4`, `opencode --version` -> `opencode v2.4.4`, wrappers in `C:\Users\USERNAME\AppData\Roaming\npm`, and `Get-Command opencode -All`. The permanent ten-package allowlist (Section 6 / Final state) was then configured; `ignore-scripts=false`; `dangerously-allow-all-scripts=false`; `strict-allow-scripts=false`. **No change to the allowlist was made by this documentation task; no `npm config set`, no `npm approve-scripts`, no `npm rebuild`, no `pm2 update`, no service restart, no forced upgrade, no `npm audit fix`.**

**Current verified state (read-only re-check, 2026-12-03 ~22:04 +08:00).** Node `v26.14.0`; npm `12.2.3`; **22 top-level globals**, all matching recorded versions; `npm outdated -g --depth=0` empty (exit 0); effective `allow-scripts` = the ten packages; npm registry reachable (`npm ping` PONG); PM2 `7.1.3` CLI with **3 services online** (`9router`, `hermes-agent`, `omniroute`); a **PM2 in-memory `7.1.2` vs local `7.1.3`** mismatch is reported by PM2 itself and is **deferred**; a **`invalid: react@19.2.8`** transitive entry under `omniroute` and `@emoji-mart/react@1.1.1` peer `react ^16.8 || ^17 || ^18` is a **confirmed residual install-time issue** (not fixed); an **`openclaw` PATH-shadowing** (WindowsApps `openclaw.exe` 2026.11.9 vs npm-global `openclaw@2026.12.1`) is confirmed; **`npm audit -g` / `npm audit --global` is unsupported** (`EAUDITGLOBAL`); a **read-only OSV `querybatch` scan** of the full global tree (2378 unique name+version pairs; 4960 package.json on disk; **376** packages with install scripts / implicit `node-gyp`) returned **22 vulnerable package/version entries, 68 unique advisory IDs, 93 package-advisory matches** (1 CRITICAL, 31 HIGH, 28 MODERATE, 8 LOW; severity by OSV `database_specific.severity`), **none withdrawn**, **no fix applied**. **No credential key** (`_authToken` / `_password` / `_auth`) was found in `C:\Users\USERNAME\.npmrc`, the backup, any global-root `.npmrc`, or a `.npmrc` inside global `node_modules`; `NPM_TOKEN` / `NODE_AUTH_TOKEN` not set; naive string matches (code identifiers, shipped docs, `.env.example` key names like `INITIAL_PASSWORD` with `CHANGEME`/empty, library code, binaries) are **not** leaked secrets. **Backup `C:\Users\USERNAME\.npmrc.backup-20261203-214418` exists** (recorded; not created by this task); `.npmrc` + backup ACLs grant **SYSTEM / BUILTIN\Administrators / `<user>` FullControl** (inherited); owner `BUILTIN\Administrators`; **not restricted to the current user** (hardening recommended). **Future UniGetUI compatibility is not fully verified** beyond the two recorded successful UniGetUI runs on `@opencode/cli@2.4.4`. **No Netlify deployment was tested**; `unix-dgram` left intentionally blocked; `react@19.2.8` invalid entry not fixed; nothing committed.

This documentation pass changed **no** system state; it produced only this runbook (plus index entries).

---

## 2. Environment

* **Machine:** White Ghost Rig
* **Operating system:** Windows 11 Pro x64 (machine name `WHITE-GHOST-RIG`)
* **Shell:** PowerShell 7 (`pwsh`)
* **Incident date:** 2026-12-03
* **Timezone:** Asia/Brunei (UTC+08:00; on this rig the Windows tz ID reports `Singapore Standard Time`, same UTC+8 offset)
* **Node.js:** v26.14.0 (npm v12 supports `node ^22.22.2 || ^24.15.0 || >=26.0.0`)
* **npm:** v12.2.3 (`C:\Users\USERNAME\AppData\Roaming\npm\npm.ps1`; `npm root -g` = `C:\Users\USERNAME\AppData\Roaming\npm\node_modules`; `npm prefix -g` = `C:\Users\USERNAME\AppData\Roaming\npm`)
* **Package-manager frontend:** UniGetUI **2026.3.6** (`C:\Program Files\UniGetUI`; FileVersion 2026.3.6.0); on Windows UniGetUI finds `npm.cmd` on `PATH` and runs npm through **Windows PowerShell**; UniGetUI is a front end, not affiliated with npm, packages are third-party; elevation governed by UniGetUI **Administrator rights** settings and **Prohibit any kind of elevation**
* **Global npm directory:** `C:\Users\USERNAME\AppData\Roaming\npm\node_modules`
* **npm user configuration:** `C:\Users\USERNAME\.npmrc` (`npm config get userconfig`); keys present: `registry`, `ignore-scripts`, `allow-scripts`; **no credential key**; `registry=https://registry.npmjs.org/`
* **npm global configuration:** `npm config get globalconfig` = `C:\Users\USERNAME\AppData\Roaming\npm\etc\npmrc`; **file not present** on disk
* **npm cache / logs:** `C:\Users\USERNAME\AppData\Local\npm-cache`; logs `...\_logs`; `logs-dir` default
* **Global npm bin:** `C:\Users\USERNAME\AppData\Roaming\npm`; OpenCode wrappers `opencode.ps1` / `opencode.cmd` / `opencode`; OpenClaw additionally shadowed by `C:\Users\USERNAME\AppData\Local\Microsoft\WindowsApps\openclaw.exe`
* **Process manager:** PM2 **7.1.3** installed; **in-memory daemon 7.1.2** (deferred mismatch); services `9router`, `hermes-agent`, `omniroute` online
* **Node toolchain for native builds:** no native module on this rig required a build in this incident; `unix-dgram` native build intentionally left blocked; `@qwen-code/audio-capture` ships prebuilt N-API (`prebuildify`) with `install: node install.js`; `esbuild` ships platform binaries

---

## 3. Symptoms

UniGetUI updated `@opencode/cli` 2.4.3 -> 2.4.4.

```text
npm ... @opencode/cli@2.4.4 ...
@opencode/cli@2.4.4 (postinstall: node ./postinstall.mjs)   [blocked - not covered by allowScripts]
<UniGetUI> CLI has been installed but might not work because its installation script has not executed.
npm exit code 0
```

* **npm exit code 0** (installation success), **yet** the lifecycle script `@opencode/cli@2.4.4 (postinstall: node ./postinstall.mjs)` was **blocked**, not executed.
* UniGetUI showed the package as installed **with a caution** (incident wording above; not re-verified verbatim in the UniGetUI binary on this rig).
* `opencode --version` afterwards on the unrepaired install was not proven; after `--allow-scripts=@opencode/cli` it returned `opencode v2.4.4`.
* Same result on **retry**.
* **Historical UniGetUI failures** (recorded; root cause per incident; **not** assumed same as the npm-v12 issue): `protobufjs`, `@qwen-code/audio-capture`. Both declare install scripts. `protobufjs@7.6.6` `postinstall: node scripts/postinstall`; `@qwen-code/audio-capture@0.29.3` `install: node install.js`. `protobufjs` registry latest `8.8.1`, installed `7.6.6`, **no forced major upgrade**.
* **Accidentally executed illustrative placeholder** (incident; **historical unsafe, NOT a command to run**): an `npm config set allow-scripts=package1,package2,package3 ...`-style placeholder. Afterwards the original OpenCode allowlist was restored; current effective list contains **no** `package1`/`package2`/`package3`. See Section 7 warning.
* **UniGetUI earlier/historical notifications** are distinct from **current outstanding updates**. Current `npm outdated -g --depth=0` returns **nothing**; PM2 reports `pm2 update` advisory (deferred, **not** applied); `npm sbom`/`npm ls` residual `invalid` entry remains.

### What is NOT a symptom / NOT claimed

* No registry auth failure; `npm ping` PONG; `@opencode/cli@2.4.4` `dist.integrity` `sha512-WMm4Id5cAbFmdw6KWl1Gts6YQ8ZPCXbjNKDHiKYoNB3k6xtDlR3J8k2Efh8U4EFU4mMMqrjt7U8utzJBEDLSTw==` matches; registry signatures + SLSA v1 provenance present; **not proof package is non-malicious**.
* `npm install` did not fail; **blocked script != failed install**.
* **Full Netlify deployment functionality was NOT tested**; only `netlify --version`, `postinstall`, and `esbuild` script execution.
* **No successful global `npm audit`.** `npm audit -g` is unsupported; OSV scan is supplementary, not `npm audit`.

---

## 4. Root cause analysis

### Confirmed root cause

**npm v12.2.3 default-deny installation-script policy.** Dependency install-time lifecycle scripts are **blocked by default** unless covered by `allowScripts` policy. The package still installs; npm emits a `install-scripts` warning listing packages whose scripts were skipped; **`npm install` exit code remains 0** (unless `--strict-allow-scripts`, a real script failure, `EBUSY`, etc.). `@opencode/cli@2.4.4` ships `scripts.postinstall = "node ./postinstall.mjs"`, which normally installs/verifies the platform-native `opencode` binary (copies from `@opencode/cli-<os>-<arch>`, verifies `--version`, may recursively `npm install --ignore-scripts`, may spawn PowerShell for CPU AVX2 check on Windows). Without authorising `@opencode/cli`, `postinstall.mjs` does not run; UniGetUI reports install success + caution. Authorising `@opencode/cli` lets `postinstall` run; binary verified; CLI works. The incident's npm exit 0 + blocked warning + later clean verification matches npm source exactly.

### Authoritative verification of npm v12.2.3 behaviour (independent)

Verified against **three layers**, all agreeing:

1. **Installed npm v12.2.3 source** `C:\Users\USERNAME\AppData\Roaming\npm\node_modules\npm`:
   * `lib/commands/install.js`, `ci.js`, `rebuild.js`, `dedupe.js`, `prune.js`, `uninstall.js`, `link.js`, `exec.js`, `audit.js` all call `resolveAllowScripts(...)`.
   * `lib/utils/resolve-allow-scripts.js`: builds `policy[key]=true/false`; `@npmcli/config` `parse-allow-scripts-list` (comma-split, trim, dedupe); **precedence CLI `--allow-scripts` > root `package.json#allowScripts` > `.npmrc` cascade (project,user,global,builtin)**; first layer with any config wins whole install; **`--allow-scripts` rejected for project-scoped installs (`EALLOWSCRIPTS`)**; **`npm install-scripts`/`approve-scripts`/`deny-scripts` throw `EGLOBAL` for global installs**; global remediation `npm config set allow-scripts=... --location=user`; `--allow-scripts-pin` writes pinned `pkg@x.y.z` for **project** `package.json`, not `.npmrc`; `allow-scripts` **not exported to child env**; `--ignore-scripts` + `--dangerously-allow-all-scripts` override.
   * `node_modules/@npmcli/arborist/lib/script-allowed.js` `isScriptAllowed`: returns `true`/`false`/`null` (unreviewed); **deny wins**; **bundled dependencies (`inBundle`) never run scripts and cannot be allowlisted**; **trusted identity = name+version parsed from lockfile `resolved` tarball URL, NOT tarball-self-reported name**; `isRegistryNode`; registry-style key must match registry node; **version filter**: bare name / `pkg@*` = name-only; **exact versions joined by `||`** (`isExactVersionDisjunction`, `semver.valid`, `loose`); **`pkg@^ ~ >= < *` ranges REJECTED** (`validatePolicy` drops + warns); **dist-tags `@latest`/`@next` REJECTED**; **aliases rejected**; `pkg@x.y.z` exact; **git** match canonical `hosted.ssh` + committish (key short-SHA prefix; lockfile full SHA must start with key); **file/directory** exact `file:`/path; **remote** exact URL; unverifiable version (no `resolved`) allow->refused, deny->blocked.
   * `node_modules/@npmcli/arborist/lib/unreviewed-scripts.js` `collectUnreviewedScripts`: skip project root, workspaces, links, **`inBundle`**, **`inert`** (optional dep that can't install here / failed os-cpu-libc-engine check / not loadable; `npm/cli#9562`), disconnected extraneous orphans (`npm/cli#10068` 12.2.3); `includeWhenIgnored`.
   * `node_modules/@npmcli/arborist/lib/install-scripts.js`: install-relevant = **`preinstall`, `install`, `postinstall`** + **`prepare` only for non-registry sources**; **synthetic `install: node-gyp rebuild`** when `binding.gyp` on disk, no explicit `install`/`preinstall`, and `gypfile !== false`; `@npmcli/node-gyp isNodeGypPackage`; `hasInstallScript` disk fallback; sentinel `(install scripts present)`. **`@aruninf/infinity-token-tracker` `prepare` (`npm run build:cli`) NOT run for registry install and NOT flagged.**
   * `lib/utils/check-allow-scripts.js`; `lib/utils/strict-allow-scripts-preflight.js` **`ESTRICTALLOWSCRIPTS`** thrown **before reify** when `--strict-allow-scripts`, **bypassed by `--dangerously-allow-all-scripts`/`--ignore-scripts`**, optional non-installable deps not flagged; `lib/commands/rebuild.js` warns unreviewed after rebuild; `lib/utils/allow-scripts-remediation.js`.
2. **npm shipped docs** `node_modules/npm/docs/content/commands/npm-approve-scripts.md`, `npm-deny-scripts.md`, `npm-install-scripts.md`, `npm-audit.md`, `npm-sbom.md`, `.../using-npm/config.md`; and live **docs.npmjs.com/cli/v12** (CLI **v12.2.3 Latest**): `allow-scripts`, `allowScripts`, `dangerously-allow-all-scripts`, `ignore-scripts`, `foreground-scripts`, `strict-allow-scripts`, `allow-scripts-pin`, `allow-scripts-pending`, `EGLOBAL`, "blocked by default", "silently skipped", `EAUDITGLOBAL`, `ENOLOCK`, `npm rebuild`, `npm audit signatures`, `npm sbom`, `allow-git`/`allow-remote`.
3. **npm/cli upstream** `CHANGELOG.md` at **v12.2.3** + RFC **npm/rfcs#868**:
   * **npm v12.0.0 BREAKING: "Dependency lifecycle scripts are now blocked by default unless allowed by the root package's `allowScripts` policy. After installing, run `npm install-scripts approve` to record approvals and `npm rebuild` to execute newly approved scripts."**
   * 12.0.0-pre.1 `default-deny install scripts (allowScripts opt-in) [v12]` (#9424); `allowScripts tooling and inBundle hardening` (#9480); `Phase 1 allowScripts` (#9360).
   * 12.0.0-pre.2 `install-scripts prune` (#9651); `namespace install-script approval commands under npm install-scripts` (#9629); `approve-scripts...`; `deny-scripts...`.
   * 12.1.0 `config: avoid exporting persistent allow-scripts` (#9913); `document npm 12 install script blocking` (#9838); `suggest --allow-scripts for global installs` (#9469).
   * **12.2.1 `write registry allowScripts keys under install-strategy=linked`** (#9941); 12.2.3 `skip disconnected orphans in install script checks` (#10068).
   * npm v12.0.0 breaking extras relevant here: `allow-git`/`allow-remote` default `none`; unknown CLI flags/abbreviations error; `strict-npmrc`; `npm-shrinkwrap` removed; `npm adduser` removed; node `^22.22.2 || ^24.15.0 || >=26.0.0`; `npm pkg` output; `npm pack/publish --json`.
   * `npm v12.2.3` (2026-11-11) fixes incl. `restore release integration`, `skip disconnected orphans in install script checks`, `libnpmexec...`, `treat UCRT64 Git Bash as a unix shell on Windows`; `@npmcli/arborist@10.0.5`; `@npmcli/config@11.2.1`; ships `tar@7.5.22` (and observed `tar@7.5.24` nested elsewhere).

### Key command facts (empirically confirmed on this rig + source + docs)

| Question | Answer (npm v12.2.3) |
| --- | --- |
| Which scripts are gated? | `preinstall`, `install`, `postinstall` for all dep sources; `prepare` for non-registry only; synthetic `node-gyp rebuild`; **root project + workspaces + links + bundled + inert + disconnected-extraneous exempt** |
| Blocked = failed install? | **No.** `npm install` exit 0; `install-scripts` warning; `--strict-allow-scripts` => `ESTRICTALLOWSCRIPTS` nonzero |
| `--allow-scripts` scope? | One-off + global + `npx`; **not** persisted; **not** exported to child env; **`EALLOWSCRIPTS`** for project-scoped installs; CLI beats `.npmrc`; `package.json#allowScripts` beats `.npmrc` |
| Version-specific allowlist? | **Yes.** bare `name` / `name@*` (any version) **vs** `name@x.y.z` **vs** `name@1.2.3 || 4.5.6`; **no** `^ ~ >= < *` ranges; **no** dist-tags; **no** aliases; `false` deny; deny-wins; project `npm approve-scripts` writes pinned `pkg@x.y.z` (`--allow-scripts-pin`, default true; `--no-allow-scripts-pin` name-only; **asymmetric pin**; **existing `false` always wins**; `npm install-scripts prune`); **global users must write `.npmrc` name-only entries or use `--allow-scripts`** |
| `npm approve-scripts` global? | **No, `EGLOBAL`.** `npm install-scripts approve/deny/ls` project-only. Global remediation `npm config set allow-scripts=... --location=user`. npm v12.0.0 says run `npm install-scripts approve` + `npm rebuild`. |
| `--foreground-scripts`? | Default **false**; run `preinstall`/`install`/`postinstall` in **foreground**, share stdio; noisier/slower; **does not change whether scripts are allowed**; default true for `npm pack`/`publish`. **Not persisted incident change; we did not re-run.** |
| `ignore-scripts`? | No package scripts; `npm start/stop/restart/test/run` still run intended script, no pre/post; `.npm-extension` disabled; **overrides allowlist + `dangerously-allow-all-scripts`**; here `ignore-scripts=false`. |
| `dangerously-allow-all-scripts`? | Bypass `allowScripts` entirely incl. deny; **migration escape hatch; strongly discouraged**; `ignore-scripts` still wins; here `false`. |
| `npm rebuild`? | Runs allowed scripts for existing tree; honors policy; `--allow-scripts`; `--strict-allow-scripts`; **`npm rebuild` to execute newly approved scripts**. **Not run.** |
| `npm audit` global? | **Unsupported.** `npm audit -g`/`--global` => `EAUDITGLOBAL` "`npm audit` does not support testing globals"; `npm audit signatures -g` => `EAUDITGLOBAL`; `npm audit` needs **`package-lock.json`** => `ENOLOCK`; global root has **no `package-lock.json`**; `npm sbom -g` needs `--sbom-format` + lockfile + valid tree (`ESBOMPROBLEMS`); `npm audit` POSTs name+version tree to registry `/-/npm/v1/security/advisories/bulk` (fallback quick); `npm audit fix` **mutates** (not run); `--dry-run`. Supplementary read-only **OSV `api.osv.dev/v1/querybatch`** + **`npm audit signatures` in a scratch project**. |
| `npm audit signatures`? | Verify registry **ECDSA** signatures + **provenance attestations** (sigstore/SLSA); keys `/-/npm/v1/keys`; `--json --include-attestations`; `dist.signatures`; `dist.attestations`; **not a vulnerability scan**; project context. **Empirical scratch test: `@opencode/cli@2.4.4` (+2 platform pkgs): 3 verified registry signatures + 3 verified attestations, exit 0.** |

### UniGetUI interpretation (distinguish the three layers)

* npm: exit code + stderr/stdout; blocked-scripts **warning**; exit 0 (here). *npm makes no claim the package "works."*
* UniGetUI 2026.3.6: front end; **not affiliated**; packages third-party; **review sources/publishers**; runs `npm.cmd` via Windows PowerShell on Windows; own success detection + `View {manager} logs`; shows caution **CLI installed but might not work because installation script not executed**; does **not** verify CLI functionality; does **not** (as observed) itself authorise `allowScripts` in npm v12 (not verified version-specific UniGetUI handling). *UniGetUI does not convert npm exit-0-with-warning into a hard failure in this incident; it adds its own warning.*
* **Conclusion:** `@opencode/cli@2.4.4` was installed; `postinstall` not run until authorised; UniGetUI's "might not work" caution accurate; **actual CLI verified working separately** after `--allow-scripts=@opencode/cli`. **Future UniGetUI compatibility not fully verified** beyond recorded evidence.

### Alternative hypotheses (and verdict)

| Hypothesis | Verdict | Evidence |
| --- | --- | --- |
| Registry outage / auth / integrity failure | **Rejected** | `npm ping` PONG; `npm view` `dist.integrity` matches; registry signature + provenance verified; exit 0; nothing failing to extract |
| Package is malicious / typosquat | **Not confirmed; not claimed** | `@opencode/cli`, repo `git+https://github.com/anomalyco/opencode.git`, scoped, provenance + signatures; postinstall read and benign (native binary + verify); **provenance != non-malicious** |
| UniGetUI bug | **Not the root cause** | npm blocks; UniGetUI accurately reports exit-0 + warning; repair at npm layer; **UniGetUI version-specific npm-v12 handling not independently verified** |
| `EBUSY` / file lock (as in 2026-10-21 OmniRoute runbook) | **Separate; not this incident** | different error; here exit 0; PM2 services untouched; **not assumed same cause** |
| Blocked `postinstall` means install failed | **Rejected** | npm v12 semantics + exit 0 |
| `protobufjs` / `@qwen-code/audio-capture` historical UniGetUI failures share npm-v12 root cause | **Plausible but unproven; not assumed** | both have install scripts; allowlist now covers `protobufjs` + `@qwen-code/audio-capture`; **no logs retained for those historical runs**; `protobufjs` latest 8.8.1 not applied |
| `unix-dgram` needs authorising | **Rejected** | optional dep of `hot-shots`; Unix-only functionality; Windows `win_dummy.cc`; inert here; **intentionally blocked** |
| `@aruninf/... prepare` / `omniroute prepare` blocked | **Not applicable** | `prepare` not install-time for registry packages; `omniroute` allowlisted anyway |
| `dangerously-allow-all-scripts` would "fix" it | **Rejected (unsafe)** | bypasses policy; we did not enable; narrow `--allow-scripts` preferred |
| Pi/Netlify/PM2 issues share root cause | **Not assumed** | Pi repaired with `--foreground-scripts` + protobufjs allow; Netlify separate `esbuild`+`unix-dgram`; PM2 `EBUSY`-class history + **7.1.2/7.1.3** mismatch separate; **not assumed same cause** |

### Root-cause diagnostic flow

```mermaid
flowchart TD
    A[UniGetUI update global npm package] --> B{npm v12.2.3 install}
    B --> C{package extracted + bins linked?}
    C -- no --> CF[Real install failure: EBUSY / network / ENOTEMPTY / permissions ...]
    C -- yes --> D{exit code}
    D -- nonzero --> FF[npm hard error; investigate separately]
    D -- 0 --> E{dependency has install-time script?}
    E -- no --> OK[nothing to authorise]
    E -- yes --> F{covered by allowScripts policy?}
    F -- no --> W[install-scripts WARNING: script blocked; exit 0; UniGetUI caution]
    F -- yes --> R[script runs; if script itself fails -> npm error]
    F -- ignore-scripts=true --> BL[nothing runs; exit 0]
    F -- dangerously-allow-all-scripts=true --> R2[everything runs; unsafe]
    W --> G[npm install -g pkg@ver --allow-scripts=pkg  OR  npm config set allow-scripts=... --location=user + verify]
    G --> V{verify CLI functionality separately}
    V --> KNOWN[npm ls -g; opencode --version; Get-Command; npm outdated -g; PM2 list; npm audit signatures in scratch; OSV scan]
```

---

## 5. What did not work / historical unsafe / not repeated

* **Treating UniGetUI "installed but might not work" + npm exit 0 as install failure.** It is not; verify CLI separately. Not repeated.
* **Assuming `postinstall` ran because install succeeded.** Not true under npm v12 default-deny. Not repeated.
* **Retrying identical UniGetUI update.** Same blocked script. Not repeated.
* **Illustrative placeholder allowlist `package1,package2,package3`.** Historical unsafe executed command; corrupted effective allowlist temporarily; **restored**; backup created. **Do not run.** See Section 7. Not repeated.
* **`--dangerously-allow-all-scripts`.** Considered; **rejected**; not enabled. `ignore-scripts=false` + narrow allowlist kept.
* **`--ignore-scripts`.** Not used for the repair; blocked scripts would remain blocked.
* **`npm audit -g` / `npm audit --global`.** **Unsupported** (`EAUDITGLOBAL`); **not** reported as a successful global audit. `npm audit signatures -g` unsupported; `npm audit` at global root `ENOLOCK`. Used `npm outdated -g`, `npm ls -g`, **scratch-project `npm audit signatures`**, **OSV querybatch**. 
* **`npm audit fix` / `npm audit fix --force`.** **Not run; mutates; not non-destructive.**
* **`npm approve-scripts` / `npm deny-scripts` / `npm install-scripts approve|deny`.** **`EGLOBAL`** for global; not used; global allowlist via `npm config set allow-scripts=... --location=user`; **allowlist not modified.**
* **`npm rebuild`.** Not run (would execute allowed scripts; `npm v12` suggests it after approval). 
* **`npm pm2 update` / `pm2 update`.** **Not run; deferred.** Services not restarted; nothing terminated. PM2 `7.1.2` daemon vs `7.1.3` installed noted.
* **Forced `protobufjs` major upgrade 7.6.6 -> 8.8.1.** **Not done.** 
* **Forced Pi deduplication / version alignment.** **Not done.** `pi-mcp-extension@1.16.8` nested `@earendil-works/*@1.7.0` preserved; top-level Pi `1.8.0`. 
* **Netlify `esbuild` + `unix-dgram` blanket authorise.** `esbuild` authorised (bare name) after review; **`unix-dgram` intentionally NOT authorised.** 
* **Authorising `unix-dgram` merely to silence a warning.** Rejected. 
* **Suppressing errors / weakening checks / editing logs / committing secrets.** Not done. 
* **Reading printing npm `_authToken`.** Not done; presence-only scans.

---

## 6. Final fix / remediation procedures

### Remediation A - one-off repair of `@opencode/cli` (recorded; NOT executed by this task)

**Configuration-changing + potentially disruptive** (reinstalls the global package; writes `.npmrc` only if you add `--location=user` variant). Requires no running OpenCode/PM2 process locking the dir (npm v12 does not fix `EBUSY`; see 2026-10-21 OmniRoute runbook). Back up `.npmrc` first.

```powershell
# CONFIGURATION-CHANGING / POTENTIALLY DISRUPTIVE. Run manually with approval.
Copy-Item "$env:USERPROFILE\.npmrc" "$env:USERPROFILE\.npmrc.backup-$(Get-Date -Format yyyyMMdd-HHmmss)"
npm install -g @opencode/cli@2.4.4 --allow-scripts=@opencode/cli
```

`--allow-scripts=@opencode/cli` authorises **that package's** scripts for **this install only**; it does **not** persist; it does **not** run project-scope; it is **not** `dangerously-allow-all-scripts`.

### Remediation B - verify (READ-ONLY)

```powershell
# READ-ONLY
npm ls -g @opencode/cli --depth=0
opencode --version                      # expect: opencode v2.4.4
Get-Command opencode -All
Get-Command npm opencode -All
npm config get allow-scripts
npm config get ignore-scripts
npm config get dangerously-allow-all-scripts
npm config get strict-allow-scripts
npm outdated -g --depth=0
```

### Remediation C - persistent allowlist (CONFIGURATION-CHANGING; NOT executed; NOT to be modified without approval)

**The incident's final ten-package allowlist (already applied by owner; shown for reference only - DO NOT re-run blindly; verify backup; do NOT append `package1,package2,package3`).** Bare names = **any future version** (see Section on persistent allowlists risk + narrower alternatives).

```powershell
# HISTORICAL / CONFIGURATION-CHANGING. Already applied; shown for rollback/documentation. NOT executed here.
# REVIEW each package's current install scripts first. Back up .npmrc.
# NOTE: this overwrites the whole allow-scripts key; ensure all intended entries are included.
npm config set "allow-scripts=@opencode/cli,@kilocode/cli,@moonshot-ai/kimi-code,9router,netlify-cli,omniroute,openclaw,protobufjs,@qwen-code/audio-capture,esbuild" --location=user
```

### Narrower / more restrictive authorisation supported on npm v12.2.3

* **Version-pin a global package by editing `.npmrc` `allow-scripts` with `name@x.y.z`** (exact version) or **`name@1.2.3 || 4.5.6`** (exact versions joined by `||`), instead of bare `name`. Same matching as project policy. **Semver ranges `^ ~ >= <`, `*` (version), dist-tags `@latest`/`@next`, aliases are rejected (dropped + warning).** Bare `name` / `name@*` = any version.
* **Deny** with `"name": false` (name-only deny always wins; `npm deny-scripts` writes `"name": false`; versioned deny also supported in `package.json#allowScripts`, not via `npm config set` list). 
* **Project-scoped** `npm approve-scripts <pkg>` writes **pinned** `pkg@x.y.z` (`--allow-scripts-pin`, default true; `--no-allow-scripts-pin` name-only; **asymmetric pin**; `npm install-scripts prune`; `false` preserved) to **`package.json#allowScripts`**, **not** `.npmrc`. **Does not work with `-g`.**
* **`--allow-scripts=name@x.y.z`** one-off for `npm install -g` / `npx`.
* **`--strict-allow-scripts`** turns unreviewed into hard failure `ESTRICTALLOWSCRIPTS` (not currently enabled).
* **Non-registry**: `git` hosted + committish short-SHA; `file:`/`directory`; `remote` URL keys. Bundled can't be allowlisted.
* **`ignore-scripts=true`** strongest suppression; `dangerously-allow-all-scripts=false` confirmed; **no blanket enable**. 

### Pi ecosystem repair (recorded; NOT re-run)

```powershell
# CONFIGURATION-CHANGING / POTENTIALLY DISRUPTIVE. Recorded; not executed here.
npm install -g @earendil-works/pi-coding-agent@1.8.0 --foreground-scripts
```

Recorded: `npm notice run protobufjs@7.6.6 postinstall`, `npm notice run node scripts/postinstall`; added 12 / removed 1 / changed 118; **`@earendil-works/pi-coding-agent` 1.8.0**; `@earendil-works/pi-agent-core` 1.8.0; `@earendil-works/pi-ai` 1.8.0; `@google/genai` 3.6.1; `protobufjs` 7.6.6; **`pi-mcp-extension` 1.16.8 with nested `@earendil-works/*@1.7.0`** (Pi Coding Agent/Pi Agent Core/Pi AI 1.7.0); `pi-agent-core`/`pi-ai` are dependencies not top-level; **`@earendil-works/pi-agent-core`, `@earendil-works/pi-ai` (not bare `pi-agent-core`/`pi-ai`)**; **preserve; no dedup; no version alignment.** Verified `pi --version` -> `1.8.0`. `protobufjs` not in OSV results.

### Netlify CLI repair (recorded; NOT re-run)

```powershell
# CONFIGURATION-CHANGING / POTENTIALLY DISRUPTIVE. Recorded; not executed here.
npm install -g netlify-cli@27.22.1 --foreground-scripts
```

`netlify-cli` 27.22.0 -> 27.22.1; own `postinstall` ran; blocked `esbuild@0.28.1 node install.js` + `unix-dgram@2.0.7 node-gyp rebuild`; `esbuild` authorised after metadata review + reinstall -> `netlify-cli postinstall` + `esbuild postinstall` ran; **`unix-dgram` intentionally left blocked.** `netlify --version` -> `netlify-cli/27.22.1 win32-x64 node-v26.14.0`. **Full deployment NOT tested; no deployments created.** `esbuild@0.28.2` also installed (omniroute/openclaw) - bare-name `esbuild` allows it; not incident-listed but allowlisted. `npm ls -g esbuild --all`, `npm ls -g unix-dgram --all` shown in evidence.

#### `unix-dgram` analysis

* `hot-shots@11.4.0` (under `netlify-cli -> @netlify/build@37.10.1 -> hot-shots`) declares **`optionalDependencies: { "unix-dgram": "2.x" }`** => **optional**. 
* `unix-dgram@2.0.7`: **no explicit `install` script**; `binding.gyp` present => **npm synthetic `install: node-gyp rebuild`**; `gypfile` not false; **no `os` restriction** (`os: null`); `main = lib/unix_dgram`; `require('bindings')('unix_dgram.node')`; `unsupported()` throws **"Unix datagrams not available on this platform"**.
* `binding.gyp` conditions: **`OS!="win"` compile `src/unix_dgram.cc`**; **`OS=="win"` compile `src/win_dummy.cc` (dummy)**. On Windows it would build a **non-functional dummy**; without the script no `.node` binary (`build/` absent); `require('unix-dgram')` would throw -> hot-shots (optional) handles. 
* **Functionality:** Unix-domain datagram sockets (`AF_UNIX`/`SOCK_DGRAM`); **not available on Windows**. hot-shots uses it only for Unix-socket StatsD (`uds://`); Netlify's Windows use does not need it. **Native-build toolchain + native binary + code execution at install time + no benefit on Windows.** **Do NOT authorise merely to suppress warning.** Blocked intentionally; **Netlify CLI verified working; deployment not tested.**

### Genspark CLI (recorded; NOT re-run)

`npm install -g @genspark/cli@1.16.4 --foreground-scripts`; `genspark --version` -> `1.16.4`. 

---

## 7. Commands

**Shell:** PowerShell 7. **CWD:** any; global npm ops do not require project. **Prereqs:** Node 22.22.2+/24.15+/26+, npm 12.2.3, registry reachable, no process holding global package dirs, `.npmrc` backed up before any configuration change, **owner approval**. Placeholders `<USER>`, `<PKG>`, `<VER>`. **Never print `_authToken`.**

### Classification key

* **[RO]** Read-only (no local mutation; some contact registry read-only; `npm audit`/`npm view` POST read-only queries; `npm ping`; `npm ls`; `npm outdated`; `Get-Acl`/`icacls`; `pm2 list`; `git` read-only). 
* **[CFG]** Configuration-changing (writes `.npmrc`, `package.json`, scratch temp, `node_modules`, cache, PM2 dump; `npm config set`, `npm approve-scripts`, `npm install`, `npm rebuild`, scratch `npm install`; **NOT run by this task**). 
* **[DISRUPTIVE]** Potentially disruptive (reinstalls packages, runs install scripts incl. native builds; can break running services; `npm rebuild`, `npm install -g`, `npm audit fix`, `pm2 update`, `pm2 restart`, `pm2 stop`, `pm2 delete`, process kill; **NOT run**; requires explicit approval + recovery plan).

### 7.1 Read-only diagnostics [RO]

```powershell
# Environment
node --version; npm --version; $PSVersionTable.PSVersion
npm root -g; npm prefix -g; npm config get userconfig; npm config get globalconfig; npm config get registry; npm config get cache
npm ping

# Global inventory
npm ls -g --depth=0
npm ls -g --all --json | ConvertFrom-Json -Depth 50        # full transitive tree (incl. 'problems')
npm outdated -g --depth=0; Write-Host "exit=$LASTEXITCODE" # empty == nothing outdated
npm ls -g <PKG> --all

# Install-script surface [RO custom scan; mirrors npm getInstallScripts]
# (preinstall|install|postinstall anywhere; prepare only for non-registry; synthetic node-gyp when binding.gyp & no explicit install & gypfile!=false)
rg -l '"(preinstall|install|postinstall)"\s*:' 'C:\Users\USERNAME\AppData\Roaming\npm\node_modules'
Get-ChildItem -Recurse 'C:\Users\USERNAME\AppData\Roaming\npm\node_modules' -Filter binding.gyp

# npm v12 allowScripts state [RO]
npm config get allow-scripts; npm config get allow-scripts --location=user
npm config get ignore-scripts; npm config get dangerously-allow-all-scripts; npm config get strict-allow-scripts
npm config get foreground-scripts; npm config get allow-scripts-pin; npm config get allow-scripts-pending
npm config get allow-git; npm config get allow-remote
# NOTE: `npm install-scripts ls` / `npm approve-scripts` are project-only (EGLOBAL for -g) and are NOT used here.
# `npm config list` NOT recommended: may expose credentials. `npm config get` ONLY on non-secret keys.

# Package metadata / legitimacy [RO read-only registry]
npm view <PKG>@<VER> name version repository license homepage dist.tarball dist.integrity dist.signatures dist.attestations maintainers --json
npm view <PKG> version            # registry latest; NOT applied
npm owner ls <PKG>                # (prints owner names; review; NOT printed in this repo)
npm help install-scripts; npm help approve-scripts; npm help deny-scripts; npm help audit; npm help rebuild

# .npmrc files + permissions + credential PRESENCE (never print values) [RO]
Get-ChildItem -Recurse C:\Users\USERNAME -Filter *.npmrc -Force -ErrorAction SilentlyContinue | Select-Object FullName
if (Test-Path C:\Users\USERNAME\.npmrc) { (Get-Content C:\Users\USERNAME\.npmrc | Where-Object {$_ -match '\S' -and $_ -notmatch '^\s*[;#]'} | ForEach-Object { ($_ -split '=',2)[0].Trim() }) }
if (Test-Path C:\Users\USERNAME\.npmrc) { Select-String -Path C:\Users\USERNAME\.npmrc -Pattern '_authToken|_auth|_password' -Quiet }   # returns bool, no value
$npmrc='C:\Users\USERNAME\.npmrc'
Get-Acl $npmrc | Format-List Path,Owner,AccessToString; icacls $npmrc
[bool]$env:NPM_TOKEN; [bool]$env:NODE_AUTH_TOKEN      # presence only

# npm auth token NEVER printed; store in CI secret; least privilege; `npm login` interactive; `npm token list` reviewed separately; NOT shown here.

# CLI versions [RO]
opencode --version; Get-Command opencode -All; Get-Command openclaw -All
netlify --version; genspark --version; pi --version; kilo --version; kimi --version; pm2 --version
npm ls -g opencode npm pm2 --depth=0

# PM2 [RO]  (NOT `pm2 update`, NOT `pm2 restart`, NOT `pm2 stop`, NOT `pm2 delete`)
pm2 list; pm2 -v
Get-Content C:\Users\USERNAME\.pm2\dump.pm2 -ErrorAction SilentlyContinue   # review only; may contain env; NOT reproduced
```

### 7.2 Vulnerability auditing [RO supplementary; NOT global `npm audit`]

```powershell
# CONFIRMED UNSUPPORTED on npm v12.2.3:
npm audit -g                 # EAUDITGLOBAL
npm audit --global           # EAUDITGLOBAL
npm audit signatures -g      # EAUDITGLOBAL
npm audit --prefix C:\Users\USERNAME\AppData\Roaming\npm   # ENOLOCK (no package-lock.json at global root)
npm sbom -g --sbom-format=cyclonedx                        # needs valid tree + lockfile; ESBOMPROBLEMS on invalid tree

# Supported: project context with package-lock + node_modules [RO verify]:
npm audit                       # exit nonzero if vulns; NOT global
npm audit --audit-level=moderate
npm audit signatures            # registry sigs + provenance; project; NOT a vuln scan
npm audit signatures --json --include-attestations
# `npm audit fix`, `npm audit fix --force`, `npm audit fix --package-lock-only` => MUTATE; NOT run.

# Read-only OSV for GLOBAL inventory (supplementary; names+versions only; no secrets). PowerShell recipe:
$j = (npm ls -g --all --json 2>$null | ConvertFrom-Json -Depth 50)
# build queries from $j.dependencies recursively; POST https://api.osv.dev/v1/querybatch {queries:[{package:{name,ecosystem:'npm'},version}...]}
# then GET https://api.osv.dev/v1/vulns/<ID>. NO package.json changes; NO fix. NOT a substitute for npm audit; OSV != npm audit output.

# OSV: https://osv.dev ; GitHub Advisory DB: https://github.com/advisories ; GHSA; CVE; CVSS. Confirmed-vs-theoretical classification in Section 9.
```

### 7.3 Configuration-changing / disruptive (NOT executed; require approval + backup + rollback)

```powershell
# [CFG] Backup before any npmrc edit
Copy-Item C:\Users\USERNAME\.npmrc C:\Users\USERNAME\.npmrc.backup-$(Get-Date -Format yyyyMMdd-HHmmss)

# [CFG] allowlist (GLOBAL). Bare name = ANY version. NOT run. NOT package1,package2,package3.
# npm config set allow-scripts=<PKG1>,<PKG2> --location=user
# [CFG] narrower version-pinned .npmrc edit (manual; inspect file; preserve other keys):
#   allow-scripts=<PKG>@<VER>,<PKG2>@<V1> || <V2>      # exact versions; `||`; NOT ranges/tags
# [CFG] NOT for global: npm approve-scripts / npm deny-scripts / npm install-scripts approve|deny   (EGLOBAL)
# [CFG] one-off: npm install -g <PKG>@<VER> --allow-scripts=<PKG>     (not persisted; NOT project-scope)
# [DISRUPTIVE] npm rebuild -g ; npm rebuild <PKG>                       (runs allowed scripts; NOT run)
# [DISRUPTIVE] npm install -g <PKG>@<VER> --foreground-scripts         (noisier; NOT run here)
# [DISRUPTIVE+UNSAFE] npm install -g <PKG> --dangerously-allow-all-scripts   (NOT enabled)
# [CFG] ignore-scripts=true   (suppress all; NOT enabled; ignore-scripts=false confirmed)

# *** HISTORICAL UNSAFE - DO NOT RUN - PLACEHOLDER INCIDENT ***
# The following was accidentally executed once with literal placeholders; NOT a recovery step:
#   npm config set allow-scripts=package1,package2,package3 ...   # CORRUPTS allowlist; restore from backup
# Recovery (owner): restore .npmrc from backup OR re-set the verified ten-package list (Remediation C); VERIFY `npm config get allow-scripts`.
```

### 7.4 Rollback procedures (NOT executed)

1. **Allowlist rollback:** restore `C:\Users\USERNAME\.npmrc` from `C:\Users\USERNAME\.npmrc.backup-20261203-214418` (or newer timestamped backup) OR re-apply known-good keys; **preserve unrelated keys**; `Copy-Item ... -Force` only with approval; **do not** restore raw `_authToken` into a public location; verify `npm config get allow-scripts`, `ignore-scripts`, `dangerously-allow-all-scripts`, `strict-allow-scripts`. [CFG]
2. **Package rollback:** `npm install -g <PKG>@<PREVIOUS_VER> --allow-scripts=<PKG>` (pin exact); verify `npm ls -g <PKG> --depth=0` + CLI version; for `@opencode/cli`, previous recorded `2.4.3`. [DISRUPTIVE] 
3. **Pi rollback:** `npm install -g @earendil-works/pi-coding-agent@1.4.0 --foreground-scripts` (recorded previous `1.4.0`; would re-touch nested tree; **not run**); preserve `pi-mcp-extension`. [DISRUPTIVE]
4. **Netlify rollback:** `npm install -g netlify-cli@27.22.0 --foreground-scripts`. [DISRUPTIVE]
5. **PM2:** **no rollback executed**; `pm2 update` NOT run; `pm2 restart`/`pm2 save` NOT run; daemon `7.1.2` vs `7.1.3` **deferred**; if later approved: `pm2 update` then `pm2 list`, `pm2 save`, verify 3 services online; **restart = disruptive**. [DISRUPTIVE - NOT run]
6. **protobufjs:** stays `7.6.6`; `8.8.1` NOT applied; nothing to roll back. [RO]
7. **unix-dgram / react@19.2.8 / openclaw shadow / esbuild:** no change made; nothing to roll back; remediation proposed in Section 10/11. 

---

## 8. Verification

All checks below are **read-only** unless marked; performed/recorded 2026-12-03. "Recorded (owner)" = incident evidence, re-checked where possible; "Re-verified (this pass)" = re-run read-only here.

### Verification evidence table

| Check | Result | Source |
| --- | --- | --- |
| Node version | `v26.14.0` | re-verified |
| npm version | `12.2.3` | re-verified |
| npm supports node | `^22.22.2 \|\| ^24.15.0 \|\| >=26.0.0`; node 26 ok | npm/cli v12.0.0 changelog |
| npm root/prefix | `C:\Users\USERNAME\AppData\Roaming\npm[/node_modules]` | re-verified |
| registry | `https://registry.npmjs.org/`, `npm ping` PONG ~342ms | re-verified |
| `@opencode/cli` | `@opencode/cli@2.4.4`, `opencode v2.4.4`, `postinstall node ./postinstall.mjs`, `postinstall.mjs` present, `bin/opencode.exe`, `MIT`, repo `git+https://github.com/anomalyco/opencode.git`, **integrity match**, registry sig + SLSA v1 provenance | recorded + re-verified + npm view |
| OpenCode wrappers | `opencode.ps1/.cmd/opencode` in `C:\Users\USERNAME\AppData\Roaming\npm` | re-verified `Get-Command -All` |
| 22 top-level globals | full list Section "Final state"; counts match | re-verified `npm ls -g --depth=0` |
| no outdated | `npm outdated -g --depth=0` empty, exit 0 ~21:56:38 + re-run | recorded + re-verified |
| effective allow-scripts | 10 packages exactly; `--location=user` same | re-verified |
| `ignore-scripts=false`; `dangerously-allow-all-scripts=false`; `strict-allow-scripts=false`; `allow-scripts-pin=true`; `foreground-scripts=false` | confirmed | re-verified + shipped defaults |
| `.npmrc` keys | `registry`,`ignore-scripts`,`allow-scripts`; no `_authToken`/`_auth`/`_password`; no global `etc\npmrc`; no project `.npmrc` in repo | re-verified presence-only |
| user `.npmrc` perms | owner `BUILTIN\Administrators`; SYSTEM+Administrators+`<user>` FullControl inherited; **not user-only** | re-verified `Get-Acl`/`icacls` |
| backup | `C:\Users\USERNAME\.npmrc.backup-20261203-214418` `Test-Path` **True**; ~21:44:18 recorded; keys `registry`,`ignore-scripts`,`allow-scripts`; no credential; same ACL pattern; smaller size than current | recorded + re-verified |
| backup NOT created by this task | no file created/modified by documentation pass | yes |
| `NPM_TOKEN`/`NODE_AUTH_TOKEN` | not set | re-verified presence-only |
| credential scan | no `_authToken` in user `.npmrc`/backup/global `etc`; 28 profile `.npmrc` no credential; global node_modules scan: only **code identifiers / library code / docs** (`registry-auth-token`, `pbkdf2`, `secret-redaction`, bundled nginx JS, `pm2` types, `_authToken` string refs); **no `.npmrc` credential file**; naive match **not** a leaked secret | re-verified presence-only; **not a full secret scan** |
| npm v12 blocked semantics | source + shipped docs + live docs + changelog + RFC#868 | independently verified |
| `npm audit -g` | `EAUDITGLOBAL`, exit1 | re-verified |
| `npm audit` global root | `ENOLOCK`, exit1 | re-verified |
| `npm audit signatures -g` | `EAUDITGLOBAL`, exit1 | re-verified |
| `npm audit signatures` | scratch `@opencode/cli@2.4.4` +2 platform pkgs `--ignore-scripts`: **3 verified registry signatures + 3 verified attestations**, exit0; scratch only; **global unsupported** | re-verified |
| `npm sbom -g` | `EUSAGE` w/o `--sbom-format`; `ESBOMPROBLEMS invalid react@19.2.8`; **not claimed working** | re-verified |
| **OSV scan** | `querybatch` over global tree; **2378 unique name@version; 22 vulnerable package/version entries, 68 unique advisory IDs, 93 package-advisory matches; 1 CRITICAL, 31 HIGH, 28 MODERATE, 8 LOW; none withdrawn; no fix applied** | re-verified read-only; **not `npm audit`** |
| install-script scan | 4960 `package.json`; **376** with `preinstall/install/postinstall/prepare` or synthetic `node-gyp`; 375 declared +1 implicit(`unix-dgram`); top-level 7 npm-install + `@aruninf prepare(non-run)` + `@qwen-code/audio-capture(install)` + `esbuild` + `unix-dgram(implicit)` + protobufjs... | re-verified read-only; **initial incident audit = top-level only; limitation noted** |
| `@qwen-code/audio-capture` | `@qwen-code/audio-capture@0.29.3` nested under `@qwen-code/qwen-code@0.29.3`, `install node install.js`, N-API `prebuildify`, prebuilt, allowlisted; historical UniGetUI failure | re-verified |
| `protobufjs` | `@7.6.6` x4 nested, `postinstall node scripts/postinstall` version-scheme warn; **not** OSV; latest `8.8.1`; no forced upgrade; allowlisted; recorded `npm notice run ... postinstall` | re-verified + recorded |
| Pi | `@earendil-works/pi-coding-agent@1.8.0`; `@earendil-works/pi-agent-core@1.8.0`; `@earendil-works/pi-ai@1.8.0`; `@google/genai@3.6.1`; `protobufjs@7.6.6`; `pi --version`1.8.0; **`pi-mcp-extension@1.16.8` + nested `@earendil-works/*@1.7.0`**; added12/removed1/changed118 recorded; not re-run; no dedup | re-verified current + recorded |
| Netlify | `netlify-cli@27.22.1`; `netlify --version`; own postinstall; `esbuild@0.28.1` allowed; `unix-dgram@2.0.7` blocked; `esbuild@0.28.2` other; `@netlify/build@37.10.1`; `hot-shots@11.4.0` optional `unix-dgram 2.x`; `unix-dgram` no `os`, synthetic `node-gyp`, `win_dummy.cc`, no `.node`, `binding.gyp`, **`inert` not flagged**; `@emoji-mart/react`... | re-verified current + recorded; **deployment NOT tested** |
| invalid react | `npm ls -g --all --json` **`invalid: react@19.2.8 C:\Users\USERNAME\AppData\Roaming\npm\node_modules\omniroute\node_modules\react`**; `@emoji-mart/react@1.1.1` peer `react ^16.8 \|\| ^17 \|\| ^18` under `@lobehub/ui@5.64.4 <- @lobehub/icons@5.23.1 <- omniroute@3.8.54`; `npm ls` exit0; `npm sbom` `ESBOMPROBLEMS`; **not fixed; not assumed vulnerability; not one of historical UniGetUI items** | re-verified |
| openclaw shadow | `Get-Command openclaw -All`: `C:\Users\USERNAME\AppData\Local\Microsoft\WindowsApps\openclaw.exe` **first** (`OpenClaw 2026.11.9`); npm-global `openclaw@2026.12.1` wrapper second; `openclaw --version` => `OpenClaw 2026.11.9 (0032b1d)`; npm wrapper => `OpenClaw 2026.12.1 (6a27c35)`; `npm ls -g openclaw` `2026.12.1`; **not changed** | re-verified |
| `@aruninf/...@0.9.20` | `prepare npm run build:cli`, not run for registry, not flagged; not in allowlist; not blocked | re-verified |
| `@kilocode/cli`,`@moonshot-ai/kimi-code`,`9router`,`omniroute`,`openclaw`,`netlify-cli` scripts | declared install scripts; allowlisted; current versions | re-verified scan |
| PM2 | `pm2 list`: 9router online / hermes-agent online / omniroute online; `pm2 -v`7.1.3; package 7.1.3; **in-memory 7.1.2**; PM2 suggests `pm2 update`; **NOT run**; services untouched | re-verified + recorded |
| service preservation | OpenCode Orchestrator, Agents HQ, provider configs, API credentials, MCP, CLI sessions, **outstanding Agents HQ Test 3 checkpoint (2026-11-24)** preserved; nothing restarted/stopped | recorded; read-only pass |
| `.npm-extension` | npm v12 root `.npm-extension.mjs/.cjs`; `ignore-scripts` implies `ignore-extension`; **not present/used**; noted | shipped docs |
| UniGetUI | 2026.3.6; front end; npm via `npm.cmd` + Windows PowerShell; caution; elevation settings; not affiliated; **fake `wingetui.com`/`unigetui.com` warning**; **`--allow-scripts` handling not independently verified**; **future UniGetUI compatibility not fully verified** | local + upstream docs; incident |
| git/repo (doc) | separate; Section on repository security | n/a |

### Non-destructive verification principles applied

Read-only re-checks first; scratch only in `C:\Users\USERNAME\AppData\Local\Temp\opencode`; `--ignore-scripts` for scratch; no registry `fix`; no global mutation; no `pm2` mutation; no `npm rebuild`; no `npm audit fix`; no deployments; no paid API calls; no sensitive data transmitted (package names + versions only to OSV; nothing secret); **presence-only** secret checks; no force pushes / destructive git; no commit; no allowlist change.

---

## 9. Security assessment

**Scope & method.** Non-destructive review of npm v12.2.3 install-script policy; publisher/repository legitimacy; integrity/provenance; supply-chain exposure; dependency + transitive vulnerabilities; native binary/build-script risks; impersonation/typosquatting; npm config file permissions/ownership; elevated UniGetUI; persistent allowlists; unapproved scripts; credential hygiene; backup permissions; logs/config/git exposure; **Brunei PDPO**. Findings classified **Severity / Confidence / Evidence / Impact / Remediation**; **Confirmed** vs **Theoretical**. Authoritative sources Section 12. **Not a penetration test; not legal advice; not a guarantee of non-maliciousness.** Confirmed-vulnerability data = read-only OSV (`api.osv.dev`) + npm signatures; **no global `npm audit`.**

### 9.1 npm lifecycle-script authorisation policy (core)

* **Confirmed.** npm v12 blocks dependency install scripts by default; `allowScripts`/`allow-scripts`; exit-0 + warning; `EGLOBAL`; precedence; **trusted identity**; **not exported to child env**; `inert`/`inBundle`/orphan exemptions; **synthetic `node-gyp`**; `prepare` registry exclusion; `--strict-allow-scripts`; `--dangerously-allow-all-scripts`; `ignore-scripts`. (Section 4.)
* **Residual risk (theoretical->reduced, not eliminated):** allowlisted package *future versions* (bare name) still run code as the installing user; npm v12 reduces but **does not sandbox** scripts; blocked != safe; **`dangerously-allow-all-scripts` would re-expose**; **`--allow-scripts` not persisted but `.npmrc` persisted**; UniGetUI exit-code interpretation can mask blocked scripts; **`npm install` exit 0 != functional CLI**. 

### 9.2 Package publisher & repository legitimacy; impersonation / typosquatting

* **Confirmed for `@opencode/cli@2.4.4`.** Scoped `@opencode/cli`; `name` matches registry; repo `git+https://github.com/anomalyco/opencode.git`; `homepage`; `MIT`; `dist.tarball` registry; **`dist.integrity` sha512 match**; **registry ECDSA signature** (`keyid SHA256:DhQ8wR5APBvFHLF/+Tc+AYvPOdTpcIDqOhxsBHRwC7U`); **SLSA v1 provenance attestation** `https://registry.npmjs.org/-/npm/v1/attestations/@opencode%2fcli@2.4.4`; `@opencode/cli-windows-x64` optional dep pinned `2.4.4`; postinstall read (Section 4); scratch `npm audit signatures` verified. 
* **Applies generally:** verify `npm view` `repository`/`homepage`/`license`/`maintainers`, npm page, upstream GitHub, release provenance, `npm owner ls`, **scoped vs unscoped**, `npm audit signatures`, `npm ping`; **UniGetUI itself warns packages are third-party & review publishers**; **UniGetUI official site `https://devolutions.net/unigetui/`, repo `https://github.com/Devolutions/UniGetUI`, and warns `wingetui.com`/`unigetui.com` are fake**. 
* **Typosquatting / impersonation risk (theoretical here):** no confirmed typosquat in inventory; **but** no full sock-puppet analysis; **`openclaw` PATH-shadowing by WindowsApps `openclaw.exe` is a confirmed *PATH* shadow**, not necessarily malware; `openclaw@2026.12.1` (npm) vs `2026.11.9` (WindowsApps) discrepancy must be resolved by operator; `allowScripts` matching uses **trusted name not tarball name**; aliases/bundled/tarball-name forgery mitigated in npm source. 
* **Provenance != non-malicious** (npm docs). **Confirmed advisory != exploitable.** 

### 9.3 Package integrity & provenance

* `dist.integrity` sha512 (SSRI) verified; registry signature verification `npm audit signatures`; `/-/npm/v1/keys`; **sigstore** short-lived OIDC certs + **immutable transparency log**; **two attestations** (provenance + publish); **SLSA v1**; provenance requirements; **trusted publishing OIDC** (`npm trust`, no long-lived token in CI); `provenance=true` / `--provenance`; `NPM_CONFIG_PROVENANCE`; **`npm stage`**; registry signature scheme `ecdsa-sha2-nistp256`. `@opencode/cli` provenance verified. **npm `tar` integrity**; `EBUSY` separate. **Lockfile**: `package-lock.json`/`pnpm-lock`/global has no global lockfile; `omit-lockfile-registry-resolved` -> unverifiable version allow->refused/deny->blocked; `resolved` trusted. **npm v12 `allow-git`/`allow-remote` default `none`.** 
* Confirmed provenance != no malicious code; transparency log != review. 

### 9.4 Supply-chain attack exposure

* **What npm v12 mitigates:** default-deny scripts reduces arbitrary code at install; trusted identity; `allow-git`/`allow-remote` `none`; unknown-config strictness; `min-release-age` (`min-release-age-exclude`); `npm patch`; `npm stage`. 
* **Residual (confirmed relevant; theoretical impact not asserted):** allowlisted package still runs arbitrary JS/shell/native with **user privileges** (or **admin if UniGetUI elevated**); transitive packages inside an allowlisted top-level **do NOT automatically inherit trust** but **non-allowlisted transitive scripts are separately blocked** while **allowlisted top-level may depend on blocked transitive** (we saw Netlify `esbuild`/`unix-dgram`, Pi `protobufjs`, `@qwen-code/audio-capture`, `esbuild@0.28.2`); **`protobufjs`/`esbuild`/`@qwen-code/audio-capture`/`unix-dgram`** are exactly supply-chain-sensitive; **native builds** need toolchain + network (`node-gyp`, `prebuildify`, `@mapbox/node-pre-gyp`, `node-pre-gyp`, `bindings`, `@esbuild/*`, `@opencode/cli-*`, `@qwen-code/audio-capture` prebuilt, `@kilocode/cli-*`, `unix-dgram`) fetching binaries at install; **postinstall downloads** (`esbuild install.js`, `@opencode/cli` recursive `npm install --ignore-scripts`, `protobufjs` warn-only, `@qwen-code/audio-capture` `node install.js`, `hot-shots`, `9router`, `omniroute`, `openclaw`, `netlify-cli`); **PM2 `EBUSY` history**; **Windows PATH shadowing**; **UniGetUI third-party + elevation**; **persistent allowlist + no pinning**; **`npm audit` cannot scan globals**. 
* **OSV confirmed transitive vulnerabilities** Section 9.5 (not proof of exploitation; no fix applied). 
* **`@aruninf` `prepare`, `omniroute prepare`** non-run. **`inert` optional** not flagged. 

### 9.5 Dependency & transitive vulnerability findings (CONFIRMED advisory vs installed version; exploitability NOT verified)

**Method note (honesty).** `npm audit -g` **unsupported** (`EAUDITGLOBAL`); `npm audit` needs project lockfile; **no successful global `npm audit` reported.** This used read-only **OSV `querybatch`** over `npm ls -g --all --json`. **Installed version matches OSV affected range = confirmed advisory; reachability/exploitation in this specific app context not independently verified; severity = advisory-published; no remediation applied.** 

**Summary (read-only OSV querybatch, 2026-12-03):** 2378 unique `name@version` pairs scanned from `npm ls -g --all --json`; 4960 `package.json` files on disk; **22 vulnerable package/version entries, 68 unique advisory IDs, 93 package-advisory matches; 1 CRITICAL, 31 HIGH, 28 MODERATE, 8 LOW; none withdrawn** (severity by OSV `database_specific.severity` / advisory CVSS). Same GHSA can appear under multiple installed versions (e.g. `tar`, `minimatch`, `glob`, `ws`) — counted once in unique IDs, once per affected installed package/version in package-advisory matches. Top-level globals not in OSV results may still have vulnerable transitives not matched by this scan; absence != safe.

| Sev (OSV `database_specific.severity`) | Package@version | Package-advisory matches | Example advisories (GHSA) | Fixed (upstream; NOT applied) | Installed under top-level global(s) (observed) |
| --- | --- | ---: | --- | --- | --- |
| **CRITICAL** | `cross-spawn@7.0.6` | 1 | `GHSA-ghv9-86vm-4v8m` | `6.0.7`,`7.1.0` | `@aruninf/infinity-token-tracker`, `omniroute`, `pi-mcp-extension` |
| HIGH (19) / MODERATE (1) | `tar@7.5.22` | 20 | `GHSA-25mm-r35j-6hgm`,`GHSA-3wwj-8j6r-q339`,`GHSA-4pf9-5fpx-xmr6`,... | `8.0.0`,`8.0.2` | **`npm@12.2.3`**, `openclaw` (nested `npm`) |
| HIGH (18) / MODERATE (1) | `tar@7.5.24` | 19 | `GHSA-25mm-r35j-6hgm`,... | `8.0.0`,`8.0.2` | `netlify-cli` |
| HIGH (5) / MODERATE (3) | `adm-zip@0.5.18` | 8 | `GHSA-7q85-xj36-vmfc`,`GHSA-8238-w5pm-2374`,... | `0.6.1`,`0.6.0`,... | `vibe-cli` |
| MODERATE (2) / LOW (6) | `dompurify@3.4.8` | 8 | `GHSA-55q2-fjhq-7xh7`,`GHSA-6688-9rhm-gjv2`,... | `3.4.13`,`3.4.16`,`3.4.11`,`3.4.17`,`3.4.9`,`3.4.12` | `omniroute` |
| MODERATE (7) | `next@16.4.2` | 7 | `GHSA-7qx7-33qx-rqx2`,`GHSA-f3mh-rxg3-f5g2`,... | `15.5.29`,`16.4.5` | `omniroute` |
| MODERATE (4) / LOW (1) | `hono@4.13.13` | 5 | `GHSA-3gg2-335m-rxc6`,`GHSA-46wx-v44x-9hh2`,... | `4.13.16` | `@aruninf/infinity-token-tracker` |
| HIGH (3) / MODERATE (2) | `undici@6.29.0` | 5 | `GHSA-2m5v-pch6-74hx`,`GHSA-4qv8-2p9j-2685`,... | `6.29.1`,`7.30.1`,`8.12.2` | `openclaw` (nested `npm`) |
| HIGH (1 each) | `ws@8.21.0/8.21.3/8.22.0` | 1 ea | `GHSA-37g9-w4hg-h9qr` | `5.2.8`,`6.2.7`,`7.5.14`,`8.23.0` | `pm2`, `vibe-cli` (`8.21.0`); `free-coding-models` (`8.21.3`); `@aruninf/infinity-token-tracker`, `openclaw` (`8.22.0`) |
| MODERATE (2) | `minimatch@10.2.5` | 2 | `GHSA-c859-jr93-m5j4`,`GHSA-g3hv-75wg-m249` | `11.0.8`,`11.0.1` | **`npm@12.2.3`**, `openclaw` (nested `npm`) |
| MODERATE (2) | `minimatch@10.2.6` | 2 | `GHSA-c859-jr93-m5j4`,`GHSA-g3hv-75wg-m249` | `11.0.8`,`11.0.1` | `netlify-cli`, `openclaw` |
| MODERATE (2) / HIGH (1) | `minimatch@11.0.3` | 3 | `GHSA-c859-jr93-m5j4`,`GHSA-cf2h-pxjq-68xw`,`GHSA-hqmv-qgp3-jx75` | `11.0.8`,`11.0.7` | `pi-mcp-extension` |
| MODERATE (2) | `glob@13.0.6` | 2 | `GHSA-3g3m-2fjr-6pw4`,`GHSA-qxr8-q827-836c` | `13.0.7`,`14.0.2`,`14.0.6` | **`npm@12.2.3`**, `openclaw` (nested `npm`) |
| MODERATE (1) | `glob@13.0.7` | 1 | `GHSA-qxr8-q827-836c` | `14.0.6` | `netlify-cli` |
| MODERATE (2) | `@hono/node-server@2.1.5` | 2 | `GHSA-jpvv-r467-5p4w`,`GHSA-qv5m-9pm6-hqp3` | `1.19.18`,`2.1.6` | `@aruninf/infinity-token-tracker` |
| MODERATE (1) | `ip-address@10.7.2` | 1 | `GHSA-rxp7-6hxx-x8q5` | `10.7.4` | `openclaw` (nested `npm`) |
| LOW (1) | `katex@0.16.47` | 1 | `GHSA-238p-pmpm-9mq7` | `0.18.2` | `omniroute` |
| HIGH (1) | `follow-redirects@1.16.1` | 1 | `GHSA-mrwp-f3q8-3g9p` | `1.16.2` | `vibe-cli` |
| MODERATE (1) | `@stablelib/ed25519@1.0.3` | 1 | `GHSA-x3ff-w252-2g7j` | (none listed; `last_affected 2.0.2` per OSV) | `@earendil-works/pi-coding-agent` |
| HIGH (1) | `zod@3.25.76` | 1 | `GHSA-mrhx-c7xc-m3w5` | `4.6.6` | `@aruninf/infinity-token-tracker` |

(Full 68 unique GHSA IDs captured in `C:\Users\USERNAME\AppData\Local\Temp\opencode\osv-details.json` during the 2026-12-03 read-only OSV pass; not duplicated here; regenerate read-only per Section 7.2. **Package-advisory matches = 93** because the same GHSA can affect multiple installed package/version entries: `tar@7.5.22` and `tar@7.5.24` share 19 IDs; `ws@8.21.0/8.21.3/8.22.0` share `GHSA-37g9-w4hg-h9qr`; `minimatch@10.2.5/10.2.6` share 2 IDs and `minimatch@11.0.3` adds `GHSA-cf2h-pxjq-68xw`; `glob@13.0.6/13.0.7` share `GHSA-qxr8-q827-836c`. **Not duplicates/false positives** - each is a confirmed installed-version match for that package/version. `tar`/`minimatch`/`glob`/`cross-spawn`/`undici` **inside npm itself** are advisories on installed versions; **npm@12.2.3 is not claimed exploitable by this scan; no npm downgrade applied**; npm v12.2.3 changelog pins `tar@7.5.22`. `openclaw`'s nested `npm/node_modules/tar@7.5.22` is a separate installed copy. **`protobufjs`, `esbuild`, `@qwen-code/audio-capture`, `unix-dgram`, `@earendil-works/*` top-level, `@google/genai`, `@opencode/cli`, `netlify-cli` top-level, `pm2` top-level, `@genspark/cli`, `better-sqlite3`, `sql.js`, `typescript`, `serve`, `9router`, `omniroute` top-level, `openclaw` top-level, `@kilocode/cli`, `@moonshot-ai/kimi-code`, `pi-mcp-extension` top-level, `@twigpine/openclaude`, `@qwen-code/qwen-code`, `free-coding-models` top-level, `vibe-cli` top-level, `pm2-windows-startup`, `@aruninf/infinity-token-tracker` top-level** were **not** among the 22 vulnerable package/version entries; absence != safe; transitive advisories may exist under different versions/names not matched by this query.) 

### Finding classification scheme

| Field | Meaning |
| --- | --- |
| Severity | CRITICAL/HIGH/MODERATE/LOW from advisory (OSV `database_specific.severity`); for non-OSV findings: risk rating |
| Confidence | Confirmed (observed on disk/source/docs + OSV) / High / Medium / Low / Theoretical |
| Evidence | command output, source file, shipped doc, changelog, OSV ID, incident record; nothing fabricated |
| Impact | effect on this rig, CLI integrity, PM2 services, secrets, repo publication, PDPO |
| Remediation | proposed; **not applied**; no auto-fix; no version force; **owner approval**; deferrals listed Section 10 |

### Non-OSV findings

| # | Finding | Severity | Confidence | Evidence | Impact | Remediation |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | **Blocked scripts != failed install** misread by tooling/operator | Medium | Confirmed | npm exit0 + `install-scripts` warn; UniGetUI caution | operator may think broken / or retry / or disable protection | verify CLI separately; document; `--strict-allow-scripts` if you want hard failure |
| S2 | **Persistent allowlist + bare names = any future version** | **High** | Confirmed (mechanism) / Theoretical (abuse) | `script-allowed.js`; `.npmrc`; incident | a future compromised/new version of 10 pkgs runs code (or native build) automatically on next `npm install -g`/UniGetUI update; **npm v12 reduces but does not sandbox** | **pin `name@x.y.z` / `name@a \|\| b`**; deny; review; `--strict-allow-scripts`; `ignore-scripts`; least privilege; don't enable `dangerously-allow-all-scripts`; **no change applied** |
| S3 | **Transitive install scripts separately gated; allowlisted top-level can pull blocked transitive** | Medium | Confirmed | Netlify `esbuild`+`unix-dgram`; Pi `protobufjs`; `@qwen-code/audio-capture`; `esbuild@0.28.2` | blocked native step may leave package half-functional though top-level allowed | review transitive; allowlist only what needs it; don't blanket; verify functionality |
| S4 | **Synthetic `node-gyp rebuild` (binding.gyp)** + native toolchain + no sandbox; `gypfile`/`os`/`cpu`; `inert` optional | **High** (theoretical abuse) / Confirmed mechanism | `install-scripts.js`; `unix-dgram` `win_dummy`; `@qwen-code/audio-capture` `prebuildify`; `esbuild` binary | native code exec at install; toolchain; blocked => no `.node`; optional `inert` not flagged; `unix-dgram` no `os` | don't authorise native unless needed; verify; `--ignore-scripts`; no toolchain on rig needed since blocked |
| S5 | **`unix-dgram` optional + Windows-irrelevant but NOT inert because no `os`** + blocked native script | Low | Confirmed | `hot-shots` optional; `win_dummy.cc`; no `os`; blocked; `unix-dgram` blocked; Netlify works | none functional observed; intentional; **not** "must allowlist" | leave blocked; not authorise to silence; no change |
| S5a | **Residual npm staging/temp dir `C:\Users\USERNAME\AppData\Roaming\npm\node_modules\.opencode-ai-BJmoLr0a`** (only dot-dir at `node_modules` root; contains `node_modules/opencode-windows-x64` + `opencode-windows-x64-baseline` `bin/opencode.exe`; unscoped `opencode-windows-x64`, distinct from `@opencode/cli-windows-x64`) | Low | Confirmed present; **not confirmed malicious**; not a top-level package; not listed by `npm ls`; **not removed** | re-verified `Get-ChildItem -Force`; `_password`/`_authToken` string inside `.exe` is binary content, not a credential; npm `@opencode/cli` uses `@opencode/cli-*`; `@opencode/cli` recursive install uses `os.tmpdir`, not here | `npm ls`/`npm outdated` unaffected; potential leftover staging; disk; version confusion; **not verified origin** | inspect; **do NOT auto-delete** (no mutation; not proven safe); `npm ls -g`; reinstall `@opencode/cli` cleanly on approval; review `@opencode` self-update vs npm; **no change applied** |
| S6 | **`invalid: react@19.2.8` transitive** (`@emoji-mart/react` peer `^16.8\|\|^17\|\|^18` under omniroute) | **Medium** | Confirmed (tree invalid; not confirmed vulnerable; `npm ls` exit0; `npm sbom` `ESBOMPROBLEMS`) | `npm ls -g --all --json` `problems`; `@emoji-mart/react@1.1.1`; `@lobehub/ui@5.64.4` | omniroute UI/`@emoji-mart` may misbehave; `npm sbom` fails; **not fixed**; **not assumed malware**; not one of historical UniGetUI items | deferred; omniroute/`@lobehub` upstream; **no forced dedup/version change**; `npm ls` before relying; **no change applied** |
| S7 | **`openclaw` PATH-shadowing** (WindowsApps `openclaw.exe` 2026.11.9 before npm-global `openclaw@2026.12.1`) | Medium | Confirmed | `Get-Command -All`; `--version` outputs; `npm ls -g` | CLI version confusion; not verified malicious; npm `allowScripts` `openclaw` applies to npm-global package, not the shadowing `.exe` | operator review; `Get-Command -All`; **no PATH change applied**; prefer explicit path; `npm config set` doesn't affect shadowing |
| S8 | **npm config file permissions/ownership** `.npmrc` + backup inherited SYSTEM/Administrators/`<user>` FullControl; owner Administrators; global `etc\npmrc` absent; no credential key | Low->Medium | Confirmed | `Get-Acl`/`icacls`; presence-only scan; no `_authToken` | any admin/SYSTEM can read/modify allowlist & any future tokens; inherited ACLs; backup equally exposed; not user-only | harden ACL (user-only read/write; protect backup; exclude backups from sync/repo); keep no tokens in `.npmrc`; `npm config set` careful; `Get-Acl` re-check; **no change applied** |
| S9 | **Backup `.npmrc.backup-20261203-214418`** exists; no credential key; same ACLs; recorded 21:44:18; ~88 bytes vs current; **could restore allowlist**; **not committed** | Low->Medium | Confirmed | `Test-Path` True; keys-only; ACL | restoring backup restores older allowlist; backup itself not a secret currently; still treat as sensitive; **not created/modified by this task** | protect backup perms; verify before restore; rollback Section 7.4; **not committed**; no `_authToken` |
| S10 | **Credential exposure in logs / config / git history / UniGetUI logs / PM2 dump / npm cache** | **High if real secret present; here unconfirmed** | No `_authToken`/`_password`/`_auth` **credential value or `.npmrc` credential file** in `.npmrc`/backup/`etc`/global `node_modules`; `_authToken`/`_password` appear as **code identifiers, npm-shipped docs, `omniroute/.env.example` + `dist/.env.example` example key names with `CHANGEME`/empty values (0 candidate real-value lines; not a live `.env`; not a `.npmrc`; values not printed)**, `registry-auth-token`, `pbkdf2`, `secret-redaction`, `@pnpm/npm-conf`, nested `openclaw`-shipped `npm`, bundled JS, binaries; `NPM_TOKEN`/`NODE_AUTH_TOKEN` unset; repo `audit-exposure`/`check:docs`/`secret-scan`; **naive string matches are NOT secrets**; UniGetUI keeps operation logs + can show output (review; **not reproduced**); `npm config list`/`npm config get` on secret keys **not** run; `npm login` not run; PM2 dump **not** printed; `pm2 jlist` (env!) **not** used | risk of committing/logging secrets; tokens are long-lived; PDPO breach risk | keep secrets in CI secret store / `NPM_TOKEN` env (not `.npmrc`); `npm token` least privilege; `npm login` interactive; **don't** `npm config get //registry...:_authToken`; `2FA`; `audit-exposure.sh staged/range/tree`; `check:docs`; **no raw `.npmrc`/backups committed**; redact; `.gitignore` backups; **not printed**; **no secret found in this pass** (not proof of absence) |
| S11 | **Elevated UniGetUI** (Administrator / elevated) + npm lifecycle scripts | **High** (theoretical abuse; reduces to mechanism confirmed) | UniGetUI `Administrator rights` + `Prohibit any kind of elevation` + dangerous settings; npm scripts run as installing user; npm v12 blocked-by-default reduces exposure; Windows UAC; UniGetUI itself in `C:\Program Files\UniGetUI` | a malicious/tampered package + allowed script + elevated UniGetUI = **admin code execution**; writes to `C:\Program Files`, system dirs, other services; `EBUSY`; credential access; **`dangerously-allow-all-scripts` + elevation` = worst** | **run UniGetUI non-elevated**; per-op elevation only; `Prohibit any kind of elevation`; `dangerously-allow-all-scripts=false`; narrow allowlist; don't allow changing package-manager executables; review publisher; `npm audit signatures`; OSV; no `EBUSY`-class update of running services; **nothing applied; not verified elevated here** |
| S12 | **`npm audit` cannot audit globals** + no global lockfile | **High** (false assurance risk) | `EAUDITGLOBAL`; `ENOLOCK`; `ESBOMPROBLEMS`; source `audit.js`/`sbom`; docs | operator may falsely report "global audit passed"; **we did NOT** | use project `npm audit`; **scratch + lockfile `npm audit signatures`**; **OSV scan**; `npm ls -g`; SBOM on valid tree; honest reporting; Section 7.2 |
| S13 | **`prepare` registry exclusion / `inBundle` / `inert` / orphan exemptions** | Low | Confirmed source | `install-scripts.js`; `unreviewed-scripts.js`; `@aruninf`; `unix-dgram` inert; `inBundle` | not blocked because not run; **still audit**; bundled can't allowlist; bundled parents must forward scripts | understand; verify; no change |
| S14 | **`protobufjs` `postinstall` + `node scripts/postinstall`; not malicious; not in OSV; allowlisted; `8.8.1` not applied** | Low | Confirmed | protobufjs source; recorded `npm notice`; `npm view version`; OSV | version-scheme warning possible; `protobufjs` 7.x kept; **no forced major** | keep 7.6.6; no force; OSV re-check |
| S15 | **npm itself ships vulnerable-version transitive (`tar`,`minimatch`,`glob`,`cross-spawn`,`undici`...)** | **High (advisory on installed version); exploitability in npm unverified** | OSV on `npm@12.2.3`; npm changelog `tar@7.5.22`; not asserted exploitable | any npm operation; admin running npm | track npm releases; upgrade npm on owner approval; **not auto**; **not claimed exploitable**; no global audit |
| S16 | **`@opencode/cli` `postinstall.mjs` runs recursive `npm install --ignore-scripts`, spawns PowerShell (AVX2), copies/chmod native binary, downloads platform pkg** | Medium (mechanism confirmed; trust in package assumed) | read `postinstall.mjs`; repo/provenance/sig; `@opencode/cli-*@2.4.4`; `verifyBinary` | supply-chain surface; temp dir; `npm_execpath`; `--force` case; **requires allowlisting** | read script; prefer pinned; provenance; **`--ignore-scripts` reduces**; `@opencode/cli` allowlisted; verify binary; **`ignore-scripts=false`+narrow allowlist not blanket** |
| S17 | **`esbuild` postinstall downloads/verifies platform binary; `@esbuild/*`; `ESBUILD_BINARY_PATH`; bare-name allowlisted; `0.28.1`+`0.28.2`; recorded Netlify `esbuild@0.28.1`** | Medium | `esbuild` `postinstall node install.js`; recorded; `npm ls -g esbuild --all`; allowlisted `esbuild`; not in OSV | code exec + network at install; any version allowed (bare name); multiple versions | pin `esbuild@x.y.z`; review; `--ignore-scripts` for CI where binary pre-shipped; verify; **not applied** |
| S18 | **PM2 `7.1.3` vs in-memory `7.1.2` + `pm2 update` advisory + `EBUSY` history + services online** | Medium (deferred) | `pm2 list`; `pm2 -v`; PM2 advisory text; 2026-10-21/2026-11-23 runbooks; services online; not restarted | daemon running old code; `pm2 update` is disruptive; services protected | **deferred; NOT run**; owner approval; `pm2 update` + `pm2 save` + verify; not part of npm issue |
| S19 | **`npm v12` `allow-git`/`allow-remote` `none`, unknown-config `strict`, `npm-shrinkwrap` removed, `npm patch`, `min-release-age`, `.npm-extension`, `npm trust`, `npm stage`** | Info | npm/cli v12.0.0 changelog; shipped docs | supply-chain posture; unexpected behaviour; not a vuln by itself | review; `.npm-extension` absent; no `allow-git/remote` set here; **not changed** |

### Brunei PDPO considerations (informational; **not legal advice**)

Verified authoritative source: **Personal Data Protection Order, 2025**, *Brunei Darussalam Gazette* **No. S 1**, **S 1/2025**, made under **Constitution of Brunei Darussalam Article 83(3)**, **gazetted 8 January 2025**; Attorney General's Chambers `https://www.agc.gov.bn`; official PDF `S-1-2025-E-PERSONAL-DATA-PROTECTION-ORDER-2025.pdf`; long title *"An Order to govern the collection, use and disclosure of personal data by organisations and for matters connected therewith"*; **no amendments / no subsidiary legislation listed** (as published); **section 1(1): commencement on a date appointed by the Minister (with consent of HM the Sultan) by Gazette notification; different dates possible per provision; commencement notification NOT verified in this session**; `www.legislation.gov.bn` / Brunei Law Library not reachable here; **I did not retrieve subsidiary rules.** Incident timezone Asia/Brunei UTC+8.

Applicable considerations for **White Ghost Rig** + **public repo** + **npm/PM2/UniGetUI/AI-CLI environment** (mapped to PDPO structure; **verify operative status + subsidiary rules + thresholds with a Brunei-qualified reviewer**):

* **Scope:** "organisations"; collection/use/disclosure of **personal data**; **not limited to Brunei residents' data explicitly in extracted text** (confirm); public repo publishing personal data = disclosure risk; processing on a rig may involve employees/users/devs. 
* **Personal data** (s.2): information about an identifiable individual. On this rig: `C:\Users\USERNAME\`, machine `WHITE-GHOST-RIG`, `WHITE-GHOST-RIG\<user>`, `C:\Program Files`, `C:\Users\USERNAME\AppData\...`, npm `registry=https://registry.npmjs.org/`, **`_authToken`, `NPM_TOKEN`, `NODE_AUTH_TOKEN`, AI provider keys (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENROUTER_API_KEY`, `NVIDIA_API_KEY`, `GOOGLE_*`, `GEMINI_*`, `AZURE_*`, `AWS_*`, `GITHUB_TOKEN`, `GH_TOKEN`, `TELEGRAM_BOT_TOKEN`, `DISCORD_*`, `SLACK_TOKEN`, `NETLIFY_AUTH_TOKEN`, PM2 `dump.pm2`, UniGetUI logs, OS/provider configs, MCP configs, CLI session data, backups)**, owner `BUILTIN\Administrators`, `WHITE-GHOST-RIG\<user>`, `WHITE-GHOST-RIG`. **This runbook redacts to `C:\Users\USERNAME`, `WHITE-GHOST-RIG`, `<user>`, `<USER>`, placeholders; no raw `.npmrc`/backup; no token values; no email.** 
* **"Sensitive"** (confirmed wording): PDPO uses **"sensitive"** and, in collection limitation (s.15 context), treats data **"too sensitive to the individual to be collected"**; **no separate "sensitive personal data" category name was found in extracted text**; official list of sensitive data (if any) is in **subsidiary rules not retrieved**; treat **npm/AI credentials, keys, session/auth data, infra detail** as **sensitive for protection purposes regardless**. 
* **Part 3 accountability (s.7):** organisation responsible; protect. **Policies/procedures; personal data protection officer?** verify subsidiary. 
* **Part 4 (s.8-17):** **consent** required; valid consent; deemed consent; withdrawal; **notice of purpose**; **limitation of purpose & extent**; don't collect unnecessary; don't repurpose; `npm audit`/OSV **send package names + versions to registries** (we used only non-sensitive names; no personal data); **UniGetUI** sending package lists to package managers; **cloud AI providers** receiving code/data is a transfer/processor question. 
* **Part 5 rights (s.18-20):** access (reasonable time); correction (as soon as practicable); on-behalf. 
* **Part 6 care (s.21-24):** **accuracy**; **protection of personal data** (reasonable security; unauthorised access/collection/use/disclosure/copying/modification prevention; storage in secure circumstances); **retention** (no longer than needed; we preserve CLI sessions + checkpoint; **`.npmrc.backup-...` retention review**); **s.24 transfer outside Brunei Darussalam** -> review (registry `registry.npmjs.org`, OSV, GitHub, UniGetUI updates, AI providers, PM2/UniGetUI telemetry); confirm permitted. 
* **Part 7 breach (s.25-29):** **s.25 "data breach"** = unauthorised access/collection/use/disclosure/copying/modification/disposal **or loss of storage medium** where unauthorised... likely. **s.26 notifiable** if **results in / likely results in significant harm to an affected individual** **OR** **significant scale**; **s.26(2)** prescribed personal-data/class deeming; **s.26(3)** prescribed number; **s.26(4)** **internal-only** unauthorised access... **deemed not notifiable**; **s.27 assess** if reason to believe; **s.28 duty to notify** occurrence of notifiable data breach (to **Authority**; and individuals where significant harm; **prescribed form/time not verified**); **s.29** data processors/public agency. **A leaked npm token / AI key / `.npmrc` / `dump.pm2` / backup committed to public repo could be a data breach; assess; notify per PDPO; rotate credential first; not just remove line.** 
* **Offences (Part 8 s.30-33):** unauthorised disclosure (s.31); improper use (s.32); **unauthorised re-identification of anonymised information** (s.33); "anonymised". 
* **Enforcement (Part 9 s.34-40):** ADR; review; directions; **financial penalties (s.37; amounts in subsidiary not retrieved)**; voluntary undertakings; reconsideration. **Appeals (Part 10).** **Investigation (Part 11 s.43-53).** **s.51 employer liability for employees.** 
* **Authority:** Part 2 establishes **Authority** (Personal Data Protection... "data protection" authority; **official contact on AGC site not relied on; verify**); advisory committees. 
* **This incident itself:** read-only; no personal data exfiltrated; no new personal data processed; no secrets transmitted; **not a PDPO breach on current evidence**; but **`.npmrc`/backup/PM2 dump/logs/public repo** must remain protected; **public repo exposure would trigger assessment.** **No legal conclusion.**

---

## 10. Known limitations / outstanding issues

**Known limitations**

* **Initial incident audit scope:** registry-metadata **top-level only**; **did NOT comprehensively inspect transitive dependencies or implicit native build scripts.** (We later ran a **read-only** full scan; results Section 8; not a guarantee.)
* npm v12 facts verified on **npm v12.2.3 + shipped docs + live docs + upstream changelog + RFC**; **UniGetUI npm backend `--allow-scripts` handling not independently verified**; **UniGetUI caution wording incident-reported**, string not re-found in UniGetUI 2026.3.6 binary/lang files; **future UniGetUI compatibility not fully verified** beyond 2 recorded `@opencode/cli@2.4.4` runs.
* **No raw UniGetUI/npm/PM2 logs** for historical `protobufjs`/`@qwen-code/audio-capture` failures; **not assumed same root cause**.
* `npm audit -g` unsupported; **no successful global `npm audit`**; OSV is **supplementary**; **OSV coverage/quality not perfect**; `fixed` lists informational; `database_specific.severity`; **no exploitability/reachability analysis**; **no fix**; `npm audit` project != global; `npm sbom` global blocked by invalid tree.
* `npm audit signatures` verified in **scratch**; **provenance != non-malicious**; **not a vulnerability scan**; `npm trust`/`npm stage`/`min-release-age` reviewed, **not applied**; trusted-publishing recommendation only.
* **Credential scan is presence-only for known patterns + key names; NOT exhaustive**; no `git` history rewrite; pre-existing repo `audit-exposure` hits (`assigned-secret` x2 existing; `email-address` x4 existing; reviewed not printed) **not introduced by this runbook**; **must verify `check:docs` + `audit-exposure` `staged` before commit**.
* **Mermaid** diagrams: syntax hand-written; **no `mmdc`/mermaid validator in repo; rendered output not machine-validated**; GitHub renders. 
* **Brunei PDPO:** structure + key provisions verified from authoritative gazette PDF; **operative commencement notification + subsidiary rules + exact penalty amounts + prescribed breach form/time + full sensitive-data list not verified; NOT legal advice.** 
* **Node 26 vs site Node 22 pin:** site checks run with available Node; results reported. 
* `npm config get ... --location=user` `allow-scripts`; `.npmrc` keys-only; **not printing secrets**.
* **`@emoji-mart` react invalid + openclaw shadow** not machine-verified as malicious; not fixed. 
* **Native build toolchain** not installed/needed since native scripts blocked; `unix-dgram` no `.node`. 
* `C:\Users\USERNAME` used instead of actual raw profile path; `WHITE-GHOST-RIG\<user>`; `WHITE-GHOST-RIG` retained; machine-specifics redacted for public repo. 

**Outstanding issues (deferred; NOT done)**

1. **PM2 `7.1.3` installed vs `7.1.2` in-memory daemon**; PM2 suggests `pm2 update`. **NOT run.** (pm2 update + restart + `pm2 save` + verify on owner approval.) 
2. **`unix-dgram@2.0.7` intentionally blocked**; optional; Windows-irrelevant; native `node-gyp`; no `.node`. 
3. **`invalid: react@19.2.8`** + `@emoji-mart/react` peer under `omniroute`. **Not fixed; no forced dedup/version align.** 
4. **Residual `.opencode-ai-BJmoLr0a` staging dir** in global `node_modules` (`opencode-windows-x64[/-baseline]` `.exe`); not a package; not removed. 
5. **`openclaw` PATH-shadowing** (WindowsApps 2026.11.9 vs npm 2026.12.1); `openclaw` also ships a nested `openclaw/node_modules/npm`. **Not changed.** 
6. **68 unique OSV advisory IDs across 22 vulnerable package/version entries (93 package-advisory matches), incl. `npm@12.2.3` transitives (`tar@7.5.22`, etc.)**. **Not applied.** Recommendation: review + upgrade on approval; `npm audit` in projects; `npm audit signatures`; pin. 
7. **`protobufjs@7.6.6` vs registry `8.8.1`.** Not upgraded. 
8. **Full Netlify deployment** not tested; **no deployment created.** 
9. **Pi `pi-mcp-extension@1.16.8` nested `@earendil-works/*@1.7.0`** vs top-level `1.8.0`. **Preserved.** 
10. **`.npmrc`/backup ACL hardening**; no token present currently; `omniroute/.env.example` example keys reviewed, no real value. 
11. **Persistent allowlist risk**; recommend version-pinning review; **allowlist unchanged.** 
12. **Agents HQ Test 3 checkpoint (2026-11-24)** outstanding; **Agents HQ integrations**; **OpenCode Orchestrator**; **MCP**; **provider configs**; **API credentials**; **CLI sessions** preserved; **nothing restarted.** 
13. **PM2-managed 9router / hermes-agent / omniroute** verification of *routed traffic / authenticated completion* not performed (read-only status only; not claimed). 
14. **Brunei PDPO operative/subsidiary confirmation** + legal review. 
15. **`npm install-scripts`...EGLOBAL; `npm approve-scripts` project-only** noted; **no global `npm approve-scripts`.** 

---

## 11. If this happens again / troubleshooting checklist

**Shortest diagnostic sequence [RO]:**

```powershell
node --version; npm --version
npm ls -g --depth=0; npm outdated -g --depth=0
npm config get allow-scripts; npm config get ignore-scripts; npm config get dangerously-allow-all-scripts; npm config get strict-allow-scripts
npm ping
# Which package has a script? read its package.json scripts + binding.gyp; check repo + npm view dist.integrity + `npm audit signatures` (scratch) + OSV.
# Is UniGetUI elevated? Check UniGetUI Administrator rights / Prohibit any kind of elevation. Is another process holding the dir? (EBUSY separate.) 
pm2 list
```

**Shortest recovery [CFG/DISRUPTIVE - with approval + backup]:** confirm `ignore-scripts=false`, `dangerously-allow-all-scripts=false`; **backup `.npmrc`**; review package publisher + scripts + integrity + provenance + OSV; `npm install -g <PKG>@<VER> --allow-scripts=<PKG>` (narrow; pin version in `.npmrc` if desired) **or** add `<PKG>` (or `<PKG>@<VER>`) to `allow-scripts` `--location=user`; verify CLI; `npm ls -g`; `npm outdated -g`; `npm audit signatures` (scratch); `pm2 list`. **Do NOT** enable `dangerously-allow-all-scripts`; **do NOT** `npm audit -g`; **do NOT** `npm audit fix` without approval; **do NOT** `pm2 update/restart`; **do NOT** authorise `unix-dgram` to silence; **do NOT** force protobufjs/Pi version; **do NOT** run `npm install-scripts ... -g`; **do NOT** run placeholder allowlists.

**Troubleshooting checklist (future npm-v12 install-script incidents)**

1. [RO] Confirm **node + npm**; npm **v12+**; `ignore-scripts`, `dangerously-allow-all-scripts`, `strict-allow-scripts`, `allow-scripts`, `allow-scripts-pin`, `foreground-scripts`, `allow-git`, `allow-remote`. 
2. [RO] Identify **exact package + version + which lifecycle** (`preinstall`/`install`/`postinstall`/`prepare`/synthetic `node-gyp`); read `package.json.scripts` + `binding.gyp` + `gypfile`; check `os`/`cpu`/`optionalDependencies`; **registry vs git/file/link/bundled**; **transitive vs top-level**. 
3. [RO] **Distinguish** npm exit code vs script ran vs UniGetUI message; read UniGetUI `View {manager} logs`; check `%LOCALAPPDATA%\npm-cache\_logs`; UniGetUI operation logs (review; no secrets). 
4. [RO] **Root cause** = blocked-by-default vs real install failure (`EBUSY`,`ENOENT`,`ENOTEMPTY`,`EACCES`,`EALLOWSCRIPTS`,`EGLOBAL`,`ENOLOCK`,`EAUDITGLOBAL`,`ESTRICTALLOWSCRIPTS`,network,`ESBOMPROBLEMS`,script-itself-failed). **Not all historical failures same cause.** 
5. [RO] **Legitimacy + integrity:** `npm view` repo/license/maintainers; `dist.integrity`; `npm ping`; scoped; **`npm audit signatures`** (project); OSV; **typosquat/PATH-shadow**; `openclaw` example; UniGetUI official site + **fake `wingetui.com`/`unigetui.com`**. 
6. [CFG+DISRUPTIVE] **Repair narrowly** (approval + backup): `npm install -g <PKG>@<VER> --allow-scripts=<PKG>`; or `npm config set allow-scripts=... --location=user`; **version-pin**; deny; `npm rebuild` (allowed) if re-running; **`--foreground-scripts`** for visibility; **`--strict-allow-scripts`** for hard failure; `ignore-scripts` strongest suppression; **NOT** `dangerously-allow-all-scripts`; **NOT** `npm install-scripts -g`. 
7. [RO] **Verify functionality separately**: `npm ls -g`, CLI `--version`, `Get-Command -All`, `npm outdated -g`, **not** deployment/paid; PM2 `pm2 list` (read-only; not restart); `npm sbom` valid tree; **`npm audit` project; NOT `-g`**. 
8. [RO] **Security:** don't leak `_authToken`/`NPM_TOKEN`/AI keys; presence-only; `.npmrc`+backup perms; `audit-exposure` + `check:docs` + `secret-scan` before commit; redact `C:\Users\USERNAME`,`<USER>`; **no raw config/backup committed**; PDPO assess. 
9. [RO] **Service protection:** don't stop/restart PM2; `EBUSY` separate; `pm2 update` deferred; preserve Orchestrator/Agents HQ/MCP/provider/credentials/sessions/checkpoint. 
10. [DOC] **Document** evidence honestly; mark historical/unsafe; no fabricated outputs; **not claim full UniGetUI compatibility**; **not claim global npm audit**; classify findings; rollback; deferred. 

**Lessons learned**

* npm v12 **exit-0 + blocked script** is intentional default-deny, **not** install failure and **not** proof of malware; verify CLI separately; UniGetUI warning maps to that.
* **Retrying doesn't help** when policy blocks; **narrow `allow-scripts`** beats `dangerously-allow-all-scripts`; **persistent allowlist + bare name has future-version risk; version-pin available**.
* **`npm audit -g` isn't a thing**; **scratch `npm audit signatures` + project `npm audit` + OSV + `npm ls -g`**; **no auto-fix**.
* **Synthetic `node-gyp` + native + optional `unix-dgram` + Windows `win_dummy` + `inert`**: don't allowlist to silence; Unix-only feature irrelevant on Windows.
* **`prepare` not run for registry**; **bundled/inert/orphan exempt**; **transitive separately gated**; **trusted identity not tarball name**.
* **Historical UniGetUI `protobufjs`/`@qwen-code/audio-capture` + `EBUSY` + PM2 `7.1.2/7.1.3` are separate issues; don't over-generalise.**
* **Don't force protobufjs `8.8.1`, Pi dedup, `react` dedup, `esbuild` unification, `openclaw` PATH change.**
* **Credential hygiene + PDPO**: no tokens in `.npmrc`/repo/logs; backup perms; assess breach.
* **`@opencode/cli` `postinstall` read + provenance + signatures** before allowlisting; **`unix-dgram` left blocked**; **`esbuild` allowlisted** after review.
* **Documentation safety**: placeholder configs **warned + marked historical/unsafe**; no secrets; `git diff --check` + `check:docs` + `audit-exposure`; **approval before commit/push**; no duplicate docs.

---

## 12. Authoritative references

*(Only sources actually consulted; live `webfetch` used where noted; `websearch`/subagents unavailable this session (HTTP 402); **no fabricated citations**; shipped local docs + upstream raw + live docs verified.)*

**npm v12 / install-scripts / policy (primary)**

* Installed **npm v12.2.3** source + shipped docs, `C:\Users\USERNAME\AppData\Roaming\npm\node_modules\npm`: `lib/commands/{install,ci,rebuild,dedupe,prune,uninstall,link,exec,audit}.js`; `lib/utils/resolve-allow-scripts.js`; `lib/utils/check-allow-scripts.js`; `lib/utils/allow-scripts-cmd.js`; `lib/utils/allow-scripts-writer.js`; `lib/utils/allow-scripts-remediation.js`; `lib/utils/allow-scripts-prune.js`; `lib/utils/strict-allow-scripts-preflight.js`; `lib/commands/{install-scripts,approve-scripts,deny-scripts,rebuild}.js`; `node_modules/@npmcli/arborist/lib/{script-allowed,unreviewed-scripts,install-scripts}.js`; `node_modules/@npmcli/config/lib/parse-allow-scripts-list.js`; `node_modules/@npmcli/config/lib/definitions/definitions.js`; `docs/content/commands/{npm-install-scripts,npm-approve-scripts,npm-deny-scripts,npm-audit,npm-rebuild,npm-sbom}.md`; `docs/content/using-npm/{config,scripts,npmrc,package-json,package-lock-json,npm-extension}.md`; `docs/content/configuring-npm/*`. 
* **npm docs (live):** `https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts`, `.../npm-deny-scripts`, `.../npm-install-scripts`, `.../npm-audit`, `.../npm-rebuild`, `.../npm-sbom`, `https://docs.npmjs.com/cli/v12/using-npm/config`, `https://docs.npmjs.com/generating-provenance-statements`, `https://docs.npmjs.com/verifying-registry-signatures`, `https://docs.npmjs.com/about-registry-signatures`, `https://docs.npmjs.com/trusted-publishers`, `https://docs.npmjs.com/about-audit-reports`, `https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities`, `https://docs.npmjs.com/about-access-tokens`, `https://docs.npmjs.com/requiring-2fa-for-package-publishing-and-settings-modification`. 
* **npm/cli upstream:** `https://github.com/npm/cli`, tag **`v12.2.3`**, `CHANGELOG.md` (12.0.0/12.0.0-pre.*,12.1.0,12.2.0-12.2.3; **#9424/#9480/#9360/#9651/#9629/#9913/#9838/#9469/#9941/#10068**); `https://docs.npmjs.com/cli/v12/using-npm/changelog`. 
* **RFC:** `npm/rfcs#868` (allowScripts; trusted identity; precedence; pin/asymmetric; version `||`; ranges/tags rejection; `EGLOBAL`; `npm approve-scripts`/`npm deny-scripts`; `npm install-scripts prune`; `allow-scripts-pin`; global remediation `npm config set allow-scripts=... --location=user`; `EALLOWSCRIPTS`; `ESTRICTALLOWSCRIPTS`; `--allow-scripts-pending`; `inBundle`; `inert`; `prepare`; `node-gyp`). 
* npm `EAUDITGLOBAL`,`ENOLOCK`,`ESBOMPROBLEMS`,`EGLOBAL`,`EALLOWSCRIPTS`,`ESTRICTALLOWSCRIPTS`,`ENOMATCH` (empirical + source); `npm cache`, `npm ping`, `npm view`, `npm ls`, `npm outdated`, `npm rebuild`, `npm install`, `npm exec`/`npx`, `npm config`. 

**`@opencode/cli` / OpenCode**

* `@opencode/cli@2.4.4` registry packument: `name`,`version`,`repository git+https://github.com/anomalyco/opencode.git`,`homepage`,`license MIT`,`bin opencode/opencode2 -> ./bin/opencode.exe`,`scripts.postinstall node ./postinstall.mjs`,`optionalDependencies @opencode/cli-*@2.4.4`,`dist.tarball https://registry.npmjs.org/@opencode/cli/-/cli-2.4.4.tgz`,**`dist.integrity sha512-WMm4...STw==`**,`dist.signatures`,`dist.attestations provenance https://slsa.dev/provenance/v1`. Installed `postinstall.mjs` read. **`https://github.com/anomalyco/opencode`.** OpenCode CLI `opencode --version` `opencode v2.4.4`. 

**UniGetUI**

* `https://github.com/Devolutions/UniGetUI`, `https://devolutions.net/unigetui/`, `docs/PACKAGE_MANAGERS.md`, `docs/CLI.md`, `docs/IPC.md`, `README`; **2026.3.6**; **`wingetui.com`/`unigetui.com` fake warning**; **official repo + site**; UniGetUI **not affiliated**; third-party packages; review publishers; **Administrator rights**; **`Prohibit any kind of elevation`**; **Administrator rights and other dangerous settings**; changing package-manager executables disabled by default; **operation history + logs**; **npm.cmd + Windows PowerShell on Windows**; UniGetUI itself updater; Devolutions stewardship; security `https://devolutions.net/security/`. 

**Native / npm synthetic build scripts; Netlify / hot-shots / unix-dgram / esbuild / protobufjs / Pi / PM2 / UniGetUI-relevant packages**

* `node-gyp`, `@npmcli/node-gyp`, `binding.gyp`, `gypfile`, `nan`, `bindings`, `node-addon-api`, `prebuildify`, `prebuild-install`, `@mapbox/node-pre-gyp`, `node-pre-gyp`, `prebuildify-cache`. 
* `unix-dgram@2.0.7` (`https://github.com/agoragames/node-unix-dgram`): no explicit install; `binding.gyp` `OS!="win"`->`unix_dgram.cc`, `OS=="win"`->`win_dummy.cc`; `main lib/unix_dgram`; `bindings`; `unsupported()`; AF_UNIX SOCK_DGRAM; optional; `os` null. `hot-shots@11.4.0` (`https://github.com/brightcove/hot-shots`): `optionalDependencies unix-dgram 2.x`; Unix-socket StatsD. `netlify-cli@27.22.1` -> `@netlify/build@37.10.1` -> `hot-shots@11.4.0` -> `unix-dgram@2.0.7`; `@netlify/edge-bundler`/`@netlify/zip-it-and-ship-it` -> `esbuild@0.28.1`. 
* `esbuild@0.28.1`/`0.28.2`: `postinstall node install.js`; `@esbuild/*`; `ESBUILD_BINARY_PATH`. 
* `protobufjs@7.6.6`: `postinstall node scripts/postinstall` version-scheme; registry `8.8.1`; not upgraded. 
* `@qwen-code/audio-capture@0.29.3`: `install node install.js`; N-API `prebuildify`; prebuilt. 
* `@earendil-works/pi-coding-agent@1.8.0`,`@earendil-works/pi-agent-core@1.8.0`,`@earendil-works/pi-ai@1.8.0`,`@google/genai@3.6.1`,`protobufjs@7.6.6`,`pi-mcp-extension@1.16.8` (+nested `@earendil-works/*@1.7.0`,`@modelcontextprotocol/sdk`,`zod`); `@earendil-works` scope. 
* `netlify-cli@27.22.1`, `genspark/cli@1.16.4` (`@genspark/cli`), `@kilocode/cli@7.8.40`, `@moonshot-ai/kimi-code@2.9.0`, `9router@0.5.123`, `omniroute@3.8.54`, `openclaw@2026.12.1`, `pm2@7.1.3`, `@qwen-code/qwen-code@0.29.3`, `@aruninf/infinity-token-tracker@0.9.20`, `@twigpine/openclaude@0.38.0`, `better-sqlite3@13.2.0`, `sql.js@1.17.0`, `typescript@7.0.2`, `serve@14.2.8`, `free-coding-models@0.6.2`, `vibe-cli@0.14.54`, `pm2-windows-startup@1.0.3`, `@aruninf...`. 
* `@emoji-mart/react@1.1.1` (`react ^16.8||^17||^18`); `@lobehub/ui@5.64.4`; `@lobehub/icons@5.23.1`; `react@19.2.8` invalid. 
* **PM2** `https://github.com/Unitech/pm2`; `pm2 list`,`pm2 -v`,`pm2 update`,`pm2 save`,`pm2 restart`,`dump.pm2`; **7.1.3 vs 7.1.2**; **`EBUSY`**; 9router/hermes-agent/omniroute. 

**Vulnerability databases / auditing / provenance / secrets**

* **OSV** `https://osv.dev`, `https://api.osv.dev/v1/querybatch`, `https://api.osv.dev/v1/vulns/<ID>`; `https://osv.dev/list`. 
* **GitHub Advisory Database / Security Advisories:** `https://github.com/advisories`, `https://docs.github.com/en/code-security`; **GHSA**; **CVE**; **CVSS**; **SBOM**; `https://docs.github.com/en/code-security/supply-chain-security`. 
* **npm provenance/sigstore:** `https://docs.npmjs.com/generating-provenance-statements`, sigstore `https://www.sigstore.dev`, transparency log, **SLSA** `https://slsa.dev/provenance/v1`, `registry.npmjs.org/-/npm/v1/keys`, `registry.npmjs.org/-/npm/v1/attestations/...`, **trusted publishing**, `npm audit signatures`, `npm trust`. 
* **Credentials:** `.npmrc`, `_authToken`,`_auth`,`_password`, `NPM_TOKEN`,`NODE_AUTH_TOKEN`, `npm login`,`npm token`, `npm whoami`, 2FA, `npm config get` (non-secret only), AI provider env vars, **git secret scanning**, `git log`, `git grep`, `git filter-repo` (not run), **rotate-first**. 
* This repo: `CONTRIBUTING.md`, `AGENTS.md`, `templates/runbook-template.md`, `site/scripts/check-docs.ts`, `site/src/lib/secret-scan.ts`, `site/src/lib/documentation.ts`, `site/src/lib/status.ts`, `site/src/lib/metadata.ts`, `site/content-policy.yaml`, `scripts/audit-exposure.sh`, `.github/workflows/validate.yml`, `site/...`; **`windows/2026-10-21-omniroute-npm-ebusy-pm2-update-recovery.md`**, **`windows/2026-11-23-9router-ebusy-lessons-beyond-pm2-stop.md`** (separate `EBUSY` + blocked-postinstall context; **not duplicated**). 

**Brunei PDPO (authoritative; informational, not legal advice)**

* **Personal Data Protection Order, 2025**, *Brunei Darussalam Gazette* **No. S 1**, **S 1/2025**, **8 January 2025**, made under **Constitution of Brunei Darussalam Article 83(3)**; `https://www.agc.gov.bn`; `https://www.agc.gov.bn/documents/personal-data-protection-order-2025/`; PDF `https://www.agc.gov.bn/wp-content/uploads/2026/07/S-1-2025-E-PERSONAL-DATA-PROTECTION-ORDER-2025.pdf`; Attorney General's Chambers, Brunei Darussalam; **no amendments/subsidiary listed**; s.1 commencement-by-Gazette (not verified); s.2 interpretation; s.3 application; s.7; s.8-17; s.18-20; s.21-24 (**s.24 transfer outside Brunei**); s.25-29 (**s.25 data breach; s.26 notifiable; s.27 assess; s.28 notify; s.29**); s.30-33; s.34-40; s.41-42; s.43-53; s.48-53 penalties incl. s.49 general, s.51 employer; **Authority**. `https://www.agc.gov.bn/privacypolicy/`. *Commencement notification, subsidiary rules, exact penalties, prescribed breach time/form, sensitive-data list not verified; consult official + qualified Brunei counsel.*

---

## Architecture and troubleshooting diagrams

### npm v12 install + allowScripts + UniGetUI + PM2 architecture

```mermaid
flowchart LR
    U[UniGetUI 2026.3.6] -->|npm.cmd via Windows PowerShell; npm install -g; optional elevation| N[npm v12.2.3]
    N -->|registry HTTPS read-only + integrity + sig + provenance| R[npm registry registry.npmjs.org]
    N --> G[global prefix C:\Users\USERNAME\AppData\Roaming\npm]
    N --> C[(user .npmrc C:\Users\USERNAME\.npmrc)]
    N --> CG[(global etc\npmrc absent)]
    N --> CC[(npm cache %LOCALAPPDATA%\npm-cache + _logs)]
    N -->|extract + link bins C:\Users\USERNAME\AppData\Roaming\npm| W[opencode.ps1/opencode.cmd/opencode ...]
    N -->|default-deny| S{allowScripts policy}
    S -->|allowlisted + !ignore-scripts + !dangerously-allow-all| RUN[run preinstall/install/postinstall; prepare non-registry; synthetic node-gyp; native binary]
    S -->|not covered| BLK[blocked install-scripts warning; exit 0; UniGetUI caution]
    S -->|strict-allow-scripts| HARD[ESTRICTALLOWSCRIPTS hard error]
    S -->|ignore-scripts=true| NONE[nothing runs]
    S -->|dangerously-allow-all-scripts=true| RUNALL[everything runs; unsafe; NOT enabled]
    G -->|@opencode/cli + ...| OC[@opencode/cli@2.4.4 postinstall node ./postinstall.mjs]
    OC -->|copy+verify @opencode/cli os-arch; spawn PowerShell AVX2; recursive npm install --ignore-scripts| NAT[bin/opencode.exe native]
    PM[PM2 7.1.3 daemon 7.1.2 deferred] -->|separate; read-only pm2 list; not restarted| SVC[9router + hermes-agent + omniroute online]
    G -.->|EBUSY separate| PM
    U -.->|front end; not npm; not verifier; elevated risk| N
```

### Decision tree (future incidents)

```mermaid
flowchart TD
    Start[UniGetUI npm global update symptom] --> Q1{npm exit code?}
    Q1 -- nonzero --> Hard[Real npm error; read logs; EBUSY/ENOENT/EACCES/EALLOWSCRIPTS/EGLOBAL/ENOLOCK/EAUDITGLOBAL/ESTRICTALLOWSCRIPTS/ESBOMPROBLEMS; not a blocked-script case]
    Q1 -- 0 --> Q2{install-scripts blocked warning?}
    Q2 -- no --> OK[Check CLI functionality; npm outdated; PM2 list; done]
    Q2 -- yes --> Q3{package actually needs its script for THIS platform?}
    Q3 -- no --> Leave[e.g. unix-dgram on Windows; prepare registry; inert; bundled; leave blocked; document; no blanket]
    Q3 -- yes --> Review[review publisher + script + integrity + provenance + OSV + native toolchain]
    Review --> Choose{authorisation mechanism}
    Choose --> OneOff[npm install -g pkg@ver --allow-scripts=pkg]
    Choose --> Persist[npm config set allow-scripts=pkg or pkg@ver or pkg@v1 or pkg@v2 --location=user; backup .npmrc; preserve keys; NOT package1,package2,package3; NOT dangerously-allow-all-scripts]
    Choose --> Strict[--strict-allow-scripts for hard failure]
    OneOff --> Verify[verify CLI; npm ls -g; npm outdated; npm audit signatures scratch; OSV; pm2 list read-only]
    Persist --> Verify
    Strict --> Verify
    Hard --> Q4{EBUSY?}
    Q4 -- yes --> EBUSY[stop holding process first; separate 2026-10-21 runbook; not this incident; pm2 NOT auto-restarted]
    Q4 -- no --> Hard
```

### Dependency hierarchy (current; recorded + re-verified; NOT to be deduped/aligned)

```mermaid
graph TD
    ROOT[C:\Users\USERNAME\AppData\Roaming\npm\node_modules]
    ROOT --> PI[@earendil-works/pi-coding-agent@1.8.0]
    PI --> CORE[@earendil-works/pi-agent-core@1.8.0]
    CORE --> AI[@earendil-works/pi-ai@1.8.0]
    AI --> GEN[@google/genai@3.6.1]
    GEN --> PB1[protobufjs@7.6.6 postinstall; allowlisted]
    AI --> PB1
    PMCP[pi-mcp-extension@1.16.8] --> MCP[@modelcontextprotocol/sdk + zod]
    PMCP --> PIC[nested @earendil-works/pi-coding-agent@1.7.0]
    PMCP --> PICC[nested @earendil-works/pi-agent-core@1.7.0]
    PMCP --> PAI[nested @earendil-works/pi-ai@1.7.0]
    PI -. separate independent top-level; NOT deduped with PMCP .-> PMCP
    ROOT --> NET[netlify-cli@27.22.1]
    NET --> NB[@netlify/build@37.10.1]
    NB --> HS[hot-shots@11.4.0]
    HS -. optionalDependency 2.x; NOT authorised; Windows-irrelevant .-> UD[unix-dgram@2.0.7 synthetic node-gyp; win_dummy.cc; blocked; inert-like]
    NET --> NEB[@netlify/edge-bundler@16.2.0]
    NEB --> ES1[esbuild@0.28.1 postinstall; allowlisted]
    NET --> NZ[@netlify/zip-it-and-ship-it@16.7.0]
    NZ --> ES1
    NET --> NPOST[netlify-cli postinstall; allowlisted; ran]
    ROOT --> OM[omniroute@3.8.54]
    OM --> TSX[tsx@4.23.15]
    TSX --> ES2[esbuild@0.28.2 NOT incident-listed; bare-name esbuild allows; NOT changed]
    OM --> LH[@lobehub/icons@5.23.1 then @lobehub/ui@5.64.4 then @emoji-mart/react@1.1.1 peer react 16.8+ or 17 or 18]
    OM --> REACT[react@19.2.8 INVALID transitive; confirmed; not fixed; no forced dedup]
    ROOT --> QW[@qwen-code/qwen-code@0.29.3]
    QW --> QAC[@qwen-code/audio-capture@0.29.3 install node install.js; N-API prebuildify; prebuilt; allowlisted; historical UniGetUI]
    ROOT --> NPM[npm@12.2.3]
    NPM --> TAR[tar@7.5.22 OSV-advisory on installed version; not applied; npm itself; not claimed exploitable]
    ROOT --> PM2[pm2@7.1.3; daemon 7.1.2 deferred; not restarted]
    ROOT --> OC[@opencode/cli@2.4.4 postinstall; allowlisted; verified opencode v2.4.4]
```

### Rollback flow

```mermaid
flowchart TD
    Inc[Issue] --> Bak{.npmrc backup verified?}
    Bak -- no --> Stop[STOP; create/locate backup C:\Users\USERNAME\.npmrc.backup-... ; do not overwrite]
    Bak -- yes --> Kind{what changed?}
    Kind -- allowlist --> R1[restore .npmrc from C:\Users\USERNAME\.npmrc.backup-20261203-214418 OR re-apply verified keys; preserve unrelated; verify npm config get]
    Kind -- package --> R2[npm install -g pkg@previous --allow-scripts=pkg; verify ls + CLI; protobufjs 7.6.6; Pi 1.4.0 recorded; Netlify 27.22.0; @opencode/cli 2.4.3; not run]
    Kind -- pm2 --> R3[deferred; pm2 update NOT run; owner approval; pm2 save + verify 3 online]
    Kind -- nothing --> R4[no change made by this task; nothing to roll back]
    R1 --> V[verify; no secrets; re-run checks; no force push; no destructive git]
    R2 --> V
    R3 --> V
    R4 --> V
```

### Security boundary

```mermaid
flowchart TB
    subgraph Trusted[Operator-controlled]
        OP[Owner approval]
        RIG[White Ghost Rig admin user]
        NPMRC[C:\Users\USERNAME\.npmrc + backup + etc; NO _authToken; harden ACLs]
        ORCH[OpenCode Orchestrator + Agents HQ + MCP + provider configs + CLI sessions + checkpoint PRESERVED]
    end
    subgraph PackageManager[npm v12.2.3 default-deny + allowScripts + trusted identity + sig/provenance + allow-git/remote none]
        POL[allow-scripts 10 pkgs; ignore-scripts=false; dangerously-allow-all-scripts=false; strict=false; NOT sandboxed]
    end
    subgraph Untrusted[Third-party package code + transitive + native binaries + publishers]
        PKG[registry packages; scripts; node-gyp; esbuild/protobufjs/...; optional unix-dgram; future versions if bare-name allowed]
    end
    subgraph Elevation[UniGetUI + Windows]
        UAC[elevated/admin UniGetUI; per-op elevation; Prohibit any kind of elevation; C:\Program Files; PATH shadowing openclaw; EBUSY]
    end
    OP --> PackageManager
    PackageManager -->|allowlisted scripts run as USER or ADMIN| Untrusted
    Elevation --> PackageManager
    Elevation -->|increases blast radius if allowed + elevated| Untrusted
    Trusted --> PackageManager
    Untrusted -.->|exfil risk; mitigated by NOT printing secrets + PDPO + audit-exposure + provenance| Trusted
```

---

## Appendix A - Incident metadata

| Field | Value |
| --- | --- |
| Incident ID | NPMV12-UNIGETUI-2026-12-03 |
| Title | npm v12 installation-script restrictions - UniGetUI global update `@opencode/cli` 2.4.3->2.4.4 |
| Date | 2026-12-03 |
| Timezone | Asia/Brunei UTC+08:00 (system `Singapore Standard Time` UTC+8) |
| Severity | Medium (not a failed install; not confirmed malware); separate **High** risks deferred (elevation+allowlist; `npm audit` global gap; OSV advisories; credential hygiene; PM2 mismatch) |
| Status | Fixed / Verified; follow-up items remain |
| Affected package | `@opencode/cli` 2.4.3->2.4.4; blocked `postinstall node ./postinstall.mjs` |
| Initial start/end | 21:23:10 -> 21:25:27 (npm exit 0 + blocked script; UniGetUI caution) [recorded] |
| Retry start/end | 21:35:55 -> 21:37:20 (same) [recorded] |
| Repair | `npm install -g @opencode/cli@2.4.4 --allow-scripts=@opencode/cli` [recorded; not re-run] |
| `.npmrc` backup | `C:\Users\USERNAME\.npmrc.backup-20261203-214418` ~21:44:18 `Test-Path` True [recorded + re-verified] |
| Final allowlist check | ~21:56:38 `npm outdated -g --depth=0` empty [recorded] + re-verified ~22:04 |
| Final permanent allowlist | 10 packages (Section Final state) `ignore-scripts=false` `dangerously-allow-all-scripts=false` `strict-allow-scripts=false` `allow-scripts-pin=true` `foreground-scripts=false` |
| Historical UniGetUI issues | `protobufjs`, `@qwen-code/audio-capture` (separate; not assumed same cause) |
| Other packages | Pi `@earendil-works/pi-coding-agent` 1.4.0->1.8.0 + `--foreground-scripts` + protobufjs; `pi-mcp-extension@1.16.8`; Netlify `netlify-cli` 27.22.0->27.22.1 + `--foreground-scripts` + `esbuild@0.28.1` allowed + `unix-dgram` blocked; `@genspark/cli` 1.7.0->1.16.4 + `--foreground-scripts`; protobufjs 7.6.6 vs 8.8.1 no upgrade |
| PM2 | 9router/omniroute 2026-10-21 + 2026-11-23 `EBUSY`/blocked-postinstall history (separate runbooks); current **9router/hermes-agent/omniroute online**; **7.1.3 vs 7.1.2 deferred**; nothing restarted |
| Verification pass | read-only; no mutation; no commit; scratch only in temp; `C:\Users\USERNAME` redaction |
| Owner preserved | OpenCode Orchestrator; Agents HQ; provider configs; API creds; MCP; CLI sessions; **Agents HQ Test 3 checkpoint 2026-11-24**; allowlist unchanged; `unix-dgram` blocked; no `pm2 update` |

---

## Appendix B - Final package & service status (re-verified read-only 2026-12-03)

**Environment:** Node `v26.14.0`; npm `12.2.3`; PowerShell 7; Windows 11 Pro x64; White Ghost Rig; registry `https://registry.npmjs.org/`; `npm ping` PONG; **22 top-level**; **not outdated** (`npm outdated -g --depth=0` empty). 

**Final 22 top-level globals (matches recorded; re-verified `npm ls -g --depth=0`):**

| Package | Version |
| --- | --- |
| @aruninf/infinity-token-tracker | 0.9.20 |
| @earendil-works/pi-coding-agent | 1.8.0 |
| @genspark/cli | 1.16.4 |
| @kilocode/cli | 7.8.40 |
| @moonshot-ai/kimi-code | 2.9.0 |
| @opencode/cli | 2.4.4 |
| @qwen-code/qwen-code | 0.29.3 |
| @twigpine/openclaude | 0.38.0 |
| 9router | 0.5.123 |
| better-sqlite3 | 13.2.0 |
| free-coding-models | 0.6.2 |
| netlify-cli | 27.22.1 |
| npm | 12.2.3 |
| omniroute | 3.8.54 |
| openclaw | 2026.12.1 (npm; **WindowsApps shadow 2026.11.9 on PATH**) |
| pi-mcp-extension | 1.16.8 |
| pm2-windows-startup | 1.0.3 |
| pm2 | 7.1.3 |
| serve | 14.2.8 |
| sql.js | 1.17.0 |
| typescript | 7.0.2 |
| vibe-cli | 0.14.54 |

**Final permanent allowlist (10; `allow-scripts`, `--location=user`; re-verified; NOT modified):** `@opencode/cli`, `@kilocode/cli`, `@moonshot-ai/kimi-code`, `9router`, `netlify-cli`, `omniroute`, `openclaw`, `protobufjs`, `@qwen-code/audio-capture`, `esbuild`. `ignore-scripts=false`; `dangerously-allow-all-scripts=false`; `strict-allow-scripts=false`. **Bare names = any future version; version-pin recommended (Section 6); no `package1,package2,package3`.** 

**PM2 (read-only `pm2 list`, `pm2 -v`):** `9router` **online**; `hermes-agent` **online**; `omniroute` **online**; CLI **7.1.3**; in-memory daemon **7.1.2** (deferred; `pm2 update` NOT run; no restart/stop/terminate; `pm2 save` not run). **Outstanding Agents HQ Test 3 checkpoint (2026-11-24) preserved.** 

---

## Appendix C - Before / after comparison

| Aspect | Before (incident) | After (verified) |
| --- | --- | --- |
| `@opencode/cli` | 2.4.3 -> attempted 2.4.4; `postinstall` blocked; UniGetUI caution; exit 0 | `@opencode/cli@2.4.4`; `postinstall` authorised; `opencode v2.4.4`; wrappers; `npm outdated` clear |
| `@opencode/cli` `postinstall` | not run (npm v12 blocked) | run via `--allow-scripts=@opencode/cli`; native verified; allowlisted |
| UniGetUI | reported installed + might not work | **front end only**; after npm repair CLI verified; **future UniGetUI compatibility not fully verified**; historical notifications != current outstanding |
| `allow-scripts` | `@opencode/cli` original; **placeholder `package1,package2,package3` accidentally executed** then restored | **10 packages**; `ignore-scripts=false`; `dangerously-allow-all-scripts=false`; `strict-allow-scripts=false`; **unchanged by this task**; backup `C:\Users\USERNAME\.npmrc.backup-20261203-214418` |
| `.npmrc` | keys `registry`,`ignore-scripts`,`allow-scripts`; no token; backup made 21:44:18 | same; **no `_authToken`/`_password`/`_auth`**; perms reviewed; no global `etc\npmrc` |
| protobufjs | `@qwen-code/audio-capture` + `protobufjs` historical UniGetUI fails | `protobufjs@7.6.6` allowlisted; `@qwen-code/audio-capture@0.29.3` allowlisted; protobufjs recorded `npm notice` ran in Pi; **7.6.6 not 8.8.1**; not OSV |
| Pi | `@earendil-works/pi-coding-agent@1.4.0` | `1.8.0` + core + ai `1.8.0`, `@google/genai@3.6.1`, `protobufjs@7.6.6`; `pi-mcp-extension@1.16.8` + nested `1.7.0`; `pi`1.8.0; no dedup; added12/removed1/changed118 recorded |
| Netlify | `netlify-cli@27.22.0` | `netlify-cli@27.22.1`; own postinstall; `esbuild@0.28.1` allowed; **`unix-dgram` blocked**; `netlify` ok; **deployment not tested**; `esbuild@0.28.2` separate |
| `@genspark/cli` | `1.7.0` | `1.16.4` + `--foreground-scripts`; `genspark`1.16.4 |
| npm v12 understanding | "installed but script not executed" | npm v12 default-deny; exit-0 vs script; `EGLOBAL`; `EAUDITGLOBAL`; `ENOLOCK`; `ESTRICTALLOWSCRIPTS`; `allowScripts` semantics; `npm audit -g` unsupported; verified source+docs |
| PM2 | `EBUSY` history; `9router`/`omniroute` | 3 online; `9router@0.5.123`,`omniroute@3.8.54`,`hermes-agent`; `pm2 7.1.3`/daemon `7.1.2` deferred; nothing restarted |
| Vulnerabilities | not established global | `npm audit -g` unsupported; **read-only OSV 22/68** + npm scan + `npm audit signatures` scratch; **not fixed**; `invalid react@19.2.8`; no `npm audit` global claim |

---

## Appendix D - Repository / documentation security (this task)

* **Located existing local repo** `C:\Users\USERNAME\Documents\GitHub\debug-runbooks`; remote `https://github.com/wfspr/debug-runbooks(.git)`; branch `main`; **not** `wafisupri` clone; inspected structure + conventions; **no duplicate doc**; follows `templates/runbook-template.md` numbered sections + repo style; sentence-case headings; `powershell` fences; `text`; Mermaid. 
* **Git before edit:** `git status` (branch `main`, clean tracked; **untracked `_backups/`, `windows/project-backups/` PRESERVED, not ours, not staged**); `git log`; `git remote -v`; **`git diff --check`**. 
* **No** raw `.npmrc`/backup; **no** `_authToken`; **no** `NPM_TOKEN`; **no** AI keys; **no** email; **redact** `C:\Users\USERNAME`, `WHITE-GHOST-RIG\<user>`, `<user>`,`<USER>`; raw profile path NOT published. 
* **Secret/format scan:** `site/scripts/check-docs.ts`, `site/src/lib/secret-scan.ts`, `site/src/lib/documentation.ts`, `scripts/audit-exposure.sh`; **`npm run check:docs`, `check:content`, `test`, `check`, `build`, `git diff --check`, `audit-exposure staged/range/tree`** run per CONTRIBUTING/AGENTS before commit; pre-existing hits reviewed. 
* **Status wording** `Fixed / Verified; follow-up items remain` recognised by `site/src/lib/status.ts`. 
* **No commit; no push; no force; no history rewrite; no unrelated changes; approval required.** Proposed commit Section "Proposed commit". 

---

## Proposed commit (NOT executed; awaiting approval)

**Branch:** `docs/npm-v12-install-script-restrictions-unigetui-2026-12-03` (dedicated; not `main`; not pushed). 

**Proposed commit message:**

```text
docs: add npm v12 install-script restrictions UniGetUI incident runbook (2026-12-03)

Document the npm v12.2.3 default-deny installation-script incident on
White Ghost Rig: exit-0 + blocked postinstall vs lifecycle execution vs
UniGetUI caution; independently verified npm v12 allowScripts semantics
against installed source + shipped docs + upstream v12.2.3 + RFC#868;
confirmed repair `npm install -g @opencode/cli@2.4.4 --allow-scripts=@opencode/cli`;
final 10-package allowlist (unchanged; not applied here); `.npmrc` backup +
ACL + no-credential checks; Pi/Netlify/PM2/protobufjs/unix-dgram/esbuild
notes; read-only verification; `npm audit -g` unsupported + OSV scan
(22 package/version entries, 68 unique advisory IDs, 93 package-advisory matches, none applied); confirmed invalid react@19.2.8 +
openclaw PATH shadow + PM2 7.1.3/7.1.2 deferred; security assessment +
native/trusted-identity + UniGetUI elevation + credential hygiene +
Brunei Personal Data Protection Order 2025 considerations; rollback;
preventive controls; known limitations; outstanding deferred issues;
Mermaid diagrams; troubleshooting checklist; references.

No system changes; allowlist untouched; no `npm rebuild`/`npm audit fix`/
`pm2 update`/restarts; no secrets; redacted `C:\Users\USERNAME`;
`_backups/` + `windows/project-backups/` untouched; not committed; not pushed.
```

**Stage only:** `windows/2026-12-03-npm-v12-install-script-restrictions-unigetui-incident.md`, `windows/README.md`, `README.md`. **Not** `_backups/`, `windows/project-backups/`, `site/node_modules`, `site/dist`, `site/.astro`, `package-lock` changes. **Pre-commit:** `git diff --check`, `scripts/audit-exposure.sh staged`, `npm run check:docs`, `npm run check:content`, `npm test`, `npm run check`, `npm run build`, review staged diff for secrets. **Commit & push require explicit approval.** Post-commit `audit-exposure range` + `git log -1` + `audit-exposure tree` per AGENTS. 

---

## 9-required coverage map (documentation self-check)

Executive summary §1; Incident metadata Appendix A; Environment §2; Symptoms §3; Timeline (below); Root cause §4 + alternatives §4; Diagnostic commands §7 + checklist §11; Observed outputs §3/§8; Remediation §6 + commands §7; Before/after Appendix C; Dependency hierarchy §6 + Mermaid; Architecture/troubleshooting Mermaid; Security assessment §9; Vulnerability findings §9.5; Verification evidence §8; Rollback §7.4 + Mermaid; Preventive controls §11 + §9 + Appendix D; Known limitations §10; Outstanding issues §10; Lessons learned §11; Authoritative references §12; Troubleshooting checklist §11; PowerShell commands; **read-only vs configuration-changing vs potentially disruptive classification §7**; placeholder warnings §5/§7; evidence-based; **no fabrication**; redaction Appendix D; proposed commit; **no commit executed**. 

### Timeline

Clock times **recorded** by owner (Asia/Brunei UTC+8, 2026-12-03); order is reliable; **not independently re-timed**; read-only re-verification ~22:04 +08:00. "Recorded" = incident evidence; "Re-verified" = re-checked read-only in this pass.

| Time (UTC+8) | Event | Outcome | Source |
| --- | --- | --- | --- |
| 21:23:10 | UniGetUI starts `@opencode/cli` 2.4.3->2.4.4 global update | - | recorded |
| 21:25:27 | completes | **npm exit 0** + blocked `@opencode/cli@2.4.4 (postinstall: node ./postinstall.mjs)`; UniGetUI **installed but might not work**; `postinstall` NOT run | recorded |
| 21:35:55 | retry starts | - | recorded |
| 21:37:20 | retry completes | same result | recorded |
| - | package metadata obtained | `@opencode/cli@2.4.4`; repo `git+https://github.com/anomalyco/opencode.git`; `postinstall node ./postinstall.mjs`; `dist.integrity sha512-WMm4...STw==`; re-verified `npm view` + sig + provenance + scratch `npm audit signatures` | recorded + re-verified |
| - | root cause established | **npm v12 default-deny install scripts; allowScripts**; exit-0 vs blocked vs UniGetUI; not malware/not EBUSY/not UniGetUI root; verified source+docs+changelog+RFC | analysis + re-verified |
| - | successful repair (owner) | `npm install -g @opencode/cli@2.4.4 --allow-scripts=@opencode/cli`; `npm ls -g @opencode/cli --depth=0`; `opencode --version`; `Get-Command opencode -All`; `opencode v2.4.4`; wrappers `C:\Users\USERNAME\AppData\Roaming\npm`; **not re-run** | recorded |
| - | global inventory audit | **22 top-level**; registry-metadata **7** install-script pkgs (`@opencode/cli`,`@kilocode/cli`,`@moonshot-ai/kimi-code`,`9router`,`netlify-cli`,`omniroute`,`openclaw`); **top-level-only limitation**; **no transitive/implicit-native in initial audit**; later read-only full scan **376**; `protobufjs`,`@qwen-code/audio-capture`,`esbuild`,`unix-dgram`,`@aruninf prepare` noted | recorded + re-verified |
| - | placeholder accident | `package1,package2,package3` illustrative `npm config set allow-scripts=...` accidentally executed; **original OpenCode allowlist restored**; **historical unsafe, not a command**; current list verified | recorded + re-verified |
| 21:44:18 | `.npmrc` backup | `C:\Users\USERNAME\.npmrc.backup-20261203-214418`; `Test-Path` **True**; no credential; perms reviewed; **not created/modified by this task** | recorded + re-verified |
| - | `.npmrc` correction | `ignore-scripts=false`; `dangerously-allow-all-scripts=false`; allowlist preserved/expanded; **not re-applied** | recorded + re-verified |
| - | `protobufjs` | historical UniGetUI; allowlist add; installed `7.6.6`; latest `8.8.1`; **no forced major**; `postinstall` version-scheme; not OSV | recorded + re-verified |
| - | `@qwen-code/audio-capture` | historical UniGetUI; allowlist add; `@0.29.3` `install node install.js`; N-API prebuilt; nested; not top-level | recorded + re-verified |
| - | Pi repair (owner) | `npm install -g @earendil-works/pi-coding-agent@1.8.0 --foreground-scripts`; `protobufjs@7.6.6 postinstall`; added12/removed1/changed118; **1.8.0 / core1.8.0 / ai1.8.0 / @google/genai3.6.1 / protobufjs7.6.6**; `pi-mcp-extension@1.16.8` + nested `@earendil-works/*@1.7.0`; **not deduped; not re-run**; `pi`1.8.0 | recorded + re-verified |
| - | Netlify repair (owner) | `netlify-cli@27.22.1` + `--foreground-scripts`; own postinstall; `esbuild@0.28.1 node install.js` + `unix-dgram@2.0.7 node-gyp rebuild` blocked; `esbuild` authorised + reinstall; `esbuild` ran; **`unix-dgram` intentionally blocked**; `netlify` ok; **deployment NOT tested**; `@netlify/build@37.10.1`; `hot-shots@11.4.0` optional; `win_dummy`; not re-run | recorded + re-verified |
| - | `unix-dgram` analysis | optional; **not** required on Windows; synthetic `node-gyp`; `binding.gyp win_dummy`; `os` null; no `.node`; `unsupported()`; `inert` not flagged; **do not authorise to silence** | re-verified + upstream docs |
| - | Genspark (owner) | `@genspark/cli` 1.7.0->1.16.4 + `--foreground-scripts`; `genspark`1.16.4; not re-run | recorded + re-verified |
| 21:56:38 | final npm state | `npm outdated -g --depth=0` empty; **22** up to date vs configured registry at time; **not** future UniGetUI compatibility proof | recorded + re-verified ~22:04 |
| - | **read-only security audit + verification (this task)** | no mutation; no commit; OSV + source + docs; findings Section 9; confirmed + theoretical; deferred Section 10; `C:\Users\USERNAME` redaction | re-verified |
