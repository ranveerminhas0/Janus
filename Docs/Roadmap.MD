# Roadmap

The order I'll write things in. File names come from [Modules](Modules.MD), so look there if you want to know what a file does.

Two rules:

1. Work bottom up. Don't start a step until the one before it runs.
2. Tests come first, always. Before each step I write its tests from [Tests](Tests.MD), watch them fail, and only then write the files listed here.

Each step ends with something I can run on my own, so I always know whether it worked. This isn't a promise. If a step turns out to be in the wrong place, I'll move it here before I move on.

## 0. Skeleton

Before any real code.

- [ ] Every folder from the layout in `Modules.MD`, all of them empty, each with a `.gitkeep`. Committed on its own.
- [ ] `tools/versions.lock`
- [ ] `tools/build_deps.sh` (libsodium, SQLCipher, LibTomCrypt, yyjson)
- [ ] `core/CMakeLists.txt`, one static library per module
- [ ] `.github/workflows/build.yml` and `sanitizers.yml`

Tests first: `Tests.MD`, "Step 0".

Done when: a fresh clone builds the core and runs the first test with one command, in a normal build and under the sanitizers.

Decided: two crypto libraries stays. See the note after this step list.

### Why two libraries is fine

SQLCipher needs its own crypto provider to encrypt database pages, and libsodium isn't one. I checked what SQLCipher does on Android: the community edition uses LibTomCrypt as its default provider, and OpenSSL is the alternative they leave you to build yourself. So LibTomCrypt isn't an odd choice, it's the normal one. Switching to OpenSSL would trade a small library for a big one and a harder build, and I'd still have two libraries.

What it costs:

- Two projects to watch for security fixes, and LibTomCrypt's current release (1.18.2) isn't new.
- A bit more build code.
- Some risk of reaching for the wrong library by accident.

What it doesn't cost: any security for the vault. The database key is random and comes from libsodium. LibTomCrypt only does page encryption with that key, plus SHA-1 for TOTP and breach lookups.

The rules that keep it under control:

- Our own code calls libsodium for everything cryptographic, except SHA-1.
- LibTomCrypt is only reached through wrappers in `core/src/crypto/`, never directly from other modules.
- Versions and hashes pinned in `versions.lock`, and I check for advisories on both before every release.
- No LibTomCrypt for P-256 private keys. Its elliptic-curve code sits on a general-purpose big-number library that isn't built to be constant-time. Passkeys are far off, so I'll pick a proper implementation when I get there, and `ecdsa_p256.hpp` is written as an interface so the swap is easy.

## 1. common

- [ ] `error.hpp`
- [ ] `result.hpp`
- [ ] `bytes.hpp`
- [ ] `secure_buffer.hpp` / `.cpp`
- [ ] `binary_io.hpp`
- [ ] `encoding.hpp` / `.cpp`
- [ ] `clock.hpp`
- [ ] `uuid.hpp` / `.cpp`
- [ ] `log.hpp`
- [ ] `process_hardening.hpp` / `.cpp`
- [ ] `.github/workflows/fuzz.yml`, as soon as the first fuzz target exists

Tests first: `Tests.MD`, "Step 1".

Done when: everything in `common` is green under the sanitizers, including the zero-on-free check.

## 2. crypto

Order matters here. Each file uses the one before it.

- [ ] `sodium_init.hpp` / `.cpp`
- [ ] `random.hpp` / `.cpp`
- [ ] `kdf_params.hpp`
- [ ] `argon2.hpp` / `.cpp`
- [ ] `calibrate.hpp` / `.cpp`
- [ ] `pepper_mix.hpp` / `.cpp`
- [ ] `key_wrap.hpp` / `.cpp`
- [ ] `subkey.hpp` / `.cpp`
- [ ] `recovery_key.hpp` / `.cpp`

Tests first: `Tests.MD`, "Step 2".

Done when: I can derive a KEK from a password and a pepper, wrap a random key with it, and get it back.

## 3. storage

- [ ] `file_io.hpp` / `.cpp`
- [ ] `vault_dir.hpp` / `.cpp`
- [ ] `header_store.hpp` / `.cpp`
- [ ] `sqlite_db.hpp` / `.cpp`
- [ ] `statement.hpp` / `.cpp`
- [ ] `transaction.hpp`
- [ ] `schema.hpp`
- [ ] `migrations/migration_runner.hpp` / `.cpp`
- [ ] `migrations/0001_init.sql`, and `tools/embed_sql.cmake` to bake it in

