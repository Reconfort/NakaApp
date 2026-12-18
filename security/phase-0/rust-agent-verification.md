# Stage 0B — Rust agent tests and security review (Agent E)

| Item | Value |
|---|---|
| Agent | E — Rust Agent Test & Security Engineer |
| Date | 2026-12-18 (UTC runs 11:14–11:45) |
| Source under test | `git archive 6757ba7 agent` → `/private/tmp/claude-501/s/729264484915/scratchpad/agent-e/src/agent` (scratch copy; repo never mounted) |
| Workspace | 9 crates, `Cargo.lock` has 0 `source =` lines (no registry crates) |
| Status | READY_FOR_REVIEW (two items INVESTIGATING, see table) |

> **Incident caused by this agent: read this first (E-00).** My systemd-as-PID-1 containers ran `systemd-binfmt`. That wiped the Docker Desktop VM's `binfmt_misc` Rosetta registration. **All `--platform linux/amd64` containers on this Mac now fail with `exec format error`**, and that includes any amd64 build Agent C is running. Details are under E-00. I have not tried to repair it, because that is a host-level change.

## 1. Environment

| Component | Value |
|---|---|
| Host | macOS arm64, Docker Engine 29.9.3 (linux/arm64 VM) |
| Base Rust image | `rust:1-bookworm` pinned as `rust@sha256:348bbd81d9ca743b08e1093f830fb4c0460cedbf34e99689bb8f68872a33efd8` (index digest), run with `--platform linux/amd64` under Rosetta |
| Toolchain | rustc 1.100.1 (20ddd0171 2026-11-25), cargo 1.100.1 (3acc79c0c 2026-11-05), clippy 0.1.100, rustfmt 1.11.0-stable, LLVM 23.1.5, host `x86_64-unknown-linux-gnu` |
| Derived image A | `agent-e-rust:1.100.1` = base + `rustup component add clippy rustfmt` (the base image ships without them; components were fetched from the network at build time), image ID `sha256:6b8054ab854585dc330763491aa0b340670da7604dd1c84b17585f0760fd5bee` |
| Derived image B | `agent-e-rust-systemd:1.100.1` (amd64) = A + Debian `dbus-daemon 1.14.10-1~deb12u2` and `systemd 252.39-1~deb12u2` (apt, versions not pinned in the Dockerfile), ID `sha256:a9b9725a…2f3233` |
| Derived image C | `agent-e-rust-systemd-arm64:1.100.1` (native arm64) = base digest + the same apt packages, ID `sha256:0e3e1ded…de48a` |
| PostgreSQL sidecar | `postgres@sha256:a58e0deb74f7f4e9241cabc21dc18b9ba9d1e6d311fe099edbfd52fc8692c811` (16.16, arm64), `--network none` |
| Docker sidecar | `docker@sha256:13e787938caa6db4659ffe840640dddf1c406e2cff139d315df75c3407345ca5` (dind 29.10.2, API 1.57, arm64), privileged, on an `--internal` network; test image `busybox@sha256:5b0da975…41028`, loaded with `docker save \| docker load` and tagged `serveros-test:busybox` (no registry access) |

All test containers ran with `--network none` or joined the PostgreSQL sidecar's network namespace. They mounted only the scratch copy. All sidecars, the network and the volumes were removed afterwards.

**Deviations from the brief:**
- The sidecars and the systemd run are native arm64, not amd64. Under Rosetta, systemd as PID 1 failed with `exec format error`.
- I used `--network container:` plus shared socket volumes instead of a compose file.
- Images B and C install apt packages that are not pinned.

## 2. Results

### 2.1 `cargo fmt --all -- --check`: FAIL

- Exit 1, 12,601 lines of output, **899 diff hunks across 77 of 86 `.rs` files**.
- The diffs are layout only: rustfmt's default `use_small_heuristics` would break one-line `if`/struct literals and long method chains.
- There is no `rustfmt.toml` anywhere at `6757ba7`, so the tree has never been formatted with the default settings. No semantic issue.
- Raw output: `/private/tmp/claude-501/s/729264484915/scratchpad/agent-e/out/fmt.txt`

### 2.2 `cargo clippy --workspace --all-targets --all-features -- -D warnings`: FAIL

- With `-D warnings` the run stops in `serveros-crypto`. With `--keep-going`, five crates fail: linux, pg, http, systemd, crypto.
- Without `-D`: exit 0, **18 distinct warnings, 0 rustc warnings**. Collected with `--message-format=json` and deduplicated by file, line and lint.

| Crate | Lint | Count | Location(s) | Real issue? |
|---|---|---|---|---|
| agent | `result_large_err` | 5 | `api/databases.rs:50,55,77,103,113` | No. Perf/style (≥128-byte `PgError`). |
| agent | `field_reassign_with_default` | 2 | `api/tests.rs:87`, `api/databases.rs:289` | No (test code). |
| agent | `assertions_on_constants` | 2 | `api/docker.rs:582,583` | No. Intentional compile-time guard written as a test. |
| agent | `redundant_closure` | 1 | `api/databases.rs:50` | No |
| agent | `unnecessary_lazy_evaluations` | 1 | `activity.rs:112` | No |
| http | `doc_overindented_list_items` | 2 | `response.rs:6,7` | No |
| http | `type_complexity` | 1 | `response.rs:101` | No |
| crypto | `useless_vec` | 1 | `tests.rs:60` | No |
| linux | `needless_bool` | 1 | `metrics.rs:541` | No (logic is correct) |
| pg | `question_mark` | 1 | `client.rs:693` | No |
| systemd | `needless_range_loop` | 1 | `dbus/marshal.rs:290` | No |

