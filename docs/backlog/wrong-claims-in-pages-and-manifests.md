# Correct wrong claims in pages and manifests

2026-12-23

- `content/hjkl.html`: `description` ends "that also power sqeel, hjkl, and
  inbx", and `keywords` repeats `hjkl`. The page body names sqeel, buffr and
  inbx.
- `public/projects/pikr/manifest.json`: `description` says "Wayland + X11.
  Rust + floem", but pikr is built on crcbl, as its page says (`Cargo.toml` of
  pikr).
- `public/projects/sqeel/manifest.json`: `description` says "Terminal or GUI",
  but sqeel's `CHANGELOG.md` records `sqeel-gui` as removed; it also leaves out
  DuckDB.

Fix: correct the text, matching each manifest `description` to its page.
