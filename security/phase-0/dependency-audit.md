# Phase 0 / Stage 0B — Dependency & Supply-Chain Audit (Agent B)

- Author: Agent B (Dependency & Supply-Chain Auditor), read-only investigation
- Date: 2026-12-18 (commands run 11:11–11:30 UTC)
- Baseline: worktree `serveros-architecture-spec-be5f14`, commit `6757ba7d736361b2f18e757d51f97456296cce78`
- Comparison trees: local history `b3aa860`, `6f95f01`, `2a0714d`; infected GitHub copy `remote-audit.git` @ `b91dc7e` (also `5834a8a`). `3182fe4` is **not** in the bare copy (`git rev-parse 3182fe4` → "invalid object name"), so it was not inspected.
- Host: macOS 27.2.1 arm64, Python 3.9.6 (Xcode), Docker 29.9.3 (arm64). No Rust toolchain.
- Scratch: `/private/tmp/claude-501/s/729264484915/scratchpad/agent-b/`. No file in any repo copy was changed except this one. The generated `package-lock.json` exists only in scratch.

## 0. Method and environment

| Step | Command (abridged) | Where |
|---|---|---|
| Rust manifests | `cat agent/Cargo.toml agent/crates/*/Cargo.toml agent/Cargo.lock`; `find agent -name build.rs`; `ls agent/.cargo` | worktree |
| Swift pins | `cat macos/ServerOS.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`; grep `XCRemoteSwiftPackageReference` in `project.pbxproj` | worktree |
| Tag → SHA | `git ls-remote https://github.com/apple/<repo>.git refs/tags/<ver> refs/tags/<ver>^{}` (read-only) | network |
| Swift manifests | `curl https://raw.githubusercontent.com/apple/<repo>/<sha>/Package.swift`, grep `binaryTarget`/`.plugin(`/`unsafeFlags` | network → scratch |
| Swift advisories | `curl 'https://api.github.com/advisories?ecosystem=swift&affects=github.com/apple/<repo>'` | network |
| npm tree | `git archive 6757ba7 control-plane \| tar -x -C agent-b/npm`; `docker run --rm -v <scratch>/control-plane:/work node:24@sha256:2eff7bfe375e165896a9398f15ec98647a1882909c9fb31fca16dd3e1dfe3624 npm install --package-lock-only --ignore-scripts`; then `npm audit --json --package-lock-only`, `npm ls --all --package-lock-only` | container on scratch copy only |
| Install-script provenance | `npm pack --ignore-scripts argon2@0.45.1 @prisma/engines@7.10.0 @prisma/fetch-engine@7.10.0 prisma@7.10.0` (download only, never extracted into a node_modules, never executed); `tar -tzf`; grep as text | container + scratch |
| Upgrade verification | second scratch copy `agent-b/npm-upg` with the proposed versions, same image digest, same lock-only + audit | container on scratch copy only |
| Python imports | `ast.parse` of every `scripts/*.py` blob via `git show` (static, `python3 -I`) for `6757ba7` and `b91dc7e` | static |
| Images | `docker buildx imagetools inspect <image>` (manifest read only) | network |

Container image used: `node:24` index digest `sha256:2eff7bfe375e165896a9398f15ec98647a1882909c9fb31fca16dd3e1dfe3624` (created 2026-12-09, source `nodejs/docker-node@b2c4882e`, bookworm), ran as linux/arm64 (`uname -m` → `aarch64`), node v24.24.0, npm 11.21.3.

**Reproducibility caveat.** The repo has no lockfile. The tree below is what the npm registry resolved on 2026-12-18 11:17 UTC for the exact-pinned direct dependencies of `6757ba7`. Transitive ranges float, so this is **not** the tree any developer actually installed in Sep–Nov 2026, and it will drift. Native prebuild selection was not exercised (lock-only; no `node_modules` was created).

---

## 1. Rust (`agent/`)

### Facts verified

- Workspace `agent/Cargo.toml`: 9 members (`json, crypto, http, linux, fsops, systemd, docker, pg, agent`), `resolver = "3"`, edition 2024, `rust-version = "1.85"`. No `[dependencies]`, `[patch]`, `[replace]` or `[workspace.dependencies]` section.
- Every `[dependencies]` entry in all 9 crate manifests is `{ path = "../<crate>" }`. No `git =`, no `version =`, no `registry =`. No `[build-dependencies]`, no `[dev-dependencies]`, no `build =` key, no `proc-macro = true`.
- `agent/Cargo.lock` (70 lines, lock version 4): exactly 9 `[[package]]` entries, all `serveros-*` at 0.1.0, **zero** `source =` and **zero** `checksum =` lines (`grep -n "source\|checksum" agent/Cargo.lock` → no output).
- `find agent -name build.rs` → none. `agent/.cargo/` does not exist. `git ls-files | grep -iE 'rust-toolchain|\.cargo|build\.rs|deny\.toml'` → none.
- Rust sources: no `extern crate`, no `proc_macro`, no `include_bytes!`/`include_str!`. One `env!("CARGO_PKG_VERSION")` (`agent/crates/agent/src/lib.rs:54`) — benign.
- Manifest/lock files are byte-identical across `b3aa860`, `6f95f01`, `2a0714d`, `6757ba7` (`git diff --stat b3aa860 <c> -- agent/Cargo.toml agent/Cargo.lock 'agent/crates/*/Cargo.toml'` → empty) and between `6757ba7` and infected `b91dc7e` (`git ls-tree -r` diff of `agent/` → identical).

**Conclusion: the "zero third-party crates" claim holds for the source tree.** It does not extend to the shipped binary (see B-08).

### Missing referenced files / unenforced claims

- `agent/Cargo.toml:33` says `scripts/check-no-deps.sh` "enforces this in CI" — the script does not exist (`ls scripts/check-no-deps.sh` → not found), and the repository has **no CI configuration at all** (`git ls-files | grep -iE '\.github|\.gitlab|dependabot|renovate'` → none).
- `agent/Cargo.toml:24` cites `docs/SECURITY.md` — does not exist (`docs/` contains only `reference/` and `BUILD-VERIFICATION.md`).
- No `rust-toolchain.toml`; the compiler is unpinned beyond MSRV 1.85.

