# 01 — Refactor: script, templates, styles and names

**Status:** planned, 2026-12-23, at the owner's request. Nothing is done.

The broken social images come first (slice 1). No page URL changes in this plan.

## Survey

Sizes are `wc -l` over tracked files. There is no Rust and there are no tests.
Read in full: `build.py`, `assets/js/site.js`, `assets/css/base.css`,
`templates/layout.html`, `public/404.html`, `pages.yml`, `sitemap.xml` and every
file in `content/`. Of the web manifests, three were read and the rest searched.
The favicons and social images were not reviewed.

| File                                                                     | Lines      | Verdict                                                                        |
| ------------------------------------------------------------------------ | ---------- | ------------------------------------------------------------------------------ |
| `assets/js/site.js`                                                      | 121        | two responsibilities: split into `analytics.js` and `versions.js`              |
| `build.py`                                                               | 247        | leave as one file: it builds `dist/`. Cut `main`                               |
| `assets/css/base.css`                                                    | 552        | leave: one shared design system, and still well under 1,000 after these slices |
| seven pages in `content/` (homepage, hjkl, hodl, hrdr, inbx, infr, pikr) | 517 to 743 | leave: one page each. Shared styles move out below                             |

Nothing is past a limit, and no file is over 1,000 lines. The other files have
nothing to split.

## Long functions

- `main` in `build.py`: cut at its steps into `copy_static`, `build_pages` and
  `write_redirects`. The final checks stay in `main`.
- The closure and `fetchTag` in `site.js`: cut into `latestReleaseTag`,
  `highestVersionTag`, `readCachedTag`, `writeCachedTag` and `fillRepo`.

`render` in `build.py` does one thing and stays whole.

## Names

No page URL, `data-version`, `data-pad` or `sessionStorage` key changes. No
visitor has anything to change.

| Old                                                              | New                                               | Kind             | Seen by users           |
| ---------------------------------------------------------------- | ------------------------------------------------- | ---------------- | ----------------------- |
| `assets/js/site.js`                                              | `analytics.js`, `versions.js`                     | files            | page source only        |
| `.term`, `.chrome`, `.titlebar` (inbx, pikr, hodl)               | `.terminal`, `.bar`, `.title`                     | CSS classes      | no                      |
| `.statusbar` (hodl, pikr; not buffr), `.term-status`, `.cmdline` | `.status-bar`                                     | CSS classes      | padding only            |
| `.query-badge` (sqeel)                                           | `.mode-badge`                                     | CSS class        | no                      |
| `.hint` (buffr link label)                                       | `.link-hint`                                      | CSS class        | yes: buffr's HINT badge |
| `.cmds` (also holds exit codes, benchmarks, harnesses)           | `.ref-table`                                      | CSS class        | no                      |
| `assets` in `render` (it holds the favicon base path)            | `favicon_base`                                    | local variable   | no                      |
| `assets` front-matter key (no page sets it)                      | removed                                           | front-matter key | page authors            |
| `t`, `v` in the cached version entry                             | `fetchedAtMs`, `tag`                              | stored fields    | browser storage         |
| bare `8000` and `3600e3`                                         | `ANALYTICS_IDLE_DELAY_MS`, `VERSION_CACHE_TTL_MS` | constants        | no                      |

Traps with old names:

- A page that still uses an old class renders unstyled and nothing fails. Each
  rename slice ends with a search for the old name that must find nothing.
- A page that still sets `assets` would be ignored silently. Slice 3 makes
  `build.py` stop on an unknown front-matter key.
- An old `{t, v}` cache entry reads as expired and is fetched again. That is
  harmless and needs no code.
- There is no redirect for a script on a static host. The live site sends
  `cache-control: max-age=600`, so for about ten minutes after slice 4 a cached
  page still asks for `site.js`, and loses both the badges and analytics if it
  is gone (decision 6).

## Idiom

`build.py`:

- `read_text` and `write_text` name no encoding, and the pages are not ASCII
  (`grep -cE '(read|write)_text\(' build.py`: 4 lines).
- `render` puts `title`, `description` and `keywords` into HTML attributes
  without `html.escape`.
