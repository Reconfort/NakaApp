# Phase 1 — Development infrastructure: implementation plan (Stage 1B)

Status: **DRAFT — awaiting founder approval.** Revision 2 (2026-12-18), after an independent review with two lenses (correctness, safety and complexity). Nothing in this plan has been implemented. No repository file outside `docs/engineering/phase-1/` has changed, except cross-reference notes added to `security/phase-0/remediation-plan.md` (new §8 and two one-line pointers under the WS-2 and WS-7 headings; no gate or other content changed).
Author: lead agent. Date: 2026-12-18.
Planning snapshot: these documents were written in the worktree of branch `claude/serveros-architecture-spec-be5f14` (HEAD `ff2a9a8` = `6757ba7` + Phase 0 documents). **That commit is not the implementation base.** Phase 1 implementation branches are cut from the restored base `6757ba7` + remediation 1.2/1.3 (section 11). They carry no `security/` files.
Evidence: Stage 1A reconnaissance (results in `ARCHITECTURE.md`), Phase 0 register `security/phase-0/ISSUES.md`, Phase 0 plan `security/phase-0/remediation-plan.md`.

Labels used below: **[verify-in-container]** means the claim must be checked in the step 1 container spike before it is relied on. **[unverified-platform]** means the claim depends on GitHub or Apple platform behaviour that cannot be checked before G2.

## 1. Phase 0 acceptance check (Stage 1A step 1)

**Phase 0 is not accepted.** Its Definition of Done is 3/26. Critical findings are open: P0-001/002/007 (GitHub `main` still infected at `b91dc7e`), P0-003/A-05 (unknown pusher), P0-005/G-01 (founder's Mac presumed compromised since 2026-11-18). The remediation plan is a draft awaiting approval.

What this means for Phase 1:

| Phase 0 constraint | Effect on Phase 1 |
|---|---|
| No push until G2. Phase 0 CI (WS-7) runs only on the restored repo (WS-1.4/1.5) | Workflows can be written but **not run or verified**. Every CI item in the Definition of Done stays open until G2 **and** WS-1.4/1.5. |
| Local code work needs G0 + G1 (founder exception). The G1 network allow-list has three items only | Stage 1C is gated on G1 **plus** a founder-approved extension of that list for the fetches Phase 1 needs (section 5.4, D-P1-10). |
| Mac presumed compromised. No `npm install` on the host | Node packages, pnpm and Nx are installed and run **only in an isolated container** until WS-0.4. The suspect Mac runs only native tools that already exist on it (section 5.3). |
| P0-002 trigger is the project's own `postinstall: prisma generate`, and every Prisma CLI command loads `prisma.config.ts` | pnpm's dependency build blocking does **not** cover a workspace project's own lifecycle scripts. Remediation order applies: guard (2.5) → remove `postinstall` (2.1) → declare deps (2.2) → upgrades (2.3) → lockfile (2.4). The guard is a direct dependency of every target that runs the Prisma CLI (section 4). |
| Remediation WS-2 and WS-7 edit files Phase 1 also needs | If D-P1-03 is approved, Phase 1 absorbs them under one owner per file. Otherwise Phase 1 waits for Phase 0 to land them (section 9). |
| A-07 sign-off pending for `scripts/*.py`, `check-all.sh`, `install-agent.sh`, `generate-xcodeproj.py` | No Nx target calls them until signed off. |
| Rust `fmt`/`clippy` fail (E-13), control-plane `build`/`test` fail as shipped (F-11) | Targets are defined against the fixed state. They go green only after remediation 4.9 and 2.2. Phase 1 does not weaken them to pass. |

**Recommendation:** approve the design now (it is safe), start Stage 1C only together with Phase 0 G1 and D-P1-10, and treat CI as unverified until G2 and WS-1.4/1.5.

## 2. Current architecture (facts, see `ARCHITECTURE.md`)

| Area | Location | Build system | Tests as declared | Phase 0 result of record |
|---|---|---|---|---|
| macOS app | `macos/ServerOS.xcodeproj` (targets `ServerOS`, `ServerOSTests`; one shared scheme; SPM through the project, no `Package.swift`, `Package.resolved` committed, 7 Apple pins) | xcodebuild | `xcodebuild … test` | 257/257 (Xcode 27.3) |
| Linux agent | `agent/` Cargo workspace, 9 crates, zero third-party crates (`Cargo.lock`: 9 entries, none with `source`), no `rust-toolchain.toml` | cargo | `cargo test --workspace` (1 integration test, live sidecar tests by env var) | 1085 (1010 real, 75 silent skips) on rustc 1.100.1; fmt and clippy fail. Not yet measured on the 1.95.0 pin |
| Control plane | `control-plane/` NestJS 12, Prisma 7.10, `type: module`. Tracked: `package.json`, `tsconfig.json`, `tsconfig.logic.json`, `prisma.config.ts`, `prisma/`, `docker-compose.yml`, `scripts/test.sh`, `.env.example`, `.gitignore`, `README.md`, `src/`. **No lockfile** | `nest build` (CLI undeclared) | `bash scripts/test.sh` → `tsx --test` (`tsx` undeclared; needs bash ≥ 4 for `mapfile`) | 517/517 with global tsx; build fails as shipped |
| Scripts | `scripts/` 12 files: endless build loop `build-macos.sh`, `check-all.sh`, stdlib Python checkers, two generators | — | `check-all.sh` | partly inherited from attacker commit (A-07) |
| CI, hooks, editor config | none (`.github/`, hooks, `.editorconfig`, `.gitattributes`, ESLint, Prettier all absent) | — | — | — |

Nothing at the repo root conflicts with `package.json`, `nx.json` or `pnpm-workspace.yaml`. Nothing would be overwritten.

## 3. Proposed monorepo architecture

### 3.1 Decision: no directory moves in Phase 1

The spec's tree is a logical target. Moving the apps now would collide with every open Phase 0 remediation branch (all use today's paths), break path-bound scripts (`generate-xcodeproj.py`, `embed-install-script.py`, the Python checkers, `check-all.sh`, README, the Resources path the app loads the agent from), and make Phase 0 evidence harder to follow. Nx needs only a `project.json` in place.

**Proposal:** keep the three applications where they are and record the target tree as the convention for **new** projects (D-P1-01). A move is a later, separate change with this mapping and these preconditions:

