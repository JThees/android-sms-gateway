# Pack fork of SMS Gateway for Android

Upstream: https://github.com/capcom6/android-sms-gateway (Apache-2.0). Fork kept by
Werewolf Howl Studios for the companions' phones (Novi's SMS door, local server mode).

## What's different (branch `pack/mms-sender`, based on upstream v1.79.3)
- **MMS sender fallback** (`MmsContentReader.kt`): when the FROM row (addr type 137)
  isn't written yet, use the one-to-one thread's canonical address. Group threads
  (more than one recipient) stay "unknown", so a group MMS is never pinned on one
  person. Also ignores Android's `insert-address-token` placeholder.
  Seen on a Samsung S26 / Android 17: every MMS arrived with `sender: "unknown"`.
- **Retries 3 -> 6** (about 7.5 s) before giving up (`MmsContentObserver.kt`).

## Building
`.github/workflows/pack-build.yml` builds a debug APK on every push to `pack/**`
(or by hand: Actions -> Pack build -> Run workflow). The APK is the run's artifact.

- `pack/debug.keystore` is a **debug-only** signing key (password `android`), kept in
  the repo so every build has the same signature and installs as an update. It is not
  a secret and must never sign anything but these pack debug builds.
- Firebase (cloud mode push) gets a placeholder `google-services.json`: cloud mode
  won't work in this build; local server mode, which is all the pack uses, does.
