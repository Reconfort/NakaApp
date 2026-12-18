# Phase 0 / Stage 0B — macOS application test verification (Agent D)

Date of all runs: 2026-12-18 (local time CAT, UTC+2). Author: Agent D (macOS Application Test Engineer).
Source under test: commit `6757ba7d736361b2f18e757d51f97456296cce78`, paths `macos/` and `scripts/` only.

## 1. Environment

| Item | Value (command) |
|---|---|
| OS | macOS 27.2.1, build 26B131, arm64, MacBook Pro (`sw_vers`; xcresult device record) |
| Xcode | Xcode 27.3, build 27C47 (`xcodebuild -version`) |
| Swift | Apple Swift 6.4.4 (swiftlang-6.4.4.3.6, clang-2100.5.3.3), target arm64-apple-macosx27.2.0 (`swift --version`) |
| Scratch copy | `/private/tmp/claude-501/s/729264484915/scratchpad/agent-d/src`, made with `git -C <worktree> archive 6757ba7 macos scripts \| tar -x -C …/agent-d/src` |
| DerivedData | `/private/tmp/claude-501/s/729264484915/scratchpad/agent-d/dd` |
| Logs / results | `…/agent-d/full.log`, `…/agent-d/full.xcresult`, `…/agent-d/focus.log`, `…/agent-d/focus.xcresult` |

## 2. Pre-build static checks (task 1)

Command: `grep -n -i -E 'ShellScript|shellScript|PBXShellScriptBuildPhase|BuildRule|buildPhases|…' project.pbxproj` and `grep -n -i -E 'PreActions|PostActions|ExecutionAction|scriptText' ServerOS.xcscheme` on the scratch copy.

- `project.pbxproj`: `objectVersion = 77`, `preferredProjectObjectVersion = 77`, file-system-synchronized groups. Both targets (`ServerOS`, `ServerOSTests`) have exactly three build phases: Sources, Frameworks, Resources. `buildRules = ( )` is empty for both. **No `PBXShellScriptBuildPhase`.**
- `ServerOS.xcscheme` (53 lines): Build/Test/Launch/Profile/Analyze/Archive actions only. **No `PreActions`, `PostActions` or `ExecutionAction`/`scriptText`.**
- Swift packages: `swift-nio` (≥2.102.0), `swift-nio-ssh` (≥0.15.0), `swift-crypto` (≥3.0.0), up-to-next-major. After resolution, `grep -l -E '\.plugin\(|\.macro\(|buildTool|CompilerPluginSupport' dd/SourcePackages/checkouts/*/Package*.swift` returned nothing: **no package at the pinned revisions declares a build-tool plugin or macro**, so no third-party code executes at build time.
- Settings: `SWIFT_VERSION = 5.0`, `MACOSX_DEPLOYMENT_TARGET = 14.0`, `ENABLE_APP_SANDBOX = YES`, `ENABLE_HARDENED_RUNTIME = YES`, `CODE_SIGN_IDENTITY[sdk=macosx*] = "-"`, no `DEVELOPMENT_TEAM`. Test target: `TEST_HOST = $(BUILT_PRODUCTS_DIR)/ServerOS.app/Contents/MacOS/ServerOS` (the app itself is the test host).
- No `Process`/`NSTask`/`posix_spawn` anywhere in `macos/ServerOS` or `macos/ServerOSTests` (`grep -rn -E 'Process\(|posix_spawn|NSTask|launchPath|executableURL'`; only hit is `Bundle.main.executableURL` in `ServerOSError.swift:48`). The bundled untrusted ELF `serveros-agent-linux-x86_64` is copied into the app bundle as a resource and read by `AgentBinaryTests`; it is never executed on the Mac.

## 3. Test inventory in source (task 2)

Command: `for f in ServerOSTests/*.swift; do grep -cE '^\s*(@MainActor\s+)?func test' $f; done`