| Today | Target | Preconditions for the move |
|---|---|---|
| `macos/` | `apps/desktop/macos/` | Phase 0 closed (G4); `generate-xcodeproj.py`, `embed-install-script.py`, Resources path and `check-all.sh` updated in the same change; Xcode project paths re-verified with a 257-test run |
| `agent/` | `agents/linux/` | Phase 0 closed; WS-3 artifact manifest path and CI reproducible-build job updated together; hash unchanged after the move |
| `control-plane/` | `apps/control-plane/` | Phase 0 closed; `pnpm-workspace.yaml`, compose paths and docs updated together |
| — | `apps/web`, `packages/*` | Created only when a real consumer exists (D-P1-05) |

### 3.2 Repository layout after Phase 1

```
/
├── macos/project.json                 project "macos"
├── agent/project.json                 project "linux-agent"
├── agent/rust-toolchain.toml          channel = "1.95.0" only (remediation 2.6)
├── control-plane/project.json         project "control-plane"
├── control-plane/package.json         postinstall and Prisma scripts removed; nx.includedScripts = []
├── control-plane/tsconfig.json, tsconfig.logic.json   extend tsconfig.base.json
├── control-plane/scripts/test.sh      bash-3.2 compatible (no mapfile)
├── control-plane/docker-compose.yml   images pinned by digest (remediation 2.8)
├── tools/repo-checks/project.json     project "repo-checks" (only a project.json; scripts stay in scripts/)
├── scripts/check-incident-iocs.sh     incident guard (remediation 2.5, Phase 0 path kept)
├── scripts/incident-guard-allowlist.txt
├── scripts/check-no-deps.sh           (remediation 2.6, Phase 0 path kept; already cited by agent/Cargo.toml)
├── .github/workflows/ci.yml, security.yml   written, unverified until G2 + WS-1.4/1.5
├── .github/dependabot.yml             npm (pnpm) and github-actions only
├── .githooks/pre-commit, commit-msg   plain POSIX sh
├── .gitleaks.toml
├── package.json                       private, packageManager pinned, devDependencies only, NO lifecycle scripts
├── pnpm-workspace.yaml                packages: [control-plane]; allowBuilds explicit; strictDepBuilds
├── pnpm-lock.yaml                     generated in the isolated container
├── nx.json                            hand-written; local cache; neverConnectToCloud; no daemon
├── .nxignore                          .claude/, .derived/, agent/target/, dist/, .nx/
├── .node-version                      24
├── tsconfig.base.json, eslint.config.mjs, .prettierrc.json, .prettierignore, .editorconfig
├── .gitignore, .gitattributes         Phase 0 owner A (1.2); Phase 1 only requests entries (section 9)
├── docs/engineering/phase-1/          workspace-and-ci.md, release-and-environments.md, independent-review.md, FINAL-REPORT.md
└── README.md                          "Development" section describing what exists
```

Not created in Phase 1 (spec: no empty packages, no unused config): `apps/web`, `packages/*`, `infrastructure/*`, `.changeset/`, `release.yml`, `deny.toml`, `.npmrc` (unless step 1 shows a needed setting cannot live in `pnpm-workspace.yaml`), `.env.test.example` (test credentials are inline synthetic values in the `test-db` target and the CI service container). Each deferral is recorded in `DECISIONS.md` (D-P1-05).

## 4. Nx project graph

| Project | Root | Tags | Targets (all `nx:run-commands`, native tools only) |
|---|---|---|---|
| `macos` | `macos` | `type:app`, `platform:macos`, `lang:swift` | `resolve` (network), `build`, `test` |
| `linux-agent` | `agent` | `type:app`, `platform:linux`, `lang:rust` | `fmt-check`, `clippy`, `test` (unit, offline), `test-live` (sidecars), `build-linux-x86_64` (digest-pinned container, `--network none`), `verify-artifact` |
| `control-plane` | `control-plane` | `type:app`, `platform:node`, `lang:ts` | `prisma-generate`, `prisma-validate`, `prisma-migrate-dev`, `build`, `typecheck`, `typecheck-logic`, `lint`, `test`, `test-db` (disposable Postgres) |
| `repo-checks` | `tools/repo-checks` | `type:tooling` | `incident-guard` (`sh scripts/check-incident-iocs.sh`), `no-deps` (`sh scripts/check-no-deps.sh`), `secrets` (gitleaks; **fails** if gitleaks is missing) |

The host-smoke `linux-agent:build` from revision 1 is dropped: the host has no cargo, and Linux-only crates do not compile on macOS (unverified). All Rust targets run in a Linux container or a CI Linux runner.

**Edges between applications: none.** There is no `macos:build → linux-agent:*` edge: the app ships the committed blob in `Resources/`, so an edge would imply a freshness that does not exist. A target that writes the tracked binary is **not** added; it belongs to Phase 0 WS-3 under G3a/G3b.

**Guard ordering (blocker fix).** Nx starts sibling `dependsOn` tasks without ordering between them, so the guard must be a **direct** dependency of every target that runs the Prisma CLI, loads `prisma.config.ts`, or executes repository JavaScript config:

| Target | `dependsOn` |
|---|---|
| `control-plane:prisma-generate`, `prisma-validate`, `prisma-migrate-dev` | `repo-checks:incident-guard` |
| `control-plane:test-db` | `repo-checks:incident-guard`, `prisma-generate` |
| `control-plane:build`, `typecheck`, `typecheck-logic`, `test` | `repo-checks:incident-guard`, `prisma-generate` |
| `control-plane:lint` (loads `eslint.config.mjs`) | `repo-checks:incident-guard`, `prisma-generate` |
| `linux-agent:*`, `macos:*` | `repo-checks:incident-guard` |
| `macos:build` | also `macos:resolve` (same `-clonedSourcePackagesDirPath`) |
| `macos:test` | `macos:build` |

The shorthand `repo-checks:incident-guard` stands for the object form `{ "projects": ["repo-checks"], "target": "incident-guard" }`; the exact syntax for the pinned Nx version is **[verify-in-container]**, and the planted-line test below catches a wrong form. Nx finishes every `dependsOn` task before the dependent task starts, so `prisma-generate` (and therefore `prisma.config.ts`) can never run before the guard has passed, whichever target is invoked.

**Acceptance test for the ordering (remediation 2.1 planted-line test).** In a scratch copy inside the container, plant a line longer than 300 characters in `control-plane/prisma.config.ts`. For **each** of `prisma-generate`, `prisma-validate`, `prisma-migrate-dev`, `test-db`, `build`, `typecheck`, `typecheck-logic`, `lint` and `test`, run `nx run control-plane:<target> --skip-nx-cache` and show it fails in `repo-checks:incident-guard` with no `prisma` process started (a sentinel write in the planted line must not appear). Repeat with the planted line in `eslint.config.mjs` for `lint`.