- `parse_content`, `render` and `nav_html` are only partly annotated.
- `nav_html` has two branches that differ by one arrow.
- `main` reads the variable `_` in its file count, and skips a missing `public/`
  silently although the build needs it.
- `jsonld["url"]` is overwritten by `render`, yet every page writes one
  (`grep -o '"url":' content/*.html | wc -l`: 15).
- Nothing checks that `SIBLINGS`, the files in `content/` and each `slug` agree.

`site.js`:

- `var` and `then` chains, where `const`, `let` and `async`/`await` are the
  current form.
- A `while` loop that is `padEnd`, and `getAttribute` that is `dataset`.
- Two empty `catch` blocks with no reason given (storage can be refused).
- Keep `arguments` in `gtag`. Google's loader expects that object; a rest
  parameter would break analytics with no error.

HTML and CSS:

- 33 inline `style` attributes
  (`grep -o 'style="[^"]*"' content/*.html | wc -l`). Most are two repeats: the
  second tagline (15) and the section lead (8).
- The terminal title bar is written out 56 times
  (`grep -o 'class="dot r"' content/*.html | wc -l`).
- inbx, pikr and hodl carry their own copy of the `.terminal` frame.
- `.cmds` and `.table-wrap` are copied in gatr, hudr, krypt and tmxr.
  `.pane-hdr` is copied in hjkl and sqeel, `.status-bar` in hjkl and hrdr.
- 13 pages repeat the whole `h1 .grad` rule to change its gradient only.
- 14 pages repeat the front-matter `accent` as `--accent` in `:root`.
- `#0d1016` is typed out 16 times and has no variable.
- Dead: `.status-card`, `.mono` and `--yellow` in `base.css`;
  `.mode-badge.normal` (buffr), `.chain.tier2` (hodl), `.fn` (sqeel).
- buffr's mock links are `href="#"`, which jumps to the top. They are not links.

## Slices, in build order

The fix comes first, then the asset hashes that make later slices safe to
deploy. Dead code goes next, so none of it is moved. Every slice takes one
commit per deletion, move, cut, rename or style change.

1. **Fix the social images and manifests.** A live defect: the files are in
   `public/projects/<slug>/`, but seven pages (buffr, hjkl, hodl, inbx, krypt,
   pikr and sqeel) set `og_image` to `/<slug>/og-image.png`. All of those URLs
   returned 404 on the live site on 2026-12-23 (buffr's after redirecting to its
   own site), and the `/projects/<slug>/og-image.png` ones returned 200. The
   `manifest.json` beside each of those images keeps `start_url` and `scope` at
   `/<slug>/`. Point `og_image` in the seven pages, and `start_url` and `scope`
   in their manifests, at `/projects/<slug>/`. `build.py` stops when an
   `og_image` does not start with `/` or, with that slash stripped, names no
   file in `public/`. It also stops when a manifest's `start_url` or `scope`
   differs from `page_href(slug)`. Proof: with the checks in and the content
   unfixed, the build fails; fixed, it passes. Must not break: the pages that
   use `/og-image.png`. A changed `start_url` can make a browser treat an
   installed web app as a new one.
2. **Hash the asset URLs.** `build.py` puts a short content hash of each file
   under `assets/` into its URL in `layout.html`, as in `base.css?v=<hash>`. A
   new page then never takes a cached old stylesheet or script. Proof: every
   built page carries the hashes, and editing a file changes its hash. Must not
   break: the file names that the sanity step tests.
3. **Delete dead code**: the dead CSS listed above, the `assets` front-matter
   key, and the hand-written `jsonld.url` values. Stop on an unknown
   front-matter key. Proof: a search for each name, unchanged screenshots, and
   `dist/` differs only by the deleted CSS (`base.css`, and the buffr, hodl and
   sqeel pages), the order of JSON-LD keys and the asset hashes.
4. **Split the script**, landing both commits together. First move analytics to
   `assets/js/analytics.js`; then rename the rest of `site.js` to `versions.js`.
   Update `layout.html`, `pages.yml` (sanity step and header comment),
   `README.md`, `AGENTS.md` ("Page text"), the `build.py` comments and the
   [tag fallback item](../backlog/tag-fallback-prefers-a-pre-release.md). Proof:
   the moved lines match; the search finds no `site.js` outside this plan; in a
   browser, `gtag` loads once, on first input or after the delay, and the badges
   still fill. Must not break: `defer`.