---

## 2. Swift (`macos/`)

Direct references in `macos/ServerOS.xcodeproj/project.pbxproj:420-445` (products used: `NIOSSH`, `NIOCore`, `NIOPosix`, `Crypto`):

| Package ref | Requirement in pbxproj |
|---|---|
| `https://github.com/apple/swift-nio-ssh.git` | upToNextMajor from 0.15.0 |
| `https://github.com/apple/swift-nio.git` | upToNextMajor from 2.102.0 |
| `https://github.com/apple/swift-crypto.git` | upToNextMajor from 3.0.0 |

No `XCLocalSwiftPackageReference`, no `.xcframework`, no binary target in the project. `Package.resolved` (format v3, `originHash 6e5035c7…`) last changed in `b3aa860` and is identical in `b91dc7e`.

### Resolved pins and tag verification (`git ls-remote`, 2026-12-18 11:11 UTC)

| Package | Pinned version | Pinned revision | Tag `refs/tags/<ver>` on github.com/apple/<repo> | Match | Latest stable tag | Package.swift @ pin |
|---|---|---|---|---|---|---|
| swift-asn1 | 1.7.2 | d9a5b37470adc940d22c3bcd5ca6953a516b727f | d9a5b374… | yes | 1.8.1 | no binaryTarget/plugin; `unsafeFlags` (warnings-only, `-require-explicit-sendable`) |
| swift-atomics | 1.3.1 | 0442cb5a3f98ab802acb777929fdb446bda11a34 | 0442cb5a… | yes | 1.3.1 | clean |
| swift-collections | 1.6.0 | a0cb0954ecb21e4e31b0070e6ed5674e8556685a | a0cb0954… | yes | 1.7.8 | clean |
| swift-crypto | 3.15.1 | 95ba0316a9b733e92bb6b071255ff46263bbe7dc | 95ba0316… | yes | 5.4.0 | clean; depends on apple/swift-asn1 |
| swift-nio | 2.102.0 | a931f2c1de8dd49381ce3bf2e279d033f68d8865 | a931f2c1… | yes | 2.106.1 | clean; depends on apple/swift-atomics, -collections, -system |
| swift-nio-ssh | 0.15.0 | 3ec281496f28a3b6581afd946b759e2642f5cd8d | 3ec28149… | yes | 0.15.5 | `unsafeFlags` (warnings-only); depends on apple/swift-nio, -crypto, -atomics |
| swift-system | 1.8.1 | 869129b7bf4ecc57b97d0193ad29690ca2134750 | 869129b7… | yes | 1.9.1 | `unsafeFlags` only under `#if SYSTEM_CI` |

All seven URLs are exact `https://github.com/apple/<name>.git` — no typosquats, no forks, no mirror hosts. All tags are lightweight and point exactly at the pinned commit. No package declares a `binaryTarget` or build-tool plugin at its pinned SHA. The transitive graph is closed over the same seven apple/ repos.

### Advisories (GitHub Advisory DB, ecosystem=swift, queried 2026-12-18)

| Package | Advisories found | Affects pinned version? |
|---|---|---|
| swift-nio | GHSA-rj37-6j9x-74q6 (high, ≤2.99.0), GHSA-r3rc-9hpw-54v9 (high, ≤2.99.0), GHSA-cq87-8r7h-962v (med, ≤2.99.0), GHSA-7fj7-39wj-c64f, GHSA-mgc4-wqv7-4pxm (old) | **No** — 2.102.0 ≥ patched 2.100.0 |
| swift-crypto | GHSA-9m44-rr2w-ppp7 (high, 4.0.0–4.3.0) | **No** — 3.15.1 outside range |
| swift-asn1 | GHSA-w8xv-rwgf-4fwh (low, ≤1.3.0) | **No** |
| swift-nio-ssh, -collections, -atomics, -system | none | — |

Build reproducibility: `scripts/build-macos.sh:80-108` runs `xcodebuild … -skipPackagePluginValidation build/test` **without** `-onlyUsePackageVersionsFromResolvedFile` / `-disableAutomaticPackageResolution`; with `upToNextMajor` requirements Xcode may re-resolve to newer tags if `Package.resolved` is missing or stale (B-10).

---

## 3. npm (`control-plane/`)

### 3.1 Direct dependencies (from `control-plane/package.json` @ `6757ba7`)

All 18 direct deps are exact pins (no `^`/`~`). `engines.node >=24.0.0`. `scripts.postinstall = "prisma generate"`. No lockfile, no `.npmrc`, no `overrides`.

### 3.2 Resolved tree (lock-only, 2026-12-18)

| Metric | Value | Source |
|---|---|---|
| Lockfile entries (excluding root) | **307** | `package-lock.json` `packages` |
| Unique package names | 276 (16 names appear in 2 versions) | same |
| Flagged `dev` | **0** — see B-05 | same |
| Optional / peer | 1 (`pg-cloudflare`) / 3 (`react`, `react-dom`, `scheduler`) | same |
| Non-registry `resolved` URLs | 0 (all `https://registry.npmjs.org/`) | same |
| Entries missing `integrity` | 0 | same |
| `npm ls --all` problems | 10 lines, all `UNMET OPTIONAL DEPENDENCY` (peer-optional: class-validator, class-transformer, @nestjs/microservices, pg-native, better-sqlite3, bufferutil, utf-8-validate, magicast, @types/react-dom) — benign | `npm-ls.txt` |
| `npm audit` | **8 high**, 0 critical/moderate/low | `audit.json` |
| Deprecated | 1: `argon2@0.45.1` | lockfile `deprecated` |
| `hasInstallScript` | root project (`postinstall: prisma generate`), `prisma@7.10.0` (preinstall), `@prisma/engines@7.10.0` (postinstall), `argon2@0.45.1` (install) | lockfile |

Licenses: MIT 236, ISC 27, Apache-2.0 26, BSD-2 5, BSD-3 4, Unlicense 2 (`postgres`, `robust-predicates`), EPL-2.0 1 (`elkjs`), BlueOak 1, 0BSD 1, "MIT and ISC" 1, unset 3 (`busboy`, `streamsearch`, `seq-queue` — MIT upstream, metadata missing). EPL-2.0 `elkjs` arrives only via Prisma Studio. No copyleft in runtime code paths.