**npm-script inference.** `control-plane/package.json` loses every script that runs the Prisma CLI (`postinstall`, `build`, `prisma:generate`, `prisma:migrate`); those actions exist only as Nx targets with the guard. It keeps `start`, `start:dev`, `test`, `typecheck`, `typecheck:logic`, none of which runs the Prisma CLI. It also sets `"nx": { "includedScripts": [] }` so Nx infers no targets from scripts. **[verify-in-container]** with `nx show project control-plane --json` for the pinned Nx version: only the curated targets listed above may appear.

Boundaries: `@nx/enforce-module-boundaries` is deferred until a second TS project exists (D-P1-05). Naming: projects kebab-case by product role; targets verb-noun kebab-case; tags `type:`, `platform:`, `lang:`, `scope:`.

### 4.1 Caching

Local cache only (D-P1-07). `nx.json`: `"neverConnectToCloud": true`, `"useDaemonProcess": false`, no plugins (key names for the pinned Nx version **[verify-in-container]**). CI and the documented local commands also set `NX_DAEMON=false` and `NX_NO_CLOUD=true`. `.nx/` is ignored by `.nxignore` and, once Phase 0 owner A lands the request, by `.gitignore`.

| Cacheable (local only) | Never cached (and why) |
|---|---|
| `linux-agent:fmt-check`, `clippy`; `control-plane:typecheck`, `typecheck-logic`, `lint`, `build`; `repo-checks:no-deps` | `repo-checks:incident-guard`, `secrets` (security checks always run); `linux-agent:build-linux-x86_64`, `verify-artifact` (provenance checks always rebuild; a cache hit on a suspect machine would replay "pass" and restore a binary from `.nx/cache`); `control-plane:prisma-generate` (executes `prisma.config.ts`, the P0-002 vector; always re-run after the guard); `prisma-validate`, `prisma-migrate-dev`, `test-db` (load `prisma.config.ts`, external daemon); `linux-agent:test` (until silent skips are surfaced, E-13 / remediation 4.9); `linux-agent:test-live`; `macos:resolve` (network), `macos:build`/`test` (machine-local signing; tests write `~/Library`, D-03); anything touching `.env*` |

Named inputs exclude `.env*`, `dist`, `src/generated`, `.derived`, `target`, `.nx`. No target uses a host runtime input such as `rustc -V` (the host has no rustc; Rust runs in the digest-pinned image, whose digest is a literal in the command).

**CI cache policy:** no cross-run caching at all in Phase 1. No `actions/cache`, no `setup-node` or pnpm store cache, no Nx cache restore. Every CI run installs from the frozen lockfile and builds from scratch. This removes the PR-writes/main-reads cache-poisoning path. Revisit only with a design where PR runs can read but never write caches used by `main`.

### 4.2 Affected execution

`nx affected` is used on pull requests for speed, with `actions/checkout` `fetch-depth: 0` **[unverified-platform]**. Security jobs (guard, secrets, `pnpm audit`, workflow lint) run on **every** PR regardless of affected status. Base: the restored `main` after WS-1.4/1.5. Before that, CI does not run at all; locally the base is `6757ba7`.

## 5. pnpm workspace, machines and network

### 5.1 Workspace

- `packageManager: "pnpm@<exact>"` and `devEngines.packageManager` with fail-on-mismatch. The exact version is chosen in the step 1 spike after checking pnpm 12 semantics (`allowBuilds`, `strictDepBuilds`, how workspace lifecycle scripts are treated) **[verify-in-container]**. pnpm is installed as a pinned standalone binary, checksum recorded on first download and re-verified on every later download (Corepack is not bundled with Node 25+).
- Node: **24** (`.node-version` `24`, `engines.node ">=24.15 <25"`). Node 24 moved to Maintenance LTS on 2026-10-20 and Node 26 has been Active LTS since 2026-10-28 (`docs/reference/backend-stack.md` §1.3). Phase 1 stays on 24 because every Phase 0 result was recorded on it and the Nest CLI floor is 24.15. Moving to 26 is a separate, tested change (D-P1-06).
- `pnpm-workspace.yaml`: `packages: ["control-plane"]` (explicit, never `**`, so nested `.claude/worktrees/*` copies are never picked up). `strictDepBuilds: true`.
- **`allowBuilds` is derived, not assumed.** After the container install, list every package with an install script (`pnpm ignored-builds` or the pnpm 12 equivalent **[verify-in-container]**) and give each an explicit reviewed entry. Expected candidates, all default `false` and each verified in the container: `prisma`, `@prisma/engines` (runtime engine fetch instead, see N5), `argon2` (prebuild loaded at runtime), `esbuild` (pulled in by `tsx`; its platform binary arrives as an optional dependency), `nx` (explicit `false`), plus any other package the listing shows (for example `@nestjs/core`, or resolvers pulled in by ESLint plugins). An entry may be `true` only with a recorded reason and a container test showing the target fails without it. With `strictDepBuilds`, any unlisted package with a build script fails the install, which is the intended detection.
- Root `package.json`: **no lifecycle scripts**, devDependencies only. CI installs with `pnpm install --frozen-lockfile` and the workspace ignore-scripts policy (location verified in step 1).
- Lockfile: one root `pnpm-lock.yaml`, supersedes remediation 2.4's `control-plane/package-lock.json` (D-P1-02). Generated in the isolated container. The diff has two parts: (a) the control-plane closure against Agent B's 307-package baseline, line by line; (b) the tooling additions (Nx, ESLint, Prettier and their transitive packages), listed separately and checked against the D-P1-09 approval list. Only `registry.npmjs.org`, integrity present.
- Undeclared deps become hard failures under pnpm's isolated layout: `@nestjs/cli`, `tsx`, `@types/express` are declared in remediation 2.2; the `ioredis` decision follows remediation 5.7.
- Nest's optional-peer loading of `@nestjs/platform-express` / `platform-socket.io` under pnpm is verified by a container boot test **[verify-in-container]**.

### 5.2 New dependencies and tools (founder approval, D-P1-09)

Remediation §5 says "No new dependency without approval." Phase 1 adds:

