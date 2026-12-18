# Control plane verification — Agent F (Stage 0B)

| Item | Value |
|---|---|
| Agent | F — NestJS control plane security and tests |
| Date | 2026-12-18 (all commands run 11:10–11:45 UTC) |
| Baseline | `6757ba7d736361b2f18e757d51f97456296cce78` (`control-plane/`) |
| Compared with | GitHub `main` `b91dc7e` (infected), bare copy `/private/tmp/claude-501/s/729264484915/scratchpad/remote-audit.git` |
| Scratch copy | `git archive 6757ba7 control-plane \| tar -x` into `/private/tmp/claude-501/s/729264484915/scratchpad/agent-f/run/` (built and run) and `.../agent-f/src/` (read only) |
| Host | macOS 27.2.1 arm64, Docker 29.9.3 (server arch arm64) |
| Containers | `node@sha256:2eff7bfe375e165896a9398f15ec98647a1882909c9fb31fca16dd3e1dfe3624` (`node:24` → Node v24.24.0, npm 11.21.3, linux/arm64) · `postgres@sha256:a58e0deb74f7f4e9241cabc21dc18b9ba9d1e6d311fe099edbfd52fc8692c811` (`postgres:16`) · `redis@sha256:6b645a37f49b0546582468706b32e71a8b7fbb5ba4583d0f9e27a8004716b738` (`redis:7`) |
| Network | Postgres, Redis, the app and the probe clients ran on `agentf-net`, created with `docker network create --internal` (no route out). Only the `npm install`, `npm i -g tsx` and Prisma CLI runs used the default bridge, for registry and engine downloads. None of them was attached to the database. |
| Secrets | `JWT_SECRET` and `CURSOR_SECRET` were made inside the app container at start (`crypto.randomBytes(48)`) and never written out. The Postgres password was a random `openssl rand -hex 16` kept in a mode-600 scratch env file, deleted at teardown. No real credential was used or seen. |
| Code changes | None. Nothing in any repo copy was modified. The only written file is this deliverable. |

Headline results:

- **Boots: yes, but not through `npm run build`.** It starts from a plain `tsc -p tsconfig.json` emit. That emit has 5 type errors, all caused by the missing `@types/express`.
- **`npm run build` fails.** Without `DATABASE_URL` the Prisma config errors. With it, the build stops at `nest: not found`, because `@nestjs/cli` is not a devDependency.
- **Migration:** `prisma validate` ✔, `prisma migrate deploy` applied `00000000000000_init` ✔, and `migrate diff` against the schema shows no difference ✔.
- **Tests:** `npm test` fails as shipped (`tsx not found`). With `tsx` 4.23.16 installed globally it gives 517 tests in 79 suites: 517 pass, 0 fail. `tsc -p tsconfig.logic.json` gives 0 errors.
- **Login is broken for every registered user (HTTP 500)**, see F-01. The live flow below therefore uses the tokens returned by register.

---

## 1. Static integrity (Task 1)

| Check | Command (summary) | Result |
|---|---|---|
| No `init` file in the tree | `git ls-tree -r --name-only 6757ba7 \| grep -E '(^\|/)init$'` | No match. |
| No `node init` in npm scripts | `git show 6757ba7:control-plane/package.json` | `build` = `prisma generate && nest build`, `start` = `node dist/main.js`, `start:dev` = `nest start --watch`. No `node init`. **`postinstall` = `prisma generate`** (see §1.2). |
| No hidden or padded lines | Python scan over `git archive 6757ba7 control-plane`, all 76 files, CR stripped first, flagging lines >300 chars or with trailing whitespace | **0 lines flagged.** |
| No invisible Unicode | Same scan, flagging categories Cf/Co/Cn and zero-width characters | **None.** The only non-ASCII characters are typographic: em dash ×182, §, …, ·, →, box drawing, ≥, ë/ü/Š/é, one 🔐 and ×. |
| Clean `prisma.config.ts` | `diff <(git show 6f95f01:…) <(git show 6757ba7:… \| tr -d '\r')` | **Byte-identical to the pre-incident `6f95f01` once CRs are removed.** 22 lines, the longest 80 chars. |
| `package.json` vs pre-incident | Same diff | Only difference: `"description"` spells the em dash as the JSON escape `\u2014`. Same scripts and dependencies as `6f95f01`. |

Note on line endings: in `6757ba7`, `control-plane/package.json` (45 CR) and `control-plane/prisma.config.ts` (22 CR) are stored with **CRLF**. In `6f95f01` both are LF. A first scan that did not strip `\r` flagged every line of these two files as "trailing whitespace". That was an artefact of the CRLF endings, not padding. The infected `b91dc7e` copies are also CRLF, which is relevant to the lead (see "Out of scope").

### 1.1 Diff `control-plane/`: `6757ba7` (clean) vs `b91dc7e` (infected GitHub `main`)

`git ls-tree -r` of both trees lists 76 paths in the clean tree and 77 in the infected one. **74 blobs are identical.** These are the only differences:

| Path | `6757ba7` | `b91dc7e` | Difference |
|---|---|---|---|
| `control-plane/init` | absent | blob `d1a765d4bca59b98bd677500e00dd10a24af6afe`, 32,905 bytes, SHA-256 `3f6df462b2d0a69d8edce7d2b2d7e41a733b4c1cd7bd1a1aeeb7a082b7b311f3` | Obfuscated loader (P0-001). Not opened beyond size and hash. |
| `control-plane/package.json` | blob `0e054a36…` | blob `ea9df928…` | Lines 12–14: `build` = `node init && prisma generate && nest build`, `start` = `node init && node dist/main.js`, `start:dev` = `node init && nest start --watch`. Everything else is identical, including CRLF (45 CR) and `postinstall: prisma generate`. |
| `control-plane/prisma.config.ts` | blob `1369eed7…` (858 B) | blob `5d3c4349…` (2,314 B, SHA-256 `c3c44ca52c6d6e684559f8dd4b5c441d8c30fd407d055960972a0ca73b6840f4`) | Line 22: `});` followed by **249 padding spaces** and a **1,205-char payload**, plus a new empty line 23. The payload contains the `eval` and `Function` identifiers. The EtherHiding address from BRIEF does not appear in plain text, so it is presumably encoded (Agent A to decode). The payload was not printed or executed. |

### 1.2 Additional trigger in the infected tree (attach to P0-001 / P0-002, not a new finding)

The clean and infected `package.json` both have `"postinstall": "prisma generate"`. Every Prisma CLI invocation loads `prisma.config.ts`. This was observed live: each `npx prisma …` run printed `Loaded Prisma config from prisma.config.ts.` As a result, in the infected tree **a plain `npm install` (without `--ignore-scripts`) executes the hidden line 22 of `prisma.config.ts`**. So does any `npx prisma generate|migrate|validate`, with no `node init` needed. Any `npm install` of the infected checkout should be treated as a potential execution of the second-stage loader.

