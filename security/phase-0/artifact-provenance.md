# Artifact provenance — ServerOS Linux agent (x86_64)

Agent C, Stage 0B, 2026-12-18. All commands were run between 11:12 and 11:35 UTC. Host: macOS 27.2.1 arm64, Docker 29.9.3, amd64 containers under emulation. Findings are referenced as C-xx from `build-integrity.md`.

**Nothing in the repository was changed.** The candidate binary lives in scratch only. Replacing `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64` needs founder approval in Stage 0D.

## Part 1 — Provenance record: rebuilt candidate

| Field | Value |
|---|---|
| Artifact | `serveros-agent` (Linux, x86_64) |
| **SHA-256** | **`0d2d39a54f08c40b72326afb616e3f8571d1f957ca1d01d82cbcd7df6a667662`** |
| Size | 1 328 552 bytes |
| GNU build-id | `cb46628d6a6ddebfe4e469787637cfc50bedf608` |
| Location (scratch only) | `/private/tmp/claude-501/s/729264484915/scratchpad/agent-c/out/serveros-agent-linux-x86_64.rebuilt-bookworm` |
| Source commit | `6757ba7d736361b2f18e757d51f97456296cce78`, path `agent/` (git tree `231ba021289eb8398c5d6213ba52cf0290d2f426`, 97 files) |
| Source extraction | `git -C <worktree> archive 6757ba7 agent \| tar -x -C <scratch>/buildN` (fresh dir per build) |
| Build image | `rust:1.95.0-bookworm` = index `sha256:6258907abe69656e41cd992e0b705cdcfabcbbe3db374f92ed2d47121282d4a1` (linux/amd64 manifest `sha256:4c2fd73ef19c5ef9d54bee03b06b2839a392604fbfcd578ed948b71b37c1d7fb`; source `rust-lang/docker-rust@dd106de2`, created 2026-05-20T03:04:03Z) |
| rustc | `rustc 1.95.0 (59807616e 2026-04-14)`, commit `59807616e1fa2540724bfbac14d7976d7e4a3860`, host `x86_64-unknown-linux-gnu`, LLVM 22.1.2 |
| cargo | `cargo 1.95.0 (f2d3ce0bd 2026-03-21)` |
| Build-host libc | Debian GLIBC 2.36-9+deb12u14; GCC crt objects `Debian 12.2.0-14+deb12u1` |
| Target | `x86_64-unknown-linux-gnu` (host default, no `--target`) |
| Profile | `release` from `agent/Cargo.toml`: `opt-level="s"`, `lto=true`, `codegen-units=1`, `panic="abort"`, `strip=true` |
| Environment | Image defaults only: `CARGO_HOME=/usr/local/cargo`, `RUSTUP_HOME=/usr/local/rustup`, `RUST_VERSION=1.95.0`. No `RUSTFLAGS`, no `SOURCE_DATE_EPOCH`, no remap flags |
| Command | `docker run --rm --platform linux/amd64 --network none -v <scratch>/buildN:/src -w /src/agent rust@sha256:6258907abe69656e41cd992e0b705cdcfabcbbe3db374f92ed2d47121282d4a1 cargo build --release --locked --offline` |
| Network during build | none (`--network none`) |
| Output path | `agent/target/release/serveros-agent` |
| Reproductions | build1 `/src/agent` → `0d2d39a5…7662`; build2 (fresh container + copy) → same; build3 at `/elsewhere/deep/path/agent` → same |
| ELF | ELF64 LSB, x86-64, ET_DYN (PIE), interpreter `/lib64/ld-linux-x86-64.so.2`, NEEDED `libgcc_s.so.1`, `libc.so.6`, stripped (no `.symtab`), 0 exported dynsyms, 143 imports |
| Minimum glibc | Highest verneed `GLIBC_2.34` (`__libc_start_main`, `pthread_*`, `dlsym`); `pidfd_spawnp`/`pidfd_getpid` are weak and unversioned |
| `version` output | `serveros-agent 0.1.0 (api v1)`, exit 0, on `ubuntu@sha256:f8094bc5…` (22.04, glibc 2.35), `debian@sha256:1d04200c…` (12, glibc 2.36), `ubuntu@sha256:b70dd3c4…` (24.04, glibc 2.39). Run with `--network none --read-only`, binary mounted `:ro` |
| Route table | All 53 `/v1/...` route literals from `agent/crates/agent/src/api/mod.rs` present as bytes |
| Date built | 2026-12-18 11:15–11:17 UTC |
| Built by | Agent C (Stage 0B) |
| Status | **Candidate.** Not installed. Needs founder approval (Stage 0D) and Agent E's source verdict for `6757ba7` |

