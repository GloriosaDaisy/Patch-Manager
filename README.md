# ps-patch-system (modded builds)

Automatic builds of [illusionyy/ps-patch-system](https://github.com/illusionyy/ps-patch-system) with two additions:

- an on-console patch updater (Settings page: "Check & update"), which downloads the latest
  PS-Game-Patch release and unpacks it into `/data/user/patches`
- a custom home-screen icon

A GitHub Actions workflow checks upstream every 6 hours. When upstream publishes a new Latest release it applies the
files in `mod/`, builds, and publishes a release. Download `Patch-Manager.elf` from Releases.

Upstream is Apache-2.0; the updater code in `mod/` is covered by the same licence, apart from the vendored
miniz library (MIT).
