# The IR subsystem

This is the custom work. Everything else in this firmware is ZMK
configuration; this is C against Zephyr APIs, and nothing like it exists in
ZMK today.

**Budget most of your firmware time here.** Not because any one piece is hard,
but because there are five pieces and they all have to agree with each other.

---

## Pieces

```
  encoder      protocol -> carrier bursts on a PWM channel
  decoder      captured edge timings -> protocol, address, command
  store        the code table, in flash and in a file
  behavior     a ZMK binding so a keypress fires a code
  learn        the state machine that drives capture and confirmation
```

---

## 1. Transmit

Zephyr's PWM API drives the carrier; a timer sequences the mark and space
periods.

```c
/* 38 kHz carrier, one third duty. Mark = carrier on, space = carrier off. */
pwm_set_dt(&ir_tx, PWM_HZ(38000), PWM_HZ(38000) / 3);
```

The encoder's job is turning `{protocol, address, command}` into a mark/space
sequence. Implement, in rough order of usefulness here:

```
  NEC and NEC extended     the native code set, and most consumer gear
  Denon / Sharp            the receiver
  RC5 and RC6              Philips and a lot of European kit
  Sony SIRC                12, 15 and 20 bit variants
  raw                      replay captured timings, carrier assumed 38 kHz
```

**Carrier frequency is per protocol, not global.** RC6 is 36 kHz, Sony is 40,
some kit is 56. This is the reason decoding beats raw replay: a decoded frame
is regenerated at the protocol's correct carrier even though our receiver only
demodulates 38 kHz.

### Repeat is protocol-specific

Do not implement repeat as "send the frame again on a timer". NEC has a
dedicated short repeat frame. RC5 flips a toggle bit. RC6 similar. Devices are
built around those cadences, and an invented interval feels sluggish next to
the original remote.

```
  none        fire once, ignore the hold
  typematic   initial delay (400-500 ms), then the protocol's own repeat
  continuous  repeat from the first frame, no delay
```

**Toggle commands must default to never repeating.** Power, mute and
input-select flicker the device when held. This is a property of the command,
not a user preference.

---

## 2. Receive and decode

A TSOP38238 outputs a demodulated, active-low envelope. Capture edges with
GPIOTE and a timer, building an array of durations.

```c
/* ~200 entries covers every consumer protocol with room to spare. */
static uint16_t capture[256];   /* microseconds, alternating mark/space */
```

Decode by trying each known protocol's framing against the capture. On a
match, store `{protocol, address, command}`, eight bytes. On no match, store
the raw array and mark the entry second-class, because its carrier is a guess.

**The emitter will blind the receiver** if the case does not optically isolate
them. They sit behind the same window at the same end of the board. This is a
hardware fix, noted in `hardware/SCHEMATIC.md`, but it will present as a
firmware bug: learning appears to capture the device's own transmission.

---

## 3. Storage, and the part that is more work than it looks

The design calls for the code table to be a text file on a USB mass storage
volume, so it can be edited, backed up and version controlled.

**The UF2 bootloader's drive is not that volume.** It only exists in DFU mode
and belongs to the bootloader. For the application to expose a file, it needs
its own USB MSC class over a LittleFS partition in internal flash.

```
  CONFIG_USB_MASS_STORAGE=y
  CONFIG_FILE_SYSTEM=y
  CONFIG_FILE_SYSTEM_LITTLEFS=y
  + a flash partition in the board devicetree
```

Supported and well-trodden in Zephyr, but it is a real chunk of work and it is
the single largest piece of this subsystem. Budget accordingly.

**Simpler fallbacks if it fights back:**

```
  codes compiled into the firmware    simplest, loses in-field editing and
                                      learned codes cannot persist to a file
  config over USB CDC                 a small command protocol over serial.
                                      Works, less convenient than drag-and-drop
```

Learned codes should persist either way. Zephyr's `settings` subsystem over
NVS is the right home for them if the filesystem route is deferred.

### Sizing

```
  35 IR-capable buttons x 8 modes  =  280 slots
  decoded   8 bytes each           =    2.2 KB
  raw     280 bytes each           =   76.6 KB
  nRF52840 flash                   = 1024 KB
```

Storage is not a constraint. Sparse storage is still worth it, since most
modes will use a handful of keys.

---

## 4. The ZMK behavior

A binding so the keymap can fire a code:

```
  &ir_send    sends the code bound to this key in the current mode
  &ir_mode N  switches to mode N, updates the indicator LEDs
  &ir_learn   enters the learn state machine
```

Mode is persistent state, saved across power cycles. The eight mode-key LEDs
show which mode is active.

---

## 5. Learning, without a screen

The eight mode-key LEDs are the only feedback channel, and they are enough:

```
1  Fn + a reserved key enters learn mode
   -> current mode's key pulses
2  press the target button
   -> that key lights solid
3  aim the source remote at the top edge, press its button
   -> green flash: decoded to a known protocol
   -> amber flash: captured raw, carrier assumed
   -> red flash: nothing usable, try again
4  repeat, or exit
```

Write through to storage on exit, not per capture, so an abandoned session
does not leave the table half-modified.

---

## 6. Waking and transmitting the same press

The nRF52840's GPIO sense **latches which pin woke the device**, so the
firmware knows the key on the way up and can transmit it immediately. Wake
from System OFF is about a millisecond; an IR frame takes around 70 ms anyway.

So there is no press-twice problem, and the IR side needs no separate always-on
MCU. Make sure the matrix pins are configured as wake sources and that the
wake handler reads the latch before clearing it.

---

## 7. Known risks

**The receiver loses carrier frequency.** A TSOP38238 demodulates, so raw
captures from non-38 kHz devices replay wrong. Mitigated by decoding, not
solved. If a device refuses to learn, this is the first suspect.

**Protocol coverage is open-ended.** There are dozens of consumer IR
protocols. Implement the five above, fall back to raw, and add decoders when
something fails.

**ZMK is a keyboard firmware.** None of this is in its model, so expect to
fight the build system before you fight the protocols.
