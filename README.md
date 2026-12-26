# pipa-repo

An Arch Linux ARM (`aarch64`) pacman repository built natively on GitHub Actions (`ubuntu-24.04-arm`). Each workflow run builds unpublished recipes from `aurpkgbuilds/` (fetched live from AUR) and `localpkgbuilds/`, then publishes them to the `packages` release.

## Packages

| Package | Vendored snapshot | Upstream source | Maintainer | Last updated |
| --- | --- | --- | --- | --- |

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

## Package updates

The build job runs natively on `ubuntu-24.04-arm` inside `menci/archlinuxarm:base-devel` with read-only permissions. A separate write-enabled `publish` job rebuilds `pipa-repo.db` inside `archlinux:base-devel` on `ubuntu-latest`, keeps the current version plus 2 older ones (`paccache -rk3`), and updates this README.