Logs: `<scratch>/agent-c/out/build1.log`, `build2.log`, `build3.log`, `glibc-compat.log`, `new-elf.txt`.

### Reference reproduction environment (used to identify the old binaries)

This environment exists for forensics only. **Do not ship from it**, because it produces a `GLIBC_2.39` binary (C-02).

`<scratch>/agent-c/docker-noble-snap/Dockerfile`:

- Stage 1: `rust@sha256:6258907a…d4a1`. Only `/usr/local/rustup` and `/usr/local/cargo` are copied out of it, so this is the same rustc 1.95.0.
- Stage 2: `ubuntu:noble-20260905` = `ubuntu@sha256:a053cbffda9d424679c103c5b4f452297efc3774a1e491c110289f726fbb5d34`, plus `ca-certificates`.
- Then `apt-get update --snapshot 20260912T000000Z && apt-get install --snapshot 20260912T000000Z gcc libc6-dev`.
- Resulting packages: `gcc-13 13.3.0-6ubuntu2~24.04.1`, `libgcc-13-dev 13.3.0-6ubuntu2~24.04.1`, `libc6-dev 2.39-0ubuntu8.9`.
- Local image ID `sha256:fc0b77f5216b9e6c818800226c6daaae0071888f1869ff2242b3c4e6532f522c`.
- Same `cargo build --release --locked --offline`, `--network none`.

## Part 2 — Analysis of the committed (untrusted) binaries

Both blobs were extracted with `git cat-file blob <sha>` into `<scratch>/agent-c/old/` and `<scratch>/agent-c/old-preincident.bin` (mode 0444). They were analysed only with `file`, `shasum`, and two scripts run under `python3 -I`: `tools/elfinfo.py` (ELF header, sections, notes, dynamic, verneed) and `tools/strs.py` (printable strings, length ≥ 6). **Neither committed binary was executed.**

| | Pre-incident | Bundled since 2a0714d |
|---|---|---|
| Git blob | `7207169b389a8a08f4537c8b8fd42ea1b88193e0` | `0d519dd50701e02d0ef8bbd4b5223bbb3fd82f2a` |
| In commits | `b3aa860`, `6f95f01` | `2a0714d`, `6757ba7` (and GitHub descendants) |
| SHA-256 | `9a554650fccbb8922f201114675263166c61f3aea54d928326c28d496337af16` | `5718477d48c74be4e94e1c4b73555b10425e0ae498b0f53ba25cc307535e69cc` |
| Size | 1 328 000 | 1 328 560 |
| `file` | ELF 64-bit LSB pie executable, x86-64, dynamically linked, for GNU/Linux 3.2.0, stripped | same |
| Build-id | `466394ff2d5966cae88d10495bf68fbd40fcd705` | `d25fea83d6873100d449d42f30c3cd04c0fbd027` |
| `.comment` | `rustc version 1.95.0 (59807616e 2026-04-14)`; `Linker: LLD 22.1.2 (/checkout/src/llvm-project/llvm 1cb4e383…)`; `GCC: (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0` | identical |
| ABI tag | Linux 3.2.0 | same |
| NEEDED | `libgcc_s.so.1`, `libc.so.6`; no RPATH/RUNPATH | same |
| Verneed (libc) | GLIBC_2.2.5 … 2.34, **2.39** | same |
| Sections | 33, standard Rust/LLD layout, no extra or unusual sections | same |
| Exports / symtab | 0 exported dynsyms / no `.symtab` | same |
| Route literals (53 in `api/mod.rs`) | 53/53 present | 53/53 present |
| Version string | `serveros-agent` / `CARGO_PKG_VERSION` 0.1.0 (same strings as rebuild) | same |
| **Bit-for-bit reproduction** | **Yes**: build of `6f95f01:agent` (tree `79934884…`, identical to `b3aa860:agent`) in the reference environment gives `9a554650…af16` | **Yes**: two builds of `6757ba7:agent` give `5718477d…69cc` |

