# Build and artifact integrity — Stage 0B, Agent C

| Field | Value |
|---|---|
| Agent | C — Build & Artifact Integrity |
| Date | 2026-12-18 (all commands run 11:12–11:35 UTC) |
| Baseline commit | `6757ba7d736361b2f18e757d51f97456296cce78` |
| Host | macOS 27.2.1 arm64, Docker 29.9.3 (amd64 containers under emulation) |
| Scratch | `/private/tmp/claude-501/s/729264484915/scratchpad/agent-c/` |
| Companion document | `security/phase-0/artifact-provenance.md` (provenance record and binary analysis) |

## Headline

1. **Both committed agent binaries reproduce bit-for-bit from source.**
   - The current bundled binary (SHA-256 `5718477d…69cc`, first added in `2a0714d`) is byte-identical to a build of `6757ba7:agent`. Two independent builds matched.
   - The pre-incident binary (blob `7207169b…`, SHA-256 `9a554650…af16`, in `b3aa860` and `6f95f01`) is byte-identical to a build of `6f95f01:agent`.
   - Build environment: rustc 1.95.0 on Ubuntu 24.04 with `gcc-13 13.3.0-6ubuntu2~24.04.1` and glibc `2.39-0ubuntu8.9`. The archive was pinned to the 2026-09-12 snapshot.
   - Conclusion: neither binary contains code that is not in the corresponding source tree. Whether that source is safe is Agent E's question, not this one.
2. **The release build is deterministic** for a fixed toolchain image. Three builds in fresh containers, one of them at a different source path, all gave the same SHA-256. No extra flags were needed.
3. **The bundled binary does not run on two of the distributions the project says it supports.** It requires `GLIBC_2.39`, so it fails on Ubuntu 22.04 (glibc 2.35) and Debian 12 (glibc 2.36). This was confirmed empirically using a rebuilt binary that has the same symbol-version table. The resources README claims "glibc 2.17+", which is wrong.
4. **There is no trust anchor for the agent artifact.** The app hashes whatever file is in its bundle and checks that the same bytes arrived on the server. That catches transfer corruption. It does not establish authenticity. Nothing records the expected checksum: there is no manifest, no signature, no pinned toolchain, and no build step in Xcode or CI.
5. **Candidate for Stage 0D:** `0d2d39a54f08c40b72326afb616e3f8571d1f957ca1d01d82cbcd7df6a667662`. It was built from `6757ba7` in the official `rust:1.95.0-bookworm` image, pinned by digest. It needs only glibc ≤ 2.34 and was verified to run `version` on Ubuntu 22.04, Debian 12 and Ubuntu 24.04. It is **not** installed into the repo; replacing the bundled binary needs founder approval in Stage 0D.

## 1. Build and ship map

```
agent/ (Rust workspace, 9 path-only crates, Cargo.lock v4, no registry deps)
   │  manual, off-repo:  cargo build --release   (Resources/README.md:17-24, README.md:92,147)
   │  on "a Linux machine of the target architecture" — host, toolchain, distro unrecorded
   ▼
target/release/serveros-agent
   │  manual copy, committed to git as a binary blob
   ▼
macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64        (1 328 560 B)
   │  Xcode: PBXFileSystemSynchronizedRootGroup "ServerOS" (project.pbxproj:37-41)
   │  → every non-source file under macos/ServerOS/ is copied into the bundle's Resources.
   │  The Resources phases list no files (pbxproj:178-193). No PBXShellScriptBuildPhase:
   │  Xcode never builds the agent and never checks a checksum.
   ▼
ServerOS.app/Contents/Resources/serveros-agent-linux-x86_64
   │  AgentBinary.bundled(for:) — Bundle.url(forResource:) flat, then subdirectory "Resources"
   │  (AgentBinary.swift:50-62). Picked by normalised `uname -m` (x86_64 | aarch64).
   ▼
AgentBootstrap.placeBinary → upload() (AgentBootstrap.swift:700-835)
   │  base64 over SSH stdin → /tmp/serveros-agent-XXXXXXXX (umask 077, 0700)
   │  expected = SHA256(bytes read from the bundle)   ← computed at runtime from the bundled file itself
   │  remote sha256sum/shasum + byte count; mismatch → abort; no sha256sum → byte count only
   ▼
install-agent.sh (base64-piped, run as root via `sudo -n` /bin/sh, AgentBootstrap.swift:597-604)
   │  --binary <tmp path>: cp, then  "$DOWNLOAD" version  executed as root (install-agent.sh:237-240)
   │  install -m 0755 → /usr/local/lib/serveros/serveros-agent, symlink /usr/local/bin/serveros-agent
   ▼
systemd unit serveros-agent (privileged service)
```

