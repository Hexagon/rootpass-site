---
title: "Contributing"
nav_order: 5
description: "How rootpass is developed: the two repositories, where to report bugs and vulnerabilities, and how to help."
---

# Contributing

rootpass is developed in two repositories.

| Repository | Contents | Source of truth for |
|---|---|---|
| [rootcard/rootpass](https://github.com/rootcard/rootpass) | Spec, threat model, Rust core, sync server, browser extension, Android app, releases | Everything rootpass does and promises |
| [hexagon/rootpass-site](https://github.com/hexagon/rootpass-site) | This site | Nothing normative: it explains the repository for users and links to it |

## Issues and changes to rootpass

Bugs, feature requests and the roadmap are the [issues of rootcard/rootpass](https://github.com/rootcard/rootpass/issues),
labelled and prioritized as its [TRIAGE.md](https://github.com/rootcard/rootpass/blob/main/docs/TRIAGE.md) says. Read
its [AGENTS.md](https://github.com/rootcard/rootpass/blob/main/AGENTS.md) before a pull request: the spec comes before
the code, there is no new cryptography, and every rule has a test.

Report vulnerabilities privately, as on the [Security](/security/#report-a-vulnerability) page.

## Changing this site

This site describes rootpass for people who use it: what it is, how to install it and how to use it. It does not hold
the spec, the threat model, the feature matrix, the decisions or the server's deployment guide; it summarises them and
links to them in rootcard/rootpass, so that each has one source. A mistake about what rootpass does is fixed in the
repository first, then here.

The pages are Markdown in `src/` of [rootpass-site](https://github.com/hexagon/rootpass-site), built with
[ombryt](https://ombryt.56k.guru). Every page has an *Edit this page on GitHub* link at the bottom.