---

## 2. Dynamic verification (Task 3)

All logs are in `/private/tmp/claude-501/s/729264484915/scratchpad/agent-f/` (`npm-install.log`, `prisma-generate.log`, `static-runs.log`, `migrate.log`, `migrate-diff.log`, `probe-run1.log`, `probe-run2.log`, `deactivated.log`, `race.log`, `flood.log`, `ws-expiry.log`). The probe scripts are in `.../agent-f/client/`.

### 2.1 Install, generate, typecheck, test, build

| # | Command (inside `node@sha256:2eff7b…`, `/app` = scratch copy) | Result |
|---|---|---|
| 1 | `npm install --ignore-scripts --no-audit --no-fund` | Exit 0, **307 packages**. Warning: `argon2@0.45.1: This version has a bug in hash encoding and generates invalid hashes, please update to v0.45.2 or later` (see F-01). No lockfile in the repo; the generated scratch `package-lock.json` has SHA-256 `049d5fe34e29adb486e9100a6d003c92c6b338f552f8140ca8a91ace439da758`. |
| 2 | Install scripts skipped | `argon2` (`install: node-gyp-build`), `prisma` (`preinstall`), `@prisma/engines` (`postinstall`). **No rebuild was needed for argon2**: its package ships `prebuilds/linux-arm64` and `node-gyp-build` loads it at runtime. `npm rebuild argon2` was not run. |
| 3 | `npx prisma --version`, then `npx prisma generate` (default network, dummy `DATABASE_URL`) | Prisma 7.10.0, Query Compiler enabled, `✔ Generated Prisma Client (7.10.0) to ./src/generated/prisma`. Exit 0. **The skipped `@prisma/engines` postinstall was replaced by a runtime download.** `schema-engine-linux-arm64-openssl-3.0.x` (23 MB, SHA-256 `cdc70069d4164ff0b8487c59d41786a050dd732bc4423bf672936add869a190f`) has mtime 13:19:13 +0200, 38 s after `package-lock.json` was written (13:18:35). The Prisma CLI fetched it during this run. Flag for Agent B. |
| 4 | `npx prisma validate` | `The schema at prisma/schema.prisma is valid`. Exit 0. |
| 5 | `npm test` (as shipped) | **Exit 1**: `tsx not found. Run 'npm install', or install it globally`. `tsx` is not in `devDependencies`. |
| 6 | `npm i -g --ignore-scripts tsx` (unpinned → 4.23.16), then `npm test` | **tests 517, suites 79, pass 517, fail 0, cancelled 0, skipped 0** (duration 718 ms). |
| 7 | `npx tsc -p tsconfig.json --noEmit` | **Exit 2, 5 errors.** Four TS7016 errors: no declaration file for `express`, in `auth.controller.ts:2`, `all-exceptions.filter.ts:2`, `jwt-auth.guard.ts:10` and `enrollment.controller.ts:2`. One TS2339: `Property 'headers' does not exist on type 'AuthenticatedRequest'` at `jwt-auth.guard.ts:56`, a knock-on effect of the missing types. `@types/express` is not declared. |
| 8 | `npx tsc -p tsconfig.logic.json --noEmit` | Exit 0. |
| 9 | `npm run build` (no `DATABASE_URL`) | **Exit 1**: `PrismaConfigEnvError: Cannot resolve environment variable: DATABASE_URL`. |
| 10 | `npm run build` (dummy `DATABASE_URL`) | **Exit 127**: `sh: 1: nest: not found`. `@nestjs/cli` is not declared. |
| 11 | Fallback used to obtain `dist/`: `npx tsc -p tsconfig.json` (emits despite errors) | 5 errors (as #7), `dist/` emitted. **No source or manifest was changed to make this work.** |

### 2.2 Database

| Command (on `agentf-net`) | Result |
|---|---|
| `npx prisma migrate deploy` | `Applying migration 00000000000000_init … All migrations have been successfully applied.` Exit 0. |
| `npx prisma migrate status` | `Database schema is up to date!` |
| `npx prisma migrate diff --from-config-datasource --to-schema prisma/schema.prisma --exit-code` | `No difference detected.` Exit 0. The hand-written migration matches the schema. |
| `psql \dt` | 8 tables plus `_prisma_migrations`: Activity, ApiKey, AuditLog, Project, Server, ServerEnrollment, Session, User. |

### 2.3 Boot

The app was started as `node dist/main.js` with `NODE_ENV=production` and `PORT=3000`, `DATABASE_URL` and `REDIS_URL` pointing at the disposable containers, and secrets generated in the container. The source volume was mounted read-only. **It booted**: `Nest application successfully started`, `Control plane listening on port 3000.` The full route map was logged despite `NODE_ENV=production` (F-13).

### 2.4 Live API checks

Run 1 is at 11:20:58 UTC and run 2 at 11:21:37 UTC. The table shows run 2 (`probe2.mjs`), which uses register-issued tokens because login is broken. Users A, A2, A3, B and C are throwaway `@example.test` accounts.

| Check | Expected | Observed | Verdict |
|---|---|---|---|
| `GET /healthz` | 200 | 200 `{"status":"ok"}` | ✔ |
| `GET /readyz` | 200 | 200 `{"status":"ok","checks":{"database":"ok"}}` | ✔ (but see F-12) |
| `POST /v1/auth/register` A, B | 201 | 201 + token pair | ✔ |
| Register duplicate email | 409 or uniform | **409 `already_exists`** | F-07 |
| `POST /v1/auth/login` correct password | 200 | **500 `internal_error`** (log: `Stored credential for user … is not an Argon2id hash.`) | **F-01** |
| Login wrong password, existing user | 401 | **500** | **F-01** |
| Login unknown email | 401 | 401 `invalid_credentials` | ✔ |
| `GET /v1/users/me` valid / no token | 200 / 401 | 200 / 401 `unauthorized` | ✔ |
| `alg:none` forged token | 401 | 401 `token_algorithm_not_allowed` | ✔ (code leak, F-10) |
| Tampered signature | 401 | 401 `token_signature_invalid` | ✔ (code leak, F-10) |
| Refresh, first use | 200 | 200, rotated pair | ✔ |
| Refresh, replay of the old token | 401 + family revoked | 401 `refresh_token_reused` | ✔ |
| Refresh with the successor after reuse | 401 | 401 `refresh_token_revoked` | ✔ reuse detection works |
| Access token of the revoked family | (design: valid ≤15 min) | 200 | F-04 (documented window) |
| `POST /v1/auth/logout` | 204 | 204 | ✔ |
| Refresh after logout | 401 | 401 `refresh_token_revoked` | ✔ |
| Access token after logout | (design: valid ≤15 min) | 200 | F-04 |
| `POST /v1/servers` (A) | 201 | 201 | ✔ |
| `GET /v1/servers` A / B | 1 / 0 | count=1 / count=0 | ✔ |
| B → A's server: `GET`, `PUT`, `DELETE /v1/servers/:id`, `POST …/heartbeat`, `POST …/enrollment`, `GET` and `POST …/projects` | 403/404 | **404 `not_found` on all 7** | ✔ no IDOR |
| B: `GET /v1/activity?serverId=<A's server>` | empty | 200, items=0 | ✔ |
| B → A's project: `PUT`, `DELETE /v1/projects/:id` | 404 | 404, 404 | ✔ |
| `GET /v1/servers/<random uuid>` | 404 | 404 | ✔ |
| `GET /v1/servers/not-a-uuid`, `GET /v1/activity?serverId=not-a-uuid` | 400/404 | **500** (Prisma P2007) | F-08 |
| Mint enrollment (A) | 201 | 201, code 34 chars (28 + 6 dashes), `expiresInSeconds` 900 | ✔ |
| Consume, 1st (unauthenticated) | 200 | 200 `{serverId, serverName}`, no credential returned | F-09 |
| Consume, 2nd (replay) | task expected 409 | **400 `enrollment_code_already_used`** | ✔ single use, but see note |
| Consume, random code | 400 | 400 `enrollment_code_invalid` | ✔ |
| 10 concurrent consumes of one fresh code (`race.mjs`) | 1 success | `200×1, 400×9` | ✔ |
| 25 concurrent consumes of one fresh code | 1 success | `200×1, 409×6, 400×18` | ✔ (409 only on the lost-race path) |
| Consume a superseded code after re-mint | reject | 400 `enrollment_code_expired` | ✔ |
| Consume the latest code, lower-case with spaces | 200 | 200 | ✔ canonicalisation |
| 30× bad consume / 20× bad login, back to back | throttling | `{"400":30}` / `{"500":20}`; none throttled | F-05 |
| 40 concurrent unauthenticated logins (`flood.mjs`) | — | all 401; batch took 2,115 ms; a login queued behind them waited 2,115 ms (baseline `/healthz` 65 ms) | F-05 |
| Malformed JSON / missing field | 400 | 400 `bad_request`, generic message | ✔ |
| 200 KB JSON body | 413 | **500 `internal_error`** (log: `PayloadTooLargeError`) | F-08 |
| Unknown route | 404 | 404, generic body | ✔ |
| Response headers | — | `X-Powered-By: Express`, no `X-Content-Type-Options` | F-13 |
| WS `/v1/events` without token | reject | Namespace connect **acknowledged** (`40/v1/events,{sid}`), then `error {code:"unauthorized"}`, then disconnect (`41`) | F-03 (minor) |
| WS A `subscribe:server` own server | ack ok | **`exception … "Internal server error"`**; server log: `[WsExceptionsHandler] TypeError: Cannot read properties of undefined (reading 'authorization')` | **F-02** |
| WS B `subscribe:server` A's server | deny | Same exception; never reached `decideSubscription` | F-02; cross-user WS authorisation **not verified** |
| Deactivated user (C, `isActive=false` set by `psql`): existing access token, `POST /v1/servers`, refresh ×2 | 401 | **200, 201, 200, 200** | **F-04** |
| Long-lived socket after access-token expiry (`ws-expiry.mjs`, 16.5 min) | disconnected or no events | **Still open; received `activity.created` 16.5 min after connect, while HTTP returned 401 `token_expired`** | **F-03** |
| `AuditLog` rows after run 2 | — | `auth.register SUCCEEDED 6`, `auth.login FAILED 2` (unknown-email only), `auth.logout SUCCEEDED 1`, `auth.refresh DENIED 3`. **None of the 44 login attempts against existing accounts was audited.** | F-01 |
| `BEGIN; UPDATE "AuditLog" SET outcome=outcome; ROLLBACK;` as the app role | rejected | **`UPDATE 12`**; no triggers (`pg_trigger` empty); role holds INSERT, SELECT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER | **F-06** |

**Note on the "consume twice → 409" expectation.** `decideConsume` (`enrollment.logic.ts:198-200`) catches `consumedAt !== null` first and the service maps that to **400** (`enrollment.service.ts:131-133`). 409 is only returned when the conditional `updateMany` loses a race (`enrollment.service.ts:135-142`). Single use holds in both cases.

### 2.5 Long-lived WebSocket after token expiry

`ws-expiry.mjs` (log: `.../agent-f/ws-expiry.log`), user D:

| Time (UTC) | Event |
|---|---|
| 11:22:33.890 | Register → 201, `expiresIn` 900 s |
| 11:22:33.898 | Socket connected and authenticated (`40/v1/events,{sid}`) with D's access token |
| 11:39:04.231 | Same access token over HTTP → **401 `token_expired`** (16.5 min later) |
| 11:39:04.440 | Refresh → 200; server created (201) and deleted (204) with the new token |
| 11:39:04.591 | **The original socket received `activity.created`** (account room) after its token had expired |
| 11:39:07.600 | Socket `readyState` 1 (still open); the server never disconnected it |

**Result: the token has expired for HTTP, yet the socket stays open and keeps receiving the user's events** (F-03 confirmed).

---

## 3. Static review: what is sound (no finding)

- **Access-token verification** (`src/auth/token.logic.ts`):
  - `alg` is pinned to `HS256` by equality (`:252`); `typ` and `crit` are checked (`:258-265`).
  - The signature is verified before the payload is parsed (`:267-281`), with `timingSafeEqual` after a length check (`:208-213`).
  - Base64url is decoded strictly, with a canonical round-trip (`:125-131`), and the token length is capped at 4,096 (`:235`).
  - Claims are type-checked exactly with no coercion (`:358-370`). `iss`, `aud` and `typ` are enforced.
  - `exp`, `nbf` and `iat` are checked with a 30 s skew, and lifetime is capped at TTL + skew (`:298-312`).
  - Secrets must be at least 32 bytes and not placeholder-looking (`env.logic.ts:49-65`); `JWT_SECRET` must differ from `CURSOR_SECRET` (`:140-142`).
  - All of this was confirmed live (alg none → 401, tampered → 401).
- **Refresh tokens** (`session.logic.ts`):
  - 32 random bytes, stored only as SHA-256.
  - Rotation uses a conditional `updateMany` in a transaction (`auth.service.ts:206-223`).
  - A reused or revoked token revokes the whole family (`:178-199`), and a lost race is treated as reuse (`:225-237`).
  - Confirmed live.
- **Password hashing** (`password.hasher.ts:20-25`):
  - argon2id with m=65,536 KiB, t=3, p=4, in line with OWASP guidance.
  - A dummy hash equalises timing for unknown accounts (`password.logic.ts:136-158`), a mechanism defeated today by F-01.
  - Password policy: at least 12 characters, at most 1,024 bytes, a short banned list, and the email local part is checked.
- **Deny-by-default guard**: `APP_GUARD` (`app.module.ts:39`). `@Public` is used only on `POST /v1/auth/{register,login,refresh,logout}` (`auth.controller.ts:29,38,51,61`), `POST /v1/enrollment/consume` (`enrollment.controller.ts:41`), and `GET /healthz` and `GET /readyz` (`health.controller.ts:35,41`). No other `@Public`.
- **Ownership checks**: every server, project, enrollment and activity route resolves ownership from `request.user.sub`, never from the body. Live: 0 of 9 cross-user attempts succeeded.
- **Enrollment codes**:
  - 28 symbols from a 32-symbol alphabet gives 140 bits. `byte & 0x1f` is unbiased (`enrollment.logic.ts:71-82`).
  - Codes are stored as SHA-256 only, last 15 minutes, are single use (conditional update), and re-minting supersedes earlier codes (`enrollment.service.ts:68-76`).
  - Lookup by unique hash gives no practical timing oracle. Brute force is infeasible even without rate limiting.
- **Error envelope**:
  - 5xx responses always carry the generic message, and Prisma messages, stacks and SQL go only to the log (`error-mapping.logic.ts:291-339`).
  - The log line uses `request.path`, not the URL, so query tokens are not logged (`all-exceptions.filter.ts:32`).
  - Live 500s leaked nothing.
- **Raw SQL**: the only raw query is ``$queryRaw`SELECT 1` `` (`health.controller.ts:45`), a tagged template. No `$queryRawUnsafe` or `$executeRaw*`.
- **CORS**: off unless `CORS_ORIGINS` is set (`main.ts:51-53`). The WS gateway uses `cors: { origin: false }`. `trust proxy` is set only when `TRUST_PROXY=true` (`main.ts:47-49`).
- **Body limit**: Express default (100 KB) applies. Oversize bodies are rejected, just with the wrong status (F-08).
- **Logging**: Prisma query logging is off (`prisma.service.ts:31`).

---

## 4. Findings

### F-01: Every password login fails with HTTP 500 (argon2 0.45.1 hash format vs strict regex)

- **Description:** argon2@0.45.1 (pinned exactly in `package.json`) serializes PHC parameters in the order `m,p,t`. `node_modules/argon2/argon2.cjs:119` has `const params = { m, p, t }`. A real stored hash has the structure `$argon2id$v=19$m=65536,p=4,t=3$<22>$<43>`; the structure was inspected and the value not recorded. `isArgon2idHash` requires `m=…,t=…,p=…` (`src/auth/password.logic.ts:112`), so `authenticate()` throws `Stored credential for user <id> is not an Argon2id hash.` (`password.logic.ts:160-162`) for **every** registered user. The exception filter turns this into a 500. Consequences:
  1. Nobody can sign in with a password. Only the tokens issued at registration work.
  2. The throw happens before `recordAudit`, so **failed logins against real accounts are never audited** (`auth.service.ts:103-125`).
  3. **Account-enumeration oracle**: an existing email returns a fast 500, an unknown email a slow 401. This defeats the dummy-hash design.
  4. Repeated 500s at `error` level flood the logs.

  The 517 logic tests pass because they use a fake hasher and never exercise real argon2 output.
- **Affected component:** `control-plane/src/auth/password.logic.ts`, `password.hasher.ts`, dependency `argon2@0.45.1`.
- **Evidence:**
  - `npm install` printed the deprecation warning `argon2@0.45.1: … generates invalid hashes, please update to v0.45.2 or later`.
  - Live: login with the correct password → 500, wrong password → 500, unknown email → 401 (`probe-run1.log`, `probe-run2.log`).
  - App log ×24 per run: `POST /v1/auth/login -> 500 internal_error: Error: Stored credential for user … is not an Argon2id hash.`
  - `AuditLog` contains only 2 `auth.login FAILED` rows, both for unknown emails.
- **Potential impact:** Total loss of password sign-in, no audit trail of password guessing, and user enumeration.
- **Exploitability:** Trivial. One unauthenticated request.
- **Severity:** High
- **Confidence:** High
- **Recommended remediation:**
  - Upgrade argon2 to ≥0.45.2, coordinating the version with Agent B.
  - Make the format check order-insensitive, or replace it with `argon2.verify` plus `argon2.needsRehash`.
  - Handle hashes already written by 0.45.1, for example accept both orders and rehash on the next successful login.
  - Move the audit write before any throw.
- **Verification method:**
  - Add an integration test that registers through the real `Argon2PasswordHasher` and then logs in: expect 200 for the right password and 401 for a wrong one.
  - Assert an `auth.login FAILED` audit row exists for an existing user.
  - Assert response timing and status are the same for existing and unknown emails.
- **Status:** READY_FOR_REVIEW

### F-02: The global JWT guard runs on WebSocket handlers and crashes; `subscribe:server` and `unsubscribe:server` are broken for every user

- **Description:** `JwtAuthGuard` is registered as `APP_GUARD` (`app.module.ts:39`), and Nest applies it to gateway `@SubscribeMessage` handlers too. The guard always calls `context.switchToHttp().getRequest()` and reads `request.headers.authorization` (`jwt-auth.guard.ts:55-56`). In a WS context that object is a socket.io `Socket`, which has no `headers` property, so the guard throws a `TypeError`. The gateway is not `@Public`, and its handlers do their own identity check (`events.gateway.ts:121-163`). The guard fails closed, so there is no bypass, but no client can subscribe to per-server events. Because of this, the cross-user subscription check (`events.logic.ts` `decideSubscription`) could not be exercised live.
- **Affected component:** `src/common/guards/jwt-auth.guard.ts`, `src/app.module.ts`, `src/events/events.gateway.ts`.
- **Evidence:** Live, A subscribing to their own server and B subscribing to A's server both received `42/v1/events,["exception",{"status":"error","message":"Internal server error",…}]`. App log: `[WsExceptionsHandler] TypeError: Cannot read properties of undefined (reading 'authorization')`.
- **Potential impact:** Live status and activity updates per server do not work. The only room that works is the user room joined at connect.
- **Exploitability:** Not exploitable; this is an availability and functional defect.
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:** Make the guard context-aware: if `context.getType() === 'ws'`, either defer to the gateway's identity map or verify `client.handshake`. Alternatively mark the gateway class `@Public()` and keep the gateway's own checks. Then re-run the cross-user test.
- **Verification method:**
  - Add a socket.io integration test: owner subscribes → `{ok:true}`.
  - A non-owner subscribes → `{ok:false, code:'subscription_denied'}`.
  - A non-owner receives no `server.status` event after the owner's heartbeat.
- **Status:** READY_FOR_REVIEW

### F-03: WebSocket authentication is checked only at connect; unauthenticated sockets are briefly admitted

- **Description:** `handleConnection` verifies the token once and stores `{userId, sessionId}` in an in-memory map (`events.gateway.ts:54,79-108`). After that, nothing re-checks `exp`, session revocation (logout or reuse), user deactivation, or ownership of the user room. A socket opened with a 15-minute token can keep receiving the user's account events for as long as it stays connected. Rejection also happens after socket.io has already acknowledged the namespace connect: the client receives `40/v1/events,{sid}` before the `error` and the disconnect. The query-string token fallback (`events.logic.ts:92-93`) puts bearer tokens in URLs and therefore in proxy access logs, as the code comment itself acknowledges.
- **Affected component:** `src/events/events.gateway.ts`, `src/events/events.logic.ts`.
- **Evidence:**
  - Static: no timer, no `exp` check and no session lookup after connect.
  - Live: a connect without a token produced `40/v1/events,{sid}`, then `42 … error unauthorized`, then `41` (`probe-run2.log`).
  - Expiry, live (§2.5): 16.5 min after connect, the same token got HTTP 401 `token_expired`, yet the socket was still open and received an `activity.created` event.
- **Potential impact:** Logout, refresh-reuse revocation and (future) deactivation do not cut off live event streams. A stolen access token yields a long-lived feed.
- **Exploitability:** Requires a once-valid access token.
- **Severity:** Medium
- **Confidence:** High (static and live)
- **Recommended remediation:**
  - Authenticate in a socket.io middleware (`server.use`) so unauthenticated sockets are never admitted.
  - Schedule a disconnect at `exp`, or require clients to re-authenticate with a fresh token.
  - Check the `Session` row (not revoked) at connect.
  - Disconnect a family's sockets on logout or reuse, through a Redis channel.
  - Drop the `query.token` fallback, or restrict it to non-production.
- **Verification method:** Integration test with a 2-second-TTL token injected through config: the socket must be disconnected within TTL plus skew. After logout, the socket must be disconnected.
- **Status:** READY_FOR_REVIEW

### F-04: Refresh and access-token use ignore account and session state; sliding refresh never ends

- **Description:**
  - `decideRefresh` receives only the `Session` row (`auth.service.ts:163-176`, `session.logic.ts:156-209`). `User.isActive` is never consulted, and `findUniqueOrThrow` (`auth.service.ts:239`) does not filter on it either, so a deactivated user can refresh indefinitely.
  - Each rotation sets `expiresAt = now + 30 days` (`session.logic.ts:201-207`), with no absolute cap on family lifetime, so one login can stay alive for ever.
  - `JwtAuthGuard` (`jwt-auth.guard.ts:66-85`) verifies only the signature and claims. It does not check `sid` against `Session.revokedAt` or `User.isActive`, so access tokens stay valid for up to 15 minutes after logout, reuse detection or deactivation.

  Today nothing in the code sets `isActive=false`: the only writes are the schema default and reads (`grep isActive`). The deactivation part is therefore latent until an admin or disable feature exists.
- **Affected component:** `src/auth/auth.service.ts`, `src/auth/session.logic.ts`, `src/common/guards/jwt-auth.guard.ts`.
- **Evidence:** Live (`deactivated.log`): with `User.isActive=false` set directly in the disposable DB, the existing access token gave `GET /v1/users/me` 200 and `POST /v1/servers` 201, and refresh succeeded twice (200, 200). Access tokens worked after logout and after family revocation (200, `probe-run2.log`).
- **Potential impact:** Account suspension would be ineffective. Stolen refresh tokens that keep being used before the owner's next refresh never expire.
- **Exploitability:** Requires a valid refresh token. Deactivation cannot currently be triggered through the API.
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:**
  - Join `User` in refresh and reject inactive users, revoking the family.
  - Carry the family's original `createdAt` and enforce an absolute maximum (for example 90 days).
  - Optionally check `Session` and `User` state in the guard, cached in Redis, or document the 15-minute window explicitly.
- **Verification method:** Integration tests for: deactivate → refresh returns 401 and the family is revoked; family older than the maximum → 401; and, if adopted, logout → access token returns 401.
- **Status:** READY_FOR_REVIEW

### F-05: No rate limiting on unauthenticated endpoints; argon2 makes login and register a cheap CPU-exhaustion vector

- **Description:** No throttler module, middleware or per-IP counter exists anywhere. `grep -rniE "throttl|ratelimit|rate.limit|rate_limit" src package.json` finds only two comments (`main.ts:46`, `events.logic.ts:142`) and the `429` status mapping (`error-mapping.logic.ts:104`). `POST /v1/auth/{register,login,refresh,logout}` and `POST /v1/enrollment/consume` accept unlimited requests. Each login or register runs an argon2id operation with 64 MiB and t=3 on libuv's 4-thread pool, so a modest request rate queues all authentication.
- **Affected component:** `src/main.ts`, `src/auth/auth.controller.ts`, `src/enrollment/enrollment.controller.ts`.
- **Evidence:** Live: 20 sequential bad logins and 30 bad consumes were all processed, none throttled. 40 concurrent unauthenticated logins took 2,115 ms in total, and an unrelated login queued behind them waited 2,115 ms, against a 65 ms baseline (`flood.log`).
- **Potential impact:** Online password guessing (once F-01 is fixed), registration spam, and denial of service for sign-in.
- **Exploitability:** Unauthenticated and trivial. Enrollment brute force is **not** practical: codes carry 140 bits.
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:**
  - Add per-IP and per-account throttling (for example `@nestjs/throttler` with a Redis store) on the auth and consume routes.
  - Apply exponential back-off per account on failed logins.
  - Cap concurrent argon2 jobs or queue depth.
  - Consider CAPTCHA or proof-of-work on register.
- **Verification method:** Integration test: the N+1th login from one IP within the window → 429 `rate_limited`, and an `AuditLog` row is written.
- **Status:** READY_FOR_REVIEW

### F-06: Append-only audit and activity logs are not enforced; audit writes fail open

- **Description:** `withAppendOnlyGuard` is defined (`src/prisma/prisma.service.ts:57-83`) but never applied: `PrismaService` is a bare `PrismaClient`, and grep shows no other reference. The migration creates no trigger, rule or revoke, and the application role owns the tables with UPDATE, DELETE and TRUNCATE. Audit writes are wrapped in try/catch and only logged on failure (`auth.service.ts:345-353`; `activity.service.ts:71-93`), so a database fault silently drops security events while the action still succeeds.
- **Affected component:** `src/prisma/prisma.service.ts`, `prisma/migrations/00000000000000_init/migration.sql`, `src/auth/auth.service.ts`, `src/activity/activity.service.ts`.
- **Evidence:** In the disposable DB, `BEGIN; UPDATE "AuditLog" SET outcome=outcome WHERE true;` → `UPDATE 12`, then `ROLLBACK`. `pg_trigger` (non-internal) returned 0 rows. Grants for `serveros` on `AuditLog`: INSERT, SELECT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER.
- **Potential impact:** Anyone with app-level database access, such as an SQL-capable bug or a compromised app host, can rewrite or erase the audit trail. Audit loss also goes unnoticed.
- **Exploitability:** Requires database credentials or code execution in the app.
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:**
  - Apply `withAppendOnlyGuard` in `PrismaService`.
  - Add a migration with `BEFORE UPDATE OR DELETE` triggers that raise on `AuditLog` and `Activity`, and run the app under a role with only INSERT and SELECT on them.
  - Decide explicitly whether a failed audit write should fail the request, at least for auth events.
- **Verification method:** Migration test: `UPDATE`/`DELETE` on `AuditLog` as the app role fails. Unit test: the guarded client rejects `auditLog.update`.
- **Status:** READY_FOR_REVIEW

### F-07: Account enumeration through registration

- **Description:** `POST /v1/auth/register` with an existing email returns **409 `already_exists`** (Prisma P2002, `auth.service.ts:74-79`). Login was designed to be non-enumerating, but register gives the answer away, and F-01 adds a second oracle.
- **Affected component:** `src/auth/auth.service.ts`, `src/auth/auth.controller.ts:29-36`.
- **Evidence:** Live: duplicate register → 409 `already_exists` (`probe-run2.log`).
- **Potential impact:** Attackers can confirm which emails have accounts, which helps targeted phishing and credential stuffing.
- **Exploitability:** Unauthenticated and trivial.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Return a uniform 202 "check your email" and verify by email, or accept the trade-off explicitly and rate-limit register (F-05).
- **Verification method:** Integration test: register with an existing email gives the same status and body as a new one.
- **Status:** READY_FOR_REVIEW

### F-08: Client errors surface as HTTP 500 (non-UUID ids, oversize bodies)

- **Description:** Path and query ids are passed to Prisma unvalidated. Columns are `@db.Uuid`, so a non-UUID raises P2007, which is not in `PRISMA_MAP` and therefore maps to 500 (`error-mapping.logic.ts:291-299`). The body-parser `PayloadTooLargeError` is not an `HttpException`, so it also falls through to 500 (`:334-339`) instead of 413. Nothing leaks, but genuine faults are hidden among client errors, every malformed request writes an `error`-level log line, and the API contract is wrong.
- **Affected component:** `src/common/error-mapping.logic.ts`; controllers with `@Param('id')` and `@Query('serverId')`.
- **Evidence:** Live: `GET /v1/servers/not-a-uuid` → 500, `GET /v1/activity?serverId=not-a-uuid` → 500 (log `prisma P2007`), 200 KB body → 500 (log `PayloadTooLargeError: request entity too large`).
- **Potential impact:** Log flooding, noisy alerting, and a misleading API.
- **Exploitability:** Unauthenticated (oversize body on `/v1/auth/login`) or authenticated (ids).
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Validate ids with a UUID pipe or a zod param schema (→ 400/404). Map P2007/P2023 to 400. Recognise `err.status`/`err.type === 'entity.too.large'` → 413.
- **Verification method:** Integration tests for the three requests above, expecting 404/400/413.
- **Status:** READY_FOR_REVIEW

### F-09: Enrollment consume issues no agent credential; an unauthenticated holder of the code marks a server CONNECTED; heartbeat needs a user JWT

- **Description:** `POST /v1/enrollment/consume` is `@Public` (`enrollment.controller.ts:41-49`). It sets `status: 'CONNECTED', lastSeenAt: now` (`enrollment.service.ts:144-147`) and returns `{serverId, serverName}`, but no per-server credential. Nothing binds the consuming agent to the server afterwards. `POST /v1/servers/:id/heartbeat` is authenticated with the **user's** access token (`servers.controller.ts:70-78`), and a heartbeat sets `hostKeyFingerprint` on first use from caller-supplied data (`servers.service.ts:206-230`). Either agents must hold a user token, which is a privileged credential on every managed host, or telemetry and host-key trust come from the Mac client rather than the agent. Minor: the consume guard (`enrollment.logic.ts:218-220`) does not re-check `expiresAt`, so a consume that has passed `decideConsume` can still win just after a re-mint supersedes the code.
- **Affected component:** `src/enrollment/*`, `src/servers/servers.controller.ts`, `src/servers/servers.service.ts`.
- **Evidence:** Live: consume → 200 with keys `serverId,serverName` only, and the activity feed shows `server.enrollment.consumed`. Static: no ApiKey or agent-token creation anywhere; the `ApiKey` model exists in the schema but is unused by any service.
- **Potential impact:** The enrollment trust chain is incomplete. Future agent-facing endpoints risk being built on user tokens, and TOFU host-key pinning trusts whoever sends the first heartbeat.
- **Exploitability:** Requires a valid code (15 min, single use) for the status flip. The design gap is structural.
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:**
  - Have consume mint a per-server agent credential (store a hash, scope it to that server), returned once.
  - Authenticate the agent's heartbeat with that credential, not a user JWT.
  - Pin the host key from the enrollment exchange.
  - Add `expiresAt > now` to the consume guard.
- **Verification method:** Integration tests: consume returns a credential, heartbeat with it → 200, heartbeat with a user token → 401/403, and a second consume → 400.
- **Status:** READY_FOR_REVIEW

### F-10: Error `code` values reveal why authentication failed, contradicting the uniform-failure design

- **Description:** Messages are uniform, but the body's `code` field distinguishes `token_expired`, `token_signature_invalid`, `token_algorithm_not_allowed`, `token_audience_invalid` and others. The guard puts `verified.code` in the response (`jwt-auth.guard.ts:78-81`), although the comments at `token.logic.ts:221-223` and `jwt-auth.guard.ts:74-77` say the reason must not be enumerable. Likewise `refresh_token_reused` vs `refresh_token_revoked` vs `refresh_token_unknown`, and `enrollment_code_expired` vs `enrollment_code_already_used` vs `enrollment_code_invalid`.
- **Affected component:** `src/common/guards/jwt-auth.guard.ts`, `src/auth/auth.service.ts`, `src/enrollment/enrollment.service.ts`.
- **Evidence:** Live: `token_algorithm_not_allowed`, `token_signature_invalid`, `refresh_token_reused`, `refresh_token_revoked`, `enrollment_code_already_used`, `enrollment_code_expired` (`probe-run2.log`, `race.log`).
- **Potential impact:** Small. It tells an attacker whether a stolen refresh token or code was ever valid or has already been used.
- **Exploitability:** Unauthenticated.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** Return one external code per surface (`unauthorized`, `refresh_failed`, `enrollment_code_invalid`) and keep the specific code in the log only. A client that needs a "refresh, then retry" hint can use `token_expired` alone, as a deliberate choice.
- **Verification method:** Integration test: forged, expired and wrong-audience tokens give identical bodies.
- **Status:** READY_FOR_REVIEW

### F-11: Declared toolchain cannot build or test the project; unpinned tools fetched at build time

- **Description:**
  - `npm run build` needs the `nest` CLI and `npm test` and `prisma db seed` need `tsx`, but neither is declared (`package.json` devDependencies are `@types/node`, `prisma` and `typescript` only). The full typecheck needs `@types/express`, also undeclared.
  - There is no lockfile (P0-008).
  - `postinstall: prisma generate` runs Prisma's config loader on every install. In the infected tree this is a payload trigger (§1.2).
  - With install scripts disabled, the Prisma CLI downloaded the `schema-engine` binary at runtime.

  Every builder therefore installs unpinned global tools and fetches binaries outside any lock. This is the exact gap a supply-chain attacker exploits. It overlaps with Agent B and Agent C; it is recorded here because it determines whether the control plane can be verified at all.
- **Affected component:** `control-plane/package.json`, `scripts/test.sh`, `prisma.config.ts`.
- **Evidence:** §2.1 rows 3, 5, 7, 9, 10: `tsx not found` (exit 1), `nest: not found` (exit 127), 5 TS errors, schema-engine mtime after install.
- **Potential impact:** Non-reproducible builds. Developers are pushed to `npm i -g` whatever is current, and CI is impossible as declared.
- **Exploitability:** Indirect (supply chain).
- **Severity:** Medium
- **Confidence:** High
- **Recommended remediation:**
  - Add pinned `@nestjs/cli`, `tsx` and `@types/express` devDependencies.
  - Commit a lockfile.
  - Remove `postinstall` or make it explicit.
  - Pin or vendor the Prisma engine: pre-fetch it in CI from a verified source and record its hash.
  - Build in CI with `npm ci --ignore-scripts` plus explicit allow-listed steps.
- **Verification method:** In a clean container, `npm ci --ignore-scripts && npx prisma generate && npm run build && npm test` succeeds with no global installs.
- **Status:** READY_FOR_REVIEW

### F-12: Redis is required but unused; readiness reports 200 when degraded

- **Description:** `REDIS_URL` is mandatory (`env.logic.ts:89-97,128-129`) and `ioredis` is a dependency, but no source file imports `ioredis` or uses `redisUrl` (grep). There is no socket.io Redis adapter, so events only reach sockets on the same instance despite the comments. `/readyz` checks only the database, and returns **HTTP 200** with `status:"degraded"` when the database is unreachable (`health.controller.ts:43-52`), so orchestrators will route traffic to a broken instance.
- **Affected component:** `src/config/env.logic.ts`, `src/events/*`, `src/health/health.controller.ts`.
- **Evidence:** Static grep. Live `/readyz` → 200 (database up). The degraded path was not exercised.
- **Potential impact:** Silent event loss when scaled out, ineffective readiness gating, and an unused network dependency.
- **Exploitability:** N/A (reliability).
- **Severity:** Low
- **Confidence:** High (static); Medium for the degraded status code (code reading, not run).
- **Recommended remediation:** Wire `@socket.io/redis-adapter`, or drop `REDIS_URL` and `ioredis` until needed. Return 503 from `/readyz` when any check fails, and include Redis once it is used.
- **Verification method:** Stop Postgres → `/readyz` returns 503. Two app instances → an event published on one reaches a socket on the other.
- **Status:** READY_FOR_REVIEW

### F-13: Missing HTTP hardening and noisy production logging

- **Description:** No `helmet` or equivalent: `X-Powered-By: Express` is sent and there is no `X-Content-Type-Options`, frame or HSTS policy (`main.ts:21-64`). The production logger includes `'log'` (`main.ts:29`), so the full route map is printed at startup, contradicting the comment at `main.ts:27-28`. Low risk for a non-browser client, but cheap to fix.
- **Affected component:** `src/main.ts`.
- **Evidence:** Live response header `x-powered-by: Express`, `x-content-type-options: null`. Startup log under `NODE_ENV=production` lists every `Mapped {…} route`.
- **Potential impact:** Fingerprinting and log noise.
- **Exploitability:** Trivial, low value.
- **Severity:** Low
- **Confidence:** High
- **Recommended remediation:** `app.disable('x-powered-by')`, add `helmet()`, and drop `'log'` in production or filter `RouterExplorer` and `RoutesResolver`.
- **Verification method:** Integration test asserting headers. Boot log under production contains no `Mapped {` lines.
- **Status:** READY_FOR_REVIEW

### F-14: Development credentials in tracked files; unpinned compose images

- **Description:**
  - `prisma/seed.ts:28-29` hard-codes a development user email and a development passphrase. It refuses to run when `NODE_ENV=production` (`:20-22`).
  - `docker-compose.yml` (`POSTGRES_PASSWORD`) and `.env.example` (`DATABASE_URL`) contain a development database password.
  - Values are not reproduced here; type is "development default credential".
  - Compose uses tag-only images (`postgres:16-alpine`, `redis:7-alpine`). Both services bind `127.0.0.1` only (good).
- **Affected component:** `control-plane/prisma/seed.ts`, `control-plane/docker-compose.yml`, `control-plane/.env.example`.
- **Evidence:** File reads at `6757ba7`.
- **Potential impact:** Known credentials if a seeded database or the compose stack is ever exposed, for example with `NODE_ENV` unset on a shared host.
- **Exploitability:** Requires exposure of a dev database.
- **Severity:** Informational
- **Confidence:** High
- **Recommended remediation:** Generate the seed password at runtime and print it once, or read it from the environment. Pin compose images by digest.
- **Verification method:** `git grep` finds no literal passwords in seed or compose files.
- **Status:** READY_FOR_REVIEW

### F-15: Clean-tree integrity confirmed for `control-plane/` at `6757ba7`

- **Description:** Task 1 result.
  - No `init` file, and no `node init` in any script.
  - No hidden, overlong or whitespace-padded lines once the CRLF endings are accounted for, and no invisible Unicode.
  - `prisma.config.ts` is identical to the pre-incident `6f95f01` apart from line endings. `package.json` differs only by the `\u2014` escape.
  - Against infected `b91dc7e`, exactly 3 paths differ (§1.1). All other 74 blobs are identical.
- **Affected component:** `control-plane/` at `6757ba7`.
- **Evidence:** §1 commands and outputs.
- **Potential impact:** Supports `6757ba7` as the trusted baseline for the control plane. It says nothing about the dependency tree (Agent B) or the agent binary (P0-004).
- **Exploitability:** N/A
- **Severity:** Informational
- **Confidence:** High
- **Recommended remediation:** Normalise the two CRLF files to LF when restoring GitHub, so future diffs against `6f95f01` are clean. Add `.gitattributes` (`* text=auto eol=lf`) and a CI check for lines over 300 chars or with trailing whitespace.
- **Verification method:** Re-run the §1 scan on any future restore commit.
- **Status:** READY_FOR_REVIEW

---

## 5. Missing integration tests worth adding (Task 4)

The 517 tests cover the pure logic layer only. No test boots Nest, Prisma, argon2 or socket.io. Recommended suite, Nest testing module plus a disposable Postgres, in priority order:

1. **Real-hasher round trip:** register → login 200 → wrong password 401 → unknown email 401 with the same body, and the latency difference stays within bounds. Would have caught F-01.
2. **Audit coverage:** every auth outcome writes exactly one `AuditLog` row; a failed audit write behaves as decided (F-06).
3. **Append-only enforcement:** `UPDATE`/`DELETE` on `AuditLog`/`Activity` fails at both the database and client layers (F-06).
4. **Refresh lifecycle:** rotate → replay → family revoked → successor rejected; concurrent refresh of one token (exactly one success); deactivated user → 401; absolute family maximum (F-04).
5. **Guard matrix:** every non-`@Public` route returns 401 without a token, and the `@Public` set equals the allow-list (a snapshot test via `DiscoveryService` metadata).
6. **IDOR matrix:** for each server, project, enrollment and activity route, a non-owner gets 404 and no side effects (row counts unchanged). The live run did this by hand.
7. **Enrollment:** mint → consume 200 → replay 400 → N concurrent consumes give exactly one 200 → superseded code rejected → expired code rejected (clock injected) → non-owner mint 404.
8. **WebSocket:** connect with no, bad or expired token → never admitted; owner subscribe OK; non-owner subscribe denied with no events received; socket dropped at token `exp` and on logout (F-02, F-03).
9. **Input robustness:** non-UUID ids → 400/404, oversize body → 413, malformed JSON → 400, unknown fields stripped (F-08).
10. **Rate limiting:** once added, the N+1th request returns 429 (F-05).
11. **Config:** boot fails on a missing, short, placeholder or reused secret, and on a bad URL (exists at logic level; add a boot-level test).
12. **Readiness:** database down → 503 (F-12).
13. **Migration drift in CI:** `prisma migrate diff --from-migrations prisma/migrations --to-schema prisma/schema.prisma --exit-code` with a shadow database.
14. **Build smoke test:** `npm ci --ignore-scripts && npm run build && node dist/main.js` boots against the test database (F-11).

---

## 6. Summary table

| ID | Severity | Confidence | Title | Status |
|---|---|---|---|---|
| F-01 | High | High | Every password login fails with 500 (argon2 0.45.1 `m,p,t` vs strict `m,t,p` regex); failed logins unaudited; enumeration oracle | READY_FOR_REVIEW |
| F-02 | Medium | High | Global JWT guard crashes on WS handlers; `subscribe:server` broken for everyone (fails closed) | READY_FOR_REVIEW |
| F-03 | Medium | High | WS auth only at connect (no expiry, revocation or deactivation re-check); sockets admitted before rejection; query-token fallback; expiry confirmed live | READY_FOR_REVIEW |
| F-04 | Medium | High | Refresh ignores `isActive`; sliding 30-day refresh with no absolute cap; access tokens not checked against session or user | READY_FOR_REVIEW |
| F-05 | Medium | High | No rate limiting on login, register, refresh or consume; argon2 queue exhaustion measured | READY_FOR_REVIEW |
| F-06 | Medium | High | Append-only audit not enforced (guard unused, no triggers, full grants); audit writes fail open | READY_FOR_REVIEW |
| F-07 | Low | High | Account enumeration via register 409 | READY_FOR_REVIEW |
| F-08 | Low | High | Non-UUID ids and oversize bodies return 500 | READY_FOR_REVIEW |
| F-09 | Medium | High | Enrollment issues no agent credential; public consume flips status; heartbeat uses user JWT; TOFU host key from caller | READY_FOR_REVIEW |
| F-10 | Low | High | Error `code` reveals failure reason despite the uniform-message design | READY_FOR_REVIEW |
| F-11 | Medium | High | `nest`, `tsx` and `@types/express` undeclared; build and test fail as shipped; no lockfile; runtime engine download; `postinstall` | READY_FOR_REVIEW |
| F-12 | Low | High/Medium | `REDIS_URL` required but unused (no fan-out); `/readyz` returns 200 when degraded | READY_FOR_REVIEW |
| F-13 | Low | High | No helmet, `X-Powered-By`, route map logged in production | READY_FOR_REVIEW |
| F-14 | Informational | High | Dev seed and compose credentials in tracked files; unpinned compose images | READY_FOR_REVIEW |
| F-15 | Informational | High | `control-plane/` at `6757ba7` verified clean; 3-path diff vs infected `b91dc7e` | READY_FOR_REVIEW |

## 7. Could not verify

- **Cross-user WebSocket subscription authorisation.** It was never reached live, because F-02 blocks every subscribe. `decideSubscription` is correct on reading and covered by logic tests only.
- **`npm run build` as declared.** It fails, so the booted artefact is a `tsc` emit with 5 type errors, not the official build path. `nest build` output and any Nest CLI-specific behaviour (asset copying, SWC) are untested.
- **`npm test` as declared.** It fails. The 517-pass result used an unpinned global `tsx` 4.23.16.
- **Reproducibility of the dependency tree.** There is no repo lockfile; the scratch lockfile hash is recorded in §2.1 but the tree is whatever npm resolved on 2026-12-18. Agent B owns this.
- **Integrity of the Prisma `schema-engine` binary** downloaded at runtime. Only its SHA-256 was recorded; provenance was not verified.
- **`/readyz` degraded status code.** The database was never stopped; the claim is from code reading.
- **Behaviour on linux/amd64.** Only linux/arm64 was run, using argon2's bundled arm64 prebuild.
- **`prisma db seed`.** Not run: it needs `tsx` and is out of scope for a disposable verification.
- **Login-dependent flows after F-01 is fixed.** Password-path timing parity and lockout behaviour.
- **`TRUST_PROXY=true` and `CORS_ORIGINS` paths.** Not exercised live.

## Out of scope, for the lead

- **The cleanup edited the infected files rather than restoring them.** Both `6757ba7` and `b91dc7e` store `package.json` and `prisma.config.ts` with CRLF and the same `\u2014` escape, while pre-incident `6f95f01` is LF. That suggests a shared editing lineage from `2a0714d`, not a restore. The content is now byte-equivalent to `6f95f01`, so this is not a security defect, but it matters for provenance (Agent A).
- **argon2@0.45.1** is flagged by npm as producing invalid hashes; version decision for Agent B (F-01).
- **The Prisma CLI downloads engine binaries at runtime** even with `--ignore-scripts`; for Agent B and Agent C (F-11).

## Teardown

Completed 2026-12-18 11:39:26 UTC:

- `docker rm -f agentf-app agentf-pg agentf-redis`
- `docker network rm agentf-net`
- `docker volume rm agentf-state`
- Deleted the scratch `db.env`, which held the random Postgres password.

Check: `docker ps -a --filter name=agentf` and `docker network ls --filter name=agentf` both return nothing.

The pinned images stay in the local Docker cache. The scratch copies (`agent-f/run/`, `agent-f/src/`) and the logs stay under `/private/tmp/claude-501/s/729264484915/scratchpad/agent-f/`. The scratch `node_modules` contains the runtime-downloaded Prisma engine.
