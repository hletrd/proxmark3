# proxmark3

A research workspace for the **Proxmark3** RFID platform (and its derivatives) and
**MIFARE** tags. The upstream firmware/client source is vendored here as a
**git subtree** so it stays fully buildable locally and can be refreshed from
upstream on demand.

## Quickstart with agents

```sh
claude "Set up https://github.com/hletrd/proxmark3 by following its docs/agent-quickstart.md"
```

Codex and other coding agents take the same text.

## Slowstart for humans

These steps are for a Mac with Apple Silicon, [Homebrew](https://brew.sh) and a Proxmark3 Easy or another generic clone.

```sh
brew install readline coreutils pkgconf openssl@3 gd libusb
brew install --cask gcc-arm-embedded    # ARM compiler with newlib, asks for your password
git clone https://github.com/hletrd/proxmark3.git
cd proxmark3
scripts/build.sh                        # builds client and firmware, needs no device
```

Homebrew's own `arm-none-eabi-gcc` does not work: it comes without newlib, and the firmware build stops with `fatal error: stdint.h`.

With the Proxmark3 connected:

```sh
scripts/flash.sh                        # writes bootrom and firmware to the device
cd upstream/proxmark3 && ./pm3          # starts the client, finds the port itself
```

Good first commands in the client are `hw version`, `hw status`, `hw tune` (antenna check), `hf search` and `lf search`.

The script builds for `PLATFORM=PM3GENERIC`. For an RDV4 run `PLATFORM=PM3RDV4 scripts/build.sh`; `PM3ICOPYX` and `PM3ULTIMATE` also exist. It leaves out the Qt plot window (`SKIPQT=1`).

If the flasher finds no device, unplug it, hold its button, plug it in and release the button. Two LEDs stay lit. If the flasher reports a mismatch, client and firmware come from different source versions: build both again before you think about `--force`.

## Dump and clone MIFARE Classic

```sh
scripts/mfc-dump.sh mycard                       # recover keys + dump -> dumps/mycard.dump
scripts/mfc-clone.sh ~/hf-mf-<UID>-dump.bin      # write to a magic card + verify
scripts/mfc-verify.sh ~/hf-mf-<UID>-dump.bin     # compare a card to a reference dump
scripts/mfc-clone-watch.sh ~/hf-mf-<UID>-dump.bin  # hands-free batch: just swap cards
```

All steps, attacks, magic card types and known problems: [`docs/workflows.md`](docs/workflows.md).

## Repository layout

```
.
├── README.md                       # this file
├── docs/                           # research notes
│   ├── device-notes.md             # the specific device connected to this host
│   ├── proxmark3-and-derivatives.md# hardware/firmware landscape
│   ├── mifare-tags.md              # MIFARE families + relevant PM3 workflows
│   └── workflows.md                # operational playbook + scripts reference
├── scripts/                        # reusable build/flash/dump/clone/verify helpers
└── upstream/
    └── proxmark3/                  # git subtree of RfidResearchGroup/proxmark3 (Iceman)
```

Card dumps and recovered keys live under `dumps/` and are **gitignored**, so they never
leave the machine.

### Why a subtree (not a submodule)

The full upstream source lives *inside* this repo, so a fresh clone builds without
extra `git submodule` steps, and the vendored code is pinned to an exact commit.
Updates are pulled explicitly:

```sh
# refresh the Iceman source to upstream master
git subtree pull --prefix upstream/proxmark3 \
    https://github.com/RfidResearchGroup/proxmark3.git master --squash
```

## The Iceman fork

We vendor the [**RfidResearchGroup/proxmark3**](https://github.com/RfidResearchGroup/proxmark3)
fork (the "Iceman" fork). It is the de-facto standard firmware for Proxmark3
devices, with far more features, tag support and attacks than the original
[Proxmark/proxmark3](https://github.com/Proxmark/proxmark3) mainline.

## Research notes

- [`docs/workflows.md`](docs/workflows.md): working steps and all scripts
- [`docs/device-notes.md`](docs/device-notes.md): the device used here
- [`docs/proxmark3-and-derivatives.md`](docs/proxmark3-and-derivatives.md): hardware and firmware variants
- [`docs/mifare-tags.md`](docs/mifare-tags.md): MIFARE tag families and how to handle them

## License / attribution

The vendored `upstream/proxmark3` tree retains its original license
(GPL-3.0, see `upstream/proxmark3/LICENSE.txt`) and authorship. This repository is a
research workspace only.
