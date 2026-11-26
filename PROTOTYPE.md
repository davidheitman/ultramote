# STAGE 1: THE PROTOTYPE

Sixty-four dollars and a weekend. Do this before anything else.

Its only job is to answer four questions that would be ruinous to get wrong
after a board exists. It is not a step toward the remote; it is a test of the
assumptions the remote is built on.

---

## What to order

See `hardware/BOM.md`. The short version:

```
2x  Seeed XIAO nRF52840 Sense      the Sense variant, for the onboard IMU
1x  4x4 tactile matrix keypad
1x  LiPo 500 mAh, JST-PH 2.0
1x  breadboard and jumpers
1x  USB-C data cable
```

Two XIAOs because you will brick one, and a week of shipping is worse than
eighteen dollars.

**Also worth ordering: a Nordic Power Profiler Kit II**, about $100. Question
4 below cannot be answered with a handheld multimeter, and it is the question
that determines whether this remote lasts four months or four days.

---

## The four questions

### 1. Does Bluetooth HID actually work on your HTPC?

The whole design assumes BLE HID is boring and solved on Linux. Mostly it is.
Prove it on *your* machine, with *your* BlueZ version, before building
hardware around it.

```
flash stock ZMK, confirm the UF2 drag-and-drop works
pair to the HTPC
type into a terminal from the sofa
power-cycle the XIAO and confirm it reconnects without re-pairing
```

Reconnection after a power cut is the one people get wrong, and you have a
hard power switch in the design, so it will happen every single day.

### 2. Does the air mouse feel usable, or nauseating?

**This is the question I would be least confident about**, and it is cheap to
answer here.

Air mice live or die on gyro-to-pointer filtering. Too little smoothing and
the cursor jitters with your pulse; too much and it steers like a boat. That
tuning is firmware, it is subjective, and it is yours to find.

Get the LSM6DS3TR-C feeding ZMK's pointing layer and move a cursor around
Kodi. If it feels wrong, the fix is filtering, not hardware, but you want to
know that now.

### 3. How much does a hand cost you in range?

Hold it in each grip at sofa distance and watch RSSI and packet loss:

```
two-handed landscape, thumbs typing      the critical case
one-handed, wand grip                    the air mouse case
flat on a table, nothing touching it     the control
```

The antenna decision in `DESIGN.md` rests on the centre of the device being
clear in both grips. You have already confirmed that from using the i13, so
this is corroboration rather than discovery. But if a hand costs 15 dB rather
than 3 dB, you want that number before laying out a board.

The XIAO's antenna and ground plane are not the ones you will ship, so treat
this as an order-of-magnitude answer.

### 4. What is the real sleep current?

```
deep sleep, radio off, IMU in wake-on-motion
```

Target is 50 uA. If it comes back near 500 uA, something is misconfigured and
finding it now is far easier than finding it on a board with 106 switches.

From the power analysis: 50 uA standby is 1.2 mAh/day, and 500 uA is 12
mAh/day, which is about what all your actual usage costs. The difference
between those two numbers is the difference between six months and six weeks.

Also worth capturing while you have the tooling attached: what the IMU costs
in wake-on-motion mode, and what a BLE connection interval actually draws.

---

## What success looks like

```
[ ] UF2 drag-and-drop flashes cleanly
[ ] 4x4 matrix types into the HTPC over BLE
[ ] pairing survives a power cut and reconnects on wake
[ ] Fn layer emits the right thing
[ ] IMU drives the pointer and it feels good
[ ] wake-on-motion fires from deep sleep
[ ] sleep current measured and written down
[ ] hand attenuation measured in both grips
```

Write the numbers down in this file when you have them. The next person to
touch this design will be you, in three weeks, having forgotten all of it.

---

## Measured results

Fill in as you go.

| Measurement | Target | Actual | Notes |
|---|---|---|---|
| sleep current | 50 uA | | |
| IMU wake-on-motion | ~15 uA | | |
| BLE connected, idle | ~2 mA | | |
| hand attenuation, typing grip | ? | | |
| hand attenuation, wand grip | ? | | |
| reconnect after power cut | works | | |
| air mouse feel | usable | | subjective, write a sentence |

---

## What stage 1 deliberately does not do

No IR. No backlight. No case. No PCB. No 106 keys.

Every one of those is a known quantity or a later stage, and adding them here
would obscure the four answers above. If the air mouse feels terrible, nothing
else in this project matters until that is solved, and you want to discover it
on a breadboard rather than after a board house lead time.

---

## Stage 2 onward

```
2  IR          transmit against the FLIRC first, then receive and learning
3  power       backlight, measure, confirm the LED architecture
4  PCB         KiCad, Gerbers, turnkey assembly
5  case        the part that needs the printer skills
```

Stage 2 parts are listed in `hardware/BOM.md` and are about $15. Do not order
them yet; stage 1 might change the design.
