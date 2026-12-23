---
title: "Privacy policy"
nav_order: 6
description: "What the rootpass browser extension and Android app store, what they send, to whom and when, and how to delete it."
---

# Privacy policy

This policy covers the rootpass clients: the extension for Chrome, Edge and Firefox, and the Android app.
Last changed 23 December 2026.

**In short:** your vault is encrypted on your device. The clients contain no analytics, ads, trackers or crash
reporting. They contact only the services listed below, and only for what is described there.

## What stays on your device

- Your logins, cards, identities, notes and one-time code keys, encrypted. They are decrypted only while rootpass is
  unlocked.
- Your device's keys, protected by a passkey in the browser, or by biometrics or the screen lock on Android. rootpass
  never sees your fingerprint or face: the device checks them and only answers yes or no.
- Your settings, and when and why rootpass last locked. If the Android app crashes, it keeps a short note about the
  error on the phone. None of this is sent.

Your master password and your emergency kit are never sent to anyone. The Android app takes no part in Android's cloud
backup.

## What is sent, to whom and when

| To | When | What |
|---|---|---|
| **The sync server you choose** | Only if you turn sync on | See [the next section](#the-sync-server-you-choose) |
| **Your rootcard home** (the service that holds your rootcard identity) | Only if you use a rootcard identity: at setup, and when rootpass asks for your rootcard password or checks that the identity is unchanged | Your handle and the sign-in. Your rootcard password itself is not sent. The rootpass key you store there is encrypted for your identity |
| **Your other devices** | Only with direct sync | Encrypted vault data, straight between the devices. They see each other's network address, and a relay (TURN) server your sync server points to may carry the encrypted traffic |
| **Have I Been Pwned** (`api.pwnedpasswords.com`) | Only when you start the breach check | The first five characters of a SHA-1 hash of each password. Not the password, the username or the site |
| **Websites that an Android app names as its own** | On Android, when that app shows a form you could fill in with rootpass | A request for the site's public `assetlinks.json` file, to check that the app belongs to the site |

In Firefox, the browser asks for your consent before rootpass sends anything to the first four, and nothing is sent
without it. You can take it back under **Add-ons → Rootpass → Permissions and data**.

As with any connection, whoever is contacted sees your network (IP) address. rootpass sells no data and shares none for
advertising.

## The sync server you choose

rootpass works without a server, and none is preset. If you turn sync on, you choose the server, and whoever runs it is
responsible for the data it holds; ask them about their logs and how long they keep data. If you
[run your own](/guide/server/), that is you.

The server gets:

- your vault as encrypted data it cannot read, unless you choose [direct sync](/guide/sync/), where it keeps no vault;
- your account id, your devices' ids and public keys, and with a rootcard identity its public log, which can include
  your handle;
- metadata: the number of items and their approximate sizes, when changes are made, and when each device last signed in,
  to the hour;
- your IP address, which the server software uses to limit the number of requests.

## What the clients can access

- **Web pages (extension).** Only the page you are on, and only when you open rootpass there. It reads the page's
  address to find matching logins, fills in what you choose, and reads the login fields if you choose to save a login. It
  does not record your browsing.
- **Other apps (Android).** If you turn on rootpass as your autofill service, Android shows it the fields of the screen
  you are filling in. rootpass reads the app's name and signature to match logins to the right app or browser. It sends
  no list of your apps.
- **Camera (Android).** Only to scan a QR code when you choose to. The picture is read on the phone and not saved.
- **Clipboard.** rootpass writes what you copy and clears it after 30 seconds.

The extension's use of information received from Chrome follows the
[Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq),
including its Limited Use requirements.

## Delete your data

- **On a device:** remove the extension, or uninstall the app. That deletes everything rootpass keeps on it. A
  passkey made for the extension (in Firefox under the name `passkey.rootpass.56k.guru`, where there is no website) stays where your passkeys are kept until you delete it there. Export your vault first
  if it is your only copy.
- **On the sync server:** open **Sync** in rootpass, turn sync off and choose **Delete everything on the server**. It
  deletes the encrypted vault, the devices and the registration at once. If you no longer have a device with
  rootpass, ask whoever runs the server; they need your account id, which is printed on the emergency kit if you use a
  master password.
- **At your rootcard home:** your rootcard identity is separate from rootpass and is managed there.

## This website

The website, not the clients, uses the visitor statistics service WebPulse Analytics, whose script runs when you open a
page here. The site is hosted by GitHub Pages, which receives your IP address.

## Changes and contact

Changes are published on this page, and its
[history](https://github.com/hexagon/rootpass-site/commits/main/src/privacy.md) is public. rootpass is maintained by
[Hexagon](https://github.com/Hexagon). Questions about this policy: [hexagon@56k.guru](mailto:hexagon@56k.guru).