None of the clippy findings is a correctness or security defect.

### 2.3 `cargo test --workspace --locked --offline`

**I could not complete the command as specified (parallel, default threads).** It hung in `systemd/tests/live_dbus.rs` with 20 of 25 tests reported.
- The image had no `dbus-daemon`.
- Four threads were parked in `rt_mutex_schedule` and one in `futex_do_wait`, next to a defunct forked child.
- This looks like a fork/exec deadlock under Rosetta emulation. It is recorded as an observation, not a defect.
- I killed the container after about 7 minutes. Log: `out/test-parallel-hung.txt`.

The totals below come from `cargo test --workspace --locked --offline --no-fail-fast -- --test-threads=1 --nocapture`: exit 0, 11:22:12–11:22:37 UTC, image A, `--network none`. Log: `out/test-serial.txt`.

| Test binary | Passed | Failed | Ignored | Skipped in effect | Real passes |
|---|---|---|---|---|---|
| serveros-agent (lib) | 163 | 0 | 0 | 8 (6 Docker, 1 service manager, 1 journal) | 155 |
| serveros-agent (main) | 0 | 0 | 0 | 0 | 0 |
| serveros-crypto | 17 | 0 | 0 | 0 | 17 |
| serveros-docker | 117 | 0 | 0 | 10 (live daemon) | 107 |
| serveros-fsops | 275 | 0 | 0 | 0 | 275 |
| serveros-http | 35 | 0 | 0 | 0 | 35 |
| serveros-json | 19 | 0 | 0 | 0 | 19 |
| serveros-linux | 159 | 0 | 0 | 0 | 159 |
| serveros-pg | 165 | 0 | 0 | 33 (all of `src/tests.rs`) | 132 |
| serveros-systemd (lib) | 108 | 0 | 0 | 0 | 108 |
| serveros-systemd `tests/live_dbus.rs` | 25 | 0 | 0 | 24 (only `live_bad_address_fails_without_hanging` ran) | 1 |
| Doc-tests (pg 1, systemd 1, others 0) | 2 | 0 | 0 | 0 | 2 |
| **Total** | **1085** | **0** | **0** | **75** | **1010** |

**How "skipped in effect" was counted:**
- No test uses `#[ignore]`. Every live test returns early with `Ok` after `eprintln!`, so libtest reports a pass.
- The count is the occurrences of each skip message in the serial log: `SKIP: no PostgreSQL` 33, `SKIP: dbus-daemon is not installed` 24, `skipping: no docker daemon` 10, `skipping: no Docker daemon on this host` 6, `skipping: no service manager` 1, `skipping: no systemd journal` 1.
- A static count of guarded tests per file agrees: pg 33/33, live_dbus 24/25, docker 10/117, agent API 10/51. Two of the agent's guarded branches did not fire here: `an_unreachable_postgres_is_a_503_not_a_500` and `a_filename_cannot_inject_a_response_header`.

**How each dependency is discovered:**
- **PostgreSQL:** `127.0.0.1:${SERVEROS_PG_TEST_PORT:-55432}` and Unix socket `/tmp`. Fixture roles `serveros` (SCRAM), `md5user` and `trustuser`, with passwords taken from the fixture values in `crates/pg/src/tests.rs`, and the documented `pg_hba.conf`.
- **Docker:** `${SERVEROS_DOCKER_SOCKET:-/var/run/docker.sock}`. The agent harness always uses `/var/run/docker.sock`.
- **D-Bus:** a private `dbus-daemon` per test (needs `dbus-daemon` and `busctl` on PATH). The agent service/journal tests need a real system bus and journal.

### 2.4 Live-dependency runs

| Run | Environment | Result | Live coverage |
|---|---|---|---|
| PostgreSQL | image A amd64, `--network container:agent-e-pg`, shared `/tmp` volume; `-p serveros-pg -p serveros-agent --test-threads=1` | pg 165/165, agent 163/163, exit 0; **0** pg skip lines | All 33 pg live tests ran against PG 16.16: SCRAM, MD5, trust, Unix socket, discovery, the refusal of chained/DDL statements, query-text omission. |
| PostgreSQL + Docker | as above, plus dind socket volume at `/var/run`; `-p serveros-docker -p serveros-agent -p serveros-pg` | docker 117/117, agent 163/163, pg 165/165, exit 0; 0 Docker skips | 10 docker-crate live tests and 6 agent Docker API tests ran. dind events confirm create/start/pause/restart/kill/destroy of 6 `serveros-live-*` containers. |
| D-Bus (serial) | image B amd64, `--network none`, `--test-threads=1` | live_dbus 25/25, 0 SKIP | Real `dbus-daemon` 1.14.10 plus `busctl` 252, with a mock `org.freedesktop.systemd1`. |
| D-Bus (parallel), amd64 | image B, default threads, run twice | **FAILED 20/25 both times** | Panics `Interrupted system call (os error 4)` during connect/SASL. See E-14. |
| D-Bus (parallel), arm64 | image C native, run 3 times | 25/25 each time | The EINTR failures are emulation-triggered. |
| systemd as PID 1 | image C **arm64**, `--privileged --cgroupns=host`, `/lib/systemd/systemd` as PID 1 (systemd 252, `is-system-running` = running); `-p serveros-agent -p serveros-systemd -p serveros-fsops -p serveros-linux --test-threads=1` | all pass, exit 0 | Ran live: `services_either_lists_units…` and `the_journal_either_answers…` (0 skip lines), plus live_dbus 25/25. The amd64 attempt failed (`exec format error`), and this run **caused E-00**. |

