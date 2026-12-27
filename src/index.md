---
title: "Overview"
nav_order: 0
seo_title: "rootpass: open-source end-to-end encrypted password manager"
description: "Free, open-source, end-to-end encrypted password manager for Chrome, Edge, Firefox and Android. Unlock with a master password or rootcard; sync is optional and self-hostable."
metas:
  title: =seo_title
---

# rootpass

<img class="hero-icon" src="/assets/rootpass.png" width="96" height="96" alt="rootpass icon">

<p class="lead">An end-to-end encrypted password manager, unlocked with a master password or your <a href="https://github.com/rootcard/rootcard">rootcard</a> identity. For Chrome, Edge, Firefox and Android, with an optional sync server that only ever sees ciphertext. Free and open source; no server is needed on one device, and you can <a href="/guide/server/">run your own</a>.</p>

<p class="stores">
<a href="https://chromewebstore.google.com/detail/rootpass/acopaaadbgidpgfkfaneiiplmgnmlbnb"><strong>Chrome Web Store</strong> <span>Chrome and Edge</span></a>
<a href="https://addons.mozilla.org/firefox/addon/rootpass-password-manager/"><strong>Firefox Add-ons</strong> <span>Firefox 153 or later</span></a>
<a class="test" href="/install/#android"><strong>Google Play</strong> <span>Android, testers only</span></a>
</p>

<p class="links"><a href="/install/">All downloads</a> <a href="/guide/">Guide</a> <a href="/security/">Security</a> <a href="/compare/">Compared</a> <a href="https://github.com/rootcard/rootpass">Source code</a></p>

> [!IMPORTANT]
> **Android testers wanted.** Rootpass is in closed testing on Google Play, and we need testers for at least 14 days.
> Email the Google account you use in Google Play, and your country, to
> [hexagon@56k.guru](mailto:hexagon@56k.guru?subject=Rootpass%20tester) to be included. Once you are on the list,
> [join the test on Google Play](https://play.google.com/apps/testing/guru.k56.rootpass) with that account;
> the link works for listed testers only.
> Please keep a separate backup of your passwords.

> [!WARNING]
> **Not externally reviewed.** rootpass works end to end, but nobody outside the project has reviewed its design or
> code. Internal reviews, for example by Claude Fable, are made continuously ([review status](/security/#review-status)).
> There is no guarantee that everything works, so keep a separate [backup](/guide/backup/) of your passwords.

## How it works

![Something you know (a master password or your rootcard identity) gives half 1, a device you hold (a passkey in the browser, Android Keystore with biometrics) gives half 2; only both together open the rootpass vault. The emergency kit can replace half 2. Sync: local only with an encrypted export file, direct sync over WebRTC, or sync via rootpassd, which sees only ciphertext.](/assets/how-it-works.png)

- **Two halves.** Your vault opens only with something you know together with a device you hold. The first half
  comes from a master password, or from your rootcard identity, behind your rootcard password. The second half comes
  from the device: a passkey in the browser, or the Android Keystore behind biometrics or the screen lock. Neither half
  opens anything on its own. See [Unlocking](/guide/unlock/).
- **Local first.** Everything is encrypted on each device and works offline.
- **Sync of your choice.** Keep your vault on one device and move it with an encrypted export file, let your devices
  sync directly with each other, or let a sync server keep an encrypted copy. See [Sync](/guide/sync/).
- **Emergency kit.** A printed code that, together with your rootcard identity or master password, brings everything
  back if every device is lost. See [Backup and recovery](/guide/backup/).
- **No new cryptography.** rootpass uses rootcard's primitives and nothing else. See [Security](/security/).

## Features

Logins (with several addresses each), notes, cards, identities, SSH keys and PKI keys with certificates. Autofill of
logins, cards, identities and one-time codes; one-time codes (TOTP); a password generator; password health (weak,
reused and old passwords, and a breach check you start yourself); folders; several stores, each with its own items; import from Bitwarden, Proton Pass, 1Password, Apple Passwords, KeePassXC, KeePass, Chrome, Edge and Firefox;
encrypted export, and unencrypted export to Bitwarden JSON or CSV.

Both clients have the same features, except where a platform has no use for one. The repository's
[feature matrix](https://github.com/rootcard/rootpass/blob/main/docs/FEATURES.md) lists, feature by feature, what the
extension and the Android app offer and what is still missing.

Sharing, secure links, attachments and passkeys come later; the roadmap is the
[issue list](https://github.com/rootcard/rootpass/issues).

## Clients

| Client | Platform | Everyday unlock | Get it |
|---|---|---|---|
| Browser extension | Chrome, Edge and Firefox (Manifest V3) | Passkey (WebAuthn PRF) | [Install](/install/#browser-extension) |
| Android app | Android 11 or later | Biometrics or screen lock (Keystore) | [Install](/install/#android), [Google Play](https://play.google.com/apps/testing/guru.k56.rootpass) (testers) |
| Sync server `rootpassd` | Linux, behind a TLS proxy | n/a | [Own server](/guide/server/) |
