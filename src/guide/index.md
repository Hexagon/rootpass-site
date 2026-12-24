---
title: "Guide"
nav_order: 2
description: "Set up rootpass: create a vault with a master password or rootcard, the emergency kit, and the first device."
---

# Getting started

This guide is for people who use rootpass. How rootpass works inside, rule by rule, is in the repository's
[specification](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md); this site explains it in plain words and
links there.

## Choose the first half of your key

When you set up the first device, rootpass asks where the first half of the key comes from. A master password is
preselected; the rootcard fields appear when you pick rootcard. This is chosen once, for a
new rootpass, and cannot be changed later; further devices use what the first one chose.

| | Master password | rootcard identity |
|---|---|---|
| What you type | A master password of at least 12 characters, twice | Your rootcard host, handle and rootcard password |
| Where the half lives | Nowhere: it is derived from the password (Argon2id) on the device | In your rootcard vault, read with your rootcard password |
| If you forget it | Nobody can reset it. Lose it and your devices, and the vault is gone, kit or not | rootcard's own recovery card brings the identity back |
| Emergency kit | The kit and the master password together open everything: never keep them in the same place | The kit and your rootcard identity together open everything |

Moving from one to the other means a new rootpass: export from the old one and import into the new one
([Backup and recovery](/guide/backup/)).

A master password can be changed under **Settings → Advanced settings → Change the master password**. You get a new
emergency kit at the same time, and the old kit stops working. Your other devices keep working and ask for the new
password the next time you unlock them.

## Set up the first device

1. [Install](/install/) the extension or the Android app and open it.
2. Choose **Start a new rootpass** and the first half (above): type a master password twice, or pick rootcard and sign
   in.
3. Your passwords stay on this device unless you turn on **Sync with a server** and type the address of the server you
   choose; none is preset. You can also turn it on later. See [Sync](/guide/sync/).
4. Under **More options** you can name the device and choose [strict mode](/guide/unlock/#strict-mode). Then choose
   **Create Rootpass**.
5. The device asks for its own authenticator: a passkey in the browser, or biometrics or the screen lock on Android.
   This is the second half of the key, and it never leaves the device.
6. Write down your **emergency kit**, or print it from the extension. It is shown once. With rootcard you retype two of its groups to show it is saved;
   with a master password you confirm that you saved it, together with the account id printed on it. Keep it apart
   from your rootcard recovery card, or from anything that holds your master password.
7. Choose **Open Rootpass**.

Then add your passwords, or [import](/guide/backup/#import) them from another password manager.

Your vault starts with one store. You can add more under **Settings → Stores**, for example to keep work apart from
private. Every store opens with the same unlock, and your devices, the emergency kit and export files cover them all.

## Next

- [Unlocking](/guide/unlock/): everyday and strict mode, and when rootpass asks for your password again.
- [Devices](/guide/devices/): add a second browser or a phone, and remove a lost one.
- [Sync](/guide/sync/): local only, directly between devices, or through a server.
- [Autofill](/guide/autofill/): filling logins, cards and one-time codes.
- [Backup and recovery](/guide/backup/): the emergency kit, export files and import.