### IOC string search (bundled binary)

The bundled binary was searched for case-insensitive `https?://`, `wss?://`, `ethplorer`, `publicnode`, `infura`, `etherscan`, 40-hex `0x` addresses (including the two P0-002 contract addresses), `bsc`/`binance`/`tron`, `curl `, `wget `, `eval`, `base64`, `.onion`, `pastebin`, `discord`, `telegram`, `ngrok`, `vercel`, `github.com` and `raw.git`.

- **No URL, IP address, blockchain endpoint or contract address was found.**
- `base64` only appears as part of the agent's own error messages (for example "key file is not valid base64url").
- `/bin/bash` only appears in a user-shell validation message.
- No string longer than 6 characters is in either committed binary without also being in the corresponding rebuild. That follows from the byte-identity result.

### Diff between pre-incident and 2a0714d binary

The string diff is `diff preinc-strings.txt old-strings.txt`. Apart from compiler-generated instruction-byte noise (short sequences such as `AWAVAUATSH`), the only differences match the 2a0714d source change (`git diff 6f95f01 2a0714d -- agent`):

| Present only in 2a0714d binary | Source origin at 2a0714d |
|---|---|
| `ServerOS can see ` … `% on this server but couldn't sign in.` | `api/mod.rs` new `unauthenticated()` helper (+14 lines) |
| `.serveros-tmp.` (vs `.serveros-tmp`) | `fsops/src/ops.rs`: format changed from `.{name}.serveros-tmp` to `.{name}.serveros-tmp.{}.{}` (diff lines 9602, 9656) |
| `host` added in the packed short-string pool; `serve`/`info`/`java` reordering | `pg.get("host")` added in `config.rs` (diff line 9556). The reordering is inferred to be `.rodata` re-layout; it does not matter, given bit-identity |

- Nothing appears that has no counterpart in source.
- No URL, address or command string was added.
- The size grew by 560 bytes, which is consistent with about 180 added lines of Rust.
- The fake Font Awesome files added in 2a0714d, including the `fa-solid-600.ttf` payload, are **not** referenced by any `include_bytes!`/`include_str!`. They are not in the binary.

### Bundled binary vs rebuilt candidate

- Size: 1 328 560 vs 1 328 552 (8 bytes difference).
- Strings: identical except for three items:
  - The `GLIBC_2.39` version string is absent from the candidate.
  - One adjacent byte differs in the packed literal `…--timestamp=unix%` / `…unixE`. That is the next literal's first byte, caused by layout shift.
  - The GCC crt string: Ubuntu 13.3.0 vs Debian 12.2.0.
- rustc `.comment` is identical.
- The noble rebuild (current Ubuntu 24.04, gcc `~24.04.2`) differs from the bundled binary in exactly 21 bytes: 20 in `.note.gnu.build-id` (offset 0x31c) and 1 in `.comment` (`2` vs `1`). The snapshot rebuild has zero differences.

### Verdict on the committed binaries

- **Provenance established.** Both committed binaries are exact, unmodified products of the repository's agent source at the commits that introduced them. The toolchain was official rustc 1.95.0 on an Ubuntu 24.04 host with the archive state of around 2026-09-12. That fits the `2a0714d` commit time of 2026-09-13 09:38 +0200.
- **No extra functionality was found**, and none is possible beyond what the source contains, under the stated toolchain-trust assumption.
- The 2a0714d binary is still classed as **untrusted for shipping**, for three reasons:
  1. Its trustworthiness reduces to the safety of the `2a0714d`/`6757ba7` agent source, which is Agent E's scope.
  2. It does not run on Ubuntu 22.04 or Debian 12 (C-02).
  3. Nothing in the product verifies it (C-01).
- Recommendation for Stage 0D: replace it with the pinned candidate above, or with a CI build that reproduces the same SHA-256. Record that SHA-256 in a reviewed manifest.

## Not verified

- Independent bootstrap of rustc (trusting-trust). Toolchain trust rests on the official `rust` image and Ubuntu's signed archive.
- The identity of the person or machine that built the committed binaries.
- The `.app` bundle layout. The app was not built in this stage.
- Safety of the agent source itself (Agent E).
