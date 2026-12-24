---
title: "Run your own server"
nav_title: "Own server"
nav_order: 6
parent: "Guide"
description: "Self-host the rootpass sync server rootpassd: with Docker Compose or as a single binary. It only stores ciphertext. Optional: rootpass also works without a server."
---

# Run your own server

rootpass works without a server, on one device. To sync several devices you need one, and with your own the encrypted
data and the metadata (when you sync, how large your vault is) stay on a machine you control.

## What it takes

- A Linux machine (x86_64 or arm64) that your devices can reach over HTTPS, with a domain name.
- Docker with Compose 2.24 or later, or a TLS proxy such as Caddy or nginx that you set up yourself.
- Optionally a STUN/TURN server, so that [direct sync](/guide/sync/) also works between different networks.

## Install with Docker

Nothing has to be built. The compose file runs `rootpassd` and Caddy, which gets the TLS certificate. Point your domain
to the machine, leave ports 80 and 443 free for it, and run:

```bash
mkdir rootpass && cd rootpass
curl -fLo compose.yaml https://github.com/rootcard/rootpass/releases/latest/download/compose.yaml
echo 'ROOTPASS_DOMAIN=pass.example.org' > .env      # your domain
docker compose up -d
```

If you already have a TLS proxy, you can run only the image, `ghcr.io/rootcard/rootpassd`. Without Docker, download the
binary for Linux from the [latest release](https://github.com/rootcard/rootpass/releases/latest). The repository's
[docs/DEPLOYING.md](https://github.com/rootcard/rootpass/blob/main/docs/DEPLOYING.md) is the guide to both, and to every
setting, upgrades and the checks after an installation.

## Keep the data

With the compose file, everything the server stores is in the Docker volume `rootpass_data`. It stays when you restart,
upgrade or run `docker compose down`. `docker compose down -v` deletes it, so leave out `-v`.

If you run only the image, always mount something at `/data`, for example with `-v rootpassd:/data`. Without it, the
server starts empty the next time you make the container.

Make a backup now and then, and keep it on another machine. The server can run meanwhile:

```bash
docker compose cp rootpassd:/data "backup-$(date +%F)"
```

To restore it, or to keep the data in a folder of your own, see
[Where Docker keeps the data](https://github.com/rootcard/rootpass/blob/main/docs/DEPLOYING.md#where-docker-keeps-the-data).

## Good to know

`rootpassd` keeps one file per identity and needs no database. If anyone can reach the server, it
needs limits for the whole server; the compose file sets them, otherwise you do. At a limit it takes nothing that
needs more room, but keeps what it holds, and you can raise the limits later.

You decide whether the server accepts people who use a master password, a rootcard identity or both. Both are on by
default, and you can turn off one of them (`ROOTPASSD_PASSWORD_ACCOUNTS=0` or `ROOTPASSD_ROOTCARD_ACCOUNTS=0`). In
version 0.6.2 and earlier, master passwords are off until you set `ROOTPASSD_PASSWORD_ACCOUNTS=1`. The clients
preselect a master password, so you probably want them on.

## Use it

In the client, open **Sync**, choose **Sync with a server** and type your server's address. Each device registers
once; with rootcard it asks for your rootcard password for that. To move a vault you already sync elsewhere, see
[Move to another server](/guide/sync/#move-to-another-server).