| Item | Kind | Where it runs | Install script? |
|---|---|---|---|
| `nx` (exact pin) | npm devDependency (root) | container; clean machine after 0.4; CI | yes (postinstall) — `allowBuilds: false` |
| `eslint`, `@eslint/js`, `typescript-eslint` | npm devDependencies (root) | same | verify in container |
| `prettier` | npm devDependency (root) | same | verify in container |
| `@nestjs/cli`, `tsx`, `@types/express` | npm devDependencies (control-plane) | same | `tsx` → `esbuild` (yes) — `allowBuilds` decided in container |
| pnpm (standalone binary) | tool | container; clean machine; CI | n/a |
| Node 24 container image (digest-pinned) | image | container; CI job container | n/a |
| gitleaks (pinned release + SHA-256) | CI binary; optional on the clean machine | CI; clean machine | n/a |
| zizmor (one workflow linter; distribution method pinned at approval) | CI binary | CI | n/a |
| `actions/checkout`, `actions/upload-artifact`, `actions/attest-build-provenance` (conditional), `actions/dependency-review-action` (conditional) | GitHub Actions, pinned to full SHAs | CI | n/a |

Not added: import-ordering ESLint plugins (they pull resolvers with install scripts), Husky/Lefthook/commitlint (D-P1-04), cargo-deny, cargo-audit, actionlint, Changesets.

### 5.3 Which machine runs what

| Machine | Allowed in Phase 1 | Not allowed |
|---|---|---|
| **Isolated container** on the Mac (Docker Desktop; mounts only a copy of the worktree, per G1). Node 24 image and `rust:1.95.0-bookworm@sha256:6258907a…`, both digest-pinned. `6258907a…` is a multi-arch index digest (`artifact-provenance.md`); fmt/clippy/test use its native arm64 variant, which is **[verify-in-container]** — if it is unusable, Rust targets wait for approval 9.1 (amd64) or CI | pnpm install, Nx, every `control-plane` and `repo-checks` target, every `linux-agent` target except `build-linux-x86_64` (needs amd64, blocked by E-00 until approval 9.1), the planted-line tests, lockfile generation | Host mounts other than the worktree copy; any secret or credential |
| **Suspect Mac host** before WS-0.4 | Edits in the isolated G1 worktree; `git`; `sh scripts/check-incident-iocs.sh` (POSIX shell, no install); direct `xcodebuild` with the exact flags from `macos/project.json` (build only, see H-list); `git config core.hooksPath .githooks` | Any Node, pnpm, Nx, gitleaks, rustup or cargo install; running Nx; `macos:test` before remediation 6.4 lands (it writes `~/Library` and the login keychain, D-03) unless the founder approves H2; any `xcodebuild` invocation (including `-list`) outside the approved `macos` commands; push |
| **Clean machine** after WS-0.4 | Host install from the reviewed lockfile (`--frozen-lockfile`, allowBuilds policy); Nx including `macos:*` targets; full hooks (Prettier, ESLint, gitleaks); the `nx show projects` / `nx graph` acceptance runs; independent reproducible-build host for WS-3 | Re-using `node_modules` from the container (wrong platform: linux/arm64 native binaries for Nx, argon2, Prisma) |
| **GitHub Actions** after G2 + WS-1.4/1.5 | `ci.yml`, `security.yml` | Secrets on PR jobs; `pull_request_target`; self-hosted runners; cross-run caches |

Until WS-0.4, the macOS project is verified by first running `sh scripts/check-incident-iocs.sh` (Nx is not there to enforce the guard) and then the exact `xcodebuild` command lines that `macos/project.json` contains (the targets and the commands are kept identical and compared in review), not through Nx on the host.

**Git hooks degrade, never install.** Each hook step checks for its tool first. The incident guard is POSIX shell and always runs; a guard failure blocks the commit. If gitleaks, `node_modules/.bin/prettier`, `node_modules/.bin/eslint` or `rustfmt` is missing, the hook prints `SKIPPED: <tool> missing — <check> not run locally; CI enforces it` to stderr and appends a `Hook-Skipped: <tool>` trailer to the commit message (via `commit-msg`), so a skipped check is visible in history and review. On the suspect Mac all three are expected to be skipped. Hooks never download or install anything.

### 5.4 Network and host actions that need a founder decision (D-P1-10)

Phase 0 G1 allows only: (1) `npm ci --ignore-scripts` / lockfile generation from `registry.npmjs.org` in an isolated container; (2) pulling the digest-pinned images already named in the remediation plan; (3) `rustup` installing 1.95.0. Phase 1 needs the following **extension** of that list. Each item needs an explicit yes; anything declined moves to the clean machine (after WS-0.4) or to CI (after G2).

| # | Action | Source | Pin | Machine | When |
|---|---|---|---|---|---|
| N1 | pnpm installs and lockfile generation (pnpm instead of npm; includes the D-P1-09 tooling) | `registry.npmjs.org` | lockfile integrity after first generation | container | steps 1, 6 |
| N2 | Pull the Node 24 image | Docker Hub `node:24-bookworm-slim` | digest recorded at approval | container, CI | step 1 |
| N3 | Download pnpm standalone binary | pnpm GitHub releases | exact version + SHA-256 | container; later clean machine, CI | step 1 |
| N4 | Pull Postgres 16 image for `test-db` | Docker Hub | the same digest remediation 2.8 pins | container | step 12 |
| N5 | Prisma engine download, only if step 1 shows Prisma 7 still needs one (schema engine for validate/migrate) | `binaries.prisma.sh` | Prisma version pin; Prisma's own checksum check | container only | step 1 onward |
| N6 | SPM package resolution for `macos:resolve` (swift-nio, swift-nio-ssh, swift-crypto and transitive Apple packages, 7 pins in `Package.resolved`) into `.derived/spm` | `github.com` | `Package.resolved` revisions | suspect Mac (H1) or defer to clean machine / CI | step 12 |
| N7 | gitleaks binary | gitleaks GitHub releases | version + SHA-256 | CI; optionally clean machine; **not** the suspect Mac | after G2 |
| N8 | zizmor | release binary or image | version + checksum/digest | CI only | after G2 |
| H1 | `xcodebuild` resolve + build on the suspect Mac (writes `.derived/` in the worktree) | — | — | suspect Mac | step 12 |
| H2 | `xcodebuild test` on the suspect Mac **before** 6.4 (writes `~/Library` and the login keychain; cleanup is Phase 0 approval 9) | — | — | suspect Mac | recommended: decline; run on clean machine / CI, or under a separate macOS user |

Rustup component downloads (rustfmt, clippy) are needed only if the pinned image lacks them **[verify-in-container]**; if so, they count under G1 item (3) and the derived image is pinned by digest.

