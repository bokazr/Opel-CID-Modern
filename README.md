# Opel CID Modern – Android Beta 0.1

This repository packages the approved Test 0.1 + Intro + Sport Upgrade HTML prototype in a minimal Android WebView app.

## Build

GitHub Actions builds a debug APK automatically after a push to `main`, or manually from **Actions → Build Opel CID Modern Beta APK → Run workflow**.

The APK is available under the completed workflow run's **Artifacts** section as `Opel-CID-Modern-Beta-APK`.

## Current beta limitations

- This is an Android WebView wrapper around the existing HTML prototype.
- Vehicle values are still prototype/demo values.
- ELM327 / live ECU communication is not implemented in this beta.
- No emulator is required on the developer's PC; GitHub Actions performs the build.
