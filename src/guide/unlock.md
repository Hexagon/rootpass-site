---
title: "Unlocking"
nav_order: 1
parent: "Guide"
description: "How rootpass unlocks: a passkey in the browser, biometrics or the screen lock on Android, and when it asks for your password."
---

# Unlocking

rootpass needs both halves of the key to open your vault: the first half from your rootcard identity or master
password, and the second half from the device's own authenticator. Neither half opens anything on its own.

## Everyday mode

Everyday mode is the default. After the first unlock, the device keeps the first half encrypted under the second, so a
daily unlock is just the device's authenticator:

- **Extension:** your passkey (WebAuthn with the PRF extension), for example Windows Hello, Touch ID or a security key. In
  Firefox on Linux, only a security key works.
- **Android:** biometrics or the screen lock, through a key in the Android Keystore that cannot leave the phone.

rootpass still asks for your rootcard password or master password again:

- every 30 days. You can choose a shorter interval, never a longer one;
- when your rootcard identity has moved to a new rootcard instance.

## Unlock from the toolbar

When rootpass is locked, choose **Unlock** in the toolbar popup. rootpass then lists what fits the page you are on, so
you can go straight on to [filling it](/guide/autofill/). In Chrome and Edge the popup itself asks for the passkey. In
Firefox, and when rootpass needs your password or has to sync first, a small window opens instead.

## Strict mode

In strict mode the device keeps nothing of the first half: every unlock asks for your rootcard password (or master
password) as well as the device's authenticator. A stolen device then holds nothing that opens your vault without your
password. You choose strict mode for each device when you set it up.

## Locking

rootpass locks when you ask it to, after a time without use and when the screen locks. Firefox does not tell
extensions about the screen lock, so there rootpass locks when the computer has not been used for two minutes, and after
sleep. The locked screen says when and why it last locked.

## Details

The unlock steps, the cache of the first half and the re-entry interval are specified in
[SPEC §8](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#8-unlocking) (rules UNL-1 to UNL-3); the
device half in [SPEC §4](https://github.com/rootcard/rootpass/blob/main/spec/SPEC.md#4-devices). What each mode does
and does not protect against is in the [threat model](https://github.com/rootcard/rootpass/blob/main/docs/THREAT_MODEL.md).
