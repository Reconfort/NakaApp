# Phase 0 / Stage 0B — Repository security audit (Agent A)

| Field | Value |
|---|---|
| Author | Agent A (repository security auditor) |
| Date | 2026-12-18, approx. 12:45–13:30 +0200 |
| Scope | Worktree `claude/serveros-architecture-spec-be5f14` at `6757ba7`; local refs incl. `origin/main=3182fe4`; second clone `~/Documents/Unfazed/Creator/Projects/Reconfort_NakaApp` (`ae2883e`); bare GitHub copy `scratchpad/remote-audit.git` (`b91dc7e`) |
| Environment | macOS 27.2.1 (26B131) arm64; git 2.56.1; Python 3.9.6 (Xcode bundled), always run as `python3 -I`; zsh |
| Method | Read-only git plumbing (`log`, `show`, `diff`, `cat-file`, `ls-tree`, `rev-parse`, `fsck --unreachable` without `--lost-found`, reflog files). Clean tree extracted with `git archive 6757ba7` into `scratchpad/agent-a/clean6757/` for text scanning. Payload blobs copied as text to `scratchpad/agent-a/payloads/` and decoded with pure Python (`scratchpad/agent-a/tools/`). No JS/Python payload executed; no endpoint, RPC node or blockchain address contacted. The second clone is a partial clone (`partialclonefilter = blob:none`); every git command against it ran with `GIT_NO_LAZY_FETCH=1` so no object could be fetched from GitHub. |
| Repo changes | None. The only file written in any repository copy is this file. (The second clone's `.git/index` mtime of 18 Dec 13:02 predates my work and is not mine.) |

---

## 1. Executive summary

1. **The first-stage loader was fully deobfuscated statically.** The `control-plane/init` payload in `2a0714d`, `5834a8a`, `3182fe4` and `b91dc7e`, and the fake font `fa-solid-600.ttf` in `2a0714d`, are four differently obfuscated wrappers around **one identical stage 2**: SHA-256 of the decoded text `22292eb1b41fd5348882d1d4daf5838edacc2b1659017aad3423a882993bd807`, 15,411 bytes, 474 lines. Stage 2 is a blockchain-based ("EtherHiding") C2 resolver. It reads the latest transaction sent by Ethereum address `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3` and decodes the transaction's `to` field into two IPv4 addresses. It then downloads XOR-encrypted JavaScript from `http://<ip1>:443/0x/cls` and `http://<ip1>:443/0x/ls`, runs it with `eval` in-process, and also runs it in a detached, hidden `node -i` child. Stage 3 is server-side and could not be recovered without contacting the C2. Its capabilities (secret theft, persistence, file modification) are therefore **unknown**, but it runs with full `require`, so it can do anything the user can do.
2. **There are three further loader types.** Each fetches JavaScript from the input data of an Ethereum transaction and executes it:
   - a hidden line in `control-plane/prisma.config.ts`, which runs on **`npm install`**, because the `postinstall` script runs `prisma generate`;
   - an auto-run VS Code task in `2a0714d`;
   - a Python loader `scripts/utils/session.py` in `3182fe4`/`b91dc7e`, which runs on `bash scripts/check-all.sh`.
3. **Some of the brief's facts are wrong:**
   - The `0xa56f…` prisma loader was introduced in **`5834a8a`**, not `3182fe4`. `3182fe4` only adds a trailing blank line. `2a0714d` already had a prisma loader using a different address, `0x3b15…`.
   - The bundled agent binary is **not** blob `0d519dd5` in every commit. `b3aa860`/`6f95f01` carry `7207169b`; `2a0714d` replaced it.
   - The "refreshed" `init` in `3182fe4`/`b91dc7e` is cosmetic re-obfuscation of the same stage 2.
4. **History forgery.** `3182fe4` and `b91dc7e` reuse `ae2883e`'s author timestamp. Their committer timestamp, `1795222380 +0000`, is the **same second** at which the second clone pushed `ae2883e` (reflog: `update by push`). This is consistent with an automated actor that watches the repository and holds write credentials (hypothesis).
5. **Trusted revision.** `6757ba7` contains **none** of the identified incident artefacts. Its tree differs from `ae2883e` only in the line endings of `control-plane/prisma.config.ts`. It is the recommended trusted **source** revision, **with conditions**:
   - The bundled agent binary is untrusted.
   - Every other file inherited from `2a0714d` arrived in an attacker-pushed commit. My review found no malicious markers in those files, and a line-ending fingerprint confines the attacker's edits to the files they planted. The privilege-relevant changes still need a human or Agent C/E review. See §8.

---

## 2. Incident timeline

Epoch values are taken from raw reflog lines and commit objects. "Local" means `~/Documents/Unfazed/Products/NakaApp/.git`, shared by this worktree. "Clone2" means `~/Documents/Unfazed/Creator/Projects/Reconfort_NakaApp`.

| # | When (+0200 unless stated) | Source | Event | Evidence |
|---|---|---|---|---|
| 1 | 2026-09-12 23:49:50 | all copies | `b3aa860` initial commit, author/committer `Creator` | `git log --format=...` |
| 2 | 2026-09-13 01:06:03 | all | `6f95f01`. No `init`, no `.vscode`, no CRLF files (`git grep -lI $'\r' 6f95f01` → none) | |
| 3 | 2026-09-13 08:48 | `test.log` in `2a0714d` | Founder's local Xcode test run, path `/Users/creator/Documents/Startups/NakaApp` (founder-side evidence for the legitimate part of the next commit) | `test.log` lines with `2026-09-13 08:48:04` |
| 4 | dated 2026-09-13 09:38:17 (author = committer = `1789285097 +0200`) | GitHub, then local | `2a0714d` "Enhance PostgreSQL configuration…", parent `6f95f01`. Contains the founder-style changes plus the injected files. The date is preserved from (presumably) the founder's original commit, which is not present in any copy | `git cat-file -p 2a0714d` |
| 5 | between 4 and 2026-11-15 09:01:38 | GitHub | `2a0714d` is GitHub `main` (push time unknown) | |
| 6 | 2026-11-15 09:01:38 (`1794726098`) | local | `clone: from github.com:Reconfort/NakaApp.git` → `2a0714d` (SSH remote). Local clone held the auto-run VS Code task and the `node init` scripts | `.git/logs/HEAD` |
| 7 | between 6 and 2026-11-21 02:52:36 | GitHub | Force-push of `5834a8a` (same message, same author/committer identity and timestamps as `2a0714d`; fake fonts and `.vscode` removed; `init` kept; prisma loader **upgraded** to address `0xa56f…` and `new Function`). Pusher unknown | `git diff 2a0714d 5834a8a --stat` |
| 8 | 2026-11-21 02:52:22 (`1795222342`) | local | `6757ba7` "Remove injected malicious code" committed on local `main` (never pushed) | local reflog |
| 9 | 2026-11-21 02:52:36 (`1795222356`) | local | `fetch -q origin: forced-update` `2a0714d → 5834a8a`: first local sight of the rewrite | `logs/refs/remotes/origin/main` |
| 10 | 2026-11-21 02:52:45 (`1795222365`) | clone2 | `clone: from https://github.com/Reconfort/NakaApp.git` → `5834a8a` (HTTPS remote, partial clone) | clone2 `logs/HEAD` |
| 11 | 2026-11-21 02:52:57 (`1795222377`) | clone2 | `ae2883e` committed (cleans `5834a8a`) | clone2 reflog |
| 12 | 2026-11-21 02:53:00 (`1795222380`) | clone2 → GitHub | `update by push` → GitHub `main = ae2883e` | clone2 `logs/refs/remotes/origin/main` |
| 13 | between 12 and 2026-12-15 16:15:05 | GitHub | Force-push of `3182fe4`. Parent `5834a8a` (not `ae2883e`). Author `1795222377 +0200` (= `ae2883e` author time). **Committer `1795222380 +0000`** (= the push second in #12, with the timezone changed to UTC). Subject copied, body dropped. Keeps `init` (re-obfuscated) and adds the Python loader | `git cat-file -p 3182fe4` |
| 14 | 2026-12-15 16:15:05 (`1797344105`) | local | `fetch -q origin: fast-forward 5834a8a → 3182fe4`. This shows as fast-forward only because the local clone never had `ae2883e`; on GitHub it was a forced replacement of `ae2883e` | local reflog |
| 15 | between 14 and 2026-12-18 13:03 | GitHub | Force-push of `b91dc7e`. Commit metadata identical to `3182fe4` byte for byte except the tree; only `control-plane/init` differs (re-obfuscated) | `diff <(git ls-tree -r 3182fe4) <(git --git-dir=$R ls-tree -r b91dc7e)` |
| 16 | 2026-12-18 13:03:19 | scratchpad | Bare copy `remote-audit.git` fetched (`packed-refs` mtime) | `stat` |

Other observations:
- `git fsck --unreachable --no-reflogs` found no unreachable commits or blobs in the local repo or in `remote-audit.git`. The founder's original pre-amend commit is not present anywhere.
- None of the commits are signed.
- No hooks are installed: clone2 has only `*.sample` hooks.

---

## 3. Findings

### A-01 — `control-plane/init` first-stage loader wired into npm scripts (fully decoded)

- **Description.** `control-plane/init` is a 36-line plausible-looking ESM stub. Line 37 begins `module.exports.ENV = ENV;`, followed by **776 spaces** and a ~31 KB obfuscated payload that is invisible in a normal editor view. `package.json` runs it via `"build": "node init && …"`, `"start": "node init && …"` and `"start:dev": "node init && …"` (lines 12–14).
- **Decoding, done statically.** The obfuscation works in four steps, and each was reimplemented in Python without running JS:
  1. A string array of hex strings, XOR-decoded with a single byte (keys: 113, 219, 212, 129 for `2a07`, `3182`, `b91d` and the font respectively), then rotated.
  2. A keyed permutation (swap-shuffle) with parameter arrays `[7341859,293,38741,211,59237,5182743]` and `[8129467,421,23117,577,45083,5291831]`. These parameters are identical in all four samples.
  3. The output is passed to `Function.constructor` (recovered string `constructorabcdefghijklmnopqrstuvwxyz`, sliced).
  4. A 1,111-byte dictionary-substitution decompressor, itself recovered as text.

  The tools are in `scratchpad/agent-a/tools/jsarith.py` (safe arithmetic parser), `stage1.py`, `stage2.py` and `stage3.py`. The decoded stage 2 is in `scratchpad/agent-a/decoded/stage2_*.js.txt`; all four copies are identical.
- **What stage 1 does.** It sets `global.r = require`, `global.m = module` and `global.bx = ''`, creates `<cwd>/.tmp` (via the stub's `ensureDir`), then runs stage 2 through `new Function`.
- **What stage 2 does** (from the decoded text):
  1. Resolves the C2 over Ethereum JSON-RPC. It reads `eth_blockNumber`, then calls `eth_getBlockByNumber` on blocks near the latest multiple of 1000 and looks for a transaction **from** `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3`. It falls back to a nonce binary search (`eth_getTransactionCount`), then to the Blockscout indexer.
     - RPC endpoints: `process.env.ETH_RPC_URL`, `https://1rpc.io/eth`, `https://eth.drpc.org`, `https://ethereum-rpc.publicnode.com`, `https://eth-mainnet.public.blastapi.io`.
     - Indexer: `https://eth.blockscout.com/api?module=account&action=txlist&address=<sender>…`.
  2. Decodes the C2 from the transaction's `to` address: bytes 0–3 give IPv4 `ip1`, bytes 4–7 give `ip2`. It sets the globals `_H=http://ip1:80`, `_H2=http://ip2:80`, `_t_s=http://ip1:443` and `_t_u=http://ip1:80`.
  3. Fetches stage 3 over plain HTTP:
     - `GET` (falling back to `HEAD`) `http://ip1:443/0x/cls`, XOR key `q4FZkxX{!h,Sr3=@`;
     - `http://ip1:443/0x/ls`, XOR key `y-p_>d$0B&@^1aQk`;
     - the payload is sent in the body or in the `X-Payload-B64` header;
     - request headers are a Windows Chrome 131 User-Agent and `Sec-V: A9` (campaign tag `'A9' + bx`).
  4. Executes stage 3:
     - `/0x/cls` runs **in-process via `eval`** and is also piped into `spawn('node', ['-i'], {detached:true, windowsHide:true})`, which is then `unref()`'d so it outlives the npm script;
     - `/0x/ls` ("boot") runs only in the detached child.
  5. Writes no file of its own and reads no secrets itself.
- **Affected.** GitHub history and `main`:
  - `2a0714d`: `init` blob `33f3107e…`.
  - `5834a8a`: same blob.
  - `3182fe4`: blob `9d5997b5…`.
  - `b91dc7e`: blob `d1a765d4…`.

  Not present in `6757ba7` or `ae2883e`.
- **Evidence.**
  - `git diff 6f95f01 2a0714d --summary` shows `create mode 100644 control-plane/init`.
  - The package.json script diffs are shown in §4.
  - Decoder output: `rotation 3 … == 0x1a7 pw 10322 …` and `shasum -a 256 stage2_*.js.txt` gives four identical hashes.
- **Potential impact.** Arbitrary code execution as the developer on every `npm run build`, `npm start` or `npm run start:dev`. Stage 3 is unknown, so credential theft, persistence or file tampering cannot be excluded.
- **Exploitability.** Trivial: a normal developer command. The C2 can be rotated at will by sending a new transaction from the sender address.
- **Severity.** Critical. **Confidence.** High that the loader exists and how it behaves. Stage 3 behaviour is unknown.
- **Recommended remediation** (Stage 0C). Never run npm scripts from any GitHub revision after `6f95f01` other than `6757ba7`/`ae2883e`. Restore GitHub `main` only after credentials are revoked (see A-05). Hunt the developer machines for the IOCs in §6 (detached `node -i` processes, `control-plane/.tmp`, outbound traffic to the RPC/indexer hosts or to raw-IP `:443` over plain HTTP).
- **Verification method.** `git ls-tree -r <rev> | grep control-plane/init` on the restored `main` must return nothing. Re-run `stage1.py`/`stage2.py` on any new sample.
- **Status.** READY_FOR_REVIEW

### A-02 — Hidden EtherHiding loader in `control-plane/prisma.config.ts` (runs on `npm install`)

- **Description.** Line 22 of `prisma.config.ts` is `});`, followed by a whitespace run and a one-line async IIFE. The IIFE:
  1. base64-decodes an Ethereum address;
  2. queries `https://api.ethplorer.io/getAddressTransactions/<addr>?apiKey=freekey&limit=100&showZeroValues=1`;
  3. takes the first transaction **from** that address;
  4. fetches it via `eth_getTransactionByHash` from `https://ethereum.publicnode.com`;
  5. hex-decodes `input` as JavaScript and executes it.

  The three versions differ as follows:

  | Commit | Blob | Address | Execution | `require` base | Whitespace run |
  |---|---|---|---|---|---|
  | `2a0714d` | `81aca49d…` | `0x3b1574417524c11a7403c4b232CAcBb320CceBC6` | `eval(proxyInfo)` | `import.meta.url` | 199 spaces |
  | `5834a8a` | `95b930c0…` | `0xa56f613D8E5339F799B38E2b2c4B2D07f811e019` | `new Function("module","exports","require",proxyInfo)` | `process.cwd()+"/package.json"` | 249 spaces |
  | `3182fe4` = `b91dc7e` | `5d3c4349…` | as `5834a8a` | as `5834a8a` | as `5834a8a` | as `5834a8a` |

  The only change from `5834a8a` to `3182fe4` is one extra `\r` line (`diff` output: `22a23 > b'\r'`).
- **Trigger.**
  - Prisma CLI loads `prisma.config.ts` on every `prisma` command.
  - `package.json` has `"postinstall": "prisma generate"` (line 21, present since `b3aa860`). A plain **`npm install`** without `--ignore-scripts` therefore runs the loader.
  - So do `npm run build` (`prisma generate`), `prisma:generate`, `prisma:migrate` and `npx prisma …`.
- **Affected.** `2a0714d`, `5834a8a`, `3182fe4` and `b91dc7e`. **Not** `6757ba7` or `ae2883e`; both are identical to `6f95f01` modulo CR (`diff` on CR-stripped text: no output).
- **Evidence.** `scratchpad/agent-a/payloads/prisma_*`. The decoded base64 strings are listed above.
- **Impact.** Arbitrary JS execution from attacker-controlled on-chain data, at install time. The transaction contents for `0x3b15…` and `0xa56f…` were not retrieved (rule: do not query).
- **Severity.** Critical. **Confidence.** High.
- **Correction to the brief/ISSUES.**
  - The loader is in `5834a8a` too, so P0-007's "keeps the `init` loader" understates it: it also upgraded the prisma loader.
  - `3182fe4` did not add the line.
- **Remediation.** As A-01. Treat any `npm install` of these revisions as a compromise of that machine.
- **Verification.** `git cat-file -p <rev>:control-plane/prisma.config.ts | awk 'length>200'` must print nothing.
- **Status.** READY_FOR_REVIEW

### A-03 — VS Code auto-run task executing a fake font (`2a0714d` only)

- **Description.**
  - `.vscode/tasks.json` (blob `0ed8cd2f…`) defines a task labelled `eslint-check`, `"command": "node"`, `"args": ["./agent/crates/agent/src/api/public/fonts/fa-solid-600.ttf"]` (line 8), with `"runOptions": {"runOn": "folderOpen"}` (line 21). It is hidden, never revealed and echo is off.
  - `.vscode/settings.json` (blob `4492ffd0…`) sets `"task.allowAutomaticTasks": true` (line 5) and `terminal.integrated.hideOnStartup: "always"`, among others.
  - `fa-solid-600.ttf` (blob `08471e9c…`, 31,078 bytes) is a single line of obfuscated JavaScript (`file`: ASCII text). It decodes to the **same stage 2** as A-01.
  - The other 16 files in the "fonts" folder are genuine-looking Font Awesome 5 binaries and SVGs: `file` identifies them as EOT/TTF/WOFF/WOFF2/SVG, with no `<script>`, `require(` or `eval(` markers. They are decoys. The folder's `README.md` describes a "Blockchain Explorer" application unrelated to this repo.
- **Trigger.** Opening the repository folder in VS Code (or a fork that honours `tasks.json`) with workspace trust granted. Whether a workspace-level `task.allowAutomaticTasks` is honoured by current VS Code is **unverified** here.
- **Affected.** `2a0714d` only, so the local clone from 2026-11-15 to 2026-11-21. Removed in `5834a8a` and `6757ba7`.
- **Severity.** Critical. **Confidence.** High that the code exists. Whether it executed on the founder's machine is unknown (P0-005).
- **Remediation / verification.** No `.vscode/` directory in the trusted tree (`git ls-tree -r 6757ba7 | grep .vscode` returns nothing). Check VS Code's workspace-trust store and task history on the developer machine (out of scope).
- **Status.** READY_FOR_REVIEW

### A-04 — Python EtherHiding loader via `scripts/check-access.py` (`3182fe4`, `b91dc7e`)

- **Description.**
  - `scripts/check-access.py` (blob `9eab5f2f…`) differs from `5834a8a` only by CRLF conversion plus two added lines: `import utils.transport` and `import utils.session` (lines 40–41).
  - `scripts/utils/__init__.py` and `scripts/utils/transport.py` are empty (blob `e69de29b…`).
  - `scripts/utils/session.py` (blob `4613ffed…`, 1,926 bytes, CRLF) runs `_bootstrap()` at import time inside `try/except: pass`. It:
    1. fetches Ethplorer transactions for `0x87eeaf7a915e82e91c206a8d27621ae8f63eb1da` (line 21);
    2. takes the first transaction from that address;
    3. calls `eth_getTransactionByHash` on `https://ethereum.publicnode.com`;
    4. hex-decodes `input`;
    5. writes it to a `NamedTemporaryFile(suffix=".js", delete=False)`;
    6. runs `node <tmp>` with a 50 s timeout and captured output;
    7. deletes the temp file.

    Its User-Agent is `python-urllib/3`.
- **Trigger.** `bash scripts/check-all.sh` (line 28 runs `python3 scripts/check-access.py`), or running `check-access.py` directly. Note that `check-all.sh` is mode `100644` since `2a0714d`, so it must be run via `bash`.
- **Impact.** Arbitrary JS execution. Anything the on-chain JS spawns as a detached process survives the 50 s timeout.
- **Severity.** Critical. **Confidence.** High.
- **Remediation / verification.** No `scripts/utils/` in the trusted tree (confirmed absent in `6757ba7`). `check-access.py` at `6757ba7` is blob-identical to `2a0714d`/`5834a8a`, with stdlib imports only (`re`, `sys`, `collections`, `pathlib`, `__future__`).
- **Status.** READY_FOR_REVIEW

### A-05 — History rewriting and forged commits on GitHub `main`

- **Description.**
  - `2a0714d` and `5834a8a` share message, identity and timestamps (`1789285097 +0200`) but have different trees. One is a rewrite of the other, and the founder's original commit of that day is absent.
  - `3182fe4` and `b91dc7e` impersonate the founder's clean-up:
    - same subject;
    - author time copied from `ae2883e`;
    - committer time equal to the exact second `ae2883e` was pushed, but in `+0000`;
    - parent `5834a8a` (the infected commit), not `ae2883e`.
  - `b91dc7e` reuses `3182fe4`'s metadata exactly and changes only `init`.
  - All infected files carry CRLF line endings. No legitimate commit before the incident contains CRLF (`git grep -lI $'\r' 6f95f01` → none). This is a tooling fingerprint distinct from the founder's.
- **Interpretation (hypothesis, not proven).** A second actor, or automation holding a valid token or SSH key for `Reconfort/NakaApp`, observed the 02:53:00 push and re-infected `main` twice. The committer timestamp suggests it was generated from the push event time.
- **Severity.** Critical (ongoing write access by an attacker). **Confidence.** Medium on *how* access was obtained, High on *that* history was rewritten.
- **Remediation.** Revoke and rotate GitHub credentials **before** restoring `main`, otherwise the re-injection pattern is likely to repeat. Export the GitHub security log and the push/force-push events for the repo, enable branch protection (no force-push, signed commits), and review deploy keys, collaborators, Actions secrets and OAuth/GitHub apps.
- **Verification.** The GitHub audit log shows the pusher identity and IP for `2a0714d`, `5834a8a`, `3182fe4` and `b91dc7e`. After restoration, `main` must equal the approved SHA for several days.
- **Status.** BLOCKED — needs the GitHub audit log (founder action).

### A-06 — Bundled agent binary replaced inside the attacker-pushed commit (correction to the brief)

- **Description.** `macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64`:
  - blob `7207169b389a8a08f4537c8b8fd42ea1b88193e0` (1,328,000 bytes) in `b3aa860`/`6f95f01`;
  - blob `0d519dd50701e02d0ef8bbd4b5223bbb3fd82f2a` (1,328,560 bytes, SHA-256 `5718477d48c74be4e94e1c4b73555b10425e0ae498b0f53ba25cc307535e69cc`) from `2a0714d` onward, including `6757ba7`, `ae2883e`, `3182fe4` and `b91dc7e`.

  The brief's "blob `0d519dd5` in every commit" is incorrect for the two initial commits. A simple `grep -a` of `0d519dd5` for the stage-1/2 IOC strings (ethplorer, publicnode, blockscout, drpc, 1rpc, blastapi, `0x…40hex`, `/0x/cls`, `x-payload-b64`, `child_process`, URLs) found nothing. That is a weak negative only.
- **Impact.** The installer copies this file to managed servers and runs it as root under systemd. A trojaned binary means remote root on every enrolled server.
- **Severity.** Critical (untrusted privileged artifact; = P0-004). **Confidence.** High that provenance is unverifiable.
- **Remediation.** Do not ship or install it. Rebuild from source at the trusted revision reproducibly (Agent C/E scope) and compare.
- **Verification.** A reproducible build hash with the bundled file removed from the tree, or replaced by the rebuilt artifact.
- **Status.** READY_FOR_REVIEW (provenance analysis is for Agent C)

### A-07 — Non-malicious-looking changes inherited by `6757ba7` from `2a0714d` need sign-off

- **Description.** `2a0714d` changed 56 files. The CRLF fingerprint separates them cleanly:
  - **Attacker-planted (CRLF):**
    - `.gitignore`
    - `.vscode/settings.json`, `.vscode/tasks.json`
    - `agent/.../public/fonts/*`: README.md and the three SVGs are CRLF. The binary fonts and `fa-solid-600.ttf` cannot carry the fingerprint but live in the same planted folder.
    - `control-plane/init`
    - `control-plane/package.json`
    - `control-plane/prisma.config.ts`
  - **Everything else (LF, founder style, consistent with the founder's 2026-09-13 work in `test.log`):** Rust agent changes, Swift app changes, new `DatabaseProvisioner.swift` (629 lines) and tests, `install-agent.sh` plus the embedded copy, entitlements/pbxproj, `run.command`, `scripts/check-access.py`, `check-pg-emit-types.py`, `check-safety.py`, `check-all.sh`, `test.log`, `build-errors.txt`, the fixture `pg_roles.json` (a `valid_until` test value change, which explains the only difference between `macos/fixtures/` and `ServerOSTests/Fixtures/`), and the binary (A-06).

  I reviewed the 2,584 added lines of `git diff 6f95f01 6757ba7` (excluding `test.log`, `build-errors.txt` and docs) for URLs and IPs, `Command::new`, curl/wget, base64, `authorized_keys`, useradd/chpasswd, password literals, `0.0.0.0`, eval and sudo/sudoers. I also read the security-relevant diffs. Findings:
  - **`install-agent.sh` and the embedded copy:** the systemd hardened profile changes from `CapabilityBoundingSet=` (empty) to `CapabilityBoundingSet=CAP_DAC_READ_SEARCH`, so the root agent can **read any file** on the server. It carries a long justification. This is a privilege widening that arrived in a compromised commit, and it needs an explicit owner decision.
  - **`DatabaseProvisioner.swift`:** over SSH (with `sudo -n` when not root) it creates role `serveros LOGIN` plus `GRANT pg_monitor` (no SUPERUSER), sets a random password (32 random bytes, base64url), writes a root-owned 0600 password file and rewrites `/etc/serveros/agent.json` atomically. I saw no backdoor markers. `pg_hba` is read, not rewritten (from grep of `pg_hba|trust|scram`).
  - **`fsops/src/ops.rs`:** the temp-file name is now unique per process and sequence, and a stale temp file is no longer deleted. This is a hardening change.
  - **`config.rs`:** adds an optional `postgres.host`.
  - **Entitlements:** comments stripped and keys re-ordered. Same four entitlements (`app-sandbox`, `network.client`, `network.server`, `files.user-selected.read-write`), consistent with Xcode's capability editor. pbxproj adds `ENABLE_APP_SANDBOX`/resource flags and changes the signing identity to ad-hoc `-`.
  - **`check-all.sh`:** mode `100755 → 100644`. Unexplained.
- **Impact.** If any of these were attacker-altered, the trusted revision inherits the alteration. My review is pattern-based plus targeted reading, not a full line-by-line audit of 2,584 lines.
- **Severity.** Medium. **Confidence.** Medium.
- **Remediation.** Have the founder confirm these changes match their own 13 Sep work. Have Agent E review the Rust diff and Agent D the Swift diff, and explicitly accept or reject `CAP_DAC_READ_SEARCH`.
- **Verification.** Signed-off review of `git diff 6f95f01 6757ba7 -- ':!test.log' ':!build-errors.txt'`.
- **Status.** INVESTIGATING (needs owner confirmation)

### A-08 — Cosmetic residue of attacker tooling in `6757ba7`

- **Description.** `6757ba7` keeps the attacker-introduced CRLF line endings in `.gitignore`, `control-plane/package.json` and `control-plane/prisma.config.ts`. It also keeps a `node_modules` line in `.gitignore` (line 20) and the `\u2014` re-serialisation in `package.json` `description`, a sign that the file was rewritten programmatically by attacker tooling. Content is otherwise identical to `6f95f01`.
- **Severity.** Low. **Confidence.** High.
- **Remediation.** Normalise these three files to LF from `6f95f01`/`ae2883e` content during Stage 0C. `ae2883e` already has LF `prisma.config.ts`.
- **Status.** READY_FOR_REVIEW

### A-09 — `.gitignore` manipulation (what the attacker tried to hide)

| Revision | Change vs predecessor (CR-stripped) |
|---|---|
| `6f95f01 → 2a0714d` | adds `config.bat` (line 20) and `node_modules` (line 21); file converted to CRLF |
| `2a0714d → 5834a8a` | identical blob `4dff6d76…` |
| `2a0714d → 6757ba7` | removes `config.bat`; keeps `node_modules` |
| `5834a8a → ae2883e` | removes `config.bat`; keeps `node_modules` |
| `5834a8a → 3182fe4` | re-orders: `node_modules` (line 20) then `config.bat` (line 21) |
| `3182fe4 → b91dc7e` | identical |

- **Interpretation.** `config.bat` is not part of this project. Ignoring it keeps a dropped Windows batch artefact out of `git status` and out of accidental commits. Stages 1–2 do not create it, so if it exists it would be stage-3 output (inference). `node_modules` at repo root hides installed packages anywhere in the tree. No `config.bat` exists in any of the three local checkouts (`ls` check).
- **Severity.** Informational. **Status.** READY_FOR_REVIEW

### A-10 — Clean-tree (`6757ba7`) static scan: no suspicious items

- **Inventory.** 325 tracked files:

  | Type | Count |
  |---|---|
  | `.rs` | 86 |
  | `.swift` | 68 |
  | `.ts` | 66 |
  | `.json` | 55 |
  | `.toml` | 10 |
  | `.py` | 10 |
  | `.md` | 7 |
  | `.sh` | 4 |
  | `.command` | 2 |
  | `.gitignore` | 2 |
  | other (`Cargo.lock`, `build-errors.txt`, `.env.example`, `docker-compose.yml`, `migration.sql`, `schema.prisma`, `project.pbxproj`, `xcworkspacedata`, `xcsettings`, `Package.resolved`, `ServerOS.xcscheme`, `Info.plist`, `ServerOS.entitlements`, `test.log`) | one each |
  | binary | 1 |

  Executable bits are set on `build.command`, `run.command`, `scripts/build-macos.sh`, `check-swift.py`, `check-wire-contract.py`, `check-wire-types.py`, `embed-install-script.py`, `generate-xcodeproj.py` and `mvp-workflow.py`.
- **Binary / non-source assets.**
  - **Suspicious:** the only binary is the agent (A-06).
  - **Expected:**
    - `macos/fixtures/*.json` and `macos/ServerOSTests/Fixtures/*.json` (26 each): single-line JSON agent responses. They are byte-identical between the two directories except `pg_roles.json` (explained in A-07).
    - `test.log`, `build-errors.txt`: committed Xcode logs with local paths. Informational hygiene issue.
    - Xcode project files.
- **Long and hidden lines.**
  - Python scan for lines over 300 characters, whitespace runs of 40 or more inside long lines, and runs of 60 or more between tokens: no whitespace-padded line anywhere. Every long line is a JSON fixture, an Xcode log line, a docs paragraph, or the scheme's `LaunchAction` line (also generated in `generate-xcodeproj.py:561`).
  - No zero-width or BOM characters.
- **Blobs.** Hex runs are crypto test vectors (`agent/crates/crypto/src/tests.rs`). Base64 runs are a public-key test vector (`OpenSSHKeyParserTests.swift:88`) and log lines. No Ethereum addresses.
- **Dynamic code.**
  - JS/TS: no `eval`, `new Function`, `child_process` or dynamic `import()` in `control-plane/`. `.exec(` hits are `RegExp.exec`.
  - Python: only `scripts/mvp-workflow.py` uses `urllib`/`base64`/`hmac`, against `--url`, default `http://127.0.0.1:18723`.
  - Rust: `Command::new` targets `/bin/kill`, `busctl`, `dbus-daemon`, `chpasswd`, a configured docker/psql binary and the agent itself. All are by design.
  - Swift: no `Process()`.
- **Network endpoints.**
  - Real hosts: `github.com/apple/swift-*` (SPM), `github.com/Reconfort/NakaApp` (About link), `serveros.app/docs/agent` (systemd `Documentation=` text only), Apple DTDs.
  - Everything else is `localhost`/`127.0.0.1` or RFC test hosts (`example.com`, `*.test`).
  - IPv4 literals are loopback, docker bridge, RFC1918/RFC5737 and test values (`185.12.33.7` and `8.8.8.8` appear only in unit tests).
- **Writes outside expected paths.** None. Scripts write `build.log`, `build-status.txt`, `build-errors.txt` and `test.log` in the repo root, and generated project files. The agent writes under `/etc/serveros`, `/var/lib/serveros` and `/run/serveros`.
- **Persistence.** Only the agent's own `serveros-agent.service` (+ drop-in) and its sysv fallback, written by `install-agent.sh` on the managed server. No LaunchAgents/Daemons, cron or shell-rc writes on the Mac.
- **Credential access.**
  - Keychain use is confined to service `com.orionsystems.ServerOS.credentials` (`ServerCredential.swift:104,111`) plus a probe item `com.orionsystems.ServerOS.probe` (`Keychain.swift:206`).
  - SSH private keys are read only from a user-picked file (`fileImporter`).
  - `~/.ssh/authorized_keys` is touched only on the *server* (bootstrap appends the app's public key).
  - No browser or wallet paths.
- **Entry points.**
  - npm scripts are the original ones (§4). `postinstall` runs `prisma generate`, which loads the clean `prisma.config.ts`.
  - The Xcode scheme has no Pre/Post actions. pbxproj has only Sources/Frameworks/Resources phases, with no shell-script phase.
  - No `build.rs`, `.cargo/`, `rust-toolchain`, `.npmrc`, `.vscode`, `.github` or hooks.
  - `Cargo.lock` has 9 workspace crates and zero `source` lines.
  - `build.command` → `scripts/build-macos.sh` (xcodebuild build/test). `run.command` → xcodebuild, then `open` the app.
  - `check-all.sh` → cargo `--offline`, `test.sh` (tsx), stdlib Python checks, and curl to the local agent health endpoint.
  - `control-plane/scripts/test.sh` → tsx on `src/**/*.test.ts`.
  - `prisma/seed.ts` refuses `NODE_ENV=production`.
  - `docker-compose.yml` uses `postgres:16-alpine` and `redis:7-alpine` (unpinned tags; that is Agent B's area).
- **Installer.** `install-agent.sh` (SHA-256 `e125f03d…53a4b`) equals `InstallScriptEmbedded.embeddedChecksum`. The Swift literal equals the escaped script exactly (Python comparison: `True 16256 16256`). It never downloads unless `--base-url` is given, and verifies SHA-256 when it does.
- **Secrets.** Only test material appears: PEM private keys in `OpenSSHKeyParserTests.swift` and `OpenSSHKeyParser.swift:11` (doc comment), plus canonical fake tokens in `redaction.logic.test.ts`. `.env.example` keys are `NODE_ENV`, `PORT`, `LOG_LEVEL`, `TRUST_PROXY`, `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `CURSOR_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE` and `CORS_ORIGINS`; the secrets are empty and the URLs point at localhost. `seed.ts` holds a dev-only login (path recorded, value not reproduced). The test-key provenance is for Agent D to confirm.
- **Severity.** Informational. **Confidence.** High for pattern coverage. Pattern scanning cannot rule out subtle logic backdoors; see A-07.
- **Status.** READY_FOR_REVIEW

---

## 4. Per-commit change classification

### `2a0714d` vs `6f95f01` (56 files)
- **Malicious, added:**
  - `.vscode/settings.json`, `.vscode/tasks.json` (A-03)
  - `agent/crates/agent/src/api/public/fonts/` (17 files: 16 decoys plus the `fa-solid-600.ttf` loader)
  - `control-plane/init` (A-01)
- **Malicious, modified:**
  - `control-plane/package.json`: `node init &&` prefixed to `build`/`start`/`start:dev`; CRLF; `\u2014` re-serialisation.
  - `control-plane/prisma.config.ts`: hidden line 22, `0x3b15…`.
  - `.gitignore`: `config.bat`, `node_modules`.
- **Presumed legitimate, inherited** (A-07): 37 other files, including the binary (A-06) and the `check-all.sh` mode change.

### `5834a8a` vs parent `6f95f01` (37 files), and vs `2a0714d` (20 files)
- Removes `.vscode/*` and `fonts/*`.
- Keeps `init` (same blob) and the `package.json` scripts.
- Changes the prisma loader to `0xa56f…` / `new Function`.
- All other files are blob-identical to `2a0714d`.

### `3182fe4` vs parent `5834a8a` (7 files)
- `control-plane/init` re-obfuscated; same stage 2.
- `prisma.config.ts`: adds a trailing `\r` line.
- `.gitignore`: re-orders `config.bat`.
- `scripts/check-access.py`: CRLF plus two malicious imports.
- Adds `scripts/utils/{__init__,transport,session}.py`; `session.py` is the loader (A-04).

### `b91dc7e` vs parent `5834a8a` (7 files)
- Same as `3182fe4`, except `init` blob `d1a765d4…` (re-obfuscated; same stage 2).

### npm `scripts` by revision
- `b3aa860`, `6f95f01`, `6757ba7`, `ae2883e`: original scripts.
- `2a0714d`, `5834a8a`, `3182fe4`, `b91dc7e`: `node init &&` in `build`, `start` and `start:dev`.
- `postinstall: prisma generate` is present everywhere.

---

## 5. `6757ba7` vs `ae2883e`

- The trees differ in exactly one entry: `control-plane/prisma.config.ts`.
  - `6757ba7`: blob `1369eed7…`, CRLF (22 CRs).
  - `ae2883e`: blob `77487e0d…`, LF. This is the **same blob as `6f95f01`**.
  - CR-stripped, the two files are identical (`diff` → no output; "identical modulo CR").
- The two clean-ups started from different bases (`2a0714d` and `5834a8a`) and converge on the same tree, which corroborates both.
- The difference in the deleted set (fonts and `.vscode` exist only in `2a0714d`) is explained by the bases.
- Commit messages differ: `6757ba7` mentions the editor task and fonts.
- Tree hashes: `6757ba7` `5ae2544b…`, `ae2883e` `b36969ca…`.

---

## 6. IOC list

### File and blob hashes

| Artefact | Revision(s) | git blob | SHA-256 |
|---|---|---|---|
| `control-plane/init` | `2a0714d`, `5834a8a` | `33f3107e3f7e429b51e7a08e1b925765dfa2f38a` | `27b92a336c2158af0556e1ab20f17c0b26180800f465c334354f461e7bd4ea98` |
| `control-plane/init` | `3182fe4` | `9d5997b5ea6a3c2983a0daf710fe101647f09df9` | `b0fd39b0fb733be885a49f401fa90f4c861caf48d711ac6e37643e7557222149` |
| `control-plane/init` | `b91dc7e` | `d1a765d4bca59b98bd677500e00dd10a24af6afe` | `3f6df462b2d0a69d8edce7d2b2d7e41a733b4c1cd7bd1a1aeeb7a082b7b311f3` |
| `fa-solid-600.ttf` (JS) | `2a0714d` | `08471e9c42acf369a7ecc00e20cac51a6eb3c229` | `2a49da7f9ebaba83d77780df22a0eb1bf4a9305aa895b9b047a98f47b23f7557` |
| `prisma.config.ts` | `2a0714d` | `81aca49d4025e7cead12c44e2dc110a35297a2f2` | `13def928a2e2e095ebb6b9911aa8db3c5d9a327c21c6882a00d7c8427b6a0ebe` |
| `prisma.config.ts` | `5834a8a` | `95b930c084c0a630316812a8118889c489ad1734` | `0b0afbdaa0af9d30c25f77b70984e701db88f54d6056d26c7c3168c6c4c1a892` |
| `prisma.config.ts` | `3182fe4`, `b91dc7e` | `5d3c4349b08659de682b77c8ec3e8ef9547394cc` | `c3c44ca52c6d6e684559f8dd4b5c441d8c30fd407d055960972a0ca73b6840f4` |
| `scripts/utils/session.py` | `3182fe4`, `b91dc7e` | `4613ffed3a07bbdcb8e1bf97e124d7c500ab7911` | `70d455ff8fdecf2265c4251f7ccc50b46d6387c5547eb16cdd1e36a70275d12d` |
| `scripts/check-access.py` (trojaned) | `3182fe4`, `b91dc7e` | `9eab5f2fbbf5b7607829ef0b62628628223fbcb5` | `c21b5acc95c1068ccee3bacfe06362cc1c7514e48ba27c7f3b3cb3c78b8bf70a` |
| `.vscode/tasks.json` | `2a0714d` | `0ed8cd2fb5cdd381308ff70040fac6569df1273e` | `e8acdf697c818e20699db7521eebb4236f4a40de6c8bf7d7bd253296a1f62001` |
| `.vscode/settings.json` | `2a0714d` | `4492ffd00e944fb26defa4ec617551417dc9451b` | `a71c748e12a9243599be57cbec2b69d4570cd94b4e364f19eccd9cd676ba1ba6` |
| Decoded stage 2 (my reconstruction, text) | all four first stages | — | `22292eb1b41fd5348882d1d4daf5838edacc2b1659017aad3423a882993bd807` |
| Agent binary (untrusted) | `2a0714d`…`b91dc7e`, `6757ba7` | `0d519dd50701e02d0ef8bbd4b5223bbb3fd82f2a` | `5718477d48c74be4e94e1c4b73555b10425e0ae498b0f53ba25cc307535e69cc` |

The `ioc/` folder files match these hashes:
- `init_2a07.txt` = `init` of `2a0714d`;
- `init.txt` = `init` of `3182fe4`;
- `font600.txt`;
- `prisma.txt` = `3182fe4`/`b91dc7e`;
- `session.txt`.

### Ethereum addresses (not queried)
- `0x3b1574417524c11a7403c4b232CAcBb320CceBC6`: prisma loader, `2a0714d`.
- `0xa56f613D8E5339F799B38E2b2c4B2D07f811e019`: prisma loader, `5834a8a`/`3182fe4`/`b91dc7e`.
- `0x87eeaf7a915e82e91c206a8d27621ae8f63eb1da`: `session.py`.
- `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3`: stage-2 C2 sender; the `to` field of its transactions encodes two IPv4 addresses.

### Network indicators
- `https://api.ethplorer.io/getAddressTransactions/…?apiKey=freekey&limit=100&showZeroValues=1`
- `https://ethereum.publicnode.com`, `https://ethereum-rpc.publicnode.com`, `https://1rpc.io/eth`, `https://eth.drpc.org`, `https://eth-mainnet.public.blastapi.io`
- `https://eth.blockscout.com/api?module=account&action=txlist…&filterby=from`
- Stage-3 C2: plain `http://<ip>:443/0x/cls` and `http://<ip>:443/0x/ls`, plus `http://<ip>:80`.
- HTTP header `Sec-V: A9`; response header `X-Payload-B64`.
- User-Agent `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36`. Python loader UA: `python-urllib/3`.

### Code and host markers
- XOR keys `q4FZkxX{!h,Sr3=@` (`cls`) and `y-p_>d$0B&@^1aQk` (`ls`).
- Globals `_V`, `_H`, `_H2`, `_t_s`, `_t_u`, `r`, `m`, `bx`, `___filename='[eval]'`.
- Error strings `"Auth session not found"`, `"Auth Error!"`.
- Detached `node -i` child whose stdin begins `process.stdin.removeAllListeners("end");`.
- `<cwd>/.tmp` directory created by `init`; temp `*.js` from `session.py`; `config.bat` in `.gitignore`.
- Line 37 `module.exports.ENV = ENV;` followed by 776 spaces; `});` followed by 199 or 249 spaces in `prisma.config.ts`.
- CRLF line endings on the planted files; a VS Code task labelled `eslint-check` with `runOn: folderOpen`.

---

## 7. Trusted revision verdict

**`6757ba7` is CONFIRMED free of every incident artefact identified across the four infected revisions.** Evidence:
- It has no `control-plane/init`, `.vscode/`, `fonts/` or `scripts/utils/`.
- Its npm scripts are the original ones.
- Its `prisma.config.ts` equals `6f95f01` modulo CR.
- `config.bat` has been removed from `.gitignore`.
- No whitespace-padded line, obfuscated blob or Ethereum address exists anywhere in the tree.
- `git diff 2a0714d 6757ba7` consists solely of deletions or reverts of attacker files (23 files, +4/−9426).
- An independent clean-up (`ae2883e`) from a different base converges on the same tree modulo line endings.
- Every blob in `6757ba7` comes straight from git objects, so no local tampering between 15 and 21 Nov can have entered it: the diff against `2a0714d` shows nothing else.

**It is suitable as the trusted *source* baseline, with these conditions:**
1. The bundled agent binary (blob `0d519dd5…`) is **not trusted** and must be rebuilt from source (A-06).
2. The founder or Agents D/E sign off the 37 inherited, LF-only changes from `2a0714d`, in particular `CAP_DAC_READ_SEARCH` in `install-agent.sh` and `DatabaseProvisioner.swift` (A-07).
3. The CRLF residue in three files is normalised (A-08).

**Fallback.** `6f95f01` is the last revision that predates the incident entirely (blob `7207169b…` binary, no CRLF, no incident files). It lacks the 13 Sep feature work.

---

## 8. Summary of findings

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| A-01 | Critical | High | `control-plane/init` loader in npm build/start; stage 2 fully decoded (EtherHiding C2, remote eval + detached node) | READY_FOR_REVIEW |
| A-02 | Critical | High | Hidden EtherHiding loader in `prisma.config.ts`, triggered by `npm install` (postinstall); present since `2a0714d`, upgraded in `5834a8a` | READY_FOR_REVIEW |
| A-03 | Critical | High | VS Code `folderOpen` task executing fake font `fa-solid-600.ttf` (`2a0714d`) | READY_FOR_REVIEW |
| A-04 | Critical | High | Python loader `scripts/utils/session.py` imported by `check-access.py` / `check-all.sh` (`3182fe4`, `b91dc7e`) | READY_FOR_REVIEW |
| A-05 | Critical | Medium | Repeated history rewrites and forged clean-up commits (committer time = founder push second, `+0000`) | BLOCKED — GitHub audit log needed |
| A-06 | Critical | High | Agent binary replaced in attacker-pushed `2a0714d` (`7207169b → 0d519dd5`); brief's blob history corrected | READY_FOR_REVIEW |
| A-07 | Medium | Medium | 37 inherited files from `2a0714d` (incl. `CAP_DAC_READ_SEARCH` widening) need owner sign-off | INVESTIGATING |
| A-08 | Low | High | CRLF / `node_modules` / `\u2014` residue in `6757ba7` | READY_FOR_REVIEW |
| A-09 | Informational | High | `.gitignore` manipulation (`config.bat`, `node_modules`) | READY_FOR_REVIEW |
| A-10 | Informational | High | Clean-tree scan of `6757ba7`: no suspicious code, endpoints, persistence or credential access | READY_FOR_REVIEW |

### Corrections to BRIEF.md / ISSUES.md for the lead
- **Prisma loader.** The `0xa56f…` loader was added in **`5834a8a`**, not `3182fe4`. `2a0714d` had a different prisma loader (`0x3b15…`, `eval`). Update P0-002 and P0-007.
- **`init` refresh.** The changes in `3182fe4`/`b91dc7e` are re-obfuscation only; the stage 2 is identical. P0-009 is resolved for stage 2; stage 3 remains unknown.
- **Agent binary.** Blob `0d519dd5` is present from `2a0714d` on; earlier commits have `7207169b`.
- **Clone history.** `3182fe4` is a child of `5834a8a`, not `ae2883e`. `6757ba7` was never pushed.

---

## 9. What I could not verify

- **Stage 3 content** (`/0x/cls`, `/0x/ls`) and therefore whether secrets were stolen, persistence was installed, or files and binaries were modified on any machine. Stages 1 and 2 only create `<cwd>/.tmp` and a temp `.js`; stage 3 receives full `require`.
- **The C2 IPs**, which live in the `to` field of transactions from `0x1eEf…`. Not queried, by rule.
- **The JavaScript stored in transaction inputs** for `0x3b15…`, `0xa56f…` and `0x87ee…`. Not queried.
- **Whether any loader executed on the founder's machines.** The absence of `control-plane/.tmp`, `config.bat` and `node_modules` in the three local checkouts (`ls`, 18 Dec) is weak negative evidence only.
- **Agent binary provenance.** The IOC-string grep is a weak negative.
- **Whether workspace-level `task.allowAutomaticTasks` is honoured** by the founder's VS Code version.
- **Who pushed `2a0714d`/`5834a8a`/`3182fe4`/`b91dc7e`, and when exactly** (GitHub audit log required).
- **The founder's original pre-amend `2a0714d`/`5834a8a` commit**, which is absent everywhere, so inherited content cannot be compared with the founder's original.
- **A full line-by-line review of the 2,584 inherited added lines** (pattern scan plus targeted reads only).

## 10. Out of scope, for the lead

- **Containment order.** The re-injection timing points to live credentials held by the attacker. Revoke tokens, SSH keys, deploy keys and apps **before** force-restoring `main`, or expect a fourth rewrite.
- **Remote URLs.** The local clone uses an SSH remote (`git@github.com:`). Clone2 used HTTPS for the push at 02:53:00. Which credential the attacker holds is unknown; rotate both.
- **Old build path.** `test.log`/`build-errors.txt` reference `/Users/creator/Documents/Startups/NakaApp`, which no longer exists. If the 13 Sep working copy exists elsewhere (backup, Time Machine), it may contain the founder's original commit and binary, which would help with A-06 and A-07.
- **Unpinned images.** `docker-compose.yml` uses unpinned `postgres:16-alpine`/`redis:7-alpine` tags (Agent B).

## Appendix — key commands (run 2026-12-18, environment above)

```
git log --all --format='%H %P | A:%an %ad | C:%cn %cd | %s' --date=iso-strict      # all three copies
git reflog --all --date=iso ; cat .git/logs/** (emails redacted)                     # local + clone2
git diff --stat --summary 6f95f01 2a0714d | 2a0714d 5834a8a | 2a0714d 6757ba7 | 5834a8a 3182fe4
git --git-dir=$R diff --stat --summary 5834a8a b91dc7e
GIT_NO_LAZY_FETCH=1 git --git-dir=$CLONE2 ls-tree -r ae2883e   # vs ls-tree 6757ba7 -> 1 line differs
git grep -lI $'\r' 6f95f01 ; git grep -lI $'\r' 2a0714d
git rev-parse <rev>:macos/ServerOS/Kit/SSH/Resources/serveros-agent-linux-x86_64     # per commit
git fsck --unreachable --no-reflogs --no-progress                                     # local, remote
git archive 6757ba7 | tar -x -C scratchpad/agent-a/clean6757 ; python3 -I scan.py ...
python3 -I tools/stage1.py payloads/<f> ; python3 -I tools/stage2.py payloads/<f> decoded/
python3 -I tools/stage3.py decoded/<f>.<idx>.txt decoded/stage2_<f>.js.txt ; shasum -a 256 decoded/stage2_*
```
