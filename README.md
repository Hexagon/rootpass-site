# rootpass-site

Source of [rootpass.56k.guru](https://rootpass.56k.guru), the product and user documentation site for
[rootpass](https://github.com/rootcard/rootpass), the end-to-end encrypted password manager unlocked with rootcard.
Built with [ombryt](https://ombryt.56k.guru) and its docs theme: Markdown in, static HTML out.

All pages are committed in `src/`, and the site is built from the `main` branch of this repository alone.

**What lives where.** The [rootpass repository](https://github.com/rootcard/rootpass) is the source of truth: the
spec, threat model, decisions, feature matrix, deployment guide, release notes and the code. This site explains
rootpass to people who use it (overview, install, guide, a plain-language security summary) and links to those
documents instead of copying them. [AGENTS.md](AGENTS.md) has the full split and the rules.

The site follows rootcard/rootpass. `scripts/upstream.sh` lists what has changed there since the last sync
(recorded in `upstream.json`); [AGENTS.md](AGENTS.md) describes how to bring those changes into the site, as a pull
request.

## Building

Requires [ombryt](https://ombryt.56k.guru) (`cargo install ombryt --locked`, or a
[release](https://github.com/Hexagon/ombryt/releases)).

```sh
ombryt serve                # rebuild on change, with live reload
ombryt build --strict       # to _site/, failing on broken links
```

## Publishing

`.github/workflows/pages.yml` installs ombryt (`Hexagon/ombryt@v0`), builds the site on pull requests, and builds and
deploys it to GitHub Pages on pushes to `main` (or when run manually on `main`).

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option, as rootpass.
