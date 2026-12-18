# ServerOS — repository architecture (as it exists)

Describes what exists on `ff2a9a8` (2026-12-18). Planned changes are in `IMPLEMENTATION-PLAN.md`, not here.
Source: Stage 1A reconnaissance (no installs, builds or repo scripts run; one deviation: `xcodebuild -list` resolved SPM packages over the network into `~/Library` DerivedData, see `ISSUES.md` P1-012).

## Applications

| Area | Path | Build | Tests | Notes |
|---|---|---|---|---|
| macOS app | `macos/ServerOS.xcodeproj` | xcodebuild; targets `ServerOS` (app, macOS 14+, sandbox + hardened runtime) and `ServerOSTests` (hosted in the app); one shared scheme `ServerOS` | `xcodebuild … test` | No `Package.swift`; SPM through the project: swift-nio-ssh, swift-nio, swift-crypto; `Package.resolved` committed (7 Apple pins). Sources via file-system-synchronized groups, so everything under `macos/ServerOS/` is bundled, including `Kit/SSH/Resources/serveros-agent-linux-x86_64` (SHA-256 `5718477d…69cc`) and `install-agent.sh`. No script build phases. Ad-hoc signing (`CODE_SIGN_IDENTITY = -`, from `2a0714d`, G-12). |
| Linux agent | `agent/` | cargo workspace (resolver 3, edition 2024, rust-version 1.85), 9 crates `serveros-{json,crypto,http,linux,fsops,systemd,docker,pg,agent}`; only `serveros-agent` has a binary | `cargo test --workspace`; one integration test `crates/systemd/tests/live_dbus.rs`; live PG/Docker/D-Bus tests enabled by env vars | Zero third-party crates; no `build.rs`, no `rust-toolchain.toml`, no `.cargo/`. Release profile: `opt-level="s"`, LTO, `panic=abort`, strip. Linux-only code (`cfg(target_os = "linux")`, procfs). |
| Control plane | `control-plane/` | `npm run build` = `prisma generate && nest build` (`@nestjs/cli` undeclared) | `bash scripts/test.sh` → `tsx --test` on `src/**/*.test.ts` (Node test runner; `tsx` undeclared; uses `mapfile`, needs bash ≥ 4) | Tracked files: `package.json`, `tsconfig.json`, `tsconfig.logic.json`, `prisma.config.ts`, `prisma/`, `docker-compose.yml`, `scripts/test.sh`, `.env.example`, `.gitignore`, `README.md`, `src/`. NestJS 12, Prisma 7.10 (`prisma.config.ts` executed by every Prisma CLI command), Socket.IO, Zod env validation (`src/config/env.logic.ts`), `type: module`, Node `>=24`. **No lockfile.** `postinstall: prisma generate` (Phase 0 B-01). Compose: Postgres 16 + Redis 7 (tags, not digests). |

## Dependency edges between applications

None at build time. The macOS app ships a committed agent binary; nothing builds it from `agent/`. The app talks to the agent over SSH/HTTP at runtime and to the control plane over HTTP/WebSocket.

## Scripts

`build.command` → `scripts/build-macos.sh` (endless build loop; writes `build.log`, tracked `test.log` and `build-errors.txt`, `build-status.txt`); `run.command` (one-shot Debug build + launch); `scripts/check-all.sh` (cargo test without `--locked`, control-plane tests, stdlib Python checkers, optional live agent workflow); generators `generate-xcodeproj.py` (would revert the `2a0714d` signing/sandbox settings) and `embed-install-script.py` (writes `InstallScriptEmbedded.swift`). Several are in the Phase 0 A-07 sign-off set.

## Tooling that does not exist

No CI (`.github/`), no git hooks, no `.editorconfig`, `.gitattributes`, ESLint, Prettier, SwiftLint, `.nvmrc`, `.npmrc`, root `package.json`, `nx.json`, `pnpm-workspace.yaml`. Referenced but missing: `scripts/check-no-deps.sh` (cited by `agent/Cargo.toml` line 34), `docs/SECURITY.md`, `scripts/capture-fixtures.sh`, `docs/ROADMAP.md`.

## Build outputs

`.derived/` (repo root, Xcode), `agent/target/`, `control-plane/{dist,node_modules,src/generated}` — all gitignored. Not ignored today: root `dist/`, `.nx/`, `.claude/` (`git check-ignore` matches none); root `node_modules` is ignored only by the attacker-added last line of `.gitignore` (A-09). `.gitignore`, `control-plane/package.json` and `control-plane/prisma.config.ts` are CRLF (A-08). `test.log`, `build-errors.txt` — tracked (Phase 0 D-01). Linked git worktrees live under `.claude/worktrees/` inside the main checkout, excluded only via local `.git/info/exclude`.

## Machine toolchain observed

Xcode 27.3, Swift 6.4.4, Node 26.13.1 (fnm), pnpm 12.18.0 (Homebrew, native binary), no corepack, no Nx, no cargo, no rustc, no gitleaks on the host. This host is the presumed-compromised Mac (P0-005); none of these host Node tools is used by the Phase 1 plan before WS-0.4. Node 24 is in Maintenance LTS since 2026-10-20; Node 26 is Active LTS since 2026-10-28.
