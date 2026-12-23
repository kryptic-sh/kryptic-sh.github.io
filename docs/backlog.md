# Backlog

Open work only. Delete an entry when it ships.

## Write a refactor plan: file sizes, seams and names (asked by the owner, 2026-12-23)

Write the plan in `docs/plan/`; refactor nothing as part of writing it. Measured
with `wc -l` over `build.py`, `templates/`, `assets/` and `content/`: no file is
past the limits under "File size" in [AGENTS.md](../AGENTS.md). One file clearly
holds two responsibilities:

- `assets/js/site.js`: deferred analytics, and the live version badges. Its
  header comment names both. `templates/layout.html` loads it by that name, and
  the sanity step in `.github/workflows/pages.yml` tests for it.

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
