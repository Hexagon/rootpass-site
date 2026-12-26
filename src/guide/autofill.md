---
title: "Autofill"
nav_order: 4
parent: "Guide"
description: "Autofill logins, cards, identities and one-time codes with rootpass in Chrome, Edge, Firefox and Android."
---

# Autofill

rootpass fills logins only into the address they were saved for, and only after you ask it to. A login can hold up to
32 addresses. `www.example.com` and `example.com` count as different addresses: add both if a site uses both, or write
the address as `*.example.com` to fill on every https address of that site. Use that only for sites you trust as a
whole: it also fills on parts of the site you never signed in to.

## Browser extension

- **Fill:** open rootpass from the toolbar on the login page and pick the login, or use the keyboard shortcut. If
  rootpass is locked, choose **Unlock** first. Logins are filled in the page itself, or in a frame of the same origin.
- **One-time codes:** a login with a one-time code fills it into the page's code field.
- **Cards and identities** fill into fields the page marks for them.
- **Save:** after you type a password rootpass does not know, open rootpass and choose **Save login from this page**.

## Android

1. In rootpass, open **Settings → Autofill → Turn on autofill** and choose rootpass.
2. In Chrome, also turn on Chrome's **Settings → Autofill services → Autofill using another service**. Firefox uses
   the system service directly.

rootpass then offers your logins, cards, identities and one-time codes in apps and in the browser. In other apps a
login is offered only when the app is verified for the site (Digital Asset Links), and cards and identities only through
rootpass's own picker, which names the app. When you sign in with a new password,
Android asks whether to save it in rootpass.

## Copying

Secret fields stay hidden until you show them. A copied password or code is cleared from the clipboard after 30
seconds. On Android, rootpass blocks screenshots; you can allow them for a moment under **Advanced settings**.

## Details

[SPEC §13](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#13-clients) (CLI-5, CLI-9 to CLI-11) and the
address rules in [SPEC §7](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#7-items) (ITM-4).
