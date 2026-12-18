# Phase 0 issue register

Authoritative register, maintained by the lead agent. Specialist findings (A-xx … F-xx) are merged here after lead review.

| ID | Severity | Confidence | Title | Component | Status |
|---|---|---|---|---|---|
| P0-001 | Critical | High | GitHub `main` (`b91dc7e`) contains the `control-plane/init` loader wired into npm `build`/`start`/`start:dev` | GitHub repo, control-plane | INVESTIGATING |
| P0-002 | Critical | High | EtherHiding loaders: hidden line 22 in `prisma.config.ts` since `2a0714d` (address `0x3b15…`, switched to `0xa56f…` in `5834a8a`) — **runs on plain `npm install` via `postinstall: prisma generate`**; and `scripts/utils/session.py` added in `3182fe4` (run via `check-access.py` / `check-all.sh`). *Corrected 2026-12-18 per A-02: `3182fe4` did not add the prisma loader, only a blank line.* | GitHub repo, scripts, control-plane | INVESTIGATING |
| P0-003 | Critical | Medium | Unauthorised write access to `Reconfort/NakaApp`: forced rewrites `3182fe4` then `b91dc7e` reuse `ae2883e`'s author time and push second; `+0000` committer TZ | GitHub account | BLOCKED — founder must secure account and export audit log |
| P0-004 | High *(re-rated from Critical 2026-12-18)* | High | Bundled agent binary replaced in `2a0714d`. **Build provenance established (not a safety verdict):** Agent C rebuilt `6757ba7` (agent source identical to `2a0714d`) with rustc 1.95.0 on an Ubuntu 24.04 snapshot of 2026-09-12 and got SHA-256 `5718477d…` bit-for-bit; the pre-incident blob likewise rebuilds from `6f95f01`. Per G: equal to the `6757ba7`/`2a0714d` source plus official toolchain — its safety depends on the A-07 sign-off and E's source review, since the agent source itself arrived via `2a0714d`. Still unfit to ship: requires glibc 2.39 (fails on Ubuntu 22.04 / Debian 12, C-02) and nothing pins the expected artifact (C-01). Trust assumptions: official rustc and Ubuntu toolchains. | macOS bundle, agent | READY_FOR_REVIEW |
| P0-005 | **Critical** *(re-rated 2026-12-18, G-01)* | Medium-High | **Probable execution on the founder's Mac on 2026-11-18 ~12:09 +0200** via a *different* repo: `Reconfort/ExecutiveProfile` cloned 12:08:38 (commit `e6a5a15`, fake font blob `08471e9c` = NakaApp's, `.vscode/tasks.json` `runOn: folderOpen` → `node ./public/fonts/fa-solid-600.ttf`); Cursor workspace created 12:08:56 and its `state.vscdb` (mtime 12:15:05) records `eslint-check` in `workbench.tasks.recentlyUsedTasks2`. Lead re-verified every item. Machine booted 2026-12-10, so live process checks cannot cover November. Treat the Mac as compromised from 2026-11-18. | Developer machine | OPEN |
| P0-006 | High *(re-rated 2026-12-18 per G)* | Medium | Five `npm start` runs 2026-12-07..16 from unknown directories; untraceable (npm keeps 10 logs). Several local repos carried live loaders in December (see L-01, account-wide table), so these runs may have executed one. | Developer machine | OPEN |
| P0-007 | Critical *(re-rated 2026-12-18 per G)* | High | `5834a8a` force-pushed rewrite keeps `init` loader **and** swaps in the `0xa56f…`/`new Function` prisma loader (blob `95b930c0`); pusher unknown | GitHub repo | OPEN |
| P0-008 | Medium | High | No npm lockfile, no pinned Rust toolchain, no CI | Build | INVESTIGATING |
| P0-009 | High | High | (Scope per G: covers `init` and the fake font only; the prisma and `session.py` payloads were not decoded.) First stage decoded statically by Agent A: all `init` variants and the fake font unwrap to one second stage (SHA-256 `22292eb1…`) that reads the latest tx of `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3`, derives two C2 IPs, fetches XOR-encrypted JS from `http://<ip>:443/0x/cls` and `/0x/ls`, `eval`s it and spawns a detached hidden `node -i`. Third stage (likely stealer/backdoor) is server-side and unknown. | Incident | READY_FOR_REVIEW |