### 3.3 Audit results, de-duplicated

`npm audit` reports 8 "high" entries, but `prisma`, `@prisma/config` and `@nestjs/platform-express` are **parent** entries. There are **5 vulnerable leaf packages carrying 11 GHSAs**:

| Leaf | Version | GHSAs | Pulled by | Reachable in the running app? |
|---|---|---|---|---|
| multer | 2.2.0 | GHSA-wc9g-mqfw-jrwm, -qfvm-cv95-jqjf, -qvfw-j98x-7q72, -535w-7cp7-47q4, -3pph-fpjx-jg34, -q7qp-rjg7-q26m (all DoS / limit bypass) | @nestjs/platform-express 12.0.1 | **No** — `grep -rn "FileInterceptor\|multer\|UploadedFile\|multipart" src` → none; multer only runs behind Nest file interceptors |
| zod | 4.6.2 (direct) | GHSA-mrhx-c7xc-m3w5 (memory exhaustion on oversized collections, <4.6.6) | direct | **Partly** — only array schema is `servers.schemas.ts:18` `tags: z.array(z.string().max(32)).max(16)` behind JWT auth; public auth schemas are bounded strings. Express JSON body limit also bounds input. |
| mysql2 | 3.15.3 | GHSA-3f6p-5ww8-9rcr, GHSA-rgwj-5xj2-c3m3 | prisma CLI | **No** — Prisma CLI MySQL path; app uses PostgreSQL |
| effect | 3.20.0 | GHSA-7589-6fvf-x4pw (ReDoS in `Schema.TemplateLiteral`) | @prisma/config (CLI) | **No** — config-load time only |
| deepmerge-ts | 7.1.5 | GHSA-ggr8-5vv4-36mx (stack exhaustion) | @prisma/config (CLI) | **No** |

### 3.4 Install-time code and binary provenance

| Package | Script | What it does (static reading of the registry tarball) | Provenance |
|---|---|---|---|
| **root** `@serveros/control-plane` | `postinstall: prisma generate` | Runs Prisma CLI, which loads `prisma.config.ts` via `@prisma/config` → `c12` → `jiti` (all present in tree). See **B-01**. | repo |
| `argon2@0.45.1` | `install: cross-env ZERO_AR_DATE=1 node-gyp-build` | **No download.** Tarball (sha512 matches lockfile `skm+/WCj…`) bundles 10 prebuildify N-API `.node` files: linux-x64 glibc/musl, linux-arm64 glibc/musl, linux-arm armv7 glibc/musl, darwin-arm64, freebsd-x64, freebsd-arm64, win32-x64. `node-gyp-build` selects one; if none matches it would try to compile (node-gyp is **not** in the tree, so it would fail). **Correction to the brief: argon2 does not download binaries at install.** Note: no darwin-x64 prebuild. | npm SLSA v1 provenance: repo `github.com/ranisalt/node-argon2`, workflow `.github/workflows/release.yml`, ref `refs/tags/v0.45.1`, GitHub-hosted runner (`registry.npmjs.org/-/npm/v1/attestations/argon2@0.45.1`) |
| `@prisma/engines@7.10.0` | `postinstall: node scripts/postinstall.js` → `dist/scripts/postinstall.js` → `@prisma/fetch-engine` | **Downloads native engine binaries** from `https://binaries.prisma.sh` (only engine host string in `@prisma/fetch-engine`/`@prisma/engines` dist). Verifies against a `.sha256` file fetched **from the same host** (not independent). Overridable by env `PRISMA_ENGINES_MIRROR`; `PRISMA_ENGINES_CHECKSUM_IGNORE_MISSING` disables the missing-checksum failure. Engine commit: `@prisma/engines-version 7.10.0-4.0edf323efd1d98336f3f0a68684b56f689b900d3`. | npm attestation present (`dist.attestations.url`), 2 registry signatures. Engine binaries themselves: no signature beyond same-origin sha256. |
| `prisma@7.10.0` | `preinstall: node scripts/preinstall-entry.js` → `preinstall/index.js` (26.5 KB) | Node-version / environment check; no URLs found in text grep. | 2 registry signatures; **no** npm provenance attestation in `npm view` output. |

### 3.5 "Doesn't belong in a NestJS/Prisma app" — explained

Names such as `react`, `react-dom`, `@radix-ui/*`, `@visx/*`, `d3-*`, `elkjs`, `mysql2`, `postgres`, `@electric-sql/pglite*`, `hono`-style router `find-my-way`, `zeptomatch`/`grammex`/`graphmatch`, `better-result`, `valibot`, `remeda`, `effect`, `fast-check`, `c12`/`jiti`/`giget` all trace to the **Prisma CLI** (`prisma` → `@prisma/studio-core`, `@prisma/dev`, `@prisma/config`, `mysql2`, `postgres`). `prisma`'s transitive closure is 127 packages — 41 % of the tree. `cross-env` and `@epic-web/invariant` come from argon2's install script. `file-type`/`load-esm`/`uint8array-extras` come from `@nestjs/common`.

**No typosquat-looking names were found.** Every name resolves from `registry.npmjs.org` with integrity and maps to a known parent (reverse-dependency map in scratch).

### 3.6 package.json history

| Commit | Blob | Change |
|---|---|---|
| `b3aa860` / `6f95f01` | `caaea4e` | baseline; deps identical to today |
| `2a0714d` (local) | `ea9df92` | `build`, `start`, `start:dev` prefixed with `node init &&`; description em-dash re-escaped as `\u2014`. **No dependency change.** |
| `5834a8a`, `b91dc7e` (GitHub) | `ea9df92` | identical to `2a0714d` — `node init` still present |
| `6757ba7` (local clean) | `0e054a3` | `node init` removed; dependencies and `postinstall` unchanged |