**Gaps that remain after the live runs:**
- **The agent API was never exercised against a live PostgreSQL.** The harness uses `Config::default()` (`/var/run/postgresql:5432`), so `an_unreachable_postgres_is_a_503_not_a_500` passed in every run. The `/v1/databases/postgres*` success paths have no live test.
- No test covers privileged account operations (`useradd`/`usermod`/`chpasswd`) end to end. `useradd` is absent from the image, and the API tests only cover validation and refusal paths.
- No test runs under the real hardened systemd unit (capability bounding, `ProtectSystem=strict`).

## 3. Security review: findings

### E-00 — This agent's systemd container wiped Rosetta `binfmt_misc` on the shared Docker VM
- **Description:** Running Debian `systemd` 252 as PID 1 in a `--privileged` container started `systemd-binfmt.service`. It unregisters all `binfmt_misc` entries in the kernel, which is shared by every container, and registers its own. The Docker Desktop Rosetta handler is gone, so every `linux/amd64` container now fails at exec.
- **Affected component:** the developer machine's Docker Desktop VM, not the repository.
- **Evidence:**
  - After the runs, `docker run --rm --platform linux/amd64 agent-e-rust:1.100.1 uname -m` → `exec /usr/bin/uname: exec format error`.
  - A privileged busybox listing of `/proc/sys/fs/binfmt_misc/` shows only `python3.11`, `register` and `status`. There is no rosetta entry.
  - It first appeared right after the amd64 systemd container started (11:3x UTC).
- **Potential impact:**
  - Any concurrent or later amd64 build or test breaks. This includes Agent C's release builds, if they use `--platform linux/amd64`.
  - A stray `python3.11` binfmt entry now exists in the VM kernel.
- **Exploitability:** N/A (operational).
- **Severity:** High (operational, for the investigation). **Confidence:** High.
- **Recommended remediation:** Restart Docker Desktop, which re-registers Rosetta. This needs the founder's approval because it stops their long-running containers. Do not run systemd-as-PID-1 containers with `--privileged` on this host again; mask `systemd-binfmt` in such images.
- **Verification method:** `docker run --rm --platform linux/amd64 <image> uname -m` prints `x86_64`.
- **Status:** BLOCKED — host-level repair needs human approval. Agent C should re-check any amd64 build that started after about 11:35 UTC.

### E-01 — Unauthenticated request bodies are spooled to disk before authentication
- **Description:** For streaming routes (`POST /v1/files/upload`), the HTTP server spools the full body to `<data_dir>/spool` before calling the handler. Authentication runs inside the handler (`guarded`). Each request may be up to 8 GiB, with up to 64 concurrent connections.
- **Affected component:** `serveros-http`, `serveros-agent`.
- **Evidence:**
  - `crates/http/src/server.rs:265-283` (`spool_body` before `handler`), `:28` (`MAX_SPOOLED_BODY` = 8 GiB), `:358-430`; `crates/agent/src/api/mod.rs:141`.
  - Live repro: agent built from the scratch copy, enrolled, `serve` on `127.0.0.1:8723`. An unauthenticated `POST /v1/files/upload` declaring 1 GiB and sending 300 MiB produced **300 MiB on disk in the spool**, and the file was removed on disconnect.
  - A fully sent 5 MiB unauthenticated body got `401` only after it had been spooled.
  - Non-streaming routes similarly buffer up to 4 MiB in memory before authentication (`request.rs:16`).
  - Script: `/private/tmp/claude-501/s/729264484915/scratchpad/agent-e/httprepro/probe.py`
- **Potential impact:** Disk exhaustion on the managed server: database writes and log writes fail. The agent runs as root, so the root-reserved blocks are consumed too.
- **Exploitability:**
  - Default bind is loopback, so any local unprivileged user can do it.
  - Any network peer can do it if `allow_public_bind` is set.
  - No credentials needed.
- **Severity:** Medium. **Confidence:** High.
- **Recommended remediation:** Authorise on the request head (route scope plus bearer token) before reading or spooling any body. Cap concurrent spools and total spool bytes; check free space.
- **Verification method:** A regression test sends an unauthenticated `POST /v1/files/upload` with `Content-Length: 10485760` and only the headers. It should get `401` immediately and leave no file in `spool_dir`.
- **Status:** READY_FOR_REVIEW