Tests first: `Tests.MD`, "Step 3".

Done when: I can open an encrypted database with a raw key, create the tables, close it, and fail to open it with the wrong key.

## 4. vault

The big one. Expect this to take the longest.

- [ ] `model/` (`entry.hpp`, `entry_type.hpp`, `field.hpp`, `tag.hpp`)
- [ ] `header.hpp` / `.cpp`
- [ ] `session.hpp` / `.cpp`
- [ ] `vault_manager.hpp` / `.cpp`, built in this order:
  1. `create`
  2. `unlock` with password and pepper
  3. `lock`
  4. `change_password`
  5. `unlock_with_recovery`
  6. `unlock_with_key` (for biometrics)
  7. `rotate_recovery_key`
- [ ] `entry_repository.hpp` / `.cpp`
- [ ] `password_history.hpp` / `.cpp`
- [ ] `access_log.hpp` / `.cpp`
- [ ] `search.hpp` / `.cpp`
- [ ] `vault_settings.hpp` / `.cpp`
- [ ] `reauth_gate.hpp` / `.cpp`
- [ ] `vault_registry.hpp` / `.cpp`, with exactly one vault for now

Tests first: `Tests.MD`, "Step 4". Write `support/vault_fixture.hpp` before anything else here.

Done when: every flow in `Flow.MD` can be run from code, with no Android anywhere.

Decided: one session or several? Build for several, allow one.

The session table is built to hold many sessions. It needs a generation counter on handles anyway, so an old handle can never reach a newer session. But v1 opens one vault at a time: unlocking a second vault locks the first.

Why this way:

- Security: fewer unlocked vaults means fewer keys sitting in memory. One is the smallest number that works.
- Long run: multiple vaults and the separate authenticator vault are both on the list. A table that can hold two sessions already exists, so those features turn a limit from 1 to 2 and don't need a rewrite.
- Cost: a few extra lines now, and I've already decided those lines are worth it.

## 5. api, bridge, and the thinnest app

The first time any of it touches a phone.

- [ ] `api/version.hpp`, `api/buffers.hpp` / `.cpp`, `api/init.cpp`
- [ ] `include/janus/janus_core.h`, then `api/janus_core.cpp`
- [ ] `bridge/CMakeLists.txt`
- [ ] `jni_errors`, `jni_handles`, `jni_convert`, `jni_core`, `jni_load`
- [ ] `core/NativeCore.kt`, `CoreDispatcher.kt`, `CoreResult.kt`, `SessionHandle.kt`, `SecretBytes.kt`, `VaultRepository.kt`
- [ ] `JanusApplication.kt`, `AppContainer.kt`, `MainActivity.kt`
- [ ] One ugly screen to create a vault, one to unlock it, one to list entries. No theme, no polish.
- [ ] `AndroidManifest.xml`, and `tools/check_manifest.py` wired into CI the same day, so the "no INTERNET" rule is enforced from the first commit

Tests first: `Tests.MD`, "Step 5". The tests for `check_manifest.py` come before the script itself.

Done when: I can create a vault on a real phone, kill the app, reopen it and unlock it.

## 6. Keystore, locking, clipboard

- [ ] `keystore/KeystoreManager.kt`
- [ ] `keystore/PepperProvider.kt`, and switch unlock to use the real pepper
- [ ] `keystore/KeystoreHealth.kt`
- [ ] `keystore/BiometricKeyStore.kt`
- [ ] `keystore/BiometricAuthenticator.kt`
- [ ] `lock/LockManager.kt`, `ScreenStateReceiver.kt`
- [ ] `lock/UnlockThrottle.kt`, `FailedUnlockTracker.kt`
- [ ] `clipboard/ClipboardHelper.kt`
- [ ] `lock/PanicLockTileService.kt`, `PanicLockReceiver.kt`

Tests first: `Tests.MD`, "Step 6".

Done when: the vault only opens on this phone, biometrics work, and it locks itself on screen off.

Decided: the clipboard clears after 15 seconds, with 10 and 30 as the other choices in settings.

A shorter window means Android is much less likely to kill the app in the middle of it. If it does, the app clears the clipboard on the next launch, and only if the contents are still what it copied. No foreground service for now. If real testing shows it matters, I add the service and change `privacy-policy.md` first, since it would add a permission.

This changes the number in `Design.MD`, `features.md`, `privacy-policy.md` and `Modules.MD` from 30 to 15.

## 7. generator, match, autofill