| File | `func test…` |
|---|---|
| AgentBinaryTests | 9 |
| AgentTokenTests | 21 |
| BootstrapStepTests | 17 |
| DatabaseProvisionerTests | 32 |
| EnrollmentBundleTests | 9 |
| Fixtures.swift | 0 (helpers) |
| FormattingTests | 28 |
| HealthEvaluatorTests | 51 |
| KeychainTests | 13 |
| OpenSSHKeyParserTests | 12 |
| SSHKeyTests | 17 |
| ServerLifecycleTests | 9 |
| ServerPersistenceTests | 9 |
| WireDecodingTests | 30 |
| **Total** | **257** |

The source count equals the XCTest executed count below.

## 4. Full suite (task 3)

Command (run 2026-12-18 11:11:23Z → 11:13:44Z):

```
xcodebuild test -project …/agent-d/src/macos/ServerOS.xcodeproj -scheme ServerOS \
  -destination 'platform=macOS' -derivedDataPath …/agent-d/dd \
  -resultBundlePath …/agent-d/full.xcresult CODE_SIGNING_ALLOWED=NO
```

Exit code 0, `** TEST SUCCEEDED **`. `xcrun xcresulttool get test-results summary --path full.xcresult`: `totalTestCount 257, passedTests 257, failedTests 0, skippedTests 0, expectedFailures 0, runtimeWarnings []`.

| Suite | Executed | Failed | Skipped |
|---|---|---|---|
| AgentBinaryTests | 9 | 0 | 0 |
| AgentTokenTests | 21 | 0 | 0 |
| BootstrapStepTests | 17 | 0 | 0 |
| DatabaseProvisionerTests | 32 | 0 | 0 |
| EnrollmentBundleTests | 9 | 0 | 0 |
| FormattingTests | 28 | 0 | 0 |
| HealthEvaluatorTests | 51 | 0 | 0 |
| KeychainTests | 13 | 0 | 0 |
| OpenSSHKeyParserTests | 12 | 0 | 0 |
| SSHKeyTests | 17 | 0 | 0 |
| ServerLifecycleTests | 9 | 0 | 0 |
| ServerPersistenceTests | 9 | 0 | 0 |
| WireDecodingTests | 30 | 0 | 0 |
| **Total** | **257** | **0** | **0** |

**Skips: none.** No `XCTSkip` message appears in the log (the only "skipping" lines are `appintentsmetadataprocessor` build notes).

### Package resolution

Resolution did happen as part of this build (`Resolve Package Graph`, `Creating working copy …`, `Checking out …` for all seven packages). Six of seven were served from the local SwiftPM cache (`Fetching from … (cached)`); `swift-collections` was fetched from GitHub without the cache marker. `Package.resolved` in the scratch copy is byte-identical to the committed one afterwards (`cmp` against `git show 6757ba7:…/Package.resolved`). Checkout HEADs (`git -C dd/SourcePackages/checkouts/<pkg> rev-parse HEAD`) all match `Package.resolved`:

| Package | Version | Revision |
|---|---|---|
| swift-asn1 | 1.7.2 | d9a5b37470adc940d22c3bcd5ca6953a516b727f |
| swift-atomics | 1.3.1 | 0442cb5a3f98ab802acb777929fdb446bda11a34 |
| swift-collections | 1.6.0 | a0cb0954ecb21e4e31b0070e6ed5674e8556685a |
| swift-crypto | 3.15.1 | 95ba0316a9b733e92bb6b071255ff46263bbe7dc |
| swift-nio | 2.102.0 | a931f2c1de8dd49381ce3bf2e279d033f68d8865 |
| swift-nio-ssh | 0.15.0 | 3ec281496f28a3b6581afd946b759e2642f5cd8d |
| swift-system | 1.8.1 | 869129b7bf4ecc57b97d0193ad29690ca2134750 |

### Build diagnostics

0 compile errors. Distinct compiler/project warnings (from `grep -E '(warning|error):' full.log | sort | uniq -c`), all in first-party code, none in packages:

