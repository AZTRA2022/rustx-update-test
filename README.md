# rustx-update-test

Test fixture for rustx's self-update.

The releases of this repository hold archives made by `rustx package` for a
tiny test application. The updater (`rustx_os::update`) reads the latest
release through the GitHub API, downloads the archive for the running
platform, checks its SHA-256 and installs it.

- `v0.1.0`, `v0.2.0`: valid releases.
- `v0.3.0` (if present): an archive deliberately altered after its digest was
  computed, so the updater must refuse it.

Nothing here is meant to be run by hand.
