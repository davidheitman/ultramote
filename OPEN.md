# OPEN QUESTIONS

Ranked by how expensive they are to defer. Everything above the line changes
the board; everything below is a text file.

---

## Blocks the PCB layout

Only one item here now. The module and dome questions are answered below and
kept for the record.

### ~~Which module, and how many pins does it break out~~ RESOLVED

Checked against the MDBT50Q-1MV2 datasheet, Ver. K.

```
61-pin package, ~15.5 x 10.5 x 2.0 mm
all 48 nRF52840 GPIO broken out
all 32 pins assigned in SCHEMATIC.md are available, with ~a dozen spare
certified FCC, IC, CE, MIC, KC, SRRC, NCC, RCM, WPC
JLCPCB part C5118826, so no special-order fee on turnkey assembly
no 32.768 kHz crystal fitted; P0.00/P0.01 come out as XL1/XL2
21 pins are standard-drive, low-frequency only
```

Two consequences folded into the schematic: the matrix now deliberately sits
on the low-frequency pins so the full-drive ones stay free for the SK6812
chain and the IR carrier, and an external 32.768 kHz crystal is specified,
because the internal RC recalibrates and that costs standby current.

### ~~Dome part number, force, and pad geometry~~ MOSTLY RESOLVED

From the Snaptron design guide. **Round series, 8 mm**, because their guide
names round domes as the style for a double-sided board under a membrane
overlay with a soft tactile feel, which is this device described exactly.

```
8 mm three-leg pads:  P1 3.20  P2 6.73  P3 9.27  S 0.90  F1 0.89   (mm)
solder mask keep-out: 0.38 mm minimum from the outer pad edge
```

**Force is still open and still needs samples**, but it does not block
layout: force varies within a series without changing the footprint. So the
board can be laid out now and the force chosen while it is being made.

Worth asking Snaptron about: a **custom centre hole for backlighting** on the
eight mode keys, where an SK6812 sits directly underneath. They advertise
short lead times and minimal engineering charges for custom features.

### Does the IR emitter need a constant-current sink

With a plain series resistor the LED current swings about 2.3x between a flat
cell and USB power, so range is worst exactly when you most want it. A
two-transistor current sink fixes it for a few cents.

The honest answer depends on how much IR range you actually need, which stage
2 tells you. **Lay the footprint out either way** and populate it or not; that
costs nothing now and a respin later.

### Exact key positions

The layout is settled in shape (split blocks, number row, centre mouse trio,
mirrored modifiers) but no coordinates exist. That is CAD work, and it has to
happen in step with the case, because the keypad, the light guide and the dome
pads all share the same grid.

---

## Blocks the firmware but not the board

### Does USB MSC + LittleFS work cleanly alongside ZMK

The design calls for `codes.json` on a USB mass storage volume. The UF2
bootloader's drive is not that volume, so the application needs its own MSC
class over a flash partition.

Supported in Zephyr, untried here, and the largest single piece of the IR
subsystem. Fallbacks if it fights back are in `firmware/ir/README.md`.

### Air mouse filtering

Gyro-to-pointer tuning is subjective and cannot be designed on paper. Stage 1
answers it.

### The native IR address

**Deliberately deferred.** Capturing the TV, the Denon and the Dyson decodes
their protocols and addresses as a side effect, so the native NEC extended
address gets picked with full knowledge of the room rather than guessed up
front. See `DESIGN.md` section 7.

---

## Free to decide later

### Legends

The weakest part of the design, and the only part with no proven path.

A 0.4 mm nozzle resolves about 0.8 mm, so printed legends are chunky but
legible for letters and numbers and will not survive detailed media icons.
Likely split: text printed at home, icons sourced as a resin print, laser-cut
mylar or a UV-printed overlay.

**A remote with blank keys is a working remote.** This gates nothing, but it
is worth prototyping early on a test coupon because it is the one thing here
that might not work at all.

### Fn layer mappings

A `.keymap` text file. Rewrite on the sofa, rebuild in CI, drag a new `.uf2`
across in thirty seconds. There is no reason to settle these before using the
device, and good reason not to.

### Scroll

Dropped. Arrow keys do the job in Kodi. If that changes, `Fn` plus air-mouse
motion is a few lines of keymap and no hardware.

### BLE profile switching

ZMK supports five paired hosts. Needs a key combination assigned, and the mode
keys are sitting there doing nothing in keyboard context.

### Battery and charge status display

The eight mode LEDs are the only status channel in the design. Low battery and
charging want a pattern each. Firmware, free, but only if those LEDs are
accepted as the status display rather than purely mode indicators.

---

## Resolved, recorded so they are not reopened

| Question | Answer | Why |
|---|---|---|
| ESP32 or nRF52840 | nRF52840 | idle power, and ZMK is built for it |
| bare chip or module | module | inherited FCC/IC/CE, shareable design |
| antenna position | dead centre | both ends are under a hand when typing |
| scroll wheel | dropped | wanted the antenna's space, and the sofa spins it |
| tactile switches | dropped | 4-5 mm tall and clicky across 106 keys |
| carbon pill membrane | dropped | conductive, cannot be printed, 106 by hand |
| metal domes | **chosen** | decouples contact from the printed keypad |
| white backlight | dropped | Vf 2.8-3.2 V fails as the cell drops |
| amber backlight | **chosen** | ~2.1 V works across the whole range |
| per-key LEDs | dropped | power, cost, and 106 of them |
| ambient light sensor | dropped | a part and a pin to save single-digit mAh/day |
| mic and speaker | dropped | not wanted |
| status LED | dropped | the backlight does it better |
| BLE wake of the host | dropped | unreliable on Linux. IR through the FLIRC works |