5. **Move the shared CSS into `base.css`**, one commit per group: `.cmds` with
   `.table-wrap`, `.pane-hdr`, and `.status-bar` with `.status-bar .right`. The
   badge rule moves here too, as `.status-bar .mode-badge` with
   `padding: 4px 14px`, the value in hjkl and hrdr. gatr keeps its header,
   `nowrap` and `.bench` rules, sqeel its bar padding and hjkl its badge colour
   as overrides. Proof: unchanged screenshots.
6. **Cut `main`, then `build.py` idiom.** The cut's proof: `diff -r` of `dist/`
   before and after is empty, and the pieces put back match the old function.
   Then the idiom items above, and a check that `SIBLINGS`, `content/` and each
   `slug` agree. Its proof: each check seen to fail; `dist/` differs only by
   escaping.
7. **Cut the version code, then script idiom.** The cut's proof: in a browser, a
   repository with releases, one with tags only, a cache hit and a refused
   request behave as before. Then the idiom items above in `analytics.js` and
   `versions.js`, proven by `node --check` and the same cases. Keep `semverKey`
   as it is; its fault is
   [a backlog item](../backlog/tag-fallback-prefers-a-pre-release.md) and a
   change of its own. The cut replaces `fetchTag`, so update that item.
8. **Rename the terminal frames** in inbx, pikr and hodl, one commit per page,
   and drop their local copies. If decision 1 is accepted, the CSS dots go in
   here as a commit of their own. Visible: the changes in decision 5. Proof:
   before and after screenshots, and no `.term` or `.chrome` left.
9. **One status bar.** Rename to `.status-bar` in gpur, hodl, inbx and pikr, and
   `.query-badge` to `.mode-badge` in sqeel, with its blue and its corners as a
   `.status-bar .mode-badge` override. Leave buffr alone: its
   `.browser .statusbar` sets no `gap` or `padding`, so it would inherit both,
   and the shared badge rule would outrank its `.mode-badge`. Child rules are
   renamed with their bar: inbx's `.cmdline .info` and `.cmdline .acct`, and
   gpur's `.term-status .right`, which then repeats the shared
   `.status-bar .right` and goes. Visible: inbx's bar side padding goes from
   14px to 12px, and the badge padding in hodl, inbx and pikr from 5px to 4px.
   Proof: before and after screenshots.
10. **Rename `.hint` and `.cmds`, and unlink buffr's mock links.** The `.hint`
    rename fixes a defect: buffr styles its link labels as `.hint` and marks the
    status badge `mode-badge hint`, so the badge takes the label's font size,
    corner radius, line height and shadow (found by reading the rules, not
    looked at in a browser). The four `href="#"` links become `span` elements
    with their own class, `.link-text`, and the `.vlink a` rule targets that
    class; a `.vlink span` rule would also style the key label. Proof for that:
    unchanged screenshots.
11. **Hero styles and inline styles.** Replace the repeated inline styles with
    `.tagline.sub` and `.lead`, and name `#0d1016` as `--chrome`. Pages override
    only `background-image` on `h1 .grad`. `layout.html` sets `--accent` from
    front matter, after the `base.css` link and before `head_extra`, and pages
    drop their copy. Proof: unchanged screenshots, and the same computed colours
    and gradients on every page. crcbl and the homepage use the base gradient
    and must keep it.
12. **Fix the stale docs.** `build.py` serves project pages at
    `/projects/<slug>/` and reads their icons from `public/projects/<slug>/`.
    These still say otherwise:
    - `README.md`: pages at `/<app>/`, no per-app subdomains (buffr and crcbl
      have their own), icons in `public/<app>/`.
    - The `build.py` docstring: the `assets` and `og_image` front-matter keys
      give old paths; `nav` promises `target=_blank`, which `nav_html` does not
      add; `jsonld` says it is serialized verbatim, but `render` overwrites its
      `url`.
    - The header comment of `pages.yml`.

    It comes last, so names are settled. Drop the note in `AGENTS.md` ("Layout")
    that sends readers here.

