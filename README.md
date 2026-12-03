# Menu Bar Studio

> **Current version: 1.1.0 (build 15)**, published under [Releases](https://github.com/Novaav/menu-bar-studio-releases/releases). macOS 13 or later, Apple silicon (arm64) only, **not notarized**, updates only when you ask.
> The complete application source is in a separate, private repository; this repository holds the downloads, the update feed and the documentation.

A small macOS app that adds its own customizable status items to the menu bar: battery, Wi-Fi, weather, Spotlight search and a control hub.
It reads only your own Mac's data and keeps its settings in its own preferences. It has no account, no telemetry and no analytics.

## Versions
The first public version is **1.1.0 (build 15)**. The author's earlier 1.0.0 was a private build for one Mac; it is not published here and it cannot
update itself. If you are not the author, ignore it: you start with 1.1.0.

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
1. Under **Releases**, download `MenuBarStudio-<version>-<build>.zip`. Safari usually unzips it for you; otherwise double-click the ZIP.
2. Drag **Menu Bar Studio** to **Applications** and open it from there (not from Downloads).
3. macOS will say it cannot verify the app. Choose **Done**, then open **System Settings > Privacy & Security**, scroll to **Security**, choose
   **Open Anyway** for Menu Bar Studio, and confirm with your password. This is Apple's supported way to open an app you decided to trust, and you only
   do it once. (Older macOS versions may also accept Control-click > **Open**; recent versions removed that shortcut.)
4. Its icons appear in the menu bar (the app has no Dock icon). Click the Control icon to open the control hub and choose what to show.

If you do not trust the download, do not open it: delete it. Nothing runs until you choose **Open Anyway**.

Check your download: `shasum -a 256 MenuBarStudio-<version>-<build>.zip` should print the SHA-256 from the release notes. That detects a damaged or
partial download; it does **not** prove who made the file, because the number and the file come from the same place. What protects updates is the
signature check described below.

## Updates
**What to expect:** updates are never automatic. When you choose **Check for Updates...** in the control hub and a newer version exists, Sparkle shows
the new version and asks before it downloads, installs and relaunches the app; your settings are kept. If you never check, nothing is contacted.
Updates use [Sparkle](https://sparkle-project.org). Nothing is checked in the background. Only **Check for Updates...** in the control hub contacts:
1. `novaav.github.io` for the small update feed, `appcast.xml`;
2. if a newer version exists and you accept it, `github.com`, which redirects the download to `release-assets.githubusercontent.com`.

Those servers can see your IP address and the app's name and version. Sparkle verifies an EdDSA signature on the downloaded archive against a public
key built into the app and rejects an archive that fails (observed in testing with a test key and a deliberately altered archive). The matching
private key is held only by the author.

## Privacy
- No account, telemetry or analytics. No Screen Recording permission. Launch at Login is off until you switch it on.
- **Weather is off until you opt in.** Then the city text you type and the saved cities' coordinates, rounded to about 1 km, go to Open-Meteo
  (open-meteo.com), which can see your IP address and says its logs may contain coordinates and are deleted after 90 days. Weather data by Open-Meteo.com
  (CC BY 4.0); place names come from GeoNames.
- **Current Location (optional, explicit):** macOS asks for one location fix while the app is in use; it is not saved. The rounded position goes to
  Open-Meteo, and Apple's own geocoder turns it into an area name.
- **Wi-Fi name (optional, your click only):** macOS reveals the network name only to apps allowed to use location. The Wi-Fi panel's **Show Network Name** button asks for that permission once when you click it; no location is read, saved or sent, and Wi-Fi works without it. The name is kept only while the panel is open and never logged.
- **Search (optional):** clicking Search presses your Spotlight keyboard shortcut for you, which macOS allows only with Accessibility permission that
  you grant yourself. The app does not record keystrokes or read Spotlight.

## Troubleshooting
- **"Open Anyway" is not shown:** try to open the app once first, then reopen Privacy & Security; the button appears after a blocked attempt.
- **No icons in the menu bar:** the menu bar may be full or hidden behind the notch; quit other menu bar apps or widen the space, then reopen. The app has no Dock icon.
- **The Wi-Fi panel shows no network name:** macOS reveals it only to apps allowed to use location. Click **Show Network Name**, or ignore it; Wi-Fi works without it.
- **Search does nothing:** it needs Accessibility permission that you grant yourself (see Privacy).
- **Quit or remove:** use the control hub's **Quit**; to uninstall, quit the app and drag it from Applications to the Bin. Settings live in
  `~/Library/Preferences/io.github.novaav.MenuBarStudio.plist`.

## Support
Questions and bug reports: this repository's [Issues](https://github.com/Novaav/menu-bar-studio-releases/issues) page. It is a free, one-person project
with no guaranteed response time. Please do not post private information.

## What has been verified, and what has not
Verified by the author on one Mac, in an isolated test build: a real end-to-end update (signed archive downloaded over HTTPS, verified, installed and
relaunched, settings kept); refusal of a deliberately altered archive and of a missing archive; 444 automated tests; strict-concurrency and Swift 6 builds
without warnings.
Also verified for the published 1.1.0: the download from this repository's Releases (through GitHub's redirect) is byte-identical to the author's packaged archive
(SHA-256 in the release notes), its EdDSA signature validates against the production public key, and the live update feed points to it.
**Not yet verified:** installation on another Mac and the first-install steps above; installing an update with the production key through the GitHub download redirect
(the first such update will be a later release); full VoiceOver and keyboard operation of every panel; Increase Contrast and Reduce Transparency.

## Licence
Free to use and proprietary. The complete application source is not published; selected excerpts may be shown for evaluation. The app's licence grants no rights to the source and does not limit rights under applicable law or GitHub's terms. Download only from this repository's Releases. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.
