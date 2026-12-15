# Tests

The rule for this project: the test comes first.

This file lists every test in the order I'll write it. It follows the same steps as [Roadmap](Roadmap.MD), and the file names come from [Modules](Modules.MD).

## How the loop works

1. Write the header with declarations only, so the test has something to compile against. Every function returns `NOT_IMPLEMENTED`.
2. Write the test. Run it. It has to fail, and it has to fail for the right reason. A test that passes before the code exists is a bad test.
3. Write the code. Run the test until it passes.
4. Clean up, run everything under ASan and UBSan, commit.

Small rules:

- One behaviour per test. The name says what it checks: `Argon2.WrongPasswordFailsToUnwrap`.
- Tests never use real Argon2 settings. Test builds define `JANUS_TEST_KDF` so vaults get created in milliseconds.
- Every bug I find later gets a test before it gets a fix.
- A parser doesn't count as written until it has a fuzz target.
- Test vectors come from the RFCs and from libsodium's own suite. I don't make up expected values by running my own code and pasting the output.

## Step 0: empty folders first

Before the first test, make every folder from the layout in `Modules.MD`, all empty, each with a `.gitkeep`. Commit that on its own as "empty skeleton". It means the structure is decided before any code can bend it.

Then the test machinery, in this order:

1. GoogleTest, added to `tools/versions.lock` and pulled in by `core/tests/CMakeLists.txt`.
2. One test that fails on purpose (`Skeleton.ThisShouldFail`). Run it, see red, then delete it. This proves the setup really reports failures.
3. One test that passes. See green.
4. A local ASan + UBSan build of the same tests, and `.github/workflows/sanitizers.yml` running it on every push.

## Step 1: common

`core/tests/`, written before `core/src/common/`.

### `test_result.cpp`
- A `Result<int>` holding a value reports ok and gives the value back.
- A `Result<int>` holding an error reports not ok and gives the code back.
- `Result<void>` works the same way.
- `JANUS_TRY` returns early with the same error code.
- Error codes keep their numeric values (a test that pins them, since Kotlin reads them).

### `test_secure_buffer.cpp`
- Allocates exactly the size asked for.
- Starts zeroed.
- Move leaves the source empty and the destination owning the memory.
- Copying doesn't compile (checked with a `static_assert`).
- The memory is zeroed when the buffer is destroyed (read the bytes through a raw pointer in a test hook, before and after).
- `random(n)` fills with different bytes on two calls.
- Zero-size buffers are legal.

### `test_binary_io.cpp`
- Round trip for u8, u16, u32, u64, little-endian.
- Length-prefixed blob round trip.
- Reading past the end returns `CORRUPT`, never reads out of bounds.
- A length prefix larger than what's left returns `CORRUPT`.
- Reader position and remaining bytes are always accurate.

### `test_encoding.cpp`
- Hex and base64url round trips.
- Known vectors from RFC 4648.
- Uppercase hex is accepted, odd-length hex is rejected.
- Invalid characters are rejected.

### `test_uuid.cpp`, `test_clock.cpp`, `test_process_hardening.cpp`
- Ids have the right shape and differ across 10,000 calls.
- The fake clock only moves when told to.
- After hardening, `prctl(PR_GET_DUMPABLE)` is 0 and the core dump limit is 0.

### `fuzz_binary_io.cpp`
- Feed random bytes through every `ByteReader` method. Must not crash or trip a sanitizer.

## Step 2: crypto

Written in the order the code will be.

### `test_sodium_init.cpp`
- Init succeeds, and calling it twice is fine.
- Calling it from several threads at once is fine.

### `test_random.cpp`
- `random_bytes` of different lengths.
- `random_uniform(n)` stays below `n`.
- Distribution check: a million draws of `random_uniform(10)` land within a sane range of each bucket.

### `test_kdf_params.cpp`
- Valid params pass.
- Memory over the cap, below the floor, passes at zero, passes over the limit: all rejected.
- Wrong salt length is rejected.
- In a test build the floor is relaxed. In a release build it isn't (compile-time check).

### `test_argon2.cpp`
- Known-answer vector from libsodium's own tests.
- Same password and salt give the same key. Different salt gives a different one.
- Empty password still works and doesn't crash.
- Output is written into a `SecureBuffer`.