## What breaks silently here

- The sanity step in `pages.yml` names `site.js` and lists every slug by hand.
- That step fails on any `{{` in built HTML. A new template or page text must
  not leave one.
- `render` substitutes values one after another, so a value holding a later
  `{{key}}` is filled too.
- A rule moved into `base.css` applies to every page. Check that no other page
  uses the class for something else.
- A moved rule now comes before the page's own `<style>`. Equal selectors there
  still win, but a more specific shared selector now beats a page's shorter one.
- Cached assets: the live site keeps `base.css` and the scripts for ten minutes
  (`max-age=600`). Until slice 2 is in, a new page can load the old stylesheet,
  without the moved rules, or the old `site.js` beside `analytics.js`, which
  sends `config` twice.
- Section `id` values are link fragments that others may have saved.
- `write_redirects` and the manifests both depend on `SIBLINGS` and `page_href`.
- `README.md`, `AGENTS.md` and the `build.py` docstring describe files by name.
- No local checkout of another kryptic-sh project loads `base.css` or `site.js`
  from this site; `crcbl/web/style.css` names it in a comment only. Sites
  outside those checkouts were not searched.

## Checks

Per slice: `python3 build.py`, then the commands of the "Sanity-check output"
step. A slice that should not change output compares `dist/` with `diff -r`. A
CSS slice compares screenshots of each touched page, wide and narrow. A script
slice is tried in a browser with `python3 -m http.server -d dist`.

CI builds and runs the sanity step only. It does not look at a page or run the
scripts. A push to `main` under the listed paths goes live at once, so those
looks come before the push. Files under `docs/` do not trigger it.

## Order against other work

There is no other plan and no open pull request. The local branch
`feat/unified-site` has no commit that `main` lacks. The
[backlog](../backlog/README.md) items for page text, manifest descriptions and
the homepage's crcbl entry can land at any time. The tag fallback is a script
change, and goes after slice 7.

## Left alone

- The seven content pages over 500 lines: one page each.
- The card styles (`.prov`, `.mode`, `.chain`, `.model`, `.backend`, `.agent`,
  `.crate`, `.proj`): alike in shape, but each changes for its own page.
- The feature cards and install samples: page text.
- `public/404.html`, with its own palette and icon links: building it from the
  layout would add the navigation and analytics to the error page.
- buffr's `.browser` mock: it copies that program's own layout.
- The redirect stub's HTML inside `build.py`: written once, and short.
- The slug loop in `pages.yml`: a list made from `SIBLINGS` could not catch a
  mistake in `SIBLINGS`.
- The repeated `license`, `offers` and `programmingLanguage` in JSON-LD: page
  data, and easy to read where it is.

## Decisions for the owner

1. **Terminal title bars.** Draw the dots with one `.bar::before` rule; add an
   include step to `build.py`; or leave the markup. Recommended: the CSS rule,
   done with slice 8. It removes the copies and adds no template syntax, and
   visitors should see no change. buffr's mock draws its own bar and is not
   covered.
2. **`sitemap.xml`.** Its `lastmod` dates are typed by hand and lag behind the
   pages. Generate it from `SIBLINGS` without `lastmod`, so search engines lose
   the date hint; generate it with dates from git, which needs a full checkout
   in CI; or keep it by hand. Recommended: generate without `lastmod`. If it is
   generated, it joins slice 6 as a commit of its own.
3. **The project list** is also typed into the homepage cards, its terminal
   listing and its "13 projects" badge. Generate those from data, or keep the
   hand-written text. Recommended: keep it. Each place has its own wording.
4. **krypt's `#config`** heads a section titled "commands". Keep the fragment,
   or rename it and break saved links. Recommended: keep it.
5. **The three copied terminal frames** differ from the shared one. On inbx,
   pikr and hodl the dots move 2px closer, install comments go from `#8a93a4` to
   `#8597a3`, and the space above each install sample shrinks from 40px to 20px,
   as on the other pages. Take the shared look, or keep theirs as overrides.
   Recommended: the shared look.
6. **Dropping `site.js`.** Accept about ten minutes of missing badges and
   analytics on cached pages after the deploy, or leave a copy behind for one
   release. Recommended: accept it.
