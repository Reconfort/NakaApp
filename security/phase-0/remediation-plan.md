# Phase 0 — Stage 0C remediation plan (NakaApp)

Status: **DRAFT — awaiting founder approval.** Nothing in this plan has been executed.
Author: lead agent. Date: 2026-12-18. Input: `ISSUES.md` (authoritative register), Agent A–G deliverables.

## 0. Scope

- **In scope:** the `Reconfort/NakaApp` repository (macOS app, Rust agent, NestJS control plane, scripts, build and CI), its GitHub `main`, its local clones, and the credentials that NakaApp itself uses.
- **Out of scope for now (founder decision, 2026-12-18):** the other ~24 repositories in the account-wide table (Cinemify L-01, Woodie, Condense, UnfazedWeb, Reconfort/Unfazed, IconPortfolio, …). Their findings stay open in `ISSUES.md` and are **not** remediated by this plan.
- **What cannot be scoped out:** the founder's Mac (P0-005) and the `Reconfort` GitHub account (P0-003) are shared by every repo, NakaApp included. Their containment is a precondition of this plan, not an optional extra (section 3, WS-0).

## 1. Gates and approval model

| Gate | Unlocks | Condition | Who approves |
|---|---|---|---|
| **G0 — Plan approved** | Nothing executes before this | Founder approves this document (whole or per workstream) | Founder |
| **G1 — Offline code work** | WS-2…WS-8 code changes in an isolated local worktree, **no push, no install of new dependencies from the network except as stated, no real servers** | G0, plus founder accepts that local edits may start while account containment (WS-0) is still in progress. *This is a proposed relaxation of the DECISIONS.md rule "no Stage 0D while Criticals are uncontained"; it needs an explicit yes.* | Founder |
| **G2 — Push / restore GitHub** | WS-1 force-push restore, any push of fix branches | WS-0 items 0.1–0.3 done: `Reconfort` account secured, tokens revoked, security log exported and read (explains P0-003/A-05/P0-007 pusher) | Founder, per push |
| **G3 — Ship agent binary** | WS-3 bundle replacement, enrolling any real server | A-07 sign-off, E source verdict, G-05/G-06/E-03 fixed, C-01 pinned digest in place | Founder |
| **G4 — Phase 0 done** | Production use | Definition of Done (spec §9), no unresolved Critical, Highs resolved or risk-accepted in writing | Founder + independent reviewer |

Every operationally disruptive action is listed in section 6 and needs its own yes.

## 2. Findings disposition

### 2.1 Confirmed findings in scope (by severity)

**Critical**
| ID | Summary | Disposition |
|---|---|---|
| P0-001 / A-01 | `control-plane/init` loader on GitHub `main` (`b91dc7e`), run by npm `build`/`start` | WS-1 restore; WS-2 guard |
| P0-002 / A-02 / A-04 | `prisma.config.ts` line-22 loader (runs on `npm install`); `scripts/utils/session.py` loader | WS-1 restore; WS-2 remove `postinstall`, guard |
| A-03 | `.vscode/tasks.json` `runOn: folderOpen` → fake font | WS-1; WS-2 guard |
| P0-003 / A-05 | Unauthorised push access to `Reconfort/NakaApp` | WS-0 (founder) |
| P0-007 | `5834a8a` rewrite swaps in `0xa56f…` loader; pusher unknown | WS-0 log review; WS-1 |
| P0-005 / G-01 | Probable execution on the Mac 2026-11-18 (via ExecutiveProfile) | WS-0 (founder) — shared precondition |
| G-03 | Containment must be account- and machine-wide | WS-0 (NakaApp-relevant part only) |
| A-06 | Agent binary replaced in attacker commit | WS-3 (with P0-004) |

