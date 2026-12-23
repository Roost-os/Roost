# Roost OS

An Arch-based `x86_64` Linux distribution with Roost branding, `rook` integration, and automated ISO builds.

## Repository Layout

- `assets/` - Roost logo files (`ascii/roost.txt`, `png/roost.png`, `svg/roost.svg`)
- `iso/` - `archiso` profile, Roost OS identity (`/etc/os-release`, `hostname`, `issue`, `motd`), `fastfetch` config, `systemd-boot` and `syslinux` branding, and live `systemd` services
- `.github/workflows/iso.yml` - CI workflow that builds `roost-*-x86_64.iso`, generates `.sha256` and `SHA256SUMS.txt`, updates the `rolling` pre-release on `main`, and attaches assets to published GitHub releases

## Download and Verify

Download the latest rolling or tagged ISO and checksums from [GitHub Releases](https://github.com/Roost-os/Roost/releases), then verify:

```sh
sha256sum -c SHA256SUMS.txt
```

## Build ISO Locally

On an Arch-based host with `archiso` installed:

```sh
sudo mkarchiso -v -w /tmp/archiso-work -o ./out ./iso
```
