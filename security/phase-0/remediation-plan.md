# Phase 0 — Stage 0C remediation plan (NakaApp)

Status: **DRAFT — awaiting founder approval.** Nothing in this plan has been executed.
Author: lead agent. Date: 2026-12-18 (revision 2, after independent coverage and safety review). Input: `ISSUES.md` (authoritative register), Agent A–G deliverables.

> **Push request on hold (2026-12-18).** The founder asked on 2026-12-18 to push this Phase 0 work to GitHub. That push is **on hold until the G2 conditions are met** (section 1). The push target is `Reconfort/NakaApp`, the compromised account (P0-003/A-05), and the only machine holding the work is the founder's Mac (P0-005, presumed compromised). Pushing now would put a fresh GitHub credential on that Mac and write to an account whose unknown pusher (U-2) still has not been identified. Current state: the Phase 0 audit files and the first draft of this plan are committed locally on branch `claude/serveros-architecture-spec-be5f14` (`ff2a9a8`, on top of `6757ba7`). That commit has **not** been pushed: no remote-tracking ref contains it. Later revisions of this plan are uncommitted working-tree changes.

## 0. Scope

- **In scope:** the `Reconfort/NakaApp` repository (macOS app, Rust agent, NestJS control plane, scripts, build and CI), its GitHub `main`, its local clones, and the credentials that NakaApp itself uses.
- **Out of scope for now (founder decision, 2026-12-18):** the other ~24 repositories in the account-wide table (Cinemify L-01, Woodie, Condense, UnfazedWeb, Reconfort/Unfazed, IconPortfolio, …) and the two other GitHub accounts. Their findings, including the account-wide Criticals G-02 and L-01, stay open in `ISSUES.md` and are **not** remediated by this plan.
- **Out of scope, founder-owned, but relevant here:** G-17 (pirated Adobe Zii patcher with elevated rights on the Mac). It is not a NakaApp code issue, but it lowers trust in the Mac further and is an extra reason for the clean reinstall in WS-0.4.
- **What cannot be scoped out:** the founder's Mac (P0-005) and the `Reconfort` GitHub account (P0-003) are shared by every repo, NakaApp included. Their containment is a precondition of this plan, not an optional extra (section 3, WS-0). This matches DECISIONS.md ("The Mac (P0-005) and `Reconfort` account (P0-003) remain preconditions").

## 1. Gates and approval model

| Gate | Unlocks | Condition | Who approves |
|---|---|---|---|
| **G0 — Plan approved** | Nothing executes before this | Founder approves this document (whole or per workstream) | Founder |
| **G1 — Offline code work** | WS-2…WS-8 code changes in an isolated local worktree off `6757ba7`. **No push. No real servers.** Network use limited to the allowed list below | G0; WS-0.6 done (IDE auto-tasks off, workspace trust on); founder grants the **explicit exception** described below | Founder |
| **G2 — Push / restore GitHub** | WS-1.4 early restore of `main`, any later push of fix PRs | (a) WS-0 0.1–0.3 done, **including** the repo-level persistence review in 0.1; (b) durable off-Mac full mirror of every remote ref taken and hashed (WS-1.0); (c) U-6 inventory recorded; (d) **either** WS-0.4 Mac treatment done (clean reinstall or confirmed triage), **or** the founder pushes from the clean device with a short-lived, fine-grained token scoped to `Reconfort/NakaApp` (contents write only), revoked immediately after the push. Never put a new GitHub credential on the current Mac before 0.4 | Founder, per push |
| **G3a — Build agent candidate** | WS-3.1–3.3 on an isolated branch only (no merge, no ship) | A-07 sign-off (1.1), Agent E source verdict, G-05/G-06/E-03 fixed (4.1–4.3), 9.1 or 9.2 available for amd64 builds | Founder |
| **G3b — Merge and ship agent binary** | Merging WS-3 to `main`, enrolling any real server | 3.2 pin in place, C-04 fixed (3.3), 9.3 independent review of WS-3/WS-4 done, reproducible build matched on at least one off-Mac host (9.2 VM or WS-7 CI runner) | Founder |
| **G4 — Phase 0 done** | Production use | Definition of Done (spec §9), no unresolved Critical, Highs resolved or risk-accepted in writing | Founder + independent reviewer |

**G1 is an explicit founder exception to the spec rule**, not a relaxation of a DECISIONS.md rule. Spec §4 Stage 0C says: "Do not start remediation while a critical finding remains unexplained." DECISIONS.md records the same rule with "Spec §4" as its basis. If the founder approves G1, a superseding entry is **to be recorded in DECISIONS.md on founder approval**. It names the Criticals still unexplained or uncontained and limits the scope as follows:

- **Still unexplained or uncontained when G1 opens:** P0-003 / A-05 / P0-007 (who pushed `3182fe4`, `b91dc7e`, `5834a8a`, and with which credential; U-2); P0-005 / G-01 (what ran on the Mac; U-1); G-03 (account- and machine-wide containment, NakaApp part in WS-0).
- **Carved out by the NakaApp-only scope decision:** G-02 and L-01. They stay open, are recorded as out of scope with founder risk ownership, and are not blockers for G1. They are blockers for declaring Phase 0 complete account-wide (section 7).
- **Why offline, push-free work is still acceptable:** G1 work writes only to a local isolated worktree. It does not touch GitHub, real servers or production credentials, and every change is re-reviewed (9.3) before it can reach `main` via G2. The attacker's known access is to the GitHub account and possibly to the Mac. Local edits do not widen either. The residual risk is tampering on the Mac, which 9.3 review and the off-Mac build check (G3b) are designed to catch.
- **Allowed network actions under G1, nothing else:** (1) `npm ci --ignore-scripts` / lockfile generation from `registry.npmjs.org` **inside an isolated container** with no host mounts other than the worktree copy (2.4); (2) pulling digest-pinned container images already named in this plan (`rust:1.95.0-bookworm@sha256:6258907a…`, the compose images in 2.8); (3) `rustup` installing the pinned toolchain 1.95.0 (2.6). No `npm install` on the host, no `git push`, no `gh` writes, no new GitHub credential.
- **Lockfile trust:** the lockfile is generated in the isolated container (or on the clean machine after 0.4), never on the Mac host, and diffed against Agent B's scratch baseline (307 packages, all `registry.npmjs.org`, integrity present) before it is committed. Any added, removed or re-sourced package needs an explanation in the PR.

Every operationally disruptive action is listed in section 6 and needs its own yes.

## 2. Findings disposition

### 2.1 Confirmed findings in scope (by severity)