## Merged specialist findings

### Agent A — repository security (`repository-security-audit.md`) — lead-reviewed 2026-12-18

Lead verification: binary blobs per commit re-derived (`7207169b` in `b3aa860`/`6f95f01`, `0d519dd5` from `2a0714d`); `2a0714d:control-plane/prisma.config.ts` line 22 is 1,284 chars; `postinstall: prisma generate` present in both `2a0714d` and `6757ba7`; no line >300 chars in any `6757ba7` control-plane file (migration excluded); decoded stage-2 outputs from the font and `init` variants hash-identical.

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| A-01 | Critical | High | `control-plane/init` loader run by npm `build`/`start`/`start:dev` (all four variants) | READY_FOR_REVIEW (absent in `6757ba7`) |
| A-02 | Critical | High | `prisma.config.ts` line-22 loader, triggered by `npm install` (postinstall) | READY_FOR_REVIEW (absent in `6757ba7`) |
| A-03 | Critical | High | `.vscode/tasks.json` runOn folderOpen → fake font payload (`2a0714d` only) | READY_FOR_REVIEW (absent in `6757ba7`) |
| A-04 | Critical | High | `scripts/utils/session.py` Python EtherHiding loader via `check-access.py` (`3182fe4`, `b91dc7e`) | READY_FOR_REVIEW (absent locally) |
| A-05 | Critical | Medium | Repeated history rewrites by an actor with push access, apparently reacting to pushes | BLOCKED — needs GitHub audit log |
| A-06 | Critical | High | Agent binary replaced inside attacker commit `2a0714d` | READY_FOR_REVIEW |
| A-07 | Medium | Medium | **33** (corrected by G from 37) non-malicious-looking files inherited from `2a0714d` need sign-off; notably `install-agent.sh` `CapabilityBoundingSet=CAP_DAC_READ_SEARCH` (root agent can read any file); sign-off scope also covers G-10 (check-safety.py enforces CAP_DAC_READ_SEARCH) and G-12 (ad-hoc signing, check-all.sh exec bit) | INVESTIGATING — founder sign-off |
| A-08 | Low | High | CRLF line endings in three attacker-touched files | READY_FOR_REVIEW |
| A-09 | Informational | High | `.gitignore` edited to hide `config.bat` and `node_modules` | READY_FOR_REVIEW |
| A-10 | Informational | High | Full scan of `6757ba7` found no suspicious code | READY_FOR_REVIEW |

**Trusted-revision verdict (A, confirmed by G as a trusted *source* revision, not an artifact revision):** `6757ba7` carries no planted blob (289 pre-incident files, 33 inherited from `2a0714d`, 3 CRLF re-saves). Conditions: rebuild the agent from source; founder sign-off on the 33 files incl. G-10/G-12; normalise CRLF; deal with stale `origin/main` = `3182fe4` (G-07). Fallback pre-incident revision: `6f95f01`.

### Agent B — dependencies (`dependency-audit.md`) — lead-reviewed 2026-12-18

