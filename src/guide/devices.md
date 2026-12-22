---
title: "Devices"
nav_order: 2
parent: "Guide"
description: "Add, list and remove devices in rootpass; removing a lost device gives the vault a new key."
---

# Devices

Every device has its own second half of the key and its own entry in your vault. Adding a device needs a device where
rootpass is already unlocked; removing one locks it out of everything written afterwards.

## Add a device

1. On the new device, set up rootpass with the same rootcard identity, or with the account id and master password of
   your rootpass. Choose **Add this browser to my rootpass on another device** (on Android: **Add this phone**) and type
   the address of the sync server your other devices use: the new device finds your rootpass there.
2. The new device shows a code, and on Android also a QR code. The code works once and for 10 minutes.
3. On a device where rootpass is unlocked, open **Sync → Add a device** in the extension, or **Settings → Add a
   device** on Android, and type the code or scan the QR code.
4. Check the device name it shows, and approve.

The code travels through you, not through the server, so a server cannot slip in a device of its own.

Devices without a sync server are added from an [export file](/guide/backup/) with the emergency kit instead.

## List devices

The device list shows every device with the date it was added. Devices with a weaker authenticator are marked. With a
sync server, it also shows when each device last signed in there, which helps to find a lost or unused one.

## Remove a device

Removing a device, for example a lost phone, takes it out of the vault and gives the vault a new key, so the removed
device cannot read anything written after that. It can still read what it had before: change the passwords that
matter most to you. Removing works offline too.

You can also give the vault a new key at any time (*New store key*).

## Details

[SPEC §9](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#9-enrolling-a-device) (enrollment, ENR-1 to
ENR-4) and [SPEC §10](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#10-revoking-a-device-and-rotating-the-store-key)
(revocation and new keys, ROT-1 to ROT-4).
