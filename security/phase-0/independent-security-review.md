# ServerOS Phase 0: Independent Security Review (Agent G)

Date: 2026-12-18. Reviewed revision: `6757ba7d736361b2f18e757d51f97456296cce78` (HEAD of `claude/serveros-architecture-spec-be5f14`, same commit as local `main`; the only untracked path is `security/`).
Reviewer working files: `/private/tmp/claude-501/s/729264484915/scratchpad/agent-g/` (sub-dimensions `trusted-revision/`, `incident-and-provenance/`, `agent-and-macos-runtime/`, `control-plane-and-coverage/`, `synth/`).

## 1. Verdict summary

- **`6757ba7` is a defensible trusted *source* revision, with conditions.** Every blob was classified by SHA: 289 are pre-incident (`6f95f01`), 33 come from the attacker-pushed `2a0714d` (not 37 as Agent A says), and 3 are CRLF re-saves. None of the 30 planted blobs is present. There is no Unicode or whitespace obfuscation, and no auto-run surface remains. Before treating it as trusted, the owner must sign off the 33 inherited files (A-07), and G-10 and G-12 must be resolved.
- **The bundled agent's provenance is established, but "Not malicious" is not.** G hashed Agent C's outputs: the noble-snapshot rebuild from the `6757ba7` agent tree and the committed blob `0d519dd5` are both sha256 `5718477d…69cc`. This proves the binary is exactly the source plus the toolchain. It does not prove the source is benign, because that source arrived in an attacker-pushed commit (A-07). Separately, the binary is still unfit to ship (C-01, C-02).
- **Unresolved Critical items exist, so the DoD gate "no unresolved critical findings" is not met.** P0-001, P0-002, P0-003 and A-05 are still open. G adds three new Criticals: G-01, G-02 and G-03.
- **Biggest disagreement (machine exposure).** The register says P0-005 has "no execution traces". G found the opposite: the same EtherHiding loader very probably ran on the founder's Mac on 2026-11-18 at about 12:09 +0200. It came through a Cursor folder-open task in a *different* repo, `Reconfort/ExecutiveProfile` (G-01). The Mac should be treated as compromised from that point.
- **Biggest disagreement (scope).** This is an account-wide campaign, not a single-repo incident. At least 13 Reconfort repos were infected, and `Reconfort/Unfazed` was re-infected by force-push after the 2026-11-21 cleanup (G-02). Containment and rotation must therefore cover the whole account and the whole machine (G-03). A GitHub OAuth token is also sitting in plaintext in a Cursor log (G-04).
- **Register corrections needed.**
  - P0-007 misses that `5834a8a` upgraded the prisma loader to the `0xa56f` / `new Function` variant.
  - P0-009's "stage 2" covers only `init` and the font. The prisma and `session.py` loaders run on-chain JavaScript that was never retrieved.
  - A-07 is listed as READY_FOR_REVIEW, but Agent A's report says INVESTIGATING.
- **New High issues in the product code:**
  - G-05: `authorized_keys` management follows symlinks as root, so a local user can escalate to root.
  - G-06: the installer's sysv fallback silently drops all hardening.

## 2. Method and constraints

- **Static only.** I used read-only git (`cat-file`, `ls-tree`, `diff`, `log`, `for-each-ref`, `rev-parse`), `grep`/`rg`, `shasum`, ELF and byte parsing with `python3 -I`, and read-only `sqlite3` (`immutable=1`) on Cursor state. Nothing from the repo or the payloads was executed.
- **No Docker, no cargo/npm/node/swift/xcodebuild, and no network.** No RPC endpoint, IP or chain address was contacted. One sub-reviewer ran the bare `docker` CLI once with no arguments (help text only, no container or image operation); this is a rule deviation and is recorded here.
- **No git state changes and no repo writes** other than this file.
- **Secrets.** No secret values are recorded here. One tool output displayed a GitHub token while the Cursor log was being inspected; its value was not written anywhere.
- **Not checked, and why:**
  - Stage 3 and the on-chain JavaScript (network is forbidden).
  - GitHub server-side state: audit log, `refs/pull/*`, releases, Actions, deploy keys, webhooks (no network).
  - Live behaviour of the agent, macOS app and control plane (execution is forbidden).
  - Blob contents in the `blob:none` partial clones (clone2 and Creator/Projects).
  - Other VS Code forks, and Claude/Codex session logs from 2026-11-15 to 11-21.
  - A line-by-line audit of all 2,584 inherited added lines. Only the privileged paths were read; the rest was grepped.
- **Spot-checks by the synthesizer.** I re-ran these myself against primary evidence:
  - the per-commit loader paths;
  - `git diff --raw 2a0714d 5834a8a`;
  - the absence of planted paths at `6757ba7`;
  - the bundled and rebuilt binary hashes;
  - the `.derived` app hash;
  - the ExecutiveProfile reflog, tree and Cursor `ItemTable` keys;
  - the `Reconfort/Unfazed` forced-update reflog and the `init` addition;
  - `kern.boottime`;
  - the existence of the token log (count only);
  - `users.rs` symlink handling;
  - install-agent.sh lines 125-129, 338 and 358-361;
  - `AddServerFlow` ordering;
  - `services.rs` `unit_name`;
  - `check-safety.py` CAP test;
  - E-09 code and the release profile;
  - control-plane host-key update path;
  - the A-07 and P0 register text.
- **Nothing dropped.** No reviewer item had to be dropped. Two items were downgraded: the A-06 "Critical / unverifiable" claim (reproduction exists) and NEW-derived-app (Medium to Low).

## 3. Claim-by-claim table

Outcome key: C = CONFIRMED, P = PARTIAL, R = REFUTED, U = UNVERIFIABLE.

