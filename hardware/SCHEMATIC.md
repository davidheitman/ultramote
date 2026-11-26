# SCHEMATIC SPECIFICATION

Block by block, with part values, net names and pin assignments. This is the
input to KiCad, not a substitute for it.

**Verify every pin against the module datasheet before committing.** The
assignments below are chosen for routing sanity and peripheral capability;
they are not copied from a working board, because there isn't one yet.

---

## 0. Rails

```
  VBAT    3.0 - 4.2 V    cell, through protection and the power switch
  VSYS    3.0 - 5.0 V    power-path output: USB when present, else VBAT
  V3V3    3.3 V          LDO output. MCU and IMU only.
```

**The backlight, the mode LEDs and the IR emitter all run from VSYS, not from
V3V3.** That keeps the regulator tiny and lets its quiescent current be the
dominant design criterion rather than its output capability.

That decision is driven by the power analysis in `DESIGN.md`: standby current
costs more per day than all actual usage, so a 25 nA LDO carrying 20 mA beats
a 200 mA LDO carrying everything.

---

## 1. Power input and charging

```
  U1   BQ24074RGTR          power-path charger, 1.5 A
  J1   USB-C receptacle     16-pin, power + USB 2.0 data
  SW1  SPDT slide switch    inline in the VBAT return, user accessible
  BT1  LiPo 103450          1800-2000 mAh, JST-PH 2.0
```

| Net | From | To | Notes |
|---|---|---|---|
| `VBUS` | J1 VBUS | U1 IN | 5.1k CC1/CC2 pulldowns on J1 |
| `VBAT` | BT1 + | U1 BAT | through SW1 |
| `VSYS` | U1 OUT | LDO, LEDs, IR | power path output |
| `~CHG` | U1 CHG | MCU `P0.15` | open drain, charging indicator |
| `ISET` | U1 ISET | GND via R | 1.1k = ~1 A charge. Size to 0.5C of the cell |
| `TS` | U1 TS | GND via 10k | defeats the thermistor check if the pack has none |

**Power path is the point.** With a simple TP4056-class charger, running the
device while plugged in makes the load and the charge current fight and the
termination misbehave. The BQ24074 runs the system from USB and charges the
cell separately.

**ESD:** TVS array across D+/D-/CC/VBUS at the connector. `USBLC6-2SC6` or
equivalent. A handheld device on a carpet in winter.

**Protection:** confirm the pouch cell ships with a protection IC. Most do.
If it does not, add one, because over-discharge kills LiPo permanently.

---

## 2. Regulator

```
  U2   TPS7A0233PDBVR       3.3 V LDO, 25 nA quiescent, 200 mA
       in 1 uF, out 1 uF, both X7R
```

200 mA is ample because this rail carries only the MCU and the IMU, roughly
20 mA peak. The 25 nA quiescent current is why this part was chosen: at the
50 uA standby target, a conventional LDO's 50-100 uA Iq would be the entire
budget on its own.

---

## 3. MCU module

```
  U3   Raytac MDBT50Q-1MV2   nRF52840, FCC/IC/CE certified module
```

- `VDD` to V3V3, 100 nF + 4.7 uF decoupling at the module pins
- `GND` to a solid pour, stitched
- `SWDIO` / `SWDCLK` to test points TP1/TP2
- `nRESET` to SW2, a side-accessible tactile switch
- `D+` / `D-` from J1 through the TVS array, 90 ohm differential routing
- **Antenna keep-out exactly per the module datasheet**, which says "No Ground
  Pad should be included in the corresponding position of the antenna in EACH
  LAYER". Every layer, not just the top. This is both the certification
  condition and the range requirement.
- **Raytac explicitly recommends placing the module towards the PCB edge
  rather than the centre.** Satisfied by centring it along the 165 mm length,
  where the hands are not, while pushing it hard against a long edge, where
  Raytac wants it. See `DESIGN.md` section 4.
- **Raytac will review the layout for free.** Send the PDF to
  service@raytac.com before ordering boards. A vendor RF review on a first
  board is worth more than any amount of care.

### Reset access

The UF2 bootloader enters DFU on a double-tap of reset. **SW2 must be
reachable without opening the case**, through a pinhole in the side wall.
Without it, a bad flash means a guitar pick and a disassembly.

---

## 4. Pin assignment

**Verified against the MDBT50Q-1MV2 datasheet, Ver. K.** All 48 nRF52840
GPIO are broken out on the 61-pin package. Every pin assigned below is
available. The pin budget is not tight; there is room for roughly a dozen
more.

