# DESIGN

Every decision in this project, why it was made, and what was rejected.

This file exists because in three weeks nobody will remember why the antenna
is in the middle of the board, and the reason is load-bearing.

---

## 1. What this is

A media centre remote with two faces. One is a thumb keyboard with an air
mouse, speaking Bluetooth HID. The other is a learning infrared remote with
eight device modes. One battery, one USB-C port, one 3D printed case.

It exists because the Rii mini i13 is the closest approximation available, it
is out of production, and it has three problems: no F-keys, no IR learning,
and no way to configure or back up anything.

### Requirements, as stated

- Full thumb keyboard, F-keys reachable, air mouse, both over Bluetooth
- IR side with learning, multiple modes, each key sending different codes per mode
- All keys backlit, auto-dimming, waking on pick-up
- 3D printed case and keypads, printable on an Ender-5 S1
- USB-C for charging, firmware updates and configuration
- Wakes the host from sleep
- Long, reliable Bluetooth range for typing
- Open hardware, open source, industry-standard formats
- Cheap without being bad
- User-replaceable high-capacity battery
- Linux first

---

## 2. The silicon and the stack

**nRF52840, running ZMK on Zephyr.**

ZMK provides, as configuration rather than code: BLE HID keyboard and mouse,
multi-host pairing, layers, power management with deep sleep and wake on
keypress, USB HID, pointing device integration, and a UF2 bootloader that
makes firmware update a drag-and-drop onto a USB mass storage volume.

Zephyr provides the device model, Kconfig, in-tree IMU drivers, PWM for the
IR carrier and timer capture for IR learning.

**Rejected:** ESP32-S3, whose idle power is wrong for a device that lives on a
sofa for months. RP2350 and the Pico 2 W, whose Bluetooth HID stack is far
less proven for keyboards than ZMK on nRF52840, which is what the entire
wireless mechanical keyboard community runs.

### Module, not bare chip

**Raytac MDBT50Q-1MV2**: an nRF52840 with matching network and chip antenna
on a 61-pin module, roughly 15.5 x 10.5 x 2.0 mm. Certified **FCC, IC, CE,
MIC (Telec), KC, SRRC, NCC, RCM and WPC**, which is most of the world. Roughly
$6-8, and it is **JLCPCB part C5118826**, so turnkey assembly does not incur a
special-order fee.

All 48 nRF52840 GPIO are broken out. No 32.768 kHz crystal is fitted; P0.00
and P0.01 come out as XL1/XL2 for an external one.

The certification is not for our benefit. It means somebody else can build
this design, or sell one, without doing their own radio certification. For a
project meant to be shareable that is the difference between a design and a
curiosity.

**The certification is inherited only if the module's layout rules are
followed.** The antenna keep-out, ground plane extents and metal clearance in
the module datasheet are hard constraints, not suggestions.

**Rejected:** a bare nRF52840, which would need our own certification. A
Nice!Nano style daughterboard, which breaks out about 18 GPIO where the matrix
alone wants 21, and which would put the antenna and the USB-C connector
wherever the daughterboard happens to sit rather than where they need to be.

### Nobody solders anything

Turnkey assembly from the board house. Gerbers, BOM and pick-and-place go out,
a populated board comes back. At 106 switches and a module with a fine-pitch
footprint, hand assembly was never realistic, which means "is this easy to
hand solder" correctly played no part in the architecture.

---

## 3. Physical design

### Dimensions

```
                  width     length    thickness
  Rii i13         50.8      152.4      9.5 mm      (2 x 6 x 3/8 in)
  ultramote max   60.3      165.1     15.9 mm      (2 3/8 x 6 1/2 x 5/8 in)
```

Length and width are capped by reach: longer and the keys are too far apart in
the two-handed landscape grip, wider and the centre keys become a stretch.
Thickness is the one dimension allowed to grow, and it is spent entirely on
battery capacity.

### Key count and layout

```
  keyboard face    63     split left/right, mouse trio in the centre column
  media face       43     including 8 mode selectors
  TOTAL           106     matrix floor: 21 GPIO
```

At the maximum footprint that gives **12.6 mm pitch on the keyboard face** and
15.2 mm on the media face. The i13 manages with less.

The layout is taken from the i13 because it is already correct. The split is
not cosmetic: both thumbs work inward from the edges and the mouse buttons
land under them. The doubled `Fn`, `Shift` and `Alt` are not redundancy
either, because every `Fn` combination needs the modifier under the opposite
thumb from the key being reached for.

**Keyboard face**

```
  Esc  1 2 3 4 5     [L click]      6 7 8 9 0  -   Bksp
  Tab  Q W E R T     [air mouse]    Y U I O P  [   ]
  Caps A S D F G     [R click]      H J K L ;  '   Enter
  Shift Z X C V B                   N M , . /  up  Shift
  Fn Ctrl Win Alt Spc               Spc Alt Fn lf dn rt
```