### `test_calibrate.cpp`
- Result lands inside the floor and the cap.
- Result's time is close to the target, with a generous margin (CI machines are noisy).
- Reports "below floor" when the available memory is faked to be tiny.

### `test_pepper_mix.cpp`
- Same inputs, same KEK.
- Changing one byte of the pepper changes the KEK completely.
- Changing one byte of the password key changes it completely.
- Empty pepper is rejected. A missing pepper must never silently work.

### `test_key_wrap.cpp`
- Wrap then unwrap returns the same key.
- Wrong KEK fails.
- A changed byte anywhere in the ciphertext fails.
- A changed byte of the associated data fails. This is the one that protects the KDF params.
- Two wraps of the same key differ, because the nonce is random.

### `test_subkey.cpp`
- Same master and context give the same subkey.
- Different contexts give different subkeys.
- Subkey differs from the master key.

### `test_recovery_key.cpp`
- Generated keys are 256 bits and differ every time.
- Format then parse gives the original.
- A single wrong character is caught by the checksum.
- Lowercase, extra spaces and dashes are tolerated when parsing.
- Wrong length is rejected.

## Step 3: storage

### `test_file_io.cpp`
- `atomic_write` then `read_all` gives the same bytes.
- Replacing an existing file works.
- Simulated crash after the temp file is written but before the rename: the old file is intact.
- Simulated crash during the temp file write: the old file is intact.
- Missing file returns `NOT_FOUND`, not a crash.

### `test_vault_dir.cpp`
- Create a vault folder, list it, remove it.
- Two vaults get different folders.
- Removing a vault removes every file in its folder.
- A path with `..` in an id is rejected.

### `test_header_store.cpp`
- Write then read round trip.
- Writing goes through `atomic_write` (checked by crash simulation).

### `test_sqlite_db.cpp`
- Create with a key, close, reopen with the same key: data is there.
- Reopen with a wrong key: fails, with a clear error.
- Reopen with no key: fails.
- The database file contains no readable text after a distinctive string was stored. Scan the raw bytes.
- The journal file also contains no readable text.
- `secure_delete` and `foreign_keys` pragmas are on.
- The hex key string is wiped after opening (test hook).

### `test_statement.cpp`
- Bind and read every type: integer, text, blob, null.
- A bound parameter that looks like SQL is treated as data (`'; DROP TABLE entries; --`).
- Using a statement after reset works.

### `test_transaction.cpp`
- Commit keeps changes.
- Leaving scope without commit rolls back.
- An error inside a nested call rolls back the whole thing.

### `test_migrations.cpp`
- A fresh database ends up at the latest version with all tables.
- Running twice changes nothing.
- A database from a newer version is refused with `UNSUPPORTED_VERSION`.
- A migration that fails halfway leaves the database at the old version.
- Every table and column in `schema.hpp` exists after migration.

## Step 4: vault

The biggest set. These tests are really `Flow.MD` written as code.

### `support/vault_fixture.hpp`
Written first. Creates a vault in a temp folder with fast params and a fake pepper, and gives back an unlocked session. Cleans up after itself.

### `test_header.cpp`
- Serialize then parse round trip.
- Wrong magic: `CORRUPT`.
- Unknown format version: `UNSUPPORTED_VERSION`.
- Truncated at every possible length (a loop over all prefixes): always `CORRUPT`, never a crash.
- KDF params out of range are rejected before any KDF runs.
- Changing any param changes the associated data.
- Same header bytes always parse to the same structure.

### `fuzz_header.cpp`
- Random bytes into the parser. Seeded with a valid header.

### `test_session.cpp`
- A new session's handle is valid.
- After `lock`, the old handle is rejected with `LOCKED`.
- After lock and a new unlock, the old handle is still rejected (the generation counter does its job).
- `lock_all` from another thread while a call is running: no crash, no deadlock.
- The vault key is zeroed after lock (test hook).
- v1 policy: opening a second vault locks the first.

### `test_vault_manager.cpp`
Written one flow at a time, in this order.

Create:
- Creates a header and a database in the right place.
- The returned recovery key is valid and 256 bits.
- Two creates produce different salts and different wrapped keys.

