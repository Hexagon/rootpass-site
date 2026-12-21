---
title: "Security"
nav_order: 3
description: "rootpass security in plain words: what it promises, what it does not, and its review status, with links to the spec and threat model."
---

# Security

This page explains rootpass's security in plain words. It is a summary: the normative documents are in the
repository, and where this page and they differ, the repository is right.

| Document | What it holds |
|---|---|
| [spec/SPEC.md](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md) | The format and every rule, with stable ids such as `[UNL-3]` |
| [docs/THREAT_MODEL.md](https://github.com/rootcard/rootpass/blob/main/docs/THREAT_MODEL.md) | Goals, assets, attackers, threats and accepted risks |
| [docs/DECISIONS.md](https://github.com/rootcard/rootpass/blob/main/docs/DECISIONS.md) | Settled design decisions and known gaps |
| [docs/REVIEW.md](https://github.com/rootcard/rootpass/blob/main/docs/REVIEW.md) | What an external reviewer should check, and the internal reviews |
| [SECURITY.md](https://github.com/rootcard/rootpass/blob/main/SECURITY.md) | How to report a vulnerability |

## Review status

rootpass has **not** been reviewed by anyone outside the project; an external review of the spec and the core is
[issue #4](https://github.com/rootcard/rootpass/issues/4). Internal reviews, for example by Claude Fable, are made
continuously and published in [docs/reviews](https://github.com/rootcard/rootpass/tree/main/docs/reviews); findings not fixed at once are
[security issues](https://github.com/rootcard/rootpass/issues?q=is%3Aissue+label%3Asecurity) and entries in the threat
model.

## What rootpass promises

- **No single party can open your vault.** It takes the first half of the key (from your rootcard identity or master
  password) and the device half (behind the device's own authenticator), or, with every device lost, the first half
  and your emergency kit. Not the rootcard home, not another rootcard application, not someone who knows your
  password, not the sync server and not a thief of one locked device can open it alone.
- **Only ciphertext leaves your devices.** The server, export files and backups hold encrypted data, padded to size
  classes, and public keys. The one exception is the breach check, and only when you start it: it sends the first 5
  characters of a SHA-1 hash of each password to Have I Been Pwned, never the password or the full hash
  ([BRE-1 to BRE-3](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#132-breach-check)).
- **Changes cannot be forged or rolled back unnoticed.** Every version of a vault is signed with a key only its
  devices hold, and chained to the one before.
- **Autofill resists phishing.** A login is filled only into the address it was saved for, after you ask.
- **A removed device loses access** to everything written after its removal.
- **No new cryptography.** rootpass uses rootcard's primitives (X25519, Ed25519, HKDF-SHA-256, AES-256-GCM, Argon2id)
  with labels of its own, through the same crates as rootcard, and WebCrypto in the browser.

The threat model also says what rootpass does not protect against: a device the attacker controls while you unlock
it (a keylogger, a malicious browser or operating system), the fact that you use rootpass and roughly how much you
store, and a server that refuses service.

## Report a vulnerability

Report privately through GitHub's
[private vulnerability reporting](https://github.com/rootcard/rootpass/security/advisories/new), as
[SECURITY.md](https://github.com/rootcard/rootpass/blob/main/SECURITY.md) says. Do not open a public issue.
