# Whispr

Private-by-default messenger. No accounts, no servers, no phone numbers — your messages belong only to you.

**Website:** https://pointbreaklab.com/whispr/
**Download (latest):** https://github.com/pointbreaklab-byte/Whispr/releases/latest/download/whispr-android.apk

## What's in this repo

This repository hosts the **APK releases** for the Whispr Android app. The application source is closed.

Each release tag (`v1.1.0`, `v1.1.1`, …) attaches a single asset, `whispr-android.apk`, signed with the PointBreakLab release keystore. The asset filename is intentionally version-free so the auto-resolve URL above always points at the most recent release.

## How it works

Whispr routes every message end-to-end encrypted using the Signal Protocol (X3DH key agreement + Double Ratchet). Three independent transports are available on every device — LAN, Tor, and Bluetooth — so it keeps working even without internet access.

- **No accounts** — no email, no phone number, no registration
- **No servers** — peer-to-peer by design; nothing passes through infrastructure we control
- **No metadata** — contacts, message history, and keys live only on your device, encrypted at rest with SQLCipher (AES-256)
- **No telemetry** — no analytics, no crash reports, no usage pings

Full architecture details: https://pointbreaklab.com/whispr/#architecture

## Verifying a download

```bash
shasum -a 256 whispr-android.apk
```

The expected SHA-256 for each release is published in the release notes and on the website's [/whispr/](https://pointbreaklab.com/whispr/) download box.

## Censored regions

If Tor is blocked in your region, open **Settings → Network → Bridges** inside the app and paste in bridge lines from https://bridges.torproject.org. A step-by-step guide is available inside the app at that same screen.

## Compatibility

- **Min Android:** 7.0 (API 24)
- **Recommended:** Android 10+ for full Tor background-keepalive support

## License

The APK is distributed free for personal use. Source code is closed.
