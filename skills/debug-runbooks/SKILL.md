---
name: debug-runbooks
description: After any verified fix in a debugging session (Windows, macOS, Linux, dev tools, AI tooling), offer to record it as a runbook in the wfspr/debug-runbooks repo and portfolio site; also use when asked to document a fix as a runbook.
---

# Debug Runbooks: document a fix

Repository: https://github.com/wfspr/debug-runbooks (or `gh repo clone wfspr/debug-runbooks`)
Live site: https://debug-runbooks.wafi-supri.workers.dev (the owner's public portfolio)

This skill works with any AI assistant: desktop chat apps, IDE agents, and terminal CLIs or TUIs. Where a step depends on what your tool can do, follow the branch that matches it.

## 0. Offer it, do not assume it

When a fix is verified and is runbook-worthy (a real root cause, a misleading first hypothesis, or a non-obvious recovery), end your reply with one line offering to write it up. Skip trivial one-command fixes. Do not write, commit or push without the owner's yes. "Commit and push" from the owner means push to `main`. Otherwise use a branch and a pull request.

## 1. Know your own credit before you start

Every runbook must credit the AI that produced it. Record these three facts honestly, from what your tool tells you about itself:

- **Harness:** the app or tool you are running in, for example `Anthropic Claude desktop app`, `ChatGPT desktop app`, `Claude Code CLI`, `Codex CLI`, `OpenCode TUI`, `Kilo CLI`, or `Cursor`.
- **Model:** the exact model name and version, plus reasoning effort if known, for example `Claude Opus 5.5`.
- **Role:** a word or short phrase, for example `diagnosis, runbook authoring` or `executed fix, runbook authoring`.

If you do not know your harness or model for certain, ask the owner. Never guess, and never credit a different tool than the one you are running in.

## 2. Get the repository

- **You have a shell and git:** `GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1 https://github.com/wfspr/debug-runbooks`, or use the existing local clone and pull first.
- **You have no shell (chat-only app):** write the files in full in your reply, and give the owner the exact commands to place, check, commit and push them. Say plainly which checks you could not run.

Read `AGENTS.md`, `CONTRIBUTING.md`, `templates/runbook-template.md`, and the target platform's `README.md` before writing.

## 3. Write only what was verified

- File: `<platform>/<YYYY-MM-DD>-<topic>.md`. Platforms: `macos`, `windows`, `linux`, `cross-platform`.
- Do not put `sk-` followed by 16 or more characters in a filename (for example `task-expired-...`). The exposure scan flags it as an API key.
- Header block, in this order, each on its own line with a blank line between:

  ```text
  **Date:** YYYY-MM-DD
  **Status:** <wording the site recognises, for example "Fixed / Verified; follow-up items remain">
  **Platform:** Windows | macOS | Linux | Cross-platform
  **Authored with:** <harness>, <model>
  ```

- Follow the 11 numbered template sections exactly: Summary, Environment, Symptoms, Root Cause, What Did Not Work, Final Fix, Commands, Verification, Final Working State, Optional Cleanup, If This Happens Again.
- Record exact errors, versions, the real root cause, what did not work, and verification with real results. Separate verified results from unverified checks.
- One command per fenced block, with a language tag (`powershell`, `bash`, `text`). Mark failed or unsafe commands as historical.
- Never include tokens, passwords, API keys, emails, phone numbers, chat or account IDs, or full home-directory usernames. Use placeholders such as `<USER>` and `<API_KEY>`.

## 4. Add the Credits section (required)

The site reads AI credits **only** from a section whose heading is `Credits` or `Provenance`. The `Authored with` header line alone does not show on the site. Every runbook must end with:

```markdown
---

## 12. Credits

Diagnosis, the fix commands and this runbook were produced with **<Tool name>** (<harness description>), model **<model>**, working from <what you worked from, for example "command output the operator pasted into the chat" or "a read-only audit of the host">.

<Who ran the commands: "Every command was run by the operator on the host." or "The agent ran the commands listed in section 7.">

Role: <one word or short phrase>.
```

Name your tool in the bold part with a name the site recognises: `ChatGPT`, `Claude Code`, `Claude`, `Codex`, `Antigravity`, `Gemini`, `GitHub Copilot`, `Hermes Agent`, `Kimi Code`, `OpenClaude`, `OpenCode`, `Cursor` or `Kilo CLI`. If your tool is not on that list, add it to `AI_TOOLS` in `site/src/lib/taxonomy.ts`. If more than one AI was involved, name each one and its role. Do not credit an AI that did no work.

## 5. Make the systems show

The chip row on the site (for example `OpenCode · OpenRouter · Loopback binding`) shows *systems*, not credits. A system is attached when the runbook title names it, or the body mentions it at least 3 times. Terms are listed in `TERMS` in `site/src/lib/taxonomy.ts`. If the main systems in your runbook are missing, add a term with a specific pattern. Check the result with `npm run check:content` (`systems` and `credits` lines).

## 6. Index it

Add the runbook, newest first, to the platform `README.md` and to the root `README.md` under the matching platform table. Keep date and status wording identical in both.

## 7. Editing a runbook that is already published

Add an `*EDIT*` block directly under the header block, as `AGENTS.md` describes, naming yourself with the same harness and model as in section 1. Keep earlier EDIT blocks.

## 8. Check, commit and audit

Run each step that your environment allows, and tell the owner which ones you could not run.

```bash
git diff --check
cd site && npm ci && npm run check:docs && npm test && npm run check && npm run build && cd ..
git add <files> && scripts/audit-exposure.sh staged
git commit -m "docs: <short outcome>"
scripts/audit-exposure.sh range origin/main..HEAD
git log -1 --format='author: %ae%ncommitter: %ce'
git fetch origin main && git push origin HEAD:main
git fetch origin main && git rev-parse HEAD origin/main
scripts/audit-exposure.sh tree
```

- `scripts/audit-exposure.sh` needs bash. On Windows, run it in Git Bash or WSL.
- The script never prints values. Open each hit, view it with values masked, and judge it.
- Tree hits in files your commit did not touch were already there. Report them and leave them unchanged.
- A real credential in any commit is a stop condition: do not push, tell the owner, and rotate it first.
- The commit author email becomes public. Check that it is intended.

## 9. Confirm the live site

Pushes to `main` deploy through Cloudflare Workers Builds, which takes a few minutes. Open `https://debug-runbooks.wafi-supri.workers.dev/runbooks/<file-name-without-.md>/` and check the title, the Credits section and the systems. If the runbook is missing after a few minutes, tell the owner to check the Workers Builds deploy for branch `main`.

## 10. Report

Tell the owner, briefly: the runbook path, the commit hash, the exposure audit result at each stage, whether the live site shows it with credits and systems, and any follow-up items still open. Do not paste secrets or the full runbook into chat.
