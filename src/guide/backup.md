---
title: "Backup and recovery"
nav_title: "Backup"
nav_order: 5
parent: "Guide"
description: "Back up rootpass with encrypted export files and the emergency kit; import from Bitwarden, Proton Pass, 1Password, Apple Passwords, KeePass and browsers."
---

# Backup and recovery

## The emergency kit

The emergency kit is a code, starting `RP1-`, that rootpass shows once when you create your vault. It replaces the
device half of the key when every device is lost:

- with rootcard, the kit and your rootcard identity (with its password) together open everything;
- with a master password, the kit and the master password together open everything. The kit also states your
  account id.

Write it down, or choose **Print** in the extension, on a printer of your own. Do not save it as a file, since files get
copied. The Android app does not print.

The kit alone opens nothing. Keep it on paper, away from your rootcard recovery card and from anything that
holds your master password, and never write the password on it.

If a kit may have been seen by someone else, make a **new emergency kit** under the settings. The vault then gets a
new key, and the old kit stops working for anything written afterwards.

## Recover after losing every device

1. Install rootpass on a new device and choose **Recover with my emergency kit** (on Android: **Recover with the
   emergency kit**).
2. Choose what opens your rootpass, a master password (with the account id from the kit) or rootcard, and type the kit.
3. Give the sync server that holds your vault or, if you use direct sync or no server, an export file. rootpass recovers
   every store it can and says how many it could not.
4. Remove the lost devices under [Devices](/guide/devices/#remove-a-device) at once.

## Export

- **Encrypted export file.** Holds your whole vault, encrypted as on the devices. rootpass shows how long it has been
  since the last one. Restore it on any device of your rootpass; with the kit it also brings back a vault without any
  device. Make one regularly.
- **Unencrypted export** to Bitwarden JSON or CSV, for moving to another password manager. rootpass warns you first, and
  with rootcard asks for your rootcard password: the file holds every password in plain text.

## Import

rootpass imports from Bitwarden, Proton Pass, 1Password, Apple Passwords, KeePassXC, KeePass, Chrome, Edge and
Firefox, and restores items from a rootpass export file. Delete the exported file from the other password manager
when you are done.

## Details

[SPEC §5](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#5-the-emergency-kit) (the kit, KIT-1 to KIT-5),
[SPEC §8.3](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#83-unlock-with-the-kit) (UNL-4) and
[SPEC §12](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#12-export-and-import) (export and import).