### Upgrade path

- `upgradeAgentIfNeeded()` (AgentBootstrap.swift:311-347) compares the SHA-256 of the bundled file with `sha256sum /usr/local/bin/serveros-agent` on the server.
  - If they differ, or if it cannot tell, it reinstalls.
  - It is called automatically from `DatabasesSection.swift:886`.
  - `upgradeAgent()` (no checksum guard) runs when the user picks "Update Agent" (`ServerDetailScreen.swift:174-193`, `updateAgent()`).
- **Consequence:** whatever binary sits in the app bundle is pushed to every managed server and run as root. It happens on the next upgrade trigger and needs no user decision about the artifact itself.

### Download path (`--base-url`, `InstallOptions.BinarySource.download`)

- The script fetches `$BASE_URL/$VERSION/serveros-agent-linux-$ARCH` and `….sha256` from the **same origin** (install-agent.sh:213-234).
- If the checksum file is missing, or the server has no `sha256sum`, the install is refused unless `--allow-unverified` is given. With that flag, it installs anyway with a log warning.
- A same-origin checksum only protects against corruption. Anyone who controls the host controls both files.
- `InstallOptions.extraArguments` is passed straight through (AgentBootstrap.swift:230, 678), so a caller could add `--allow-unverified`. No current caller in `macos/ServerOS` sets it (grep, 2026-12-18).

### Developer path (`.file(URL)`)

Any local file is uploaded with only the transit check. It is not treated as an upgrade candidate (AgentBootstrap.swift:321-325).

### `scripts/build-macos.sh`

- Runs `xcodebuild` Debug with ad-hoc signing (`CODE_SIGN_IDENTITY=-`, `CODE_SIGNING_REQUIRED=NO`), then runs the tests.
- Loops on a `.build-request` file.
- It never builds the agent and never verifies the bundled binary.
- It writes `build.log` and related files into the repo root.

### `scripts/check-all.sh`

- Runs `cargo test --offline --workspace`, without `--locked`.
- Does not build the release artifact and does not compare it with the bundled file.
- Note: in the infected GitHub copy, `check-all.sh` → `check-access.py` imports the EtherHiding loader (P0-002). That copy must not be run. This applies to the GitHub version only, not to `6757ba7`.

## 2. Build inputs and environment dependencies

| Input | Pinned? | Where / evidence |
|---|---|---|
| Agent source | Yes (git) | `6757ba7:agent` tree `231ba021…`; `2a0714d:agent` `ab7f997e…`; `b3aa860`/`6f95f01:agent` `79934884…` |
| Third-party crates | None exist | `Cargo.lock`: 9 workspace packages, no `source =` lines; `--offline` build succeeds with `--network none` |
| Rust toolchain | **No** | No `rust-toolchain(.toml)`, no `.cargo/config.toml`. `rust-version = "1.85"` is only a minimum. Old binaries' `.comment`: rustc 1.95.0 (59807616e 2026-04-14) |
| C toolchain / crt objects | **No** | `.comment` `GCC: (Ubuntu 13.3.0-6ubuntu2~24.04.1)`. The crt objects and libc symbol versions come from the build host's distro |
| glibc (build host) | **No** | Decides the minimum glibc on target. Ubuntu 24.04 host gives a `GLIBC_2.39` requirement |
| Linker | Bundled with rustc | `LLD 22.1.2` (rust-lld, official rustc build) |
| Release profile | Yes | `agent/Cargo.toml`: `opt-level="s"`, `lto=true`, `codegen-units=1`, `panic="abort"`, `strip=true` |
| Target | Implicit | Host triple. No `--target`; README says `x86_64-unknown-linux-gnu` |
| Build-script / proc-macro inputs | None | No `build.rs` anywhere (`find . -name build.rs`: none). The only `env!` is `CARGO_PKG_VERSION` (`lib.rs:54`). No `include_bytes!`/`include_str!` at `2a0714d` or `6757ba7`. The fake font files were never compiled in |
| Swift packages (app) | Partly | `Package.resolved` present. pbxproj uses `minimumVersion` ranges (Agent B scope) |
| Expected checksum / signature for the agent | **None** | No manifest, constant or signature anywhere in the repo |
| CI | None | No `.github/` (Stage 0A) |
| Enforcement script `scripts/check-no-deps.sh` | **Missing** | Referenced in `agent/Cargo.toml` as "enforces this in CI". The file does not exist (`ls scripts/`) |

