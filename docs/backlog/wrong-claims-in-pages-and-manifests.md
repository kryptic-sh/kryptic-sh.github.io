# Correct wrong claims in pages and manifests

2026-12-23

- `content/hrdr.html`, install note: "macOS (Apple Silicon + Intel)". hrdr
  v0.33.0, the latest release, has an `aarch64-apple-darwin` archive and no
  `x86_64` one (`gh api`, 2026-12-24). hodl makes the same claim and its latest
  release does carry both.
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
