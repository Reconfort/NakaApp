# Phase 0 progress

Owner: lead agent. Updated after every stage.

## Stage 0A — Baseline (2026-12-18)

| Item | Value |
|---|---|
| Branch | `claude/serveros-architecture-spec-be5f14` (git worktree) |
| Commit | `6757ba7d736361b2f18e757d51f97456296cce78` |
| Working tree | Clean; no untracked or ignored files |
| Local `main` | `6757ba7`, at `~/Documents/Unfazed/Products/NakaApp`; untracked `CLAUDE.md` only |
| Second clone | `~/Documents/Unfazed/Creator/Projects/Reconfort_NakaApp`, `main` at `ae2883e`, clean |
| `origin` | `git@github.com:Reconfort/NakaApp.git`; local `origin/main` ref = `3182fe4` (fetched 2026-12-15) |
| GitHub `main` (live, 2026-12-18) | `b91dc7e` — **infected** (see ISSUES P0-001..003) |
| Submodules / LFS | None |
| Git hooks / `core.hooksPath` | None |
| CI | None (no `.github/`) |
| Binary artifacts in tree | `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64` (SHA-256 `5718477d…69cc`) |
| Candidate trusted revision | `6757ba7` — pending Agent A confirmation |
| Isolated investigation copy of GitHub | `/private/tmp/claude-501/s/729264484915/scratchpad/remote-audit.git` (bare) |

Status: **COMPLETED**

## Stage 0B — Parallel investigation

| Agent | Scope | Deliverable | Status |
|---|---|---|---|
| A | Repository security | `repository-security-audit.md` | READY_FOR_REVIEW — lead-verified key claims |
| B | Dependencies and supply chain | `dependency-audit.md` | READY_FOR_REVIEW — lead-verified key claims |
| C | Build and artifact integrity | `build-integrity.md`, `artifact-provenance.md` | READY_FOR_REVIEW — lead re-hashed all artifacts |
| D | macOS tests | `macos-test-verification.md` | READY_FOR_REVIEW — lead-verified (257/257) |
| E | Rust agent tests and security | `rust-agent-verification.md` | READY_FOR_REVIEW — lead-verified E-03, E-00 |
| F | Control plane | `control-plane-verification.md` | READY_FOR_REVIEW — lead-verified F-01, F-06 |
| G | Independent review | `independent-security-review.md` | COMPLETED — lead re-verified G-01, G-02, G-04 |

## Containment (human actions)

| Action | Owner | Status |
|---|---|---|
| Secure **all three** GitHub accounts/orgs (`Reconfort`, `unfazedxperience`, `UnfaXD`): password, 2FA, revoke sessions, tokens (incl. gh CLI OAuth grant, G-04), SSH/deploy keys, OAuth apps; review collaborators; export security logs | Founder | NOT_STARTED — **most urgent**; re-infections continued to 2026-12-15/18 |
| Treat the Mac as compromised from 2026-11-18 (G-01): preserve evidence, forensic triage or clean reinstall; rotate everything stored on or reachable from it | Founder | NOT_STARTED |
| Rotate CI/deploy secrets of repos whose CI built infected trees (Cinemify first: `EXPO_TOKEN`, deploy credentials) | Founder | NOT_STARTED |
| Do not run `dev`/`build`/`install` in any repo listed in ISSUES.md account-wide table until its default branch is verified clean | Founder | NOT_STARTED |
| Do not pull / run npm scripts / open VS Code on GitHub content after 2026-11-21 | Founder | NOT_STARTED |
| Credential rotation | Founder | NOT_STARTED |
| Restore clean GitHub `main` (force-push) | Lead, after explicit approval | BLOCKED — waits for account lockdown |
| Restart Docker Desktop to restore amd64 (Rosetta) emulation broken by Agent E (E-00); stops founder's running postgres/redis containers | Founder, or lead after approval | BLOCKED — needs approval |

## Definition of Done (spec §9) — evidenced status 2026-12-18

Met (3/26 + review): Repository audit completed (NakaApp); dependency audit completed; independent security review completed. Partially evidenced: historical incident scope (now account-wide, incomplete), persistence checks (live only; November not covered), build environment documented, clean builds verified, artifact provenance recorded, SHA-256 verified, macOS failure explained (needs regression decision), migrations verified. Not started / blocked: malicious components remediated (GitHub), credential exposure assessment & rotation, agent rebuilt into bundle, binary replaced, Rust fmt/clippy pass, Rust tests pass cleanly, NestJS tests/boot as shipped, end-to-end workflow (needs disposable VM), CI pipeline, security and build docs updated, **no unresolved critical findings (NOT met)**.