Lead verification: `agent/Cargo.lock` 9 packages, 0 `source`/`checksum` lines; scratch baseline lockfile 307 packages / 276 distinct names, all `registry.npmjs.org`; install scripts only in root, `prisma`, `@prisma/engines`, `argon2`; repo untouched apart from `security/`.

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| B-01 | High | High | Root `postinstall: prisma generate` loads `prisma.config.ts` → `npm install` executes any payload there (incident trigger; dup of A-02 mechanism) | READY_FOR_REVIEW |
| B-02 | Medium | High | No npm lockfile; installed trees were never reproducible | READY_FOR_REVIEW |
| B-03 | Low | High | `zod` 4.6.2 below patched version (memory-exhaustion advisory); only bounded array schema, behind auth | READY_FOR_REVIEW |
| B-04 | Low | High | `multer` 6 advisories; no upload route uses it | READY_FOR_REVIEW |
| B-05 | Low | High | Prisma CLI (127 packages) ships to production via `@prisma/client` peer | READY_FOR_REVIEW |
| B-06 | ~~Low~~ | High | `argon2` 0.45.1 deprecated (hash-parameter ordering) | merged into F-01 (High) — breaks every login here |
| B-07 | Low | High | `nest`, `tsx`, `express` used but undeclared; `ioredis`, `@nestjs/config` declared but unused | READY_FOR_REVIEW |
| B-08 | Critical | High | Shipped agent is a prebuilt binary nothing in the repo builds (dup of P0-004/A-06) | merged into P0-004 |
| B-09 | Medium | High | `scripts/check-no-deps.sh` and CI cited by `agent/Cargo.toml` do not exist; zero-dep rule unenforced | READY_FOR_REVIEW |
| B-10 | Low | High | Swift package resolution not locked at build (`-disableAutomaticPackageResolution` absent) | READY_FOR_REVIEW |
| B-11 | Low | High | `docker-compose.yml` images by tag, not digest | READY_FOR_REVIEW |
| B-12 | Critical | High | Infected remote Python loader (dup of A-04) | merged into A-04 |
| B-13 | Low | Medium | Prisma engine download source/checksum overridable via env vars | READY_FOR_REVIEW |

Swift: 7 pins, all genuine `github.com/apple/` repos, tag→SHA confirmed by `git ls-remote`, no advisories. Rust: zero third-party crates confirmed. Proposed controlled upgrades (tested in a scratch lock): `@nestjs/*` 12.7.3, Prisma 7.10.1, `zod` 4.6.7, `argon2` 0.45.3 → `npm audit` 8 high → 3 (one CLI-only `effect` advisory). Do not move to Prisma 8 (`latest` = RC).

### Agent C — build and artifact integrity (`build-integrity.md`, `artifact-provenance.md`) — lead-reviewed 2026-12-18

Lead verification: hashed committed bundled binary (`5718477d…`), pre-incident blob (`9a554650…`) and all scratch builds — `build-snap1`/`build-snap2` = `5718477d…`, `build-pre` = `9a554650…`, `build1..3` and `out/…rebuilt-bookworm` = `0d2d39a5…`; bundled `.comment` = rustc 1.95.0 (2026-04-14), LLD 22.1.2, GCC 13.3.0 Ubuntu 24.04; `git diff 2a0714d 6757ba7 -- agent` (excluding fake fonts) is empty.

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| C-01 | High | High | App hashes whatever it bundles and only checks the same bytes arrived; no expected checksum or signature; DB provisioning auto-upgrades the agent; installer runs it as root | READY_FOR_REVIEW |
| C-02 | Medium | High | Bundled binary needs `GLIBC_2.39`; fails on Ubuntu 22.04 and Debian 12 (documented support); resources README's "glibc 2.17+" is wrong | READY_FOR_REVIEW |
| C-03 | Informational | High | Reproducible: 3 builds of `6757ba7` in `rust:1.95.0-bookworm@sha256:6258907a…` (`--network none`, different mount paths) → `0d2d39a5…` (glibc ≤ 2.34, runs on Ubuntu 22.04, Debian 12, Ubuntu 24.04) | READY_FOR_REVIEW |
| C-04 | Medium | High | Download install path trusts a checksum from the same host, accepts any URL scheme, has `--allow-unverified` | READY_FOR_REVIEW |
| C-05 | Medium | High | Agent built by hand: no `rust-toolchain.toml`, CI, manifest; `check-all.sh` builds without `--locked` | READY_FOR_REVIEW |
| C-06 | Informational | High | Two binary blobs in history (matches BRIEF correction) | READY_FOR_REVIEW |

**Release candidate (not yet bundled):** `0d2d39a54f08c40b72326afb616e3f8571d1f957ca1d01d82cbcd7df6a667662`, at `scratchpad/agent-c/out/serveros-agent-linux-x86_64.rebuilt-bookworm`. Replacement requires founder approval (Stage 0D) and Agent E's source verdict.

