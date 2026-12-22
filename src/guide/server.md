---
title: "Run your own server"
nav_title: "Own server"
nav_order: 6
parent: "Guide"
description: "Self-host the rootpass sync server rootpassd: one Rust binary behind a TLS proxy that only stores ciphertext. Optional: rootpass also works without a server."
---

# Run your own server

rootpass works without a server, on one device. To sync several devices you need one, and with your own the encrypted
data and the metadata (when you sync, how large your vault is) stay on a machine you control.

## What it takes

- A Linux machine that your devices can reach over HTTPS, with a domain name.
- `rootpassd`, a single Rust binary: `cargo install rootpass-server`, or build it from the repository.
- A TLS proxy in front of it, such as Caddy or nginx. `rootpassd` speaks plain HTTP on a local port only.
- Optionally a STUN/TURN server, so that [direct sync](/guide/sync/) also works between different networks.

`rootpassd` keeps one file per identity and needs no database. If anyone can reach the server, also set limits for the
whole server. At a limit it takes nothing that needs more room, but keeps what it holds, and you can raise the limits
later.

You decide whether the server accepts people who use a master password, a rootcard identity or both. Both are on by
default, and you can turn off one of them (`ROOTPASSD_PASSWORD_ACCOUNTS=0` or `ROOTPASSD_ROOTCARD_ACCOUNTS=0`). In
version 0.6.2 and earlier, master passwords are off until you set `ROOTPASSD_PASSWORD_ACCOUNTS=1`. The clients
preselect a master password, so you probably want them on.

The repository's [docs/DEPLOYING.md](https://github.com/rootcard/rootpass/blob/main/docs/DEPLOYING.md) is the guide:
the systemd service, every setting, the proxy, quotas and the checks after a deploy.

## Use it

In the client, open **Sync**, choose **Sync with a server** and type your server's address. Each device registers
once; with rootcard it asks for your rootcard password for that. To move a vault you already sync elsewhere, see
[Move to another server](/guide/sync/#move-to-another-server).
