# firmware

ZMK configuration for ultramote.

## Honest status

| | |
|---|---|
| Stage 1 prototype shield | drafted, untested |
| Keymap | drafted, untested |
| Production board definition | not started, needs the PCB to exist |
| IR driver | outline only, see `ir/` |
| Air mouse input driver | outline only |

**None of this has been compiled.** It is structurally correct ZMK as of the
version pinned in `config/west.yml`, written from the documentation rather
than from a working build. Expect to fix things. The value is in having the
shape right, not in it building first time.

Verify against current ZMK docs before trusting any binding name:
<https://zmk.dev/docs>

## How ZMK builds

You do not need a toolchain. Push this repo, GitHub Actions builds it, you
download a `.uf2`.

```
1  push to GitHub
2  Actions runs the ZMK build workflow against build.yaml
3  download the artifact
4  plug in the board over USB-C, double-tap reset
5  it mounts as a USB mass storage volume
6  drag the .uf2 onto it
7  it reboots running the new firmware
```

That last part is the "firmware updates over the same USB-C port" requirement
in the spec, and it is solved by the bootloader rather than by anything we
write.

## Layout

```
config/
  west.yml              ZMK version pin
  ultramote.conf        Kconfig: what features are on
  ultramote.keymap      the keymap, in devicetree syntax
boards/shields/
  ultramote_proto/      stage 1: 4x4 matrix on a XIAO nRF52840 Sense
  ultramote/            production: the real 11x10 matrix. Not written yet
ir/
  README.md             the IR driver design, which is the custom work
build.yaml              what Actions builds
```

## The keymap is devicetree

This is the one genuinely strange thing. ZMK keymaps are written in `.dts`
syntax, the same format the Linux kernel uses to describe hardware. It looks
like a config file crossed with a C struct. Odd for a day, fine after that.

## What is actually custom work

Almost all of this spec is configuration. Three pieces are real C against
Zephyr APIs:

**IR transmit and learning.** A Zephyr driver plus a ZMK behavior so a
keypress fires a code. This is the bulk of the work and nothing like it exists
in ZMK today. See `ir/README.md`.

**IMU to pointer.** A Zephyr input driver feeding ZMK's pointing listener.
Partially exists for other sensor types, so this is adaptation rather than
starting cold.

**Backlight and wake-on-motion.** Mostly Zephyr power management config plus
a small amount of glue.