Housekeeping: local Docker images `agentc-noble-rust195`, `agentc-noble-snap-rust195`, `rust:1.95.0-bookworm`, `ubuntu:24.04`, `ubuntu:noble-20260905`, `ubuntu:22.04`, `debian:12` left by Agent C.

### Agent F — control plane (`control-plane-verification.md`) — lead-reviewed 2026-12-18

Lead verification: `password.logic.ts:112` regex requires `m=…,t=…,p=…`; installed `argon2@0.45.1` `argon2.cjs:119` builds `{ m, p, t }`; npm printed the package's own "generates invalid hashes, please update to v0.45.2" warning. `withAppendOnlyGuard` (`prisma.service.ts:57`) is defined and never called.

**Disagreement resolved:** B-06 (Low, "existing hashes still verify") is superseded by F-01 — in this codebase the strict format check makes every login fail. B-06 merged into F-01 at High.

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| F-01 | High | High | Every password login returns 500: `argon2@0.45.1` writes `m,p,t`, strict check expects `m,t,p`; failed logins unaudited; 500/401 split enumerates accounts; logic tests use a fake hasher | READY_FOR_REVIEW |
| F-02 | Medium | High | Global JWT guard crashes on WebSocket handlers; per-server subscribe broken (fails closed); cross-user WS authz untestable | READY_FOR_REVIEW |
| F-03 | Medium | High | WebSocket auth checked only at connect; socket kept receiving events after token expiry | READY_FOR_REVIEW |
| F-04 | Medium | High | Refresh ignores deactivated users; 30-day refresh slides with no absolute cap | READY_FOR_REVIEW |
| F-05 | Medium | High | No rate limiting anywhere; argon2 (64 MiB, t=3) makes login/register a CPU-exhaustion vector | READY_FOR_REVIEW |
| F-06 | Medium | High | Append-only guard never applied; no DB triggers; `UPDATE` on audit table succeeds | READY_FOR_REVIEW |
| F-07 | Low | High | Register returns 409 for existing email (enumeration) | READY_FOR_REVIEW |
| F-08 | Low | High | Malformed ids and oversize bodies return 500 | READY_FOR_REVIEW |
| F-09 | Medium | High | Enrollment issues no agent credential; heartbeat needs the user's token | READY_FOR_REVIEW |
| F-10 | Low | High | Error codes reveal failure reason | READY_FOR_REVIEW |
| F-11 | Medium | High | Declared toolchain cannot build or test (`@nestjs/cli`, `tsx`, `@types/express` undeclared); no lockfile; Prisma engine fetched at runtime | READY_FOR_REVIEW |
| F-12 | Low | High | Redis required at startup but unused; `/readyz` returns 200 when degraded | READY_FOR_REVIEW |
| F-13 | Low | High | No helmet, `X-Powered-By` exposed, route map logged in production | READY_FOR_REVIEW |
| F-14 | Informational | High | Dev credentials in seed and compose files (paths only) | READY_FOR_REVIEW |
| F-15 | Informational | High | Clean tree confirmed: no `init`, no `node init`, `prisma.config.ts` byte-identical to pre-incident `6f95f01` | READY_FOR_REVIEW |

Results of record (2026-12-18, `node:24` pinned): `npm test` fails as shipped (`tsx` missing); with global `tsx` 4.23.16: **517/517 passed, 79 suites**. `prisma migrate deploy` applied `00000000000000_init` to disposable Postgres 16; `migrate diff` clean. App boots only via `tsc` fallback build (`npm run build` fails). Health 200; refresh rotation, reuse detection, logout revocation work; 9/9 cross-user access attempts → 404; 25 parallel enrollment consumes → exactly one 200 (second consume returns 400, not documented 409).

### Agent E — Rust agent (`rust-agent-verification.md`) — lead-reviewed 2026-12-18

