# The Ender-5 S1, from zero

You own the printer and have never used it. This is what to do first, in
order, and the reasoning behind the parts that are not obvious.

None of it is specific to this project. Do it before you need a case.

---

## What you have

```
  Ender-5 S1
  cube frame, gantry moves XY, bed moves in Z
  Sprite direct-drive extruder        <- this is why TPU is practical
  CR Touch auto bed levelling
  220 x 220 x 280 mm
  hotend to 300 C, bed to 100 C
  Creality's fork of Marlin
```

**The direct-drive extruder is the important feature.** Flexible filament
fails on Bowden machines because the filament buckles in the tube like pushing
rope. A direct drive grips it millimetres from the melt zone. Your keypads are
only printable because of this.

---

## 1. Firmware, and a recommendation you will like

The stock Creality firmware is dated. You have three options and I would pick
the third.

**Creality's own updates.** Easiest, least benefit. Fixes bugs, changes
nothing about print quality.

**A community Marlin build.** Better, but you are compiling someone else's
configuration for your exact machine and the failure mode is a bricked board.

**Klipper, on one of your spare Pis.** More setup, far more capability, and it
suits you specifically:

```
  input shaping        measures and cancels frame resonance. The single
                       biggest print-quality improvement available to this
                       machine, and it is free
  pressure advance     fixes bulging corners and under-extruded line starts
  config is a text file  version control your printer. Yes, really
  Mainsail / Fluidd    web UI, remote monitoring, no SD card shuffling
  the Pi does the maths  the printer board just steps motors
```

You have spare Pi hardware, you run Linux, and your whole instinct is toward
things that live in git and are configured by text. Klipper is that printer.

The cost is a weekend and a willingness to read. The gain is that a machine
sold as a mid-range printer behaves like a good one.

If that sounds like scope creep on top of scope creep, run stock firmware
first, print the calibration sequence below, and decide once you have seen
what the machine does untuned.

---

## 2. Slicer

**OrcaSlicer.** It has the calibration tests built in as menu items rather
than as models you download, which matters enormously when you are learning
what each one is for. PrusaSlicer is the respectable alternative and Cura is
the one everyone used five years ago.

All three run on Linux natively.

---

## 3. Calibration, in order

Do not skip to printing a case. Each step below depends on the previous one
being right, and a case printed on an uncalibrated machine will mislead you
about your own design.

### 3.1 Bed levelling and Z offset

CR Touch probes the bed, but **it cannot know how far your nozzle sits below
the probe**. That number is the Z offset and you set it by hand.

Print a single-layer square. The first layer should look like slightly
squashed lines fused into a sheet, with no gaps and no translucent patches.
Too high and it looks like loose spaghetti; too low and it looks like a
polished smear with ridges.

Everything else in printing depends on this. Nothing else matters if the first
layer is wrong.

### 3.2 Temperature tower

Prints a tower in bands at descending temperatures. Pick the lowest band with
no stringing and good layer bonding.

Do this per filament brand. "PETG" is not a temperature.

### 3.3 Flow rate

Prints a thin-walled cube; you measure the wall with calipers and correct the
multiplier. Fixes walls that are slightly too thick, which shows up later as
parts that do not fit together.

**This one matters more than usual for you**, because a case with screw bosses
and a keypad pocket is a tolerance problem, and flow error is a tolerance
error.

### 3.4 Retraction

Fixes stringing. Short version: direct drive wants far less retraction than
Bowden, typically 0.5-1.5 mm rather than 5-7 mm.

### 3.5 Input shaping and pressure advance

Klipper only, and the reason to run Klipper. Input shaping needs an
accelerometer taped to the toolhead for twenty minutes, once.

### 3.6 A tolerance coupon

Not a standard test, but the one your project actually needs. Print a plate
with:

```
  heat-set insert holes    0.1 mm increments around the datasheet value
  a 10 mm square pocket    0.1, 0.2, 0.3 mm clearance
  a screw clearance hole   M2 at nominal, +0.1, +0.2
```

Then you know your machine's real-world fit, once, and every part after that
is designed against a measurement instead of a guess.

---

## 4. Printing TPU

For the keypads. This is the fiddly one.

```
  speed            15-25 mm/s. Slower than feels reasonable. Slower still
                   if it skips
  temperature      220-240 C, from the tower
  bed              40-60 C
  retraction       0.5-1.0 mm, or zero. Flexible filament retracts badly
  cooling          minimal. TPU does not need it and it hurts layer bonding
  dryness          TPU is hygroscopic and absorbs water in days. Wet TPU
                   pops, strings and prints rough
```

**Dry the filament before you blame the printer.** Four hours at 50 C in a
filament dryer, or a food dehydrator, or an oven you trust. This is the single
most common cause of bad TPU prints and it looks exactly like a settings
problem.

Buy **95A**, not 85A. The softer grades are nicer in the hand and considerably
harder to print, and you have enough unknowns.

---

## 5. Order of operations for this project

```
1  calibrate the machine on PLA        cheap, forgiving, teaches you the UI
2  tolerance coupon                     in PETG, the case material
3  keypad test tile, nine keys          TPU, over real domes
4  one shell in PLA                     check the PCB fits before PETG
5  both shells in PETG
```

Step 3 is the one to get to quickly. How a metal dome feels through 2 mm of
printed TPU is the subjective judgement this entire device rests on, it cannot
be reasoned about, and it costs four hours of printing to answer.

---

## 6. Things that will go wrong, and what they mean

| Symptom | Usually |
|---|---|
| first layer will not stick | Z offset, or a dirty bed. Wash it with dish soap, not alcohol |
| prints lift at the corners | bed too cool, or draughts. PETG and ABS more than PLA |
| stringing | too hot, or wet filament, or too little retraction |
| layers split under stress | too cool, or too much cooling |
| holes come out undersized | normal. Elephant's foot and flow. This is what the coupon measures |
| TPU grinds and stops extruding | too fast. Halve the speed |
| dimensions off by a percent | flow rate, see 3.3 |

---

## 7. What not to buy yet

An enclosure, a hardened nozzle, exotic filament, a second extruder. None of
it helps until the machine is calibrated, and a calibrated stock Ender-5 S1
prints everything this project needs.