| ID | Agent's claim (short) | G | Evidence | G severity | Note |
|---|---|---|---|---|---|
| A-verdict | `6757ba7` free of incident artefacts | C | `ls-tree` classification: 289 pre-incident, 33 inherited, 3 CRLF re-saves, 0 unexplained. `git ls-tree -r 6757ba7 \| grep -cE '\.vscode\|/fonts/\|control-plane/init\|scripts/utils'` = 0. Planted blobs `33f3107e`, `81aca49d`, `95b930c0`, `5d3c4349`, `0ed8cd2f`, `4492ffd0`, `08471e9c`, `4613ffed`, `9eab5f2f` all absent. `check-access.py` = `9ab07286` (pre-incident). | — | Source level only. |
| A-07 | 37 inherited files need sign-off | P | Count is 33: `git diff --name-status 6f95f01 2a0714d` gives 56 paths, minus 20 planted adds and 3 planted modifications. A's 37 is the `5834a8a`-vs-`6f95f01` count. The CRLF/LF split is supporting evidence of founder authorship, not proof. | Medium | Register status also wrong (see REG-A-07). |
| A-08 | CRLF residue in 3 files | C | Only `.gitignore`, `control-plane/package.json` and `control-plane/prisma.config.ts` contain CR. With CR stripped, `prisma.config.ts` equals `6f95f01`; `package.json` is `json.loads`-equal (one `\u2014` escape); `.gitignore` is `6f95f01` plus `node_modules`. | Low | — |
| A-ae2883e | `6757ba7` equivalent to `ae2883e` | C | Trees `5ae2544b` and `b36969ca` differ only in `prisma.config.ts` (`1369eed7`, 858 B vs `77487e0d`, 836 B; the 22 B difference is CR bytes). | — | — |
| A-06 / P0-004 / C | Bundled ELF provenance established; "Not malicious" | P | Bundled `0d519dd5` = sha256 `5718477d…69cc`, which equals `agent-c/out/…rebuilt-noble-snap`. The pre-incident blob and `old-preincident.bin` = `9a554650…af16`. C's build trees `git hash-object`-match `6757ba7:agent` (tree `231ba021`). The ELF `.comment` (rustc 1.95.0, LLD 22.1.2, GCC 13.3.0 Ubuntu) and NEEDED entries match the pre-incident binary. | High (P0-004 as registered) | Provenance holds. "Not malicious" is unsupported: the source came via `2a0714d`. |
| A installer | Embedded installer = install-agent.sh | C | The unescaped Swift literal is byte-equal to `install-agent.sh`: 16,257 B (A said 16,256), sha256 `e125f03d…53a4b` = `embeddedChecksum` (InstallScriptEmbedded.swift:21). | — | Off-by-one size in A. |
| G-scan | No obfuscation in text files | C | `classify.py` over 324 text blobs found 0 zero-width, bidi, tag, variation-selector or odd-space characters and 0 C0 control characters. All whitespace runs of 40+ are table or column alignment. | — | Complements A. |
| A-10 | No executable or build-time surfaces remain | C | At `6757ba7` there is no `.vscode`, `.github`, husky, `.npmrc`, `.gitattributes`, `build.rs` or `.cargo`. The pbxproj has no `PBXShellScriptBuildPhase` and empty `buildRules`. The xcscheme has no Pre/PostActions. `.git/hooks` contains only `*.sample`; no `hooksPath` or filters. | — | — |
| A binaries | Only binary is the agent ELF | C | NUL-byte scan of 325 blobs finds 1 binary (ELF64; section table ends at EOF). | — | — |
| P0-003 / A-05 | Forged rewrites; committer time = push second | P | NakaApp: `3182fe4` and `b91dc7e` have author `1795222377 +0200` (= `ae2883e`) and committer `1795222380 +0000`, equal to the clone2 push epoch. But `Reconfort/Unfazed` `59ecd11` has committer `1796361534 +0000`, while `af38da5` was pushed at `1795229463`. | Critical | Heuristic is NakaApp-specific. The robust fingerprint is: author and time copied from the last push, a `+0000` committer timezone, and metadata reused across re-obfuscations. |
| A-05 objects | `6757ba7` never pushed | C | `cat-file -t`: `6757ba7` exists only locally and not in `remote-audit.git`. Local `origin/main` reflog never records it. | — | — |
| P0-002 / A-02 | prisma line-22 loader | C | `2a0714d` `81aca49d` (`0x3b15…`, `eval`); `5834a8a` `95b930c0` and `3182fe4`/`b91dc7e` `5d3c4349` (`0xa56f…`, `new Function`). Base64 decoded statically; no eval. | Critical | — |
| P0-007 | `5834a8a` removes fonts, keeps `init` | R | `git diff --raw 2a0714d 5834a8a` deletes `.vscode/*` and the fonts **and** changes `M control-plane/prisma.config.ts 81aca49 -> 95b930c` (the upgraded loader). | Critical | Also stale: the BRIEF commit-table row. |
| A-01/03/04 | Payload inventory and IOC hashes | C | Per-commit `ls-tree` (synth re-run) matches. All 12 payload SHA-256 values equal A's table. | Critical | — |
| P0-009 | One stage 2 covers the loaders; stage 3 unknown | P | Stage 2 `22292eb1…` is confirmed only for the `init` variants and `fa-solid-600.ttf`. The prisma (`0x3b15`, `0xa56f`) and `session.py` (`0x87ee`) loaders execute tx `input` directly, and those payloads were never retrieved. | High | Three of four loader families have unknown payloads. |
| P0-005 | Machine: no execution traces; window 11-15..21 | R | See G-01: Cursor `ItemTable` has `workbench.tasks.recentlyUsedTasks2` and `persistentTasks` for ExecutiveProfile, cloned at commit `e6a5a15` containing blob `08471e9c` and `runOn: folderOpen`. `kern.boottime` = 2026-12-10 08:58:23, so the live process checks cannot cover November. | Critical | NakaApp-specific evidence is weakly negative: no `node_modules`, no npm cache entries for prisma 7.10.0. |
| Missed paths | No other in-repo trigger | C | Only `postinstall: prisma generate` across revisions. No `pre/install`, `prepare` or `prestart`. `check-all.sh` reaches `session.py` via `sys.path[0]`. | — | Extra IOCs: `scripts/utils/__pycache__`, `control-plane/.tmp`, `$TMPDIR/*.js`. |
| C-02/C-03 vs E-00 | C's results unaffected by the amd64 breakage | C | agent-c output mtimes are all before 11:30:41 UTC (breakage about 11:35 UTC). `glibc-compat.log` shows real ld.so errors. A static verneed parse gives max `GLIBC_2.39` (bundled) vs `2.34` (bookworm). | — | The pre-incident blob also needs 2.39, so C-02 predates the incident. |
| B lockfile | Lockfile facts; no dependency change in any commit | C | lockfileVersion 3; 307 entries; all from registry.npmjs.org; 307/307 sha512; install scripts in `@prisma/engines`, `argon2`, `prisma`. Dependency sets are identical at `6f95f01`, `2a0714d` and `6757ba7`. | — | The lock reflects the registry on 2026-12-18, not what was historically installed. |
| P0-006 | Residual risk only | P | Content search with `rg --no-ignore` over `~/Documents` finds no IOC. But infected trees of other repos were on disk, and one was probably executed (G-01). | High | Re-scope to the whole machine. |
| E-03 | Key-material denylist incomplete | C | `fsops/src/path.rs:113`, `:470-481` miss `ssh_host_*_key` and `privkey.pem`. `install-agent.sh:338` grants CAP_DAC_READ_SEARCH. | High | — |
| E-01 | Body spooled before auth | C | `http/src/server.rs:264-283`; `MAX_SPOOLED_BODY` = 8 GiB (`:28`). | Medium | — |
| E-02 | Pre-auth slowloris on 64 slots | C | `server.rs:203-204`, `:233`, `:262`. | Medium | — |
| E-04 | Docker env readable via a Read-scope file read | C | `api/docker.rs:124-125`; no `/var/lib/docker` in `path.rs:91-105`. | Medium (Low as a boundary) | The Mac mints Admin at will (`AgentClient.swift:256`). |
| E-05 | Write scope = root under manage | P | `users.rs:671-695`, `:744-767`, `:780-793` confirmed. The sysv fallback is missed (G-06). No Write-only principal exists. | Medium (systemd) / High (sysv) | — |
| E-06 | Audit log and key file reachable via the file API | C | `config.rs:351`, `:211-212`; `path.rs:91-105`; `install-agent.sh:308`. | Medium | — |
| E-07 | Replay cache FIFO-evicts live jti | C | `auth.rs:394-403`. | Low | — |
| E-08 | Limiter keyed by ip:port | C | `request.rs:76`; `auth.rs:434-437`; fails open on poison (`:335-338`). | Low | — |
| E-09 | Unchecked lifetime subtraction | C | `auth.rs:253` `exp - iat > MAX…`. The release profile has no `overflow-checks` (`agent/Cargo.toml` `[profile.release]`). | Low | Synth re-read. |
| C-01 | Agent trusted by self-hash only | C | No pinned digest in `AgentBinary.swift`. `AgentBootstrap.swift:332`, `:795`. The installer runs `"$DOWNLOAD" version` as root before any check (`install-agent.sh:206-208`, `237-238`). Upgrade paths arrived in `2a0714d`. | High | — |
| D tests | 257 macOS tests | C | `grep func test` = 257. No test covers the host-key mismatch abort path. | — | ISSUES lists D-06 as Medium while D's report says Informational: reconcile. |
| E-13 | 1085 Rust tests / 75 silent skips | C | 1083 `#[test]` + 2 doctests; 33 + 24 + 10 + 8 = 75 skip sites. All 57 guarded routes are scope-tested. | Medium | — |
| D-04 | `-skipPackagePluginValidation` | C | `run.command:37` (from `2a0714d`); `scripts/build-macos.sh:89`, `105` (from `b3aa860`). `Package.resolved` = 7 Apple pins; no target references a plugin. | Low | — |
| F-01 | Login always 500 (argon2 m,p,t vs regex m,t,p) | P | `password.logic.ts:112`, `:160-162`; `node_modules/argon2/argon2.cjs:119` `{ m, p, t }`; `probe-run2.log` correct=500, unknown=401. | High (availability); Medium as a security issue | Fails closed. Server-log line not retained. |
| B-06 | Upgrade argon2; no rehash needed | P | Wrong for this app: the regex rejects stored m,p,t hashes before verify runs, so an upgrade alone leaves users locked out. B's test never calls `authenticate()`. | High (merged into F-01) | The 0.45.3 output order is U (no package bytes on disk). |
| F-02 | Global JWT guard crashes on WS | C | `app.module.ts:39`; `jwt-auth.guard.ts:55-56` reads `.headers` on a Socket. | Low (F: Medium) | Fails closed. |
| WS authz | Cross-user subscribe blocked | C | `events.logic.ts:144-156`, `:45-58`; `events.gateway.ts:131-132`. | — | Static only. |
| F-03 | WS auth only at connect | C | `events.gateway.ts:79-108`; `ws-expiry.log` shows a frame after the token expired. | Medium | — |
| F-04 | Refresh ignores account state; uncapped slide | C | `session.logic.ts:156-210`, `:23`; `isActive` is never written false. | Medium | The `isActive` part is latent. |
| F-05 | No rate limiting | C | grep finds no throttle; `flood.log`. | Medium | — |
| F-06 | Append-only audit not enforced | P | `prisma.service.ts:57-83` has no caller; no triggers in `migration.sql`. The live `UPDATE 12` was not retained. `schema.prisma:231-232` `onDelete: SetNull` conflicts with the proposed trigger. | Medium | — |
| F-09 | Enrollment issues no agent credential | P | By design (`servers.service.ts:161-169`). The consume guard omits `expiresAt` (`enrollment.logic.ts:218-220`). | Low (F: Medium) | — |
| F-12 | `/readyz` 200 when degraded | C | `health.controller.ts:41-52`. | Low | Register confidence differs from F's report. |
| F routes | Ownership scoping on all routes | C | 7 public and 13 owner-scoped routes enumerated; `probe-run2.log` shows 9 cross-user attempts, all 404. | — | — |
| F JWT etc. | JWT, refresh, enrollment entropy, CORS sound | C | `token.logic.ts:252`, `:267-281`; `session.logic.ts:26`, `:42-58`; 140-bit enrollment codes. | — | — |
| F tests | 517/517, 79 suites | P | `static-runs.log:38-41` gives the totals, but only with a global tsx (`:5`), and `nest` is not found (`:47`). | — | Logic-only tests. |
| REG-A-07 | ISSUES: A-07 READY_FOR_REVIEW | R | `repository-security-audit.md:227` says "INVESTIGATING (needs owner confirmation)"; `ISSUES.md:31` says READY_FOR_REVIEW. | Medium (governance) | — |
| REG-P0 | P0 evidence in "reconnaissance report" | R | `ISSUES.md:145` cites a report that does not exist in `security/phase-0/` (checked with `ls`). The P0 rows lack the Stage 0B fields. | Low | — |
| REG-dup | Duplicates and severities consistent | P | Pairs with differing severities: F-11/B-02/B-07/P0-008, F-14/B-11, F-11/B-13. B-01 High overstates a latent trigger on the clean tree. | Info | — |
| REG-fields | All findings have the required fields | P | Fields missing in A-03, A-08, A-09, A-10, C-06, E-10 to E-12 and E-13 to E-15 (`fieldcheck.out`). | Info | — |
| COV-refs | Refs, hooks and stash enumerated | C | `for-each-ref`: `main` and the worktree branch at `6757ba7`; `origin/*` at `3182fe4`; no tags or stash; remote-audit has only `main` `b91dc7e`. | — | GitHub-side refs are U. |
| COV-A14 | Agent A 14-point list covered | P | Covered except GitHub server side and SwiftPM plugin enumeration (G found none attached). | Low | — |
| U-1 | Stage 3 and on-chain JS behaviour | U | Requires network. | — | Presume credential theft. |
| U-2 | GitHub audit log, PR refs, Actions, deploy keys | U | Requires network or founder export. | — | Decides P0-003. |
| U-3 | C build3 used a different mount path | U | `build3.log` holds only the Finished line; the rlib hashes differ (consistent with the claim, not proof). | — | — |
| U-4 | argon2 0.45.3 writes m,t,p | U | Only a lockfile entry is on disk (`agent-b/npm-upg/…package-lock.json:1070-1073`). | — | — |