## 6. Native project integration

**linux-agent** (cwd `agent`, all in containers): `rust-toolchain.toml` contains `channel = "1.95.0"` only (no `components`, so rustup never tries to download inside a `--network none` container; whether the image already ships rustfmt and clippy is **[verify-in-container]**). `cargo build`, `test` and `clippy` use `--locked --offline` (zero third-party crates, nothing to fetch); `cargo fmt --check` takes neither flag. `test` runs with `SERVEROS_*`/`DBUS_*` unset and reports skip counts. The Phase 0 baselines (18 clippy warnings, 1085 tests) were measured on rustc 1.100.1, so they are **re-baselined on 1.95.0** in step 12 before any target is declared green.

**build-linux-x86_64 / verify-artifact:** `docker run --platform linux/amd64 --network none rust:1.95.0-bookworm@sha256:6258907a…`, output to `dist/agent/`. Never cached. Needs amd64 emulation (E-00, approval 9.1) or a CI Linux runner. `verify-artifact` compares the build with an expected-hash manifest **owned by Phase 0 WS-3 (owner C, under G3a/G3b)**, not by Phase 1. Facts to state plainly: the bundled blob is `5718477d…` (built on Ubuntu 24.04); the bookworm image reproduces `0d2d39a5…` (C-03). So `verify-artifact` **fails today by design** until WS-3.1 replaces the blob; it is reported but not a required check until G3b. Manifest update flow (WS-3 owns it): any PR that changes agent source or the blob updates the manifest in the same PR, with the hash produced on two independent hosts (CI runner plus the 9.2 VM or the clean machine); a hash produced on the suspect Mac does not count. CI runs the reproducible build on every PR that touches `agent/**` or the manifest, and on `main`.

**macos** (cwd `macos`): one-shot `xcodebuild` (never the `build-macos.sh` loop). Flags: `-derivedDataPath ../.derived -clonedSourcePackagesDirPath ../.derived/spm`; `build` and `test` add `-disableAutomaticPackageResolution -onlyUsePackageVersionsFromResolvedFile -skipPackageUpdates`; ad-hoc signing; no `-skipPackagePluginValidation` (D-04). Logs and `.xcresult` go to `dist/macos/`. `macos:build` depends on `macos:resolve`. Nx project inference is not used for Xcode.
**SPM network control is unverified (P1-005).** Stage 1A observed `xcodebuild -list` fetching packages despite these flags. Until a run with networking disabled shows `build` and `test` do not fetch once `resolve` has populated `.derived/spm`, the statement "only `resolve` uses the network" is an **assumption**, not a mitigation. Verification happens on the clean machine or in CI.

**Python checkers:** wrapped as a `repo-checks:static` target only after the A-07 sign-off covers them.

## 7. Shared configuration

- `.editorconfig` (UTF-8, LF, final newline; Swift 4 spaces, Rust per rustfmt, TS 2 spaces).
- `.gitattributes` and `.gitignore` are **Phase 0 owner A's** files (remediation 1.2: CRLF normalisation, `.gitattributes` creation, review of the attacker-added `node_modules` line). Phase 1 does not edit them. It files these entries with owner A, to land in a separate commit after 1.2 (not inside the restore commit): `.gitignore` `/dist/`, `/.nx/`, `/node_modules/`, `.claude/`; `.gitattributes` binary marker for `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64`. Verified today: `git check-ignore` matches none of `dist/`, `.nx/`, `.claude/`; root `node_modules` is ignored only by the attacker-added line 20.
- `tsconfig.base.json` (strict, `nodenext`, `es2023`); `control-plane/tsconfig.json` and `tsconfig.logic.json` extend it with documented overrides. Typecheck must stay green; any strictness increase that produces errors is listed in `ISSUES.md`, not suppressed.
- ESLint flat config `eslint.config.mjs`, kept minimal (`typescript-eslint` recommended-type-checked, unused detection, test globs; no dynamic imports, no plugins with install scripts). It is executable code, so it is inside the guard scope (section 8). Initial run is report-only. Prettier applies to files changed after adoption; a repo-wide format commit is a separate decision.
- Swift and Rust keep native standards; no SwiftLint (D-P1-05).
- Environment configuration: the control plane already validates env with Zod (`src/config/env.logic.ts`). Phase 1 **does not edit** that file; the silent-production-default audit and the entropy check belong to remediation 5.6 (G-18, owner F). Phase 1 documents environment boundaries only (section 8).

## 8. Developer experience, CI, security, release, environments

**Git hooks:** plain POSIX shell in `.githooks/`, enabled with `git config core.hooksPath .githooks` (documented one-line setup, no setup script). No Husky/Lefthook/commitlint (D-P1-04). `pre-commit`: incident guard (blocking) → gitleaks on staged changes → Prettier/ESLint on staged TS → `rustfmt --check` on staged `.rs`; each tool-dependent step degrades as in section 5.3. Target < 5 s. `commit-msg`: Conventional Commits with the spec's types incl. `security`; rejects messages that look like secrets; adds `Hook-Skipped:` trailers. Bypass: `--no-verify` only with a `[hook-bypass: reason]` trailer; CI re-checks everything.

**Incident guard scope (extends remediation 2.5).** In addition to 2.5's checks, the guard covers every file that runs code on a routine action, the same class as A-03 (`runOn: folderOpen`) and P0-002 (loader inside an executed config): `.githooks/**`, `eslint.config.mjs`, `control-plane/prisma.config.ts`, `nx.json` and every `project.json` (command strings), `package.json` and `control-plane/package.json` (any lifecycle script fails), `pnpm-workspace.yaml`, `.github/workflows/**`, `.vscode/**`. Checks: lines over 300 characters, `eval`/`new Function`, `child_process`/network calls in config files, `curl`/`wget`/base64 pipelines in hooks and command strings, known IOCs. These paths are listed as **execution surfaces** that need independent review on every change. A GitHub CODEOWNERS rule is not proposed: a single-account repository cannot approve its own pull requests, so it would block or be bypassed. Review by P1-R (and Phase 0 9.3) is the control.

