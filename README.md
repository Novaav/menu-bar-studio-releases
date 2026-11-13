# Menu Bar Studio

> **Status: pre-release.** No public build has been published yet. The application source is in a separate, private repository; this repository
> holds the downloads, the update feed and the documentation.

A small macOS app that adds its own customizable status items to the menu bar: battery, Wi-Fi, weather, Spotlight search and a control hub.
It reads only your own Mac's data and keeps its settings in its own preferences. It has no account, no telemetry and no analytics.

## Requirements
- macOS 13 or later, Apple silicon (arm64) only. Intel Macs are not supported.
- Developed and tested on macOS 26 on one Mac so far.

## Download
Each release under **Releases** has one file, `MenuBarStudio-<version>-<build>.zip`, and its SHA-256 in the release notes. A published file is never
replaced; a fix is a new version. (This is the author's policy, enforced with GitHub's immutable-releases setting once it is switched on.)
To share the app, send people the link to this repository's **Releases** page; please do not re-host the ZIP (see `LICENSE`).

## First install (read this: the app is not notarized)
The app is **not** signed with an Apple Developer ID and **not** notarized, because that needs a paid Apple membership. macOS therefore warns the first
time. Expected steps (*not yet verified on a clean Mac; the first friend test will confirm or correct them*):
1. Download the ZIP, double-click it, drag **Menu Bar Studio** to **Applications**.
2. Open it. If macOS refuses, open **System Settings > Privacy & Security**, scroll to **Security**, choose **Open Anyway** for Menu Bar Studio and
   confirm. (On macOS 13 and 14, Control-click the app and choose **Open** is reported to work too.)

Check your download: `shasum -a 256 MenuBarStudio-<version>-<build>.zip` should print the SHA-256 from the release notes. That detects a damaged or
partial download; it does **not** prove who made the file, because the number and the file come from the same place. What protects updates is the
signature check described below.

## Updates
Updates use [Sparkle](https://sparkle-project.org). Nothing is checked in the background. Only **Check for Updates...** in the control hub contacts:
1. `novaav.github.io` for the small update feed, `appcast.xml`;
2. if a newer version exists and you accept it, `github.com`, which redirects the download to `release-assets.githubusercontent.com`.

Those servers can see your IP address and the app's name and version. Sparkle verifies an EdDSA signature on the downloaded archive against a public
key built into the app and rejects an archive that fails (observed in testing with a test key and a deliberately altered archive). The matching
private key will be held only by the author.

## Privacy
- No account, telemetry or analytics. No Screen Recording permission. Launch at Login is off until you switch it on.
- **Weather is off until you opt in.** Then the city text you type and the saved cities' coordinates, rounded to about 1 km, go to Open-Meteo
  (open-meteo.com), which can see your IP address and says its logs may contain coordinates and are deleted after 90 days. Weather data by Open-Meteo.com
  (CC BY 4.0); place names come from GeoNames.
- **Current Location (optional, explicit):** macOS asks for one location fix while the app is in use; it is not saved. The rounded position goes to
  Open-Meteo, and Apple's own geocoder turns it into an area name.
- **Search (optional):** clicking Search presses your Spotlight keyboard shortcut for you, which macOS allows only with Accessibility permission that
  you grant yourself. The app does not record keystrokes or read Spotlight.

## What has been verified, and what has not
Verified by the author on one Mac, in an isolated test build: a real end-to-end update (signed archive downloaded over HTTPS, verified, installed and
relaunched, settings kept); refusal of a deliberately altered archive and of a missing archive; 415 automated tests; strict-concurrency and Swift 6 builds
without warnings.
**Not yet verified:** installation on another Mac and the first-install steps above; an update through the GitHub download redirect; updates signed with the
production key; full VoiceOver and keyboard operation of every panel; Increase Contrast and Reduce Transparency.

## Licence
Free to use, proprietary, source not available; download only from this repository's Releases. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.