Totals: CONFIRMED 34, PARTIAL 14, REFUTED 4, UNVERIFIABLE 4, NEW 18 (section 4).

## 4. New findings

Each entry gives: description; component; evidence; impact; exploitability; severity; confidence; remediation; verification; status.

### G-01: Loader very probably executed on the founder's Mac on 2026-11-18 via a Cursor auto-run task (Critical)
- **Description.** A different Reconfort repo carried the same fake-font loader with a folder-open task, and Cursor recorded running that task.
- **Component.** Developer machine; `~/Documents/925/ExcecitveProfile/ExecutiveProfile`.
- **Evidence.**
  - Reflog first line: `0000… e6a5a157… 1794996518 +0200 clone: from github.com:Reconfort/ExecutiveProfile.git` (2026-11-18 12:08:38 +0200).
  - `git ls-tree -r e6a5a15`: `.vscode/settings.json` `4492ffd0` (the same blob as NakaApp `2a0714d`), `.vscode/tasks.json` `0d5435ff` with `"runOn": "folderOpen"`, and `public/fonts/fa-solid-600.ttf` `08471e9c` (the same blob as NakaApp; per A it decodes to stage 2 `22292eb1`).
  - Cursor `workspaceStorage/4acbbde6f88595275317caf10fb139c0/workspace.json` points to that folder. Its `state.vscdb` (read with `immutable=1`) contains the keys `workbench.tasks.persistentTasks` and `workbench.tasks.recentlyUsedTasks2`. The sub-reviewer reports that both hold the `eslint-check` task and that this is the only Cursor workspace with any task history.
  - The repo was cleaned at 2026-11-21 02:54:18 (`0b5caad`).