Lead verification: `fsops/src/path.rs` `is_key_material` denies only `id_rsa|id_ed25519|id_ecdsa|id_dsa` or `*.key` inside `/etc/ssl`, `/etc/ssh`, `/etc/pki` or a `.ssh` dir — so `/etc/ssh/ssh_host_ed25519_key`, `/etc/letsencrypt/**/privkey.pem` and `~/.ssh/*.pem` pass (E-03 confirmed by code). E-00 confirmed: `docker run --platform linux/amd64` now fails with `exec format error`; native arm64 images still run; founder's `unfazed-streaming-postgres-1`, `unfazed-streaming-redis-1`, `condense-postgres-1` are up and healthy.

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| E-00 | High (operational, caused by this audit) | High | Agent E's privileged systemd container wiped the Rosetta binfmt handler in the Docker VM; all amd64 containers fail. The VM's binfmt list now shows a `python3.11` handler and no Rosetta handler — that handler was registered by systemd-binfmt in E's Debian container, **not attacker persistence**. Local tag `debian:12` is the amd64 image. C-02 re-verified statically (ELF `.gnu.version_r`: bundled max `GLIBC_2.39`, rebuild max `GLIBC_2.34`), so it does not depend on the broken emulation | BLOCKED — needs founder-approved Docker Desktop restart (stops their running containers) |
| E-03 | High | High | Read-scope token can read SSH host private keys, TLS `privkey.pem`, `~/.ssh/*.pem` / `*_sk` (incomplete key-material deny list, `fsops/path.rs:470-481`) | READY_FOR_REVIEW |
| E-01 | Medium | High | Unauthenticated upload bodies spooled to disk before auth (up to 8 GiB × 64 connections; 300 MiB observed) | READY_FOR_REVIEW |
| E-02 | Medium | High | Pre-auth slow-trickle client exhausts all 64 connection slots (503s for full 80 s test) | READY_FOR_REVIEW |
| E-04 | Medium | High | Read scope bypasses Admin-only container env reveal via Docker `config.v2.json` | READY_FOR_REVIEW |
| E-05 | Medium | High/Medium | Under `manage` profile, Write scope is root-equivalent (`/etc/cron.d`, user creation with `sudo`/`docker` groups) | READY_FOR_REVIEW |
| E-06 | Medium | High | Write token can rewrite/delete the local audit log via the file API | READY_FOR_REVIEW |
| E-13 | Medium | High | Test gates give false assurance: 75/1085 tests silently skip; fmt/clippy/no-deps/installer not gated; no CI | READY_FOR_REVIEW |
| E-07 | Low | High | Replay cache FIFO evicts unexpired jti after 4096 tokens → replay possible | READY_FOR_REVIEW |
| E-08 | Low | High | Auth-failure rate limiter keyed by ip:port; new connection resets it | READY_FOR_REVIEW |
| E-09 | Low | High | i64 overflow in lifetime check lets a secret holder mint a non-expiring token (release build) | READY_FOR_REVIEW |
| E-10 | Low | Medium | Container command, entrypoint and labels returned unmasked | READY_FOR_REVIEW |
| E-11 | Low | High | `enroll` silently replaces a malformed config with defaults | READY_FOR_REVIEW |
| E-12 | Informational | High | `/v1/stream` accepts bearer token in query string | READY_FOR_REVIEW |
| E-14 | Informational | Medium | D-Bus SASL read/connect do not retry `EINTR` (flaky under emulation) | INVESTIGATING |
| E-15 | Informational | High | `#![forbid(unsafe_code)]` missing in binary `main.rs` (no unsafe present) | READY_FOR_REVIEW |

Results of record (2026-12-18, rustc 1.100.1, amd64 emulation): `cargo fmt --check` FAIL (899 hunks / 77 files); `clippy -D warnings` FAIL (18 style/perf warnings); `cargo test` serial `--no-fail-fast`: **1085 passed, 0 failed, 0 ignored — of which 75 are silent skips, so 1010 real passes**. Parallel run hung in `live_dbus` under emulation (killed). Live sidecars: PostgreSQL 16 33/33, Docker-in-Docker 16/16, dbus 25/25 serial, systemd services/journal pass (arm64 only). Never exercised live: agent PostgreSQL API routes, account management end to end, the real hardened systemd unit, `install-agent.sh`.

### Agent D — macOS tests (`macos-test-verification.md`) — lead-reviewed 2026-12-18