Unlock with password:
- Right password and pepper opens the vault.
- Wrong password: `UNLOCK_FAILED`.
- Wrong pepper: `UNLOCK_FAILED`.
- A corrupted header gives the same `UNLOCK_FAILED`, so the caller can't tell the two apart.
- A header with weakened KDF params fails authentication and doesn't open.
- Missing pepper is an error, never a fallback.

Lock:
- After lock, entry calls return `LOCKED`.

Change password:
- The old password stops working. The new one works.
- The database file is byte-for-byte untouched.
- The recovery key still works afterwards.
- The biometric key path still works afterwards.
- A crash while writing the header leaves a vault that opens with the old password.
- The salt changes.

Unlock with recovery key:
- Works without a pepper, on a "new device" (different fake pepper).
- A typo in the recovery key is rejected before the KDF runs.
- Wrong but well-formed recovery key: `UNLOCK_FAILED`.

Unlock with key (biometric route):
- The correct vault key opens it. A wrong one doesn't.

Rotate recovery key:
- The new one works. The old one stops working.

Cross-cutting:
- Scan every file in the vault folder for the vault key bytes, the password and the recovery key. No hits.
- Two vaults never share a key.

### `test_entry_repository.cpp`
- Create, read, update, delete for each entry type.
- Unicode titles, emoji, very long notes, empty fields.
- Changing the password writes the old one to history in the same transaction.
- History keeps only the last ten.
- Deleting an entry removes its fields, tags, links and history.
- A failed write rolls everything back.
- Reading a secret field adds an access log row. Reading only the title doesn't.
- Custom fields marked hidden stay marked after a round trip.

### `test_password_history.cpp`, `test_search.cpp`
- Add, list newest first, prune.
- Search finds by title, username, link and tag.
- Search never matches on password or notes content.
- Tag and favourite filters combine correctly.
- Special characters in the query don't break the FTS syntax.
- Search results update after an edit or delete.

### `test_access_log.cpp`, `test_reauth_gate.cpp`, `test_vault_settings.cpp`, `test_vault_registry.cpp`
- Log records event, entry, source and time (using the fake clock).
- Log keeps the last 500 and drops older ones.
- A grant from the reauth gate works once, expires with the fake clock, and doesn't work for a different entry.
- An "ask every time" entry reports that it needs reauth. A normal one doesn't.
- Settings round trip with defaults when unset.
- Registry lists one vault, remembers its name, survives restart.

## Step 5: api, bridge and the thinnest app

### `test_api.cpp` (core, on the laptop)
- `janus_init` succeeds and can be called twice.
- Every API function returns an error code for a null or invalid argument, and never crashes.
- A deliberately thrown `std::bad_alloc` inside a call (test hook) comes out as an error code.
- `JanusBuf` returned by the core is zeroed by `janus_buf_free`.
- The full flow through the C API only: create, unlock, add an entry, lock, unlock, read it back.

### `test_jni_convert` (instrumented)
- A byte array goes to the core and back unchanged.
- The pinned array is zeroed after use.
- A pending JNI exception becomes an error code.

### `CoreResultTest.kt`, `SecretBytesTest.kt` (JVM)
- Every integer error code maps to the right sealed case.
- An unknown code maps to a generic error and doesn't throw.
- `use { }` zeroes the array, including when the block throws.

### `NativeCoreSmokeTest.kt` (on a phone)
- The library loads.
- Create a vault, kill the process, restart, unlock it.

### `check_manifest_test.py`
Tests for the checker itself, written before the checker:
- A manifest with `INTERNET` fails.
- A manifest with an extra permission not on the allow-list fails.
- `allowBackup="true"` fails.
- The real manifest (`USE_BIOMETRIC` only) passes.

## Step 6: Keystore, locking, clipboard

### `UnlockThrottleTest.kt`, `LockManagerTest.kt` (JVM, with a fake clock)
- Delays grow after repeated wrong passwords and reset after a correct one.
- Screen off locks immediately.
- Background timeout locks only after the timeout.
- Panic lock locks immediately from any state.
- Locking calls `lock_all` exactly once, even if triggered twice.
- Lock state changes are announced to every collector.