## 3. Reproducibility result

All builds ran in `--platform linux/amd64 --network none` containers on separate `git archive` copies in scratch. The command was the same each time: `cargo build --release --locked --offline`. Default image environment: `CARGO_HOME=/usr/local/cargo`, `RUSTUP_HOME=/usr/local/rustup`, no `RUSTFLAGS`.

| Build | Image | Source / mount path | SHA-256 of `target/release/serveros-agent` |
|---|---|---|---|
| build1 | `rust@sha256:6258907a…d4a1` (1.95.0-bookworm) | `6757ba7` at `/src/agent` | `0d2d39a5…7662` |
| build2 | same, fresh container + fresh copy | `6757ba7` at `/src/agent` | `0d2d39a5…7662` |
| build3 | same, fresh | `6757ba7` at `/elsewhere/deep/path/agent` | `0d2d39a5…7662` |
| build-noble | ubuntu:24.04 (current, `b70dd3c4…`) + same rustc | `6757ba7` | `3e6c5f6a…429a` (21 bytes differ from bundled: 20 B build-id + 1 B in `.comment`, gcc `~24.04.2` vs `~24.04.1`) |
| build-snap1 | ubuntu `noble-20260905` (`a053cbff…`) + apt snapshot `20260912T000000Z` + same rustc | `6757ba7` | **`5718477d…69cc` = bundled binary** |
| build-snap2 | same, fresh | `6757ba7` | **`5718477d…69cc`** |
| build-pre | same as snap | `6f95f01` | **`9a554650…af16` = pre-incident binary** |

**Reproducible: yes.**

- Nothing beyond the repo's own commands was needed: no `SOURCE_DATE_EPOCH`, no `--remap-path-prefix`, no `CARGO_INCREMENTAL=0`.
- Why it works:
  - Workspace crates are compiled with workspace-relative paths (`crates/agent/src/…`).
  - Standard-library paths are already remapped by the official toolchain (`/rustc/59807616…/library/…`).
  - `strip=true` removes symbols.
  - LTO with `codegen-units=1` removes ordering nondeterminism.
  - Release builds are not incremental.
- No build-host path appears in the output. `strs.py <bin> 4 | grep -E '/src/agent|/elsewhere|/home/|/root/|/Users/|/build/'` gave 2 hits in both the bundled binary and the candidate. Both are the agent's own literals: the protected-path list (`/home`, `/root`) and journal strings. Build3, at a different mount path, produced the same SHA-256.
- **The only thing that changes the output is the toolchain environment:** the rustc version and the distro's crt objects and glibc. That is why it has to be pinned.
- Recommended for Stage 0C (recommendation only, nothing changed):
  - Commit `agent/rust-toolchain.toml` with `channel = "1.95.0"`.
  - Build in `rust@sha256:<digest>` (bookworm or older for glibc ≤ 2.36).
  - Record the digest and output SHA-256 in a manifest.
  - Optionally set `CARGO_INCREMENTAL=0` and `--remap-path-prefix=$PWD=/build` as belt-and-braces.

## 4. Artifact inspection summary

Full detail is in `artifact-provenance.md`.