| Location | Warning |
|---|---|
| `ServerOS.xcodeproj` | Copy Bundle Resources phase contains the target's `Info.plist` (also present in the 13 Sep log) |
| `ServerOS/App/ServerSession.swift:77,78,79` | `'nonisolated(unsafe)' has no effect on property 'streamTask'/'phaseTask'/'demoTask', consider using 'nonisolated'` (each reported twice, app + test-host compile) |
| `ServerOS/App/ServerSession.swift:268` | `no 'async' operations occur within 'await' expression` |
| `ServerOS/Kit/SSH/TerminalSession.swift:56` | `'writeAndFlush(_:promise:)' is deprecated: NIOAny is not Sendable` |
| appintentsmetadataprocessor | `Metadata extraction skipped, no AppIntents.framework dependency found` (tooling note) |

The five `error:` strings in the log are runtime console lines from the test-host process (`connection to service named com.apple.linkd.autoShortcut`), not build errors.

### Swift 5 mode / objectVersion 77 on Xcode 27.3

No incompatibility observed: the project opened, resolved, built and tested with no project-format warning and no language-mode diagnostic. The `nonisolated(unsafe)` and `NIOAny` warnings are the newer compiler's concurrency diagnostics in Swift 5 mode and are not errors; they would likely become errors under Swift 6 language mode (not tested).

## 5. Focus test: `DatabaseProvisionerTests.testEveryAdministratorQueryBecomesThePostgresUser` (tasks 4, 5)

**Verdict: passes now, in the full run (0.001 s) and alone.** Isolated command (2026-12-18 11:14:21Z):

```
xcodebuild test -project …/agent-d/src/macos/ServerOS.xcodeproj -scheme ServerOS -destination 'platform=macOS' \
  -derivedDataPath …/agent-d/dd -resultBundlePath …/agent-d/focus.xcresult CODE_SIGNING_ALLOWED=NO \
  -only-testing:ServerOSTests/DatabaseProvisionerTests
```

Exit 0, `** TEST SUCCEEDED **`, xcresult: 32 total, 32 passed, 0 failed, 0 skipped.

### Root cause of the 13 Sep failure: a wrong test expectation, never committed. Not a product defect, not the environment.

Evidence:

1. **Where the failure is recorded.** `test.log:782–786` and `build-errors.txt:16`, both committed at the repo root in `2a0714d` (2026-09-13 09:38:17 +0200, the commit that also introduced the incident payload). The output reads `DatabaseProvisionerTests.swift:87: … XCTAssertEqual failed: ("6") is not equal to ("7")`. The run was at 08:47:56–08:48:14 from `/Users/creator/Documents/Startups/NakaApp`, totalling 253 executed tests with 1 failure and `** TEST FAILED **`.
2. **Argument order.** The assertion is `XCTAssertEqual(switches, psqlCalls, …)`, so in that run `switches` = 6 su switches and `psqlCalls` = 7.
3. **The test file in that run is not the committed one.** In the committed file the assertion sits on line **90**, not 87. That run had 28 `DatabaseProvisionerTests`; the committed file has 32. Three lines above the assertion, the committed test carries this comment: *"The first version of this counted "psql " and failed on exactly that line."* (`DatabaseProvisionerTests.swift:84–86`). Adding that 3-line comment moves the assertion from 87 to 90.
4. **Reproduction of both counts.** I copied `probeScript()` (lines 178–196), `asPostgres` and `Shell.quote` verbatim into a standalone program in `…/agent-d/repro/main.swift`, built it with `swiftc` and ran it. Output: `psql -tAqc: 6  su-switch: 6  'psql ' (space): 7  'psql' (bare): 8`. Counting `"psql "` matches the 6 wrapped queries plus `command -v psql >/dev/null` on line 183, which runs nothing. That gives exactly the historical 7 against 6.
5. **Git history.** `git log -- macos/ServerOS/Kit/SSH/DatabaseProvisioner.swift macos/ServerOSTests/DatabaseProvisionerTests.swift` lists only `2a0714d`. Both files were created there and never changed. Git therefore cannot show the earlier test version. The fix (count `"psql -tAqc"`) was made after the 08:48 run recorded in `test.log` and before the content appears in `2a0714d` (author date unverified; incident-commit metadata is not trusted evidence). The `test.log` and `build-errors.txt` committed alongside are stale artifacts of the pre-fix run.
6. **Product code is correct for the probe.** All 6 `psql -tAqc` calls in `probeScript()` go through `query()` → `asPostgres()` → `su -s /bin/sh postgres -c '…'`. No branch in the probe script calls psql without the switch.

