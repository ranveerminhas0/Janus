# Modules

Every module in Janus, every file inside it, and what each one is for. Nothing here is written yet. This is the map I want before I start, so I don't end up inventing the layout halfway through a Tuesday night.

If a file name here changes while coding, change it here too. A wrong map is worse than none.

Other docs worth having open next to this one: [Architecture](Architecture.MD) for the rules between layers, [Design](Design.MD) for the crypto, [Flow](Flow.MD) for behaviour, [Features](features.md) for what's in scope.

## Contents

- [The big picture](#the-big-picture)
- [Conventions](#conventions)
- [Repo layout](#repo-layout)
- [core: the C++ engine](#core-the-c-engine)
- [bridge: JNI](#bridge-jni)
- [app: Kotlin and Compose](#app-kotlin-and-compose)
- [Tests, fuzzing and tools](#tests-fuzzing-and-tools)
- [Build and CI](#build-and-ci)
- [Order I'll build things in](#order-ill-build-things-in)
- [Things I haven't settled](#things-i-havent-settled)

## The big picture

Three layers and a pile of platform code. The arrows point from caller to callee, and nothing points back up.

```mermaid
flowchart TB
    subgraph APP["app (Kotlin)"]
        UI["ui: Compose screens"]
        VM["viewmodels"]
        AF["autofill"]
        CRED["credentials (passkeys)"]
        KS["keystore + biometrics"]
        LOCK["lock manager"]
        CLIP["clipboard"]
        FILES["backup file access"]
    end
    subgraph BR["bridge (JNI)"]
        JNI["jni glue"]
    end
    subgraph CORE["core (C++20)"]
        API["api: flat C interface"]
        VAULT["vault"]
        TOTP["totp"]
        GEN["generator"]
        MATCH["match"]
        AUDIT["audit"]
        BACKUP["backup"]
        BREACH["breach"]
        PASSKEY["passkeys"]
        CRYPTO["crypto"]
        STORAGE["storage"]
        COMMON["common"]
    end
    UI --> VM
    AF --> VM
    CRED --> VM
    VM --> JNI
    KS --> VM
    LOCK --> VM
    JNI --> API
    API --> VAULT
    API --> TOTP
    API --> GEN
    API --> MATCH
    API --> AUDIT
    API --> BACKUP
    API --> BREACH
    API --> PASSKEY
    VAULT --> CRYPTO
    VAULT --> STORAGE
    BACKUP --> VAULT
    PASSKEY --> CRYPTO
    TOTP --> CRYPTO
    GEN --> CRYPTO
    CRYPTO --> COMMON
    STORAGE --> COMMON
```

The part people trip over: the core never talks to Android, and Kotlin never holds the vault key. Anything that needs the OS (Keystore, biometrics, clipboard, file picker) lives in the app and hands the core plain bytes or a file descriptor.

## Conventions

So I don't argue with myself later.

C++:

- Namespace `janus`, with one sub-namespace per module (`janus::crypto`, `janus::vault`).
- Files are `snake_case`. Headers end in `.hpp`, sources in `.cpp`.
- Public headers sit in `include/janus/<module>/`. Anything in `src/` is private to the module.
- No exceptions in core code. Functions return `Result<T>`, a small type I write myself, because `std::expected` is C++23.
- Secrets live in `SecureBuffer`, never in `std::string` or `std::vector`.
- A module only includes headers from modules below it in the diagram above.
- Names starting `test_` are tests, `fuzz_` are fuzz targets.

Kotlin:

- Package root is `app.janus`.
- One screen is one `Screen` composable plus one `ViewModel`.
- No dependency injection library. A hand-written `AppContainer` builds everything. The app is small enough.
- Secrets are `SecretBytes`, which zero themselves on `close()`. Never a `String`.
- Coroutines everywhere. Every call into the core goes through `CoreDispatcher`.

Error codes live in `core/src/common/error.hpp` and cross the bridge as integers. A few that show up all over the docs: `OK`, `UNLOCK_FAILED`, `LOCKED`, `NOT_FOUND`, `CORRUPT`, `UNSUPPORTED_VERSION`, `IO_ERROR`, `INVALID_ARGUMENT`.

## Repo layout

```
janus/
  Docs/                      these docs
  core/                      C++20 engine
    include/janus/           public headers, one folder per module
    src/                     implementation
    tests/                   unit tests
    fuzz/                    fuzz targets
    CMakeLists.txt
  bridge/                    JNI glue
  app/                       Android app (Kotlin)
    src/main/java/app/janus/
    src/main/res/
    src/test/                JVM unit tests
    src/androidTest/         on-device tests
  third_party/               libsodium, SQLCipher, LibTomCrypt, yyjson
  tools/                     code generators and build scripts
  .github/workflows/         CI
```

## core: the C++ engine

Twelve modules. Seven of them are what v1 actually needs: `common`, `crypto`, `storage`, `vault`, `generator`, `match` and `backup`, plus the `api` on top. The rest (`totp`, `audit`, `breach`, `passkeys`) come after, but the folders and boundaries are planned now so they slot in without surgery.

Build order inside `core/` is bottom up: `common`, then `crypto` and `storage`, then everything else.

### common

The boring bits everyone needs. Phase: v1.

```mermaid
flowchart LR
    error --> result
    result --> bytes
    secure_buffer --> bytes
    binary_io --> bytes
    encoding --> bytes
    clock
    uuid --> secure_buffer
    log
    process_hardening
```

| File | What it does |
|---|---|
| `error.hpp` | The error code enum and `to_string`. Codes are stable integers because Kotlin reads them. |
| `result.hpp` | `Result<T>` and `Result<void>`, plus a `JANUS_TRY` macro to bail out early. |
| `bytes.hpp` | `ByteSpan` and `MutableByteSpan` aliases over `std::span<uint8_t>`, and a constant-time compare wrapping `sodium_memcmp`. |
| `secure_buffer.hpp` / `.cpp` | Move-only buffer on top of `sodium_malloc`. Locked in RAM, guard pages around it, zeroed when it dies. Every key, password and plaintext secret sits in one of these. |
| `binary_io.hpp` | `ByteReader` and `ByteWriter` for little-endian numbers and length-prefixed blobs, with bounds checks on every read. Header and backup parsers use it, and the fuzzers beat on it. |
| `encoding.hpp` / `.cpp` | Hex and URL-safe base64. Base32 lives in `totp`, since only OTP needs it. |
| `uuid.hpp` / `.cpp` | Random version 4 ids for entries and vaults. |
| `clock.hpp` | A tiny `Clock` interface with a system clock and a fake one for tests. TOTP and the access log take a clock instead of reading time themselves. |
| `log.hpp` | Debug-only logging that compiles to nothing in release. It accepts string literals and integers only, so it can't be handed a secret by accident. |
| `process_hardening.hpp` / `.cpp` | Turns off core dumps (`prctl(PR_SET_DUMPABLE, 0)` and `RLIMIT_CORE` to zero). Called once at start-up. |

### crypto

Thin wrappers over libsodium, plus a few primitives libsodium doesn't have. The wrappers are there so the rest of the code never calls `crypto_*` functions directly, which makes it easy to review. Phase: v1, except where marked.

```mermaid
flowchart LR
    sodium_init --> random
    random --> kdf_params
    kdf_params --> argon2
    argon2 --> calibrate
    argon2 --> pepper_mix
    pepper_mix --> key_wrap
    key_wrap --> subkey
    key_wrap --> recovery_key
    random --> stream_cipher
    hmac --> ecdsa_p256
```

| File | What it does |
|---|---|
| `sodium_init.hpp` / `.cpp` | Calls `sodium_init()` once, thread-safely, and returns an error if it fails. Everything else in the module asserts this ran. |
| `random.hpp` / `.cpp` | `random_bytes` and an unbiased `random_uniform(n)`. The generator and ids use the second one. |
| `kdf_params.hpp` | The `KdfParams` struct (version, memory, passes, salt) and its validation. A header from disk is untrusted, so memory and passes are range-checked before Argon2 runs. Otherwise a tampered file could ask for 64 GiB and kill the app. |
| `argon2.hpp` / `.cpp` | Argon2id through `crypto_pwhash`, producing the password key. |
| `calibrate.hpp` / `.cpp` | The first-run benchmark. Aims for about one second, with the floor of 128 MiB and 3 passes and the 512 MiB cap from the design doc. Reports when the phone can't meet the floor. |
| `pepper_mix.hpp` / `.cpp` | Combines the Argon2 output with the hardware pepper using keyed BLAKE2b, giving the KEK. |
| `key_wrap.hpp` / `.cpp` | Wrap and unwrap a 32-byte key with XChaCha20-Poly1305. Takes associated data, so header version and KDF params are authenticated. |
| `subkey.hpp` / `.cpp` | `crypto_kdf` wrappers. An enum of contexts (`dbkey`, `backup`, and so on) keeps the context strings in one place. |
| `recovery_key.hpp` / `.cpp` | Makes the 256-bit recovery key and formats it for humans: grouped in fours, with a checksum so a typo gets caught before the app tries to unlock. Also parses it back. |
| `stream_cipher.hpp` / `.cpp` | `crypto_secretstream_xchacha20poly1305` wrapper for backup files, so large files encrypt in chunks. |
| `hmac.hpp` / `.cpp` | HMAC-SHA1, SHA-256 and SHA-512 for TOTP. libsodium has no SHA-1, so that one comes from LibTomCrypt, which is in the tree anyway for SQLCipher. Phase: v1.x. |
| `ecdsa_p256.hpp` / `.cpp` | P-256 key generation and signing for passkeys, also from LibTomCrypt. libsodium doesn't do P-256. Phase: later. |

### storage

Everything that touches disk. It knows nothing about what an "entry" means. It opens databases, runs SQL and writes files safely. Phase: v1.

```mermaid
flowchart LR
    vault_dir --> file_io
    header_store --> file_io
    sqlite_db --> statement
    statement --> transaction
    migration_runner --> sqlite_db
    migration_runner --> schema
```

| File | What it does |
|---|---|
| `sqlite_db.hpp` / `.cpp` | RAII wrapper around the SQLCipher handle. Opens with the raw 256-bit key, which SQLCipher takes as a `x'...'` hex string. That string is built in a `SecureBuffer` and wiped right after. Also sets the pragmas: foreign keys on, `secure_delete` on, rollback journal (WAL stays off until profiling asks for it). |
| `statement.hpp` / `.cpp` | Prepared statements with typed bind and column helpers. No string-built SQL anywhere. |
| `transaction.hpp` | A scope guard. Rolls back unless you commit. |
| `schema.hpp` | Table and column names as constants, so a typo is a compile error. |
| `migrations/migration_runner.hpp` / `.cpp` | Reads `schema_version`, applies the missing migrations in order, inside one transaction each. Refuses to open a database from a newer app version. |
| `migrations/0001_init.sql` | The first schema, described below. |
| `migrations/0002_totp.sql` | TOTP secrets table. Phase: v1.x. |
| `migrations/0003_passkeys.sql` | Passkeys table. Phase: later. |
| `file_io.hpp` / `.cpp` | `atomic_write` (temp file, `fsync`, rename, `fsync` the directory), `read_all`, best-effort `secure_delete`. The header and every backup go through this. |
| `vault_dir.hpp` / `.cpp` | The on-disk layout: `vaults/<id>/vault.hdr`, `vault.db`, and `bio.blob` (written by Kotlin). Creates, lists and removes vault folders. |
| `header_store.hpp` / `.cpp` | Reads and writes `vault.hdr` as raw bytes, always atomically. Parsing is the `vault` module's job. |

Tables in `0001_init.sql`:

| Table | Holds |
|---|---|
| `vault_meta` | schema version, creation time, the vault's own id |
| `entries` | one row per item: type, title, username, password, notes, favourite, timestamps |
| `entry_fields` | custom fields, with a flag for "hide this value" |
| `entry_links` | websites and Android packages (with signing certificate hash) an entry applies to |
| `tags`, `entry_tags` | tags and the many-to-many join |
| `password_history` | old passwords with the date they were replaced |
| `access_log` | copy, fill, reveal and export events |
| `settings` | per-vault settings |
| `entries_fts` | FTS5 index over titles, usernames, links and tags. Never over passwords or notes. |

The whole file is encrypted by SQLCipher, so none of this is readable without the vault key. The search index lives inside the same encrypted file.

### vault

The heart of the thing. This module turns "a password and some files" into "an unlocked session with entries you can read and write." Phase: v1.

```mermaid
flowchart TB
    vault_registry --> vault_manager
    vault_manager --> header
    vault_manager --> session
    session --> entry_repository
    entry_repository --> password_history
    entry_repository --> search
    entry_repository --> access_log
    session --> reauth_gate
    session --> vault_settings
    entry_repository --> model
```

| File | What it does |
|---|---|
| `header.hpp` / `.cpp` | The `VaultHeader` struct: magic, format version, KDF params, salt, wrapped vault key, wrapped recovery copy. Parses with `ByteReader`, serializes with `ByteWriter`, and builds the associated data that authenticates the version and params. |
| `vault_manager.hpp` / `.cpp` | The big one. `create`, `unlock` (password plus pepper), `unlock_with_key` (the biometric route), `unlock_with_recovery`, `change_password`, `rotate_recovery_key`, `destroy`. Runs Argon2id, mixes the pepper, unwraps the vault key, derives the database key, opens SQLCipher. This is where most of `Flow.MD` actually happens. |
| `session.hpp` / `.cpp` | One unlocked vault: the vault key in a `SecureBuffer`, the open database, the last-activity time. A `SessionTable` maps the opaque handles Kotlin holds to sessions, with a generation counter so a stale handle can't reach a new session. `lock_all()` zeroes everything and can be called from any thread. |
| `model/entry.hpp` | The entry struct and its parts. |
| `model/entry_type.hpp` | Login, secure note, payment card, identity, Wi-Fi. TOTP-only items come later. |
| `model/field.hpp` | Custom field: name, value, hidden or not. |
| `model/tag.hpp` | Tag id and name. |
| `entry_repository.hpp` / `.cpp` | Create, read, update, delete and list. Notices a password change and writes the old one to history in the same transaction. Records reads of secret fields in the access log. |
| `password_history.hpp` / `.cpp` | Add, list and prune history. Keeps the last ten per entry by default. |
| `search.hpp` / `.cpp` | Runs FTS5 queries, plus the tag and favourite filters. |
| `access_log.hpp` / `.cpp` | `record(event, entry, source)`, `list`, `prune`. The source is the calling package for autofill and empty for in-app actions. Keeps the last 500 events by default. |
| `reauth_gate.hpp` / `.cpp` | The "ask every time" check. The core says whether an entry needs fresh authentication. Kotlin does the fingerprint prompt, then asks the gate for a short-lived grant (30 seconds) that covers one reveal or fill. |
| `vault_registry.hpp` / `.cpp` | Lists the vaults on the phone for the picker screen. Vault names are stored unencrypted in a small registry file, because the picker has to show them before anything is unlocked. Anyone who wants a private name can call the vault "Vault 2". Phase: v1.x, though v1 uses it with exactly one vault. |
| `vault_settings.hpp` / `.cpp` | Typed settings stored inside the vault (lock timeout, "ask every time" defaults, clipboard timeout). |

### generator

Passwords and passphrases. Phase: v1.

```mermaid
flowchart LR
    policy --> charset_generator
    policy --> passphrase_generator
    wordlist_data --> wordlist
    wordlist --> passphrase_generator
    charset_generator --> strength
    passphrase_generator --> strength
```

| File | What it does |
|---|---|
| `policy.hpp` | `GeneratorOptions`: length, which character classes, avoid look-alikes (`0 O 1 l`), exclusions, passphrase word count and separator. Plus validation. |
| `charset_generator.hpp` / `.cpp` | Random character passwords. Uses `random_uniform`, never `rand() % n`, and guarantees one of each chosen class without making the layout predictable. |
| `passphrase_generator.hpp` / `.cpp` | Picks words from the list, with optional capitalisation and a number. |
| `wordlist.hpp` | Interface over the embedded list. |
| `wordlist_data.cpp` | Generated, not hand-edited. The EFF large list (7,776 words) built by `tools/gen_wordlist.py`. |
| `strength.hpp` / `.cpp` | Estimates strength for the bar in the UI and for the health audit. See "Things I haven't settled". |

### match

Decides which saved entries belong to the screen the user is looking at, and whether that screen looks like a fake. Pure logic with no I/O, which makes it very testable. Phase: v1.

```mermaid
flowchart LR
    public_suffix_data --> public_suffix
    public_suffix --> domain
    confusables --> lookalike
    domain --> matcher
    app_identity --> matcher
    domain --> lookalike
    matcher --> lookalike
```

| File | What it does |
|---|---|
| `domain.hpp` / `.cpp` | Normalises a host or URL: lowercase, strip port and path, handle IDN, and find the registrable domain (`login.bank.co.in` gives `bank.co.in`). |
| `public_suffix.hpp` | Lookup against the Public Suffix List. |
| `public_suffix_data.cpp` | Generated by `tools/gen_psl.py` and refreshed before each release. |
| `app_identity.hpp` | `AppIdentity`: package name, signing certificate SHA-256, and web domain if the autofill source gave one. |
| `matcher.hpp` / `.cpp` | Given an `AppIdentity`, returns matching entries, ranked. Domain matches compare registrable domains. App matches need both package and certificate hash. No match returns an empty list and never a fuzzy guess. |
| `confusables.hpp` / `.cpp` | A small table of characters that look alike (Cyrillic `а` and Latin `a`, `rn` and `m`, `0` and `o`). |
| `lookalike.hpp` / `.cpp` | Compares the current domain to every saved domain using edit distance plus the confusables table. If it's close but not equal, returns a warning naming the saved domain it resembles. |

### audit

The offline password health check. Phase: v1.x.

```mermaid
flowchart LR
    health_audit --> reuse_check
    health_audit --> weak_check
    health_audit --> age_check
    reuse_check --> report
    weak_check --> report
    age_check --> report
```

| File | What it does |
|---|---|
| `health_audit.hpp` / `.cpp` | Runs the checks over an open session and builds one report. |
| `reuse_check.cpp` | Finds passwords used on more than one entry. Compares keyed hashes made with a random key that exists only for this run, so no second plaintext copy of the passwords ever sits in memory. |
| `weak_check.cpp` | Flags passwords the `generator` strength estimator scores low. |
| `age_check.cpp` | Flags passwords unchanged for longer than a chosen number of days. |
| `report.hpp` | The report: entry ids and reasons. Never contains a password. |

### totp

Authenticator codes. Phase: v1.x.

```mermaid
flowchart LR
    base32 --> otpauth_uri
    otpauth_uri --> totp_service
    otp --> totp_service
    hmac_crypto["crypto/hmac"] --> otp
    migration_import --> otpauth_uri
```

| File | What it does |
|---|---|
| `base32.hpp` / `.cpp` | RFC 4648 base32 decode and encode. Tolerant of spaces, lowercase and missing padding, since setup keys get pasted from all over. |
| `otp.hpp` / `.cpp` | HOTP and TOTP per RFC 4226 and 6238: SHA-1, SHA-256, SHA-512, 6 to 8 digits, any period. Tested against the RFC test vectors. |
| `otpauth_uri.hpp` / `.cpp` | Parses and builds `otpauth://` links: issuer, label, algorithm, digits, period, counter. |
| `totp_service.hpp` / `.cpp` | Reads the secret from the open session, returns the current code and seconds remaining. Takes a `Clock`. |
| `migration_import.hpp` / `.cpp` | Reads Google Authenticator's `otpauth-migration://` export format (protobuf inside base64). Phase: later. |

### backup

Encrypted backups and imports from other managers. Phase: v1.

```mermaid
flowchart TB
    backup_format --> backup_writer
    backup_format --> backup_reader
    backup_reader --> restore
    importer --> bitwarden_json
    importer --> keepass_csv
    importer --> generic_csv
    csv_parser --> keepass_csv
    csv_parser --> generic_csv
    json_value --> bitwarden_json
    importer --> import_report
```

| File | What it does |
|---|---|
| `backup_format.hpp` | The file layout: magic, format version, KDF params, salt, then secretstream chunks. Separate from the vault header because backups use their own passphrase and have to restore on a different phone. |
| `backup_writer.hpp` / `.cpp` | Derives a key from the chosen passphrase with Argon2id, then streams the vault out chunk by chunk to a file descriptor. |
| `backup_reader.hpp` / `.cpp` | Verifies and decrypts a backup, rejecting truncated or reordered files (secretstream's final tag matters here). |
| `restore.hpp` / `.cpp` | Builds a new vault from a backup. Merge into an existing vault comes later. |
| `importers/importer.hpp` | Interface every importer implements: take bytes, return entries and a report. |
| `importers/bitwarden_json.cpp` | Bitwarden's unencrypted JSON export. |
| `importers/keepass_csv.cpp` | KeePass and KeePassXC CSV. |
| `importers/generic_csv.cpp` | Any CSV with a column mapping. Has presets for Chrome and Firefox exports. |
| `importers/csv_parser.hpp` / `.cpp` | RFC 4180 CSV with quoted fields, embedded newlines and a byte-order mark. Written by hand because it's small and gets fuzzed. |
| `importers/json_value.hpp` | A thin wrapper over yyjson so importers don't touch it directly. |
| `importers/import_report.hpp` | Counts of imported, skipped and failed rows, with reasons. Never includes field contents, because the report can end up in a bug report. |

### breach

Check passwords against a leaked-password filter the user loads themselves. No network. Phase: later.

```mermaid
flowchart LR
    filter_format --> bloom_filter
    bloom_filter --> breach_checker
```

| File | What it does |
|---|---|
| `filter_format.hpp` | Header of the filter file: magic, version, number of hash functions, size in bits. |
| `bloom_filter.hpp` / `.cpp` | Memory-maps the filter from a file descriptor and answers "maybe in the set" or "definitely not". |
| `breach_checker.hpp` / `.cpp` | Hashes a password and queries the filter. Published leak lists are keyed by SHA-1, so the filter is too. That's only a lookup key and not a security use of SHA-1. |

### passkeys

Passkey storage and the WebAuthn parts that don't need Android. Phase: later, Android 14 and up.

```mermaid
flowchart LR
    ecdsa_crypto["crypto/ecdsa_p256"] --> cose_key
    cbor_writer --> cose_key
    cose_key --> webauthn
    cbor_writer --> webauthn
    passkey_record --> passkey_store
    webauthn --> passkey_store
```

| File | What it does |
|---|---|
| `passkey_record.hpp` | The stored passkey: credential id, relying party id, user handle, private key, signature counter. |
| `passkey_store.hpp` / `.cpp` | Saves and loads passkeys from the open session. |
| `webauthn.hpp` / `.cpp` | Builds authenticator data and attestation objects, makes signatures, hashes the relying party id. |
| `cbor_writer.hpp` / `.cpp` | A minimal CBOR encoder. Only the parts WebAuthn needs. |
| `cose_key.hpp` / `.cpp` | Encodes the public key in COSE format. |

The private key can't live in Android Keystore, since Keystore keys can't be exported and the vault has to be portable through backups. So the core generates and holds P-256 keys itself. That's why `ecdsa_p256` is in `crypto`.

### api

The only door into the core. A flat C interface, so the bridge doesn't need to know about C++ types and other platforms can bind to it later. Phase: v1, growing as modules arrive.

```mermaid
flowchart LR
    janus_core_h["janus_core.h"] --> janus_core_cpp["janus_core.cpp"]
    init --> janus_core_cpp
    janus_core_cpp --> catch_all["catch-all + error mapping"]
    buffers --> janus_core_cpp
    version --> init
```

| File | What it does |
|---|---|
| `include/janus/janus_core.h` | The C header. Opaque session ids, plain structs, `JanusError` codes, no C++ in sight. |
| `src/api/janus_core.cpp` | Implements it. Every function is wrapped in a catch-all, so a stray `std::bad_alloc` or a library throw becomes an error code and never crosses JNI. |
| `src/api/init.cpp` | `janus_init()`: runs `sodium_init`, process hardening and a version check. Must be called before anything else. |
| `src/api/buffers.hpp` / `.cpp` | The `JanusBuf` type for returning secrets. The core allocates it, the caller reads it, then calls `janus_buf_free`, which zeroes it first. |
| `src/api/version.hpp` | Core version plus the header, backup and schema format versions. |

Roughly what the header exposes. Names will shift once I write real signatures.

```
janus_init
janus_vault_create / unlock / unlock_with_key / unlock_with_recovery
janus_vault_change_password / rotate_recovery_key / lock / lock_all
janus_entry_put / get / delete / list / search
janus_entry_history
janus_gen_password / gen_passphrase / strength
janus_match_find / match_lookalike
janus_totp_code / otpauth_parse
janus_access_log_list
janus_reauth_grant
janus_backup_export / backup_restore / import_run
janus_audit_run
janus_breach_load / breach_check
janus_passkey_create / passkey_sign
```

## bridge: JNI

One small library, `libjanus.so`, that links the core and exposes it to Kotlin. It has no logic. If I catch myself writing an `if` in here that isn't about types, it belongs in the core.

```mermaid
flowchart LR
    jni_load --> jni_core
    jni_core --> jni_convert
    jni_core --> jni_handles
    jni_core --> jni_errors
    jni_convert --> api["core api"]
    jni_handles --> api
    jni_errors --> api
```

| File | What it does |
|---|---|
| `CMakeLists.txt` | Builds `libjanus.so` per ABI. Links `core`, libsodium and SQLCipher statically, so the app ships one native file. Applies the hardening flags from the architecture doc. |
| `jni_load.cpp` | `JNI_OnLoad`. Calls `janus_init`, caches the class and method ids it needs, registers the native methods. Registering by hand, not by name-mangled lookup, keeps the exported symbol list tiny. |
| `jni_core.cpp` | One native method per core API function. Unwraps arguments, calls the core, wraps the result. |
| `jni_convert.hpp` / `.cpp` | `jbyteArray` to span and back. Secret arrays are pinned for the shortest time possible and zeroed on release. Outputs that carry secrets are copied into a fresh `jbyteArray` and the `JanusBuf` is freed (zeroed) straight away. |
| `jni_handles.hpp` | Turns the core's session ids into the `long` Kotlin sees, and validates them coming back. |
| `jni_errors.hpp` / `.cpp` | Maps `JanusError` to the integers Kotlin knows. Any pending JNI exception gets cleared and turned into a plain error code. |
| `consumer-rules.pro` | R8 keep rules so shrinking doesn't strip the native method signatures. |

## app: Kotlin and Compose

Everything that needs Android. Paths below are relative to `app/src/main/java/app/janus/`.

Rough shape of the packages:

```mermaid
flowchart TB
    ui --> viewmodel
    autofill --> viewmodel
    credentials --> viewmodel
    viewmodel --> corepkg["core (NativeCore)"]
    viewmodel --> keystore
    viewmodel --> lock
    viewmodel --> clipboard
    viewmodel --> backupfiles["backup (file access)"]
    viewmodel --> settings
    lock --> corepkg
    keystore --> corepkg
```

### Entry points

| File | What it does |
|---|---|
| `JanusApplication.kt` | Builds the `AppContainer`, loads `libjanus.so`, registers the process lifecycle observer that locks the vault when the app has been in the background too long. |
| `AppContainer.kt` | The hand-written dependency container. One place that shows what depends on what. |
| `MainActivity.kt` | The single activity. Hosts Compose, routes incoming intents (open entry, autofill unlock, add from share), sets `FLAG_SECURE` on sensitive screens. |

### core (the Kotlin side of the bridge)

| File | What it does |
|---|---|
| `core/NativeCore.kt` | The `external fun` declarations and `System.loadLibrary`. Nothing else calls native code. |
| `core/CoreDispatcher.kt` | A single-threaded coroutine dispatcher. Every core call runs here. |
| `core/CoreResult.kt` | A sealed type for results and error codes, so the UI handles `UnlockFailed` as a case and not as an exception. |
| `core/SessionHandle.kt` | A value class around the opaque `long`. |
| `core/SecretBytes.kt` | Wraps a `ByteArray`. `use { }` zeroes it afterwards. The type exists so nobody types `String` for a password by reflex. |
| `core/VaultRepository.kt` | The one suspend-function API the rest of the app uses: unlock, lock, list entries, save entry, and so on. Everything above it only knows this class. |

### keystore

Everything involving Android Keystore and biometrics.

```mermaid
flowchart LR
    KeystoreManager --> PepperProvider
    KeystoreManager --> BiometricKeyStore
    BiometricKeyStore --> BiometricAuthenticator
    KeystoreManager --> KeystoreHealth
```

| File | What it does |
|---|---|
| `keystore/KeystoreManager.kt` | Creates and finds keys. Tries StrongBox first and falls back to the normal hardware-backed Keystore, and records which one it got. |
| `keystore/PepperProvider.kt` | Holds the non-exportable HMAC key and computes `HMAC-SHA256(key, salt)`, the pepper. Returns it as `SecretBytes`. |
| `keystore/BiometricKeyStore.kt` | The AES-GCM key that needs user authentication and is invalidated when a new fingerprint is enrolled. Encrypts and decrypts the biometric copy of the vault key, stored in `bio.blob` in the vault folder. |
| `keystore/BiometricAuthenticator.kt` | Wraps `BiometricPrompt` with a `CryptoObject`, and turns the callbacks into a suspend function. |
| `keystore/KeystoreHealth.kt` | Detects "the Keystore key is gone" (factory reset, lock screen removed, restored backup) and tells the UI to go to recovery-key unlock instead of showing a confusing error. |

### lock

When the vault locks, and the controls that force it.

| File | What it does |
|---|---|
| `lock/LockManager.kt` | A small state machine, `Locked` and `Unlocked`, with the timers. Locks on screen off, on timeout in the background, on the panic button. Calls `lock_all()` in the core, which is safe from any thread. |
| `lock/ScreenStateReceiver.kt` | Listens for screen-off. |
| `lock/UnlockThrottle.kt` | Adds an increasing delay after repeated wrong passwords. |
| `lock/FailedUnlockTracker.kt` | Records wrong attempts with time and count, for the "failed unlocks" screen. It lives outside the vault, in a small file in app storage, because the vault is locked when these happen. It holds timestamps and counts only. |
| `lock/PanicLockTileService.kt` | The Quick Settings tile that locks immediately. |
| `lock/PanicLockReceiver.kt` | Handles the "Lock now" button on the notification. |

### autofill

The part that makes a password manager worth using.

```mermaid
flowchart TB
    JanusAutofillService --> FillRequestParser
    FillRequestParser --> ViewNodeWalker
    FillRequestParser --> FieldClassifier
    FillRequestParser --> AppSignatureVerifier
    JanusAutofillService --> FillResponseBuilder
    FillResponseBuilder --> AutofillPresentations
    FillResponseBuilder --> PhishingWarningBuilder
    JanusAutofillService --> AutofillAuthActivity
    JanusAutofillService --> SaveRequestHandler
```

| File | What it does |
|---|---|
| `autofill/JanusAutofillService.kt` | The `AutofillService`. `onFillRequest` parses, asks the core for matches, builds datasets. `onSaveRequest` hands off to the save handler. If the vault is locked, it returns an authentication intent instead of data. |
| `autofill/FillRequestParser.kt` | Turns an `AssistStructure` into a `ParsedForm`: the fields, their hints, the web domain and the calling package. |
| `autofill/ViewNodeWalker.kt` | Walks the view tree, skipping hidden and zero-size nodes. |
| `autofill/FieldClassifier.kt` | Decides which field is the username and which is the password. Uses the app's declared autofill hints when they exist and falls back to input type and label heuristics when they don't. |
| `autofill/AppSignatureVerifier.kt` | Gets the signing certificate hash for a package. The core needs it to match an app entry. |
| `autofill/FillResponseBuilder.kt` | Builds the `FillResponse` with datasets, plus inline suggestions for keyboards that support them (Android 11 and up). |
| `autofill/AutofillPresentations.kt` | The little dropdown views (`RemoteViews`) and inline presentations. |
| `autofill/PhishingWarningBuilder.kt` | When the core reports a look-alike domain, builds the warning entry shown instead of the credentials. |
| `autofill/AutofillAuthActivity.kt` | The unlock screen shown on top of another app when autofill needs the vault open. After a successful unlock it returns the dataset. |
| `autofill/SaveRequestHandler.kt` | Reads what the user typed and offers to save or update an entry. Goes through the normal edit screen, so nothing saves silently. |

One thing I can't do: verify that an app and a website belong together using Digital Asset Links, since that needs a network request. So matching is by what the browser reports and what the user saved. That's stricter, not looser, but it means the first time you fill into a new app you pick the entry yourself.

### credentials (passkeys)

Phase: later, Android 14 and up. The whole package is excluded from the build on older API levels.

| File | What it does |
|---|---|
| `credentials/JanusCredentialProviderService.kt` | The `CredentialProviderService`. Answers create and get requests. |
| `credentials/CreatePasskeyHandler.kt` | Handles "save this new passkey". Needs the vault unlocked. |
| `credentials/GetCredentialHandler.kt` | Lists matching passkeys and asks the core to sign the challenge. |
| `credentials/PasskeyUiActivity.kt` | The confirmation screen, with a biometric check. |
| `credentials/PendingIntentFactory.kt` | Builds the pending intents the system needs. |

### clipboard

| File | What it does |
|---|---|
| `clipboard/ClipboardHelper.kt` | Copies with the sensitive flag (Android 13 and up), and clears after the configured time, 30 seconds by default. Remembers a hash of what it copied. When clearing, it only wipes the clipboard if the contents still match, so it never deletes something the user copied afterwards. |

A catch: the clear timer lives in the app's process. If Android kills the process inside those 30 seconds, nothing clears it. The fallback is to check on the next launch and clear then. The proper fix is a foreground service, but that adds the `FOREGROUND_SERVICE` permission and the privacy policy says the permission list is two items long. If this turns out to matter in testing, I'll add the service and update the policy first.

### backup (file access)

| File | What it does |
|---|---|
| `backup/BackupFileHandler.kt` | Wraps the system file picker (create document, open document). Opens file descriptors and passes them to the core. No storage permission is ever requested. |
| `backup/FilterFileLoader.kt` | The same idea for the breach filter file. Phase: later. |

### settings

| File | What it does |
|---|---|
| `settings/SettingsStore.kt` | App-level preferences on DataStore: theme, last used vault, whether onboarding is done. Nothing secret goes here. Vault-specific settings live inside the vault instead. |

### ui

Compose. One folder per area, each with its screens and view models.

```mermaid
flowchart LR
    JanusNavHost --> onboarding
    JanusNavHost --> unlock
    JanusNavHost --> vaultlist["vault list"]
    JanusNavHost --> entry
    JanusNavHost --> generator
    JanusNavHost --> totp
    JanusNavHost --> health
    JanusNavHost --> settingsui["settings"]
    JanusNavHost --> activity
    JanusNavHost --> importexport
    JanusNavHost --> emergency
    vaultlist --> entry
    entry --> generator
```

**Shared pieces**

| File | What it does |
|---|---|
| `ui/navigation/JanusNavHost.kt` | The navigation graph. Redirects to the unlock screen whenever the lock state flips to locked, from anywhere. |
| `ui/navigation/Routes.kt` | Route names and argument keys. |
| `ui/theme/Color.kt`, `Type.kt`, `Shapes.kt`, `Theme.kt` | Material You colours with a fallback palette, type scale, shapes, and the theme wrapper that follows system light and dark. |
| `ui/components/SecretTextField.kt` | Password field with show and hide, no autocomplete and no keyboard suggestions, and it zeroes its buffer when it leaves the screen. |
| `ui/components/SecureScreen.kt` | A composable effect that sets `FLAG_SECURE` while it's on screen and clears it after. |
| `ui/components/PasswordStrengthBar.kt` | The strength meter. |
| `ui/components/TotpRing.kt` | Countdown ring around a TOTP code. |
| `ui/components/EntryRow.kt` | One row in the vault list. |
| `ui/components/CopyChip.kt` | Tap to copy, with the clipboard timer feedback. |
| `ui/components/ConfirmSheet.kt` | The bottom sheet for destructive actions. |
| `ui/components/EmptyState.kt` | Empty list placeholder. |

**Screens**

| Folder | Files | Job |
|---|---|---|
| `ui/onboarding/` | `WelcomeScreen.kt`, `CreatePasswordScreen.kt`, `RecoveryKeyScreen.kt`, `EnableBiometricScreen.kt`, `OnboardingViewModel.kt` | First run: pick a master password, show the recovery key once and make the user confirm, then optionally turn on biometrics. Also runs the Argon2 benchmark behind a progress indicator. |
| `ui/unlock/` | `UnlockScreen.kt`, `RecoveryUnlockScreen.kt`, `UnlockViewModel.kt` | Password and biometric unlock, and the recovery-key route when the Keystore key is gone. Shows the failed-attempts notice after a successful unlock. |
| `ui/vault/` | `VaultListScreen.kt`, `VaultListViewModel.kt`, `SearchBar.kt`, `TagFilterRow.kt`, `VaultPickerSheet.kt` | The main list with search, tags, favourites. The picker only matters once multiple vaults exist. |
| `ui/entry/` | `EntryDetailScreen.kt`, `EntryEditScreen.kt`, `EntryViewModel.kt`, `CustomFieldsEditor.kt`, `PasswordHistorySheet.kt` | View and edit one item. Hidden fields reveal for ten seconds then re-hide. "Ask every time" entries trigger a fresh biometric before showing anything. |
| `ui/generator/` | `GeneratorScreen.kt`, `GeneratorSheet.kt`, `GeneratorViewModel.kt` | The standalone generator, and the compact version that slides up from the edit screen. |
| `ui/totp/` | `TotpListScreen.kt`, `AddTotpSheet.kt`, `TotpViewModel.kt` | All codes in one list. Adding by pasted key, pasted link or QR screenshot. Phase: v1.x. |
| `ui/health/` | `HealthScreen.kt`, `HealthViewModel.kt` | Reused, weak and old passwords, plus the breach check when it exists. Phase: v1.x. |
| `ui/activity/` | `AccessLogScreen.kt`, `FailedUnlocksScreen.kt`, `ActivityViewModel.kt` | The access log and the failed-unlock list. |
| `ui/importexport/` | `ImportScreen.kt`, `ExportScreen.kt`, `ImportViewModel.kt` | Pick a file, pick a format, see the import report. Export asks for the backup passphrase twice. |
| `ui/emergency/` | `EmergencySheetScreen.kt`, `EmergencySheetPrinter.kt` | Builds the printable page with the recovery key and instructions. The printer uses Android's `PrintManager`, so no file ever gets written to shared storage. |
| `ui/settings/` | `SettingsScreen.kt`, `SecuritySettingsScreen.kt`, `AutofillSetupScreen.kt`, `BackupSettingsScreen.kt`, `AboutScreen.kt`, `SettingsViewModel.kt` | Everything configurable. `AutofillSetupScreen` walks the user to the system setting where autofill gets turned on, which no app can do for them. `AboutScreen` shows version, licences, and the facts that back up the privacy policy (no network permission, which Keystore tier it got). |

### util

| File | What it does |
|---|---|
| `util/Zeroize.kt` | Helpers for wiping `ByteArray` and `CharArray`. |
| `util/Time.kt` | Formatting for "5 minutes ago" and similar. |
| `util/Log.kt` | A logger that does nothing in release builds, same idea as the core's. |

### Resources and manifest

| File | What it does |
|---|---|
| `AndroidManifest.xml` | Declares the activity, autofill service, the tile service and the receivers. Has `allowBackup="false"`, `dataExtractionRules`, `memtagMode="sync"`. Requests `USE_BIOMETRIC` and nothing else. Has no `INTERNET`. |
| `res/xml/autofill_service.xml` | Autofill service config. Points at the settings activity. |
| `res/xml/data_extraction_rules.xml` | Excludes everything from cloud backup and device transfer. |
| `res/xml/backup_rules.xml` | The same for older Android versions. |
| `res/xml/credential_provider.xml` | Declares the credential types the passkey provider handles. Phase: later. |
| `res/values/strings.xml` | All user-facing text. Nothing hard-coded in Kotlin, so translations are possible later. |
| `res/drawable/` | The app icon, tile icon, and the few vector icons not in Material Icons. |

## Tests, fuzzing and tools

### core tests

`core/tests/`. The core builds and tests on a normal laptop with no phone and no emulator, and that's on purpose. Most bugs will be found there.

A note on speed: Argon2id at real settings takes a second, so a test suite that creates a hundred vaults would crawl. Test builds define `JANUS_TEST_KDF`, which lets `KdfParams` validation accept tiny parameters. Release builds don't compile that branch at all.

| Module | Test files |
|---|---|
| support | `support/fake_clock.hpp`, `support/vault_fixture.hpp` (a ready-made unlocked vault with fast KDF params), `data/` (sample exports and test vectors) |
| common | `test_secure_buffer.cpp`, `test_binary_io.cpp`, `test_encoding.cpp`, `test_result.cpp` |
| crypto | `test_argon2.cpp` (known answers), `test_key_wrap.cpp` (a changed byte of associated data must fail), `test_pepper_mix.cpp`, `test_recovery_key.cpp` (round trip, typo detection), `test_calibrate.cpp`, `test_stream_cipher.cpp`, `test_hmac.cpp` (RFC vectors) |
| storage | `test_sqlite_db.cpp` (wrong key fails, and the file contains no readable strings), `test_migrations.cpp`, `test_file_io.cpp` (simulated crash mid-write leaves the old file intact) |
| vault | `test_header.cpp`, `test_vault_manager.cpp` (create, unlock, change password, recovery, wrong password), `test_session.cpp` (a stale handle is rejected), `test_entry_repository.cpp`, `test_search.cpp`, `test_access_log.cpp`, `test_reauth_gate.cpp` |
| generator | `test_generators.cpp` (every class present, no modulo bias in a large sample), `test_strength.cpp` |
| match | `test_domain.cpp`, `test_matcher.cpp`, `test_lookalike.cpp` (`paypa1.com`, `rnicrosoft.com`, and real lookalike lists) |
| backup | `test_backup_roundtrip.cpp` (also truncated and reordered files), `test_importers.cpp` against real exports from each manager |
| totp | `test_otp.cpp` (RFC 6238 vectors for all three algorithms), `test_base32.cpp`, `test_otpauth_uri.cpp` |

### Fuzz targets

`core/fuzz/`. Anything that parses bytes it didn't write gets one. Built with libFuzzer plus ASan and UBSan.

| File | Targets |
|---|---|
| `fuzz_binary_io.cpp` | `ByteReader` |
| `fuzz_header.cpp` | The vault header parser |
| `fuzz_backup_reader.cpp` | Backup files |
| `fuzz_csv.cpp` | The CSV parser |
| `fuzz_bitwarden_json.cpp` | The Bitwarden importer |
| `fuzz_otpauth_uri.cpp` | `otpauth://` links |
| `fuzz_domain.cpp` | URL and host normalisation |

Each has a small seed corpus checked in under `core/fuzz/corpus/`.

### app tests

| Where | Files | Covers |
|---|---|---|
| `src/test/` | `CoreResultTest.kt`, `UnlockViewModelTest.kt`, `LockManagerTest.kt`, `UnlockThrottleTest.kt`, `FieldClassifierTest.kt`, `FillRequestParserTest.kt`, `ClipboardHelperTest.kt` | Logic that runs on the JVM with fakes |
| `src/androidTest/` | `NativeCoreSmokeTest.kt` (load the library, create a vault, unlock it), `KeystoreInstrumentedTest.kt`, `BiometricKeyStoreTest.kt`, `AutofillServiceTest.kt` (UI Automator against a small test app) | Things that need a real device or emulator |

### tools

`tools/`. Scripts that generate code or guard the build.

| File | What it does |
|---|---|
| `build_deps.sh` | Builds libsodium, SQLCipher, LibTomCrypt and yyjson for each ABI with the NDK. Checks each source archive against `versions.lock` before building. |
| `versions.lock` | Exact version and SHA-256 of every dependency. Nothing is fetched at build time without matching this. |
| `gen_wordlist.py` | Turns the EFF word list into `wordlist_data.cpp`. |
| `gen_psl.py` | Turns the Public Suffix List into `public_suffix_data.cpp`. |
| `gen_confusables.py` | Builds the small confusables table from Unicode's data. |
| `embed_sql.cmake` | Embeds the `.sql` migrations into the binary as C++ strings. |
| `check_manifest.py` | Reads the merged Android manifest and fails the build if it contains `INTERNET`, or any permission not on an allow-list, or `allowBackup` set to true. This turns the privacy policy's biggest promise into a test. |
| `verify_reproducible.sh` | Builds the release twice, in clean environments, and compares the output. |
| `build_breach_filter.cpp` | Builds a breach filter file from a list of hashes. Phase: later. |

## Build and CI

| File | What it does |
|---|---|
| `settings.gradle.kts`, `build.gradle.kts`, `app/build.gradle.kts` | Gradle setup. The app module calls CMake for the native part. |
| `gradle/libs.versions.toml` | One place for dependency versions. |
| `core/CMakeLists.txt` and one per module | Each core module is its own static library with only the dependencies the diagram allows, so an illegal include fails to link and not just to review. |
| `app/proguard-rules.pro` | R8 rules. |

CI, in `.github/workflows/`:

| File | What it does |
|---|---|
| `build.yml` | Builds the app, runs JVM tests, runs `check_manifest.py`. |
| `sanitizers.yml` | Builds the core on the host with ASan and UBSan and runs all core tests. |
| `fuzz.yml` | A short fuzz run on every pull request, a long one nightly. A crash fails the job and uploads the input. |
| `release.yml` | Reproducible release build, signing, and a published checksum. |



If you read this far and something here looks wrong to you, open an issue.
Peace out :)