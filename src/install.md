---
title: "Install"
nav_order: 1
description: "Install rootpass from the Chrome Web Store or a GitHub release, in Firefox, on Android from Google Play (testers) or the APK, and check downloads with SHA256SUMS."
---

# Install

> [!WARNING]
> rootpass is a pre-release that nobody outside the project has reviewed ([review status](/security/#review-status)).
> There is no guarantee that everything works, so keep a separate backup of your passwords.

Every release is on the repository's [Releases](https://github.com/rootcard/rootpass/releases) page, with the
browser extension, the Android app and a `SHA256SUMS` file. The release notes say what changed.

## Browser extension

rootpass runs in Chrome, Edge and Firefox (Manifest V3).

### Chrome and Edge

**From the Chrome Web Store.** Install
[rootpass](https://chromewebstore.google.com/detail/rootpass/acopaaadbgidpgfkfaneiiplmgnmlbnb) and it updates itself.
In Edge, allow extensions from other stores when Edge asks. The store can be a few days behind the newest release
while a version is in review.

**From a release.** Download `rootpass-extension-<version>.zip` from the newest
[release](https://github.com/rootcard/rootpass/releases) and unzip it. Open `chrome://extensions` (or
`edge://extensions`), turn on *Developer mode*, choose *Load unpacked* and pick the folder. The release build has the
same extension ID as the store version (`acopaaadbgidpgfkfaneiiplmgnmlbnb`), so either one updates the other in place.
A build from before 0.3.0 had another ID: remove it and [join again as a device](/guide/devices/) after an export, or
with your [emergency kit](/guide/backup/) at hand.

### Firefox

rootpass runs in Firefox 153 or later on the desktop, also ESR. Firefox installs only add-ons that Mozilla has signed,
and rootpass is not on addons.mozilla.org yet. Until it is, you can load it to try it out:

1. Download `rootpass-firefox-<version>.zip` from the newest [release](https://github.com/rootcard/rootpass/releases)
   and unzip it.
2. Open `about:debugging#/runtime/this-firefox`, choose *Load Temporary Add-on* and pick `manifest.json` in the folder.

Firefox removes an add-on loaded this way, and may remove its data, when it closes. Do not let it be your only device.

You need a passkey: Windows Hello, macOS 15 or later, or a security key. On Linux, Firefox supports security keys only.
Firefox asks for your consent when you first turn on sync, sign in with rootcard or start the breach check. Without it,
rootpass sends nothing.

### After installing

Open rootpass from the toolbar and [set it up](/guide/).

## Android

rootpass runs on Android 11 or later.

> [!IMPORTANT]
> **Android testers wanted.** Rootpass is in closed testing on Google Play, and we need testers for at least 14 days.
> Email the Google account you use in Google Play, and your country, to
> [hexagon@56k.guru](mailto:hexagon@56k.guru?subject=Rootpass%20tester) to be included. Once you are on the list,
> [join the test on Google Play](https://play.google.com/apps/testing/guru.k56.rootpass) with that account;
> the link works for listed testers only.
> Please keep a separate backup of your passwords.

**From Google Play.** For listed testers only, until the closed test is over:
[join the test](https://play.google.com/apps/testing/guru.k56.rootpass) with the Google account you signed up with, install
rootpass from the link on that page and continue with step 2 below. Google Play updates it.

**From a release.**

1. Download `rootpass-<version>.apk` from the newest [release](https://github.com/rootcard/rootpass/releases) on the
   phone, open it and allow installs from your browser or file manager when Android asks.
2. Open rootpass and [set it up](/guide/), or add the phone to a vault you already have
   ([Devices](/guide/devices/)).
3. Turn on [autofill](/guide/autofill/#android).

Releases are signed with the rootpass release key; its certificate's SHA-256 starts with `86:D2:D3:6B`. A newer
release installs over an older one and keeps your data.

## Check a download

The `SHA256SUMS` file in each release holds the SHA-256 of every file in it. In the folder you downloaded to:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Builds from CI

Builds of every change to `main` come from CI, before they are released: open the newest successful run under
[Actions → CI](https://github.com/rootcard/rootpass/actions/workflows/ci.yml) and download the artifact
`rootpass-extension`, `rootpass-extension-firefox` or `rootpass-android-release`. They are for testing changes, not for daily use.

## Build it yourself

The repository's [AGENTS.md](https://github.com/rootcard/rootpass/blob/main/AGENTS.md) lists the commands that build
and test every part, and [docs/ANDROID.md](https://github.com/rootcard/rootpass/blob/main/docs/ANDROID.md) what the
Android build needs. The Rust core is on crates.io as [`rootpass`](https://crates.io/crates/rootpass) and the server as
[`rootpass-server`](https://crates.io/crates/rootpass-server).