- **Impact.** Stage 2 would fetch stage 3 and run it in a detached `node -i` as the user. Stage 3 is unknown and must be presumed to steal credentials (gh token, SSH keys, browser sessions, `.env` files, Keychain-accessible items). This plausibly explains the attacker's continued push access after 11-21.
- **Exploitability.** Already triggered. Opening the folder in Cursor with automatic tasks allowed was the only action needed.
- **Severity / confidence.** Critical / Medium. The exact Cursor semantics of `recentlyUsedTasks2` and whether a workspace-trust prompt was accepted are unverified.
- **Remediation.**
  - Treat the Mac as compromised from 2026-11-18 12:08.
  - Preserve `state.vscdb`, the repo and the logs.
  - Prefer a forensic image and a clean reinstall.
  - Rotate per G-03.
- **Verification.** Founder confirms whether the workspace-trust prompt was shown or accepted. Run forensic triage (persistence, unexpected binaries, shell history, network logs if any) on an image. Correlate with GitHub security-log sessions and tokens from 2026-11-18 onward.
- **Status.** OPEN.

### G-02: Campaign spans at least 13 Reconfort repos; `Reconfort/Unfazed` re-infected on GitHub after cleanup (Critical)
- **Description.** The same loader was added across many repos in the account, and one repo was re-infected after it had been cleaned.
- **Component.** GitHub account `Reconfort` (and possibly `unfazedxperience`); local clones under `~/Documents`.
- **Evidence.**
  - `git log --all --diff-filter=AD --name-status` shows `init` and/or `.vscode/tasks.json` plus `fa-solid-600.ttf` added in: ExecutiveProfile, StephanieProfile, Creator/Unfazed, AccessSoft-v2, ChapChapBack, ChapChapWeb, Estatify, EstatifyPMS, I-MBank-merchantportal, IshemaAdmin, NILS (delete only), Reconfort and e-PiggyBackedn. All were cleaned between 2026-11-21 02:51 and 02:54.
  - Synth re-check in `~/Documents/Unfazed/Creator/Unfazed`, `origin/main` reflog:
    - `af38da5 -> f5204490 … 1797037490 +0200 fetch -q origin: forced-update`
    - `f5204490 -> 59ecd119 … 1797322071 +0200 fetch -q: forced-update`
  - `git diff --name-status af38da5 59ecd11` gives `A init` and `M .gitignore`, `eslint.config.mjs`, `package.json`, `postcss.config.mjs`.
  - `59ecd11` metadata: parent `2c570db`, author time `1795229460 +0200` (copied from `af38da5`), committer `1796361534 +0000`.
- **Impact.** The attacker retains write access across the account. The live default branches are infected, which exposes collaborators and deploy pipelines (Vercel or CI).
- **Exploitability.** Active. Any clone, pull or deploy of those branches picks up the loader.
- **Severity / confidence.** Critical / High.
- **Remediation.**
  - Lock down the account first: revoke sessions, tokens, OAuth apps and deploy keys.
  - Then audit and restore every repo's default branch.
  - Check deploy histories.
  - Extend Phase 0 containment to all repos.
- **Verification.** Account security-log export. For every repo, compare `git ls-remote` output (taken from a clean machine) against known-clean SHAs. Check deploy logs.
- **Status.** OPEN.

### G-03: Containment and rotation scope must be account-wide and machine-wide (Critical)
- **Description.** The register says only "credential rotation still required". Given G-01 and G-02, the scope must be enumerated explicitly.
- **Component.** All credentials readable as the macOS user; GitHub account.
- **Evidence.**
  - G-01, G-02 and G-04.
  - Global git uses `credential.https://github.com.helper = gh auth git-credential`; the NakaApp remote uses SSH.
  - The re-infection after 11-21 requires a credential that survived the cleanup.
- **Impact.** Rotating only NakaApp secrets leaves the attacker's access path intact.
- **Exploitability.** Ongoing.
- **Severity / confidence.** Critical / Medium.
- **Remediation.**
  - Do this from a clean device, after the Mac is contained.
  - Revoke or rotate: SSH keys; GitHub deploy keys; the gh OAuth grant and all PATs; GitHub web sessions (also re-check 2FA and recovery codes); npm, Docker, Vercel and cloud tokens; every `.env` secret under `~/Documents`; AI-tool tokens (Claude, Cursor, Codex); browser-stored passwords and cookies; Keychain items.
  - Review LaunchAgents and login items.
  - Review collaborators, apps and webhooks on every repo.