| | Pre-incident (`7207169b`) | Bundled (`0d519dd5`) | Candidate (bookworm) |
|---|---|---|---|
| SHA-256 | `9a554650…af16` | `5718477d…69cc` | `0d2d39a5…7662` |
| Size | 1 328 000 | 1 328 560 | 1 328 552 |
| Type | ELF64 x86-64 PIE (ET_DYN), stripped | same | same |
| Interpreter | `/lib64/ld-linux-x86-64.so.2` | same | same |
| NEEDED | `libgcc_s.so.1`, `libc.so.6` | same | same |
| rustc (`.comment`) | 1.95.0 (59807616e 2026-04-14) | same | same |
| GCC (`.comment`) | Ubuntu 13.3.0-6ubuntu2~24.04.1 | same | Debian 12.2.0-14+deb12u1 |
| Max GLIBC verneed | **2.39** | **2.39** | 2.34 |
| Routes from `api/mod.rs` present | 53/53 | 53/53 | 53/53 |
| URLs / IPs / chain IOCs | none | none | none |
| Reproduces from | `6f95f01` (bit-for-bit) | `6757ba7` ≡ `2a0714d` Rust (bit-for-bit) | `6757ba7` (bit-for-bit, 3×) |

Glibc compatibility test. Only *rebuilt* binaries were run, with `/agent version`, `--network none --read-only`, and the binary mounted read-only:

| Runtime image | glibc | candidate (bookworm) | noble rebuild (same verneed as bundled) |
|---|---|---|---|
| `ubuntu@sha256:f8094bc5…` (22.04) | 2.35 | `serveros-agent 0.1.0 (api v1)` | ``version `GLIBC_2.39' not found`` |
| `debian@sha256:1d04200c…` (12) | 2.36 | `serveros-agent 0.1.0 (api v1)` | ``version `GLIBC_2.39' not found`` |
| `ubuntu@sha256:b70dd3c4…` (24.04) | 2.39 | OK | OK |

## 5. Findings

### C-01 — No trust anchor for the agent binary: the app pushes whatever is bundled and runs it as root

- **Description:**
  - The only integrity check compares the server copy with the bundled copy: `expected` is computed at runtime from the bundled file.
  - No expected-checksum constant, manifest or signature exists, so a replaced bundle resource is accepted as legitimate.
  - `upgradeAgentIfNeeded` then actively propagates it to every managed server whose hash differs.
  - `install-agent.sh` executes the binary as root (`"$DOWNLOAD" version`) before installing it as a privileged service.
- **Affected component:** `macos/ServerOS/Kit/SSH/AgentBootstrap.swift` (lines 311-347, 700-835), `AgentBinary.swift`, `Resources/install-agent.sh:237-255`.
- **Evidence:**
  - `AgentBootstrap.swift:332` and `:795` compute `SHA256.hash(data:)` of the local file.
  - `grep -rnI "5718\|expectedSHA\|expectedChecksum\|manifest" macos agent` gave no output on 2026-12-18. The only checksum constant in the app is `InstallScript.embeddedChecksum`, which covers the installer script and not the agent binary.
  - Callers: `DatabasesSection.swift:886` (automatic, during database provisioning) and `ServerDetailScreen.swift:193` ("Update Agent" user action).
- **Potential impact:** a malicious artifact committed to the repo, or swapped in a build or app bundle, gets root on every managed server. This is exactly the threat in P0-004.
- **Exploitability:** requires write access to the repo, the build machine or the app bundle. The incident shows repo write access was obtained (P0-003).
- **Severity:** **High.** The current binary is shown to be clean (C-03), so this is a missing control, not an active compromise.
- **Confidence:** High.
- **Recommended remediation (0C):**
  - Record the expected SHA-256 of each released agent in a reviewed manifest compiled into the app, and refuse to upload anything else.
  - Better: sign agent releases with an offline key and verify the signature in the app and in `install-agent.sh`.
  - Build the agent in CI from a pinned toolchain, not by hand.
- **Verification method:** a unit test that a bundled binary with a different hash is refused, and that the manifest hash equals the reproducible-build output.
- **Status:** READY_FOR_REVIEW

### C-02 — Bundled binary requires GLIBC_2.39, so install fails on Ubuntu 22.04 and Debian 12; the README's "glibc 2.17+" claim is false

- **Description:**
  - The binary was built on Ubuntu 24.04. Rust std's weak `pidfd_spawnp`/`pidfd_getpid` references pick up a non-weak `GLIBC_2.39` version-need entry.
  - The dynamic loader rejects the binary on glibc < 2.39.
  - The installer's `"$DOWNLOAD" version` check then fails with "wrong architecture, or a corrupt download", which is a misleading message.