**Critical**
| ID | Summary | Disposition |
|---|---|---|
| P0-001 / A-01 | `control-plane/init` loader on GitHub `main` (`b91dc7e`), run by npm `build`/`start` | WS-0.7 interim private/archive; WS-1.4 early restore; WS-2 guard |
| P0-002 / A-02 / A-04 (+B-12) | `prisma.config.ts` line-22 loader (runs on `npm install`); `scripts/utils/session.py` loader | WS-1.4 restore; WS-2.1 remove `postinstall`, guard first |
| A-03 | `.vscode/tasks.json` `runOn: folderOpen` → fake font | WS-0.6; WS-1.4; WS-2.5 guard |
| P0-003 / A-05 | Unauthorised push access to `Reconfort/NakaApp` | WS-0 (founder) |
| P0-007 | `5834a8a` rewrite swaps in `0xa56f…` loader; pusher unknown | WS-0.2 log review; WS-1.4 |
| P0-005 / G-01 | Probable execution on the Mac 2026-11-18 (via ExecutiveProfile) | WS-0 (founder) — shared precondition |
| G-03 | Containment must be account- and machine-wide | WS-0 (NakaApp-relevant part only) |

**High**
| ID | Summary | Disposition |
|---|---|---|
| P0-004 / A-06 (+B-08) | Bundled binary: provenance proven, but glibc 2.39 and no pinned digest. A-06 ("binary replaced in attacker commit") is the same issue and inherits P0-004's re-rating Critical → High (DECISIONS.md) | WS-3 |
| P0-006 | Five untraceable `npm start` runs in December | WS-0 (covered by Mac treatment); ACCEPTED_RISK candidate if Mac is reinstalled |
| P0-009 | Stage 2 decoded; stage 3 unknown | Informs WS-0 (presume credential theft); no code action |
| G-04 | GitHub token in plaintext in a Cursor log | WS-0.3 (revoke, then delete log after evidence copy) |
| C-01 | App trusts whatever binary it bundles; auto-upgrade; root install | WS-3 |
| E-00 | Audit's privileged container wiped the Rosetta binfmt handler; all amd64 containers fail (operational, caused by this audit) | WS-9.1 (Docker Desktop restart, approval item 5). Blocks amd64 builds and verification for WS-3 and WS-4 |
| E-03 | Read scope can read host keys, `privkey.pem`, `~/.ssh/*.pem` | WS-4.3 |
| G-05 | `authorized_keys` symlink following → local user to root | WS-4.1 |
| G-06 | sysv fallback ignores hardened profile | WS-4.2 |
| F-01 (+B-06) | argon2 0.45.1 hash format breaks every login | WS-5.1 |

**Medium**
| ID | Summary | WS |
|---|---|---|
| A-07 | 33 inherited files need sign-off (incl. G-10, G-12) | WS-1.1 |
| G-07 | Local `origin/main` = infected `3182fe4` | WS-1.5 |
| G-08 | SSH password sent before host key confirmed | WS-6.1 |
| G-09 | Service routes accept any unit | WS-4.4 |
| G-10 | `check-safety.py` locks in CAP_DAC_READ_SEARCH, accepts CAP_DAC_OVERRIDE | WS-1.1 decision / WS-4.5 |
| P0-008 / B-02 / F-11 / B-07 | No lockfile; undeclared/unused deps; toolchain cannot build | WS-2 |
| B-01 | Root `postinstall: prisma generate` (re-rated Medium by G) | WS-2.1 |
| B-09 | `check-no-deps.sh` and CI cited but missing | WS-2.6 / WS-7 |
| C-02 | glibc 2.39 requirement vs documented support | WS-3 |
| C-04 | Download install path trusts same-host checksum, any scheme, `--allow-unverified` | WS-3.3 |
| C-05 | No `rust-toolchain.toml`, no `--locked` | WS-2.6 |
| E-01, E-02 | Pre-auth upload spooling; slow-trickle slot exhaustion | WS-4.6 |
| E-04, E-05, E-06 | Read bypasses env reveal; Write root-equivalent under manage; Write can rewrite audit log | WS-4.7 |
| E-13 | 75 silent test skips; fmt/clippy not gated | WS-4.9 / WS-7 |
| F-02, F-03, F-04, F-05, F-06, F-09 | Global JWT guard crashes on WS handlers; WS auth only at connect; refresh ignores deactivation / no cap; no rate limiting; append-only guard unused; enrollment issues no agent credential | WS-5 |
| D-06 | Keychain data-protection path untested | BLOCKED (signing team) |

**Low / Informational** — handled in the workstream named: A-08 CRLF (WS-1.2), A-09 `.gitignore` (WS-1.2), D-01 stale logs/doc (WS-1.3, WS-8), B-03 zod, B-04 multer, B-05 Prisma CLI in prod, B-13 engine env overrides (WS-2), B-10 Swift resolution, D-04 `-skipPackagePluginValidation` (WS-2.7), B-11 compose by tag (WS-2.8), F-07, F-08, F-10, F-12, F-13, G-14 (control-plane part), G-18 (WS-5), E-07…E-12, E-14, E-15 (WS-4.8), G-11 (WS-3.2), G-12 (WS-1.1), G-13, G-14 (macOS part), D-02, D-03, D-05 (WS-6), G-15, G-16 (WS-8), F-14 (WS-8, note only), G-17 (out of scope, founder; see §0 and WS-0.4).

**Informational, no action (evidence only):** A-10 (full scan of `6757ba7` clean; basis of the trusted-revision verdict used by WS-1), C-03 (three reproducible bookworm builds → `0d2d39a5…`; basis of WS-3.1), C-06 (two binary blobs in history; corrects BRIEF, see §2.2), F-15 (clean `control-plane/` tree at `6757ba7` confirmed; basis of WS-1 restore). **Merged:** B-08 → P0-004, B-12 → A-04 (as recorded in `ISSUES.md`).

### 2.2 False positives and corrected claims

| Item | Original claim | Why it is false / corrected | Evidence |
|---|---|---|---|
| P0-005 (first version) | "No execution traces on the Mac" | Refuted by G-01: Cursor recorded the folder-open task in ExecutiveProfile on 11-18; live checks could not see November (boot 12-10) | `independent-security-review.md` §3, lead re-verification |
| P0-007 (first version) | "`5834a8a` removes fonts, keeps `init`" | Incomplete: it also swaps in the upgraded prisma loader (`95b930c0`) | `git diff --raw 2a0714d 5834a8a` |
| BRIEF commit table | "One binary blob in every commit" | Two blobs: `7207169b` (pre-incident) and `0d519dd5` (from `2a0714d`) (C-06) | Agent A, lead re-derivation |
| P0-004 as "malicious binary" | Attacker-supplied binary | Rebuilds bit-for-bit (`5718477d…`) from `6757ba7` source with official rustc 1.95.0 / Ubuntu 24.04. Not a malicious *build*; safety still depends on source review (A-07, E) | Agent C, lead re-hash |
| E-00 `python3.11` binfmt handler (only this sub-claim) | Possible attacker persistence in Docker VM | Registered by systemd-binfmt inside Agent E's own Debian container; side effect of this audit. The E-00 finding itself (broken amd64 emulation) is real and stays High in §2.1 | Agent E, lead check |
| PID 98856 node process | Possible stage-3 `node -i` | Orphaned Cinemify Nx dev server from a clean worktree; no `node -i`; only loopback connections | Lead live check |
| B-06 "existing hashes still verify" | Low severity | Superseded by F-01: strict format regex makes every login fail | `password.logic.ts:112`, `argon2.cjs:119` |
| D-02 historical test failure | Product bug | Stale test expectation (`psql ` matched `command -v psql`); not reproducible; 257/257 pass | Agent D |
| REG-A-07, REG-P0 | Register status / evidence pointer | Governance errors in the register, corrected | G §3 |