### Two things the datasheet changes

**21 pins are "standard drive, low frequency I/O only."** They are fine for
scanning a matrix and wrong for anything with edges that matter.

```
low frequency only (21)
  P0.02 P0.03 P0.09 P0.10 P0.28 P0.29 P0.30 P0.31
  P1.01 P1.02 P1.03 P1.04 P1.05 P1.06 P1.07
  P1.10 P1.11 P1.12 P1.13 P1.14 P1.15

full drive (26)
  P0.00 P0.01 P0.04 P0.05 P0.06 P0.07 P0.08 P0.11 P0.12 P0.13 P0.14
  P0.15 P0.16 P0.17 P0.18 P0.19 P0.20 P0.21 P0.22 P0.23 P0.24
  P0.26 P0.27 P1.00 P1.08 P1.09
```

**Spend the low-frequency pins on the matrix.** Scanning is slow and does not
care. That keeps the full-drive pins for the things that do: the SK6812 chain
at 800 kHz with ~300 ns pulses, the 38 kHz IR carrier, and I2C.

Excluding P0.09/P0.10, which are NFC by default and need a UICR change to
reclaim, there are 19 usable low-frequency pins against 21 matrix lines, so
exactly two matrix lines take full-drive pins. The assignment below does that
deliberately rather than by accident.

**No 32.768 kHz crystal is fitted on the module.** P0.00/P0.01 are brought out
as XL1/XL2 for an external one.

**Fit the crystal.** Without it the LF clock falls back to the internal RC
oscillator, which needs periodic recalibration, and recalibration wakes the
high-frequency clock. On a device whose entire runtime argument rests on a
50 uA standby, paying two pins for a crystal is the right trade.

| Function | Pin | Notes |
|---|---|---|
| `COL0..COL10` | P0.02, P0.03, P0.28, P0.29, P0.30, P0.31, P1.01, P1.02, P1.15, **P0.11, P0.12** | 11 columns, both faces. The last two are the only full-drive pins the matrix takes |
| `ROW0..ROW5` | P1.03, P1.04, P1.05, P1.06, P1.07, P1.10 | **keyboard face only**, low-frequency pins, 66 positions for 63 keys |
| `ROW6..ROW9` | P1.11, P1.12, P1.13, P1.14 | **media face only**, low-frequency pins, 44 positions for 43 keys |
| `XL1` / `XL2` | P0.00, P0.01 | external 32.768 kHz crystal, see above |
| `SDA` | P0.26 | IMU |
| `SCL` | P0.27 | IMU |
| `IMU_INT1` | P0.06 | wake-on-motion, must be a wake-capable pin |
| `IR_TX` | P0.08 | PWM carrier |
| `IR_RX` | P0.07 | demodulated input, GPIOTE capture |
| `BL_A_PWM` | P1.09 | keyboard face backlight |
| `BL_B_PWM` | P1.08 | media face backlight |
| `LED_DATA` | P0.13 | mode LED chain |
| `LED_GATE` | P0.14 | mode LED supply FET |
| `CHG_STAT` | P0.15 | charger status, open drain, pull up |
| `VBAT_SENSE` | P0.04 | AIN2 |

`P0.09` and `P0.10` are NFC pins by default and are deliberately unused.
Reclaiming them needs a UICR change, and they are the two spare low-frequency
pins if a future revision wants more matrix.

11 x 10 = 110 positions for 106 keys. The four spares are routed to pads and
left unpopulated, which costs nothing and has saved every keyboard project
that ever wanted one more key.

---

## 5. Key matrix

```
  SW_K001 .. SW_K106    metal snap domes, 160-250 gf
  D1 .. D63             1N4148W SOD-123, keyboard face only
```

- **Column drive, row read**, rows pulled up internally, scanned by ZMK's
  `kscan-gpio-matrix`.
- **Diodes on the keyboard face only, and the two faces must not share rows.**

  Rollover matters where `Shift` plus a key has to work. On the media face you
  never press two buttons at once, so 43 diodes and 43 assembly placements buy
  nothing.

  But a diode-less key on a row shared with diode'd keys can create a phantom
  path that corrupts scanning across the *whole* matrix, not just its own
  corner. Giving the media face its own rows (`ROW6`-`ROW9`) confines any
  ghosting to a region where simultaneous presses do not happen. That is why
  the row assignment above is split by face rather than packed.
- Diode orientation `COL2ROW`, cathode to the row.

### Dome style: ROUND

From Snaptron's design guide, on round domes:

