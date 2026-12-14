# Privacy Policy

# Privacy policy

**Janus**, by Ranveer
Last updated: 15 December 2026

## The short version

The app doesn't collect your data. There's no account, no server, no analytics and no ads. Your passwords are encrypted and stay on your phone. I never see them, and I couldn't if I wanted to.

The rest of this page is the detail, and how you can check each claim yourself.

## No network access

The app doesn't ask Android for the `INTERNET` permission. Without it, Android blocks the app from opening any network connection at all. It can't send anything anywhere, whether or not I wanted it to.

You don't have to take my word for it:

- Look at the app's permissions in Android settings. Internet isn't there.
- Scan the APK with a tool like Exodus Privacy. It will show no trackers.
- Read the source. The manifest is in `app/src/main/AndroidManifest.xml`.

If a future version ever needs network access (for sync, say), this policy will change before that version ships, the feature will be off by default, and the update notes will say so on the first line.

## What stays on your device

| Data | Where it lives | Who can read it |
|---|---|---|
| Your vault (logins, notes) | Encrypted database in the app's private storage | You, once unlocked |
| Master password | Nowhere. It's used to derive a key and then wiped from memory | Nobody |
| Recovery key | Shown once at setup. Not stored by the app | Whoever you gave it to |
| Biometric unlock key | Android Keystore, hardware-backed where the phone supports it | Android, not me and not the app's code |
| Device-binding key | Android Keystore. It makes the vault open only on this phone | Android |
| Settings (lock timeout, etc.) | App's private storage | You |

I don't have a copy of any of it. There's no server to hold one.

## What I collect

Nothing. Specifically:

- No account, email address or phone number
- No analytics, telemetry or usage statistics
- No crash reports sent anywhere
- No advertising ID, device ID or fingerprinting
- No logs of what you store or copy. The app writes no logs in release builds

Your vault is also excluded from Android's cloud backup and device-transfer, on purpose, so it doesn't end up in a Google backup you didn't know about.

## Permissions

Only what the app needs, and what happens if you say no.

| Permission | Why | If denied |
|---|---|---|
| Biometric | Fingerprint or face unlock | You use the master password instead |
| Autofill service | Fill logins into other apps. You turn this on yourself in Android settings | Autofill doesn't work. Everything else does |

That's the full list. There's no storage, contacts, camera, location or network permission.

## Autofill

When autofill is on, Android sends the app a description of the screen you're on so it can find a username and password field. The app looks at the website domain (or the app's package name and signing certificate) and the field types. It doesn't keep that information, log it or send it anywhere. If nothing in your vault matches, it fills nothing.

The app doesn't use the Accessibility service.

## Clipboard

When you copy a password, it goes onto the Android clipboard, because that's how copying works. The app marks it as sensitive (so Android 13 and newer hide it from clipboard previews) and clears it after 30 seconds. On older Android versions, other apps may be able to read the clipboard while the password is on it. Autofill avoids this problem, so use it where you can.

## Biometrics

Android handles your fingerprint or face. The app only gets a yes or no. It never sees or stores biometric data.

## Things I can't protect you from

A policy that only lists good news isn't much use, so here's the rest:

- If your phone is rooted or already running malware, and your vault is unlocked, an attacker may be able to read it. No app can fully prevent this.
- A malicious keyboard can record what you type, including your master password.
- Forget your master password and lose your recovery key, and the vault is gone. I can't reset it and nobody else can either.
- The vault only opens on the phone that created it. After a factory reset or a new phone, you need the recovery key.

The design document explains how the encryption works if you want the details.

## Third-party code

The app uses libsodium (cryptography) and SQLCipher (database encryption). Neither has any network code. There are no ad, analytics or tracking libraries. Dependency versions are pinned in the repository.

## Contacting me

Email: ranveerminhas@proton.me

I only get what you choose to send. If you report a bug, please don't paste your vault, your recovery key or screenshots of your entries. GitHub issues are public.

## Your rights

Laws like the GDPR in Europe and India's Digital Personal Data Protection Act give people rights over their personal data: to see it, correct it, delete it and withdraw consent. Because I hold none of your data, these are already in your hands. You can see everything in the app, edit it, and delete it. Uninstalling the app removes the vault completely. There's nothing on my side to request or erase.

The app isn't aimed at children, and it collects nothing from anyone, including them.

## Google Play

The Data safety section on the store listing says no data is collected or shared. That matches this page. Google runs the store, and Google's own privacy policy covers what it collects when you download or update the app.

## Changes to this policy

The policy lives in the project repository, so every edit is public and dated in the git history. If a change affects what happens to your data, the app will show a notice on the next launch. A change like fixing a typo won't.

### History

- 15 December 2026: first version.