### 2.3 Unknowns requiring investigation

| ID | Unknown | How it gets resolved | Blocks |
|---|---|---|---|
| U-1 | What stage 3 did on the Mac (P0-009) | Not resolvable statically; presume credential theft and act on that | Nothing — WS-0 assumes worst case |
| U-2 | Who pushed `3182fe4`, `b91dc7e`, `5834a8a`; via which credential | `Reconfort` security log + audit log export (founder, 0.2) | G2 |
| U-3 | Whether any real servers ever received the bundled agent or an HMAC secret | Founder states which servers were enrolled, if any | 0.5a exposure matrix; G3b |
| U-4 | argon2 0.45.3 output order (`m,t,p`?) | Verified by a real hash in WS-5.1 test before upgrade lands | WS-5.1 |
| U-5 | Whether the prisma (`0xa56f…`) and `session.py` (`0x87ee…`) payloads behave like the decoded `init` one | Static decode by Agent A in an isolated scratch dir (optional; does not change remediation) | Nothing |
| U-6 | Live state of NakaApp's non-`main` refs and repo settings on GitHub: branches, tags, `refs/pull/*`, forks, Actions workflows on any ref, Actions secrets and variables, environments, self-hosted runners, deploy keys, webhooks, installed GitHub Apps | Founder lists read-only from the clean device during 0.1 (web UI or `gh api` with a read-only token); inventory recorded in DECISIONS.md | **G2** (must be recorded before any ref change) |
| U-7 | Whether D-Bus StartUnit works from the hardened unit; G-05/G-08/G-09 dynamic reproduction | Disposable Linux VM (WS-9.2) | WS-4 verification |

## 3. Workstreams and actions

Owner key: **A** repository, **B** dependencies, **C** build/artifacts, **D** macOS, **E** Rust agent, **F** control plane, **G** independent reviewer, **L** lead, **FO** founder. One owner per change; each code change on its own branch in an isolated worktree off `6757ba7` (after 1.2/1.3 and 4.9 land, branches start from that base).

