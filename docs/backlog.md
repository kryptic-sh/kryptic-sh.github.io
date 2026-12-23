# Backlog

Open work only. Delete an entry when it ships.

## Social images and web manifests point at the old paths

A live defect: the social images return 404. The files are in
`public/projects/<slug>/`, but
`content/{buffr,hjkl,hodl,inbx,krypt,pikr,sqeel}.html` set `og_image` to
`/<slug>/og-image.png`. All of those URLs returned 404 on the live site on
2026-12-23 (buffr's after redirecting to its own site), and the
`/projects/<slug>/og-image.png` ones returned 200. The `manifest.json` beside
each of those images keeps `start_url` and `scope` at `/<slug>/`.

Fix: point `og_image`, `start_url` and `scope` at `/projects/<slug>/`.

## README and comments are out of date

`build.py` serves project pages at `/projects/<slug>/` and reads their icons
from `public/projects/<slug>/`. These still say otherwise:

- `README.md`: pages at `/<app>/`, no per-app subdomains (buffr and crcbl have
  their own), icons in `public/<app>/`.
- The `build.py` docstring: the `assets` and `og_image` front-matter keys give
  old paths; `nav` promises `target=_blank`, which `nav_html` does not add;
  `jsonld` says it is serialized verbatim, but `render` overwrites its `url`.
- The header comment of `.github/workflows/pages.yml`.

## Decide whether the homepage lists crcbl

`content/index.html` does not mention crcbl, while `SIBLINGS` in `build.py`,
`public/sitemap.xml` and the sanity loop in `pages.yml` all list it. Nothing in
the repository says whether that is deliberate.

## hrdr page offers an Intel Mac download that does not exist

`content/hrdr.html`, install note: "macOS (Apple Silicon + Intel)". The latest
release, v0.33.0, has an `aarch64-apple-darwin` archive and no `x86_64` one
(`gh release view`, 2026-12-23). hodl makes the same claim and its release does
carry both.

## hjkl's description names hjkl among the programs it powers

`content/hjkl.html`: `description` ends "that also power sqeel, hjkl, and inbx",
and `keywords` repeats `hjkl`. The page body names sqeel, buffr and inbx.

## pikr and sqeel manifests are stale

`public/projects/pikr/manifest.json` says "Wayland + X11. Rust + floem", but
pikr is built on crcbl, as its page says (`Cargo.toml` of pikr).
`public/projects/sqeel/manifest.json` says "Terminal or GUI", but sqeel's
`CHANGELOG.md` records `sqeel-gui` as removed; it also leaves out DuckDB. Fix
the two `description` values to match the pages.

## buffr's HINT badge picks up the link-label style

`content/buffr.html` styles link labels as `.hint` and also marks the status
badge `mode-badge hint`. The badge therefore takes the label's font size, corner
radius, line height and shadow. Found by reading the rules; not looked at in a
browser. The rename to `.link-hint` in [plan 01](plan/01-refactor.md) fixes it.

## The tag fallback prefers a pre-release to its release

`semverKey` in `assets/js/site.js` sorts `v1.0.0-rc1` above `v1.0.0` (the
function was run on both). `fetchTag` falls back to the tags when the
`/releases/latest` request fails for any reason, a rate limit or a network error
included, and reads only the first 100 tags. It is dormant: all 13 repositories
the site queries have a release (`gh api`, 2026-12-23).
