# pipa-repo: Arch Linux ARM (aarch64) pacman repository

Prebuilt Arch Linux ARM (`aarch64`) pacman packages built natively on GitHub Actions (`ubuntu-24.04-arm`), including RStudio Desktop for ARM64, apklayer for running Android apps on Wayland, and the headless Cloudflare WARP client. Each workflow run checks `aurpkgbuilds/` against AUR and builds unpublished recipes from both `aurpkgbuilds/` and `localpkgbuilds/`, then publishes them to the [`packages` release](https://github.com/7sarus/pipa-repo/releases/tag/packages).

## Packages

| Package | Vendored snapshot | Upstream source | Maintainer | Last updated |
| --- | --- | --- | --- | --- |
| `apklayer` | 0.5.27-1 | [https://github.com/erfanoabdi/apklayer](https://github.com/erfanoabdi/apklayer) | 7sarus | 2026-12-26 |
| `cloudflare-warp-nox-bin` | 2026.9.3927-2 | [https://1.1.1.1](https://1.1.1.1) | "Amhairghin" Oscar Garcia Amor (https://ogarcia.me) | 2026-12-29 |
| `rstudio-desktop-bin` | 2026.12.1.304-1 | [https://posit.co/products/open-source/rstudio/](https://posit.co/products/open-source/rstudio/) | Clemens Brunner | 2026-12-27 |

Checked-in AUR recipes are snapshots. At run time, CI clones each current AUR `PKGBUILD`, keeps local-only files, and applies `aur-update.patch` when present. Packages must declare `aarch64` or `any` in `arch=()` and keep a `.SRCINFO` file (`makepkg --printsrcinfo > .SRCINFO`) for database checks and this table.

### apklayer

Runs Android apps on Linux inside Wayland windows. Upstream only publishes `x86_64` Arch packages, so this recipe repacks the Fedora Rawhide (`fc46`) `aarch64` RPM and points its `libm.so.6` symlinks to `/usr/lib`.

- Upstream: [github.com/erfanoabdi/apklayer](https://github.com/erfanoabdi/apklayer)
- Releases: [github.com/erfanoabdi/apklayer/releases](https://github.com/erfanoabdi/apklayer/releases)
- Recipe: [localpkgbuilds/apklayer/PKGBUILD](localpkgbuilds/apklayer/PKGBUILD)

### cloudflare-warp-nox-bin

Cloudflare WARP client (`warp-svc`/`warp-cli`) without the GUI tray app. Tracks the AUR `cloudflare-warp-nox-bin`, which already ships an `aarch64` build from Cloudflare's `arm64` Debian package; the patch adds `libstdc++` and `tpm2-tss` to `depends` (upstream omits them though `warp-svc` links `libtss2-esys.so.0`).

- Product page: [1.1.1.1](https://1.1.1.1)
- AUR package: [aur.archlinux.org/packages/cloudflare-warp-nox-bin](https://aur.archlinux.org/packages/cloudflare-warp-nox-bin)
- Deps patch: [aurpkgbuilds/cloudflare-warp-nox-bin/aur-update.patch](aurpkgbuilds/cloudflare-warp-nox-bin/aur-update.patch)

Install directly after enabling the repo (`sudo pacman -S pipa-repo/cloudflare-warp-nox-bin`), then enable the service: `sudo systemctl enable --now warp-svc.service`, register with `warp-cli registration new`, and connect with `warp-cli mode proxy && warp-cli connect`.

### rstudio-desktop-bin

RStudio Desktop IDE for R on Arch Linux ARM (`aarch64`). Tracks the AUR `rstudio-desktop-bin` version, downloads Posit's `arm64` Debian build from `dl.dailies.rstudio.com`, and strips the bundled `copilot-language-server-js` (187 MB) plus unused development files (`include/`, `lib/cmake/`, `lib/pkgconfig/`, `lib/libgit2.a`). Built without checksum verification on the `.deb` because Posit does not publish `.sha256` files for stable `arm64` Debian builds on `dl.dailies.rstudio.com`.

- Product page: [posit.co/products/open-source/rstudio](https://posit.co/products/open-source/rstudio/)
- Source code (AGPL-3.0-or-later): [github.com/rstudio/rstudio](https://github.com/rstudio/rstudio)
- AUR package: [aur.archlinux.org/packages/rstudio-desktop-bin](https://aur.archlinux.org/packages/rstudio-desktop-bin)
- ARM64 patch: [aurpkgbuilds/rstudio-desktop-bin/aur-update.patch](aurpkgbuilds/rstudio-desktop-bin/aur-update.patch)

Install RStudio Desktop directly after enabling the repo: `sudo pacman -S pipa-repo/rstudio-desktop-bin`.

## Client setup

Add to `/etc/pacman.conf`:

```ini
[pipa-repo]
SigLevel = Never
Server = https://github.com/7sarus/pipa-repo/releases/latest/download/
```

Then:

```bash
sudo pacman -Syu
sudo pacman -S pipa-repo/<pkgname>
```

## Niri auto-rotation (`niri-tablet`)

`niri-tablet` ([github.com/GGEZUS/niri-tablet](https://github.com/GGEZUS/niri-tablet)) is currently built locally on `pipa` from `~/niri-tablet` (`makepkg` + `pacman -U`) and is not yet packaged in `pipa-repo`. Its `pkg/PKGBUILD` does not install `scripts/niri-rotate.sh` or `scripts/niri-rotate.service`.

Prerequisites on `pipa`: `pipa-alarm/iio-sensor-proxy`, `libssc`, and `hexagonrpcd-sdsp.service` running. Verify orientation events first:

```bash
monitor-sensor --accel
```

Install the auto-rotate helper and user unit scoped to `niri.service` (so it does not run under `labwc`, `umbriel`, or `denial`):

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user
install -m 755 ~/niri-tablet/scripts/niri-rotate.sh ~/.local/bin/niri-rotate.sh
sed -i 's|^\([[:space:]]*\)"$HOME/.local/bin/niri-osk.sh" resize|\1[ -x "$HOME/.local/bin/niri-osk.sh" ] \&\& "$HOME/.local/bin/niri-osk.sh" resize|' ~/.local/bin/niri-rotate.sh
```

Create `~/.config/systemd/user/niri-rotate.service`:

```ini
[Unit]
Description=Auto-rotate niri outputs from the accelerometer
PartOf=niri.service
After=niri.service

[Service]
Environment=NIRI_ROTATE_OUTPUT=DSI-1
ExecStart=%h/.local/bin/niri-rotate.sh
Restart=on-failure

[Install]
WantedBy=niri.service
```

Enable it:

```bash
systemctl --user daemon-reload
systemctl --user enable --now niri-rotate.service
```

Notes:
- `pipa`'s `DSI-1` connector reports DRM `panel orientation: Right Side Up` (`3`, 270°), which `niri` composes onto `niri msg output DSI-1 transform <value>` (`normal` -> effective `270`, `90` -> `Normal`, `180` -> `90`, `270` -> `180`). Shift the `case "$ORIENT"` mapping in `~/.local/bin/niri-rotate.sh` by +90°:
  - `bottom-up` -> `270`
  - `right-up` -> `normal`
  - `left-up` -> `180`
  - `*` (`normal`) -> `90`
- To add `niri-tablet` and this helper to `pipa-repo`, place a `PKGBUILD` (`arch=('aarch64')`) and `.SRCINFO` under `localpkgbuilds/niri-tablet/`, install `scripts/niri-rotate.sh` (with the `DSI-1` +90° mapping and `niri-osk.sh` guard) and the `DSI-1` user unit from `package()`, commit, and push.

## CI history

Last 10 workflow runs:

| Run | Date/time (UTC) | Date/time (IST) | Trigger | Result | Commit |
| --- | --- | --- | --- | --- | --- |
| [#14](https://github.com/7sarus/pipa-repo/actions/runs/52751378604) | 2026-12-30 12:38 | 2026-12-30 18:08 | push | ✅ success | `9e722e2` revert(steam): remove local steam pkgbuild in favor of pipa-alarm/steam |
| [#13](https://github.com/7sarus/pipa-repo/actions/runs/52748695469) | 2026-12-30 12:22 | 2026-12-30 17:52 | push | ✅ success | `8364df3` feat(steam): add native aarch64 steam and steam-devices packages |
| [#12](https://github.com/7sarus/pipa-repo/actions/runs/52738301062) | 2026-12-30 11:16 | 2026-12-30 16:46 | schedule | ✅ success | `1e8cd9b` docs: update README [skip ci] |
| [#11](https://github.com/7sarus/pipa-repo/actions/runs/52602911374) | 2026-12-29 20:06 | 2026-12-30 01:36 | push | ✅ success | `8a8f895` ci(apklayer): resolve latest upstream release and sha256 at build time |
| [#10](https://github.com/7sarus/pipa-repo/actions/runs/52601390898) | 2026-12-29 19:56 | 2026-12-30 01:26 | workflow_dispatch | ✅ success | `762326b` docs: update README [skip ci] |
| [#9](https://github.com/7sarus/pipa-repo/actions/runs/52592098289) | 2026-12-29 19:04 | 2026-12-30 00:34 | push | ✅ success | `6cfad87` feat(cloudflare-warp-nox-bin): add headless WARP client for aarch64 |
| [#8](https://github.com/7sarus/pipa-repo/actions/runs/52097115730) | 2026-12-27 10:48 | 2026-12-27 16:18 | push | ✅ success | `1f7ae16` ci: change build schedule to twice weekly (Sun/Wed 03:41 UTC) |
| [#7](https://github.com/7sarus/pipa-repo/actions/runs/52096371375) | 2026-12-27 10:42 | 2026-12-27 16:12 | push | ✅ success | `c828ec8` feat(rstudio-desktop-bin): track AUR for aarch64 and strip Copilot/dev files |
| [#6](https://github.com/7sarus/pipa-repo/actions/runs/52095527291) | 2026-12-27 10:34 | 2026-12-27 16:04 | schedule | ✅ success | `1a8e624` docs: update README [skip ci] |
| [#5](https://github.com/7sarus/pipa-repo/actions/runs/52045796956) | 2026-12-27 02:42 | 2026-12-27 08:12 | schedule | ✅ success | `3550786` docs: update README [skip ci] |

## Package updates

The build job runs natively on `ubuntu-24.04-arm` inside `menci/archlinuxarm:base-devel` with read-only permissions. A separate write-enabled `publish` job rebuilds `pipa-repo.db` inside `archlinux:base-devel` on `ubuntu-latest`, keeps the current version plus 2 older ones (`paccache -rk3`), and updates this README.