**Shared-file ownership (serialized, one owner each):**
- `macos/ServerOS/Kit/SSH/Resources/install-agent.sh` and its generated twin `macos/ServerOS/Kit/SSH/InstallScriptEmbedded.swift` (carries `embeddedChecksum`, header "GENERATED FILE — DO NOT EDIT", produced by `scripts/embed-install-script.py`): **owner E**, in the order 4.2 → 4.5 → 3.3. After **each** change, E regenerates `InstallScriptEmbedded.swift` with `scripts/embed-install-script.py` and checks that `embeddedChecksum` equals the SHA-256 of the new `install-agent.sh`. The embed script runs only in the isolated worktree after G1, and only after it has been reviewed and signed off as one of the inherited files (1.1). It is not run before then.
- `control-plane/package.json`, `control-plane/package-lock.json` (new), `control-plane/docker-compose.yml`: **owner B**. 1.2 (owner A, CRLF of `control-plane/package.json`) lands first and every B and F branch rebases onto it. The 5.7 Redis decision is made before 2.2. WS-5 dependency additions (`@nestjs/throttler` in 5.2, `helmet` in 5.6) are queued as B changes after 2.4. **Single documented exception:** the argon2 bump is owned by F in 5.1 (it must land with the verify-both-orders change and the real-hasher test). F's manifest and lockfile change lands after 2.4, and its lockfile is regenerated in the isolated container and diffed like 2.4.
- Everything else under `macos/` (including 4.2's UI part, 3.2, 6.1, 6.2): **owner D**, serialized.

### WS-0 — Containment (founder; precondition)

| # | Action | Owner | Depends on | Regression risk | Verification |
|---|---|---|---|---|---|
| 0.1 | From a clean device, secure the `Reconfort` GitHub account: password, 2FA, sign out all sessions, revoke PATs, OAuth apps, gh CLI grant, SSH and deploy keys; review collaborators. **Also review NakaApp repo-level persistence:** webhooks, installed GitHub Apps, Actions secrets and variables, environments, self-hosted runners, workflow files on every ref, deploy keys. Remove anything unknown; rotate or delete Actions secrets before WS-7. Record the U-6 inventory. *Recommendation, separate founder decision (not a precondition under the NakaApp-only scope):* do the same for the two other accounts the Mac touched, unless they have write access to `Reconfort/NakaApp`, in which case they become part of this item | FO | — | Founder's own tooling loses access until re-authorised | Sessions list shows only the clean device; token, key, app and webhook lists match the recorded inventory; no unknown runners |
| 0.2 | Export the security log and the `Reconfort/NakaApp` audit log; share the export file (not credentials) with L | FO | 0.1 | None | L reads the export and records the pusher/credential for `3182fe4`, `b91dc7e`, `5834a8a` (U-2) or states it is not determinable |
| 0.3 | Revoke the token in the Cursor log (G-04); after evidence copy, delete that log | FO | 0.1 | None | Token absent from the account's token list; API call with it rejected (founder checks; L never reads the value) |
| 0.4 | Decide Mac treatment: evidence image, then clean reinstall (recommended) or forensic triage. G-17 (pirated Adobe Zii patcher with elevated rights) is an extra reason for the reinstall; if triage is chosen instead, G-17 must be removed and triaged explicitly | FO | — | Loss of local state not in the evidence image | Reinstall done, or triage report recorded; until done, every new secret typed on this Mac is treated as exposed |
| 0.5a | **Credential exposure matrix and rotation list** (no secret values): control-plane JWT/refresh secrets, agent HMAC secrets on enrolled servers (U-3), database passwords outside dev compose, SSH keys used to reach servers, GitHub tokens | L prepares, FO confirms | 0.2, U-3 | None | Matrix lists each credential, where it lived, exposure evidence, owner and rotation method |
| 0.5 | Rotate the credentials in 0.5a | FO | 0.5a, 0.4 (rotate *after* the clean machine exists, or it leaks again) | Services using old credentials stop until updated | Each old credential verified rejected; each replacement verified to authenticate; completion recorded in DECISIONS.md without values |
| 0.6 | Turn off IDE autofetch / auto-run tasks (Cursor `task.allowAutomaticTasks: off`, workspace trust on). **Condition of G1** | FO | — | None | Setting confirmed in the IDE settings file; no IDE opens any audit or scratch directory |
| 0.7 | **Interim, founder-only, optional but recommended:** while WS-0 runs, stop serving the infected `main` (`b91dc7e`) by making `Reconfort/NakaApp` private, or archiving it. Caveats: archiving makes the repo read-only, so the founder must unarchive before 1.4; existing forks may keep serving infected commits after a visibility change (to be confirmed against current GitHub behaviour during U-6) | FO | 0.1 | Anyone relying on public access loses it | Repo shows private or archived; anonymous clone fails (private) |

### WS-1 — Repository restoration (A, L, FO)

| # | Action | Owner | Depends on | Files / refs | Regression risk | Verification |
|---|---|---|---|---|---|---|
| 1.0 | **Durable evidence mirror before any ref change:** `git clone --mirror` of `Reconfort/NakaApp` from the clean device, including `refs/pull/*`, all tags and all branches; record `git for-each-ref` output and SHA-256 of a bundle; store off the Mac on durable storage. The existing scratchpad `remote-audit.git` (only `refs/heads/main b91dc7e`, in volatile `/private/tmp`) is **not** sufficient evidence | FO, L specifies commands | 0.1 | GitHub refs (read-only) | None | Mirror contains `3182fe4`, `b91dc7e`, `5834a8a` and every ref in the U-6 inventory; hash recorded in DECISIONS.md |
| 1.1 | Founder sign-off on the 33 inherited files (A-07), with explicit decisions on G-10 (bounding set) and G-12 (ad-hoc signing, exec bit), and on `scripts/embed-install-script.py` | FO, A presents a one-page list | G0 | list in `repository-security-audit.md` | none (decision) | Signed entry in DECISIONS.md |
| 1.2 | Normalise CRLF to LF in the three A-08 files from `6f95f01`/`ae2883e` content; add `.gitattributes`; confirm `config.bat` stays out of `.gitignore` and review the attacker-added `node_modules` line (A-09). **Lands first**; all B and F branches rebase onto it | A | 1.1 | `.gitignore`, `control-plane/package.json`, `control-plane/prisma.config.ts`, `.gitattributes` (new) | Whitespace-only diff; Swift/TS unaffected | `git diff --ignore-cr-at-eol` empty; `file` shows LF |
| 1.3 | Remove `test.log` and `build-errors.txt` (D-01) | A | 1.1 | `test.log`, `build-errors.txt` | None | Not tracked |
| 1.4 | **Early restore:** as soon as G2 is met, force-push `main` to `6757ba7` + 1.2/1.3 only (not the WS-2…WS-8 fixes). The founder pushes from the clean device (or from the Mac only after 0.4). Because 1.2/1.3 are produced on the Mac, the founder either recreates them on the clean device (they are mechanical) or reviews `git diff 6757ba7..<restore-commit>` there before pushing. If 1.1 is not yet signed, push bare `6757ba7` (strictly better than `b91dc7e`) and add 1.2/1.3 later as a PR. Then delete or quarantine other infected refs per the U-6 inventory. Enable a **ruleset** on `main` that blocks force-push and deletion and **applies to admins** (no bypass list); require a PR. All later fixes land as separate PRs, each merged only after 9.3 review and CI (WS-7) | FO pushes, L prepares | **G2**, 1.0 | GitHub refs | Overwrites remote history; evidence preserved in 1.0 mirror. A force-push does **not** remove attacker objects from GitHub (forks, PR refs, cached SHAs) | `git ls-remote` shows expected SHA on every branch; scanner (2.5) clean on every remote ref, run via `git archive`; forks and open/closed PR refs checked; if the malicious commits must disappear from GitHub, founder opens a **GitHub Support request to purge cached objects and PR refs** |
| 1.5 | Fix stale local refs (G-07): fetch the restored remote in both clones; prune `3182fe4`/`b91dc7e` remote-tracking refs | L | 1.4 | `.git` of both clones | None | `git branch -r --contains b91dc7e` empty |

### WS-2 — Build-time execution and supply chain (B, C, A)

> Phase 1 cross-reference (added 2026-12-18, informational): if D-P1-02/D-P1-03 are approved, 2.1–2.6 (2.6 partly) and 2.8 are executed under Phase 1 with the same gates and order. See §8.

| # | Action | Owner | Depends on | Files | Regression risk | Verification |
|---|---|---|---|---|---|---|
| 2.1 | Remove `postinstall: prisma generate` (B-01). Make the incident guard (2.5) the **first step** of `build` and `test` (before `prisma generate`, which loads `prisma.config.ts`) and the first CI step before install. Use `npm ci --ignore-scripts` everywhere, followed by an explicit allow-listed rebuild only for `argon2` and the Prisma engines | B | G1, 1.2, 2.5 | `control-plane/package.json` | Client or native module missing if the rebuild allow-list is wrong → documented explicit step | Plant a >300-char line in a scratch copy of `control-plane/prisma.config.ts` and show `build`, `test` and the CI job fail **before** `prisma generate` runs; `npm ci --ignore-scripts` runs no lifecycle script; tests pass |
| 2.2 | Declare missing deps (`@nestjs/cli`, `tsx`, `@types/express`), drop unused (`@nestjs/config`; `ioredis` only if 5.7 drops Redis) (B-07, F-11) | B | 2.1, **5.7 decision** | `control-plane/package.json` | Build breakage if a dep is wrongly dropped | `npm run build` and `npm test` pass as shipped |
| 2.3 | Controlled upgrades only: `@nestjs/*` 12.7.3, Prisma 7.10.1, zod 4.6.7 (B-03); no Prisma 8 RC. **argon2 is not bumped here** (owned by F in 5.1) | B | 2.2 | `control-plane/package.json`, lockfile | Behaviour change in Nest/Prisma minor | 517+ tests pass; `npm audit` delta recorded |
| 2.4 | Generate `package-lock.json` **in an isolated container** (or on the clean machine after 0.4), diff against Agent B's baseline (307 packages, all `registry.npmjs.org`), commit; use `npm ci --ignore-scripts` everywhere (P0-008, B-02) | B | 2.3 | `control-plane/package-lock.json` (new) | Lockfile poisoned if generated on the Mac host | Lockfile resolves only `registry.npmjs.org`, integrity present; package diff vs baseline explained line by line |
| 2.5 | Add an incident guard script, run locally, as first build/test step (2.1) and first CI step: fail on `runOn: folderOpen`, any source line > 300 chars outside an allow-list, `node init`, `eval`/`new Function` in config files, known IOC addresses, non-allow-listed lifecycle scripts, unexpected binaries | A | G1 | `scripts/check-incident-iocs.sh` (new), allow-list file (new) | False positives on minified/generated files → allow-list | Run against `git archive 2a0714d`, `git archive 5834a8a`, `git archive b91dc7e` extracted into a scratch directory that no IDE opens (**never a checkout**) → fails; on the fixed tree → passes |
| 2.6 | Add `rust-toolchain.toml` (1.95.0), `--locked` in `check-all.sh` and builds; create `scripts/check-no-deps.sh` (C-05, B-09) | C | G1 | `agent/rust-toolchain.toml` (new), `scripts/check-all.sh`, `scripts/check-no-deps.sh` (new) | Toolchain mismatch on dev machines | Script fails if any non-workspace crate appears in `agent/Cargo.lock` |
| 2.7 | Swift: add `-disableAutomaticPackageResolution`, drop `-skipPackagePluginValidation` (B-10, D-04) in both places it appears | C | G1 | `scripts/build-macos.sh`, `run.command` (line 37) | Build fails if `Package.resolved` drifts (intended) | Clean build + 257 tests; `grep skipPackagePluginValidation` empty |
| 2.8 | Pin compose images by digest (B-11); document B-13 env overrides as forbidden in CI; keep Prisma CLI out of prod image (B-05) | B | 2.4, 5.7 | `control-plane/docker-compose.yml`, `docs/BUILD-VERIFICATION.md` | — | `docker compose config` shows digests |

### WS-3 — Agent artifact (C, D, E)

| # | Action | Owner | Depends on | Files | Regression risk | Verification |
|---|---|---|---|---|---|---|
| 3.1 | Replace bundled binary with a fresh reproducible rebuild after WS-4 fixes (preferred, since WS-4 changes agent source), or `0d2d39a5…` (C-03, bookworm, glibc ≤ 2.34). Builds need amd64 containers (9.1) or the 9.2 VM | C | **G3a**, WS-4 High fixes, 1.1, 9.1 or 9.2 | `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64` | Agent behaviour change from WS-4 | Builds on the Mac must match **at least one build on a separate clean host** (9.2 VM or WS-7 CI runner) with the same SHA-256 — same-machine repeats do not count (spec); runs on Ubuntu 22.04, Debian 12, Ubuntu 24.04 |
| 3.2 | Pin the expected SHA-256 in the app source and refuse any other bytes; remove silent auto-upgrade or gate it on the pin (C-01, G-11) | D (Swift) + C supplies hash | 3.1 | `macos/ServerOS/Kit/SSH/AgentBinary.swift`, `macos/ServerOS/Kit/SSH/AgentBootstrap.swift`, `macos/ServerOS/Kit/SSH/DatabaseProvisioner.swift`, `macos/ServerOSTests/AgentBinaryTests.swift` | Upgrade flow breaks for existing installs | New unit tests: wrong hash rejected, right hash accepted |
| 3.3 | Download path: require HTTPS, checksum from the app's pin (not the same host), remove `--allow-unverified` (C-04). Last step of E's installer sequence (4.2 → 4.5 → 3.3); regenerate `InstallScriptEmbedded.swift` and check `embeddedChecksum` | E (installer owner) | 3.2, 4.5 | `macos/ServerOS/Kit/SSH/Resources/install-agent.sh`, `macos/ServerOS/Kit/SSH/InstallScriptEmbedded.swift` | Offline installs | Installer tests with tampered binary/checksum fail closed; `embeddedChecksum` = SHA-256 of `install-agent.sh` |
| 3.4 | Correct resources README glibc claim (C-02) | C | 3.1 | `macos/ServerOS/Kit/SSH/Resources/README.md` | — | Doc matches `.gnu.version_r` max |

### WS-4 — Rust agent security fixes (E)

4.9 (fmt) lands **first** on the base; 4.1–4.8 branch from it. High first; each fix with a regression test that fails before the fix.

| # | Finding | Fix | Files (expected) | Regression risk | Verification |
|---|---|---|---|---|---|
| 4.9 | E-13 | `cargo fmt` as one mechanical commit, separate from logic; then fix 18 clippy warnings; make silent skips explicit `#[ignore]` with reason | whole `agent/` (fmt only); `agent/rustfmt.toml` (new) only if a config is needed | fmt diff can hide logic; conflicts with every other WS-4 branch unless landed first | Reviewer (9.3) re-runs `cargo fmt` with the pinned toolchain on the parent commit and gets an identical tree; `cargo clippy -D warnings` clean; skip count reported |
| 4.1 | G-05 | `openat` + `O_NOFOLLOW` from a home-dir fd, `fchown`/`fchmod` on fds, refuse symlinks/foreign owner, bound read size | `agent/crates/linux/src/users.rs`, `agent/crates/agent/src/api/users.rs` | Key management on unusual home layouts | Symlinked `authorized_keys` → `/etc/shadow` test refused; reproduced and re-tested on 9.2 VM |
| 4.2 | G-06 | Refuse sysv install or drop privileges (`setpriv`); report effective profile in `SERVEROS-INSTALL-OK`. First step of E's installer sequence; UI part goes to D | E: `macos/ServerOS/Kit/SSH/Resources/install-agent.sh`, `macos/ServerOS/Kit/SSH/InstallScriptEmbedded.swift` (regenerated); D: `macos/ServerOS/Kit/SSH/AgentBootstrap.swift`, `macos/ServerOSTests/BootstrapStepTests.swift` | Non-systemd hosts no longer install | Install on non-systemd 9.2 VM refused or runs unprivileged; app shows effective profile; `embeddedChecksum` matches |
| 4.3 | E-03 | Replace name deny list with a key-material classifier (host keys, `*.pem` with private-key header, `*_sk`, letsencrypt `privkey*`) + path deny list | `agent/crates/fsops/src/path.rs` | Legit file reads blocked | Tests: `/etc/ssh/ssh_host_ed25519_key`, `/etc/letsencrypt/**/privkey.pem`, `~/.ssh/*.pem` denied; ordinary config files still readable |
| 4.4 | G-09 | Deny power/rescue/debug targets and the agent's own unit; Admin for security services; semantic unit validation | `agent/crates/agent/src/api/services.rs`, `agent/crates/systemd/src/names.rs` | Users who manage these units | Tests: `poweroff.target`, `rescue.target`, agent unit refused; normal service start/stop works; reproduced on 9.2 VM |
| 4.5 | G-10 | Bounding set exactly as signed off in 1.1; `check-safety.py` rejects CAP_DAC_OVERRIDE. Second step of E's installer sequence | `macos/ServerOS/Kit/SSH/Resources/install-agent.sh`, `macos/ServerOS/Kit/SSH/InstallScriptEmbedded.swift` (regenerated), `scripts/check-safety.py` | File-read features under hardened profile | `check-safety.py` fails on a unit with CAP_DAC_OVERRIDE; hardened unit on 9.2 VM has the signed-off set; `embeddedChecksum` matches |
| 4.6 | E-01, E-02 | Authenticate before spooling body; per-connection header/body deadlines | `agent/crates/http/src/server.rs`, `agent/crates/http/src/request.rs` | Large legitimate uploads | Unauthenticated upload rejected before body read; slow-trickle client dropped at deadline; authenticated large upload still succeeds |
| 4.7 | E-04, E-05, E-06 | Mask env in `config.v2.json` reads; restrict Write under manage (cron.d, privileged groups → Admin); deny file-API writes to activity/audit log | `agent/crates/fsops/src/path.rs`, `agent/crates/agent/src/api/users.rs`, `agent/crates/agent/src/activity.rs` | Feature surface narrows | Tests: env values masked; Write to `/etc/cron.d` and privileged groups needs Admin; write to audit log path refused |
| 4.8 | E-07…E-12, E-14, E-15 | Replay cache keyed by expiry (E-07); limiter keyed by IP not ip:port (E-08); checked arithmetic and `overflow-checks` in release (E-09); mask container labels/command/entrypoint (E-10); fail on malformed config instead of overwriting (E-11); header-only token on `/v1/stream` (E-12); EINTR retry in D-Bus SASL (E-14); `#![forbid(unsafe_code)]` in binary root (E-15) | `agent/crates/agent/src/auth.rs`, `agent/crates/agent/src/config.rs`, `agent/crates/agent/src/enroll.rs`, `agent/crates/agent/src/stream.rs`, `agent/crates/agent/src/main.rs`, `agent/crates/http/src/request.rs`, `agent/crates/http/src/server.rs`, `agent/crates/docker/src/containers.rs`, `agent/crates/systemd/src/dbus/transport.rs`, `agent/Cargo.toml` | Low; `?token=` removal breaks any client still using it | One test per finding (e.g. 4097th token does not evict an unexpired jti; overflowing lifetime rejected; malformed config left untouched with error; `?token=` rejected) |

Common WS-4 verification: `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test --locked` with skip count reported. Tests that need amd64 containers depend on 9.1 or 9.2. G-05/G-08/G-09 reproduced and re-tested on the disposable VM (WS-9.2).

### WS-5 — Control plane fixes (F)

Dependency changes in this workstream are made by B (shared-file rule), except the argon2 bump in 5.1.

| # | Finding | Fix | Files (expected) | Regression risk | Verification |
|---|---|---|---|---|---|
| 5.1 | F-01 | argon2 0.45.3 bump (**sole owner F**, after U-4 check and after 2.4); accept both param orders when *verifying*; real-hasher test; audit failed logins; uniform 401 | `control-plane/src/auth/password.logic.ts`, `control-plane/src/auth/password.logic.test.ts`, `control-plane/src/auth/password.hasher.ts`, `control-plane/package.json` + lockfile (exception, regenerated in isolated container) | Existing hashes fail to verify if order handling is wrong | Login works with hashes from 0.45.1 and 0.45.3 (real hasher, no mock); failed login returns uniform 401 |
| 5.2 | F-05 | Rate limit login/register/refresh/consume (`@nestjs/throttler` — new dependency, needs approval; added by B after 2.4) | `control-plane/src/main.ts`, `control-plane/src/app.module.ts`, `control-plane/src/auth/auth.controller.ts` | Legitimate bursts (shared NAT) throttled | Burst test → 429; normal login unaffected |
| 5.3 | F-03, F-02 | Re-check token expiry, revocation and deactivation on WS events; fix global guard for WS context; drop query-token fallback | `control-plane/src/events/events.gateway.ts`, `control-plane/src/common/guards/jwt-auth.guard.ts`, `control-plane/src/app.module.ts` | Clients relying on query-token break | Socket closed after expiry; unauthenticated socket never admitted; per-server subscribe works |
| 5.4 | F-04 | Reject refresh for deactivated users; absolute session cap; check access tokens against session/user state | `control-plane/src/auth/session.logic.ts`, `control-plane/src/auth/session.logic.test.ts`, `control-plane/src/auth/auth.service.ts` | Users logged out at cap | Tests: deactivated user refresh → 401; refresh after cap → 401 |
| 5.5 | F-06 | Apply `withAppendOnlyGuard`; add DB trigger blocking UPDATE/DELETE on audit table (new migration). **Conflict:** `control-plane/prisma/schema.prisma` lines 231–232 use `onDelete: SetNull` on the audit relations, so a naive trigger blocks cascaded deletes of servers and users. Resolve by allowing only the SetNull column update in the trigger, or by changing the relation to keep ids without FK nulling (decision in the PR) | `control-plane/src/prisma/prisma.service.ts`, `control-plane/prisma/schema.prisma`, new migration | Server/user deletion fails if the SetNull conflict is not handled | In disposable Postgres: `UPDATE`/`DELETE` on audit table fails; deleting a server and a user still succeeds |
| 5.6 | F-07, F-08, F-10, F-13, G-18 | Generic register response (F-07); 400 for malformed ids / 413 for oversize bodies (F-08); generic error codes (F-10); helmet (new dependency, added by B), hide `X-Powered-By`, no route log in prod (F-13); entropy check on secrets (G-18) | `control-plane/src/auth/auth.controller.ts`, `control-plane/src/auth/auth.service.ts`, `control-plane/src/common/error-mapping.logic.ts`, `control-plane/src/common/guards/jwt-auth.guard.ts`, `control-plane/src/auth/token.logic.ts`, `control-plane/src/enrollment/enrollment.service.ts`, `control-plane/src/main.ts`, `control-plane/src/config/env.logic.ts`, `control-plane/src/config/env.logic.test.ts` | Clients parsing old error codes; dev setups with weak secrets refuse to boot | Tests: duplicate register indistinguishable; non-UUID id → 400; oversize → 413; auth failures share one code; weak secret refused at boot |
| 5.7 | F-09, F-12 | Issue agent credential at enrollment (design note only if larger than Phase 0); **decide drop Redis or make it optional before 2.2**; `/readyz` honest | `control-plane/src/enrollment/enrollment.logic.ts`, `control-plane/src/enrollment/enrollment.logic.test.ts`, `control-plane/src/servers/servers.service.ts`, `control-plane/src/health/health.controller.ts` (compose/dep changes done by B in 2.2/2.8) | Enrollment flow change affects the macOS app | Tests: consume without credential cannot mark CONNECTED; `/readyz` non-200 when degraded |
| 5.8 | G-14 (control-plane part) | Server update must not clear `hostKeyFingerprint`: make it non-nullable on update or ignore null; reject clearing an existing pin | `control-plane/src/servers/servers.schemas.ts`, `control-plane/src/servers/servers.service.ts`, `control-plane/src/servers/servers.logic.ts`, `control-plane/src/servers/servers.logic.test.ts` | Legitimate pin reset needs an explicit admin path | Test: update with `hostKeyFingerprint: null` leaves stored pin unchanged or is rejected |

### WS-6 — macOS app (D)

| # | Finding | Fix | Files (expected) | Regression risk | Verification |
|---|---|---|---|---|---|
| 6.1 | G-08 | Stop after host-key validation, before userauth; reconnect after user confirms | `macos/ServerOS/Kit/SSH/SSHClient.swift`, `macos/ServerOS/Kit/SSH/HostKeyVerifier.swift`, `macos/ServerOS/Features/AddServer/AddServerFlow.swift` | Add Server flow changes (disconnect, then reconnect) | Mock SSH server test: password never sent before the user confirms the fingerprint; Add Server still completes; re-tested on 9.2 VM |
| 6.2 | G-13, G-14 (macOS part) | Nil pin on an existing server = error requiring re-confirmation, never silent TOFU | `macos/ServerOS/Kit/SSH/HostKeyVerifier.swift`, `macos/ServerOS/Kit/Security/ServerCredential.swift`, `macos/ServerOS/App/ServerTunnel.swift` | Users with a lost pin must re-confirm | Existing servers with a stored pin keep connecting; nil pin prompts re-confirmation |
| 6.3 | D-02 | Structural regression test for `DatabaseProvisioner` command matching | `macos/ServerOSTests/DatabaseProvisionerTests.swift` | None | Test fails on the old string-match expectation, passes on structural match |
| 6.4 | D-03 | Isolate tests from user Library/Keychain (in-memory store, test keychain); clean leftovers (needs approval, section 6) | `macos/ServerOS/App/AppModel.swift`, `macos/ServerOS/Kit/Persistence/ServerRecord.swift`, `macos/ServerOSTests/KeychainTests.swift`, `macos/ServerOSTests/ServerPersistenceTests.swift` | Tests that depended on on-disk store | Full test run creates no `~/Library/Application Support/default.store*` and no login-keychain items |
| 6.5 | D-05 | Fix 5 build warnings | `macos/ServerOS/App/ServerSession.swift`, `macos/ServerOS/Kit/SSH/TerminalSession.swift`, `macos/ServerOS.xcodeproj/project.pbxproj` (Info.plist in Copy Bundle Resources) | Concurrency changes alter timing | Build log has zero warnings; 257 tests pass |
| 6.6 | D-06 | BLOCKED until a signing team exists | — | — | — |

### WS-7 — CI (C, B)

> Phase 1 cross-reference (added 2026-12-18, informational): if D-P1-03 is approved, WS-7 is written by Phase 1 role P1-S and 7.4 uses pnpm. See §8.

Runs only on the restored repo, after G2 and after 0.1 has removed unknown runners/webhooks and rotated or deleted Actions secrets.

| # | Action | Owner | Depends on | Files | Regression risk | Verification |
|---|---|---|---|---|---|---|
| 7.1 | Incident guard (2.5) as first step of every job, before any install, on every push and PR | C | 2.5, G2 | `.github/workflows/*.yml` (new) | False positives block merges → allow-list | Planted-line PR fails at the guard step |
| 7.2 | macOS job: build + 257 tests | C | 2.7 | `.github/workflows/*.yml` | Runner image drift | Green on restored `main` |
| 7.3 | Rust job: fmt, clippy, test `--locked`, no-deps, reproducible build with expected-hash compare (this is the off-Mac build for G3b) | C | 2.6, 4.9 | `.github/workflows/*.yml` | Hash mismatch from runner differences | Hash equals the 3.1 hash |
| 7.4 | Node job: guard, `npm ci --ignore-scripts`, allow-listed rebuild, build, test, migrate against service Postgres | B | 2.1, 2.4 | `.github/workflows/*.yml` | Missing native rebuild | Green; no lifecycle script runs outside the allow-list |
| 7.5 | Rules: pinned action SHAs, `permissions: read-all` by default, **no secrets on `pull_request` from forks**, no `pull_request_target`, no self-hosted runners | C | — | `.github/workflows/*.yml` | — | Reviewer (9.3) checks each workflow; `grep pull_request_target` empty |

### WS-8 — Documentation (L)

| # | Action | Files | Regression risk | Verification |
|---|---|---|---|---|
| 8.1 | Update build verification with real results (D-01); B-13 env overrides forbidden | `docs/BUILD-VERIFICATION.md` | Stale claims | Every number matches a recorded run |
| 8.2 | Security docs: threat-model changes from WS-4/5/6 | `docs/reference/backend-stack.md`, `docs/reference/macos-platform.md` | Docs drift from code | Reviewer cross-checks each changed control against the merged PR |
| 8.3 | Record F-14 dev credentials as dev-only | `docs/BUILD-VERIFICATION.md` | None | Statement present |
| 8.4 | G-15: retain psql evidence in re-runs | `security/phase-0/` run notes | None | Evidence files present after a re-run |
| 8.5 | G-16: create `FINAL-REPORT.md` at the end | `security/phase-0/FINAL-REPORT.md` (new) | None | Maps every §9 item to evidence |

(The credential rotation list moved to WS-0.5a so it exists before rotation.)

### WS-9 — Verification infrastructure

| # | Action | Owner | Approval |
|---|---|---|---|
| 9.1 | Restart Docker Desktop to restore amd64 emulation (E-00); stops founder's running postgres/redis containers. Needed before 3.1 builds and amd64 WS-4 tests unless 9.2 is used | L | **Explicit yes needed** |
| 9.2 | Disposable Linux VM (Ubuntu 22.04, Debian 12, 24.04; one non-systemd) for installer, hardened unit, G-05/G-08/G-09, end-to-end workflow, and the off-Mac reproducible build | L | Founder chooses provider; no production infrastructure |
| 9.3 | Independent re-review **before merge** of every security-sensitive change: WS-1.4, 2.1–2.4 (including the lockfile diff vs baseline), 2.5, 2.6, 2.7, 3.x, 4.1–4.8, 4.9 (fmt re-run on parent with pinned toolchain → identical tree), 5.1–5.5, 5.8, 6.1–6.2, WS-7 workflows | G | — |

## 4. Dependency order

```
WS-0 (founder): 0.6 ─► G1     0.1 (+repo persistence, U-6) ─► 0.2 ─► 0.5a ─► (0.4) ─► 0.5
                0.7 interim private/archive (optional)          0.3       0.4 Mac treatment
G0 ─► 1.1 sign-off ─► 1.2 (lands first), 1.3
1.0 off-Mac full mirror ─┐
0.1–0.3 + U-6 + (0.4 or clean-device push) ─► G2 ─► 1.4 EARLY restore (6757ba7 + 1.2/1.3) ─► 1.5
G1 ─► 2.5 ─► 2.1 ─► [5.7 decision] ─► 2.2 ─► 2.3 ─► 2.4 ─► 5.1 (argon2), B adds 5.2/5.6 deps ─► 2.8
G1 ─► 4.9 fmt ─► 4.1..4.8 ; installer chain (E): 4.2 ─► 4.5 ─► 3.3
9.1 or 9.2 ─► amd64 WS-4 tests, G3a ─► 3.1 ─► 3.2 (D) ─► 3.3 ─► off-Mac hash match ─► 9.3 ─► G3b
Each fix: branch ─► 9.3 review ─► PR to restored main (after G2) ─► CI (WS-7) ─► merge
All merged + DoD ─► G4
```

Parallelism: WS-4 agent code under `agent/` runs in its own worktree, but WS-4 is **not** disjoint from `macos/`: 4.2 and 4.5 edit `macos/ServerOS/Kit/SSH/Resources/install-agent.sh` and the generated `macos/ServerOS/Kit/SSH/InstallScriptEmbedded.swift`, as does 3.3. These three are serialized under E (4.2 → 4.5 → 3.3), with regeneration and `embeddedChecksum` check after each. All other `macos/` changes (4.2 UI part, 3.2, 6.1, 6.2, 6.3–6.5) are serialized under D and must not run concurrently with E's installer edits in `macos/ServerOS/Kit/SSH/`. WS-5 code under `control-plane/src/` runs in parallel with WS-2, but `control-plane/package.json`, the lockfile and compose are B's only (with the 5.1 argon2 exception), after 1.2.

## 5. Regression strategy

- Baselines of record to beat: macOS 257/257; Rust 1085 (1010 real); NestJS 517/517 (with `tsx`).
- Every confirmed defect gets a test that fails on `6757ba7` and passes after the fix.
- No test deleted, skipped or weakened; skip counts reported per run.
- Formatting-only commits kept separate from logic commits; 4.9 lands first.
- No new dependency without approval (currently proposed: `@nestjs/throttler`, `helmet`).
- Every fix reaches `main` only as a PR after 9.3 review and green CI.

## 6. Approval requests (each needs its own explicit yes)

1. Approve this plan (G0), whole or per workstream.
2. Grant the G1 exception to the spec rule (offline local work while P0-003/A-05/P0-007/P0-005/G-03 are not yet explained or contained), to be recorded in DECISIONS.md.
3. Each force-push / ref deletion on GitHub (WS-1.4), after G2; the founder performs the push.
4. Interim private/archive of `Reconfort/NakaApp` (0.7), founder action.
5. Restart Docker Desktop (9.1).
6. Building a candidate binary (G3a) and replacing the bundled agent binary on `main` (G3b).
7. New dependencies `@nestjs/throttler` and `helmet` (5.2, 5.6).
8. A-07 sign-off decisions, including the bounding set (G-10), signing mode (G-12) and `scripts/embed-install-script.py`.
9. Cleanup of D-03 test leftovers in `~/Library` and of the audit Docker images.
10. Credential rotations (0.5) — founder performs; lead does not revoke production credentials.
11. Optional: securing the two other GitHub accounts (0.1 recommendation).
12. Optional: GitHub Support purge request for cached malicious objects (1.4).

## 7. Definition of Done mapping (NakaApp)

| Spec §9 item | Delivered by |
|---|---|
| Confirmed malicious components remediated | WS-1.4, WS-2.5 |
| Persistence checks / credential exposure / rotations | WS-0 (0.1 repo-level persistence, 0.5a matrix, 0.5 verified rotation) |
| Linux agent rebuilt, provenance, checksums, bundled binary replaced | WS-3 (off-Mac hash match, G3b) |
| macOS failure resolved, full suite passes | D-02 explained; WS-6 |
| Rust fmt/clippy/tests | WS-4.9 |
| NestJS tests, boot, migrations | WS-2, WS-5 |
| End-to-end workflow | WS-9.2 |
| CI operational | WS-7 |
| Security and build docs | WS-8 |
| No unresolved Critical | WS-0 + WS-1; account-wide Criticals (G-02, L-01) remain open outside this scope and **must be recorded as out-of-scope with founder risk ownership** before Phase 0 can be declared complete for NakaApp |

## 8. Phase 1 cross-references (added 2026-12-18)

This section only cross-references `docs/engineering/phase-1/IMPLEMENTATION-PLAN.md` (DRAFT, revision 2). It does **not** change any gate, order, owner or verification above. Nothing here takes effect unless the founder approves Phase 1 decisions D-P1-02 and D-P1-03; if they are declined, sections 1–7 apply unchanged. On approval, the Phase 0 lead records a matching supersession entry in `DECISIONS.md` (not recorded yet).

| Item | If D-P1-02/03 approved | Unchanged |
|---|---|---|
| G1 allow-list (§1) | Phase 1 asks for a **separate** founder extension (D-P1-10: pnpm registry installs, Node image, pnpm binary, Postgres image, Prisma engines if needed, SPM from `github.com`, gitleaks, zizmor; host `xcodebuild` actions). Until approved, only the three items in §1 are allowed | The three G1 items and "no `npm install` on the host" |
| 1.2 `.gitignore` / `.gitattributes` | Phase 1 requests, from owner A, entries `/dist/`, `/.nx/`, `/node_modules/`, `.claude/` and a binary marker for the agent blob, in a separate commit after 1.2 (not in the restore commit) | Owner A; 1.2 lands first |
| 2.1 | Executed by P1-B (= role B). Also removes the npm scripts that run the Prisma CLI and sets `nx.includedScripts: []`. The guard becomes a direct Nx `dependsOn` of every Prisma/config-loading target; the planted-line verification runs per target | Depends on G1, 1.2, 2.5 |
| 2.2, 2.3 | Executed by P1-B | 5.7 decision before 2.2; 2.3 before the lockfile |
| 2.4 npm lockfile | **Replaced** by one root `pnpm-lock.yaml` generated in the isolated container; `npm ci --ignore-scripts` becomes `pnpm install --frozen-lockfile` with an explicit allowBuilds policy. Diff against the 307-package baseline, plus a separate list of tooling additions | Container-only generation; baseline diff; 9.3 review |
| 2.5 guard | Executed by P1-S at the **same path** `scripts/check-incident-iocs.sh`; scope extended to hooks, `eslint.config.mjs`, Nx command strings, workflows | Path, checks, archive-based test |
| 2.6 | `agent/rust-toolchain.toml` by P1-W; `scripts/check-no-deps.sh` by P1-S at the **same path** (already cited by `agent/Cargo.toml`) | `--locked` in `scripts/check-all.sh` stays with owner C |
| 2.7 | Not absorbed. Phase 1 only mirrors the flags in `macos/project.json` | Owner C, files as listed |
| 2.8 | Executed by P1-B; the `docs/BUILD-VERIFICATION.md` paragraph is handed to L (WS-8) | After 2.4 and 5.7 |
| 5.1 | Stays with F (documented exception); lockfile is the root `pnpm-lock.yaml`, regenerated in the container | Sole owner F |
| 5.2, 5.6 dependency additions | Added by P1-B (= role B) after 2.4 | Approval item 7 |
| 5.6 `env.logic.ts` | Not touched by Phase 1 | Owner F |
| WS-7 | Written by P1-S; one set of workflows; no cross-run caches | Runs only after G2 and the restore (1.4/1.5); 7.5 rules |
| 9.3 | Independent review of absorbed items happens **before** the Phase 1 branch is pushed | Review before merge |
| Branch base | Phase 1 implementation branches are cut from `6757ba7` + 1.2/1.3 and carry no `security/` files; where these documents live is founder decision D-P1-11 | G1 worktree rule |