- **Verification.** A credential exposure matrix (section 7), with a revocation timestamp per item, checked against the GitHub security log for post-rotation use.
- **Status.** OPEN. Rotation itself needs the founder; Stage 0D approval is required.

### G-04: GitHub OAuth token in plaintext in a Cursor hook log (High)
- **Description.** A GitHub OAuth token (`gho_` type) is stored in plaintext in a Cursor log file.
- **Component.** `~/Library/Application Support/Cursor/logs/20261218T121036/window2/output_20261218T121206/cursor.hooks.workspaceId-8b05b8b52b37c6c9566e318d38b16137.log`.
- **Evidence.**
  - The file exists. `grep -c extraheader` = 1 (synth check; the value was not printed).
  - The sub-reviewer reports captured `ps` output showing `git -c http.extraheader=Authorization: basic <…>` for a clone of another Reconfort repo.
- **Impact.** GitHub write access is this incident's attack path. Command-line tokens are visible to every process running as the user, and this one is now persisted on disk.
- **Exploitability.** Any process or malware running as the user can read the file.
- **Severity / confidence.** High / High.
- **Remediation.** Revoke the gh OAuth grant, purge the log, re-authenticate only after the machine is clean, and stop injecting tokens on command lines.
- **Verification.** The token appears as revoked in GitHub settings, and the log is gone.
- **Status.** OPEN.

### G-05: `authorized_keys` management follows symlinks as root, letting a local user (uid ≥ 1000) become root (High)
- **Description.** The agent rewrites, chmods and chowns `~user/.ssh/authorized_keys` as root without refusing symlinks, so a user can redirect the write to any file.
- **Component.** `agent/crates/agent/src/api/users.rs`: `add_key`, `remove_key`, `ensure_ssh_dir`, `write_owned`.
- **Evidence.**
  - `users.rs:917-919` builds `home/.ssh/authorized_keys` without PathPolicy.
  - `ensure_ssh_dir` uses `dir.exists()`, `set_permissions(dir, 0700)` and `std::os::unix::fs::chown` (follows links), at about `:936`, `:945` and `:949`.
  - `write_owned` uses `OpenOptions` write/create/`truncate(true)` without `O_NOFOLLOW`, then `set_permissions` and `chown(path, uid, gid)` (about `:970-979`). Synth re-read lines 915-980.
- **Impact.** User `alice` runs `ln -s /etc/shadow ~/.ssh/authorized_keys`. The next routine "add/remove key" rewrites `/etc/shadow` and chowns it to `alice`, which gives root.
- **Exploitability.** Requires the manage profile (`install-agent.sh:358-361`: `ProtectHome=no`, `ReadWritePaths=/etc …`, `CAP_CHOWN`/`CAP_DAC_OVERRIDE`) or the sysv fallback (G-06). In the hardened profile the write fails, but `list_keys` still reads through the link (a `/dev/zero` link causes a memory-exhaustion abort).
- **Severity / confidence.** High (Critical if sysv hosts are common) / High (static; not executed).
- **Remediation.** Use `openat` with `O_NOFOLLOW` relative to a home-directory fd, and `fchown`/`fchmod` on the opened descriptors. Refuse when the path is a symlink or not owned by the user. Bound the size of the read.
- **Verification.** A regression test that plants symlinks at both `~/.ssh` and `authorized_keys`.
- **Status.** OPEN.

### G-06: The installer's sysv fallback runs the agent as unconfined root and ignores `--profile hardened` (High)
- **Description.** On hosts without systemd the installer drops every hardening setting, while the app still reports a hardened install.
- **Component.** `macos/ServerOS/Kit/SSH/Resources/install-agent.sh` (embedded copy identical).
- **Evidence.**
  - `install-agent.sh:125-129` sets `INIT=sysv` whenever `/run/systemd/system` is absent (synth re-read).
  - `install_sysv` (about `:372-434`) runs `nohup $BIN serve` with no capability or sandbox restrictions. The profile is read only in `install_systemd`.
  - The app passes `--profile hardened` (`AgentBootstrap.swift:675`) and reports success.
- **Impact.** On non-systemd hosts, every manage-profile risk applies by default (E-05, G-05), while the operator believes the agent is hardened.
- **Exploitability.** Automatic on Alpine-style or container hosts.
- **Severity / confidence.** High / High.
- **Remediation.** Refuse sysv installs, or drop privileges with `setpriv`/`capsh`. Report the effective profile in `SERVEROS-INSTALL-OK` and in the UI.
- **Verification.** An installer test in a non-systemd VM.
- **Status.** OPEN.

### G-07: Local `origin/main` still points at infected `3182fe4` (Medium)
- **Description.** The remote-tracking ref in the main checkout still points at an infected commit.
- **Component.** Main checkout refs (also clone2 and Creator/Unfazed).
- **Evidence.**
  - `git for-each-ref`: `refs/remotes/origin/HEAD` and `origin/main` = `3182fe4`.
  - The merge-base with `6757ba7` is `6f95f01`, so a merge would cleanly add `control-plane/init` and `scripts/utils/*`.
  - Creator/Unfazed `origin/main` = `59ecd11`.
- **Impact.** A pull or an IDE sync would reintroduce the loaders.
- **Exploitability.** A single accidental pull or merge.
- **Severity / confidence.** Medium / High.
- **Remediation.** Disable IDE autofetch and sync now. After GitHub is restored, reset or delete the stale remote-tracking refs and prune the objects (keep `remote-audit.git` as evidence).
- **Verification.** `git for-each-ref` shows the restored SHA.
- **Status.** OPEN.

### G-08: Add Server sends the SSH password before the host-key fingerprint is confirmed (Medium)
- **Description.** The host-key confirmation step happens after authentication has already completed.
- **Component.** `macos/ServerOS/Features/AddServer/AddServerFlow.swift`.
- **Evidence.**
  - Lines 355-410: `pinnedHostKey: nil` (about `:367`), then `try await connection.connect()` (about `:369`), then `isAwaitingHostKeyConfirmation = true` (about `:373`). `confirmHostKey` and `rejectHostKey` (about `:385-395`) run afterwards.
  - `SSHClient.connect` completes userauth (`SSHClient.swift:142-149`, `195`).
