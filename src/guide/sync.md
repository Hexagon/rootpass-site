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

You choose under **Sync**: **Only on this device**, or **Sync with a server** and its address. With a server, the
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

## The official server

`https://pass.56k.guru` is the project's official server and the default in both clients. Anyone can sync through it
for free, also with a master password; you never need a server of your own. rootpass is not
[externally reviewed](/security/#review-status): use it with test data only.

## Run your own server

`rootpassd` is a single Rust binary behind a TLS proxy. [Run your own server](/guide/server/) says what it takes.

## Switch to another server

A device syncs with one server at a time. To move, on each device: open **Sync**, turn sync off with *Keep it for my
other devices*, then choose **Sync with a server** again and type the new address. The first device to arrive uploads
your vault. To remove your data from the old server, choose *Delete everything on the server* instead on the last
device you move. A guided move is [issue #100](https://github.com/rootcard/rootpass/issues/100).

## Details

[SPEC §11](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#11-sync-server) specifies the server, its HTTP
API and direct sync (SRV and PER rules).