Across every commit, **no dependency, version, `overrides`, registry or install hook was added by the attacker**; the npm-level attack vector was the `scripts` entries plus `prisma.config.ts` (loaded by the pre-existing `postinstall`). `prisma.config.ts` max line length: clean `6757ba7` = 81 chars; `2a0714d` line 22 = 1284 chars; `5834a8a` = 1458; `b91dc7e` line 22 = 1458 (payload not reproduced here).

---

## 4. Python (`scripts/`)

Static AST import extraction (`python3 -I agent-b/imports.py <gitdir> <rev>`):

| Script (`6757ba7`) | Imports |
|---|---|
| check-access.py, check-members.py | `__future__, collections, pathlib, re, sys` |
| check-pg-emit-types.py, check-safety.py | `__future__, pathlib, re, sys` |
| check-swift.py | `+ argparse, collections` |
| check-wire-contract.py, check-wire-types.py | `+ json` (and `argparse`/`collections`) |
| embed-install-script.py, generate-xcodeproj.py | `__future__, hashlib, pathlib, sys` |
| mvp-workflow.py | `argparse, base64, hashlib, hmac, json, secrets, sys, time, urllib.error, urllib.request` |

**Clean tree is stdlib-only.** No `subprocess`, `os.system`, `exec`, `eval`, `__import__` (`git grep` on `6757ba7 -- scripts`). Only network use is `mvp-workflow.py` → `urllib.request.urlopen` against the operator-supplied `--url` (`check-all.sh:58`, only when `AGENT_URL` set). No `requirements.txt`/`pyproject` exists or is needed.

Infected `b91dc7e` differs: `scripts/check-access.py` (blob `9eab5f2` vs clean `9ab0728`) adds `import utils.transport` and `import utils.session` (lines 40-41); new `scripts/utils/__init__.py` (empty), `scripts/utils/transport.py` (empty), `scripts/utils/session.py` (blob `4613ffe`, 72 lines) importing `json, os, subprocess, tempfile, urllib.request`, containing `api.ethplorer.io`, `ethereum.publicnode.com`, `eth_getTransactionByHash`, the address `0x87eeaf7a…`, and writing a temp `.js` file run via `subprocess.run(["node", tmp])`. Because the import is top-level, merely running `scripts/check-all.sh` (line 28: `python3 scripts/check-access.py`) executes it. This is a *local module masquerading as a dependency*, not a PyPI package.

---

## 5. Docker images (`control-plane/docker-compose.yml`)

| Line | Reference | Pinned by digest? | Current index digest (2026-12-18, informational) |
|---|---|---|---|
| 16 | `postgres:16-alpine` | **No** (mutable tag) | `sha256:e7642ac3e515e24afb33f63eb6a21f3326e4c0ae6110129f5ef206ee48502c93` |
| 41 | `redis:7-alpine` | **No** (mutable tag) | `sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe` |

No Dockerfile exists in the repo. Ports bound to `127.0.0.1` only. `docker-compose.yml` lines 18-20 contain a hard-coded development database credential (type: Postgres user/password for local dev; value not recorded). `control-plane/.env.example` declares `JWT_SECRET` (line 52) and `CURSOR_SECRET` (line 56) placeholders (values not recorded).

---

## 6. Findings

