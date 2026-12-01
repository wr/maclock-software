# Maclock software

What runs inside Mac OS on a Macintosh Mini, for both builds: github.com/wr/macintosh-mini (the
Raspberry Pi build) and github.com/wr/macintosh-mini-esp32.

**This file is current state only. Edit it in place; never append dated entries.**

## Source of truth
- GitHub: github.com/wr/maclock-software, remote `origin`. Private until Wells opens it; treat
  everything committed as public all the same: no machine addresses or logins, customer details or
  plans.
- Linear project: Macintosh Mini (id: 1598d0ac-9f10-4eb8-989e-89ffd628cdcd), team Personal
- Branch prefix: wells/
- PR mode: ready

## Rules
- Never commit Apple files or anything made from them: ROMs, disk images, system software.
- Licences: `mac/` is GPL-2.0-or-later and every file there starts with an SPDX line;
  `disk-image/` code is GPL-3.0-or-later. `REUSE.toml` says which covers each file.
- Mac OS software already out there keeps sending its requests (`mac/MiniLink.h`): never change or
  drop one, only add. Both builds answer them: `main/serial_esp32.cpp` and `main/mac_link.c` in the
  ESP32 repo, `maclock-build/mini_link.py` in the Pi repo. A new request needs an answer in both.
- A disk version is never replaced or uploaded twice: installers pin its checksum. A new one gets a
  new file name, then a new pin in both builds (`DISK_DL_*` in the Pi repo's `setup.sh`,
  `downloads.h` in the ESP32 repo).

## Commands
```sh
mac/build.sh                                          # Mac OS software and Maclock.sit (Docker, Retro68's image)
cd disk-image && .venv/bin/python -m unittest -v      # disk recipe's tests (venv per its README)
```

## Layout
```
mac/MiniStatus/     extension "Maclock Status": the menu bar item (battery, Wi-Fi, chime, dimming),
                    restarting Mac OS when the Mini asks, and Mac OS's memory for System Stats
mac/MiniPanel/      control panel "Maclock Setup": the Mini's name, chime, time zone, brightness,
                    dimming, laid out like the settings page; turns the web page's password off
mac/MiniLink.h      the requests and replies both use; on a Mac that isn't a Mini nothing answers
mac/ReadMe.txt      the Read Me in Maclock.sit
mac/make_sit.py     packs the software and the Read Me into Maclock.sit (StuffIt 1.5)
disk-image/         recipe for the Mac OS 8.1 disk on the Internet Archive (item
                    `macos-8.1-basilisk-ii`); its README has the steps
```

## Releases
A tag `vX.Y.Z`, pushed by a maintainer, builds `Maclock.sit` and publishes it on a GitHub release
(`.github/workflows/release.yml`). The disk is published by hand, per `disk-image/README.md`.