F1 to F12 live on `Fn` plus the number row. On a US layout this costs nothing,
because `Shift` plus a number already produces the symbols from the host, so
the entire Fn number row is free. Del, Home, End, PgUp and PgDn are Fn
combinations. Insert, PrtSc, ScrLk and Pause are Fn combinations nobody will
ever look up.

**Media face**

```
  power, AV/TV, MACRO                          3
  numeric 1-9, 0, -/--, mute                  12
  VOL rocker                                   2
  CH rocker                                    2
  MENU, aspect                                 2
  d-pad + OK                                   5
  INFO, EXIT, two corner keys                  4
  transport and colour keys, GUIDE             5
  mode selectors: TV SAT CD VCR DVD AUDIO      8
                  CBL GAME
```

Dropped from the i13: microphone, speaker, status LED. The backlight replaces
the status LED and does it better.

### Switches: metal domes

0.4-0.5 mm metal snap domes on the PCB, actuated through a printed TPU keypad.

**Rejected:** SMD tactile switches, too tall at 4-5 mm and audibly clicky
across 106 keys. Carbon pill membrane, which is how real remotes work and is
the correct answer at volume, but the pills are conductive and cannot be 3D
printed, so a one-off means gluing or painting 106 contacts by hand.

Domes decouple the problem: the dome sheet handles contact and tactility, the
printed keypad handles feel, looks and legends, and neither has to do the
other's job.

**Consequences that are easy to miss:**

- **ENIG plating, not HASL.** Domes contact bare PCB pads. HASL oxidises and
  gives intermittent keys over months. This is a dropdown on the order form.
- **Pad geometry comes from the dome datasheet.** Snaptron and Nicomatic
  publish footprints. Do not invent one.
- **Actuation force 160-250 gf.** Lighter is mushy at thumb-typing speed,
  heavier is tiring across 60 keys. Buy sample sheets in two or three forces
  before committing, because this single number determines how the finished
  remote feels.
- Diodes are still required on the keyboard matrix for rollover.

### Keypads and legends

Translucent TPU, printed on the Ender-5 S1, whose Sprite direct-drive
extruder is genuinely suited to flexible filament in a way a Bowden machine
is not.

Translucent is doing three jobs at once: it diffuses the edge-lit backlight so
a handful of LEDs look uniform across 60 keys, it avoids per-key LEDs and the
power they would cost, and it is the substrate that makes illuminated legends
possible at all.

**Legends are deferred and are the weakest part of this design.** Everything
else has a known-good path. This does not.

The Ender-5 S1 has one nozzle. A filament swap at a layer change gives
horizontal colour bands, not arbitrary glyphs, and a multi-material feeder is
a serious modification to that machine. So the approach is two separate
prints: a translucent keypad, and an opaque overlay with glyph-shaped holes
bonded on top, through which the backlight shines.

The limit is resolution rather than colour. A 0.4 mm nozzle resolves about
0.8 mm, so at 12.6 mm pitch a legend stroke is chunky but legible for letters
and numbers, and will not survive detailed icons. Likely split: text printed
at home, detailed media-face icons sourced as a resin print, laser-cut mylar
or a UV-printed overlay.

A remote with blank keys is a working remote. This does not gate anything.

### Floorplan

```
  top end      IR emitter and learning receiver, forward-firing,
               with an opaque partition between them
  centre       radio module, antenna in the split channel,
               ground-plane keep-out per the module datasheet
  bottom end   battery, USB-C, power switch
```

---

## 4. The antenna, and why it is in the middle

The stated requirement is reliable typing at range, and that requirement is
won or lost in PCB layout.

"Put the radio at one end" is correct for a dongle and wrong here. In the
two-handed landscape typing grip **both ends are under a hand**, and that is
exactly the posture where range matters most. The centre is the only clear
zone. Confirmed against actual use of the i13: in the one-handed air-mouse
grip the palm does not reach the middle either.

**The split layout pays for itself here.** Left and right key blocks with the
mouse trio between them leaves a channel through the centre of the board with
no matrix in it, which is the one place on a 106-key board where a ground-plane
void can be carved without fighting the routing.

### Raytac says not to put it in the centre, and both can be satisfied

The MDBT50Q datasheet is explicit:

> No Ground Pad should be included in the corresponding position of the
> antenna in EACH LAYER. **Place the module towards the edge of PCB to have
> better performance than placing it on the center.**

Taken literally that contradicts everything above. It does not, because the
device has two axes and the two constraints act on different ones.

```
  along the LENGTH (165 mm)   centre, because both ends are under a hand
  along the WIDTH  (60 mm)    hard against a long edge, because Raytac says so
```

