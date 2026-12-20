---
title: "Sync"
nav_order: 3
parent: "Guide"
---

# Sync

Your vault is always kept, encrypted, on each device, and works offline. How devices stay in step is your choice.

| Way | What the server holds | Good for |
|---|---|---|
| **Local only** | Nothing; no server at all | One device, or moving the vault by hand with an encrypted [export file](/guide/backup/) |
| **Direct** | No vault. The server only introduces your devices; they sync with each other over an encrypted WebRTC connection while both are unlocked | Keeping no copy on any server |
| **Server copy** (default with a server) | An encrypted copy of your vault, which it cannot read | Devices that are rarely unlocked at the same time; recovery with the kit without an export file |

You choose under **Sync**. Switching from a server copy to direct deletes the server's copy first; switching back
uploads it again. When two devices change the same item, the later change wins and the other is kept as a visibly
marked conflict copy until you save or delete it.

## The server only sees ciphertext

The sync server, `rootpassd`, stores and passes on encrypted data and public keys. It cannot read your items, add
items, or change them; a server that rolls back, drops or reorders changes is noticed by your devices. It does see
metadata such as when you sync and roughly how large your vault is. The
[threat model](https://github.com/rootcard/rootpass/blob/main/docs/THREAT_MODEL.md) lists what a malicious or broken
server can and cannot do.

## The test server

`https://pass.56k.guru` is the project's test server and the default in both clients.
Until the [external review](/security/#review-status), use it with test data only.

A server must allow master-password identities for you to sync one through it; `pass.56k.guru` does.

## Run your own server

`rootpassd` is a single Rust binary that speaks plain HTTP on a local port behind a TLS proxy and keeps one file per
identity. Install it with `cargo install rootpass-server`, or build it from the repository. The repository's
[docs/DEPLOYING.md](https://github.com/rootcard/rootpass/blob/main/docs/DEPLOYING.md) is the guide: the systemd
service, the proxy, quotas, master-password identities and STUN/TURN servers for direct sync.

## Details

[SPEC §11](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#11-sync-server) specifies the server, its HTTP
API and direct sync (SRV and PER rules).