**High**
| ID | Summary | Disposition |
|---|---|---|
| P0-004 | Bundled binary: provenance proven, but glibc 2.39 and no pinned digest | WS-3 |
| P0-006 | Five untraceable `npm start` runs in December | WS-0 (covered by Mac treatment); ACCEPTED_RISK candidate if Mac is reinstalled |
| P0-009 | Stage 2 decoded; stage 3 unknown | Informs WS-0 (presume credential theft); no code action |
| G-04 | GitHub token in plaintext in a Cursor log | WS-0 (revoke, then delete log after evidence copy) |
| C-01 | App trusts whatever binary it bundles; auto-upgrade; root install | WS-3 |
| E-03 | Read scope can read host keys, `privkey.pem`, `~/.ssh/*.pem` | WS-4 |
| G-05 | `authorized_keys` symlink following → local user to root | WS-4 |
| G-06 | sysv fallback ignores hardened profile | WS-4 |
| F-01 (+B-06) | argon2 0.45.1 hash format breaks every login | WS-5 |

**Medium**
| ID | Summary | WS |
|---|---|---|
| A-07 | 33 inherited files need sign-off (incl. G-10, G-12) | WS-1 |
| G-07 | Local `origin/main` = infected `3182fe4` | WS-1 |
| G-08 | SSH password sent before host key confirmed | WS-6 |
| G-09 | Service routes accept any unit | WS-4 |
| G-10 | `check-safety.py` locks in CAP_DAC_READ_SEARCH, accepts CAP_DAC_OVERRIDE | WS-1 / WS-4 |
| P0-008 / B-02 / F-11 / B-07 | No lockfile; undeclared/unused deps; toolchain cannot build | WS-2 |
| B-01 | Root `postinstall: prisma generate` (re-rated Medium by G) | WS-2 |
| B-09 | `check-no-deps.sh` and CI cited but missing | WS-2 / WS-7 |
| C-02 | glibc 2.39 requirement vs documented support | WS-3 |
| C-04 | Download install path trusts same-host checksum, any scheme, `--allow-unverified` | WS-3 |
| C-05 | No `rust-toolchain.toml`, no `--locked` | WS-2 |
| E-01, E-02 | Pre-auth upload spooling; slow-trickle slot exhaustion | WS-4 |
| E-04, E-05, E-06 | Read bypasses env reveal; Write root-equivalent under manage; Write can rewrite audit log | WS-4 |
| E-13 | 75 silent test skips; fmt/clippy not gated | WS-4 / WS-7 |
| F-03, F-04, F-05, F-06 | WS auth only at connect; refresh ignores deactivation / no cap; no rate limiting; append-only guard unused | WS-5 |
| D-06 | Keychain data-protection path untested | BLOCKED (signing team) |

**Low / Informational** — handled in the workstream named: A-08 CRLF (WS-1), A-09 `.gitignore` (WS-1), D-01 stale logs/doc (WS-1, WS-8), B-03 zod, B-04 multer, B-05 Prisma CLI in prod, B-13 engine env overrides (WS-2), B-10 Swift resolution, D-04 `-skipPackagePluginValidation` (WS-2), B-11 compose by tag (WS-2), F-02, F-07, F-08, F-09, F-10, F-12, F-13, G-18 (WS-5), E-07…E-12, E-14, E-15 (WS-4), G-11, G-12 (WS-3 / WS-1), G-13, G-14, D-02, D-03, D-05 (WS-6), G-15, G-16 (WS-8), F-14 (WS-8, note only).

### 2.2 False positives and corrected claims