So the module sits at the midpoint of the long axis, pushed against one long
edge, antenna facing out of that edge. The hands are at the left and right
ends; the long edge it radiates from is clear in both grips.

The module is roughly 15.5 x 10.5 x 2.0 mm, which fits the split channel with
its 10.5 mm dimension along the device length and 15.5 mm reaching in from the
edge.

Consequences:

- The battery goes to the far end, because it must not sit behind the antenna.
  This also puts the mass near the hand in the one-handed IR grip, which is
  the right end to be heavy.
- 21 matrix lines must cross between the halves without entering the keep-out.
  **This is a 4-layer board.**
- The scroll wheel was dropped partly for this: a grounded metal encoder can
  next to a 2.4 GHz antenna is one of the better ways to ruin range.

---

## 5. Power

### Budget

At the stated duty cycle, roughly twenty pick-ups a day of a few seconds each
plus a couple of five-minute keyboard sessions, the backlight is lit about
**0.9% of the time**.

```
  6 LEDs at  5 mA     9.5 mAh/day     190 days on 1800 mAh
  6 LEDs at 10 mA    15.8 mAh/day     114 days
```

**So do not under-drive the backlight.** The power saved by dimming is power
that does not need saving, and a backlight you squint at defeats the purpose.

### What actually matters is the failure cases

```
  backlight stuck on              1008 mAh/day    dead in 1.8 days
  mode LEDs never power-gated      192 mAh/day    dead in 9 days
  standby 500 uA instead of 50      12 mAh/day    dead in 150 days
```

The backlight is free at 0.9% duty and lethal at 100%, and the only thing
between those two numbers is the timeout working every single time. **That
makes the timeout a reliability feature**, and it should be the dumbest, most
boring code in the project, ideally with a hardware watchdog able to cut the
LED supply regardless of what firmware believes.

Note the third line: a sloppy 500 uA standby costs about as much per day as
all actual usage combined. The LEDs are visible and feel expensive; standby
current is invisible and is where the engineering attention belongs.

### Two backlights, not one

The PCB is opaque, so light cannot cross it and **each face needs its own
light guide and LEDs**. That doubles the LED count to about twelve.

The fix is already in the design: flip detection knows which face is up, so
only that face is lit. The power goes straight back to where it was, using a
sensor fitted for another purpose.

### Battery

1800-2000 mAh LiPo pouch, 103450 form factor (10 x 34 x 50 mm), on a JST-PH
2.0 connector behind a screwed back panel. Fits the battery zone with 2.9 mm
to spare. Common enough to still be buyable in five years, which is what
"user-replaceable" has to mean.

**Power-path charging** (BQ24074 class), not a simple TP4056. With a simple
charger, running the device while plugged in makes the load and the charge
current fight and the termination misbehave. A power-path part runs the system
from USB and charges the cell separately. A dollar more, impossible to
retrofit.

### IR is the largest instantaneous draw

Pulsed IR runs at 100-500 mA to get usable range, against a couple of mA for
the radio. Low duty cycle, so it barely moves the daily budget, but it is a
hard spike the regulator and cell must absorb without browning out the MCU
mid-transmission.

A driver transistor and a **local bulk capacitor at the LED**, sized to supply
the pulse. Cheap, and it has to be designed in rather than discovered when the
remote resets itself every time a button is pressed.

---

## 6. Sensors and sleep

### The IMU does three jobs

A single 6-axis IMU with a **wake-on-motion interrupt** (LSM6DSO, ICM-42688 or
BMI270 class, roughly 10-20 uA while watching):

1. **Air mouse.** Gyro feeding ZMK's pointing layer.
2. **Flip detection.** Whichever face is down has its keys disabled, and only
   the face that is up gets backlit.
3. **Wake on pick-up.** The backlight begins to glow when the remote is lifted.

An IMU without wake-on-motion means either polling, which kills the battery,
or no motion wake. This is a hard requirement on the part choice.

### The air-mouse button earns its keep twice

Off means the IMU drops to motion-detect only and stops streaming, which is a
real power saving rather than a UX nicety.

### IR works while the radio sleeps, and the first press registers

The nRF52840's GPIO sense **latches which pin woke the device**, so firmware
knows the key on the way up and transmits it immediately. Wake from System OFF
is about a millisecond; an IR frame takes around 70 ms anyway.

So there is no press-twice problem and no need for a second MCU. The whole
device sleeps, any key wakes it, and the IR side does not care that the radio
was off.

### Waking the host is IR, not Bluetooth

BLE wake is unreliable on Linux. The FLIRC is a USB HID device and will wake a
machine through ordinary USB wake in the BIOS. The IR side is already in the
design, so this costs nothing and works.

---

## 7. The IR data model

### Shape

```
  43 media buttons less 8 mode selectors  =  35 IR-capable buttons
  x 8 modes                               = 280 slots
```

