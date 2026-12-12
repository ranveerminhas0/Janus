# Flow

What happens, in order, for each thing the app does. Core calls are in `code`.

## First run

1. User picks a master password.
2. Core benchmarks Argon2id and picks params.
3. `vault_create(password)`:
   - generates salt and a random vault key
   - derives the KEK
   - wraps the vault key and writes the header
   - creates `vault.db` with the vault key
4. Core generates a recovery key and returns it once. The UI shows it and asks the user to confirm they saved it.
5. Optional: enable biometrics (see below).

## Unlock with master password

```mermaid
sequenceDiagram
    participant UI
    participant Core
    UI->>Core: unlock(password, pepper)
    Core->>Core: read header, derive KEK
    Core->>Core: unwrap vault key
    Core->>Core: open SQLCipher
    Core-->>UI: session handle
    UI->>UI: zero password bytes
```

A wrong password and a corrupted header look the same to the caller. Both return `UNLOCK_FAILED`. The UI adds an increasing delay after repeated failures.

## Unlock with biometrics

1. UI shows `BiometricPrompt` tied to the Keystore key.
2. On success, Kotlin decrypts the biometric copy of the vault key.
3. It passes the key bytes to `unlock_with_key(key)` and zeroes them straight after.

This is the one place the vault key touches Kotlin memory. Keep that window as short as possible. If the user enrolls a new fingerprint, the Keystore key is invalidated and the app falls back to the master password.

## Add or edit an entry

1. UI collects fields into byte arrays.
2. `entry_put(session, entry)`.
3. Core writes inside a SQLCipher transaction.
4. UI zeroes its buffers.

## Autofill

```mermaid
sequenceDiagram
    participant App as Target app or browser
    participant AF as AutofillService
    participant Core
    App->>AF: onFillRequest
    AF->>AF: read domain or package + signature
    alt vault locked
        AF-->>App: auth intent (biometric)
    else unlocked
        AF->>Core: find_matches(identity)
        Core-->>AF: entries
        AF-->>App: dataset
    end
```

If nothing matches, the service returns no dataset. It never falls back to a fuzzy match.

## Change master password

1. User enters the current and new password.
2. `change_password(session, old, new)`:
   - verifies the old password against the header
   - derives a new KEK with a fresh salt, re-benchmarked params
   - re-wraps the same vault key and rewrites the header atomically (write temp file, fsync, rename)
3. Database is untouched. The recovery copy stays valid. The biometric copy stays valid too, since the vault key didn't change.

## Recovery

1. User enters the recovery key.
2. Core unwraps the recovery copy of the vault key.
3. User must set a new master password right away. Same steps as above from the re-wrap.

## Lock

Triggered by the lock button, screen off, background timeout, or process death.

1. `lock(session)`:
   - closes SQLCipher
   - zeroes the vault key and any cached plaintext
   - invalidates the session handle
2. UI clears its state and returns to the unlock screen.

Process death needs no special handling. Keys only ever lived in memory, so they're already gone.