Other `psql` invocations outside `probeScript()`, which the focus test cannot see:
- `DatabaseProvisioner.swift:286`: `sudoPrefixed(Self.asPostgres("psql -q -f - 2>&1"))`. Correctly wrapped; SQL and password arrive on stdin.
- `DatabaseProvisioner.swift:371` (`verifySignIn`): `psql -h <loopback> -p <port> -U serveros …` runs as root over TCP **on purpose**, as its comment says. It proves the new role can sign in with its password. This is the designed exception, not a bypass.

### Proposed fix (not applied)

No product change is needed: the test expectation was corrected before commit. (Removing the stale logs is covered under D-01.)

- Make the test structural, not count-based. Two balanced counts can hide one unwrapped call plus one unrelated extra `su`.

Proposed regression test:
- Extract the two inline command builders into static functions: `applySQLCommand()` for line 286 and `verifySignInScript(port:)` for line 369–372.
- Then, across `probeScript()`, `applySQLCommand()` and `passwordFileScript()`, find every occurrence of the regex `\bpsql\s+-` (a psql *invocation*). Assert that each one is immediately preceded by `su -s /bin/sh postgres -c '`.
- Assert separately that `verifySignInScript(port:)` contains `-U serveros`, `-h 127.0.0.1` (or `loopbackHost`) and no `su `. That keeps it an explicit, allowlisted exception.
- Add a negative case: a script whose only mention is `command -v psql` produces zero invocations. This pins down the exact mistake from 13 Sep.

## 6. Keychain tests (task 6)

The expected 10 Keychain skips (`errSecMissingEntitlement`, -34018) **did not occur**. All 13 `KeychainTests` passed with 0 skips under `CODE_SIGNING_ALLOWED=NO`.

The reason is in the code: `Kit/Security/Keychain.swift:174–219`. `KeychainStore` probes the data-protection keychain once. If the probe returns `errSecMissingEntitlement`, it falls back to the file-based (login) keychain. `requireKeychain()` in `KeychainTests.swift:41–54` now skips only when *neither* keychain is usable. Two of the 13 tests (`testACredentialNeverPrintsItsSecrets`, `testKeychainErrorsProduceASentenceRatherThanAStatusCode`) never touch the Keychain.

**Inferred, not observed directly:** from the 0 skips and that code path, 11 tests most likely wrote to and deleted from the **user's real login keychain** under services named `com.orionsystems.ServerOS.tests.<UUID>`. I did not trace which keychain was used. After the run, `security dump-keychain | grep -c com.orionsystems.ServerOS.tests` (attributes only, no `-d`) returned 0, so `tearDown` cleaned up.

What a signed run needs to exercise the data-protection path rather than the fallback:
- A `DEVELOPMENT_TEAM` and a real Apple Development identity (`CODE_SIGNING_ALLOWED=YES`, not ad-hoc `-`).
- A provisioning profile granting `application-identifier`/`keychain-access-groups`, so the probe does not get -34018.

`scripts/build-macos.sh:80–107` uses ad-hoc signing (`CODE_SIGN_IDENTITY=- CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=YES`). Under that script the sandbox entitlements are applied but data protection is still unavailable, so it too exercises the fallback. Neither configuration tests the data-protection path. I did not run a signed build: there is no team/identity on this machine to sign with, and it is out of scope for a scratch run.

## 7. Stale claims in `docs/BUILD-VERIFICATION.md` (task 7)

