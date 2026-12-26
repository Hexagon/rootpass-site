# rootpass-site - Agent Guide

## Project overview

rootpass-site is the source of [rootpass.56k.guru](https://rootpass.56k.guru), the product and user documentation
site for [rootpass](https://github.com/rootcard/rootpass). It is built with [ombryt](https://ombryt.56k.guru) on its
built-in `docs` theme (`ombryt.toml`), and deployed to GitHub Pages from the `main` branch. All pages are committed in
`src/`: the build reads nothing from other repositories.

## What lives where

rootcard/rootpass is the source of truth for everything rootpass does and promises. This site follows it and never
competes with it: one fact has one home.

| Lives in rootcard/rootpass (normative, written for builders and reviewers) | Lives on this site (informative, written for users) |
|---|---|
| `spec/SPEC.md`: the format and every rule, with stable ids | Overview: what rootpass is, how it works in plain words, review status |
| `docs/THREAT_MODEL.md`: goals, attackers, threats, accepted risks | Install: where to get each client, checking downloads |
| `docs/DECISIONS.md`: settled design decisions | Guide: setup, unlocking, devices, sync, autofill, backup and recovery, as tasks |
| `docs/FEATURES.md`: the feature matrix per client | Security: a plain-language summary of the promises, linking the documents on the left |
| `docs/ARCHITECTURE.md`, `docs/REVIEW.md`, `docs/reviews/` | Contributing: the two repositories and where to report what |
| `docs/DEPLOYING.md`: running `rootpassd` | |
| `docs/ANDROID.md`, `AGENTS.md`: building and testing | |
| `docs/releases/`: release notes; the GitHub releases themselves | |
| `README.md`: short, for people who find the repository | |
| Issues: the roadmap, bugs, vulnerabilities (privately) | |

Rules for the site:

1. **No second copy of anything normative.** The site does not reproduce the spec, the threat model, the feature
   matrix, the decision table, the deployment guide or release notes. It explains in plain words what a user needs
   and links to the repository document (with the rule ids or section) for the details. Tables of rules, threats,
   per-client features or server settings belong in the repository only.
2. **The repository wins.** When the site and the repository differ, the site is wrong. If the repository itself is
   wrong or unclear, fix it there (or open an issue there) first; never paper over it on the site.
3. **User-facing facts the site states** (limits such as 30 days or 32 addresses, button names, install steps) must
   match the repository at the synced commit in `upstream.json`, and be checked at every sync.
4. **Nothing on the site is a commitment** beyond what the repository says. Roadmap items link the issue; review
   status follows `docs/DECISIONS.md` and `docs/REVIEW.md`.
5. **No third-party scripts except the owner's analytics.** rootpass is a privacy product; the site loads nothing from
   other origins except the WebPulse Analytics script in `src/_includes/head.html` (the owner's decision). Add no
   other trackers, analytics or third-party scripts.

## Where the repository shows up on the site

| Page | Content taken from |
|---|---|
| `src/index.md` | `README.md` (how it works, features, review status), `docs/assets/how-it-works.png` (copied to `src/assets/`), `docs/FEATURES.md` (feature summary only) |
| `src/install.md` | `README.md` (install a test build), `docs/ANDROID.md`, `docs/RELEASING.md`, `docs/releases/` (file names), the Chrome Web Store and Firefox Add-ons listings |
| `src/guide/index.md` | SPEC §3, §3.1, §5, `apps/*/` setup screens (button names) |
| `src/guide/unlock.md` | SPEC §4, §8 (UNL-1 to UNL-3), CLI-3 |
| `src/guide/devices.md` | SPEC §9, §10 |
| `src/guide/sync.md` | SPEC §11 (SRV-16, §11.5), `docs/DEPLOYING.md`, CLI-8, CLI-13, CLI-14 |
| `src/guide/autofill.md` | SPEC §13 (CLI-4, CLI-5, CLI-9 to CLI-11), ITM-4, `docs/ANDROID.md` |
| `src/guide/backup.md` | SPEC §5, §8.3, §12 |
| `src/guide/server.md` | `docs/DEPLOYING.md` (what it takes, not the settings), SPEC §11, CLI-14 |
| `src/security.md` | `docs/THREAT_MODEL.md` §1 (goals, non-goals), SPEC §2, `SECURITY.md`, `docs/REVIEW.md`, issue #4 |
| `src/compare.md` | `README.md`, `docs/FEATURES.md` (what is missing, summary only), the issues; no claims about other products' prices or plans |
| `src/privacy.md` | What the clients do: SPEC §11 (SRV-1, SRV-10, SRV-24), §13 (CLI-9), BRE-1 to BRE-3, `apps/extension/manifest.json`, `apps/android/app/src/main/AndroidManifest.xml`. The stores and both clients link to it: keep the URL, and change the page before a client starts sending something new |
| `src/contributing.md` | `AGENTS.md`, `docs/TRIAGE.md` |
| `src/favicon.svg`, `src/assets/rootpass.png` | `docs/assets/icon.svg`, `apps/extension/icons/icon-128.png` |

## Sync instruction

Use this when asked to sync, update or check the site against rootpass.

1. Run `scripts/upstream.sh`. It lists the commits and changed files in rootcard/rootpass since the commit recorded in
   `upstream.json`, with a compare link. `scripts/upstream.sh --diff` also prints the diff of the files the site is
   written from. The clone is in `.upstream/rootpass`: read any other file there when the diff is not enough
   (`git -C .upstream/rootpass show FETCH_HEAD:docs/FEATURES.md`).
2. Decide what affects the site, using the table above. Typical things: a new release or file names (Install), a
   feature added to both clients (the feature summary on the overview), changed button names or flows (Guide), a
   changed limit or default, the review status (every warning on the site), a new threat or non-goal (Security).
   Internal changes (tests, refactoring, CI) need nothing.
3. Make the changes on a branch (never push to `main`), build with `ombryt build --strict`, and fix any errors.
4. Run `scripts/upstream.sh --update` and commit `upstream.json` with the page changes, even when nothing on the site
   needed to change, so the next sync starts from there.
5. Open a pull request. Say what changed upstream and what changed on the site (or that nothing was needed).

## Development

Requires [ombryt](https://ombryt.56k.guru) (`cargo install ombryt --locked`, or a release archive) and git.

```bash
ombryt serve                 # rebuild on change, with live reload
ombryt build --strict        # to _site/; --strict fails on broken internal links and #fragments
scripts/upstream.sh          # what changed in rootcard/rootpass since last sync (--diff, --update)
```

- Every page in `src/` has front matter: `title`, and `nav_order` and `parent` (the `title` of the page it is
  under) to place it in the sidebar. `nav_title` is a shorter label for the sidebar and the previous/next links,
  and `nav_exclude: true` leaves a page out. Pages start with their own `# Heading` (`hide_title: true` is set for all
  pages in `src/_data.yaml`).
- Link to other pages by URL (`/guide/sync/`, `/security/#review-status`); the build checks every internal link and
  fragment. Links into the repository go to `blob/main/...`, with the section anchor where there is one.
- Callouts are GitHub alerts: a block quote starting with `> [!NOTE]` or `> [!WARNING]`.
- The layout is ombryt's `docs` theme. Additions are in `src/_includes/head.html`, `src/_includes/footer.html` and
  `src/theme/custom.css`; the icon is `src/favicon.svg`. Files in `src/` that are not Markdown are copied as they
  are; names starting with `_` are skipped. The build also writes `search.json`, `sitemap.xml`,
  `robots.txt`, `llms.txt` and a Markdown copy of every page. Keep no copies of the theme's own templates or CSS here.
- Language: English, plain words, short sentences, as in the rootpass repository.
- `_site/` and `.upstream/` are ignored by git.

## Publishing

`.github/workflows/pages.yml` installs ombryt with the `Hexagon/ombryt` action (every action is pinned to a commit SHA) and builds on pull requests and on
every push; only pushes to `main` (or a manual run on `main`) deploy to GitHub Pages. Merging to `main` is publishing.
The custom domain `rootpass.56k.guru` is set in the repository's Pages settings (a deploy from Actions does not read a
`CNAME` file), and DNS has A records for GitHub Pages.