- **Affected component:** `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64`, `Resources/README.md:46-48`.
- **Evidence:**
  - `python3 -I tools/symver.py old/bundled.bin` shows `pidfd_spawnp WEAK GLIBC_2.39` and `pidfd_getpid WEAK GLIBC_2.39`; the verneed flags lack `VER_FLG_WEAK`.
  - Runtime test in §4 used the noble rebuild, which has an identical verneed table and differs from the bundled binary by only 21 bytes (build-id and gcc patch string). Result: ``version `GLIBC_2.39' not found`` on 22.04 and Debian 12.
- **Potential impact:** availability and supportability. This is not a security compromise, but it pushes users toward workarounds such as `.file` or `--base-url` with `--allow-unverified`.
- **Exploitability:** N/A.
- **Severity:** Medium.
- **Confidence:** High.
- **Recommended remediation:** build in a pinned image with glibc ≤ 2.35 (for example the bookworm candidate, max 2.34) or as static musl, and correct the README.
- **Verification method:** run `serveros-agent version` in pinned Ubuntu 22.04 and Debian 12 containers as part of the release check.
- **Status:** READY_FOR_REVIEW

### C-03 — The 2a0714d bundled binary is a faithful build of the agent source (no hidden functionality); the same holds for the pre-incident binary

- **Description:** bit-for-bit reproduction, as in §3. The bundled `5718477d…` equals a build of `6757ba7:agent`, whose Rust code is identical to `2a0714d:agent`: the only diff is the removed fake-font files, which no source references. The pre-incident `9a554650…` equals a build of `6f95f01:agent`.
- **Affected component:** both committed binaries.
- **Evidence:**
  - `out/build-snap1.log`, `out/build-snap2.log`, `out/build-pre.log`; `cmp` reported IDENTICAL.
  - `git diff --stat 2a0714d 6757ba7 -- agent` shows only `api/public/fonts/*` deletions.
  - `git grep include_bytes\|include_str 2a0714d -- agent` finds nothing.
- **Potential impact:** this lowers P0-004 from "unknown provenance" to "provenance established, toolchain environment identified". The binary is exactly as trustworthy as the `2a0714d`/`6757ba7` agent source and the official rustc 1.95.0 and Ubuntu 24.04 toolchain.
- **Exploitability:** N/A.
- **Severity:** Informational. It is positive evidence, but residual risk remains (see Limits).
- **Confidence:** High.
- **Recommended remediation:** still replace the binary in Stage 0D with a pinned, recorded build. It must be pinned because of C-02, and recorded because of C-01.
- **Verification method:** anyone can repeat the build in `docker-noble-snap/Dockerfile` and compare the SHA-256.
- **Status:** READY_FOR_REVIEW

### C-04 — Download path verifies only a same-origin checksum, with an `--allow-unverified` bypass

- **Description:** the `.sha256` file is fetched from the same `--base-url` as the binary. `--allow-unverified` installs without any check. `extraArguments` passes caller flags straight through.
- **Affected component:** `install-agent.sh:79,98,213-234`; `AgentBootstrap.swift:230,672-678`.
- **Evidence:** as quoted. No current caller passes `--allow-unverified` (grep `extraArguments` in `macos/ServerOS`).
- **Potential impact:** with a compromised or mistyped mirror, a root-installed agent can be substituted.
- **Exploitability:** requires the non-default download path. MITM is possible if `--base-url` is `http://`, because the script accepts any URL scheme.
- **Severity:** Medium.
- **Confidence:** High.
- **Recommended remediation:** require a signature (or an app-supplied expected hash passed as `--sha256`), reject non-HTTPS, and remove `--allow-unverified` or confine it to a developer build.
- **Verification method:** installer tests covering a missing or mismatched checksum, an `http` URL, and the flag.
- **Status:** READY_FOR_REVIEW

### C-05 — Unpinned, undocumented, manual agent build; binary committed by hand

- **Description:**
  - There is no `rust-toolchain.toml` and no build image.
  - The build host is not recorded; it was only recoverable through forensics (Ubuntu 24.04, gcc `~24.04.1`, archive state around 2026-09-12).
  - There is no CI and no release manifest.
  - `check-no-deps.sh`, claimed to enforce zero dependencies, does not exist.
  - `check-all.sh` runs `cargo test --offline` without `--locked`.
- **Affected component:** `agent/Cargo.toml`, `agent/` root, `scripts/`, `Resources/README.md`.
- **Evidence:** `ls -la rust-toolchain* agent/rust-toolchain* agent/.cargo` finds nothing; `ls scripts/` has no `check-no-deps.sh`; `agent/Cargo.toml` comment ("`scripts/check-no-deps.sh` enforces this in CI").
- **Potential impact:** provenance cannot be shown without forensic reconstruction. Silent toolchain drift causes C-02-type breakage. The zero-dependency policy is unenforced.
- **Exploitability:** N/A (process gap).
- **Severity:** Medium. This overlaps P0-008.
- **Confidence:** High.
- **Recommended remediation:**
  - Add `rust-toolchain.toml` and a pinned-digest build script or CI job that outputs the binary, SHA-256 and a provenance record.
  - Add `check-no-deps.sh`.
  - Use `--locked` everywhere.
- **Verification method:** two CI runs give the same SHA-256, which matches the manifest.
- **Status:** READY_FOR_REVIEW

### C-06 — BRIEF fact correction: two different binary blobs exist in history

- **Description:** the original BRIEF said blob `0d519dd5` was in every commit. In fact, `b3aa860` and `6f95f01` contain blob `7207169b…` (SHA-256 `9a554650…af16`, 1 328 000 B). `2a0714d` replaced it. The lead has since corrected the BRIEF.
- **Evidence:** `git rev-parse <c>:macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64` for each commit; `git log -- <path>` shows `b3aa860` and `2a0714d`.
- **Severity:** Informational.
- **Confidence:** High.
- **Remediation / verification:** none needed. Both blobs are analysed in `artifact-provenance.md`.
- **Status:** READY_FOR_REVIEW

## 6. Limits — what I could not verify

- **Trusting-trust / toolchain integrity.**
  - The reproduction proves the binary corresponds to the source *given* the official `rust:1.95.0-bookworm` toolchain and the Ubuntu 24.04 snapshot packages.
  - I did not independently bootstrap rustc.
  - A compromised toolchain common to the attacker's build and mine would not show up. This is unlikely: these are official images and the Ubuntu archive is signed.
- **Who built the binary, and on which machine.** That is not recoverable from the artifact. The `.comment` and snapshot date only show the toolchain state around 2026-09-12/13, which is consistent with the `2a0714d` commit date of 2026-09-13 09:38 +0200.
- **Safety of the agent source itself.** That belongs to Agent E. C-03 moves the question from the binary to the source.
- **App bundle contents.** I did not build the `.app` (Agent D's scope). That the Resources folder lands in the bundle is inferred from the synchronized-group configuration, not observed.
- **The Ubuntu snapshot image `agentc-noble-snap-rust195`** (local ID `fc0b77f5…`) is not itself reproducible by digest, because its apt layer was created locally. Its inputs are pinned instead: base `ubuntu@sha256:a053cbff…`, snapshot `20260912T000000Z`, rust image `6258907a…`.
- The bundled binary itself was **never executed**. Its runtime behaviour is inferred from the bit-identical rebuild analysis and from the 21-byte-different noble rebuild.

## Out of scope, for the lead

- `macos/ServerOS/Resources/ServerOS.entitlements` grants `com.apple.security.network.server`. Whether a client SSH app needs that is worth a look in 0C (Agent D/G).
- `scripts/build-macos.sh` writes logs into the repo root and polls a `.build-request` file. That is harmless at `6757ba7`, but any process able to create that file can trigger builds (Agent D).

## Summary table

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| C-01 | High | High | No trust anchor: bundled binary hashed at runtime, auto-pushed and run as root | READY_FOR_REVIEW |
| C-02 | Medium | High | Bundled binary needs GLIBC_2.39, fails on Ubuntu 22.04 / Debian 12; README wrong | READY_FOR_REVIEW |
| C-03 | Informational | High | Bundled (`2a0714d`) and pre-incident binaries reproduce bit-for-bit from source | READY_FOR_REVIEW |
| C-04 | Medium | High | Download path: same-origin checksum, `--allow-unverified`, any URL scheme | READY_FOR_REVIEW |
| C-05 | Medium | High | Unpinned manual build; no toolchain file, manifest, CI; `check-no-deps.sh` missing | READY_FOR_REVIEW |
| C-06 | Informational | High | BRIEF correction: two binary blobs in history | READY_FOR_REVIEW |