Sparse: most modes use a handful. Storage is a non-problem, 76 KB worst case
as raw captures in 1 MB of flash, 2 KB if decoded.

### Decode first, raw as fallback

Not for the size. **A decoded code regenerates cleanly** at the protocol's
proper carrier frequency, every time.

This also repairs a receiver limitation. A TSOP38238 demodulates, so a raw
capture **throws away the carrier frequency**: a 56 kHz device's timings
replayed at 38 kHz will not work. Decoded to a known protocol, the carrier is
known from the protocol and transmitted correctly despite a 38 kHz-only
receiver.

### Native codes: NEC extended, at an address chosen last

One mode drives the FLIRC, which maps IR to HID keystrokes for Kodi. Those
native codes must not collide with the TV, the Denon or the Dyson.

**The collision problem is local, not global**, and IR already solves it. Every
mainstream protocol sends an address plus a command, and a receiver discards
the entire frame on an address mismatch regardless of the command byte. The TV
is not listening for "command 0x08", it is listening for "address 0x04,
command 0x08".

So: **NEC extended**, 16-bit address space, one contiguous command range for
all 35 buttons, at an address none of the household devices use. Avoid
`0x0000` and `0xFFFF`, which sloppy devices sometimes treat as wildcards.

FLIRC pattern-matches whole signals, so a foreign remote at a different
address matches nothing it knows. Protection runs both directions.

**The address is chosen after learning, not before.** Capturing the TV, the
Denon and the Dyson decodes their protocols and addresses as a side effect, so
the native address gets picked with full knowledge of the room.

### Repeat behaviour

Keyboard typematic, delay plus rate, but with one important difference:
**use the protocol's native repeat.** NEC does not repeat by resending the
frame, it sends a dedicated short repeat frame every ~110 ms. RC5 flips a
toggle bit. Devices are built around that cadence, so an invented 500 ms
interval feels sluggish next to the real remote.

The initial delay is ours: 400-500 ms, long enough that a normal press never
repeats.

```
  none        fire once, ignore the hold
  typematic   delay, then repeat at the protocol's rate
  continuous  repeat from the first frame, no delay
```

**Toggles must never repeat.** Power, mute and input-select flicker the device
if held. That is a class of command that is always wrong to repeat, and it is
the default rather than something to remember to configure.

The whole file defaults to `none`, so repeat is opt-in per key. Forgetting to
configure something gets a single press, not a flickering TV.

### Learning is the fallback, not the primary path

280 slots at fifteen seconds each is over an hour with every original remote
in hand. The primary path is **importing known code sets** from IRDB or
LIRC-format files. Learning exists for the device that is in no database.

### The config file is the centre of the design

The board already mounts as USB mass storage for firmware. The IR table is a
text file dropped onto that same volume.

```json
{
  "defaults": { "repeat": { "mode": "none" } },
  "native":   { "protocol": "NEC_EXT", "address": "0x1F7A" },
  "modes": {
    "DENON": {
      "protocol": "DENON", "address": "0x2A",
      "keys": {
        "vol_up":   { "cmd": "0x12", "repeat": { "mode": "typematic", "delay_ms": 450 } },
        "vol_down": { "cmd": "0x13", "repeat": { "mode": "typematic", "delay_ms": 450 } },
        "power":    { "cmd": "0x0A" },
        "mute":     { "cmd": "0x0B" }
      }
    }
  }
}
```

One decision, several requirements met: configuration over the charging port
with no extra hardware, backup, version control, portability to a replacement
unit, and editing a single line instead of re-learning a button. Learning
writes back into the same file, so a learned code becomes something owned
rather than something trapped in flash.

### Feedback without a screen

The eight mode-key LEDs are the channel. Enter learn mode and the current
mode's key pulses; press a target button and that key lights; fire the source
remote at the top edge and a colour change confirms a decode versus a raw
capture.

Those LEDs are the mode indicators and the mode-key backlight and the status
display, all at once. No separate indicator hardware.

---

## 8. What was considered and dropped

**Scroll wheel in the centre button.** ZMK supports EC11 encoders and the
push switch would have doubled as the air-mouse toggle, but it wanted the same
space as the antenna, a grounded metal can next to a 2.4 GHz antenna is bad,
and a wheel proud of a double-sided flat remote gets spun by the sofa.
Recessing solves the last one; the antenna conflict stands.

**Scroll entirely.** Arrow keys already do the job in Kodi. Costs nothing to
reverse later since `Fn` plus air-mouse motion is firmware only.

**Ambient light sensor.** A part, a pin and a code path to save single-digit
mAh per day.

**Microphone and speaker.** Present on the i13, not wanted.

**Status LED.** The backlight does it better.

---

## 9. Open questions

See `OPEN.md`.
