---
title: "Guide"
nav_order: 2
description: "Set up rootpass: create a vault with rootcard or a master password, the emergency kit, and the first device."
---

# Getting started

This guide is for people who use rootpass. How rootpass works inside, rule by rule, is in the repository's
[specification](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md); this site explains it in plain words and
links there.

## Choose the first half of your key

When you set up the first device, rootpass asks where the first half of the key comes from. This is chosen once, for a
new rootpass, and cannot be changed later; further devices use what the first one chose.

| | rootcard identity (recommended) | Master password |
|---|---|---|
| What you type | Your rootcard host, handle and rootcard password | A master password of at least 12 characters, twice |
| Where the half lives | In your rootcard vault, read with your rootcard password | Nowhere: it is derived from the password (Argon2id) on the device |
| If you forget it | rootcard's own recovery card brings the identity back | Nobody can reset it. Lose it and your devices, and the vault is gone, kit or not |
| Emergency kit | The kit and your rootcard identity together open everything | The kit and the master password together open everything: never keep them in the same place |

Moving from one to the other means a new rootpass: export from the old one and import into the new one
([Backup and recovery](/guide/backup/)).

A master password can be changed under **Settings → Advanced settings → Change the master password**. You get a new
emergency kit at the same time, and the old kit stops working. Your other devices keep working and ask for the new
password the next time you unlock them.

## Set up the first device

1. [Install](/install/) the extension or the Android app and open it.
2. Choose the first half (above) and sign in, or type your master password twice.
3. Name the device and choose **Start a new rootpass**.
4. Choose whether to use a sync server; see [Sync](/guide/sync/). You type the address of the
   server you choose; none is preset.
5. The device asks for its own authenticator: a passkey in the browser, or biometrics or the screen lock on Android.
   This is the second half of the key, and it never leaves the device.
6. Save your **emergency kit**. It is shown once. With rootcard you retype two of its groups to show it is saved;
   with a master password you confirm that you saved it, together with the account id printed on it. Keep it apart
   from your rootcard recovery card, or from anything that holds your master password.

Then add your passwords, or [import](/guide/backup/#import) them from another password manager.

## Next

- [Unlocking](/guide/unlock/): everyday and strict mode, and when rootpass asks for your password again.
- [Devices](/guide/devices/): add a second browser or a phone, and remove a lost one.
- [Sync](/guide/sync/): local only, directly between devices, or through a server.
- [Autofill](/guide/autofill/): filling logins, cards and one-time codes.
- [Backup and recovery](/guide/backup/): the emergency kit, export files and import.