| Item | Original claim | Why it is false / corrected | Evidence |
|---|---|---|---|
| P0-005 (first version) | "No execution traces on the Mac" | Refuted by G-01: Cursor recorded the folder-open task in ExecutiveProfile on 11-18; live checks could not see November (boot 12-10) | `independent-security-review.md` §3, lead re-verification |
| P0-007 (first version) | "`5834a8a` removes fonts, keeps `init`" | Incomplete: it also swaps in the upgraded prisma loader (`95b930c0`) | `git diff --raw 2a0714d 5834a8a` |
| BRIEF commit table | "One binary blob in every commit" | Two blobs: `7207169b` (pre-incident) and `0d519dd5` (from `2a0714d`) | Agent A, lead re-derivation |
| P0-004 as "malicious binary" | Attacker-supplied binary | Rebuilds bit-for-bit (`5718477d…`) from `6757ba7` source with official rustc 1.95.0 / Ubuntu 24.04. Not a malicious *build*; safety still depends on source review (A-07, E) | Agent C, lead re-hash |
| E-00 binfmt `python3.11` handler | Possible attacker persistence in Docker VM | Registered by systemd-binfmt inside Agent E's own Debian container; side effect of this audit | Agent E, lead check |
| PID 98856 node process | Possible stage-3 `node -i` | Orphaned Cinemify Nx dev server from a clean worktree; no `node -i`; only loopback connections | Lead live check |
| B-06 "existing hashes still verify" | Low severity | Superseded by F-01: strict format regex makes every login fail | `password.logic.ts:112`, `argon2.cjs:119` |
| D-02 historical test failure | Product bug | Stale test expectation (`psql ` matched `command -v psql`); not reproducible; 257/257 pass | Agent D |
| REG-A-07, REG-P0 | Register status / evidence pointer | Governance errors in the register, corrected | G §3 |

### 2.3 Unknowns requiring investigation

| ID | Unknown | How it gets resolved | Blocks |
|---|---|---|---|
| U-1 | What stage 3 did on the Mac (P0-009) | Not resolvable statically; presume credential theft and act on that | Nothing — WS-0 assumes worst case |
| U-2 | Who pushed `3182fe4`, `b91dc7e`, `5834a8a`; via which credential | `Reconfort` security log + audit log export (founder) | G2 |
| U-3 | Whether any real servers ever received the bundled agent or an HMAC secret | Founder states which servers were enrolled, if any | WS-0 rotation list; G3 |
| U-4 | argon2 0.45.3 output order (`m,t,p`?) | Verified by a real hash in WS-5 test before upgrade lands | WS-5 F-01 |
| U-5 | Whether the prisma (`0xa56f…`) and `session.py` (`0x87ee…`) payloads behave like the decoded `init` one | Static decode by Agent A in an isolated scratch dir (optional; does not change remediation) | Nothing |
| U-6 | Live state of NakaApp's non-`main` refs on GitHub (branches, tags, PR refs, Actions, deploy keys, webhooks) | Founder export or authenticated read-only listing after G2 | WS-1.4 |
| U-7 | Whether D-Bus StartUnit works from the hardened unit; G-05/G-08/G-09 dynamic reproduction | Disposable Linux VM (WS-9) | WS-4 verification |

## 3. Workstreams and actions

Owner key: **A** repository, **B** dependencies, **C** build/artifacts, **D** macOS, **E** Rust agent, **F** control plane, **G** independent reviewer, **L** lead, **FO** founder. One owner per change; each code change on its own branch in an isolated worktree off `6757ba7`.

### WS-0 — Containment (founder; precondition)

| # | Action | Owner | Depends on | Notes |
|---|---|---|---|---|
| 0.1 | Secure `Reconfort` GitHub (and the two other accounts, since the Mac touched all three): password, 2FA, sign out all sessions, revoke PATs, OAuth apps, gh CLI grant, SSH and deploy keys; review collaborators | FO | — | Do it from a clean device |
| 0.2 | Export the security log and the `Reconfort/NakaApp` audit log; share the export file (not credentials) with L | FO | 0.1 | Resolves U-2 |
| 0.3 | Revoke the token in the Cursor log (G-04); after evidence copy, delete that log | FO | 0.1 | L never reads the value |
| 0.4 | Decide Mac treatment: evidence image, then clean reinstall (recommended) or forensic triage | FO | — | Until done, treat every new secret typed on this Mac as exposed |
| 0.5 | Rotate NakaApp credentials: control-plane JWT/refresh secrets, any agent HMAC secrets on enrolled servers (U-3), database passwords outside dev compose, SSH keys used to reach servers | FO, L prepares list | 0.4 (rotate *after* the clean machine exists, or it leaks again) | List prepared as part of WS-8 |
| 0.6 | Turn off IDE autofetch / auto-run tasks (Cursor `task.allowAutomaticTasks: off`, workspace trust on) | FO | — | Stops recurrence via folder-open |