### E-02 — Pre-authentication connection exhaustion (slowloris)
- **Description:** Connections are capped at `max_connections` (default 64), counted before authentication. Timeouts are per-read socket timeouts (idle 120 s in `serve`, read 30 s), not total request deadlines. A client that trickles one byte per read holds a slot forever. The request line is read byte by byte (`request.rs:230-258`).
- **Affected component:** `serveros-http`.
- **Evidence:**
  - `server.rs:202-215` (global counter, 503 `agent_busy`), `:233`, `:262`, `:332`; `crates/agent/src/main.rs` (`idle_timeout` 120 s, `read_timeout` 30 s).
  - Live repro: 64 connections each sending one byte every 10 s. A legitimate `GET /v1/health` returned **503 at t = 10…80 s**, which is past both timeouts, and returned 200 immediately after release.
- **Potential impact:** The management plane is unavailable, including the ServerOS app's tunnelled connection.
- **Exploitability:** Any local user (default bind) or network peer (public bind). Trivial.
- **Severity:** Medium. **Confidence:** High.
- **Recommended remediation:**
  - Use an absolute deadline for the request head (for example 10 s) and a minimum transfer rate for the body.
  - Use per-peer connection limits where peer identity exists.
  - Reserve capacity for authenticated or Unix-socket clients.
- **Verification method:** A test opens `max_connections` trickling sockets, waits past the head deadline, and asserts that a new request succeeds.
- **Status:** READY_FOR_REVIEW

### E-03 — Read-scope key-material denial misses SSH host keys, TLS keys and common key names
- **Description:** `is_key_material` denies only `id_rsa|id_ed25519|id_ecdsa|id_dsa` or names ending in `.key`, and only under `/etc/ssl`, `/etc/ssh`, `/etc/pki` or a `.ssh` component. This misses:
  - OpenSSH host keys: `ssh_host_*_key` ends in `_key`, not `.key`.
  - Let's Encrypt `/etc/letsencrypt/live/*/privkey.pem`.
  - `~/.ssh/*.pem` and the FIDO keys `id_ed25519_sk` / `id_ecdsa_sk`.
  - The module comment claims `/etc/ssh` is covered.
- **Affected component:** `serveros-fsops` (`crates/fsops/src/path.rs:108`, `:470-481`), used by `/v1/files/read`, `/v1/files/download` and `/v1/logs/file` (Read scope).
- **Evidence:**
  - Repro harness `/private/tmp/claude-501/s/729264484915/scratchpad/agent-e/repro/src/main.rs` (dummy files in a throwaway container): `PathPolicy::whole_filesystem().resolve()` → **ALLOWED** for `/etc/ssh/ssh_host_{ed25519,rsa,ecdsa}_key`, `/etc/letsencrypt/live/example.com/privkey.pem`, `/home/deploy/.ssh/id_ed25519_sk` and `/home/deploy/.ssh/deploy.pem`.
  - Controls behave as intended: `/home/deploy/.ssh/id_ed25519` and `/etc/serveros/agent.key` are DENIED.
  - `file_roots` defaults to empty, which means the whole filesystem (`crates/agent/src/config.rs:32-34,121`, `state.rs:45-49`).
  - Inferred for the real unit, not run: the default hardened profile grants `CapabilityBoundingSet=CAP_DAC_READ_SEARCH` (`macos/ServerOS/Kit/SSH/Resources/install-agent.sh:338`), so root-only 0600 keys are readable.
- **Potential impact:**
  - Theft of SSH host private keys enables MITM or impersonation of the server, including the SSH channel the ServerOS app itself bootstraps over.
  - Theft of TLS private keys and users' SSH keys.
- **Exploitability:** Needs a valid token with the lowest scope (Read).
- **Severity:** High. Credential theft, gated by authentication. **Confidence:** High.
- **Recommended remediation:**
  - Default `file_roots` to an explicit allow-list.
  - Deny private keys by content sniffing (`-----BEGIN … PRIVATE KEY-----`, `openssh-key-v1`), not by filename.
  - Add `/etc/ssh/ssh_host_*`, `/etc/letsencrypt/{live,archive}` and all of `~/.ssh` except `authorized_keys`/`known_hosts`/`config` to the deny set.
- **Verification method:** Table-driven tests in `fsops/src/path.rs` that assert denial for each path above, plus a content-sniff test with a renamed key.
- **Status:** READY_FOR_REVIEW

### E-04 — Read scope bypasses the Admin-only container environment reveal
- **Description:** Revealing container env needs Admin (`api/docker.rs:124-125`). But Docker keeps the full config, including `Env` in plaintext, at `/var/lib/docker/containers/<id>/config.v2.json`, and the file API allows reading it with Read scope. The same applies to PostgreSQL logs and other files under data directories, which weakens the Admin-only `include_query` control (`api/databases.rs:96-101`).
- **Affected component:** `serveros-agent` scope model × `serveros-fsops` default policy.
- **Evidence:**
  - The repro harness resolves `/var/lib/docker/containers/abc/config.v2.json` → **ALLOWED**.
  - The hardened profile has `CAP_DAC_READ_SEARCH` (`install-agent.sh:338`).
