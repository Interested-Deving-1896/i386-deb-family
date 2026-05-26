# i386-deb-family

Umbrella repo for the Debian-family i386 kernel and CD image port effort — covering Debian, Devuan, and Ubuntu.

All three distros share the same kernel lineage (Debian's `linux` source package), making a unified reference point practical.

## Structure

**`main` branch** — this branch. Contains the manifest (`manifest.json`) linking all child repos, and shared tooling.

**Per-distro branches** — actual kernel/CD content, one branch per distro+release:

| Branch | Distro | Release | Role |
|--------|--------|---------|------|
| `debian/trixie` | Debian | Trixie 13 | stable |
| `debian/forky` | Debian | Forky 14 | testing |
| `debian/sid` | Debian | Sid | unstable |
| `devuan/excalibur` | Devuan | Excalibur 6 | stable (Trixie base) |
| `devuan/forky` | Devuan | Forky* | testing (Forky base) |
| `devuan/ceres` | Devuan | Ceres | unstable (Sid base) |
| `ubuntu/resolute` | Ubuntu | Resolute 26.04 LTS | stable |
| `ubuntu/stonking` | Ubuntu | Stonking 26.10 | development |
| `ubuntu/devel` | Ubuntu | Devel | rolling alias (Sid equivalent) |

## Child Repos

See [`manifest.json`](./manifest.json) for the full index of all individual and family repos per distro.

### Debian
- Kernel family: [debian-linux-i386-trixie-forky-sid](https://github.com/Interested-Deving-1896/debian-linux-i386-trixie-forky-sid)
- CD family: [debian-cd-i386-trixie-forky-sid](https://github.com/Interested-Deving-1896/debian-cd-i386-trixie-forky-sid)
- Full family: [debian-i386-trixie-forky-sid](https://github.com/Interested-Deving-1896/debian-i386-trixie-forky-sid)

### Devuan
- Kernel family: [devuan-linux-i386-excalibur-forky-ceres](https://github.com/Interested-Deving-1896/devuan-linux-i386-excalibur-forky-ceres)
- CD family: [devuan-cd-i386-excalibur-forky-ceres](https://github.com/Interested-Deving-1896/devuan-cd-i386-excalibur-forky-ceres)
- Full family: [devuan-i386-excalibur-forky-ceres](https://github.com/Interested-Deving-1896/devuan-i386-excalibur-forky-ceres)

> \* `forky` is a placeholder — Devuan has not yet named their Forky-based release. Will be renamed when the official name is announced.

### Ubuntu
- Kernel family: [ubuntu-linux-i386-resolute-stonking-devel](https://github.com/Interested-Deving-1896/ubuntu-linux-i386-resolute-stonking-devel)
- CD family: [ubuntu-cd-i386-resolute-stonking-devel](https://github.com/Interested-Deving-1896/ubuntu-cd-i386-resolute-stonking-devel)
- Full family: [ubuntu-i386-resolute-stonking-devel](https://github.com/Interested-Deving-1896/ubuntu-i386-resolute-stonking-devel)

## Upstream Sources

| Distro | Kernel | CD |
|--------|--------|----|
| Debian | [salsa.debian.org/kernel-team/linux](https://salsa.debian.org/kernel-team/linux) | [salsa.debian.org/images-team/debian-cd](https://salsa.debian.org/images-team/debian-cd) |
| Devuan | [git.devuan.org/devuan/linux](https://git.devuan.org/devuan/linux) | [git.devuan.org/devuan-packages/debian-cd](https://git.devuan.org/devuan-packages/debian-cd) |
| Ubuntu | [kernel.ubuntu.com/git/ubuntu/ubuntu-devel.git](https://kernel.ubuntu.com/git/ubuntu/ubuntu-devel.git) | [git.launchpad.net/~ubuntu-cdimage/ubuntu-cdimage](https://git.launchpad.net/~ubuntu-cdimage/ubuntu-cdimage) |
