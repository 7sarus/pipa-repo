# pipa-repo

An Arch Linux ARM (`aarch64`) pacman repository built natively on GitHub Actions (`ubuntu-24.04-arm`). Each workflow run builds unpublished recipes from `aurpkgbuilds/` (fetched live from AUR) and `localpkgbuilds/`, then publishes them to the `packages` release.

## Packages

| Package | Vendored snapshot | Upstream source | Maintainer | Last updated |
| --- | --- | --- | --- | --- |
| `apklayer` | 0.5.27-1 | [https://github.com/erfanoabdi/apklayer](https://github.com/erfanoabdi/apklayer) | 7sarus | 2026-12-26 |
| `rstudio-desktop-bin` | 2026.12.1.304-1 | [https://posit.co/products/open-source/rstudio/](https://posit.co/products/open-source/rstudio/) | Clemens Brunner | 2026-12-27 |

Checked-in AUR recipes are snapshots; CI fetches each current AUR `PKGBUILD` at run time, keeps local-only assets, and applies `aur-update.patch` when present. Packages must declare `aarch64` or `any` in `arch=()`. Keep a `.SRCINFO` file (`makepkg --printsrcinfo > .SRCINFO`) in each package directory for database verification and this table.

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

## CI history

Last 10 workflow runs:

| Run | Date/time (UTC) | Date/time (IST) | Trigger | Result | Commit |
| --- | --- | --- | --- | --- | --- |
| [#7](https://github.com/7sarus/pipa-repo/actions/runs/52096371375) | 2026-12-27 10:42 | 2026-12-27 16:12 | push | ✅ success | `c828ec8` feat(rstudio-desktop-bin): track AUR for aarch64 and strip Copilot/dev files |
| [#6](https://github.com/7sarus/pipa-repo/actions/runs/52095527291) | 2026-12-27 10:34 | 2026-12-27 16:04 | schedule | ✅ success | `1a8e624` docs: update README [skip ci] |
| [#5](https://github.com/7sarus/pipa-repo/actions/runs/52045796956) | 2026-12-27 02:42 | 2026-12-27 08:12 | schedule | ✅ success | `3550786` docs: update README [skip ci] |
| [#4](https://github.com/7sarus/pipa-repo/actions/runs/52020995744) | 2026-12-26 22:54 | 2026-12-27 04:24 | schedule | ✅ success | `46a4f36` docs: update README [skip ci] |
| [#3](https://github.com/7sarus/pipa-repo/actions/runs/51994377352) | 2026-12-26 19:07 | 2026-12-27 00:37 | workflow_dispatch | ✅ success | `3f9bb52` feat: scaffold aarch64 repo CI and add apklayer 0.5.27 |

## Package updates

The build job runs natively on `ubuntu-24.04-arm` inside `menci/archlinuxarm:base-devel` with read-only permissions. A separate write-enabled `publish` job rebuilds `pipa-repo.db` inside `archlinux:base-devel` on `ubuntu-latest`, keeps the current version plus 2 older ones (`paccache -rk3`), and updates this README.