### WS-1 — Repository restoration (A, L)

| # | Action | Owner | Depends on | Files / refs | Regression risk | Verification |
|---|---|---|---|---|---|---|
| 1.1 | Founder sign-off on the 33 inherited files (A-07), with explicit decisions on G-10 (bounding set) and G-12 (ad-hoc signing, exec bit) | FO, A presents a one-page list | G0 | list in `repository-security-audit.md` | none (decision) | Signed entry in DECISIONS.md |
| 1.2 | Normalise CRLF in the 3 files (A-08); add `.gitattributes`; revert the `.gitignore` hiding of `config.bat` (A-09) | A | 1.1 | `.gitattributes`, `.gitignore`, 3 files from A-08 | Whitespace-only diff; Swift/TS unaffected | `git diff --ignore-cr-at-eol` empty; `file` shows LF |
| 1.3 | Remove `test.log` and `build-errors.txt` (D-01) | A | 1.1 | `test.log`, `build-errors.txt` | None | Not tracked |
| 1.4 | Restore GitHub `main` to `6757ba7` + approved fix commits by force-push; delete/inspect other infected remote refs (U-6); enable branch protection (no force-push, required review, signed commits optional) | L | **G2**, 1.1–1.3 | GitHub refs | Overwrites remote history — evidence kept in `remote-audit.git` | `git ls-remote` shows expected SHA; scanner (2.5) clean on every remote ref |
| 1.5 | Fix stale local refs (G-07): fetch the restored remote in both clones; prune `3182fe4`/`b91dc7e` remote-tracking refs | L | 1.4 | `.git` of both clones | None | `git branch -r --contains b91dc7e` empty |

### WS-2 — Build-time execution and supply chain (B, C)

| # | Action | Owner | Depends on | Files | Regression risk | Verification |
|---|---|---|---|---|---|---|
| 2.1 | Remove `postinstall: prisma generate`; run `prisma generate` explicitly in build/test scripts (B-01) | B | G1 | `control-plane/package.json` | Client missing after install → explicit step documented | Fresh `npm ci` runs no project lifecycle script; tests pass |
| 2.2 | Declare missing deps (`@nestjs/cli`, `tsx`, `@types/express`), drop unused (`ioredis` if F-12 removes Redis, `@nestjs/config`) (B-07, F-11) | B | 2.1 | `control-plane/package.json` | Build breakage if a dep is wrongly dropped | `npm run build` and `npm test` pass as shipped |
| 2.3 | Controlled upgrades only: `@nestjs/*` 12.7.3, Prisma 7.10.1, zod 4.6.7, argon2 0.45.3 (B-03, F-01); no Prisma 8 RC | B | 2.2, U-4 | `package.json`, lockfile | Behaviour change in Nest/Prisma minor | 517+ tests pass; `npm audit` delta recorded |
| 2.4 | Commit `package-lock.json`; use `npm ci` everywhere (P0-008, B-02) | B | 2.3 | `control-plane/package-lock.json` | — | Lockfile resolves only `registry.npmjs.org`, integrity present |
| 2.5 | Add an incident guard script, run locally and in CI: fail on `runOn: folderOpen`, any source line > 300 chars outside an allow-list, `node init`, `eval`/`new Function` in config files, known IOC addresses, non-allow-listed lifecycle scripts, unexpected binaries | A | G1 | `scripts/check-incident-iocs.sh` (new), allow-list file | False positives on minified/generated files → allow-list | Run on `2a0714d`, `5834a8a`, `b91dc7e` → fails; on fixed tree → passes |
| 2.6 | Add `rust-toolchain.toml` (1.95.0), `--locked` in `check-all.sh` and builds; create `scripts/check-no-deps.sh` (C-05, B-09) | C | G1 | `agent/rust-toolchain.toml`, `scripts/check-all.sh`, `scripts/check-no-deps.sh` | Toolchain mismatch on dev machines | Script fails if any non-workspace crate appears in `Cargo.lock` |
| 2.7 | Swift: add `-disableAutomaticPackageResolution`, drop `-skipPackagePluginValidation` (B-10, D-04) | C | G1 | `scripts/build-macos.sh` | Build fails if `Package.resolved` drifts (intended) | Clean build + 257 tests |
| 2.8 | Pin compose images by digest (B-11); document B-13 env overrides as forbidden in CI; keep Prisma CLI out of prod image (B-05) | B | 2.4 | `control-plane/docker-compose.yml`, docs | — | `docker compose config` shows digests |

