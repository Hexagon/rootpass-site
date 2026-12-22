---
title: "Sync"
nav_order: 3
parent: "Guide"
description: "Sync rootpass between devices: only on one device, directly between devices, or through a sync server that only sees ciphertext."
---

# Sync

Your vault is always kept, encrypted, on each device, and works offline. How devices stay in step is your choice.

| Way | What the server holds | Good for |
|---|---|---|
| **Local only** | Nothing; no server at all | One device, or moving the vault by hand with an encrypted [export file](/guide/backup/) |
| **Direct** | No vault. The server only introduces your devices; they sync with each other over an encrypted WebRTC connection while both are unlocked | Keeping no copy on any server |
| **Server copy** (default with a server) | An encrypted copy of your vault, which it cannot read | Devices that are rarely unlocked at the same time; recovery with the kit without an export file |

You choose when you set up a new rootpass, where **Only on this device** is preselected, and at any time under
**Sync**: **Only on this device**, or **Sync with a server** and its address. With a server, the
checkbox **Keep an encrypted copy of the stores on the server** picks between a server copy (ticked) and direct sync;
it applies to every device. Clearing the box deletes the server's copy first; ticking it again uploads it. When two
devices change the same item, the later change wins and the other is kept as a visibly marked conflict copy until you
save or delete it.

Turning sync off asks whether to keep the server for your other devices or to delete everything on the server.

## The server only sees ciphertext

The sync server, `rootpassd`, stores and passes on encrypted data and public keys. It cannot read your items, add
items, or change them; a server that rolls back, drops or reorders changes is noticed by your devices. It does see
metadata such as when you sync and roughly how large your vault is. The
[threat model](https://github.com/rootcard/rootpass/blob/main/docs/THREAT_MODEL.md) lists what a malicious or broken
server can and cannot do.

## Choose a server

Neither client comes with a server: you type the address of the one you want to use.
[Run your own server](/guide/server/) says what it takes. If somebody else runs it, they cannot read your vault, but
they see the metadata above, and you depend on them to keep the server up. rootpass is not
[externally reviewed](/security/#review-status): use it with test data only.

## Move to another server

A device syncs with one server at a time. To move, open **Sync** on a device and choose **Move to another server**,
type the new address and choose **Move**. rootpass first brings the device up to date, then copies your vault to the
new server and keeps your choice of a server copy or direct sync. Nothing changes on the device until the new server
holds the same vault.

Each device moves by itself, the same way. On the last device, tick **This is my last device: delete everything on the
old server**, so that the old server keeps nothing. With rootcard, the deletion needs your rootcard password, and so
does the new server if it does not know the device yet.

## Details

[SPEC §11](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#11-sync-server) specifies the server, its HTTP
API and direct sync (SRV and PER rules).