**CI (`.github/workflows/`)**, all actions pinned to full SHAs, `permissions: {}` at top, per-job minimum, `concurrency` groups, no `pull_request_target`, no secrets on PR jobs, no cross-run caches, Node jobs run inside the digest-pinned Node container:
- `ci.yml` — PR + `main`. Order in every job: checkout (`fetch-depth: 0` where affected is used) → incident guard → install pinned pnpm → `pnpm install --frozen-lockfile` → Nx graph check → targets. Node job: control-plane lint, typecheck, build, test; `test-db` with a digest-pinned Postgres service container; `prisma-validate`. Rust job on `ubuntu-24.04`: fmt-check, clippy, test, no-deps. Reproducible build job (on PRs touching `agent/**` or the manifest, and on `main`): `build-linux-x86_64` + `verify-artifact` (reported; required only after G3b), SHA-256 manifest, artifact upload with short retention. macOS job: pinned versioned runner label (never `macos-latest`), Xcode selected with `DEVELOPER_DIR` to the Xcode version the 257-test baseline used (27.3) **[unverified-platform: availability on hosted runners; if missing, re-record the baseline on the runner's Xcode and note the difference]**; runs on PRs touching `macos/**`, `macos/project.json` or workflows, and on `main`.
- `security.yml` — every PR and weekly: incident guard, gitleaks (diff on PR, full history on schedule), `pnpm audit --audit-level high`, zizmor on `.github/workflows/`. Conditional jobs, enabled only if the repo's visibility and plan support them (D-P1-12) **[unverified-platform]**: `actions/dependency-review-action` (needs the dependency graph, or GHAS on private repos), `actions/attest-build-provenance` (private-repo support depends on plan).
- Dependabot: `npm` (pnpm lockfile) and `github-actions` only, no auto-merge. No `cargo` entry (zero third-party crates, nothing to update) and no `swift` entry (no `Package.swift`; SPM is managed through the Xcode project, which Dependabot's swift ecosystem does not read). Both are deferred until a crate or a `Package.swift` exists (D-P1-05).
- `release.yml` is **not written** in Phase 1: there is no artifact to release and no signer (D-06). The release process is documented in `release-and-environments.md` and implemented when both exist.

All CI items remain **unverified** until G2 and WS-1.4/1.5.

**Supply-chain policy:** Critical blocks merge and release; High blocks release, merge only via a documented exception in `ISSUES.md` with owner and expiry; Medium/Low tracked. No-deps for Rust is enforced by `scripts/check-no-deps.sh` (no cargo-deny/cargo-audit while there are zero third-party crates). Secret findings follow the spec's exposure procedure; no secret value is ever copied into docs.

**Release versioning (documentation only):** independent SemVer per component; tags `desktop-vX.Y.Z`, `agent-vX.Y.Z`, `control-plane-vX.Y.Z`; versions from `agent/Cargo.toml` `[workspace.package]`, Xcode `MARKETING_VERSION`/`CURRENT_PROJECT_VERSION`, `control-plane/package.json`. Changesets deferred. Changelogs from Conventional Commits per scope. **Protocol versioning between desktop, agent and control plane is product code in WS-4/5/6 territory; it is recorded as an open requirement for a later phase (P1-014), not Phase 1 work.**

**Environments (documentation only):** development (compose with digest-pinned images from 2.8, safe dev credentials), test (CI service containers, synthetic credentials, no production data), staging and production as configuration boundaries and requirements only. Separate secrets per environment; production secrets never in the repo.

## 9. Ownership and reconciliation with Phase 0

Owners are **roles**, and one role owns a file across both phases. Phase 1 agents are prefixed `P1-` so they do not collide with Phase 0 letters. If D-P1-03 is approved, P1-B **is** Phase 0 owner B for the absorbed items (same role, same files), P1-S takes Phase 0 items 2.5 and WS-7, and P1-W takes the toolchain part of 2.6. If D-P1-03 is declined, Phase 0 owners keep their items and Phase 1 waits for them to land.

| Remediation item | If D-P1-03 approved | Files | Notes |
|---|---|---|---|
| 2.1 remove `postinstall` | P1-B | `control-plane/package.json` | after 1.1, 1.2, 2.5. Also removes the Prisma-running scripts (section 4) |
| 2.2 declare deps | P1-B | `control-plane/package.json` | after the 5.7 Redis decision |
| 2.3 controlled upgrades | P1-B | `control-plane/package.json` | before the lockfile |
| 2.4 lockfile | P1-B | `pnpm-lock.yaml` (root) | supersedes `control-plane/package-lock.json` (D-P1-02) |
| 2.5 incident guard | P1-S | `scripts/check-incident-iocs.sh`, `scripts/incident-guard-allowlist.txt` | Phase 0 path kept |
| 2.6 toolchain pin, no-deps | P1-W (`agent/rust-toolchain.toml`), P1-S (`scripts/check-no-deps.sh`) | as listed | `--locked` in `scripts/check-all.sh` **stays with Phase 0 owner C** (A-07 file) |
| 2.7 Swift resolution flags | **not absorbed** — stays with Phase 0 owner C | `scripts/build-macos.sh`, `run.command` | Phase 1 only uses the same flags in `macos/project.json` |
| 2.8 compose digest pins | P1-B | `control-plane/docker-compose.yml` | after 2.4 and 5.7. Its `docs/BUILD-VERIFICATION.md` paragraph (B-13) is supplied by P1-B to Phase 0 L (WS-8 owns that file) |
| WS-7 CI (7.1–7.5) | P1-S | `.github/workflows/*` | 7.4 changes from `npm ci --ignore-scripts` to `pnpm install --frozen-lockfile` with the allowBuilds policy |
| 5.1 argon2 bump | **Phase 0 F**, as the remediation plan's documented exception | `control-plane/package.json`, `pnpm-lock.yaml` | Time-boxed handover: P1-B makes no change to these two files while F's 5.1 branch is open; F regenerates the lockfile in the container and diffs it like 2.4 |
| 5.2, 5.6 new deps (`@nestjs/throttler`, `helmet`) | P1-B, queued after 2.4 | `control-plane/package.json`, `pnpm-lock.yaml` | lockfile regenerated in the container, diff recorded |
| 9.3 review of 2.1–2.6 and WS-7 | P1-R, **before push** | — | includes the line-by-line lockfile diff |

**Lockfile regeneration rule:** any change to a `package.json` regenerates `pnpm-lock.yaml` in the isolated container (or on the clean machine after 0.4), never on the suspect Mac host, and the PR records the package diff with a reason for every added, removed or re-sourced package.

Items that stay in Phase 0 and that Phase 1 must not touch: 1.0–1.5, WS-3 (agent binary and artifact manifest), WS-4/5/6 (product code, including `control-plane/src/**` and `env.logic.ts`), 2.7, `scripts/check-all.sh`, `scripts/*.py`, `install-agent.sh`, `docs/BUILD-VERIFICATION.md`, `.gitignore`, `.gitattributes`.

**Approval dependency:** approving D-P1-02/03 also approves the cross-references in `security/phase-0/remediation-plan.md` §8. A matching supersession entry is to be recorded in `security/phase-0/DECISIONS.md` by the Phase 0 lead on founder approval; it is not recorded yet.

## 10. Agent assignments and file ownership

Five roles (merged from eight in revision 1). Deliverable docs merged from eight to three plus the final report.

| Role | Scope | Deliverable |
|---|---|---|
| P1-Lead | integration, sequencing, acceptance runs | `release-and-environments.md`, `FINAL-REPORT.md`, phase-1 tracking files |
| P1-W (workspace) | Nx graph, native targets, shared TS/lint/format config | section of `workspace-and-ci.md` |
| P1-B (packages; = Phase 0 role B) | pnpm, manifests, lockfile, compose | section of `workspace-and-ci.md` |
| P1-S (supply chain and CI) | guard, no-deps, secrets, hooks, workflows | section of `workspace-and-ci.md` |
| P1-R (reviewer) | independent review before push; writes no repository file | `independent-review.md` |

**Single owner per file** (every path this plan touches):

| File | Owner |
|---|---|
| `nx.json`, `.nxignore`, `macos/project.json`, `agent/project.json`, `control-plane/project.json`, `tools/repo-checks/project.json`, `agent/rust-toolchain.toml` | P1-W |
| `tsconfig.base.json`, `control-plane/tsconfig.json`, `control-plane/tsconfig.logic.json`, `eslint.config.mjs`, `.prettierrc.json`, `.prettierignore`, `.editorconfig` | P1-W |
| `package.json` (root), `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `.node-version`, `control-plane/package.json`, `control-plane/docker-compose.yml`, `control-plane/scripts/test.sh`, `.npmrc` (only if needed) | P1-B (5.1 handover to Phase 0 F as above) |
| `scripts/check-incident-iocs.sh`, `scripts/incident-guard-allowlist.txt`, `scripts/check-no-deps.sh`, `.gitleaks.toml`, `.githooks/pre-commit`, `.githooks/commit-msg`, `.github/workflows/ci.yml`, `.github/workflows/security.yml`, `.github/dependabot.yml` | P1-S |
| `README.md`, `docs/engineering/phase-1/*` | P1-Lead |
| `.gitignore`, `.gitattributes` | Phase 0 owner A (Phase 1 files requests) |
| `scripts/check-all.sh`, `scripts/build-macos.sh`, `run.command` | Phase 0 owner C |
| artifact expected-hash manifest (path chosen in WS-3) | Phase 0 owner C (WS-3) |
| `control-plane/src/**` incl. `src/config/env.logic.ts` | Phase 0 owner F |
| `docs/BUILD-VERIFICATION.md` | Phase 0 L (WS-8) |

## 11. Implementation sequence (Stage 1C–1E) and gates

Implementation branches are cut from the restored base **`6757ba7` + 1.2/1.3** (Phase 0 G1 worktree rule), not from `ff2a9a8`. Every step lands as its own commit in the isolated worktree; nothing is pushed before step 14.

| Step | Work | Machine | Gate / depends on |
|---|---|---|---|
| 0 | Founder approves this plan (P1-G0), Phase 0 G0 and G1, D-P1-09 (deps/tools), D-P1-10 (network extension), D-P1-11 (where `security/` lives) | — | **P1-G0** |
| 1 | Throwaway spike, nothing committed: pnpm 12 lifecycle/allowBuilds/ignored-builds semantics, Nx package install scripts, Nest boot under pnpm, Prisma 7 engine needs, Nx script inference, rust image components | container | P1-G0 + **Phase 0 G1** + D-P1-10 (N1–N3, N5) |
| 2 | P1-S: incident guard + allow-list (2.5), with the extended scope; tested against `git archive` extracts of `2a0714d`, `5834a8a`, `b91dc7e` in a scratch dir no IDE opens | container; guard also runs on the Mac (shell only) | step 1 |
| 3 | P1-B: remove `postinstall` and Prisma-running scripts, add `nx.includedScripts: []` (2.1) | worktree edit | **1.1 signed, 1.2 landed**, step 2 |
| 4 | P1-B: declare deps (2.2) | worktree edit | step 3 + **5.7 Redis decision** |
| 5 | P1-B: controlled upgrades (2.3) | worktree edit | step 4 |
| 6 | P1-B: root `package.json`, `pnpm-workspace.yaml`, `.node-version`; lockfile (2.4) with two-part diff; allowBuilds derived from the listing | container | step 5 + D-P1-09 |
| 7 | P1-W: `nx.json`, four `project.json`, `rust-toolchain.toml`, `.nxignore`; P1-S: `check-no-deps.sh` | worktree edit, verified in container | step 6 |
| 8 | Planted-line acceptance test for every guarded target (section 4); `nx show project control-plane` inference check | container | step 7 |
| 9 | P1-W: shared config (TS, ESLint, Prettier, EditorConfig) | worktree edit, verified in container | step 7 |
| 10 | P1-S: hooks (degrading), `.gitleaks.toml` | worktree edit; hook tested on the Mac (skips expected) and in container | steps 8, 9 |
| 11 | P1-S: `ci.yml`, `security.yml`, `dependabot.yml` (written, not run); P1-Lead: `release-and-environments.md`, README section; Phase 0 owner A: `.gitignore`/`.gitattributes` entries (after 1.2) | worktree edit | step 7 |
| 12 | Stage 1D: run every target where section 5.3 allows; re-baseline Rust on 1.95.0; record command + real output. Mac: `xcodebuild` resolve/build (H1, N6), test only if H2 approved | container; suspect Mac (H1/H2) | steps 2–11 |
| 13 | Stage 1E: P1-R independent review, including Phase 0 9.3 items absorbed (2.1–2.6, line-by-line lockfile diff, WS-7 workflows) and the execution-surface files; no open Critical | — | step 12 |
| 14 | Founder pushes the Phase 1 branch and opens a PR into the restored `main`; CI runs; founder adds the required checks to the **existing WS-1.4 ruleset** (not a second ruleset) | founder, from the clean device or after WS-0.4 | **Phase 0 G2 + WS-1.4 + WS-1.5** + step 13 |
| 15 | Clean-machine runs: host Nx, `macos:*` through Nx, full hooks, `nx show projects` / `nx graph`; FINAL-REPORT | clean machine | WS-0.4 |

## 12. Migration risks and mitigations

| Risk | Mitigation |
|---|---|
| Install or any Prisma command re-triggers P0-002 | Guard (step 2) before postinstall removal (step 3) before any install (step 6); guard is a direct `dependsOn` of every Prisma/config-loading target; Prisma-running npm scripts removed; planted-line test per target (step 8) |
| First lockfile from a suspect machine | Generated in the isolated container; two-part diff; regenerated on the clean machine after WS-0.4 if the reviewer asks |
| Host tooling needed on the suspect Mac | None: Node/Nx only in the container until WS-0.4; hooks degrade with visible `Hook-Skipped` trailers |
| Nested `.claude/worktrees` copies polluting the graph | explicit workspace list; `.nxignore`; `.claude/` entry requested from Phase 0 owner A |
| Nx or plugins with install scripts (2025 malicious nx releases) | exact pin; `allowBuilds: nx: false`; no plugins, no `nx init`, no generators; daemon off; `neverConnectToCloud` |
| New execution surfaces (hooks, `eslint.config.mjs`, Nx command strings, workflows) | inside the guard scope; listed as execution surfaces for independent review |
| Cache replays a provenance or Prisma step | `build-linux-x86_64`, `verify-artifact`, `prisma-generate` never cached; no CI caches |
| Xcode targets reach the network | `build → resolve` edge; no-fetch claim **unverified** until a network-off run (P1-005) |
| Stage 1A-style unplanned `xcodebuild` fetches | rule: no `xcodebuild` (including `-list`) outside the approved `macos` commands (P1-012) |
| False freshness of bundled agent | no app→agent edge; manifest and bundling stay in WS-3 |
| Silent skips cached as green | Rust `test` never cached until skips surfaced |
| CRLF churn | edits to `control-plane/package.json` wait for 1.2 |
| `mapfile` / bash 3.2 | P1-B makes `control-plane/scripts/test.sh` bash-3.2 compatible; verified under `/bin/bash` 3.2 on the Mac (shell only, no install) |
| Incident documents reach GitHub | Phase 1 branches cut from `6757ba7` + 1.2/1.3 carry no `security/` files; location of incident docs is D-P1-11 |
| CI cannot be verified | marked unverified; DoD CI items open until G2 + WS-1.4/1.5 |

## 13. Rollback strategy

**Never rolled back:** the `postinstall` removal, the removal of Prisma-running npm scripts, and the incident guard with its `dependsOn` wiring. Rollback never restores a lifecycle script and never removes the guard. A revert that would do either is rejected in review.

| Change | Rollback |
|---|---|
| New root files (`nx.json`, `.nxignore`, shared config, `.editorconfig`, Prettier files) and `project.json` files | revert the commit; native commands keep working because no files move |
| Root `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `.node-version` | revert the commit; control plane then has no lockfile again (Phase 0 state) — only acceptable together with a decision on remediation 2.4 |
| `control-plane/package.json` dependency declarations / upgrades (2.2, 2.3) | revert those commits only; the security edits from step 3 stay |
| `control-plane/tsconfig*.json` | revert; typecheck re-run in the container |
| `control-plane/scripts/test.sh` | revert; then the `test` target calls `tsx --test` directly |
| `control-plane/docker-compose.yml` digest pins | revert to the previous digests, never to tags |
| Hooks | `git config --unset core.hooksPath`; files can stay |
| Workflows, Dependabot | revert; the WS-1.4 ruleset's required checks updated by the founder |
| README section | revert |
| `.gitignore`/`.gitattributes` entries | Phase 0 owner A's decision |

Each step is its own commit, so each can be reverted alone, subject to the never-rolled-back list.

## 14. Acceptance criteria

Phase 1 Definition of Done (spec §9), with these explicit conditions:
- every native command still works without Node: `xcodebuild` with the documented flags (suspect Mac, H1), `cargo` in the pinned container;
- in the container: `pnpm nx show projects` lists exactly `macos`, `linux-agent`, `control-plane`, `repo-checks`; `nx graph` shows no app-to-app edges and no cycles; `nx show project control-plane` shows only curated targets;
- the planted-line test fails every guarded target before any Prisma or ESLint code runs (section 4);
- control-plane 517 tests reproduce in the container; Rust tests reproduce in the container with the 1.95.0 re-baseline and skips reported; macOS 257 tests reproduce on the clean machine or in CI (or on the suspect Mac only with H2);
- after WS-0.4, on the clean machine: the same Nx commands plus `macos:*` through Nx;
- `secrets` target and CI gitleaks: full-history run with findings dispositioned (runs in CI or on the clean machine; not on the suspect Mac);
- each documented root command executed and its real output recorded in `FINAL-REPORT.md`; anything that needs G2, WS-1.4/1.5, WS-0.4 or E-00 is reported as not run;
- P1-R review completed before push, with no open Critical.

## 15. Decisions requested from the founder

1. Approve this plan (P1-G0).
2. No directory moves in Phase 1 (D-P1-01).
3. pnpm root lockfile supersedes remediation 2.4's npm lockfile (D-P1-02).
4. Phase 1 absorbs remediation 2.1–2.6 (2.6 partly), 2.8 and WS-7 under single role owners; 2.7 stays in Phase 0 (D-P1-03).
5. Plain shell git hooks instead of Husky/Lefthook/commitlint (D-P1-04).
6. Deferrals: Changesets, `packages/*`, `apps/web`, SwiftLint, Nx module-boundary lint, `release.yml`, cargo-deny/cargo-audit/`deny.toml`, Dependabot `cargo` and `swift` (D-P1-05).
7. Node 24 (Maintenance LTS) for Phase 1, 26 later as a separate change (D-P1-06).
8. Local Nx cache only, no Nx Cloud, no daemon, no CI caches (D-P1-07).
9. Phase 1 implementation waits for Phase 0 G1; CI verification waits for G2 + WS-1.4/1.5 (D-P1-08).
10. New npm packages and CI tools in section 5.2 (D-P1-09).
11. Extension of the G1 network allow-list and host actions N1–N8, H1–H2 in section 5.4, each yes or no (D-P1-10).
12. Where the Phase 0 incident documents and these Phase 1 documents live: private storage off GitHub, or in the repo only after it is private and reviewed (D-P1-11).
13. Repository visibility and GitHub plan as an input to CI: decides whether attestation and dependency review are enabled (D-P1-12).