- **Impact.** A man-in-the-middle on the first connection captures the root or sudo password even if the user then clicks Reject.
- **Exploitability.** Requires a network position on the first connection.
- **Severity / confidence.** Medium / High.
- **Remediation.** Stop after host-key validation and before userauth, then reconnect once the user confirms.
- **Verification.** A NIO-SSH loopback test asserting that no credentials are sent before confirmation.
- **Status.** OPEN.

### G-09: Service routes accept any unit, including power targets and debug-shell, even under the hardened profile (Medium)
- **Description.** The agent passes any unit name through to systemd, and systemd acts as root regardless of the agent's own sandbox.
- **Component.** `agent/crates/agent/src/api/services.rs`, `systemd/names.rs`.
- **Evidence.**
  - `services.rs:222-228` `unit_name` keeps any suffix, otherwise appends `.service` (synth re-read).
  - Validation in `names.rs:68-93` is syntactic only.
  - Start/stop/restart/reload are Write scope (`api/mod.rs:85-88`).
  - systemd performs the action as root, unconstrained by the agent's sandbox.
- **Impact.** A Write token can start `poweroff.target` or `debug-shell.service`, or stop ssh, firewall or auditd.
- **Exploitability.** Requires a valid Write token.
- **Severity / confidence.** Medium / High (static).
- **Remediation.** Deny-list power, rescue and debug units and the agent's own unit. Require Admin to stop security services.
- **Verification.** Unit tests on the deny-list.
- **Status.** OPEN.

### G-10: `check-safety.py` locks in CAP_DAC_READ_SEARCH and would also accept CAP_DAC_OVERRIDE in the hardened unit (Medium)
- **Description.** The CI safety check came in with the capability change and enforces it, instead of guarding against it.
- **Component.** `scripts/check-safety.py` `check_agent_can_read_files`; `install-agent.sh:338`.
- **Evidence.**
  - `check-safety.py:471`: `if "CAP_DAC_READ_SEARCH" in first or "CAP_DAC_OVERRIDE" in first:` (synth re-read).
  - Both the check and the capability arrived in `2a0714d` (`git diff 6f95f01 2a0714d`).
  - The docs (`install-agent.sh:83-84`, `AgentBootstrap.swift:212`) still say the agent runs with no capabilities.
- **Impact.** CI would fail if someone removed the read-everything capability, and it would silently pass a full DAC bypass in the "hardened" unit. This arrived in an attacker-pushed commit.
- **Exploitability.** Needs a future change, but it removes a control.
- **Severity / confidence.** Medium / High.
- **Remediation.** Make the base unit's bounding set exactly `CAP_DAC_READ_SEARCH` (with explicit founder sign-off) or empty, never `CAP_DAC_OVERRIDE`. Fix the docs. Include this in the A-07 sign-off.
- **Verification.** `check-safety.py` fails on an injected `CAP_DAC_OVERRIDE`.
- **Status.** OPEN.

### G-11: Local `.derived` ServerOS.app bundles the agent with no independently pinned digest (Low; downgraded from Medium)
- **Description.** A locally built copy of the app already bundles the agent binary, and nothing outside the bundle pins its expected hash.
- **Component.** `/Users/creator/Documents/Unfazed/Products/NakaApp/.derived/Build/Products/Debug/ServerOS.app`.
- **Evidence.** The bundled `serveros-agent-linux-x86_64` has sha256 `5718477d…69cc` (synth check). `.derived/` is gitignored.
- **Impact.** Running this app pushes the binary to servers and runs it as root. Its bytes are reproduced from `6757ba7` source, so the residual risk is A-07 (source trust) and C-01 (no external pin).
- **Exploitability.** Low.
- **Severity / confidence.** Low / High.
- **Remediation.** Do not enroll real servers until A-07 is signed off and C-01 is fixed. Rebuild `.derived` afterwards.
- **Verification.** A pinned digest exists in source, and the app refuses on mismatch.
- **Status.** OPEN.

### G-12: Unexplained metadata changes in the inherited set (Low)
- **Description.** The inherited files include signing and file-mode changes with no recorded reason.
- **Component.** `macos/ServerOS.xcodeproj/project.pbxproj`, `scripts/check-all.sh`, `pg_roles.json`.
- **Evidence.**
  - `git diff 6f95f01 6757ba7` changes `CODE_SIGN_IDENTITY[sdk=macosx*]` from `"Apple Development"` to `"-"` (2 occurrences).
  - `git diff --summary` shows `mode change 100755 => 100644 scripts/check-all.sh`.
- **Impact.** Release signing is weakened, and the changes may be fingerprints of foreign tooling.
- **Exploitability.** n/a.
- **Severity / confidence.** Low / Medium.
- **Remediation.** Add these to the A-07 sign-off. Restore signing for release builds and the 755 mode.
- **Verification.** Diff review.
- **Status.** OPEN.

### G-13: A missing stored host-key fingerprint silently means trust-on-first-use (Low)
- **Description.** A server credential without a stored fingerprint connects to any host key.
- **Component.** `HostKeyVerifier.swift`, `ServerCredential.swift`, `ServerTunnel.swift`.
- **Evidence.** `HostKeyVerifier.swift:58` maps nil or empty to `nil`; `:90` sets `isFirstUse` when the pin is nil; `ServerCredential.swift:60` declares the field optional; `ServerTunnel.swift:63` passes it through.
- **Impact.** Fails open for legacy or corrupted Keychain items.
- **Exploitability.** Low.
- **Severity / confidence.** Low / High.
- **Remediation.** Treat a nil pin on an existing server as an error that requires re-confirmation.
- **Verification.** A unit test.
- **Status.** OPEN.

### G-14: Control-plane server update silently clears the stored host-key fingerprint (Low)
- **Description.** An update that omits the fingerprint writes null, and the next heartbeat re-pins without any change event.
- **Component.** `control-plane/src/servers/*`.
- **Evidence.**
  - `servers.schemas.ts:19` declares `hostKeyFingerprint` as `nullish()`.
  - `servers.service.ts:129-132` writes `normalised.value`.
  - `:230` re-pins with `row.hostKeyFingerprint ?? observedFingerprint`.
  - `servers.logic.ts:279-281` `isHostKeyChanged(null, x)` returns false.
  - This contradicts the code comment "never silently overwrites" (synth re-read).
- **Impact.** The integrity of the control plane's host-key history is lost. The Mac's own pin is unaffected.
- **Exploitability.** Requires an owner request with a partial body.
- **Severity / confidence.** Low / Medium.
- **Remediation.** Keep the stored value unless one is explicitly supplied. Audit every clear or change.
- **Verification.** A regression test.
- **Status.** OPEN.

