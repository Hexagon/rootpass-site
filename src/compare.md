---
title: "Compared with other password managers"
nav_title: "Compared"
nav_order: 4
description: "How rootpass differs from paid password managers such as 1Password, Bitwarden and Proton Pass: free, open source, self-hostable sync, and what it lacks."
---

# Compared with other password managers

rootpass does what the paid password managers do every day: it keeps logins, cards, notes and one-time codes
encrypted on your devices, fills them in, and syncs them. Where it differs:

- **Free and open source.** No plan, no account with us, no payment. The code is under MIT or Apache-2.0, at your
  choice, and anyone can [read it](https://github.com/rootcard/rootpass).
- **No single party can open your vault.** The key needs something you know (a master password or your rootcard
  identity) together with a device you hold. A stolen master password alone opens nothing. See
  [Unlocking](/guide/unlock/).
- **Sync is optional, and the server is yours to choose.** Use one device only, let your devices sync directly with
  each other, or keep an encrypted copy on a server you choose, such as [your own](/guide/server/). The server only ever sees ciphertext.
- **Moving in is easy.** rootpass imports from Bitwarden, Proton Pass, 1Password, Apple Passwords, KeePassXC, KeePass,
  Chrome, Edge and Firefox, and exports to Bitwarden JSON or CSV if you leave. See [Backup and recovery](/guide/backup/).

## What it does not have yet

- **No external review.** Only [internal reviews](/security/#review-status) so far, and no guarantee that
  everything works: keep a separate backup of your passwords.
- **Chrome, Edge, Firefox and Android only.** There is no app for iOS, macOS, Windows or Linux, and no Safari
  extension.
- **No sharing, attachments or passkey storage yet.** They are on the
  [issue list](https://github.com/rootcard/rootpass/issues).
- **No company behind it.** No support desk, no service-level agreement. Problems and questions go to the
  [issues](https://github.com/rootcard/rootpass/issues).

The repository's [feature matrix](https://github.com/rootcard/rootpass/blob/main/docs/FEATURES.md) lists exactly what
each client does.

*1Password, Bitwarden and Proton Pass are trademarks of their owners. rootpass is not affiliated with them.*