### WS-3 — Agent artifact (C, E)

| # | Action | Owner | Depends on | Files | Regression risk | Verification |
|---|---|---|---|---|---|---|
| 3.1 | Replace bundled binary with reproducible rebuild `0d2d39a5…` (bookworm, glibc ≤ 2.34) — or a fresh rebuild after WS-4 fixes (preferred, since WS-4 changes agent source) | C | **G3**, WS-4 High fixes, 1.1 | `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64` | Agent behaviour change from WS-4 | 3 independent builds → same SHA-256; runs on Ubuntu 22.04, Debian 12, Ubuntu 24.04 |
| 3.2 | Pin the expected SHA-256 in the app source and refuse any other bytes; remove silent auto-upgrade or gate it on the pin (C-01, G-11) | D (Swift) + C | 3.1 | `AgentBinary.swift`, `AgentBootstrap.swift`, `DatabaseProvisioner.swift` | Upgrade flow breaks for existing installs | New unit tests: wrong hash rejected, right hash accepted |
| 3.3 | Download path: require HTTPS, checksum from the app's pin (not the same host), remove `--allow-unverified` (C-04) | C | 3.2 | `install-agent.sh`, `InstallScriptEmbedded.swift` | Offline installs | Installer tests with tampered binary/checksum fail closed |
| 3.4 | Correct resources README glibc claim (C-02) | C | 3.1 | `Kit/SSH/Resources/README.md` | — | Doc matches `.gnu.version_r` max |

### WS-4 — Rust agent security fixes (E)

High first; each with a regression test that fails before the fix.

| # | Finding | Fix | Files (expected) | Regression risk |
|---|---|---|---|---|
| 4.1 | G-05 | `openat` + `O_NOFOLLOW` from a home-dir fd, `fchown`/`fchmod` on fds, refuse symlinks/foreign owner, bound read size | `agent/crates/linux/src/users.rs`, `agent/crates/agent/src/api/users.rs` | Key management on unusual home layouts |
| 4.2 | G-06 | Refuse sysv install or drop privileges (`setpriv`); report effective profile in `SERVEROS-INSTALL-OK` and UI | `install-agent.sh`, `InstallScriptEmbedded.swift`, app UI | Non-systemd hosts no longer install |
| 4.3 | E-03 | Replace name deny list with a key-material classifier (host keys, `*.pem` with private-key header, `*_sk`, letsencrypt `privkey*`) + path deny list | `agent/crates/fsops/src/path.rs` | Legit file reads blocked |
| 4.4 | G-09 | Deny power/rescue/debug targets and the agent's own unit; Admin for security services | `agent/crates/agent/src/api/services.rs` | Users who manage these units |
| 4.5 | G-10 | Bounding set exactly as signed off in 1.1; `check-safety.py` rejects CAP_DAC_OVERRIDE | `install-agent.sh`, `scripts/check-safety.py` | File-read features under hardened profile |
| 4.6 | E-01, E-02 | Authenticate before spooling body; per-connection header/body deadlines | `agent/crates/http/src/*` | Large legitimate uploads |
| 4.7 | E-04, E-05, E-06 | Mask env in `config.v2.json` reads; restrict Write under manage (cron.d, privileged groups → Admin); deny file-API writes to audit log | `fsops/src/path.rs`, `api/users.rs`, audit module | Feature surface narrows |
| 4.8 | E-07…E-12, E-14, E-15 | Replay cache keyed by expiry; limiter by IP; checked arithmetic; mask container metadata; fail on malformed config; header-only token; EINTR retry; `forbid(unsafe_code)` | `auth.rs`, `config.rs`, `enroll.rs`, `ws.rs`, `main.rs` | Low |
| 4.9 | E-13 | `cargo fmt` (one mechanical commit, separate from logic), fix 18 clippy warnings, make silent skips explicit `#[ignore]` with reason | whole `agent/` (fmt only) | fmt diff hides logic — keep it a standalone commit |