### `FailedUnlockTrackerTest.kt`
- Failed attempts are recorded with time and count.
- The record contains no password or hint of one.
- It survives a restart and clears once shown.

### `ClipboardHelperTest.kt`
- Copies with the sensitive flag set.
- After 15 seconds (fake clock) the clipboard is cleared.
- If the user copied something else in the meantime, it's left alone.
- On next launch, an old copy that's still on the clipboard gets cleared.
- 10, 15 and 30 are the only timeouts accepted.

### `KeystoreInstrumentedTest.kt`, `BiometricKeyStoreTest.kt` (on a phone)
- The pepper is the same on every call for the same salt, and different for a different salt.
- The key can't be exported.
- StrongBox is used when available, and the fallback is reported when it isn't.
- Deleting the Keystore key is detected as "Keystore key gone".
- Adding a new fingerprint invalidates the biometric key.
- The biometric key can't be used without a successful prompt.

## Step 7: generator, match, autofill

### `test_generators.cpp`
- Length is respected.
- Every chosen character class appears.
- No excluded characters appear.
- "Avoid look-alikes" removes `0 O 1 l I`.
- Passphrases have the right word count and separator.
- Statistical check over a large sample: no character is far more common than it should be.
- Invalid options (length zero, no classes) are rejected.

### `test_strength.cpp`
- `password` and `123456` score very low.
- A long random password scores high.
- A passphrase of four random words scores reasonably.
- Repeated patterns (`aaaaaa`, `abcabcabc`) score low.

### `test_domain.cpp`
- Lowercasing, port and path stripping.
- `login.bank.co.in` gives `bank.co.in` (multi-part suffix).
- IP addresses and `localhost` are handled without guessing.
- IDN and punycode forms of the same domain compare equal.
- Garbage input returns an error, not a crash.

### `fuzz_domain.cpp`
- Random strings into the normaliser.

### `test_matcher.cpp`
- Exact registrable domain matches.
- A subdomain of a saved domain matches.
- A different domain that ends with the saved name (`evilbank.co.in` against `bank.co.in`) doesn't.
- An app matches only when both package and certificate hash match.
- Right package with wrong certificate: no match.
- No match returns an empty list. Never a fuzzy guess.
- Multiple matches are ranked, most recently used first.

### `test_lookalike.cpp`
- `paypa1.com` and `rnicrosoft.com` are flagged.
- Cyrillic `а` swapped for Latin `a` is flagged.
- A completely different domain isn't flagged.
- The exact saved domain isn't flagged.
- The warning names the saved domain it resembles.
- A list of real known phishing look-alikes all get flagged, and a list of popular real domains gets zero false positives.

### `FieldClassifierTest.kt`, `FillRequestParserTest.kt` (JVM)
- Declared autofill hints win over heuristics.
- Input type and label heuristics find the username and password fields when hints are missing.
- Hidden, zero-size and off-screen nodes are skipped.
- Web domain and package are read correctly.
- A form with two password fields (sign-up) is recognised.
- Fixtures: saved `AssistStructure` dumps from a few real apps.

### `AutofillServiceTest.kt` (UI Automator, with a small test app)
- Unlocked vault with a match: a suggestion appears and fills.
- Locked vault: the unlock screen appears, then fills after unlocking.
- No match: nothing is offered.
- Look-alike domain: the warning appears and no credentials do.
- Save request: the edit screen opens pre-filled and nothing is saved until the user confirms.

## Step 8: the real UI

### Compose tests, per screen
- `UnlockScreen`: wrong password shows the error, the delay is shown, biometric button appears only when set up.
- `CreatePasswordScreen`: weak password shows the warning, mismatched confirmation blocks continuing.
- `RecoveryKeyScreen`: can't continue until the user confirms they saved it.
- `EntryEditScreen`: required fields enforced, hidden fields hide again after ten seconds.
- `VaultListScreen`: search filters, empty state shows when there are no entries.
- Every sensitive screen sets `FLAG_SECURE` and every other screen doesn't.
- Navigation: a lock event from any screen ends up on the unlock screen.
- Accessibility: every control has a content description, and screens work at 200% font size.

## Step 9: backup, import, emergency sheet