### G-15: Agent F's server-side and psql evidence was not retained (Low, process)
- **Description.** Several of Agent F's "live" observations exist only as unsaved console output.
- **Component.** `/private/tmp/claude-501/s/729264484915/scratchpad/agent-f/`.
- **Evidence.** A grep for `'authorization'`, `not an Argon2id hash`, `UPDATE 12` and `PayloadTooLargeError` outside source files finds nothing.
- **Impact.** The live parts of F-01, F-02, F-06, F-08 and F-13 cannot be checked independently. The code supports each mechanism.
- **Exploitability.** n/a.
- **Severity / confidence.** Low / High.
- **Remediation.** Save app stdout/stderr and psql transcripts on re-verification.
- **Verification.** The files exist and are cited.
- **Status.** OPEN.

### G-16: Required Phase 0 files are missing, and the spec names the plan file inconsistently (Low, governance)
- **Description.** Several files the spec requires do not exist, and the decisions taken so far are not recorded in a decisions log.
- **Component.** `security/`.
- **Evidence.**
  - `ls security/phase-0/` has no `remediation-plan.md` (spec §4) / `REMEDIATION-PLAN.md` (§8), `DECISIONS.md`, `incident-report.md` or `FINAL-REPORT.md`.
  - `security/SECURITY.md` is absent.
  - There is no credential exposure matrix.
  - The B-06 merge and the P0-004 and P0-006 re-ratings are recorded only inline in ISSUES.md.
- **Impact.** Stage 0D cannot start under the spec's own rules, and decisions are not traceable.
- **Exploitability.** n/a.
- **Severity / confidence.** Low / High.
- **Remediation.** Pick one plan filename (record the choice in DECISIONS.md) and log the re-ratings there.
- **Verification.** `ls`.
- **Status.** OPEN.

### G-17: Pirated-software patcher installed (alternative infection vector) (Low)
- **Description.** A pirated-software patcher is installed on the Mac.
- **Component.** Developer machine.
- **Evidence.** `ls ~/Applications` shows `Adobe Zii 2021 6.0.7.app`.
- **Impact.** Patchers like this are a known macOS malware channel. Machine-integrity conclusions should not rest only on this incident's IOCs.
- **Exploitability.** Unknown.
- **Severity / confidence.** Low / Medium.
- **Remediation.** Remove it, and factor it into the reinstall decision.
- **Verification.** Forensic triage.
- **Status.** OPEN.

### G-18: Secret validation accepts low-entropy secrets (Informational)
- **Description.** The control plane's secret validation checks only length and placeholder patterns, not randomness.
- **Component.** `control-plane/src/config/env.logic.ts:49-65`.
- **Evidence.** Validation checks length and a placeholder regex. The test fixture uses `'J'.repeat(48)` (`env.logic.test.ts:11-12`).
- **Impact.** An HS256 key could be guessable if an operator chooses a weak one.
- **Exploitability.** Depends on the operator.
- **Severity / confidence.** Informational / High.
- **Remediation.** Add an entropy or distinct-character check.
- **Verification.** A unit test.
- **Status.** OPEN.

## 5. Corrections required to ISSUES.md / PROGRESS.md

1. **ISSUES.md:31 (A-07).** Change "37" to "33". Change the status to `INVESTIGATING` (founder sign-off), matching `repository-security-audit.md:227`. Add the scope: CAP_DAC_READ_SEARCH (`install-agent.sh:338`), the `check-safety.py:471` lock-in (G-10), `DatabaseProvisioner.swift`, and the pbxproj signing and `check-all.sh` mode changes (G-12).
2. **ISSUES.md:10 (P0-004).**
   - Replace "Not malicious" with: "Binary is bit-for-bit the `6757ba7`/`2a0714d` agent source plus the toolchain (C). Safety depends on the A-07 sign-off and E's source review."
   - Keep High, and keep "unfit to ship" (C-01, C-02).
3. **ISSUES.md:11 (P0-005).**
   - Re-rate to Critical (probable compromise) and re-scope to the whole machine. Cite G-01.
   - Note that `kern.boottime` is 2026-12-10, so the 12-18 live checks cannot cover November.
   - Status: INVESTIGATING.