Verification: `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test --locked` with skip count reported; G-05/G-08/G-09 reproduced and re-tested on the disposable VM (WS-9).

### WS-5 — Control plane fixes (F)

| # | Finding | Fix | Files (expected) | Verification |
|---|---|---|---|---|
| 5.1 | F-01 | argon2 0.45.3 (after U-4 check); accept both param orders when *verifying*; real-hasher test; audit failed logins; uniform 401 | `src/auth/password.logic.ts`, its test | Login works with hashes from 0.45.1 and 0.45.3 |
| 5.2 | F-05 | Rate limit login/register/refresh (`@nestjs/throttler` — new dependency, needs approval) | `main.ts`, auth module | Burst test → 429 |
| 5.3 | F-03, F-02 | Re-check token expiry on WS events; fix global guard for WS context | `src/events/events.gateway.ts`, guard | Socket closed after expiry; per-server subscribe works |
| 5.4 | F-04 | Reject refresh for deactivated users; absolute session cap | auth service | Tests |
| 5.5 | F-06 | Apply `withAppendOnlyGuard`; add DB trigger blocking UPDATE/DELETE on audit table (new migration) | `prisma.service.ts`, new migration | `UPDATE` on audit table fails in disposable Postgres |
| 5.6 | F-07, F-08, F-10, F-13, G-18 | Generic register response; 400 for malformed ids / 413 bodies; generic error codes; helmet, hide `X-Powered-By`, no route log in prod; entropy check on secrets | various, `main.ts` | Tests |
| 5.7 | F-09, F-12 | Issue agent credential at enrollment (design note only if larger than Phase 0); drop Redis or make it optional; `/readyz` honest | enrollment module, config | Tests |

### WS-6 — macOS app (D)

| # | Finding | Fix | Files (expected) |
|---|---|---|---|
| 6.1 | G-08 | Stop after host-key validation, before userauth; reconnect after user confirms | `Kit/SSH/SSHClient.swift`, `HostKeyVerifier.swift`, Add Server flow |
| 6.2 | G-13, G-14 | Nil pin on an existing server = error requiring re-confirmation; control-plane update must not clear pin | `HostKeyVerifier.swift`, `ServerCredential.swift`, `ServerTunnel.swift`, sync code |
| 6.3 | D-02 | Structural regression test for `DatabaseProvisioner` command matching | tests |
| 6.4 | D-03 | Isolate tests from user Library/Keychain (in-memory store, test keychain); clean leftovers (needs approval, section 6) | test target |
| 6.5 | D-05 | Fix 5 build warnings | as listed in D-05 |
| 6.6 | D-06 | BLOCKED until a signing team exists | — |

### WS-7 — CI (C, B)

GitHub Actions on the restored repo (after G2): macOS job (build + 257 tests), Rust job (fmt, clippy, test `--locked`, no-deps, reproducible build with expected-hash compare), Node job (`npm ci`, build, test, migrate against service Postgres), incident guard (2.5) on every push and PR. Rules: pinned action SHAs, `permissions: read-all` by default, **no secrets on `pull_request` from forks**, no `pull_request_target`. Files: `.github/workflows/*.yml` (new).