The step where the app becomes useful.

- [ ] `generator/`: `policy.hpp`, `charset_generator`, `wordlist` plus `tools/gen_wordlist.py`, `passphrase_generator`, `strength`
- [ ] `match/`: `public_suffix` plus `tools/gen_psl.py`, `domain`, `app_identity.hpp`, `matcher`
- [ ] `match/`: `confusables` plus `tools/gen_confusables.py`, then `lookalike`
- [ ] `autofill/`: `ViewNodeWalker`, `FieldClassifier`, `AppSignatureVerifier`, `FillRequestParser`
- [ ] `autofill/`: `AutofillPresentations`, `FillResponseBuilder`, `PhishingWarningBuilder`
- [ ] `autofill/JanusAutofillService.kt`, `AutofillAuthActivity.kt`, `SaveRequestHandler.kt`
- [ ] `res/xml/autofill_service.xml`

Tests first: `Tests.MD`, "Step 7".

Done when: I log into a real app and a real website with autofill, and a fake look-alike domain gets a warning.

The strength estimator starts as a simple pattern-aware check. I'll make it smarter only if the tests show it's not good enough.

## 8. The real UI

Now that everything underneath works, make it look right.

- [ ] `ui/theme/`, `ui/components/`, `ui/navigation/`
- [ ] `ui/onboarding/`
- [ ] `ui/unlock/`
- [ ] `ui/vault/`
- [ ] `ui/entry/`
- [ ] `ui/generator/`
- [ ] `ui/activity/`
- [ ] `ui/settings/`, including `AutofillSetupScreen` and the `AboutScreen` facts
- [ ] `res/values/strings.xml`, with no hard-coded text

Tests first: `Tests.MD`, "Step 8".

Done when: someone who isn't me can install it, set it up and use autofill without asking me anything.

## 9. Backup, import, emergency sheet

- [ ] `crypto/stream_cipher`
- [ ] `backup/backup_format.hpp`, `backup_writer`, `backup_reader`, `restore`
- [ ] `importers/csv_parser`
- [ ] `importers/importer.hpp`, `import_report.hpp`
- [ ] `importers/generic_csv`, `keepass_csv`
- [ ] `importers/json_value`, `bitwarden_json`
- [ ] `backup/BackupFileHandler.kt`
- [ ] `ui/importexport/`
- [ ] `ui/emergency/`

Tests first: `Tests.MD`, "Step 9". Every fuzz target for a parser is written before the parser.

Done when: I can export a backup, wipe the phone, restore on another one, and everything is there.

Decided: yyjson stays, and Bitwarden JSON is in v1.

I'd rather not write a JSON parser myself. A hand-written parser for untrusted files is exactly where bugs like to hide. yyjson is small, written in C, pinned in `versions.lock`, and I wrap it in `json_value.hpp` and fuzz that wrapper. It's only a better choice for security in that sense: less code of mine facing hostile input. It also means other importers and the Google Authenticator import later don't need a new decision.

## 10. Before anyone else uses it

Not new features. This is the gate.

- [ ] `memtagMode="sync"` and the hardening flags verified on a device that supports MTE
- [ ] `tools/verify_reproducible.sh` passing, then `release.yml`
- [ ] Independent security review, and I fix what it finds
- [ ] Read `privacy-policy.md` line by line against what the app really does
- [ ] Fill in the placeholders in `privacy-policy.md` and match the Play Data safety form to it
- [ ] Pick a licence and publish the source

Tests first: `Tests.MD`, "Step 10".

Done when: a stranger has tried to break it and I've answered everything they found.

## v1.x

After release, roughly in this order. Tests for each come first, from the "v1.x" part of `Tests.MD`.

1. TOTP: `crypto/hmac`, `totp/base32`, `otp`, `otpauth_uri`, `totp_service`, `0002_totp.sql`, then `ui/totp/`
2. Password health: the `audit/` files and `ui/health/`
3. Extra entry types: cards, identities, Wi-Fi with QR, secure notes
4. Several vaults, including the picker sheet
5. Authenticator vault with its own password

## Later

- Passkeys: `crypto/ecdsa_p256` (with an implementation chosen then), the `passkeys/` core files, then the `credentials/` Kotlin package (Android 14 and up)
- Breach filter: the `breach/` module, `tools/build_breach_filter.cpp`, `FilterFileLoader.kt`
- Google Authenticator import (`totp/migration_import`)
- Everything else under "Maybe" in `features.md`