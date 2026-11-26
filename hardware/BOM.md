# BOM

Two lists: what to buy now for the prototype, and what the finished board
needs.

**Prices are approximate and stock is unverified.** Everything here was chosen
for being a commodity part with multiple sources, but check availability
before planning around any single line. Part numbers are the reliable bit.

---

## Stage 1: the prototype

Buy this. It is the only thing in this project that answers a question, and
the questions it answers are the expensive ones.

| Qty | Part | Why | Source | ~each |
|---|---|---|---|---|
| 2 | **Seeed XIAO nRF52840 Sense** | nRF52840 + **LSM6DS3TR-C IMU on board**, USB-C, LiPo charging, UF2 bootloader. The Sense variant is the point: the air mouse needs no extra wiring. Buy two because you will brick one | Seeed Studio, Mouser, DigiKey | $18 |
| 1 | 4x4 tactile matrix keypad | enough to prove scanning, layers and modifiers | Adafruit, Amazon | $5 |
| 1 | LiPo 500 mAh, JST-PH 2.0 | solder to the XIAO's B+/B- pads. Proves battery operation and charging | Adafruit #1578, SparkFun | $8 |
| 1 | Breadboard + DuPont jumpers | | anywhere | $10 |
| 1 | USB-C cable, **data not charge-only** | the hours lost to charge-only cables are remarkable | | $5 |

**About $64.**

### Strongly recommended, and the reason is in the power budget

| Qty | Part | Why | Source | ~each |
|---|---|---|---|---|
| 1 | **Nordic Power Profiler Kit II** | measuring 50 uA sleep current | Nordic, DigiKey, Mouser | ~$100 |

Stage 1 item 7 is "measure actual sleep current," and a typical handheld
multimeter cannot resolve tens of microamps usefully, nor capture the current
spikes that matter. `DESIGN.md` shows a sloppy 500 uA standby costs as much
per day as all actual usage combined, so this is the number that governs
runtime, and it is the one you cannot eyeball.

It is also the right tool for finding out what the IR pulse does to the rail
later. If the budget is tight, skip it for stage 1 and buy it before stage 3.

### Stage 2: IR, add later

| Qty | Part | Notes | Source |
|---|---|---|---|
| 5 | **TSAL6200** | 940 nm, 20 degree IR emitter. Buy spares, they are cents | DigiKey, Mouser |
| 2 | **TSOP38238** | 38 kHz demodulating receiver | DigiKey, Mouser |
| 5 | 2N7002 or AO3400 | N-channel FET, LED driver | |
| - | 100 uF electrolytic, 1R-10R resistors | the bulk cap is not optional, see `SCHEMATIC.md` section 7 | |

You already own the FLIRC, which is the transmit-side test target.

---

## Production board

Grouped by function. Quantities are per board.

### Power

| Qty | Part | Notes |
|---|---|---|
| 1 | `BQ24074RGTR` | power-path charger. Not a TP4056 |
| 1 | `TPS7A0233PDBVR` | 3.3 V LDO, 25 nA Iq. The quiescent current is the whole reason |
| 1 | `USBLC6-2SC6` | TVS array on USB |
| 1 | USB-C receptacle, 16-pin | with 5.1k CC pulldowns |
| 1 | SPDT slide switch | user-accessible, inline in VBAT |
| 1 | JST-PH 2.0 right-angle | battery connector |
| 1 | **LiPo 103450, 1800-2000 mAh** | 10 x 34 x 50 mm. Confirm it has a protection IC |

### MCU and sensing

| Qty | Part | Notes |
|---|---|---|
| 1 | **Raytac MDBT50Q-1MV2** | nRF52840, 61-pin, ~15.5 x 10.5 x 2.0 mm. Certified FCC, IC, CE, MIC, KC, SRRC, NCC, RCM, WPC. **JLCPCB C5118826**, so no special-order fee on turnkey assembly. All 48 GPIO broken out |
| 1 | 32.768 kHz crystal + 2 caps | **not fitted on the module.** Needed for low standby current; without it the LF clock is the internal RC, which recalibrates and costs current |
| 1 | `LSM6DSOTR` | 6-axis IMU. **Must have wake-on-motion** |
| 1 | tactile switch, side-accessible | reset, behind a pinhole |

### Keys

| Qty | Part | Notes |
|---|---|---|
| 106 | **Snaptron ROUND series, 8 mm**, 160-250 gf | round is the style their guide recommends for a double-sided board under a membrane overlay, with a soft tactile feel. **Order free samples in 2-3 forces first**; this number decides how the remote feels |
| 1 | dome retainer / adhesive array | or loose domes plus generic adhesive polyester |
| 63 | `1N4148W` SOD-123 | keyboard face only, media face skips them |

**Pad geometry for 8 mm three-leg: P1 3.20, P2 6.73, P3 9.27, S 0.90, F1 0.89,
all mm, with a 0.38 mm minimum solder mask keep-out** from the outer pad edge.
Taken from the Snaptron design guide; confirm against the datasheet for the
exact part number you order.

**Ask Snaptron about a custom centre hole for backlighting** on the eight mode
keys, where an SK6812 sits directly below. They advertise short lead times and
minimal engineering charges for custom features. The other 98 keys are edge-lit
and do not need it.

Free samples: <https://www.snaptron.com/free-samples/>

### IR

| Qty | Part | Notes |
|---|---|---|
| 1 | `TSAL6200` | emitter, top edge, forward-firing |
| 1 | `TSOP38238` | learning receiver, same edge, optically isolated from the emitter |
| 1 | AO3400 | emitter driver FET |
| 1 | 100 uF | local bulk at the emitter. Not optional |

### Light

| Qty | Part | Notes |
|---|---|---|
| 12 | side-firing amber LED, Vf ~2.1 V | 6 per face. Amber because white's Vf fails as the cell drops |
| 8 | `SK6812-MINI-E` | mode key indicators, addressable |
| 1 | P-channel FET | mode LED supply gate. Not optional, see the 9-day failure case |
| 2 | N-channel FET | backlight PWM, one per face |

### Board

| | |
|---|---|
| 4 layer | the antenna keep-out plus 21 crossing matrix lines is not a 2-layer problem |
| **ENIG finish** | domes contact bare pads. HASL oxidises and goes intermittent. ENIG typically lasts to ~200k cycles per Snaptron, which is years on a remote; hard gold is the upgrade if a key ever wears out |
| **free RF review** | Raytac review layouts at service@raytac.com. Send the PDF before ordering |
| assembly | turnkey. Nobody hand-places 106 domes and a module |

---

## Sourcing notes

**For JLCPCB turnkey assembly**, parts need LCSC equivalents, and choosing
from their "Basic Parts" library avoids a per-part setup fee that adds up fast
across a BOM this size. Worth checking LCSC availability for each line before
finalising the schematic, because substituting a part after layout means
moving a footprint.

**DigiKey and Mouser** for anything where you want the real datasheet and
guaranteed authenticity, particularly the module, the charger and the IMU.

**Snaptron** for domes, because they will send a sample kit and the force
choice is the single most subjective decision in the build.

**Seeed, Adafruit and SparkFun** for the prototype parts, which are all
commodity and none of which end up in the final board.

---

## What this does not cost

Filament, which you have. KiCad, ZMK and Zephyr, which are free. The FLIRC,
which you own. The certification, which comes with the module.
