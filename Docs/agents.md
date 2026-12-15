# Agents

Instructions for AI agents and contributors working on Janus. Read this before you touch code.

## What this project is

Janus is an Android password manager. The repo currently holds docs only. No code is written yet.

Three parts:

- `core/`: C++20 engine. Vault logic, crypto (libsodium), storage (SQLCipher), backup, import, matching.
- `bridge/`: JNI glue. Type conversion and error mapping only.
- `app/`: Kotlin and Compose. UI, ViewModels, autofill, Keystore, biometrics, clipboard.

## Read the docs first

Open these files in `Docs/` before you change anything:

| File | Covers |
|---|---|
| `Readme.md` | Reading order and short summary |
| `features.md` | What is in v1, what is planned, what is refused |
| `Architecture.MD` | Layers, boundary rules, threading, build and hardening |
| `Design.MD` | Threat model, key hierarchy, crypto choices |
| `Flow.MD` | Step-by-step behaviour of each operation |
| `Modules.MD` | Every module and file with its job. This is the map |
| `Roadmap.MD` | Build order and decisions already made |
| `Tests.MD` | Test plan, in the same order as the roadmap |
| `privacy-policy.md` | What is promised to users. Treat as a contract |

If a file name changes in code, change it in `Modules.MD`. A wrong map is worse than none.

## Hard rules

Never break these.

1. No feature sends vault data off the phone. The app has no `INTERNET` permission. Never add it.
2. Any change to what the app can access updates `privacy-policy.md` before it ships.
3. The core never calls an Android API. Kotlin passes in what the core needs.
4. The vault key never leaves the core. Kotlin gets an opaque session handle (`long`) only.
   - Two short-lived exceptions: the biometric unlock path (`unlock_with_key`) and the pepper (`HMAC(keystore_key, salt)` passed to `unlock`). Zero the bytes at once.
5. Secrets cross JNI as byte arrays, never as `String`. Zero them when done.
6. No C++ exception crosses JNI. Core returns error codes. The bridge maps them to Kotlin results.
7. The bridge has no logic. An `if` that is not about types belongs in the core.
8. Secrets in the core live in `SecureBuffer`, never `std::string` or `std::vector`. Secrets in Kotlin live in `SecretBytes`, never `String`.
9. No SQL built from strings. Use prepared statements.
10. A wrong password and a corrupted header both return `UNLOCK_FAILED`. Do not make them distinguishable.
11. No fuzzy autofill match. No match means an empty list. App match needs package and signing certificate hash.
12. Argon2id takes about one second. Never run it on the main thread. Never use real Argon2 params in tests.
13. Logging accepts literals and integers only. No secrets in logs. Logging is off in release builds.

## Conventions

C++:

- Namespace `janus`, one sub-namespace per module.
- `snake_case` files. Public headers in `include/janus/<module>/`. `src/` is private.
- No exceptions. Return `Result<T>`. Use the `JANUS_TRY` macro to bail out early.
- A module includes only headers from modules below it in the diagram in `Modules.MD`. Each module is its own static library, so a bad include fails to link.
- Tests are `test_*`, fuzz targets are `fuzz_*`.
- Error codes in `core/src/common/error.hpp` are stable integers. Kotlin reads them. Do not renumber.

Kotlin:

- Package root `app.janus`.
- One screen is one `Screen` composable plus one `ViewModel`.
- No DI library. `AppContainer` wires everything by hand.
- Every core call goes through `CoreDispatcher` (single-threaded).
- All user-facing text lives in `res/values/strings.xml`. Nothing hard-coded.
- `NativeCore.kt` is the only file that calls native code. Everything else goes through `VaultRepository`.

cryptography requirments:

- Never invent cryptographic primitives or make any custom encryption schemas.
- Use only established, documented algorithms and authenticated encryption.
- Never downgrade cryptographic parameters silently.

For changes involving cryptography, authentication, recovery, JNI, storage or session management:

- Review the relevant threat-model assumption in [Design.md](Design.MD)
- Review the operation flow in [Flow.md](Flow.MD)
- add tests for both sucessfull and adversarial inputs.
- document any change to security assumption.
- do not silently introduce new trust assumption.

## Workflow

The project rule: the test comes first.

1. Write the header with declarations only, returning `NOT_IMPLEMENTED`.
2. Write the test from `Tests.MD`. Run it. It must fail for the right reason.
3. Write the code until the test passes.
4. Run the suite under ASan and UBSan. Commit.

Other rules:

- Work bottom up in the order of `Roadmap.MD`. Do not start a step before the one before it runs.
- Every parser of untrusted bytes needs a fuzz target before it counts as written.
- Test vectors come from RFCs and libsodium's own suite. Never paste values from your own code.
- Test builds define `JANUS_TEST_KDF` so KDF params can be tiny. Release builds do not compile that branch.
- Every bug found later gets a test before the fix.
- `tools/check_manifest.py` must pass. It fails the build on `INTERNET`, an extra permission, or `allowBackup="true"`.
- Dependency versions and hashes are pinned in `tools/versions.lock`. Nothing is fetched at build time.

## Check before you finish

- Does the change keep the boundary rules?
- Does any secret touch a `String`, a log, or disk in plaintext?
- Does a changed name or behaviour match `Modules.MD`, `Flow.MD`, `Design.MD`, `Tests.MD`, and `Roadmap.MD`?
- If the change touches permissions or data access, is `privacy-policy.md` still true?

If you find a doc that contradicts the code, stop and report it. Do not pick one silently.

## Decisions already made

Do not reopen these without asking the owner.

- Two crypto libraries stay: libsodium plus LibTomCrypt (for SQLCipher, SHA-1, and TOTP HMAC). LibTomCrypt is reached only through wrappers in `core/src/crypto/`, never directly. No LibTomCrypt for P-256 keys.
- yyjson is used for Bitwarden JSON import, wrapped in `json_value.hpp` and fuzzed.
- One open vault at a time in v1. Unlocking a second vault locks the first. The session table is still built to hold several.
- Clipboard clears after 15 seconds. Settings offer 10, 15 and 30. No foreground service for now.
- SQLCipher uses rollback journal. WAL stays off until profiling asks for it.
- ABIs: `arm64-v8a` and `x86_64`.
- Recovery key is mandatory at setup. If both master password and recovery key are lost, the vault is gone. Do not add a backdoor.
- Not planned: cloud account, telemetry, Accessibility-service autofill, browser extension, desktop app, anything sold as AI.
