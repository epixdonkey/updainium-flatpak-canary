# Updainium — Flatpak canary builds

Unofficial Flatpak builds of [Updainium](https://github.com/livrasand/Updainium) canary releases, built automatically by GitHub Actions. They exist to support the upstream Flatpak distribution effort ([livrasand/Updainium#192](https://github.com/livrasand/Updainium/issues/192)) by providing installable Flatpak packages for testers before the official Flathub submission.

- App: **Updainium** by [livrasand](https://github.com/livrasand) (GPL-3.0-only)
- Packaging origin: `packaging/flatpak/` in the upstream repo (which itself credits [epixdonkey/updainium-flatpak](https://github.com/epixdonkey/updainium-flatpak))
- Currently packages the `Updainium_1.6.4_amd64.deb` release asset of [v1.7.0-canary.2](https://github.com/livrasand/Updainium/releases/tag/v1.7.0-canary.2)

## Fixes applied on top of upstream `packaging/flatpak`

The upstream manifest as of v1.7.0-canary.2 does not pass `flatpak-builder`. Changes needed to make it build:

1. `${version}` in the app source URL is not expanded by `flatpak-builder` — the URL is pinned to the exact release asset and a `sha256` was added (sources without a checksum are rejected).
2. `com.livrasand.updainium.desktop` contained a stray ``` line (a markdown paste leftover) and declared `Actions=CheckForUpdates` without the required `[Desktop Action CheckForUpdates]` group — `appstreamcli compose` rejected the desktop file during export.
3. `com.livrasand.updainium.appdata.xml`: `<description>` wrapped in `<p>` as required by `appstreamcli compose`.

## Downloads

Grab `Updainium-<version>.flatpak` from [Releases](../../releases), verify it against `SHA256SUMS`, then:

    flatpak install --user Updainium-1.7.0-canary.2.flatpak

## Build locally

    flatpak-builder --user --install --force-clean build-dir com.livrasand.updainium.json

## Notes

- The app inside still reports its own version as `1.6.4` (upstream did not bump `tauri.conf.json` for the canary); the release tag here follows the upstream release tag.
- These are test builds from upstream release binaries, not from source — the same approach as the [reference repo](https://github.com/epixdonkey/updainium-flatpak). Building from source for the official Flathub submission is tracked upstream in [livrasand/Updainium#197](https://github.com/livrasand/Updainium/issues/197).
- Upstream's `--talk-name=org.freedesktop.PackageKit` finish-arg is kept for now (the app code does not use PackageKit inside Flatpak and PackageKit lives on the system bus); it can be dropped before the Flathub review.

## App fix: prefer the host's native package format

The upstream app auto-selects release assets with a fixed priority (`.appimage`, `.deb`, `.rpm` on Linux), so on a .deb-based system it picks the AppImage — see livrasand/Updainium#219. Inside Flatpak this is worse: the sandbox cannot even know what the host uses, because `/etc/os-release` belongs to the runtime.

`patches/0001-prefer-host-package-format.patch` fixes this in two small changes:

- `get_platform` (Rust) now detects the host's package family from os-release — preferring `/run/host/os-release`, which Flatpak exposes from the host, over `/etc/os-release` — and reports it as `packageFormat` (`.deb` or `.rpm`) to the frontend. Unknown or other packaging systems report nothing and keep the old behavior.
- `assetForPlatform` (TypeScript) moves the detected `packageFormat` to the front of the Linux format list, so a Mint/Ubuntu/Debian host gets the `.deb` asset and a Fedora/openSUSE host gets the `.rpm`.

The workflow builds Updainium from source (upstream pinned commit, patch applied), then packages the resulting binary — so releases from this repo contain the fixed app.

To move to a newer upstream commit: update the pinned SHA in `.github/workflows/flatpak.yml` and re-apply the patch (`git -C app apply patches/0001-prefer-host-package-format.patch`) — the CI fails loudly if the patch no longer applies.