- **Potential impact:** Every container secret (database passwords, API keys) is disclosed to Read-scoped clients.
- **Exploitability:** Needs a valid Read token.
- **Severity:** Medium. **Confidence:** High (policy repro; the real unit's behaviour is inferred).
- **Recommended remediation:** Deny `/var/lib/docker`, `/var/lib/containerd` and database data/log directories by default, or gate them behind Admin.
- **Verification method:** A test that `resolve("/var/lib/docker/containers/x/config.v2.json")` is denied under the default policy.
- **Status:** READY_FOR_REVIEW

### E-05 — Write scope is root-equivalent under the `manage` profile, so the Admin tier is not a boundary
- **Description:** With the default whole-filesystem policy, `resolve_for_create` allows `/etc/cron.d/*` and `/etc/passwd`. Under `--profile manage` (`ProtectSystem=full`, `ReadWritePaths=/etc /var /run /home /srv /opt`, `CAP_DAC_OVERRIDE`/`CAP_SETUID`…), a Write token can therefore drop a root cron job. Also, `POST /v1/users` (Write) accepts a password and any existing group except the literal `root`: `optional_groups` reuses `validate_username`, which only rejects "root". So a Write caller can create a `sudo`/`docker`/`disk` member. Meanwhile, deleting a user, enabling a service and revealing env are Admin-only.
- **Affected component:** `serveros-fsops` default policy, `crates/agent/src/api/users.rs:744-770`, `:671-698`, scope table in `api/mod.rs`.
- **Evidence:**
  - Repro: `resolve_for_create("/etc/cron.d/x")` and `("/etc/passwd")` → ALLOWED.
  - `install-agent.sh:357-361` (manage drop-in). Under the default hardened profile (`:305-308`, `ProtectSystem=strict`, `ReadWritePaths=$CONFIG_DIR $DATA_DIR $RUN_DIR`), writes to `/etc` would fail. This is inferred from the unit, not run.
- **Potential impact:** Any Write-scoped client, or a stolen Write token, becomes root on manage-profile servers.
- **Exploitability:** Needs a valid Write token; manage profile only.
- **Severity:** Medium (design). **Confidence:** High for the code path; Medium for the real-unit effect.
- **Recommended remediation:**
  - Re-tier: file writes outside the roots, group membership in privileged groups, and passwords all need Admin.
  - Use an explicit privileged-group deny list (`sudo`, `wheel`, `admin`, `docker`, `disk`, `shadow`, `adm`, `lxd`).
  - Add a deny set for `/etc/cron*`, `/etc/systemd`, `/etc/passwd`, `/etc/group`, `/etc/pam.d`, `/etc/ld.so.preload`, `/etc/ssh/sshd_config*`.
- **Verification method:** API tests that `POST /v1/users {"groups":["sudo"]}` with a Write token gets 403 and that a `files/write` to `/etc/cron.d/x` is denied.
- **Status:** READY_FOR_REVIEW

### E-06 — The local audit log can be rewritten or evicted through the file API
- **Description:** The activity log lives at `<data_dir>/activity.jsonl` (`/var/lib/serveros`), which is not in `ALWAYS_DENIED`. `DATA_DIR` is writable even in the hardened unit (`install-agent.sh:308`). A Write token can truncate or rewrite the audit trail via `PUT /v1/files/write` or `DELETE /v1/files`. Rotation keeps one 8 MiB generation (`activity.rs:19`, `:232-241`), so flooding events also evicts history. Separately, the deny set hardcodes `/etc/serveros`, but `key_path` is configurable (`config.rs:211`) and a relocated key is not denied.
- **Affected component:** `serveros-agent` (`activity.rs`, `config.rs`), `serveros-fsops` (`path.rs:92-106`).
- **Evidence:** Repro `resolve("/var/lib/serveros/activity.jsonl")` → ALLOWED.
- **Potential impact:** An attacker with a Write token erases evidence of their actions on the server, and the control plane copy is then the only record.
- **Exploitability:** Needs a valid Write token.
- **Severity:** Medium. **Confidence:** High.
- **Recommended remediation:** Add `data_dir`, `key_path`, the config path and `spool_dir` to the deny set at `PathPolicy` construction. Make the log append-only (`chattr +a`) or ship it to the control plane before acknowledging.
- **Verification method:** A test that `PathPolicy` built from a `Config` denies `config.activity_log_path()` and `config.key_path`.
- **Status:** READY_FOR_REVIEW

### E-07 — Replay cache evicts still-valid tokens (FIFO, 4096 entries)
- **Description:** `ReplayCache::insert` pops the oldest entry when it is full, whether or not that entry has expired (`crates/agent/src/auth.rs:394-403`). A token remains acceptable until `exp + 60 s` (`auth.rs:247`), and lifetime can be up to 300 s, so the window is up to 360 s. Once 4096 other tokens have been verified inside that window, a captured token replays successfully.
- **Affected component:** `serveros-agent` auth.
- **Evidence:** Repro: an Admin token was verified, an immediate replay returned `Replayed`, 4096 other valid tokens were verified, and the replay at `now+1` returned **`Ok(("mac", [Admin]))`**.
- **Potential impact:** Replay of a captured privileged request.
- **Exploitability:**
  - The attacker cannot drive the eviction, because minting tokens needs the secret.
  - Replay needs both a captured token (local root, or access at the tunnel endpoint) and about 11.4 or more legitimately verified requests per second over 6 minutes.
  - The code comment assumes about 1 per second.
- **Severity:** Low. **Confidence:** High.
- **Recommended remediation:** When full, evict only expired entries, and otherwise refuse new tokens (fail closed) or size the cache by rate. Use a `HashSet` plus an expiry queue.
- **Verification method:** Unit test in `auth/tests.rs` that reproduces the sequence above and expects `Replayed`.
- **Status:** READY_FOR_REVIEW

### E-08 — Authentication failure rate limiter is keyed by ip:port, so it is ineffective
- **Description:** The limiter key is `PeerInfo::describe()`, which includes the client's source port: `127.0.0.1:<port>` (`crates/http/src/request.rs:76`) or the full `SocketAddr` for remote peers (`server.rs:150`). Every new TCP connection is a new key, so lockout only triggers on a single keep-alive connection. The tracker also evicts its oldest entry once it exceeds 256 (`auth.rs:434-437`).
- **Affected component:** `serveros-agent` auth, `serveros-http`.
- **Evidence:**
  - Live repro: 15 bad tokens on new connections → 15 × `401`, never 429. 15 bad tokens on one keep-alive connection → `401` × 10 then `429` × 5.
  - Unit repro: 1000 attempts with rotating ports → never limited.
- **Potential impact:** Defence in depth is missing. HMAC-SHA256 forgery is still infeasible.
- **Exploitability:** Trivial, but low value.
- **Severity:** Low. **Confidence:** High.
- **Recommended remediation:** Key on the IP only, or on Unix socket credentials. Bound the tracker with LRU plus a global failure budget.
- **Verification method:** A test calling `authorise_at` from distinct ports of one IP expects a 429 after the threshold.
- **Status:** READY_FOR_REVIEW

### E-09 — Integer overflow in the lifetime check accepts an "eternal" token (secret holder only)
- **Description:** `exp - iat > MAX_TOKEN_LIFETIME_SECS` (`auth.rs:253`) uses unchecked `i64` subtraction. With `iat = -6e18` and `exp = 4e18`, a debug build panics and a release build wraps negative, so the check passes. The comment says "a client cannot mint a year-long credential".
- **Affected component:** `serveros-agent` auth.
- **Evidence:** Native arm64 harness `repro/src/bin/overflow.rs` (token signed with a test secret): debug → panic (overflow); release → `Ok(([Admin], 4000000000000000000))`.
- **Potential impact:** A holder of the secret (the enrolled Mac, or anyone who steals the secret) can mint a token that never expires. A debug build panics in the connection thread.
- **Exploitability:** Needs the secret.
- **Severity:** Low. **Confidence:** High.
- **Recommended remediation:** Use `checked_sub`, require `iat <= exp`, and bound `iat` to `[now - MAX_LIFETIME - skew, now + skew]`.
- **Verification method:** Unit test with extreme `iat`/`exp` expects `LifetimeTooLong`/`Malformed`.
- **Status:** READY_FOR_REVIEW

### E-10 — Docker masking covers env only; command, entrypoint and labels are returned verbatim
- **Description:** Masking applies to `Env` keys that match `SECRET_KEY_FRAGMENTS`, or to URL credentials (`crates/docker/src/containers.rs:35-46`, `:519-543`). `labels` (`:191`), `command` and `entrypoint` (`:436`) are emitted unmasked to Read-scope callers. Common leaks include Traefik basic-auth labels, `--password=…` in commands, and `PGPASSWORD`-style values that are passed as arguments.
- **Affected component:** `serveros-docker`, `/v1/docker/containers{,/id}`.
- **Evidence:** Static (lines above).
- **Severity:** Low. **Confidence:** Medium.
- **Recommended remediation:** Apply `logging::redact_text`/`redact_value` to labels and argv.
- **Verification method:** A fixture test with `Cmd: ["app","--db-password=x"]` and a `traefik…basicauth.users` label expects masking.
- **Status:** READY_FOR_REVIEW

### E-11 — `enroll` silently replaces a malformed config with defaults
- **Description:** `enroll()` uses `Config::load(config_path).unwrap_or_default()` and then writes the defaults back over `config_path` (`crates/agent/src/enroll.rs:117`, `:145`). An operator's restrictions in a config with a syntax error are silently discarded on first or `--force` enrollment: `file_roots`, `bind`, `postgres`. Afterwards the agent starts with whole-filesystem access. This contradicts the "malformed config is fatal" rule (`config.rs:154-160`).
- **Affected component:** `serveros-agent` enroll.
- **Evidence:** Static.
- **Severity:** Low. **Confidence:** High.
- **Recommended remediation:** Fail enrollment on `ConfigError::Parse`/`Invalid`, and only default on `NotFound`.
- **Verification method:** A test that `enroll()` on a file containing `{"file_roots":["/srv"],` returns an error and leaves the file unchanged.
- **Status:** READY_FOR_REVIEW

### E-12 — `/v1/stream` accepts the bearer token in the query string
- **Description:** `stream.rs:54-55` falls back to `?token=`. Tokens are single-use and short-lived. I found no request-target logging in `serveros-http` or the agent (grep of `server.rs`, `router.rs`, `api/`), so the agent itself does not leak them. A URL token can still land in shell history, `websocat` logs or proxy logs.
- **Severity:** Informational. **Confidence:** High.
- **Recommended remediation:** Header-only in release builds, or put the token in the WebSocket subprotocol.
- **Verification method:** API test: `?token=` is refused (401) when the feature is off.
- **Status:** READY_FOR_REVIEW

### E-13 — Test suite and lint gates give false assurance
- **Description:**
  - A default `cargo test` reports 1085 passed while 75 live tests (6.9%) do nothing.
  - `scripts/check-all.sh` runs `cargo test … | grep -E "^test result|^error|…"`, so "green" means "compiled".
  - `cargo fmt --check` fails (899 hunks) and `clippy -D warnings` fails, so neither is gated.
  - `Cargo.toml` says `scripts/check-no-deps.sh` "enforces this in CI", but that script does not exist at `6757ba7` and there is no CI (P0-008).
  - There is no automated test of `install-agent.sh` install or upgrade.
- **Affected component:** agent test harness, `scripts/check-all.sh`.
- **Evidence:** §2.3; `git ls-tree -r 6757ba7` has no `check-no-deps.sh`, `rustfmt.toml` or `rust-toolchain*`.
- **Severity:** Medium (process: security regressions in the live paths would ship unnoticed). **Confidence:** High.
- **Recommended remediation:**
  - Make skips visible: `#[ignore]` with `--include-ignored` in a live CI job, or fail when a `SERVEROS_REQUIRE_LIVE=1` env var is set and the dependency is absent.
  - Add a CI job with PostgreSQL, dind and systemd services.
  - Pin the toolchain, gate on fmt and clippy, and add the missing `check-no-deps.sh`.
- **Verification method:** The CI live job reports 0 skip lines.
- **Status:** READY_FOR_REVIEW

### E-14 — D-Bus SASL read and connect do not retry `EINTR`
- **Description:** `crates/systemd/src/dbus/transport.rs:277` (`read_line`) and `UnixStream::connect` (`:177`, `:190`) propagate `ErrorKind::Interrupted`, whereas `connection.rs:192` retries it. Under amd64 emulation, the parallel live_dbus run failed 5/25 twice with `Interrupted system call (os error 4)`. Native arm64 passed 3/3. The agent installs no signal handlers, so production impact is unlikely.
- **Severity:** Informational. **Confidence:** Medium.
- **Recommended remediation:** Retry on `Interrupted` in `read_line` and on connect.
- **Verification method:** The parallel live_dbus run is stable under emulation.
- **Status:** INVESTIGATING (root cause attributed to emulation; not confirmed on real amd64 hardware)

### E-15 — `#![forbid(unsafe_code)]` is present in all 9 library crates but not in the binary crate root
- **Description:** It is present at `agent/src/lib.rs:41`, `crypto/src/lib.rs:16`, `docker/src/lib.rs:36`, `fsops/src/lib.rs:45`, `http/src/lib.rs:12`, `json/src/lib.rs:15`, `linux/src/lib.rs:43`, `pg/src/lib.rs:66` and `systemd/src/lib.rs:57`. It is absent in `crates/agent/src/main.rs`, a separate crate root, and in `systemd/tests/live_dbus.rs` (test-only). `grep -rn unsafe` finds no `unsafe` block anywhere.
- **Severity:** Informational. **Confidence:** High.
- **Recommended remediation:** Add the attribute to `main.rs`, or set `[workspace.lints] rust.unsafe_code = "forbid"`.
- **Verification method:** grep.
- **Status:** READY_FOR_REVIEW

### Observation (not a defect) — parallel test hang under emulation
In the amd64 image without `dbus-daemon`, `live_dbus` hung: threads in `rt_mutex_schedule`, plus a defunct forked child while `have_dbus_daemon()` was spawning. This is attributed to Rosetta fork/exec. Status: INVESTIGATING.

### Reviewed and found sound (no finding)
- **Token verification order:** structural parse → MAC length → constant-time HMAC compare (`crypto/src/lib.rs:80-89`, no early exit) → JSON parse → exp/iat/lifetime → scopes → replay insert last.
- Scope ordering `Read < Write < Admin` via derived `Ord`; `has()` uses `>=`.
- RFC 4231 HMAC vectors pass.
- **fsops traversal:**
  - `normalise` rejects relative paths, NUL, over-long paths and `..` above root.
  - Canonicalisation comes before the containment and deny checks.
  - The `(dev, ino)` check catches hard links and bind mounts.
  - `resolve_for_create` refuses dangling symlinks.
  - `resolve_leaf` does not follow the final link.
  - The remaining TOCTOU window is documented.
- **Shell-outs:**
  - `users.rs` uses argv only.
  - Usernames and groups match `^[a-z_][a-z0-9_-]{0,31}$`, so there is no leading `-`.
  - GECOS rejects `:`/newline, passwords reject CR/LF/NUL (`chpasswd` via stdin), and shells must be absolute and existing.
  - `processes.rs` takes signals from an allow-list and the pid is a parsed `u32` that must have `/proc/<pid>`. pid 1 and the agent itself are refused.
- **`__body_file`** comes only from the server (`server.rs:279`). Router params come only from path segments and no route declares `{__body_file}`, so a client cannot inject an arbitrary source path.
- **`enroll.rs` key file:** `remove_file` then `create_new(true).mode(0o600)` (O_EXCL, no symlink follow). There is no permission race; the directories are restricted to 0700.
- **PostgreSQL query text:** omitted by default, and truncation to 120 characters happens server side and again client side. Admin plus the flag is required. All verified live.
- **Activity log metadata** is redacted by key. No secret-bearing inputs reach `summary`/`resource_id` in the handlers reviewed.
- **HTTP limits:** request line 8 KiB, header block 32 KiB, 100 headers, in-memory body 4 MiB, chunked size bounded, WebSocket frames 1 MiB. The Unix socket is chmod 0600 right after bind (the window depends on umask).

## 4. Installation and upgrade tests (`install-agent.sh`)

- `macos/ServerOS/Kit/SSH/Resources/install-agent.sh` (460 lines) has **no automated test that executes it**.
- Coverage is limited to:
  - `scripts/check-safety.py` (`check_capability_bounding`): a regex check that the base unit's `CapabilityBoundingSet` contains `CAP_DAC_READ_SEARCH`/`CAP_DAC_OVERRIDE`.
  - `scripts/embed-install-script.py --check`: a byte-identity check against `InstallScriptEmbedded.swift`.
- `BootstrapStepTests.swift`, `AgentBinaryTests.swift` and `EnrollmentBundleTests.swift` at `6757ba7` contain 0 references to `Process(`, `/bin/sh`, `bash` or `install-agent`.
- Nothing tests install, upgrade, rollback, the systemd unit hardening, or the `manage` drop-in.

## 5. Out of scope, for the lead

- **Agent B:** the `Cargo.toml` comment claims CI enforcement by `scripts/check-no-deps.sh`, which does not exist. `Cargo.lock` was verified to have zero registry sources.
- **Agent C:** see E-00. amd64 Docker builds on this host are broken until Docker Desktop is restarted.
- The `manage` profile grants `CAP_SETUID/CAP_SETGID/CAP_DAC_OVERRIDE` with `ReadWritePaths=/etc …`, which makes the agent a full root service. It should be re-examined in the threat model (relates to E-05).

## 6. Summary of findings

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| E-00 | High (operational) | High | Agent E's systemd container wiped Rosetta binfmt on the Docker VM; amd64 containers broken | BLOCKED (needs human-approved Docker Desktop restart) |
| E-03 | High | High | Read scope can read SSH host keys, TLS `privkey.pem`, `*.pem`/`*_sk` user keys | READY_FOR_REVIEW |
| E-01 | Medium | High | Unauthenticated upload bodies spooled to disk before auth (8 GiB × 64) | READY_FOR_REVIEW |
| E-02 | Medium | High | Pre-auth slowloris exhausts all 64 connection slots indefinitely | READY_FOR_REVIEW |
| E-04 | Medium | High | Read scope bypasses Admin-only env reveal via `config.v2.json` | READY_FOR_REVIEW |
| E-05 | Medium | High/Medium | Write scope is root-equivalent on the manage profile (cron.d, passwd, sudo/docker groups) | READY_FOR_REVIEW |
| E-06 | Medium | High | Audit log and relocated key not in the deny set; audit tamper via file API | READY_FOR_REVIEW |
| E-13 | Medium | High | 75/1085 tests skip in effect; fmt/clippy/no-deps/install not gated | READY_FOR_REVIEW |
| E-07 | Low | High | Replay cache FIFO evicts unexpired jti after 4096 tokens | READY_FOR_REVIEW |
| E-08 | Low | High | Rate limiter keyed by ip:port, so ineffective | READY_FOR_REVIEW |
| E-09 | Low | High | i64 overflow in lifetime check allows an eternal token (secret holder) | READY_FOR_REVIEW |
| E-10 | Low | Medium | Container labels, command and entrypoint unmasked | READY_FOR_REVIEW |
| E-11 | Low | High | `enroll` overwrites a malformed config with defaults | READY_FOR_REVIEW |
| E-12 | Informational | High | `?token=` query authentication on `/v1/stream` | READY_FOR_REVIEW |
| E-14 | Informational | Medium | D-Bus SASL read and connect don't retry EINTR | INVESTIGATING |
| E-15 | Informational | High | `forbid(unsafe_code)` missing in `main.rs` (no unsafe present) | READY_FOR_REVIEW |

## 7. Could not verify

- The exact parallel `cargo test --workspace --locked --offline` did not finish (emulation hang); I used serial totals instead.
- The behaviour under the real installed systemd unit (capability bounding, `ProtectSystem`) is inferred from `install-agent.sh` and was not executed.
- Agent API endpoints against a live PostgreSQL: the harness never points at the test cluster.
- Account operations end to end (`useradd`/`usermod`/`chpasswd`/`userdel`): not executed.
- E-14 on real amd64 hardware.
- Whether the shipped binary (`serveros-agent-linux-x86_64`, SHA-256 `5718477d…`) corresponds to this source. That belongs to Agent C and was not examined here.
- The systemd/journal live tests ran on arm64, not amd64.
