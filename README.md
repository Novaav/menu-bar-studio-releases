# Menu Bar Studio

A macOS app that adds its own customizable status items to the menu bar: battery, Wi-Fi, weather, Spotlight search and a control hub. It reads only your own Mac's
data, keeps its settings in its own preferences, and has no account, telemetry or analytics.

**[Download the latest release](https://github.com/Novaav/menu-bar-studio-releases/releases/latest)** · macOS 13 or later · Apple silicon · not notarized (see [Installation](#installation))

## Features
- **Battery:** charge level, charging state and, when macOS provides one, the time estimate.
- **Wi-Fi:** connection state, Wi-Fi standard and band, and the network name if you allow it.
- **Weather:** current conditions for the places you add. Off until you turn it on.
- **Search:** opens Spotlight from the menu bar.
- **Control hub:** one panel to choose which items to show and to customize their icons.

The app has no Dock icon. Its items live in the menu bar and Apple's own menu bar items are left alone.

## Requirements
- macOS 13 or later.
- Apple silicon (arm64). Intel Macs are not supported.
- Tested on macOS 26. Versions 13 to 25 are supported by the build settings but have not been tested.

## Installation
The app is signed ad hoc. It does not have an Apple Developer ID and is not notarized, so macOS warns the first time you open it.
1. Download `MenuBarStudio-<version>-<build>.zip` from the [Releases](https://github.com/Novaav/menu-bar-studio-releases/releases) page and unzip it if your browser has not.
2. Drag **Menu Bar Studio** to **Applications** and open it from there, not from Downloads.
3. macOS says it cannot verify the app. Choose **Done**, open **System Settings > Privacy & Security**, scroll to **Security**, choose **Open Anyway** for Menu Bar Studio and
   confirm with your password. This is Apple's supported way to open an app you have decided to trust, and you do it once. (Older macOS versions may also accept Control-click > **Open**.)
4. The icons appear in the menu bar. Click the Control icon to open the control hub.

These steps have not yet been verified on a clean Mac other than the author's. If you do not want to open the app, delete the download; nothing runs until you choose **Open Anyway**.

**Check the download:** `shasum -a 256 MenuBarStudio-<version>-<build>.zip` should print the SHA-256 shown in the release notes. This detects a damaged or incomplete download.
It does not prove who made the file, because the number and the file come from the same place. Update signatures (below) are the protection for updates.

A published file is never replaced; a fix is a new version. GitHub's immutable-releases setting is on for this repository.

## Updates
Updates are manual. Choose **Check for Updates...** in the control hub. If a newer version exists, [Sparkle](https://sparkle-project.org) shows it and asks before it downloads,
installs and relaunches the app. Your settings are kept. If you never check, nothing is contacted.

A check contacts `novaav.github.io` for the update feed and, if you accept an update, `github.com`, which redirects the download to `release-assets.githubusercontent.com`.
These servers can see your IP address and the app's name and version. Sparkle verifies an EdDSA signature on the downloaded archive against a public key built into the app and
rejects an archive that fails. The matching private key is held only by the author.

**Permissions after an update:** each build is signed ad hoc, so an update can change the app's code signature. macOS may then ask again for Accessibility (Search) and
Location (Current Location, Wi-Fi network name). If Search or Current Location stops working, open **System Settings > Privacy & Security**, switch Menu Bar Studio off and on in
the relevant list (or remove it with the minus button and add it back), and try again. The release notes say whether a given release is expected to change this.

## Privacy
- No account, telemetry or analytics. No Screen Recording permission. Launch at Login is off until you switch it on.
- **Weather** is off until you opt in. Then the city text you type and the saved cities' coordinates, rounded to about 1 km, go to [Open-Meteo](https://open-meteo.com), which can see
  your IP address and states that its logs may contain coordinates and are deleted after 90 days. Weather data by Open-Meteo.com (CC BY 4.0); place names come from GeoNames.
- **Current Location** is optional. macOS asks for one location fix while the app is in use; it is not saved. The rounded position goes to Open-Meteo, and Apple's geocoder
  turns it into an area name.
- **Wi-Fi network name** is optional and requires your click. macOS reveals the name only to apps allowed to use location, so **Show Network Name** asks for that permission once.
  No location is read, saved or sent for this, and Wi-Fi works without it. The name is kept only while the panel is open and is never logged.
- **Search** presses your Spotlight keyboard shortcut for you, which macOS allows only with Accessibility permission that you grant. The app does not record keystrokes or read Spotlight.

## Troubleshooting
- **Open Anyway is not shown:** try to open the app once first, then reopen Privacy & Security. The button appears after a blocked attempt.
- **No icons in the menu bar:** the menu bar may be full or hidden behind the notch. Quit other menu bar apps or free some space, then reopen the app.
- **No Wi-Fi network name:** click **Show Network Name** and allow Location, or ignore it.
- **Search does nothing:** it needs Accessibility permission (see Privacy and the note under Updates).
- **No battery time estimate:** the app shows one only when macOS provides it; right after a power change it can read "calculating" for a while.
- **Quit or remove:** use **Quit** in the control hub. To uninstall, quit the app and drag it from Applications to the Bin. Settings are in
  `~/Library/Preferences/io.github.novaav.MenuBarStudio.plist`.

## Support
Questions and bug reports: [Issues](https://github.com/Novaav/menu-bar-studio-releases/issues). This is a free, one-person project with no guaranteed response time.
Please do not post private information.

## Verification and limitations
Each release is built from a recorded source commit, checked by an automated test suite and release checks, and published with its SHA-256 and update signature. The release notes
list what was verified for that release.

Not yet verified:
- installation and the steps above on a Mac other than the author's;
- an update with the production key through GitHub's download redirect, until the release notes say otherwise;
- full VoiceOver and keyboard operation of every panel, Increase Contrast and Reduce Transparency.

## Licence
Free to use and proprietary. The complete application source is not published; selected excerpts may be shown for evaluation. The licence grants no rights to the source and does not
limit rights under applicable law or GitHub's terms. Download only from this repository's Releases. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.
