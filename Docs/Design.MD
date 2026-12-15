# Design

Why things are the way they are. For how pieces connect, see `ARCHITECTURE.md`. For step-by-step behaviour, see `FLOW.md`.

## Goals

- Local-first. No server, no account, no telemetry.
- A stolen phone, or a copied app directory, should not give up the vault.
- An attacker with a copy of the vault files should still be stuck, even if the master password is mediocre.
- Fast enough to unlock that people don't turn off the lock.

## Non-goals

- Sync. Maybe later, and it would need its own design doc.
- Protection against a rooted device that's already running attacker code while the vault is open. Nothing on a phone can fully stop that.
- iOS and desktop, for now. The core is written so they stay possible.

## Threat model

| Attacker | Covered? |
|---|---|
| Finds a locked phone | Yes |
| Copies `vault.db` and the header off the device or from a backup | Yes. They also need the device's hardware-bound key, so offline guessing isn't possible at all |
| Gets the files and the hardware key (e.g. root exploit on the live device) | Partly. Argon2id still makes each password guess expensive |
| Malware without root | Yes. App storage is private and the vault is encrypted at rest |
| Shoulder surfer, screenshot or recents preview | Mostly. `FLAG_SECURE` on sensitive screens |
| Rooted device, vault unlocked | No |
| Keylogger or malicious IME | No |

## Key sizes

Every key is 256 bits, on purpose. That is the largest size XChaCha20-Poly1305 and AES accept, and 2^256 guesses is out of reach for any hardware physics allows. Quantum search (Grover) cuts it to about 128 bits of effort, which is still out of reach. A bigger key would add nothing.

The real weak points are the master password, bugs in the implementation, and an unlocked device. The rest of this document spends its effort there.

## Key hierarchy

```mermaid
flowchart LR
    A(["master password + salt"]) -->|"Argon2id"| B["password key"]
    B -->|"BLAKE2b, key = pepper"| C["KEK<br/>32 bytes"]
    C -->|"XChaCha20-Poly1305"| D["wrapped vault key<br/>stored in header"]
    D --> E["vault key<br/>32 bytes, random"]
    E -->|"crypto_kdf, dbkey"| F["SQLCipher raw key"]
```

The vault key is random and never derived from the password. The KEK only wraps it. Changing the master password means re-wrapping 32 bytes, not re-encrypting the database. The database key is a subkey of the vault key, so the vault key itself is never used directly for a cipher.

### Pepper

The pepper is `HMAC-SHA256(keystore_key, salt)`. The Keystore key is non-exportable, lives in StrongBox when the device has it, and does not require user authentication (otherwise password unlock would need a fingerprint too).

It means a copy of the vault files is useless without the original phone. An attacker can't even start guessing passwords offline. If the pepper leaks later, the vault is still protected by Argon2id, so it adds a layer without becoming a single point of failure.

The cost: the vault only opens on this device's Keystore. After a factory reset, a phone migration, or a Keystore wipe (some devices do this when the lock screen is removed), only the recovery key works. This is acceptable because the recovery key is mandatory at setup.

### Other copies of the vault key

- Biometric copy. Wrapped by an AES-GCM key in Android Keystore that requires user authentication and is invalidated when biometrics change.
- Recovery copy. Wrapped by a random 256-bit recovery key shown once at setup. It does not use the pepper, so it works on a new device. If the user loses both the master password and the recovery key, the vault is gone. That is intentional.

## Choices

| Thing | Choice | Why |
|---|---|---|
| KDF | Argon2id via `crypto_pwhash` | Memory-hard, current default recommendation |
| KDF params | Benchmarked on first run, aiming for about 1 second. Floor of 128 MiB and 3 passes, cap of 512 MiB. Devices that can't meet the floor get a warning and a lower profile | Slow guessing is the main defence against a weak password. Params are stored in the header |
| Key wrapping | XChaCha20-Poly1305 | Large nonce, so random nonces are safe |
| Subkeys | `crypto_kdf_derive_from_key` | One master key, separate keys per purpose |
| Database | SQLCipher, raw 256-bit key | Skips SQLCipher's own KDF, since the key is already random |
| Device binding | Keystore HMAC key, StrongBox when present | Hardware-bound, not extractable |

The header's version and KDF params are passed as associated data when wrapping. Someone who edits the params to weaken them gets an authentication failure, not a weaker vault.

## Why a C++ core

Control over key memory (`sodium_malloc`, `sodium_mlock`, `sodium_memzero`) and a path to reuse the same engine on other platforms later. The JVM can't promise any of that.

The cost is real: JNI, NDK builds, and C++ memory-safety bugs. So the core stays small, has no dependencies beyond libsodium and SQLCipher, runs under sanitizers in CI, and gets fuzzed wherever it parses bytes it didn't write. On devices that support it, the app also runs with ARM Memory Tagging (see `ARCHITECTURE.md`).

## Android hardening

- `allowBackup="false"` and empty `dataExtractionRules`. The vault does not go to cloud backup.
- `FLAG_SECURE` on unlock, entry, and edit screens.
- Clipboard: copy with the sensitive flag (API 33+), clear after 15 seconds.
- Auto-lock on screen off, on a timeout in the background, and on process death.
- No core dumps. The core calls `prctl(PR_SET_DUMPABLE, 0)` at startup.
- Secrets live in `sodium_malloc` memory: locked, guard-paged, zeroed on free.
- Autofill matches on web domain or package plus signing certificate. No match, no fill.