| Claim (line) | Today (2026-12-18) | Note |
|---|---|---|
| "Last updated: 12 September 2026" (line 7) | The file was last changed in `2a0714d` on 13 Sep, which added item 6 (psql `-u`) | Date is stale |
| "193 tests, 0 failures, 10 skipped" (lines 10, 27) | 257 executed, 0 failures, 0 skipped | The committed `test.log` from 13 Sep shows 253 tests, **1 failure, TEST FAILED**, contradicting the doc as committed |
| "The ten skips are all KeychainTests" / "`build.command` passes `CODE_SIGNING_ALLOWED=NO`" (lines 14–15) | 0 skips; Keychain falls back to the login keychain. `scripts/build-macos.sh` uses ad-hoc signing with `CODE_SIGNING_ALLOWED=YES` | Both statements are obsolete |
| "`KeychainTests` under real signing — still unverified" (line 142) | Still true, and the data-protection path is not exercised by any run on record | Still valid |
| "`.derived/Build/Products/Debug/ServerOS.app`" (line 12) | Not re-verified (I used my own derivedDataPath) | — |
| Rust, Node, MVP-workflow and `check-*.py` rows | Not re-run by Agent D; out of scope | Do not treat as current |

## 8. Findings

### D-01 — Committed build/test artifacts misrepresent the suite and came in with the infected commit
- **Description:** `test.log` and `build-errors.txt` at the repo root were committed in `2a0714d` (the payload commit). They record a failing pre-commit run (`TEST FAILED`, 253 tests, 1 failure). `docs/BUILD-VERIFICATION.md` in the same commit claims 193/0/10. Neither describes the committed code.
- **Affected component:** repo root and docs, macOS test evidence.
- **Evidence:** `git log --format='%h %ad' -- test.log build-errors.txt` → `2a0714d 2026-09-13 09:38:17`, `b3aa860`. `test.log:1203,1216`. `build-errors.txt:1,16`. Section 7 above.
- **Potential impact:** Reviewers may trust or distrust the build on false evidence. The logs also carry local absolute paths (`/Users/creator/Documents/Startups/NakaApp`).
- **Exploitability:** None directly.
- **Severity:** Low. **Confidence:** High.
- **Recommended remediation:** Remove the generated logs from git and ignore them. Regenerate `BUILD-VERIFICATION.md` from a recorded run with the command, date and toolchain.
- **Verification method:** `git ls-files | grep -E '^(test|build)\.log$|build-errors.txt'` is empty; the doc totals match an xcresult summary.
- **Status:** READY_FOR_REVIEW

### D-02 — Focus test failure on 13 Sep was a stale test expectation; test passes now but is count-based
- **Description:** See section 5. The 7-vs-6 failure came from an uncommitted earlier test that counted `"psql "`, which included `command -v psql`. Product code wraps every probe psql call in `su -s /bin/sh postgres -c`. The current test passes but compares counts, so balanced mistakes can hide an unwrapped call. It also cannot see the psql calls at lines 286 and 371.
- **Affected component:** `macos/ServerOSTests/DatabaseProvisionerTests.swift:82–91`, `macos/ServerOS/Kit/SSH/DatabaseProvisioner.swift:178–196, 283–288, 369–376`.
- **Evidence:** Full and focused runs pass. Standalone reproduction output `psql -tAqc: 6 su-switch: 6 'psql ' (space): 7`. Line shift 87→90 and suite size 28→32. Single-commit history.
- **Potential impact:** A future regression that runs psql as root over the Unix socket would fail at runtime (peer auth). It would probably not be a security hole: it fails closed.
- **Exploitability:** N/A.
- **Severity:** Informational. **Confidence:** High.
- **Recommended remediation:** The structural regression test in section 5.
- **Verification method:** The new test fails when one `query()` is replaced by a bare `psql -tAqc …` and when only `command -v psql` is present.
- **Status:** READY_FOR_REVIEW

