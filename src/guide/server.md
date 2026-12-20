---
title: "Run your own server"
nav_title: "Own server"
nav_order: 6
parent: "Guide"
description: "Self-host the rootpass sync server rootpassd: one Rust binary behind a TLS proxy that only stores ciphertext. Optional; the official server is free."
---

# Run your own server

You do not need a server of your own: the [official server](/guide/sync/#the-official-server) `https://pass.56k.guru`
is free for anyone and the default in both clients. Run your own when you want the encrypted data and the metadata
(when you sync, how large your vault is) on a machine you control.

## What it takes

- A Linux machine that your devices can reach over HTTPS, with a domain name.
- `rootpassd`, a single Rust binary: `cargo install rootpass-server`, or build it from the repository.
- A TLS proxy in front of it, such as Caddy or nginx. `rootpassd` speaks plain HTTP on a local port only.
- Optionally a STUN/TURN server, so that [direct sync](/guide/sync/) also works between different networks.

`rootpassd` keeps one file per identity and needs no database. Master-password identities are off by default and
must be allowed on the server before they can sync through it.

The repository's [docs/DEPLOYING.md](https://github.com/rootcard/rootpass/blob/main/docs/DEPLOYING.md) is the guide:
the systemd service, every setting, the proxy, quotas and the checks after a deploy.

## Use it

In the client, open **Sync**, choose **Sync with a server** and type your server's address. Each device registers
once; with rootcard it asks for your rootcard password for that. To move a vault you already sync elsewhere, see
[Switch to another server](/guide/sync/#switch-to-another-server).