> Their round design makes them suitable for applications with a
> **double-sided circuit board and a membrane overlay**, with a **soft tactile
> feel**.

That is this device exactly: domes on both faces of one PCB, under a printed
TPU keypad, and "soft tactile" is the answer to not wanting the click of a
tactile switch. Four-leg and square domes also work double-sided, but they
trade toward higher force and harder feedback.

### Dome pads, from the Snaptron design guide

Single-sided three-leg pattern, all dimensions in mm:

```
  DIA    P1     P2     P3     S      F1
  6mm    2.54   5.00   6.76   0.64   0.41
  7mm    2.86   5.45   8.25   0.76   0.60
  8mm    3.20   6.73   9.27   0.90   0.89
  9mm    3.81   7.48  10.27   1.00   0.89
```

**Solder mask keep-out: 0.38 mm (0.015") minimum**, measured from the outside
edge of the outer pad. The circuit area under the dome must be bare.

**8 mm throughout.** Its 9.27 mm outer pad fits inside the 12.6 mm keyboard
pitch with room for the mask keep-out, and one size across both faces means
one part number and one sample order.

### Plating

**ENIG, not HASL.** Domes contact bare pads; HASL oxidises and gives
intermittent keys over months.

**But know its limit.** Snaptron's guidance is that ENIG typically fails
before 200,000 cycles, and that hard gold or hard nickel is wanted for life up
to a million. For a remote that is fine: 100 presses a day on the busiest key
is about five and a half years to 200,000. Worth knowing which key fails first
and why, rather than being surprised by it.

### Backlighting the mode keys

Snaptron make custom domes with **a centre hole for backlighting**, at what
they describe as short lead times and minimal engineering charges.

That is worth asking about for the eight mode keys specifically, where an
SK6812 sits directly underneath and currently has to light around the dome
rather than through it. The other 98 keys are edge-lit through a light guide
and do not need it.

### Retention

Adhesive polyester dome array, or loose domes under a retainer sheet. A custom
array matching this layout needs tooling, so the one-off answer is loose domes
plus generic adhesive sheet.

**Snaptron send free samples.** Order them before committing to a force.

---

## 6. IMU

```
  U4   LSM6DSOTR    6-axis, I2C, wake-on-motion ~15 uA
```

- SA0 to GND, address `0x6A`
- `INT1` to `IMU_INT1`, configured as a wake source
- 100 nF decoupling
- 4.7k pull-ups on SDA and SCL to V3V3

**Wake-on-motion is a hard requirement on this part.** Without it the choices
are polling, which destroys the battery, or no pick-up wake at all.

Mount it near the centre of the board, away from the ends, so the air mouse
responds to rotation about a sensible origin rather than a corner.

---

## 7. IR transmit

```
  D64  TSAL6200 940 nm, 20 degree, high output
  Q1   2N7002 or AO3400 N-channel, gate to IR_TX
  R1   current limit, sized for the pulse
  C1   100 uF bulk, local, right at the LED
```

**From VSYS, not from V3V3.** TSAL6200 Vf is about 1.4 V at useful current,
so VSYS at 3.0-5.0 V drives it happily, and the 100-500 mA pulse never touches
the regulator.

**C1 is not optional.** The pulse is the largest instantaneous current in the
device by an order of magnitude, and without local bulk the rail dips and the
MCU browns out mid-transmission. The symptom is a remote that resets itself
every time you press a button.

Size R1 for roughly 300 mA peak at 30% duty within the carrier burst, well
inside the TSAL6200's pulsed rating. Verify the thermal maths against the
actual duty cycle of the longest frame you will send.

**But note what VSYS does to that number.** VSYS is 3.0 V on a flat cell and
5.0 V on USB, so with a plain series resistor the LED current swings by about
2.3x across that range: range is best when plugged in and worst when you most
want it to work.

Three ways out, in increasing order of effort:

```
accept it          simplest. Range falls as the cell drains
drive from VBAT    3.0-4.2 V instead of 3.0-5.0, so 1.4x instead of 2.3x
current sink       two transistors and a sense resistor, or a dedicated part.
                   Constant current regardless of rail. A few cents
```

The current sink is the right answer if IR range at low battery matters, and
it is cheap enough that it probably should be the default.

---

## 8. IR receive, for learning

```
  U5   TSOP38238    38 kHz demodulating receiver
       R 100 ohm series, C 4.7 uF to GND, per the datasheet supply filter
```

**This is the known compromise in the design.** A demodulating receiver throws
away the carrier frequency, so a raw capture from a 56 kHz device replays at
the wrong carrier and will not work. The mitigation is decoding to a known
protocol wherever possible, from which the correct carrier is implied. See
`DESIGN.md` section 7.

**Optical isolation between D64 and U5.** They sit at the same end of the
board behind the same window, and the emitter will blind the receiver if
nothing stops it. An opaque partition moulded into the case, and as much
physical separation as the top edge allows.

---

## 9. Backlight

Two independent channels, one per face, because the PCB is opaque and light
cannot cross it.

```
  per face:  6 x side-firing amber LED, Vf ~2.1 V
             Q2/Q3  N-channel FET, gate to BL_x_PWM
             R      series limit, from VSYS
```

**Amber, not white.** White LEDs are Vf 2.8-3.2 V, which is marginal from a
3.3 V rail and fails entirely as the cell drops. Amber at ~2.1 V works across
the whole battery range, and it is the right colour for a dark room anyway.

**From VSYS, PWM'd, with firmware brightness compensation.** VSYS moves from
3.0 to 5.0 V, so the LED current moves with it, and the firmware scales the
PWM duty to hold brightness constant.

**Compensation must sense VSYS, not VBAT.** `VBAT_SENSE` reads the cell, and
the moment USB is plugged in the LEDs are running from 5 V while the cell
still reads 3.7 V: the firmware would compensate in the wrong direction and
the backlight would jump. Either add a second divider on VSYS, or use the
`CHG_STAT` and the nRF52840's internal VBUS detect to know when USB is present
and switch to a fixed 5 V assumption.

The second option costs no pins and no parts, and USB-present is a binary
state rather than something needing measurement.

### The timeout is a reliability feature

From the power analysis: the backlight is free at 0.9% duty and kills the
battery in 1.8 days at 100%. The only thing between those is the timeout
working every single time. Keep that code path boring, and consider arming the
watchdog so a hung firmware drops the FET gate regardless.

---

## 10. Mode LEDs

```
  LED1 .. LED8   SK6812-MINI-E, under the eight mode keys
  Q4             P-channel FET, gate to LED_GATE, supplying from VSYS
```

Addressable, so eight RGB indicators cost one data pin instead of 24.

**The gate FET is not optional.** Each controller IC draws about 1 mA even
showing black, so eight ungated parts burn 192 mAh/day and flatten the cell in
nine days. Cut the supply when the backlight times out.

These eight LEDs are the mode indicators, the mode-key backlight, the learn-mode
feedback channel, and the low-battery and charging status display. There is no
separate indicator hardware anywhere in this design.

---

## 11. Battery sense

```
  R2, R3   1 M / 1 M divider from VBAT to VBAT_SENSE
  C2       100 nF to GND
```

A 2 M divider draws 1.65 uA continuously. That is deliberate: a FET to switch
the divider would save that current and cost a pin, and at a 50 uA standby
target 1.65 uA is not worth a pin.

Divide by two keeps 4.2 V inside the ADC's range at the internal 0.6 V
reference with 1/6 gain: 2.1 V against a 3.6 V full scale.

**Set a long SAADC acquisition time.** A 1M/1M divider presents 500k source
impedance, and the nRF52840's sample-and-hold wants well under that at the
default 10 us acquisition. Use 40 us. C2 helps but does not remove the
requirement. Getting this wrong gives readings that are low and drift with
temperature, which looks exactly like a failing cell.

---

## 12. Test points

```
  TP1  SWDIO       TP4  V3V3
  TP2  SWDCLK      TP5  VSYS
  TP3  GND         TP6  VBAT
```

SWD is the recovery path when the UF2 bootloader itself is damaged. Pads are
free; needing them and not having them is a dead board.

---

## 13. Stackup and layout notes

**4 layers.** 21 matrix lines have to cross between the two key blocks without
entering the antenna keep-out, and that is not a 2-layer routing problem.

```
  L1   components, key matrix, dome pads (ENIG)
  L2   ground pour, voided under the antenna keep-out
  L3   power and matrix crossing
  L4   components, dome pads (ENIG), media face
```

- **The antenna keep-out is the hardest constraint on the board.** Module
  datasheet dimensions, no pour on any layer beneath it, no traces crossing,
  and the battery at the far end.
- Keep the IR bulk cap and its return loop tight; that 300 mA pulse should not
  share a return path with the matrix.
- Differential-route D+/D- at 90 ohms from the connector to the module.
- Dome pads on both outer layers, which means the stackup is symmetric and
  components live in the regions the keys do not.
