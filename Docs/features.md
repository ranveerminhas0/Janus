# Features

What the app does now, what's planned, and what I've decided against. This list will change. When something moves between sections, I'll change it here first.

Three rules apply to everything below:

1. No feature sends vault data off the phone.
2. The app stays without the `INTERNET` permission. If an idea needs it, the idea waits.
3. Anything that changes what the app can access updates `PRIVACY_POLICY.md` before it ships.

## v1: the basics, done properly

Nothing fancy here. If these are weak, the rest doesn't matter.

- Vault with logins (title, username, password, website or app, notes), plus search, favourites and tags.
- Master password, biometric unlock and a recovery key, as described in `DESIGN.md`.
- Autofill that matches on website domain, or on app package plus signing certificate. No match, no fill. Keyboard suggestions work too, on Android 11 and up.
- Password generator with two modes: random characters, and word-based passphrases. Length and character rules are adjustable.
- Auto-lock on screen off and after a timeout, clipboard cleared after 15 seconds, screenshots blocked on sensitive screens.
- Import from Bitwarden JSON, KeePass CSV and generic CSV, using the system file picker. The app never asks for storage permission.
- Encrypted backup file you can save anywhere the file picker allows. It restores on a new phone with a passphrase you choose.
- Change master password without re-encrypting the vault.
- Light and dark themes, Material You colours, TalkBack support and large-text support.

## Soon after v1

### TOTP codes

The authenticator part. Each entry can hold a TOTP secret, and the code shows next to the password with a countdown and a tap to copy. Standard SHA-1, SHA-256 and SHA-512, 6 or 8 digits, any period.

Adding a secret works three ways: paste the setup key, paste an `otpauth://` link, or pick a screenshot of the QR code from the gallery. I'm avoiding live camera scanning at first, because it needs the camera permission and the policy says there isn't one. It can come later as an optional step.

Keeping the password and the code in one vault weakens the point of two factors, since one stolen vault gives up both. So the app will say so when you add a code, and offer a separate "authenticator vault" with its own password for people who want the split. Whether that's a v1.x feature or a later one depends on how the multi-vault work goes.

### Passkeys

Android 14 and up lets password managers act as passkey providers through Credential Manager, and Chrome on Android respects whichever provider the user picks. The plan is to store passkeys in the vault like any other entry, with the private key encrypted the same way as everything else. This needs a minimum of API 34 for the passkey part. Passwords and autofill keep working on older versions.

### More than logins

Secure notes, payment cards, identities, Wi-Fi networks and custom fields. A Wi-Fi entry can show a QR code so a guest can join without you reading out a password.

### Password history

Every entry keeps its previous passwords, so a bad password change on a website doesn't lock you out.

### Offline password health

A check for reused, weak and old passwords, run entirely on the phone. No lookups, no uploads.

### Several vaults

Personal, work, shared-with-family-on-paper, whatever. Each vault has its own keys and can have its own unlock rules.

## What makes it different

These are the ideas I care most about. They come from the same starting point: the app has no network, so it can do things that cloud-based managers can't, or won't.

- Access log. A list, kept only on the phone, of when each password was copied, filled, revealed or exported, and by which app. If something looks wrong, you can see it.
- Phishing warning in autofill. If you land on a domain that looks almost like a saved one (`paypa1.com` against `paypal.com`), the app says so before it fills anything.
- Panic lock. A Quick Settings tile and a notification button that lock the vault and wipe keys from memory straight away.
- Failed unlock log. Wrong attempts are recorded with time and count and shown on the next successful unlock. No photos, no location.
- Re-ask for sensitive entries. Mark a bank login as "ask every time" and the app wants a fresh fingerprint before revealing or filling it, even when the vault is already open.
- Emergency sheet. A printable page with your recovery key and short instructions, so it doesn't live in a screenshot. Print it, put it somewhere safe, done.
- Breach check without the internet. You load a compact filter file of known leaked passwords through the file picker, and the app checks against it locally. Still needs research on how big the file ends up and where it comes from.
- Sync through your own folder. The app never touches the network, but Android's file picker can point at a folder managed by Drive, Syncthing or Nextcloud. Those apps move the files and this app only reads and writes them. Merging changes from two phones is the hard part, so it needs its own design doc first.

## Maybe, with caveats

- Hardware security key (YubiKey over NFC) as an extra unlock factor. Good for security, but support across phones is uneven.
- Decoy vault, opened by a second password. Plausible deniability is easy to promise and hard to get right. If it ships, it ships only after review by someone who's tried to break it.
- Optional wipe after N wrong unlock attempts. Off by default, with a clear warning. Argon2id already slows guessing, so this mostly protects against the case where someone watches you type.
- Small encrypted attachments on entries (recovery codes, scanned IDs).
- Wear OS companion for TOTP codes.
- Languages: English first, then whatever people ask for.

## Not planned

- A cloud account or any server run by me.
- Telemetry, analytics, ads or crash reporting that phones home.
- Accessibility-service autofill. It works on more apps, but it needs a permission that can read everything on screen. I'd rather support fewer apps than ask for that.
- A browser extension or desktop app. Android first.
- Anything marketed as AI.

## Before release

Not features, but they gate the first public build:

- Reproducible builds, so anyone can check that the published APK matches the source.
- Source code public, with a licence chosen (still to decide).