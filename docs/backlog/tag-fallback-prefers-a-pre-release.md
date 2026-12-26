# The tag fallback prefers a pre-release to its release

2026-12-23

`semverKey` in `assets/js/site.js` sorts `v1.0.0-rc1` above `v1.0.0` (the
function was run on both). `fetchTag` falls back to the tags when the
`/releases/latest` request fails for any reason, a rate limit or a network error
included, and reads only the first 100 tags.

It is dormant: every repository the site queries has a release (`gh api`,
2026-12-24).

Fix: sort a pre-release below its release. Do it after slice 7 of the
[refactor plan](../plan/refactor.md), which keeps `semverKey` as it is and
replaces `fetchTag`.
