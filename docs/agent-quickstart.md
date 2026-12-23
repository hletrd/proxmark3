# Set up proxmark3 with a coding agent

```sh
claude "Set up https://github.com/hletrd/proxmark3 by following its docs/agent-quickstart.md"
```

Start it in an empty folder. Codex and other coding agents take the same text.

## For the agent

- These steps need a Mac with Apple Silicon and [Homebrew](https://brew.sh). Check both first.
- Ask before you install packages. The `gcc-arm-embedded` cask asks for the user's password, so ask the user to run that command in their own terminal.
- Do not flash a device or write to a card unless the user asks for it. The build needs no device.
- Follow [Steps](#steps) and stop there. The build has worked when the last command lists these three files:

  ```text
  upstream/proxmark3/armsrc/obj/fullimage.elf
  upstream/proxmark3/bootrom/obj/bootrom.elf
  upstream/proxmark3/client/proxmark3
  ```

- Show the user the real output, say whether it matches, and list what you installed and where.

## What to ask for next

- "Flash my Proxmark3 Easy, then show me `hw version`." This overwrites the firmware on the device.
- "Build it for an RDV4." The agent uses `PLATFORM=PM3RDV4 scripts/build.sh`.
- "Back up my own MIFARE Classic card." See [workflows.md](workflows.md).

## Steps

```sh
brew install readline coreutils pkgconf openssl@3 gd libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/hletrd/proxmark3.git
cd proxmark3
scripts/build.sh
ls upstream/proxmark3/armsrc/obj/fullimage.elf upstream/proxmark3/bootrom/obj/bootrom.elf upstream/proxmark3/client/proxmark3
```

Warnings like `ld: warning: -bind_at_load is deprecated on macOS` are harmless.
