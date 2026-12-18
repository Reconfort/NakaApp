# Phase 0 — shared brief for specialist agents

Read this before doing anything. It is the authoritative context for Stage 0B.

## Repository

- Worktree (your working directory): `/Users/creator/Documents/Unfazed/Products/NakaApp/.claude/worktrees/serveros-architecture-spec-be5f14`
- Branch `claude/serveros-architecture-spec-be5f14`, baseline commit `6757ba7d736361b2f18e757d51f97456296cce78` (same as local `main`).
- Components: `macos/` (Swift/SwiftUI app), `agent/` (Rust workspace, 9 crates, no third-party crates), `control-plane/` (NestJS + Prisma), `scripts/` (Python/bash checks), `docs/`.
- Other copies of the repo:
  - `~/Documents/Unfazed/Products/NakaApp` — local `main`, same commit, untracked `CLAUDE.md` only. **Do not modify.**
  - `~/Documents/Unfazed/Creator/Projects/Reconfort_NakaApp` — second clone at `ae2883e`. **Do not modify.**
  - `/private/tmp/claude-501/s/729264484915/scratchpad/remote-audit.git` — bare, read-only copy of GitHub `main` (`b91dc7e`, **infected**) fetched 2026-12-18.
  - `/private/tmp/claude-501/s/729264484915/scratchpad/ioc/` — extracted payload files as text. Never execute.

## Incident facts established by the lead (verify, do not assume)

| Commit | Where | What |
|---|---|---|
| `b3aa860`, `6f95f01` | all | Initial commits (12–13 Sep 2026). No `control-plane/init`, no `.vscode/tasks.json`. |
| `2a0714d` | local clone history | Introduces `control-plane/init` (hidden 31 KB obfuscated payload on a whitespace-padded line), `node init` in npm `build`/`start`/`start:dev`, payload line in `prisma.config.ts`, `.vscode/tasks.json` (runOn folderOpen → `node agent/.../public/fonts/fa-solid-600.ttf`), `.vscode/settings.json`, fake Font Awesome folder. Also the last commit that touched the bundled agent binary. |
| `5834a8a` | GitHub history (force-pushed) | Rewrite of `2a0714d`: removes the fake fonts, **keeps** the `init` loader. Pusher unknown. |
| `6757ba7` | local `main`, this worktree | Clean-up, 2026-11-21 02:52:22 +0200. |
| `ae2883e` | second clone | Clean-up, 2026-11-21 02:52:57 +0200, pushed to GitHub at that time. |
| `3182fe4` | GitHub (fetched 15 Dec) | Forged "Remove injected malicious code": copies `ae2883e` author date, committer TZ `+0000`; keeps `init` (payload refreshed), adds hidden line to `prisma.config.ts` (EtherHiding loader, address `0xa56f613D8E5339F799B38E2b2c4B2D07f811e019`), adds `scripts/utils/session.py` (Python EtherHiding loader, address `0x87eeaf7a915e82e91c206a8d27621ae8f63eb1da`) imported by a rewritten `scripts/check-access.py` (run by `check-all.sh`). |
| `b91dc7e` | GitHub `main` now | Same as `3182fe4` but `init` payload re-obfuscated again. |

Bundled agent binary `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64`: git blob `7207169b…` in `b3aa860`/`6f95f01` (pre-incident), replaced in `2a0714d` by blob `0d519dd5…` (SHA-256 `5718477d48c74be4e94e1c4b73555b10425e0ae498b0f53ba25cc307535e69cc`), unchanged since. Both untrusted; the pre-incident blob is a comparison reference only. *(Corrected 2026-12-18 per Agent A; earlier text wrongly said one blob in every commit.)*

Corrections from Agent A: the `prisma.config.ts` loader was introduced in `2a0714d` (address `0x3b15…`) and switched to `0xa56f…` in `5834a8a`; `3182fe4` only added a blank line there. `postinstall: prisma generate` means `npm install` alone triggers it on infected trees.

Tooling on this Mac: macOS 27.2.1 arm64, Xcode 27.3, Swift 6.4.4, Node 26.13.1, npm 11.20.0, Docker available, **no Rust toolchain**.

## Rules (non-negotiable)

1. **Read-only on the repository.** Do not edit, add, delete, stage or commit any file in any repo copy, except the single deliverable file you own under `security/phase-0/`. No `git checkout`, `reset`, `stash`, `pull`, `fetch`, `push`, `clean`, branch or tag operations.
2. **Never execute suspicious code** — anything from the incident commits, the GitHub copy, or the `ioc/` folder. Static inspection only (read as text, decode strings in Python with `python3 -I`, never `eval`/`node`/`new Function`).
3. **Builds and tests run only on a scratch copy**: `git -C <worktree> archive 6757ba7 | tar -x -C <your own new dir under /private/tmp/claude-501/s/729264484915/scratchpad/>`. Containers mount that copy, never the repo. Use `--ignore-scripts` for any npm install. Pin images by digest and record it.
4. **Never print, copy or record secret values.** If you encounter a credential, record its path and type only.
5. **Never invent results.** Every number must come from a command you ran; record the exact command, date and environment. If you could not run something, say so and why.
6. **Do not fix anything.** Stage 0B reports findings; remediation is planned in Stage 0C.
7. Stay in your scope. If you find something outside it, note it in a short "Out of scope, for the lead" section.

## Finding format

Every finding in your deliverable must have:

- **ID** — your agent letter + number (e.g. `A-03`)
- Description
- Affected component
- Evidence — exact file paths, line numbers, commit SHAs, commands and outputs
- Potential impact
- Exploitability
- Severity — Critical / High / Medium / Low / Informational (definitions in the Phase 0 spec: Critical = possible arbitrary code execution, credential theft, malicious build behaviour or untrusted privileged artifacts)
- Confidence — High / Medium / Low
- Recommended remediation
- Verification method
- Status — use `INVESTIGATING`, `READY_FOR_REVIEW`, or `BLOCKED` (with reason)

End your deliverable with a summary table of all findings and a list of what you could **not** verify.