### `test_stream_cipher.cpp`
- Round trip for empty, one-chunk and many-chunk data.
- A flipped byte anywhere fails.
- Truncating at a chunk boundary fails (the final tag is missing).
- Reordering chunks fails.

### `test_backup_roundtrip.cpp`
- Export, restore on a "new device" (different pepper, fresh directory): every entry is there.
- Wrong passphrase fails.
- Truncated and reordered files fail.
- A backup of an empty vault works.
- The backup file contains no readable text.
- Two exports of the same vault differ (random salt and nonces).

### `fuzz_backup_reader.cpp`
- Random bytes and mutated valid backups.

### `test_csv_parser.cpp`
- Quoted fields, embedded commas and newlines, escaped quotes.
- A byte-order mark at the start.
- `\r\n` and `\n` line endings.
- Ragged rows don't crash.
- A giant single field doesn't blow up memory.

### `fuzz_csv.cpp`

### `test_importers.cpp`
One real export from each app, kept in `core/tests/data/`:
- Bitwarden JSON: logins, notes, cards, folders become tags, custom fields.
- KeePass CSV.
- Chrome and Firefox CSV through `generic_csv`.
- Duplicate rows are reported as duplicates.
- Bad rows are skipped and reported with a reason, and the report never contains the secret.
- An empty file gives an empty report.

### `fuzz_bitwarden_json.cpp`
- Random and mutated JSON.

### `BackupFileHandlerTest.kt`
- Export and import work through the system file picker with no storage permission.
- Cancelling the picker is handled quietly.

### `EmergencySheet` tests
- The sheet contains the recovery key in the same format the parser accepts. Round trip: print text then parse it.
- It never writes to shared storage.

## Step 10: before anyone else uses it

Cross-cutting tests that don't belong to one module. They run in CI on every commit.

- No plaintext on disk. Create a vault with distinctive strings in every field, then scan every file in app storage, including the journal and temp files. Zero hits.
- No secrets in logs. Run the whole core test suite in a debug build with logging on and search the output for the test passwords.
- Key scrub, best effort. After lock, scan the process memory (on the host, through `/proc/self/mem`) for the vault key bytes.
- Manifest check on every build (`check_manifest.py`).
- Dependency check: every archive matches `versions.lock`.
- Reproducible build: two clean builds produce identical output.
- Long fuzz run overnight on every target. A crash fails the build.
- On-device: MTE build runs the whole instrumented suite with tagging on.
- Argon2 calibration on an old, cheap phone: either it meets the floor or the app shows the warning.

## v1.x: tests before the code

### totp
- `test_base32.cpp`: RFC 4648 vectors, lowercase, spaces, missing padding, bad characters.
- `test_hmac.cpp`: RFC 2202 vectors for SHA-1, RFC 4231 for SHA-256 and SHA-512.
- `test_otp.cpp`: RFC 4226 Appendix D (HOTP), RFC 6238 Appendix B (TOTP) for all three algorithms, 6 and 8 digits, 30 and 60 second periods, and the edges of a period (code changes exactly on the boundary).
- `test_otpauth_uri.cpp`: issuer, label, algorithm, digits, period, percent-encoding, missing secret, bad values. Round trip build then parse.
- `fuzz_otpauth_uri.cpp`.
- `test_totp_service.cpp`: code and seconds remaining, using the fake clock.
- `TotpViewModelTest.kt`, `AddTotpSheetTest`: paste a key, paste a link, pick a QR screenshot.

### audit
- `test_reuse_check.cpp`: two entries with the same password are flagged, near-identical ones aren't, and the report contains no passwords.
- `test_weak_check.cpp`, `test_age_check.cpp` (fake clock).

### Several vaults and extra entry types
- Two vaults open one after the other with separate keys, and the "max open sessions" setting is respected.
- A card, an identity and a Wi-Fi entry round trip. The Wi-Fi QR code content is checked against the standard format.

## Later

- Passkeys: WebAuthn test vectors for authenticator data and signatures, CBOR and COSE encoding vectors, signature counter increments, and an instrumented test against a real Credential Manager request on Android 14.
- Breach filter: no false negatives for every inserted hash, measured false positive rate on a million random hashes, corrupt filter header rejected.