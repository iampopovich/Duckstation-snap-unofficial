# DuckStation Fresh (snap)

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/duckstation-fresh)

Unofficial snap of DuckStation, the PlayStation 1 emulator, built from the
GPL-3.0 fork [Kyuyrii/Duckstation-GPL](https://github.com/Kyuyrii/Duckstation-GPL).
It repackages the fork's `DuckStation-x64.AppImage` release asset for amd64.
Not affiliated with or endorsed by the DuckStation authors or the fork's
maintainer.

    sudo snap install duckstation-fresh
    sudo snap connect duckstation-fresh:joystick          # gamepads
    sudo snap connect duckstation-fresh:removable-media   # games on /media, /mnt
    sudo snap connect duckstation-fresh:bluez             # optional, Bluetooth controllers
    sudo snap connect duckstation-fresh:mount-observe     # optional

## Automatic updates

`.github/workflows/build-and-publish.yml` runs every day at 09:00 UTC, on
manual dispatch from the Actions tab, and on pushes to `main` that change
`snapcraft.yaml`, `command-chain/` or the workflow itself:

1. `check-upstream` reads the latest release tag of `Kyuyrii/Duckstation-GPL`
   (GitHub API) and compares it with the version in the `stable` channel of
   `duckstation-fresh`.
2. If they differ (or the run was manual or a push), `build-and-publish` builds
   the snap for amd64 and uploads it to `edge`.
3. `promote-to-stable` promotes `edge` to `stable`.

The version is taken from the release tag at build time (`adopt-info`), so new
releases of the fork need no commit here. The fork publishes releases
irregularly, so the snap only changes when it does.

Required repository secret: `SNAPCRAFT_STORE_CREDENTIALS`
(`snapcraft export-login --snaps=duckstation-fresh --channels=edge,stable creds.txt`).

## Notes

- Settings, memory cards and save states live inside the snap's data
  directory (`~/snap/duckstation-fresh/current/.local/share/duckstation`), not
  in `~/.local/share/duckstation`, so they are separate from a non-snap
  install.
- Games are reachable in `$HOME` (non-hidden paths) and, after connecting
  `removable-media`, in `/media` and `/mnt`.
- Qt themes come from the `lxqt-support-core24` content snap, installed
  automatically as the default provider.
- No BIOS, firmware or games are included. DuckStation needs a BIOS image
  dumped from your own PlayStation console.
- "PlayStation" and "PSX" are registered trademarks of Sony Interactive
  Entertainment Europe Limited. This snap is not affiliated with Sony
  Interactive Entertainment.
- Bugs specific to this packaging belong in this repository's issue tracker,
  not upstream.

## License

Packaging files in this repository: GPL-3.0 (see `LICENSE`).
DuckStation (Kyuyrii/Duckstation-GPL fork): GPL-3.0.
