# List crcbl on the homepage

2026-12-23

`content/index.html` does not mention crcbl: it has no project card and no line
in the terminal listing, and its "13 projects" badge leaves it out. `SIBLINGS`
in `build.py`, `public/sitemap.xml` and the sanity loop in `pages.yml` all list
it, and `AGENTS.md` ("Page text") puts a new project page in
`content/index.html` too. The commit that added the page, `2be503c`, did not
touch the homepage, and nothing records that it was left off on purpose.

The front-matter `keywords` there leave crcbl out as well; the commits that
added tmxr, hudr and gatr each updated them.

Fix: add the card and the listing line, count it in the badge and add it to
`keywords`.
