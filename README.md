# Maclock software

The parts of the [Macintosh Mini](https://github.com/wr/macintosh-mini) that run inside Mac OS,
shared by both builds: the Raspberry Pi one and the
[ESP32 one](https://github.com/wr/macintosh-mini-esp32).

| | |
|---|---|
| [`mac/`](mac/) | **Maclock Status**, a menu bar item for the Mini's battery and Wi-Fi, and **Maclock Setup**, a control panel for its name, chime, time zone, brightness and night dimming. For Mac OS 8 or later. |
| [`disk-image/`](disk-image/) | The recipe for our clean Mac OS 8.1 disk for Basilisk II, published on the [Internet Archive](https://archive.org/details/macos-8.1-basilisk-ii). |

## Get the Mac OS software

Download `Maclock.sit` from the [latest release](https://github.com/wr/maclock-software/releases/latest),
open it on the Mini with StuffIt Expander, and follow its Read Me. On a Mac that isn't a Macintosh
Mini it does nothing.

## Get help

Ask in the help forum on [Wells Workshop on Discord](https://discord.gg/gACNgfyB7k) and pick the
Macintosh Mini tag, where other builders can help too. Found a bug or want a feature? Open a
[GitHub issue](https://github.com/wr/maclock-software/issues).

## Build it

```sh
mac/build.sh        # needs Docker; writes mac/build/Maclock.sit
```

The disk has its own steps: [`disk-image/README.md`](disk-image/README.md).

## Licence

The Mac OS software is GPL-2.0-or-later and the disk recipe is GPL-3.0-or-later;
[`REUSE.toml`](REUSE.toml) says which covers each file. No Apple files are kept here: the disk is
built from pinned downloads.