### WS-8 — Documentation (L)

Update `docs/BUILD-VERIFICATION.md` (real results, D-01), security docs (threat model changes from WS-4/5/6), credential rotation list for 0.5, record F-14 dev credentials as dev-only, fix G-15 (retain psql evidence in re-runs), resolve G-16 (create `FINAL-REPORT.md` at the end).

### WS-9 — Verification infrastructure

| # | Action | Owner | Approval |
|---|---|---|---|
| 9.1 | Restart Docker Desktop to restore amd64 emulation (E-00); stops founder's running postgres/redis containers | L | **Explicit yes needed** |
| 9.2 | Disposable Linux VM (Ubuntu 22.04, Debian 12, 24.04; one non-systemd) for installer, hardened unit, G-05/G-08/G-09, end-to-end workflow | L | Founder chooses provider; no production infrastructure |
| 9.3 | Independent re-review of every security-sensitive change (WS-1.4, 2.5, 3.x, 4.1–4.7, 5.1–5.5, 6.1–6.2) | G | — |

## 4. Dependency order

```
WS-0 (founder) ─────────────────────────────┐
G0 ─► 1.1 sign-off ─► 1.2, 1.3              │
G1 ─► WS-2 ─► WS-4 ─► WS-3 (rebuild + pin) ─┤
      WS-5, WS-6 (parallel, separate files) ─┤
                                            ▼
                        G2 ─► 1.4 restore ─► 1.5 ─► WS-7 CI
                        9.1/9.2 ─► WS-4/WS-6 dynamic verification ─► G3 ─► 9.3 ─► G4
```

Parallelism: WS-4 (agent/), WS-5 (control-plane/), WS-6 (macos/) touch disjoint files and can run in separate worktrees. WS-3.2 touches `macos/Kit/SSH` and must not run concurrently with WS-6.1/6.2 (same folder) — sequence them under one owner (D).

## 5. Regression strategy

- Baselines of record to beat: macOS 257/257; Rust 1085 (1010 real); NestJS 517/517 (with `tsx`).
- Every confirmed defect gets a test that fails on `6757ba7` and passes after the fix.
- No test deleted, skipped or weakened; skip counts reported per run.
- Formatting-only commits kept separate from logic commits.
- No new dependency without approval (currently proposed: `@nestjs/throttler`, `helmet`).

## 6. Approval requests (each needs its own explicit yes)

1. Approve this plan (G0), whole or per workstream.
2. Allow offline local code work before account containment finishes (G1).
3. Each force-push / ref deletion on GitHub (WS-1.4), after G2.
4. Replacing the bundled agent binary (WS-3.1, G3).
5. Restart Docker Desktop (9.1).
6. New dependencies `@nestjs/throttler` and `helmet` (5.2, 5.6).
7. A-07 sign-off decisions, including the bounding set (G-10) and signing mode (G-12).
8. Cleanup of D-03 test leftovers in `~/Library` and of the audit Docker images.
9. Credential rotations (0.5) — founder performs; lead does not revoke production credentials.

## 7. Definition of Done mapping (NakaApp)

| Spec §9 item | Delivered by |
|---|---|
| Confirmed malicious components remediated | WS-1.4, WS-2.5 |
| Persistence checks / credential exposure / rotations | WS-0 |
| Linux agent rebuilt, provenance, checksums, bundled binary replaced | WS-3 |
| macOS failure resolved, full suite passes | D-02 explained; WS-6 |
| Rust fmt/clippy/tests | WS-4.9 |
| NestJS tests, boot, migrations | WS-2, WS-5 |
| End-to-end workflow | WS-9.2 |
| CI operational | WS-7 |
| Security and build docs | WS-8 |
| No unresolved Critical | WS-0 + WS-1; account-wide Criticals (G-02, L-01) remain open outside this scope and **must be recorded as out-of-scope with founder risk ownership** before Phase 0 can be declared complete for NakaApp |
