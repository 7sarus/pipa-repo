# pipa-repo: Arch Linux ARM (aarch64) pacman repository

Prebuilt Arch Linux ARM (`aarch64`) pacman packages built natively on GitHub Actions (`ubuntu-24.04-arm`), including RStudio Desktop for ARM64, apklayer for running Android apps on Wayland, and the headless Cloudflare WARP client. Each workflow run checks `aurpkgbuilds/` against AUR and builds unpublished recipes from both `aurpkgbuilds/` and `localpkgbuilds/`, then publishes them to the [`packages` release](https://github.com/7sarus/pipa-repo/releases/tag/packages).

## Packages

| Package | Vendored snapshot | Upstream source | Maintainer | Last updated |
| --- | --- | --- | --- | --- |
| `apklayer` | 0.5.27-1 | [https://github.com/erfanoabdi/apklayer](https://github.com/erfanoabdi/apklayer) | 7sarus | 2026-12-26 |
| `cloudflare-warp-nox-bin` | 2026.9.3927-2 | [https://1.1.1.1](https://1.1.1.1) | "Amhairghin" Oscar Garcia Amor (https://ogarcia.me) | 2026-12-29 |
| `linux-pipa-7sarus` | 7.4.0-13 | [https://github.com/7sarus/pipa.kernel](https://github.com/7sarus/pipa.kernel) | 7sarus | 2027-01-02 |
| `linux-pipa-7sarus-headers` | 7.4.0-13 | [https://github.com/7sarus/pipa.kernel](https://github.com/7sarus/pipa.kernel) | 7sarus | 2027-01-02 |
| `niri-tablet` | 26.12.25.g3da3ccee-1 | [https://github.com/GGEZUS/niri-tablet](https://github.com/GGEZUS/niri-tablet) | 7sarus | 2026-12-30 |
| `ram-cli` | 0.6.1-1 | [https://github.com/cesarferreira/ram](https://github.com/cesarferreira/ram) | Rafael Dominiquini | 2027-01-02 |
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

### ram-cli

Animated terminal dashboard showing which app is using memory; the command is `ram`. Tracks the AUR `ram-cli`, built from source for `aarch64`.

- Upstream: [github.com/cesarferreira/ram](https://github.com/cesarferreira/ram)
- AUR package: [aur.archlinux.org/packages/ram-cli](https://aur.archlinux.org/packages/ram-cli)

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

`niri-tablet` ([github.com/GGEZUS/niri-tablet](https://github.com/GGEZUS/niri-tablet)) is packaged under [localpkgbuilds/niri-tablet/PKGBUILD](localpkgbuilds/niri-tablet/PKGBUILD) with a stripped binary, `/usr/bin/niri-rotate.sh`, and `/usr/lib/systemd/user/niri-rotate.service` scoped to `niri.service`.

Prerequisites on `pipa`: `pipa-alarm/iio-sensor-proxy`, `libssc`, and `hexagonrpcd-sdsp.service` running (`monitor-sensor --accel` should report orientation events).

```bash
sudo pacman -S pipa-repo/niri-tablet
systemctl --user enable --now niri-rotate.service
```

Notes:
- Add `IgnorePkg = niri` in `/etc/pacman.conf` so `pacman -Syu` does not replace it with stock `niri`.
- `pipa`'s `DSI-1` connector reports DRM `panel orientation: Right Side Up` (`3`, 270°), so the packaged `niri-rotate.sh` shifts orientations by +90° (`bottom-up` -> `270`, `right-up` -> `normal`, `left-up` -> `180`, `normal` -> `90`) and guards `$HOME/.local/bin/niri-osk.sh resize`.
- `niri-rotate.service` sets `NIRI_ROTATE_OUTPUT=DSI-1` and binds to `niri.service` so it does not run under `labwc`, `umbriel`, or `denial`.

## CI history

Last 10 workflow runs:

| Run | Date/time (UTC) | Date/time (IST) | Trigger | Result | Commit |
| --- | --- | --- | --- | --- | --- |
| [#18](https://github.com/7sarus/pipa-repo/actions/runs/53354523669) | 2027-01-02 20:37 | 2027-01-03 02:07 | push | ✅ success | `bff42db` feat: add ram-cli |
| [#17](https://github.com/7sarus/pipa-repo/actions/runs/53307565666) | 2027-01-02 14:04 | 2027-01-02 19:34 | push | ✅ success | `1fda198` localpkgbuilds/linux-pipa-7sarus: rename downloaded source to avoid PKGDEST collision |
| [#15](https://github.com/7sarus/pipa-repo/actions/runs/52786059381) | 2026-12-30 16:05 | 2026-12-30 21:35 | push | ✅ success | `a309613` feat(niri-tablet): add aarch64 package with DSI-1 auto-rotation |
| [#14](https://github.com/7sarus/pipa-repo/actions/runs/52751378604) | 2026-12-30 12:38 | 2026-12-30 18:08 | push | ✅ success | `9e722e2` revert(steam): remove local steam pkgbuild in favor of pipa-alarm/steam |
| [#13](https://github.com/7sarus/pipa-repo/actions/runs/52748695469) | 2026-12-30 12:22 | 2026-12-30 17:52 | push | ✅ success | `8364df3` feat(steam): add native aarch64 steam and steam-devices packages |
| [#12](https://github.com/7sarus/pipa-repo/actions/runs/52738301062) | 2026-12-30 11:16 | 2026-12-30 16:46 | schedule | ✅ success | `1e8cd9b` docs: update README [skip ci] |
| [#11](https://github.com/7sarus/pipa-repo/actions/runs/52602911374) | 2026-12-29 20:06 | 2026-12-30 01:36 | push | ✅ success | `8a8f895` ci(apklayer): resolve latest upstream release and sha256 at build time |
| [#10](https://github.com/7sarus/pipa-repo/actions/runs/52601390898) | 2026-12-29 19:56 | 2026-12-30 01:26 | workflow_dispatch | ✅ success | `762326b` docs: update README [skip ci] |
| [#9](https://github.com/7sarus/pipa-repo/actions/runs/52592098289) | 2026-12-29 19:04 | 2026-12-30 00:34 | push | ✅ success | `6cfad87` feat(cloudflare-warp-nox-bin): add headless WARP client for aarch64 |
| [#8](https://github.com/7sarus/pipa-repo/actions/runs/52097115730) | 2026-12-27 10:48 | 2026-12-27 16:18 | push | ✅ success | `1f7ae16` ci: change build schedule to twice weekly (Sun/Wed 03:41 UTC) |

## Package updates

The build job runs natively on `ubuntu-24.04-arm` inside `menci/archlinuxarm:base-devel` with read-only permissions. A separate write-enabled `publish` job rebuilds `pipa-repo.db` inside `archlinux:base-devel` on `ubuntu-latest`, keeps the current version plus 2 older ones (`paccache -rk3`), and updates this README.