4. **ISSUES.md:12 (P0-006).** Re-rate to High. Remove "the only infected trees ever on disk were cleaned on 2026-11-21 … residual risk only". Other Reconfort repos' infected trees were on disk and one was probably executed (G-01).
5. **ISSUES.md:13 (P0-007).** Rewrite: "`5834a8a` keeps `init` and **replaces** the prisma loader with the `0xa56f`/`new Function` variant (blob `95b930c0`), triggered by `npm install`/`postinstall`." Re-rate to Critical. Mark the `3182fe4` row in the BRIEF commit table as stale.
6. **ISSUES.md:15 (P0-009).** Add: "Stage 2 `22292eb1` covers only `init` and the fake font. The prisma (`0x3b15`, `0xa56f`) and `session.py` (`0x87ee`) loaders execute other on-chain JavaScript, which was never retrieved, so their behaviour is unknown." Status: INVESTIGATING.
7. **ISSUES.md P0-003 / A-05.** Restate the attribution fingerprint as: author identity and time copied from the last push, a `+0000` committer timezone, and metadata reused across re-obfuscations. Mark "committer = push second" as NakaApp-only, since it does not hold for `Reconfort/Unfazed` `59ecd11`.
8. **ISSUES.md:36 (trusted-revision verdict).** Add these conditions: the A-07 sign-off (33 files); G-10 resolved; local `origin/*` refs handled (G-07). Restate it as "trusted source revision, not trusted artifact until rebuilt and pinned."
9. **ISSUES.md:145.** Commit the reconnaissance report under `security/phase-0/`, or expand P0-001..009 with the Stage 0B fields.
10. **Severity reconciliations.**
    - F-02 to Low; F-09 to Low.
    - F-01: keep High, but label it availability and enumeration. Replace B-06's "no rehash migration required" with "accept both parameter orders and rehash on login".
    - B-01 to Medium, or fold it into A-02.
    - Merge F-11/B-02/B-07/P0-008, F-14/B-11 and F-11/B-13 into single entries.
    - Align D-06 (ISSUES says Medium, D's report says Informational) and F-12 confidence with the reports.
    - E-05: add the sysv note (High on sysv hosts).
11. **Add G-01 to G-18** to ISSUES.md.
12. **PROGRESS.md.**
    - Add the DoD table (section 6).
    - Extend containment to every Reconfort repo and the machine (G-02, G-03).
    - Add an "account lockdown before force-restore" step.
    - Mark independent review DONE (this file).
    - Record that no stage is complete.
13. **Create DECISIONS.md** recording the B-06 merge, the P0-004 and P0-006 re-ratings (as reversed here), and the plan-filename choice.

## 6. Coverage vs the 14 deliverables and the Definition of Done

| # | Deliverable | Status | Evidence |
|---|---|---|---|
| 1 | Repository audit | PARTIAL | A report; A-07 open; GitHub server side U |
| 2 | Incident remediation | PARTIAL | Local clean; GitHub `b91dc7e` and `Reconfort/Unfazed` `59ecd11` infected; no plan |
| 3 | Credential rotation | NOT_STARTED / BLOCKED | No exposure matrix; G-03 |
| 4 | Dependency audit | PARTIAL | B done; remediation not done |
| 5 | Build environment verification | PARTIAL | C §2; control-plane build fails (F §2.1); no pinned toolchains |
| 6 | Agent rebuild | PARTIAL | Reproducible candidate `0d2d39a5…` (bookworm, glibc 2.34) not approved |
| 7 | Checksum verification | PARTIAL | Manual hashes; C-01 open |
| 8 | Bundled replacement | NOT_STARTED | Needs Stage 0D approval |
| 9 | macOS failing test | PARTIAL | Explained (D §5); fix and regression test not applied |
| 10 | Rust tests | PARTIAL | fmt and clippy FAIL; 75 silent skips; E-00 |
| 11 | NestJS tests | PARTIAL | 517 logic tests with global tsx; build fails |
| 12 | E2E | NOT_STARTED | — |
| 13 | Security docs | NOT_STARTED | No `security/SECURITY.md` or `incident-report.md` |
| 14 | Build verification docs | NOT_STARTED | `docs/BUILD-VERIFICATION.md` last changed 2026-09-13 |

Definition of Done: 3 of 26 met, plus this review.

| DoD item | Status |
|---|---|
| Repository audit | Partial |
| Incident scope documented | Partial: now known to be account-wide and machine-wide (G-01, G-02) |
| Malicious components remediated | Partial: local only |
| Persistence checks | Partial: cannot cover November (boot 12-10) |
| Credential exposure assessment | Not started (section 7 is a start) |
| Approved rotations verified | Blocked |
| Dependency audit | Partial |
| Build environment documented | Partial |
| Clean builds verified | Not met (control-plane build) |
| Linux agent rebuilt from trusted source | Partial |
| Artifact provenance recorded | Partial |
| SHA-256 checksums verified | Partial |
| Bundled binary replaced | Not started |
| macOS failure resolved or explained | **Done** |
| Complete macOS suite passes | **Done** (257/257) |
| Rust fmt and static analysis | Not met (FAIL) |
| Rust workspace tests | Partial |
| NestJS tests | Partial |
| NestJS boots | Partial |
| Migrations verified | **Done** (`migrate.log:8,16,21`) |
| E2E | Not started |
| CI operational | Not started |
| Security docs | Not started |
| Build verification docs | Not started |
| Independent security review | Done (this file) |
| No unresolved critical findings | **Not met**: P0-001, P0-002, P0-003, P0-005, P0-007, A-05, G-01, G-02, G-03 |

## 7. Credential-exposure assessment and what cannot be concluded

**Can be concluded (evidence above):**
- A loader very probably ran as the user on 2026-11-18 from about 12:09 +0200 (G-01).
- The attacker kept GitHub write access after the 2026-11-21 cleanup, as shown by the forced updates of `Reconfort/Unfazed` fetched on 12-12 and 12-15 (G-02).
- A gh OAuth token is stored in plaintext on disk (G-04).
- Neither NakaApp clone checked out an infected tree after 11-21 (reflogs).
- The NakaApp main checkout shows no `node_modules`, `.tmp` or prisma 7.10.0 npm-cache entries.

**Presumed exposed (anything readable as the user since 2026-11-18):**
- SSH private keys;
- the gh OAuth grant and any PATs;
- git credential-helper output;
- browser cookies and saved passwords;
- `.env` files under `~/Documents` (all projects);
- npm, Docker, Vercel and cloud CLI tokens;
- AI-tool tokens (Claude, Cursor, Codex);
- user-accessible Keychain items;
- NakaApp agent enrollment secrets and Mac-held server credentials, because the Mac mints every agent scope (see E-05 note). This makes every server enrolled from this Mac potentially reachable.

Paths only; no values were recorded.

**Cannot be concluded:**
- What stage 3, or the prisma and `session.py` on-chain payloads, actually read, exfiltrated or persisted (U-1).
- Whether the 2026-11-15..21 NakaApp exposure window included any execution.
- Whether the attacker's access is via token, session cookie, SSH key or OAuth app (U-2; needs the GitHub security log).
- Whether any persistence survived the 2026-12-10 reboot. Live checks found none, but they cover only the current boot, and a stage-3 implant need not use the listed locations.
- Whether the pirated patcher (G-17) is an independent compromise.

## 8. Incomplete evidence and open questions

1. GitHub security-log export for the whole account: pusher identity and IP for `5834a8a`, `3182fe4`, `b91dc7e`, `f520449` and `59ecd11`; active sessions, OAuth apps, PATs and deploy keys.
2. The founder should confirm whether Cursor showed or accepted a workspace-trust or automatic-tasks prompt when opening ExecutiveProfile on 2026-11-18.
3. Live default-branch state of all ~13 affected repos and their deploy targets (Vercel or CI).
4. The founder's original pre-amend NakaApp commit does not exist anywhere, so the authorship of the 33 inherited files is inferred, not proven.
5. `3182fe4` is absent from `remote-audit.git`, so only `b91dc7e` was checked on the remote side. Neither has any `init` blob at `6757ba7`.
6. The partial clones (clone2 and Creator/Projects) prevent blob-level inspection of their infecting files without network access.
7. Not reviewed: other VS Code forks (a "Grok Build" Cursor-fork process was seen in `ps`), Claude Desktop and Codex logs from 11-15 to 11-21, and Cursor logs before 12-06 (deleted).
8. Not done: a full line-by-line audit of the 2,584 inherited added lines; a panic-site audit (release uses `panic=abort`); a review of the Docker, pg and systemd wire parsers.
9. Unverified: argon2 0.45.3 output order (U-4); C build3 mount path (U-3).
10. Static only, not reproduced: G-05, G-08 and G-09; whether D-Bus StartUnit succeeds from the hardened unit.