### B-01 — Root `postinstall: prisma generate` makes a plain `npm install` execute repo-controlled TypeScript (`prisma.config.ts`)
- **Description:** `control-plane/package.json` declares `"postinstall": "prisma generate"`. Prisma CLI loads `prisma.config.ts` through `@prisma/config` → `c12` → `jiti`, i.e. it evaluates repository code at install time. In the infected trees (`2a0714d`, `5834a8a`, `b91dc7e`) `prisma.config.ts` line 22 carries an extra 1284–1458-char line, so **`npm install` alone runs the injected code even if nobody runs `npm run build/start`** (consistent with Agent A's correction in BRIEF.md: loader introduced in `2a0714d`, address switched in `5834a8a`). `--ignore-scripts` (used by this audit) suppresses root lifecycle scripts too, but no `.npmrc` enforces it for developers.
- **Affected component:** control-plane build/install pipeline
- **Evidence:** `control-plane/package.json` `scripts.postinstall` (all commits); lockfile root `hasInstallScript: true`; `prisma.config.ts` max line length 81 (`6757ba7`) vs 1284 (`2a0714d:22`) vs 1458 (`b91dc7e:22`, blob `5d3c4349…`); `c12 3.3.4`, `jiti` present in resolved tree; no `.npmrc` in `git ls-files`.
- **Potential impact:** Arbitrary code execution on any developer machine or CI runner that installs dependencies from an infected checkout.
- **Exploitability:** Trivial once the config file is modified; the hook is pre-existing and looks legitimate.
- **Severity:** High (design weakness on the clean tree; it is the execution path for the lead's Critical incident finding on `2a0714d`/`5834a8a`/`b91dc7e`).
- **Confidence:** High (static); execution not demonstrated, by rule.
- **Recommended remediation:** Remove `postinstall`; run `prisma generate` as an explicit build step. Add `ignore-scripts=true` to a committed `control-plane/.npmrc` and allow-list only the needed native/engine scripts (argon2, @prisma/engines) in a controlled step. Add a CI check rejecting overlong/whitespace-padded lines in `*.config.ts`, `package.json`.
- **Verification method:** `npm install --package-lock-only` lockfile shows root without `hasInstallScript`; `grep -c postinstall package.json` = 0; CI line-length check fails on `2a0714d:control-plane/prisma.config.ts`.
- **Status:** READY_FOR_REVIEW

### B-02 — No npm lockfile; installs are non-reproducible and unauditable
- **Description:** `control-plane/` has no `package-lock.json` in any commit. Direct deps are exact-pinned, but ~289 transitive packages float. There is no record of what was installed during the incident window, and `npm ci` cannot be used.
- **Affected component:** control-plane
- **Evidence:** `git ls-files | grep -i lock` → only `agent/Cargo.lock`; `.gitignore` reviewed; resolved tree 307 entries generated on 2026-12-18 only.
- **Potential impact:** A compromised transitive release would be pulled silently on the next install; incident forensics on the npm side are impossible.
- **Exploitability:** Requires an upstream compromise; historically common in npm.
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:** Commit a lockfile generated in a clean, digest-pinned container with `--ignore-scripts`, review it, and use `npm ci` everywhere. Do not commit the scratch lockfile from this audit (it was generated for analysis, before the upgrades in B-03/B-04).
- **Verification method:** `git ls-files control-plane/package-lock.json` present; `npm ci --ignore-scripts` succeeds; lockfile has 0 non-registry `resolved` and 0 missing `integrity`.
- **Status:** READY_FOR_REVIEW

### B-03 — `zod@4.6.2` vulnerable to memory exhaustion (GHSA-mrhx-c7xc-m3w5)
- **Description:** Direct dependency below the fixed 4.6.6. Request validation uses zod; the only array schema is bounded (`.max(16)`) and behind authentication.
- **Affected component:** control-plane request validation
- **Evidence:** `audit.json`; `src/servers/servers.schemas.ts:18`; auth schemas `src/auth/auth.schemas.ts:18-36` (bounded strings, `@Public()` routes).
- **Potential impact:** Process OOM / DoS.
- **Exploitability:** Low — authenticated route, bounded array, Express body-size limit.
- **Severity:** Low
- **Confidence:** Medium (advisory text is ambiguous about constrained arrays)
- **Recommended remediation:** Upgrade `zod` 4.6.2 → 4.6.7 (patch release, same minor; fixes the advisory).
- **Verification method:** Re-run lock-only + audit: done in `agent-b/npm-upg` — zod resolves 4.6.7, advisory gone.
- **Status:** READY_FOR_REVIEW

### B-04 — `@nestjs/platform-express@12.0.1` pulls `multer@2.2.0` (6 DoS/limit-bypass GHSAs)
- **Description:** Vulnerable multer is in the runtime tree but no route uses file upload interceptors.
- **Affected component:** control-plane HTTP layer
- **Evidence:** `audit.json`; `grep -rn "FileInterceptor\|multer\|UploadedFile\|multipart" control-plane/src` → none.
- **Potential impact:** DoS only if upload routes are added later.
- **Exploitability:** Not reachable today.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Upgrade all `@nestjs/*` (common, core, platform-express, platform-socket.io, websockets) in lockstep 12.0.1 → 12.7.3 (same major; keeps packages aligned; removes multer advisories). Leave `@nestjs/config` alone or remove it (B-07).
- **Verification method:** `agent-b/npm-upg` result: multer 2.5.0, multer advisories gone; total 296 entries.
- **Status:** READY_FOR_REVIEW

### B-05 — Prisma CLI (127-package subtree, incl. Studio/React/mysql2/pglite) ships in production installs
- **Description:** `prisma` is a devDependency, but `@prisma/client` declares `prisma` and `typescript` as peers, so npm marks nothing as dev (lockfile `dev` count = 0). `npm ci --omit=dev` therefore still installs the CLI, Studio UI and the CLI-only vulnerable packages (mysql2, effect, deepmerge-ts — 5 of the 11 GHSAs), plus the engine-download postinstall.
- **Affected component:** control-plane runtime image
- **Evidence:** lockfile: 307 entries, `dev: 0`; `@prisma/client` `peerDependencies {prisma: "*", typescript: ">=5.4.0"}`; closure(prisma) = 127.
- **Potential impact:** Larger attack surface and install-script exposure in production; noise in vulnerability scanning.
- **Exploitability:** Indirect.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Build in a multi-stage image: generate the client in a build stage, ship `dist/` + generated client + prod deps without the CLI (e.g. `npm prune` of `prisma`, or copy only needed modules). Upgrade `prisma`, `@prisma/client`, `@prisma/adapter-pg` in lockstep 7.10.0 → 7.10.1 (patch; clears mysql2 and deepmerge-ts advisories). **Do not** move to 8.x: `npm view prisma dist-tags` shows `latest` = `8.0.0-rc.45` (a release candidate) — pin explicitly.
- **Verification method:** `agent-b/npm-upg`: mysql2 → 3.24.4, deepmerge-ts → 8.0.2; residual `effect@3.20.0` (GHSA-7589-6fvf-x4pw) remains because `@prisma/config@7.10.1` pins `effect 3.20.0` — no 7.x fix exists; accept as CLI-only.
- **Status:** READY_FOR_REVIEW

### B-06 — `argon2@0.45.1` is deprecated (non-standard PHC parameter order)
- **Description:** Registry deprecation: "bug in hash encoding and generates invalid hashes". Upstream PR #562 (released in 0.45.2) shows the bug is serialization order `m,p,t` instead of PHC `m,t,p`; digest and salt unchanged; later versions still parse old hashes. Impact is interoperability, not weaker hashing. `password.hasher.ts` comments reference 0.45.1 explicitly.
- **Affected component:** control-plane password hashing
- **Evidence:** lockfile `deprecated`; `npm view argon2 time` (0.45.2 2026-11-03, 0.45.3 2026-12-12); GitHub PR #562 diff; `src/auth/password.hasher.ts:9-25`.
- **Potential impact:** Stored hashes not portable to other Argon2 verifiers; no known security weakness.
- **Exploitability:** None directly.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Upgrade 0.45.1 → 0.45.3 (fixes PHC order; 0.45.3 also bumps cross-spawn). No rehash migration required (old hashes still verify per PR); optionally rehash on next login.
- **Verification method:** `agent-b/npm-upg` resolves argon2 0.45.3, no deprecation; unit test that a 0.45.1-format hash (`m=…,p=…,t=…`) verifies under 0.45.3.
- **Status:** READY_FOR_REVIEW

### B-07 — Undeclared tools and unused dependencies
- **Description:** `nest` (`@nestjs/cli`) is used by `build`/`start:dev` and `tsx` by `scripts/test.sh` and `prisma.config.ts` seed, but neither is declared; they resolve from global PATH (unpinned, outside any lock). `express` is imported directly (4 imports) but only arrives transitively. `ioredis` has no import in `src/`; `@nestjs/config` is documented as deliberately unused (`src/config/config.module.ts:8`). (`@nestjs/platform-express`/`platform-socket.io` are loaded dynamically by Nest — not unused.)
- **Affected component:** control-plane
- **Evidence:** import census of `src/`, `prisma/`, `prisma.config.ts`; lockfile bin list has neither `nest` nor `tsx`; `scripts/test.sh:16-23`.
- **Potential impact:** Unpinned globally installed tools run with repo access; unused deps add surface (ioredis 9 packages, @nestjs/config + es-toolkit, dotenv-expand).
- **Exploitability:** Requires compromise of a global tool or its install.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Declare `@nestjs/cli` and `tsx` as exact-pinned devDependencies; declare `express` if imported; remove `ioredis` and `@nestjs/config` until used.
- **Verification method:** `npm ls @nestjs/cli tsx express` resolve locally; `grep` shows no import for removed deps.
- **Status:** READY_FOR_REVIEW

### B-08 — Rust "zero dependencies" is verified for source only; shipped agent is a prebuilt, untrusted binary
- **Description:** Source manifests are clean (section 1), but the artifact the app installs on servers is the committed ELF `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64` (dynamically linked, glibc, stripped; worktree file = git blob `0d519dd50701e02d0ef8bbd4b5223bbb3fd82f2a`, SHA-256 `5718477d…69cc`, i.e. the blob introduced by incident commit `2a0714d` per the brief's corrected facts). No script in the repo builds it. The strings analysis below was run on this blob. `strings -a` shows 0 `index.crates.io`/`.cargo/registry` paths, rustc commit `/rustc/59807616e1fa2540724bfbac14d7976d7e4a3860`, and 30 `crates/<name>/src/*.rs` panic paths that all exist in the tree — consistent with a zero-dep build, but **not** proof of source equivalence.
- **Affected component:** agent distribution
- **Evidence:** `file` output; `strings -a … > agent-b/agent-strings.txt` (14,012 lines); path existence check.
- **Potential impact:** If tampered, privileged code on every managed server.
- **Exploitability:** Requires write access to the repo (already demonstrated by the incident).
- **Severity:** Critical (Phase 0 definition: untrusted privileged artifact; replaced in incident commit `2a0714d`; duplicates the lead's / Agent A's binary finding — dependency view only)
- **Confidence:** Medium
- **Recommended remediation:** Remove the committed binary; build it reproducibly from source in pinned CI (`rust-toolchain.toml`, `--locked --offline`), publish with checksum/signature, and add the missing `scripts/check-no-deps.sh`.
- **Verification method:** Reproducible build hash comparison; binary analysis by the agent owning the artifact.
- **Status:** READY_FOR_REVIEW

### B-09 — Supply-chain controls claimed but absent (no CI, missing `check-no-deps.sh`, missing `docs/SECURITY.md`, no toolchain pin)
- **Description:** `agent/Cargo.toml:24,33` claims CI enforcement and a security doc; neither exists, and there is no CI or dependency bot of any kind.
- **Affected component:** repo governance (all ecosystems)
- **Evidence:** `ls scripts/check-no-deps.sh docs/SECURITY.md` → not found; `git ls-files | grep -iE '\.github|\.gitlab|dependabot|renovate|rust-toolchain'` → none.
- **Potential impact:** A registry crate or malicious change could land unnoticed; false sense of assurance.
- **Exploitability:** N/A (control gap).
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:** Create CI that runs `check-no-deps.sh` (reject any `source =` in `Cargo.lock`), `npm ci --ignore-scripts` + `npm audit`, Swift resolved-file check, and line-length/hidden-content checks.
- **Verification method:** CI run fails when a registry crate is added to a test branch.
- **Status:** READY_FOR_REVIEW

### B-10 — Swift resolution not locked at build time
- **Description:** Pins are genuine and match tags, but `build-macos.sh` does not pass `-onlyUsePackageVersionsFromResolvedFile`/`-disableAutomaticPackageResolution`, and requirements are `upToNextMajor` (swift-crypto from 3.0.0). Pinned versions are behind latest (e.g. swift-nio 2.102.0 vs 2.106.1, swift-nio-ssh 0.15.0 vs 0.15.5) but have **no known advisories**.
- **Affected component:** macOS app build
- **Evidence:** `scripts/build-macos.sh:80-108`; pbxproj 420-445; `lsremote.txt`, `latest-tags.txt`, `swift-advisories.txt` in scratch.
- **Potential impact:** Silent drift to unreviewed package versions.
- **Exploitability:** Requires an upstream compromise of apple/ repos — very unlikely.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Add `-onlyUsePackageVersionsFromResolvedFile` to both xcodebuild invocations. No upgrade needed now (no advisories). Consider later moving swift-nio-ssh to 0.15.5 within the same minor after reading its changelog — reason: it is the SSH implementation that handles remote server credentials.
- **Verification method:** Build with `Package.resolved` deleted must fail.
- **Status:** READY_FOR_REVIEW

### B-11 — Docker images referenced by mutable tags
- **Description:** `postgres:16-alpine`, `redis:7-alpine` not pinned by digest (local dev only; no Dockerfile in repo).
- **Affected component:** control-plane local dev
- **Evidence:** `docker-compose.yml:16,41`; current digests in section 5.
- **Potential impact:** Different image content over time; low risk, official images, localhost-bound.
- **Exploitability:** Requires Docker Hub official-image compromise.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Pin `image: postgres:16-alpine@sha256:…` and `redis:7-alpine@sha256:…` after review; bump deliberately.
- **Verification method:** `grep '@sha256:' docker-compose.yml` returns 2 lines.
- **Status:** READY_FOR_REVIEW

### B-12 — Infected remote introduces a fake local Python "dependency" (`scripts/utils/session.py`) executed by `check-all.sh`
- **Description:** In `b91dc7e`, `scripts/check-access.py` imports `utils.session` at top level; `session.py` queries Ethereum endpoints (EtherHiding, address `0x87eeaf7a…`) and runs the fetched JS with `node`. Clean `6757ba7` is stdlib-only.
- **Affected component:** scripts / developer tooling
- **Evidence:** section 4; blobs `9eab5f2` (check-access.py), `4613ffe` (session.py); `check-all.sh:28`.
- **Potential impact:** Arbitrary code execution on anyone running the checks from the GitHub copy.
- **Exploitability:** Trivial (runs on `bash scripts/check-all.sh`).
- **Severity:** Critical (confirms lead's established fact; listed here for dependency completeness)
- **Confidence:** High
- **Recommended remediation:** Treat GitHub `main` as compromised (lead's remediation). Add CI check that `scripts/` imports only stdlib modules (allow-list).
- **Verification method:** AST import census (this report's script) returns only stdlib modules.
- **Status:** READY_FOR_REVIEW

### B-13 — Prisma engine binaries downloaded with same-origin checksum and env-overridable mirror
- **Description:** `@prisma/engines` postinstall fetches native binaries from `binaries.prisma.sh`, validated by a `.sha256` from the same host; `PRISMA_ENGINES_MIRROR` redirects and `PRISMA_ENGINES_CHECKSUM_IGNORE_MISSING` relaxes checks.
- **Affected component:** control-plane install
- **Evidence:** text grep of `@prisma/fetch-engine@7.10.0` and `@prisma/engines@7.10.0` dist (tarball sha512 = lockfile integrity).
- **Potential impact:** An attacker controlling the environment (e.g. a poisoned `.env`/CI variable) or the host could substitute engine binaries.
- **Exploitability:** Low; requires env or vendor CDN control.
- **Severity:** Low
- **Confidence:** Medium
- **Recommended remediation:** Run engine download only in the controlled build stage; ensure `PRISMA_ENGINES_*` variables are unset in CI; cache verified engines by hash.
- **Verification method:** CI env dump shows no `PRISMA_ENGINES_*`; engine hashes recorded in build logs.
- **Status:** READY_FOR_REVIEW

---

## 7. Dependency inventory

Direct npm dependencies plus every transitive package that matters for risk (install scripts, advisories, native code). Full 307-entry list: `agent-b/npm/control-plane/package-lock.json.inventory.json` (scratch).

| Name | Version | Direct/Transitive | Source | Vulns (2026-12-18) | Maintenance | License | Recommendation |
|---|---|---|---|---|---|---|---|
| @nestjs/common | 12.0.1 | direct | npm | none | active (12.7.3) | MIT | → 12.7.3 with other @nestjs (B-04) |
| @nestjs/core | 12.0.1 | direct | npm | none | active | MIT | → 12.7.3 (lockstep) |
| @nestjs/platform-express | 12.0.1 | direct | npm | via multer (6) | active | MIT | → 12.7.3 (B-04) |
| @nestjs/platform-socket.io | 12.0.1 | direct | npm | none | active | MIT | → 12.7.3 (lockstep) |
| @nestjs/websockets | 12.0.1 | direct | npm | none | active | MIT | → 12.7.3 (lockstep) |
| @nestjs/config | 12.0.0 | direct | npm | none | active | MIT | remove — unused (B-07) |
| @prisma/client | 7.10.0 | direct | npm | none | active | Apache-2.0 | → 7.10.1 lockstep (B-05) |
| @prisma/adapter-pg | 7.10.0 | direct | npm | none | active | Apache-2.0 | → 7.10.1 lockstep |
| prisma | 7.10.0 | direct (dev, but peer → prod) | npm | via mysql2, @prisma/config | active; `latest` tag = 8.0.0-rc | Apache-2.0 | → 7.10.1; keep out of prod image (B-05) |
| argon2 | 0.45.1 | direct | npm (SLSA provenance) | deprecated | active (0.45.3) | MIT | → 0.45.3 (B-06) |
| zod | 4.6.2 | direct | npm | GHSA-mrhx-c7xc-m3w5 | active (4.6.7) | MIT | → 4.6.7 (B-03) |
| socket.io | 4.8.1 | direct | npm | none | active (4.8.4) | MIT | keep; second copy 4.8.3 nested under platform-socket.io — align when upgrading Nest |
| dotenv | 17.2.3 | direct | npm | none | active | BSD-2-Clause | keep |
| ioredis | 5.11.1 | direct | npm | none | active | MIT | remove — unused (B-07) |
| reflect-metadata | 0.2.2 | direct | npm | none | stable | Apache-2.0 | keep |
| rxjs | 7.8.1 | direct | npm | none | stable | Apache-2.0 | keep (Nest peer) |
| @types/node | 24.9.2 | direct (dev) | npm | none | active | MIT | keep |
| typescript | 6.0.3 | direct (dev, peer → prod) | npm | none | active | Apache-2.0 | keep |
| @prisma/engines | 7.10.0 | transitive (prisma) | npm + binaries.prisma.sh | none | active | Apache-2.0 | postinstall downloads engines (B-13) |
| @prisma/config | 7.10.0 | transitive (prisma) | npm | via effect, deepmerge-ts | active | Apache-2.0 | follows prisma |
| multer | 2.2.0 | transitive (platform-express) | npm | 6 GHSAs | active (2.5.0) | MIT | fixed by Nest 12.7.3 |
| mysql2 | 3.15.3 | transitive (prisma CLI) | npm | 2 GHSAs | active | MIT | fixed by prisma 7.10.1 (→3.24.4) |
| effect | 3.20.0 | transitive (@prisma/config) | npm | GHSA-7589-6fvf-x4pw | active | MIT | no 7.x fix; CLI-only — accept, keep out of prod |
| deepmerge-ts | 7.1.5 | transitive (@prisma/config) | npm | GHSA-ggr8-5vv4-36mx | active | BSD-3-Clause | fixed by prisma 7.10.1 (→8.0.2) |
| express | 5.2.1 | transitive (imported directly) | npm | none | active | MIT | declare explicitly (B-07) |
| pg | 8.23.1 | transitive (adapter-pg) | npm | none | active | MIT | keep |
| node-gyp-build / node-addon-api / cross-env | 4.8.4 / 8.9.2 / 10.1.0 | transitive (argon2 install) | npm | none | active | MIT | install-time only |
| cross-spawn | 7.1.2 | transitive | npm | none (GHSA-ghv9…, GHSA-m6qr… fixed in 7.1.0) | active | MIT | keep |
| swift-nio | 2.102.0 | direct | github.com/apple (tag verified) | none | active (2.106.1) | Apache-2.0 | keep; lock resolution (B-10) |
| swift-nio-ssh | 0.15.0 | direct | github.com/apple (tag verified) | none | active (0.15.5) | Apache-2.0 | keep; optional same-minor bump after changelog review |
| swift-crypto | 3.15.1 | direct | github.com/apple (tag verified) | none | active (5.4.0) | Apache-2.0 | keep (major bumps not justified by risk) |
| swift-asn1 | 1.7.2 | transitive | github.com/apple (tag verified) | none | active (1.8.1) | Apache-2.0 | keep |
| swift-atomics | 1.3.1 | transitive | github.com/apple (tag verified) | none | current | Apache-2.0 | keep |
| swift-collections | 1.6.0 | transitive | github.com/apple (tag verified) | none | active (1.7.8) | Apache-2.0 | keep |
| swift-system | 1.8.1 | transitive | github.com/apple (tag verified) | none | active (1.9.1) | Apache-2.0 | keep |
| serveros-* (9 crates) | 0.1.0 | workspace | path | n/a | in-repo | Proprietary | keep; add CI enforcement (B-09) |
| Python scripts | — | — | stdlib only | n/a | — | — | keep; add stdlib allow-list check |
| postgres image | 16-alpine | compose | Docker Hub (tag) | not scanned | official | PostgreSQL | pin digest (B-11) |
| redis image | 7-alpine | compose | Docker Hub (tag) | not scanned | official | RSALv2/SSPL (7.4+) / BSD (≤7.2) — unverified which | pin digest (B-11) |

## 8. Remediation summary per ecosystem (input for Stage 0C; nothing applied)

- **Rust:** no dependency changes. Restore the promised controls (CI + `check-no-deps.sh`, `rust-toolchain.toml`, `cargo build --locked --offline`) and replace the committed binary with a reproducible build (B-08, B-09).
- **Swift:** no upgrades required — all pins genuine, no advisories. Lock resolution at build time (B-10).
- **npm:** highest value is structural, not version bumps: remove root `postinstall`, commit `.npmrc ignore-scripts=true`, commit a reviewed lockfile, keep the Prisma CLI out of production (B-01, B-02, B-05). Then apply the four verified lockstep patch/minor groups: `@nestjs/*` 12.0.1→12.7.3; `prisma`/`@prisma/client`/`@prisma/adapter-pg` 7.10.0→7.10.1; `zod` 4.6.2→4.6.7; `argon2` 0.45.1→0.45.3. Verified result: audit 8 high → 3 high entries (one residual leaf, `effect@3.20.0`, CLI-only, no 7.x fix); 307 → 296 packages. Remove `ioredis`, `@nestjs/config`; declare `@nestjs/cli`, `tsx`, `express`.
- **Python:** none for clean tree; add a stdlib allow-list check; never run scripts from GitHub `main` (B-12).
- **Docker:** pin the two images by digest (B-11).

## 9. Out of scope, for the lead

- `strings` of the bundled agent binary contains `/home/root/media/snapRenaming` and `/root/.sshThe` (likely concatenated string literals, not paths); worth a look by whoever owns binary analysis.
- `scripts/build-macos.sh` passes `-skipPackagePluginValidation`; no package plugins exist at the pinned SHAs today, but the flag would silently allow one later.
- `3182fe4` is absent from `remote-audit.git`; its `package.json`/`scripts/` could not be compared.

## 10. Summary of findings

| ID | Title | Severity | Confidence | Status |
|---|---|---|---|---|
| B-01 | Root `postinstall: prisma generate` executes `prisma.config.ts` on plain `npm install` | High | High | READY_FOR_REVIEW |
| B-08 | Zero-dep verified for source only; shipped agent is an unreproducible prebuilt binary (blob from `2a0714d`) | Critical (duplicates lead/Agent A) | Medium | READY_FOR_REVIEW |
| B-12 | Infected remote adds fake local Python module executed by `check-all.sh` | Critical (confirms lead) | High | READY_FOR_REVIEW |
| B-02 | No npm lockfile | Medium | High | READY_FOR_REVIEW |
| B-09 | Claimed CI / `check-no-deps.sh` / `SECURITY.md` / toolchain pin absent | Medium | High | READY_FOR_REVIEW |
| B-03 | zod 4.6.2 memory exhaustion advisory | Low | Medium | READY_FOR_REVIEW |
| B-04 | multer 2.2.0 via platform-express (unreachable) | Low | High | READY_FOR_REVIEW |
| B-05 | Prisma CLI subtree (127 pkgs) ships to prod; residual CLI-only advisories | Low | High | READY_FOR_REVIEW |
| B-06 | argon2 0.45.1 deprecated (PHC order) | Low | High | READY_FOR_REVIEW |
| B-07 | Undeclared `nest`/`tsx`/`express`; unused `ioredis`, `@nestjs/config` | Low | High | READY_FOR_REVIEW |
| B-10 | Swift resolution not locked at build time | Low | High | READY_FOR_REVIEW |
| B-11 | Compose images not digest-pinned | Low | High | READY_FOR_REVIEW |
| B-13 | Prisma engine download: same-origin checksum, env-overridable mirror | Low | Medium | READY_FOR_REVIEW |

Counts: Critical 2 (both confirm/duplicate lead facts: B-08, B-12), High 1 (B-01), Medium 2, Low 8, Informational 0.

## 11. What could not be verified

- The npm tree any developer actually installed (no lockfile ever existed); results reflect registry state on 2026-12-18 only.
- Native prebuild selection on x86-64 and darwin (lock-only on arm64; `node_modules` never created, no install scripts run).
- Content of the Prisma engine binaries from `binaries.prisma.sh` (not downloaded — would require running the postinstall).
- Whether the bundled agent ELF corresponds to the source tree (no Rust toolchain; string evidence only).
- Vulnerability state of the `postgres:16-alpine` / `redis:7-alpine` images (no image scanner run) and the Redis 7 image's licence variant.
- `prisma@7.10.0` npm provenance: `npm view` returned registry signatures but no `dist.attestations` entry; not investigated further.
- Commit `3182fe4` (not present in the bare remote copy).
- Runtime reachability of the zod advisory against constrained arrays (advisory wording ambiguous; not tested, by rule of no execution of app code).