### D-03 — Unsigned test runs write to the developer's real `~/Library/Application Support` and login keychain
- **Description:** With `CODE_SIGNING_ALLOWED=NO` the sandbox entitlement is not applied, and the app is the test host. Launching it therefore creates the app's default SwiftData store outside any container. The store has the generic name `default.store`, not namespaced to ServerOS. Keychain tests use the user's login keychain via the fallback.
- **Affected component:** `ServerOS/App/AppModel.swift:55` (`try ServerStore.makeContainer()`, i.e. on-disk default store, defined at `Kit/Persistence/ServerRecord.swift:214–219`), test-host configuration, `KeychainTests`.
- **Evidence:** `stat -f '%N born=%SB' ~/Library/Application\ Support/default.store*` → born `Dec 18 13:13:40 2026`, inside my full run (11:11:23Z–11:13:44Z = 13:11–13:13 local). `-shm` was modified 13:14:44 by the focused run. `sqlite3 -readonly '.tables'` on a scratch copy (schema only, copy deleted afterwards) shows `ZSERVERRECORD`, the ServerOS SwiftData entity. **This file was created by my test run.** Full inventory: `find ~/Library /private/var/folders/0j -newer …/agent-d/full.start \( -iname '*serveros*' -o -name 'default.store*' \)`. Apart from compiler `swift-generated-sources` temp files, it found:
  - `~/Library/Application Support/default.store{,-shm,-wal}`, created 13:13:40 by my run.
  - `~/Library/Preferences/com.orionsystems.ServerOS.plist`, created 13:13:50 by my run.
  - `/private/var/folders/0j/…/C/com.orionsystems.ServerOS`, pre-existing (born 12:23:27) and modified 13:13:41.

  I left all of these in place; none is in the repo. Keychain: section 6, 0 leftovers (writes inferred).
- **Potential impact:** Test runs mutate developer data. A generically named `default.store` in the shared Application Support folder can collide with any other unsandboxed SwiftData app using the default name. The Keychain tests depend on the user's login keychain being unlocked.
- **Exploitability:** Low; local only.
- **Severity:** Low. **Confidence:** High.
- **Recommended remediation:**
  - Give the store an explicit URL and name (e.g. `ServerOS.store`).
  - Have the app detect a test-host launch (`XCTestConfigurationFilePath`) and use an in-memory container.
  - Give the Keychain tests a dedicated temporary keychain, or always run them signed.
  - The lead/founder may delete `~/Library/Application Support/default.store{,-shm,-wal}` and `~/Library/Preferences/com.orionsystems.ServerOS.plist` created by this run, after confirming no other app uses `default.store`.
- **Verification method:** Re-run the suite and confirm no new files under `~/Library/Application Support` (`find … -newer <marker>`).
- **Status:** READY_FOR_REVIEW

### D-04 — `-skipPackagePluginValidation` in the project build script
- **Description:** `scripts/build-macos.sh:71,89,107` passes `-skipPackagePluginValidation`. This suppresses Xcode's consent prompt before running a SwiftPM build-tool plugin. No pinned package currently declares a plugin or macro (section 2), so the flag is inert today. It would silently allow plugin code from a future dependency bump to run at build time. Combined with up-to-next-major requirements, a `Package.resolved` change is enough.
- **Affected component:** `scripts/build-macos.sh` (introduced in `b3aa860`/`6f95f01`, unchanged since).
- **Evidence:** `grep -n skipPackage scripts/build-macos.sh`. The plugin/macro grep over the checkouts is empty. The 13 Sep `test.log:2` invocation used it.
- **Potential impact:** Build-time code execution from a dependency without a prompt (supply chain).
- **Exploitability:** Requires a malicious or compromised package update to be resolved.
- **Severity:** Low. **Confidence:** High.
- **Recommended remediation:** Remove the flag (and `-skipMacroValidation` if ever added). Keep `Package.resolved` committed and review its diffs. Consider exact pins for the three direct dependencies.
- **Verification method:** `grep -c skipPackagePluginValidation scripts/build-macos.sh` = 0.
- **Status:** READY_FOR_REVIEW