Lead verification: re-read `full.xcresult` with `xcresulttool` → Passed, 257 total, 257 passed, 0 failed, 0 skipped; `full.log` agrees. Checked the user-Library side effects (born 2026-12-18 13:13:40/13:13:50, during D's run; new files, nothing pre-existing overwritten; no `com.orionsystems.ServerOS.credentials` Keychain items present).

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| D-01 | Low | High | `test.log`/`build-errors.txt` (committed in `2a0714d`) record a failing run while `docs/BUILD-VERIFICATION.md` claims 0 failures; doc stale | READY_FOR_REVIEW |
| D-02 | Informational | High | Historical `DatabaseProvisioner` failure was a stale test expectation (`psql ` also matched `command -v psql`); not reproducible; propose structural regression test | READY_FOR_REVIEW |
| D-03 | Low | High | Unsigned test host runs unsandboxed and writes `~/Library/Application Support/default.store*` and `~/Library/Preferences/com.orionsystems.ServerOS.plist` (Keychain tests likely use the login keychain); test isolation gap; leftovers to clean up | READY_FOR_REVIEW |
| D-04 | Low | High | `scripts/build-macos.sh` passes `-skipPackagePluginValidation` | READY_FOR_REVIEW |
| D-05 | Informational | High | 5 build warnings (`nonisolated(unsafe)`, redundant `await`, deprecated `NIOAny`, Info.plist in Copy Bundle Resources) | READY_FOR_REVIEW |
| D-06 | Medium | High | Protected (data-protection) Keychain path never exercised by tests; needs a signed build | BLOCKED — needs signing team |

Result of record: **macOS suite 257/257 passed, 0 skipped, 2026-12-18, Xcode 27.3, unsigned.**

## Evidence for P0-001..009

See the Phase 0 reconnaissance report (2026-12-18) and `BRIEF.md`. Specialist deliverables will extend each entry with full evidence.

### Agent G — independent review (`independent-security-review.md`) — lead-reviewed 2026-12-18

G outcomes: CONFIRMED 34, PARTIAL 14, REFUTED 4 (P0-005, P0-007, A-07 status, P0 evidence pointer), UNVERIFIABLE 4, NEW 18. Lead independently re-verified G-01, G-02, G-04 (token value never printed) and extended G-02 (L-01, account-wide table).

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| G-01 | Critical | Medium-High | Loader probably executed on the Mac 2026-11-18 via Cursor folder-open task in `Reconfort/ExecutiveProfile` (now P0-005) | OPEN — lead-verified |
| G-02 | Critical | High | Campaign spans the whole GitHub estate (three accounts); several default branches re-infected after the 11-21 cleanup | OPEN — lead-verified and extended |
| G-03 | Critical | High | Containment and credential rotation must be account-wide (all three GitHub accounts) and machine-wide | OPEN |
| G-04 | High | High | GitHub token present in plaintext (`http.extraheader`) in a Cursor hook log under `~/Library/Application Support/Cursor/logs/20261218T121036/…` | OPEN — lead confirmed file exists; value not read |
| G-05 | High | High | Agent `authorized_keys` handling follows symlinks as root → local user to root (`users.rs`) | OPEN |
| G-06 | High | High | Installer sysv fallback runs agent unhardened, ignores `--profile hardened` | OPEN |
| G-07 | Medium | High | Local `origin/main` points at infected `3182fe4` | OPEN |
| G-08 | Medium | High | Add Server sends the SSH password before the host key is confirmed | OPEN |
| G-09 | Medium | High | Service routes accept any systemd unit (incl. poweroff, debug-shell) | OPEN |
| G-10 | Medium | High | `check-safety.py` (from `2a0714d`) enforces CAP_DAC_READ_SEARCH and would accept CAP_DAC_OVERRIDE | OPEN |
| G-11 | Low | High | Locally built app in `.derived` bundles the agent; no expected hash pinned | OPEN |
| G-12 | Low | High | Inherited set switches to ad-hoc code signing and drops `check-all.sh` exec bit | OPEN |
| G-13 | Low | High | Missing stored host-key fingerprint silently means TOFU | OPEN |
| G-14 | Low | High | Control-plane server update silently clears stored host-key fingerprint | OPEN |
| G-15 | Low | High | Agent F did not retain server-side/psql evidence | OPEN |
| G-16 | Low | High | Required Phase 0 files missing; spec names the plan file two ways | OPEN |
| G-17 | Low | High | Pirated-software patcher (Adobe Zii) installed on the Mac — untrusted code with elevated rights | OPEN — founder |
| G-18 | Informational | High | Secret validation accepts low-entropy values | OPEN |

Severity changes accepted from G: F-02 → Low, F-09 → Low, B-01 → Medium; duplicates merged (F-11/B-02/B-07/P0-008, F-14/B-11, F-11/B-13); E-05 gains a sysv note (see G-06).

### Lead finding L-01 — Cinemify actively infected (Critical) — 2026-12-18

- `unfazedxperience/Cinemify`: local `main` `1516bf7` and fetched `origin/main` `227fa9c` (fetched 2026-12-18 11:21 +0200) track `init` with a payload line and `apps/web/postcss.config.mjs` + `apps/admin/postcss.config.mjs` with payload lines; `package.json` `dev`, `dev:*` and `build` all start with `node init &&`. Next.js loads `postcss.config.mjs` on every `next dev` / `next build`, so the postcss payload runs **without** `node init`, including in CI (`ci.yml`: `pnpm nx affected -t … build` on push to `main`, with repository secrets available).
- Main working copy is cleaned but uncommitted (`D init`, `M package.json`, `M */postcss.config.mjs`); all 7 Claude worktrees are clean on disk. Earlier Claude sessions knew of the injection from 2026-12-08 and kept it out of their own commits, but `main` was pushed on top of infected history.
- GitHub now shows newer `main` commits (10:08 UTC "security: remove injected node init loader", 11:43 UTC postcss LF fixes): someone is already remediating on GitHub. Not verified here.
- No transcript shows `node init` running; whether the postcss payload ran locally or in CI is **unknown**. Treat CI secrets (`EXPO_TOKEN`, deploy credentials) as exposed.

### Account-wide exposure table (lead scan 2026-12-18, local clones under `~/Documents`, static)

Payload criteria: a line >300 chars in `init`/fake font/`prisma.config.ts`, or `tasks.json` with `runOn: folderOpen`. "Remote ahead and infected" means the fetched `origin` default branch contains a payload commit newer than local HEAD.

| Repo (GitHub) | Local working copy | Fetched origin state |
|---|---|---|
| unfazedxperience/Cinemify | clean on disk, HEAD tracks payload | infected (L-01); newer remote commits unverified |
| unfazedxperience/Woodie | clean | `origin/main` force-updated 12-15 to `c1ce69b` with payload `init` |
| unfazedxperience/Condense | clean | payload `init` reachable from `origin/main` (`2e05923`, 11-15) and feature branches; `ba47790` (10-29) had folderOpen task |
| unfazedxperience/UnfazedWeb (`~/Documents/Unfazed/Unfazed/Unfazed`) | clean | force-updated 12-12 and 12-18; `f6113f2` "Remove injected loader" itself still adds a payload `init` |
| Reconfort/Unfazed | clean (`af38da5`) | force-updated 12-12 and 12-15 to `59ecd11` adding payload `init` |
| Reconfort/NakaApp | clean (`6757ba7`) | `3182fe4` local; live `b91dc7e` infected |
| UnfaXD/IconPortfolio | HEAD `32e6b36` contains payload commits in history | force-updated 12-12 |
| Reconfort: ExecutiveProfile, StephanieProfile, I-MBank-merchantportal, e-Piggy, e-PiggyBackedn, IshemaAdmin, AccessSoft-v2, Estatify, EstatifyPMS, Reconfort, ChapChapBack, ChapChapWeb; UnfaXD: IconPotifolio, PesaPulse, PesaPulse-Backedn, PesaPulseBackOffice, EstatifyBackend | clean, cleaned 2026-11-21 | not re-fetched; live state unknown |
