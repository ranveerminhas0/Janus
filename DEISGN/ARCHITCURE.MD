# Architecture

An Android password manager. Crypto, storage and vault logic live in a C++ core. Kotlin handles the UI and anything that needs an Android API.

## Layers

```
 Compose UI
     |
 ViewModels (Kotlin)  ---- Android services
     |                     BiometricPrompt + Keystore
 Bridge (JNI)              AutofillService
     |                     Clipboard
 Core (C++20)
   vault    entries, lock state, session
   crypto   libsodium: Argon2id, AEAD, KDF, RNG
   storage  SQLCipher
```

## Modules

| Module | Language | Does |
|---|---|---|
| `app/` | Kotlin | Compose screens, ViewModels, autofill, biometrics, clipboard, Keystore access |
| `bridge/` | C++ | JNI glue only. Converts types, maps errors, nothing else |
| `core/` | C++20 | Everything that touches a secret |
| `third_party/` | C/C++ | libsodium and SQLCipher, pinned and built from source |

## Boundary rules

These matter more than the folder layout.

1. The core never calls an Android API. If it needs something from the platform, Kotlin passes it in.
2. The vault key never leaves the core. Kotlin gets an opaque session handle (a `long`) and nothing else.
3. Secrets cross JNI as byte arrays, never as `String`. Kotlin zeroes the array as soon as it's done.
4. No C++ exceptions cross JNI. The core returns error codes and the bridge turns them into Kotlin results.
5. The bridge has no logic. If you find an `if` in there that isn't about types, move it.

Two exceptions to rule 2's spirit, both short-lived. The biometric flow hands the vault key to Kotlin for an instant (see `FLOW.md`). And the pepper comes from Kotlin, since only Kotlin can call Keystore: the app computes `HMAC(keystore_key, salt)` and passes the 32 bytes to `unlock(password, pepper)`, then zeroes them.

## Threading

All core calls go through one single-threaded dispatcher on the Kotlin side. The core also holds a mutex internally, so a stray call from another thread is safe but slow. The one exception is `lock()`, which can be called from anywhere (screen-off receiver, autofill timeout) and must return fast.

Argon2id takes about a second on purpose. Never call it on the main thread.

## Build

- CMake for `core/` and `bridge/`, wired into Gradle through the NDK.
- ABIs: `arm64-v8a` and `x86_64` (emulator). Add `armeabi-v7a` only if a real user needs it.
- libsodium builds as a static library per ABI.
- SQLCipher is built from the amalgamation with the LibTomCrypt provider. OpenSSL works too but is a lot of extra binary for one use.

### Hardening flags

- `-fstack-protector-strong`, `-D_FORTIFY_SOURCE=2`, `-fPIE`, full RELRO, `-Wl,-z,noexecstack`.
- Control-flow integrity (`-fsanitize=cfi` with `-flto`) in release builds.
- `android:memtagMode="sync"` in the manifest. Devices with ARM MTE will then catch heap overflows and use-after-free in the core at the moment they happen. Other devices ignore it.
- Debug builds use HWASan.

### CI

- Core tests under ASan and UBSan.
- Fuzzing on the vault header parser and anything else that reads bytes from disk.
- Dependency versions and hashes pinned. No fetching at build time.

## Open questions

- SQLCipher's crypto provider is separate from libsodium. Two crypto libraries in one binary is not great. Revisit if it causes trouble.
- StrongBox is optional hardware. Current plan on devices without it: fall back to the TEE-backed Keystore, and say so in the settings screen.
- Whether the 128 MiB Argon2id floor is too high for the cheapest phones. Needs testing on real low-end devices before release.