### D-05 — Compiler warnings that will become errors under Swift 6 mode
- **Description:** 4 distinct concurrency/deprecation warnings (section 4): `ServerSession.swift:77–79, 268`, `TerminalSession.swift:56`. There is also the Info.plist-in-Copy-Bundle-Resources project warning.
- **Affected component:** macOS app.
- **Evidence:** `full.log`; `grep -c 'warning:' full.log` = 19 lines, including duplicates and caret lines.
- **Potential impact:** They block a Swift 6 migration. The `nonisolated(unsafe)` items reflect `deinit` cancellation reasoning that should be re-checked.
- **Exploitability:** N/A.
- **Severity:** Informational. **Confidence:** High.
- **Recommended remediation:** Use `nonisolated` as suggested. Remove the redundant `await`. Write `NIOAny`-free (`writeAndFlush(_:)` with typed data). Remove Info.plist from Copy Bundle Resources.
- **Verification method:** A warning-free build log.
- **Status:** READY_FOR_REVIEW

### D-06 — Historical "10 Keychain skips" no longer reproduce; data-protection Keychain path is untested
- **Description:** See section 6. 0 skips today because of the login-keychain fallback. No recorded run has exercised `kSecUseDataProtectionKeychain = true` storage.
- **Affected component:** `Kit/Security/Keychain.swift`, `KeychainTests`.
- **Evidence:** xcresult `skippedTests 0`. All 13 KeychainTests passed in the full log. Code at `Keychain.swift:174–219`.
- **Potential impact:** The production (signed) credential-storage path is unverified.
- **Exploitability:** N/A.
- **Severity:** Informational. **Confidence:** High.
- **Recommended remediation:** Do one signed run with a team and profile, and record which keychain was used (expose `useDataProtectionKeychain` in a test assertion).
- **Verification method:** A signed xcresult showing the KeychainTests pass with the data-protection preference true.
- **Status:** BLOCKED — needs a signing identity and team on this Mac, and founder action.

## 9. Out of scope, for the lead

- `~/Library/Containers/com.orionsystems.ServerOS` exists with birth time `Dec 18 12:23:27 2026`. That is **before** my first run (13:11 local), so a sandboxed (ad-hoc or signed) ServerOS was launched on this Mac earlier today by someone or something else. That might be another agent's build. Worth reconciling, since the shipped app bundles the untrusted agent binary (P0-004).
- The 13 Sep `test.log` shows the test host making a loopback connection (`::1` "Connection refused") during the DatabaseProvisioner run. It does not reproduce today; no network errors appeared in my log apart from linkd XPC.

## 10. Summary table

| ID | Title | Severity | Confidence | Status |
|---|---|---|---|---|
| D-01 | Committed logs/docs misrepresent the test suite; added in `2a0714d` | Low | High | READY_FOR_REVIEW |
| D-02 | 13 Sep focus-test failure = stale expectation; test passes but is count-based | Informational | High | READY_FOR_REVIEW |
| D-03 | Unsigned test runs write `~/Library/Application Support/default.store` and use the login keychain | Low | High | READY_FOR_REVIEW |
| D-04 | `-skipPackagePluginValidation` in `build-macos.sh` | Low | High | READY_FOR_REVIEW |
| D-05 | Swift-6-relevant compiler warnings | Informational | High | READY_FOR_REVIEW |
| D-06 | Data-protection Keychain path never exercised; 10 skips don't reproduce | Informational | High | BLOCKED (no signing identity) |

## 11. Not verified

- A signed build/test run (no team or identity available), so the data-protection Keychain path is untested.
- The exact earlier version of `DatabaseProvisionerTests.swift` that failed on 13 Sep. It was never committed; the root cause is inferred from line numbers, suite size, the in-file comment and the reproduced counts.
- Swift 6 language mode, Release configuration, archive, and `scripts/build-macos.sh` itself (not run; it builds in-tree and would write to the repo).
- Package source integrity beyond revision SHAs matching `Package.resolved`; no review of package contents.
- The bundled agent ELF's behaviour (never executed, by design).
- All non-macOS rows of `docs/BUILD-VERIFICATION.md`.
